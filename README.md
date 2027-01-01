<!-- markdownlint-disable-next-line -->
![marketing_assets_banner](https://github.com/user-attachments/assets/b8b4ae5c-06bb-46a7-8d94-903a04595036)
[![GitHub License](https://img.shields.io/github/license/indifferentbroccoli/astroneer-server-docker?style=for-the-badge&color=6aa84f)](https://github.com/indifferentbroccoli/astroneer-server-docker/blob/main/LICENSE)
[![GitHub Release](https://img.shields.io/github/v/release/indifferentbroccoli/astroneer-server-docker?style=for-the-badge&color=6aa84f)](https://github.com/indifferentbroccoli/astroneer-server-docker/releases)
[![GitHub Repo stars](https://img.shields.io/github/stars/indifferentbroccoli/astroneer-server-docker?style=for-the-badge&color=6aa84f)](https://github.com/indifferentbroccoli/astroneer-server-docker)
[![Discord](https://img.shields.io/discord/798321161082896395?style=for-the-badge&label=Discord&labelColor=5865F2&color=6aa84f)](https://discord.gg/indifferentbroccoli)
[![Docker Pulls](https://img.shields.io/docker/pulls/indifferentbroccoli/astroneer-server-docker?style=for-the-badge&color=6aa84f)](https://hub.docker.com/r/indifferentbroccoli/astroneer-server-docker)

Game server hosting

Fast RAM, high-speed internet

Eat lag for breakfast

[Try our Astroneer server hosting free for 2 days!](https://indifferentbroccoli.com/astroneer-server-hosting)

## Astroneer Dedicated Server Docker

A Docker container for running an Astroneer dedicated server. Server files are downloaded with [DepotDownloader](https://github.com/SteamRE/DepotDownloader).

The server binary is Windows-only and runs via Wine.

## Server Requirements

| Resource | Minimum | Recommended |
|----------|---------|-------------|
| CPU      | 2 cores | 4+ cores    |
| RAM      | 8GB     | 16GB         |
| Storage  | 15GB    | 20GB        |

## How to use

Copy `.env.example` to a new file called `.env` and fill in the required settings. Then use either `docker compose` or `docker run`. If you previously edited `.env.example` directly, copy your settings into `.env`; the supplied Compose file now reads `.env`.

> [!IMPORTANT]
> The server runs as user and group 1000, not root. The folder you mount must be owned by that user, for example `sudo chown -R 1000:1000 ./server-files`.
> To use a different id, set `user: "1001:1001"` in docker compose or `--user 1001:1001` with docker run, and give your folder to that id instead.

### Docker compose

```yaml
services:
  astroneer:
    platform: linux/amd64
    image: indifferentbroccoli/astroneer-server-docker
    restart: unless-stopped
    container_name: astroneer
    stop_grace_period: 30s
    ports:
      - "${GAME_PORT:-8777}:${GAME_PORT:-8777}/udp"
    env_file:
      - .env
    environment:
      GAME_PORT: "${GAME_PORT:-8777}"
    volumes:
      - ./server-files:/data/server-files
```

Then run:

```bash
docker compose up -d
```

To use a different game port, set it in `.env`, for example:

```dotenv
GAME_PORT=9000
```

Run `docker compose up -d` again to apply the change and recreate the container with the new port. Use `docker compose up -d --build` when testing local changes to the image or scripts. `docker compose restart` does not update the container environment or published ports. A `GAME_PORT` set in your shell overrides the value in `.env` for Compose.

### Docker Run

```bash
docker run -d \
    --restart unless-stopped \
    --name astroneer \
    --stop-timeout 30 \
    -p 8777:8777/udp \
    --env-file .env \
    -v ./server-files:/data/server-files \
    indifferentbroccoli/astroneer-server-docker
```

For example, to use port 9000 with `docker run`:

```bash
docker run -d \
    --restart unless-stopped \
    --name astroneer \
    --stop-timeout 30 \
    -p 9000:9000/udp \
    --env-file .env \
    -e GAME_PORT=9000 \
    -v ./server-files:/data/server-files \
    indifferentbroccoli/astroneer-server-docker
```

`--env-file` passes settings to the container; it does not substitute values into `-p`. Set the published port to match `GAME_PORT`. The explicit `-e` in this example overrides any `GAME_PORT` in `.env`.

## Environment Variables

| Variable          | Default                                    | Info                                                                          |
|-------------------|--------------------------------------------|-------------------------------------------------------------------------------|
| SERVER_NAME       | Indifferent Broccoli Astroneer Server | Name shown in the server browser                                              |
| GAME_PORT         | 8777 | UDP game port, a decimal number from 1 through 65535 |
| SERVER_PASSWORD   |                                    | Password required to join. Leave empty for no password                        |
| SERVER_FPS                  | 60.000000                                   | Game ticks per second. This defaults at 30, we recommend 60 and set it to that as a default.                                                                               |
| PUBLIC_IP                  |                                    | **REQUIRED** Public IP that others will use to find the server.                                                                              |
| OWNER_NAME                           |                                    | **REQUIRED** Steam username of the owner/admin of the server.                                                                                                                                             |
| MAX_PLAYERS       | 8                                          | Maximum number of players                                                     |
| UPDATE_ON_START   | false                                       | Download and validate server files on every startup. Set to `false` to skip   |
| STEAM_BRANCH      | public                                     | Steam branch to install                                                       |
| BACKUPS_TO_KEEP   | 2                                          | Number of world backups taken on startup to keep                              |

## Port Forwarding

Forward the selected game UDP port to your server. The default is `8777/udp`; for `GAME_PORT=9000`, forward `9000/udp`.

### Console Output
> [!IMPORTANT]  
> The Astroneer Dedicated Server does not output any logs or console information. 


## Support

For issues and questions:
* GitHub Issues: [Report an issue](https://github.com/indifferentbroccoli/astroneer-server-docker/issues)
* Game Server Hosting: [indifferentbroccoli.com](https://indifferentbroccoli.com)
-->
