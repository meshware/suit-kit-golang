# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

suit-kit-golang is a Go utility library (module: `github.com/meshware/suit-kit-golang`) providing reusable infrastructure components. Requires Go 1.18+ for generics support.

## Build and Test Commands

```bash
# Build all packages
go build ./...

# Run all tests
go test ./...

# Run tests for a specific package
go test ./pkg/event/...
go test ./pkg/task/...

# Run a single test by name
go test -run TestPublisher ./pkg/event/
go test -run TestTimeScheduler ./pkg/task/

# Run tests with verbose output
go test -v ./...

# Check for compilation errors
go vet ./...
```

## Architecture

The library is organized under `pkg/` with these packages:

### event - Local Event Bus
Generic publish-subscribe event system using Go generics (`Event` interface constraint).

- **Event**: Interface with `GetSource()` and `GetTarget()` methods. `AbstractEvent` provides base implementation.
- **EventBus**: Factory for obtaining named publishers grouped by category.
- **Publisher**: Manages event handlers and dispatches events through a `Dispatcher` queue.
- **Dispatcher**: Channel-based message queue with configurable capacity and timeout.
- **EventHandler**: Handler interface with `PredicateEventHandler` for conditional dispatch.
- Events with a non-nil `Target` are routed to the specific handler; nil-target events broadcast to all handlers.

### lifecycle - Component Lifecycle Interfaces
Defines lifecycle contracts used by event publishers and other components:
- `Init`: `Init(ctx context.Context) error`
- `Start`: `Start(ctx context.Context) error`
- `Stop`: `Stop(ctx context.Context) error`
- `Full`: Combines Init + Start + Stop

### task - Time Wheel Scheduler
High-performance timer implementation using a hierarchical time wheel algorithm:
- **TimeScheduler**: Main scheduler with configurable tick interval, wheel size, and worker threads.
- **TimeTask/DelegateTask**: Task abstraction for scheduled execution.
- **DelayTask**: Convenience for relative-time scheduling (delay from now).
- **Timeout**: Cancel/expire interface for scheduled tasks.
- All times are in Unix milliseconds. The scheduler uses channels for task queuing and supports cancellation.

### log - Structured Logging
Zap-based logging with rotation support:
- Configured via Viper (`log.level`, `log.development`, `log.maxAge`, etc.)
- Supports file rotation via lumberjack or file-rotatelogs
- Global singleton pattern: `log.Default()`, `log.ReplaceDefault()`
- Both structured (`Logger`) and sugared (`SugaredLogger`) APIs available

### signals - OS Signal Handling
Platform-specific signal handling (SIGTERM/SIGINT on POSIX, similar on Windows):
- `SetupSignalHandler()`: Returns a channel closed on first signal; exits on second.
- `NewContext()`: Returns a `context.Context` that cancels on shutdown signals.

### network - Network Utilities
- `GetLocalIP()`: Discovers local IP, preferring private addresses.
- `MatchIP()`: Pattern matching for IP addresses with CIDR and range support.
- `ListenOnTCPRandomPort/ListenOnUDPRandomPort`: Random port binding.
- Host address composition helpers (`HostAddress`, `WSHostAddress`, etc.)

### collection - Data Structures
- **HashSet[T]**: Thread-safe generic set implementation using `sync.RWMutex`.

### encoding - Serialization Helpers
- **yaml**: YAML config file loading and marshaling (`LoadYMLConfig`, `UnmarshalYMLConfig`).
- **json**: Placeholder package (currently empty).

### utils - String Utilities
- `IsNilOrEmpty(*string)`: Checks nil pointer or empty/whitespace string.
- `IsEmptyOrBlank(string)`: Checks empty or whitespace-only string.
- `StringPtr(string)`: Creates string pointer.
- `String(*string)`: Dereferences pointer with nil-safe default.

## Key Dependencies

- `go.uber.org/zap`: Structured logging
- `github.com/spf13/viper`: Configuration management
- `gopkg.in/natefinsh/lumberjack.v2` / `github.com/lestrrat-go/file-rotatelogs`: Log rotation
- `github.com/pkg/errors`: Error wrapping with stack traces

## Conventions

- Generic type constraints use `[T Event]` pattern for event-related types.
- Thread safety is explicit: `sync.RWMutex` for collections, `sync/atomic` for state flags.
- Chinese comments exist in some files (e.g., lifecycle, event packages).
- Apache License 2.0 headers on files derived from Apache projects (network, collection, encoding).
