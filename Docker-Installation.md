# 📦 Docker Installation

> [!TIP]
> Running on `arm64` or `arm`? Don't worry, the image is multiarch and has you covered!

This image is automatically built by [our CI](https://github.com/whiteout-project/bot/actions/workflows/docker.yml) on every release. 

## Docker / Docker Desktop

1. **⬇️ Pull the Docker Image:**
   -    `docker pull ghcr.io/whiteout-project/bot:latest`

2. **▶️ Run the Docker Container:**
   -    `docker run -e DISCORD_BOT_TOKEN=<your discord bot token> ghcr.io/whiteout-project/bot:latest`

## Docker Compose

1. **⬇️ Download `docker-compose.yml`:**
   -    [docker-compose.yml](https://github.com/whiteout-project/bot/blob/main/docker/docker-compose.yml)

2. **⚙️ Configure Bot Token:**
   -   In `docker-compose.yml`, set the `DISCORD_BOT_TOKEN` value as your token.

3. **▶️ Run the Docker Container:**
   -   In the same directory as `docker-compose.yml`, run:
   -   `docker compose up`

# 🚩 Optional Flags

Unlike a local install, the docker container does not (yet) support custom flags. The script is run with the `--autoupdate` flag and is not changeable at the moment. If you would like to run the bot with custom flags, you can change the flags you want in [bootstrap.sh](https://github.com/whiteout-project/bot/blob/main/docker/bootstrap.sh) and build the container yourself.