# Getting started with Sequoia-HAL

## Prerequisites
Docker usable without sudo, with ARM64 emulation (set up by `make setup`).

## Build
```bash
make setup
make build
```

## Run
Deploy to a test device and run the module programs (`IP_A`/`IP_B`, `HAL_SSH_USER`, `HAL_SSH_PASS`):

```bash
make run-a
```

## Test
```bash
make test       # CTest under ARM64 emulation
make cppcheck
```

## Troubleshooting
- Hardware access depends on the target's drivers and permissions; a host build does not verify it.
- The old README mentions `make run`, which the Makefile does not define. Use `make run-a` or `make run-b`.
