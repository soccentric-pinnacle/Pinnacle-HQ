# Getting started

## Prerequisites

- Docker, Python 3 and Node.js (`make doctor` checks them).

## Build

```bash
make install
make build
```

## Run

```bash
make run
make stop
```

## Test

```bash
make test
make lint
```

## Troubleshooting

- With `make run`, use the LAN IP for the web UI; mixing it with `localhost` splits the login session.
