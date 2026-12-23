# age

Ephemeral encryption utility for server-side backups.

## Build

```sh
docker build -t local/age:1.4.0 .
```

## Usage

```sh
docker run --rm -i \
  --network none \
  --read-only \
  --cap-drop ALL \
  --security-opt no-new-privileges:true \
  --pids-limit 32 \
  --memory 128m \
  local/age:1.4.0 --version
```

## Security/Hardening

- Runs as UID/GID 65534.
- Requires no network access at runtime.
- Receives plaintext through standard input.
- Returns encrypted data through standard output.
- Only public recipients are provided to the container.
- Private identities are kept off the VPS.

## Maintenance

Need to review the Void Linux base image digest and age package version periodically => solution to be implemented.
Rebuild and test before deployment.

Note: Void Linux is a rolling distribution. Historical package versions may become unavailable from its repositories.
