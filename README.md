# Pinnacle-HQ

## Overview

Pinnacle-HQ is the cloud-side fleet management application for Pinnacle devices. It has a Python API and gRPC agent gateway, a web front end and PostgreSQL migrations, with local services run through Docker Compose.

## How it fits

![How Pinnacle-HQ fits in](docs/diagrams/system.drawio.svg)

No direct connection to another Pinnacle repository was confirmed, so it is unconnected in the diagram. Its gateway serves its own `AgentLink` protocol, and no client of it was found in the other repositories.

## Getting started

See [Getting started](docs/getting-started.md).
Project background: [overview.md](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
