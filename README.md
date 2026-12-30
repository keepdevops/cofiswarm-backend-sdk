# cofiswarm-backend-sdk

Go module that defines the shared `InferenceBackend` interface for Cofiswarm inference engines.

Part of [Cofiswarm](https://keepdevops.github.io/cofiswarm-desktop/). Author: Bret Kuhne, Coficube LLC.

## What it does

This repository is a small, self-supporting Go library (not a service or CLI). It exports package [`pkg/backend`](pkg/backend), which is the contract every inference engine is expected to implement:

| Type / API | Role |
|------------|------|
| `InferenceBackend` | Interface: `GenerateStream`, `Embed`, `Health`, `Close` |
| `GenerateRequest` | Prompt, max tokens, temperature, stop sequences, and an `Extra` map |
| `TokenChunk` | One streamed unit; the final chunk has `Done=true` |
| `HealthStatus` | Liveness probe result (`OK`, `Detail`) |
| `DefaultMaxTokens` | `512` — used when `GenerateRequest.MaxTokens` is `0` |

`GenerateStream` takes a context, a request, and an `emit` callback. Implementations call `emit` for each chunk; if `emit` returns an error, streaming should stop and return that error (caller-driven cancellation).

There are no concrete backends in this repo. The unit test uses an in-package stub only to prove the interface is implementable.

## How it fits in Cofiswarm

Cofiswarm’s Go repos are self-supporting modules of a larger Go application. This module is the shared InferenceBackend surface so engines such as llama.cpp, MLX, and vLLM can share one Go contract. A former Python ABC lived here during migration and has been removed; the tree is Go-only now.

## Requirements

- Go **1.25.0** or newer (see `go.mod`)
- No third-party Go dependencies (stdlib only; there is no `go.sum`)

## Install / build

```bash
git clone https://github.com/keepdevops/cofiswarm-backend-sdk.git
cd cofiswarm-backend-sdk
go build ./...
```

`go build ./...` succeeds with no packages outside the stdlib.

As a library dependency in another module:

```bash
go get github.com/keepdevops/cofiswarm-backend-sdk@latest
```

## Usage

Implement `backend.InferenceBackend` in an engine package:

```go
package myengine

import (
	"context"

	"github.com/keepdevops/cofiswarm-backend-sdk/pkg/backend"
)

type Engine struct{}

func (e *Engine) GenerateStream(ctx context.Context, req backend.GenerateRequest, emit func(backend.TokenChunk) error) error {
	max := req.MaxTokens
	if max == 0 {
		max = backend.DefaultMaxTokens
	}
	_ = max
	// stream tokens, then:
	return emit(backend.TokenChunk{Done: true})
}

func (e *Engine) Embed(ctx context.Context, texts []string) ([][]float32, error) {
	return nil, nil
}

func (e *Engine) Health(ctx context.Context) backend.HealthStatus {
	return backend.HealthStatus{OK: true}
}

func (e *Engine) Close() error { return nil }

var _ backend.InferenceBackend = (*Engine)(nil)
```

### Tests (commands run in this environment)

```bash
make test
# equivalent pieces:
./test/scripts/assert-layout.sh backend-sdk
go test ./...
```

`make test` runs the standalone layout check, then `go test ./...`. Both passed here (`TestInterfaceContract` in `pkg/backend`).

## Configuration

The library reads no config, environment variables, state, or log paths.

The test harness keeps an XDG-shaped sandbox under `test/standalone/` (`config/`, `share/`, `state/`, plus `opt/` and `run/`). Sourcing `test/scripts/env.sh` points `XDG_CONFIG_HOME`, `XDG_DATA_HOME`, `XDG_STATE_HOME`, and related `COFISWARM_*` roots at that sandbox; production library code does not use those variables.

## Status / limitations

- **Interface-only.** No llama.cpp, MLX, vLLM, or other engine implementation ships here.
- **No binary / `cmd/`.** `go build ./...` compiles the library packages only.
- **Consumers not wired in sibling infer repos yet.** Checked `go.mod` on `cofiswarm-infer-llama`, `cofiswarm-infer-mlx`, and `cofiswarm-infer-vllm`: they require `cofiswarm-observer-sdk`, not this module.
- **Layout sandbox is structural.** `assert-layout.sh` only checks that the `backend-sdk` role directories exist under `test/standalone/`; it does not exercise inference.
- **No CI workflow** in this repository (the Actions workflow was removed earlier).
- Stub backend exists only in `backend_test.go` for contract coverage.

## License

Apache License 2.0. See [LICENSE](LICENSE).

Copyright 2026 Bret Kuhne, Coficube LLC.
