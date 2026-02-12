# Self Host Seymour

This repository holds the docker setup for the seymour app, built upon
[temporal](https://temporal.io/), [the seymour api/worker](https://github.com/jdholdren/seymour), and the
[seymour front end](https://github.com/jdholdren/seymour-fe).

## Getting started

The simplest way to get started is to clone this repo (so you can pull updates), but you can also just copy
the docker-compose.yaml and update it manually.

## Configuration

The docker-compose file contains everything necessary to get started, but has a few optional things
that you might want to enable.

### Database

The app uses its own sqlite database in a volume mounted to the host:
```yaml
    volumes:
      - ./data/citadel:/data/citadel
```

That folder should exist, or you can use a [top-level volume declaration](https://docs.docker.com/reference/compose-file/volumes/#example).
The api, worker use the same database, and the temporal service uses a separate one that is currently only within the throwaway volume.

### Claude API Key

To enable prompting features, the environment variable `CLAUDE_API_KEY` must be set in the worker and the api service.

The easiest way is to set that env var yourself, but possibly not something you want to put straight into a docker compose file:

```yaml
  worker:
    image: ghcr.io/jdholdren/seymour-worker:v0.2.0
    environment:
      - DATABASE=/data/citadel/citadel.sqlite
      - TEMPORAL_HOST_PORT=temporal-server:7236
      - CLAUDE_API_KEY={secret here}
```

But ideally you use a [docker compose secret](https://docs.docker.com/compose/how-tos/use-secrets/#single-service-secret-injection):
```yaml
# At the top level
secrets:
  claude_api_key:
    file: ./claude_api_key.txt
# In the services
  worker:
    image: ghcr.io/jdholdren/seymour-worker:v0.2.0
    environment:
      - DATABASE=/data/citadel/citadel.sqlite
      - TEMPORAL_HOST_PORT=temporal-server:7236
      - CLAUDE_API_KEY_FILE=/run/secrets/claude_api_key
    volumes:
      - ./data/citadel:/data/citadel
    depends_on:
      - temporal-server
    secrets:
      - claude_api_key
```

This will mount the secret as a file in the container, and we just need to set the `CLAUDE_API_KEY_FILE` env var
which will load the key on startup and set it to the same field `CLAUDE_API_KEY` would have set.

Here's where you can get an [API Key](https://platform.claude.com/login?returnTo=%2Fsettings%2Fkeys) from Anthropic.
Also consider [workspaces](https://platform.claude.com/docs/en/build-with-claude/workspaces) to segment and manage costs.

## Running

After setting up the docker compose file, run the stack with:

```bash
docker compose up
```
