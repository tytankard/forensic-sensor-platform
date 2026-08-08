# Forensic Sensor Platform

The Forensic Sensor Platform is a hardware-enhanced Digital Forensics and Incident Response (DFIR) platform intended to provide independent awareness of the digital environment surrounding a forensic investigation.

The platform is designed to support:

* Digital scene awareness
* Acquisition environment monitoring
* Digital asset discovery

The platform is being developed with a Rust-first architecture. The production platform will use Rust for core services, sensor integration, observation handling, storage, correlation and the platform CLI.

Python may be used for research, experimentation, analysis and algorithm prototyping, but the production appliance should not depend on Python.

## Development Environment

The primary development environment is:

* Windows PC
* WSL2
* Ubuntu 24.04
* VS Code with Remote - WSL
* Rust stable toolchain
* Cargo
* Git

The Git repository and Rust development environment reside inside the WSL Linux filesystem.

The Raspberry Pi hardware environment is a separate target and test environment and is not required for basic development.

## Building

From the project directory:

```bash
cargo build
```

## Running

```bash
cargo run
```

## Testing

```bash
cargo test
```

## Formatting

Check formatting:

```bash
cargo fmt --check
```

Apply formatting:

```bash
cargo fmt
```

## Linting

Run Clippy:

```bash
cargo clippy
```

## Current Development Status

The project is currently in the initial development and foundation phase.

The current implementation contains only the basic Rust application and development infrastructure. Sensor implementations, observation processing, storage, correlation and hardware integration will be introduced incrementally in later development blocks.
