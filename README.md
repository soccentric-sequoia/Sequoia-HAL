# Sequoia-HAL

## Overview
Sequoia-HAL is the C++ hardware-abstraction and validation library, with one module per hardware area and a test program for each. It also owns the Protobuf/gRPC contracts. The Makefile cross-builds for ARM64 Linux in Docker.

## How it fits
![How Sequoia-HAL fits in](docs/diagrams/system.drawio.svg)

Sequoia-Client builds against its sources and protos. Sequoia-Server and Sequoia-PySDK generate code from its protos, and meta-sequoia packages it into the image.

## Getting started
See [Getting started](docs/getting-started.md).
Background and earlier notes: [overview](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
