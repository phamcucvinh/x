# Medusa

A speedy, parallel, and modular network login brute-forcer.

## Overview

Medusa is a command-line tool designed to perform fast, parallel brute-force attacks against various network services.

## Supported Protocols

- FTP
- HTTP / HTTP-Digest
- CVS
- AFP
- and more via modular `.mod` files

## Project Structure

```
src/
├── medusa.c              # Main entry point
├── medusa.h              # Core headers
├── medusa-net.c/h        # Network handling
├── medusa-thread-pool.c/h # Thread pool
├── medusa-thread-ssl.c/h  # SSL support
├── medusa-trace.c/h      # Logging & tracing
├── medusa-utils.c/h      # Utility functions
├── modsrc/               # Protocol modules
└── test/                 # Test files
```

## Build

```bash
make
```

## Usage

```bash
./medusa -h <host> -u <user> -P <wordlist> -M <module>
```

## License

Open source. See source files for license details.
