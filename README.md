[![Tests](https://github.com/charlievieth/panics/actions/workflows/test.yml/badge.svg)](https://github.com/charlievieth/panics/actions/workflows/test.yml)
[![GoDoc](https://img.shields.io/badge/godoc-reference-blue.svg)](https://pkg.go.dev/github.com/charlievieth/panics)

# panics

Package panics allows for panics to be safely handled and notified on.
It provides helper functions that can safely handle and recover from
unhandled panics and an API similar to [os/signal](https://pkg.go.dev/os/signal)
for panic notifications.

The goal of this package is to provide programs a way to centralize panic
handling and thus coordinate an orderly shutdown once a panic is detected.
It also allows for programs to control how panics and their associated stack
trace are logged.

This package does not make unhandled panics safe (nothing can), but is instead
designed to prevent an unhandled panic from abruptly halting a program before
any cleanup, termination, or alerting can be completed.

When a unhandled panic is detected the program should immediately initiate
shutdown. A panic indicates that the program is in an unreasonable state and
continuing execution may result in undefined behavior.

<!--
From Example_incorrectUsage:

The point here is: once an unhandled panic occurs the program is in a
unreasonable state and since that state cannot be reasoned about you
*should* immediately begin termination. Put differently, if you had
the foresight to understand the state that triggered the panic you
would have prevented that panic from occurring in the first place.
-->

## Installation

panics is available using the standard `go get` command.

Install by running:

    go get github.com/charlievieth/panics

## Examples

More runnable examples can be found in the
[package documentation](https://pkg.go.dev/github.com/charlievieth/panics#pkg-examples).

### Quick start

Start goroutines with [Go](https://pkg.go.dev/github.com/charlievieth/panics#Go)
or [GoWG](https://pkg.go.dev/github.com/charlievieth/panics#GoWG) instead of
the `go` statement and use
[NotifyContext](https://pkg.go.dev/github.com/charlievieth/panics#NotifyContext)
to create a Context that is canceled when any of them panic
([playground](https://go.dev/play/p/5ocWtD9bYhy)):

```go
package main

import (
	"context"
	"log"
	"os"
	"sync"
	"time"

	"github.com/charlievieth/panics"
)

func worker(ctx context.Context, id int) {
	for {
		select {
		case <-ctx.Done():
			log.Printf("worker %d: stopping", id)
			return
		case <-time.After(100 * time.Millisecond):
			if id == 3 {
				panic("something went very wrong")
			}
		}
	}
}

func main() {
	// ctx is canceled when a panic is captured anywhere in the program.
	// Make it the parent of every other Context so that a panic cancels
	// all in-flight work.
	ctx, stop := panics.NotifyContext(context.Background())

	// A panic in a goroutine started with panics.GoWG (or panics.Go) is
	// captured instead of crashing the program.
	var wg sync.WaitGroup
	for i := 0; i < 4; i++ {
		i := i
		panics.GoWG(&wg, func() { worker(ctx, i) })
	}
	wg.Wait()
	stop()

	// By default the panic and its stack trace are written to os.Stderr
	// when the panic is captured (see "Controlling output" below).
	if e := panics.ContextError(ctx); e != nil {
		log.Printf("exiting due to panic: %v", e.Value())
		os.Exit(2)
	}
}
```

`GoWG` only decrements the WaitGroup after the panic has been handled, so
once `wg.Wait` returns any registered channels have been notified and Contexts
canceled.

### Panic notifications

[Notify](https://pkg.go.dev/github.com/charlievieth/panics#Notify) and
[Stop](https://pkg.go.dev/github.com/charlievieth/panics#Stop) work like their
[os/signal](https://pkg.go.dev/os/signal) counterparts:

```go
// Like signal.Notify, sends do not block so the channel must be buffered.
ch := make(chan *panics.Error, 1)
panics.Notify(ch)
defer panics.Stop(ch)

panics.Go(func() { panic("my panic") })

e := <-ch
log.Printf("captured panic: %v", e.Value())
// Begin an orderly shutdown...
```

### Capturing a panic as an error

[Capture](https://pkg.go.dev/github.com/charlievieth/panics#Capture) runs a
function in the current goroutine and returns the panic, if any, as an
[*Error](https://pkg.go.dev/github.com/charlievieth/panics#Error). Registered
channels and Contexts are still notified.

```go
err := panics.Capture(func() {
	panic(io.ErrUnexpectedEOF)
})
if err != nil {
	// If the panic value is an error it can be matched with errors.Is.
	fmt.Println(errors.Is(err, io.ErrUnexpectedEOF)) // true

	var e *panics.Error
	if errors.As(err, &e) {
		log.Printf("panic #%d: %v\n%s", e.ID(), e.Value(), e.Stack())
	}
}
```

### Shutting down a server

This example combines panic and signal handling to gracefully shut down an
HTTP server when a handler panics or when the program is interrupted:

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"log"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"

	"github.com/charlievieth/panics"
)

// capturePanics reports panics in next to the panics package. Without it
// net/http recovers the panic itself and the server carries on as if nothing
// happened.
//
// Note: this also captures http.ErrAbortHandler, which some handlers (e.g.
// httputil.ReverseProxy) panic with on purpose.
func capturePanics(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		if err := panics.Capture(func() { next.ServeHTTP(w, r) }); err != nil {
			http.Error(w, "internal server error", http.StatusInternalServerError)
		}
	})
}

func run() error {
	// ctx is done when a panic is captured or a signal is received.
	parent, stopPanics := panics.NotifyContext(context.Background())
	defer stopPanics()
	ctx, stopSignals := signal.NotifyContext(parent, os.Interrupt, syscall.SIGTERM)
	defer stopSignals()

	mux := http.NewServeMux()
	mux.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintln(w, "hello")
	})
	mux.HandleFunc("/panic", func(w http.ResponseWriter, r *http.Request) {
		panic("oops")
	})
	srv := &http.Server{Addr: ":8080", Handler: capturePanics(mux)}

	panics.Go(func() {
		if err := srv.ListenAndServe(); !errors.Is(err, http.ErrServerClosed) {
			panic(err)
		}
	})

	<-ctx.Done()
	stopSignals() // restore default signal handling: a second Ctrl-C exits

	// Give in-flight requests a chance to finish.
	shutdownCtx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()
	if err := srv.Shutdown(shutdownCtx); err != nil {
		log.Printf("shutdown: %v", err)
	}

	if e := panics.First(); e != nil {
		return fmt.Errorf("exiting due to panic: %v", e.Value())
	}
	return nil
}

func main() {
	if err := run(); err != nil {
		log.Fatal(err)
	}
}
```

### Controlling output

By default a captured panic and its stack trace are immediately written to
`os.Stderr` in the same format as an unhandled panic. The package only waits
for that write up to the write timeout before handling the panic (so that a
slow or blocked writer cannot prevent notification), so the write may not have
finished when the program exits. Programs that must log a panic should also
print it themselves before exiting (for example, with
[Error.WriteTo](https://pkg.go.dev/github.com/charlievieth/panics#Error.WriteTo)).

```go
// Send captured panics to a logger instead of os.Stderr.
panics.SetOutput(panics.WriterFunc(func(p []byte) {
	log.Printf("captured panic: %s", p)
}))

// Include the stack traces of all goroutines, not just the one that
// panicked. This can be very large.
panics.IncludeAllStackTraces(true)

// Wait up to 2 seconds (default 500ms) for the panic to be written
// before notifying channels and canceling Contexts.
panics.WriteTimeout(2 * time.Second)

// Or don't print captured panics at all.
panics.PrintStackTrace(false)
```

<!--
## Usage / Notes

This package is designed to gracefully handle ill-behaved programs but itself
must be used properly. That is, you may not close notified channels, pass nil
Contexts, or WaitGroups since these represent very hard programming errors and
allowing them would essentially defeat the purpose of this package.

### First

[First](https://pkg.go.dev/github.com/charlievieth/panics#First) will return
the first capt

## Immediate panic writing

Exists as a backup and cannot be relied on because of slow writers / loggers
 -->
