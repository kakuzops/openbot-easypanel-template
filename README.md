# OpenBot EasyPanel template

This directory contains an EasyPanel template for the official OpenBot Docker image.

The default EasyPanel service name is `openbotV2`.

## Included

- Official image: `ghcr.io/openbot-hub/openbot:latest`
- Automatically follows the latest published OpenBot release when redeployed
- Persistent named volume mounted at `/data`
- `SYS_ADMIN` capability required by the Electron sandbox
- No domain or public port, matching OpenBot's Docker documentation

## Important seccomp limitation

OpenBot's upstream Docker instructions also require `seccomp.json` because the
Electron sandbox creates Linux user namespaces. The current EasyPanel template
service schema supports `capAdd`, volumes, and resources, but does not expose a
custom Docker `security_opt`/seccomp profile. Therefore, this template is the
best native EasyPanel definition, but the container may stop on hosts whose
default Docker seccomp profile blocks those namespaces.

For a fully faithful deployment, use the upstream Compose files from the
OpenBot repository (`docker/compose.yaml` and `docker/seccomp.json`) as an
EasyPanel Compose service, or apply the upstream seccomp profile to the
generated service through Docker administration on the host.

## After deployment

Open the service Shell in EasyPanel and run:

```sh
openbot login
```

For delegated setup:

```sh
openbot login --claim
```

To connect a phone:

```sh
openbot mobile-connect
```

OpenBot is accessed from the desktop app, iPhone app, or `https://openbot.run/app`.
