# Sequoia-HAL

C++17 hardware abstraction and test library for x86 computers running Linux, optionally with PREEMPT_RT.

Sequoia-HAL has one module per hardware area, such as GPIO, storage or cameras. Each module reads the Linux device files and system interfaces, runs a set of checks and returns results in one common format. Sequoia-Client links the library to test a device. The repository also holds the Protocol Buffer and gRPC definitions that Sequoia-Server and Sequoia-PySDK use.

## Features

- 35 hardware modules, each built as its own library and with its own test program
- One combined library (`acu_full_test`), static and shared
- Four run modes: once, for a fixed time, continuously, or until a condition is met
- 51 module message definitions and two gRPC services in `protos/`
- `hal_server`, a gRPC server that runs the modules on request, with optional TLS
- Real-time helpers for core isolation, thread priority and wake-up jitter (`src/rt_engine.h`)
- DEB and IPK packages

## Status

No test result from a physical board is recorded in this repository. A successful build does not show that a peripheral works. Device paths, drivers and wiring need checking on your own board.

Known gaps:

- **Programs built with `make` do not run on an x86 device.** The container builds 64-bit ARM code. Use the image from meta-sequoia, or build with CMake on an x86 machine (see [On a device](#on-a-device)).
- **Test programs return success even when a check fails.** A passing `make test` only means the programs ran. Read the result tables.
- **Code checks do not run.** The build image has no cppcheck, clang-format or Doxygen, so `make lint`, `make format` and `make doc` fail.
- **No RPM packages.** The build image does not contain `rpmbuild`, so `make docker-package-rpm` fails.
- **16 interfaces are defined but have no module:** `accelerometer`, `analog_input`, `battery`, `bluetooth`, `can_bus`, `emmc`, `i2c`, `mipi_csi`, `mipi_dsi`, `nvme`, `pwm_output`, `rs485`, `rtc`, `sd_card`, `spi`, `uart`.
- **The module list cannot be read by programs.** The entries in `protos/registry/modules.yaml` are inside a comment, so a YAML reader finds none.
- **Some checks come from other boards.** For example, a few look for Hailo accelerators or Raspberry Pi add-on boards.

## Supported hardware

x86 computers with Linux. The checks use general Linux paths, set in `src/platform_sequoia_x86_rt.h`. Real-time checks are only meaningful with a PREEMPT_RT kernel.

## Modules

| Area | Modules |
|---|---|
| Compute and media | `cpu`, `gpu`, `system_memory`, `deep_learning_accelerator`, `vision_accelerator`, `video_encode_decode` |
| Camera, display and audio | `camera_interfaces`, `camera_module3`, `display_interfaces`, `audio_interfaces` |
| Buses and I/O | `gpio`, `communication_interface`, `external_connector`, `serializer_deserializer`, `mcu_interface` |
| Network | `ethernet`, `ethernet_switch` |
| Storage and expansion | `storage`, `usb`, `pcie` |
| Sensors | `environmental`, `imu`, `gnss`, `sense_hat` |
| Power, heat and time | `power_management`, `poe_hat`, `thermal_management`, `clock_and_timing` |
| Safety and system | `watchdog_and_reset`, `functional_safety`, `reliability`, `security_features`, `system_integration`, `software_interface`, `debug_and_development_interfaces` |

Sources are in `src/`, and each module's program is named `test_<module>`, for example `test_gpio`.

## Quick start

You need:

- A Linux host with Docker (usable without `sudo`), GNU Make and Git
- Network access for the first build, which creates the build image

```bash
git clone https://github.com/soccentric-sequoia/Sequoia-HAL.git
cd Sequoia-HAL
make setup    # check Docker, add buildx and ARM64 emulation
make build    # build everything in Docker
make list     # list the built programs
```

Everything is built for 64-bit ARM. On an x86 host this uses emulation, so it is slow. The programs need system libraries at least as new as those in Ubuntu 22.04. Libraries are written to `build/cross/lib/` and programs to `build/cross/bin/`.

## On a device

The Sequoia recipe in meta-sequoia builds the library for the right processor and installs the test programs in `/usr/bin`. On a device with that image:

```bash
test_gpio
```

To build on an x86 Ubuntu machine instead, install the compiler and libraries, then use CMake. This path is not covered by the Makefile or CI, and no result is recorded.

```bash
sudo apt install build-essential cmake ninja-build pkg-config \
  protobuf-compiler protobuf-compiler-grpc libprotobuf-dev libprotoc-dev libgrpc++-dev
cmake -S . -B build/native -G Ninja
cmake --build build/native
./build/native/bin/test_gpio
```

The Makefile also has `deploy-a`, `deploy-b`, `run-a` and `run-b`. They copy the 64-bit ARM programs, so they are not useful for this platform.

Module test programs accept these arguments:

| Arguments | What it does |
|---|---|
| none, or `one-shot` | Run every check once |
| `monitoring [interval_ms]` | Repeat until Ctrl+C |
| `long-term <interval_ms> <duration>` | Repeat for a fixed time, such as `30s` or `2h` |
| `monitor-test <interval_ms> <duration>` | The same, with temperature, clock and memory readings |
| `event <poll_ms> <criteria> [max_duration]` | Report when a condition is met, such as `any-fail` |

The watchdog test opens `/dev/watchdog0`, which can start the watchdog and restart the device. Do not run it on a system you cannot interrupt.

### gRPC server

`hal_server` offers the modules as `hal.HalService`, defined in [protos/hal_service.proto](protos/hal_service.proto). The device needs the gRPC and Protocol Buffers libraries. Give the listen address as the argument:

```bash
hal_server 127.0.0.1:50051
```

Set `HAL_TLS_CERT` and `HAL_TLS_KEY` to use TLS, and `HAL_TLS_CA` to also require client certificates. Configure both before you let other machines connect.

## Use the library

Check out Sequoia-HAL next to your project and add it with CMake, as Sequoia-Client does:

```cmake
find_package(Threads REQUIRED)
add_subdirectory(../Sequoia-HAL hal_build EXCLUDE_FROM_ALL)
target_link_libraries(my_app PRIVATE acu_full_test)
```

Each module has a class, such as `GpioTesting` in `gpio_lib/gpio_lib.h`. Create one and call `runTests(TestMode::SINGLE_SHOT, callback)`; the callback receives the list of results.

### Packages

`make docker-package` writes `sequoia-hal_1.0_arm64.deb` and a matching `.ipk` to `build/cross/`. The IPK file is the same package under another name. Packages contain the libraries, headers, test programs and `hal_server`. They do not list gRPC and Protocol Buffers as dependencies, so install those yourself. They are for 64-bit ARM only.

## Commands

| Command | Purpose |
|---|---|
| `make setup` | Check Docker, add buildx and ARM64 emulation |
| `make build` | Build in Docker |
| `make test` | Build and run all tests in Docker |
| `make list` | List the built programs |
| `make docker-package` | Build the DEB and IPK packages |
| `make ci` | Run the pipeline stages from `.basecamp.yml` |
| `make clean` | Remove `build/` |
| `make help` | List every target |

If you change `docker/Dockerfile`, run `make -C docker build`. The other targets reuse an existing image.

## Testing

```bash
make test
```

This runs every test program with CTest under ARM64 emulation. Most modules need real hardware, so their results only count on a device.

## Repository layout

| Path | Contents |
|---|---|
| `src/` | Modules, shared base classes and platform constants |
| `protos/` | Message and service definitions, module list, gRPC server and client |
| `tests/` | One test program per module |
| `docker/` | Build image |
| `cmake/` | Packaging helpers |

`build/` is created by the build and is not committed.

## How it fits

![How Sequoia-HAL fits in](docs/diagrams/system.drawio.svg)

- [Sequoia-Client](https://github.com/soccentric-sequoia/Sequoia-Client) links the library and runs the modules on the device.
- [Sequoia-Server](https://github.com/soccentric-sequoia/Sequoia-Server) generates its gRPC code from `protos/`.
- [Sequoia-PySDK](https://github.com/soccentric-sequoia/Sequoia-PySDK) generates its Python bindings from `protos/`.
- [meta-sequoia](https://github.com/soccentric-sequoia/meta-sequoia) builds the library into the device image.

## Documentation

- [Getting started](docs/getting-started.md)
- [Overview and earlier notes](docs/overview.md); parts are out of date
- [Interface definitions, and how to add a module](protos/README.md)
- [Changelog](CHANGELOG.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md), not in a public issue.

## License

Dual licensed: AGPL-3.0-only ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
