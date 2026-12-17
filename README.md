# MCP for TestRail Server: Getting Started

This article takes you from nothing to an agent talking to your TestRail Server through the MCP server. It takes about ten minutes. Replace `https://testrail.corp.example` with the URL of your TestRail Server instance as the container will reach it, including the path if TestRail is mounted under one (for example `https://testrail.corp.example/testrail`).

## 1. Prepare TestRail

1. Make sure the TestRail API is enabled: Administration, Site Settings, API, "Enable API".
2. Every user who will connect an agent generates an API key on their My Settings page, API Keys tab. The MCP server never stores keys: each request carries the user's email and key, and TestRail applies that user's permissions.

## 2. Load the image

The image comes as a download, one file per CPU architecture, each with a checksum file next to it:

| File                                                  | For                                     |
| ----------------------------------------------------- | --------------------------------------- |
| `testrail-mcp-0.6.0-linux-amd64.tar.gz`         | Most Linux servers and Intel machines   |
| `testrail-mcp-0.6.0-linux-arm64.tar.gz`         | ARM servers and Macs with Apple silicon |
| `testrail-mcp-0.6.0-linux-<arch>.tar.gz.sha256` | The checksum of the file beside it      |

`uname -m` on the Docker host tells you which one you need: `x86_64` is `amd64`; `aarch64` or `arm64` is `arm64`. Download that file and its `.sha256` into the same folder, check that the download is intact, and load it into Docker:

```zsh
sha256sum -c testrail-mcp-0.6.0-linux-amd64.tar.gz.sha256   # macOS: shasum -a 256 -c ...
docker load -i testrail-mcp-0.6.0-linux-amd64.tar.gz
```

`docker load` prints the two tags the image carries, `testrail/mcp:0.6.0` and `testrail/mcp:0.6`. Nothing is downloaded from a registry: Docker Compose, in the next step, runs the image you loaded.

## 3. Start the server with Docker Compose

The image is the server itself. How Docker runs it (the port, the restart policy, your settings) comes in a second, small download: the compose bundle, a public GitHub repository with a `docker-compose.yml`, an `.env.example` and this documentation. It holds no image and needs no login. If you are reading this article in the bundle, as its `README.md` or in its `docs` folder, you already have it.

1. Get the bundle for release `0.6.0`, the same release as the image you loaded, into a folder on the Docker host. With git:

   ```zsh
   git clone --branch v0.6.0 https://github.com/sembi-oss/testrail-mcp-docker.git
   cd testrail-mcp-docker
   ```

   Without git, download <https://github.com/sembi-oss/testrail-mcp-docker/archive/refs/tags/v0.6.0.zip>, unpack it and change into the folder it creates. The bundle's release tags carry a `v` in front of the image's version (`v0.6.0` for image `0.6.0`). The bundle and the image must come from the same release: its `docker-compose.yml` runs `testrail/mcp:0.6`, and a bundle from another release line would look for a tag you have not loaded.

2. In that folder, copy `.env.example` to `.env` and set `TESTRAIL_ON_PREM_INSTANCE` to your instance URL:

   ```zsh
   cp .env.example .env
   # then edit .env: TESTRAIL_ON_PREM_INSTANCE=https://testrail.corp.example
   ```

   That is the only required setting. The other entries in `.env.example` are optional and described in the Configuration article. You do not pick an image version: `docker-compose.yml` already runs `testrail/mcp:0.6`, one of the two tags you loaded.

3. Start it, from the same folder:

```zsh
docker compose up -d
docker compose logs -f
```

The log shows one line when the server is ready:

```
TestRail MCP starting in on-prem mode: instance https://testrail.corp.example, API key auth only
```

With `TESTRAIL_ON_PREM_READ_ONLY=true` in `.env`, the line ends with `, read-only for every connection` (see Configuration, Access tiers).

If Compose answers `pull access denied for testrail/mcp` instead, it did not find the loaded image under the tag it expects, so it tried to download it: run `docker image ls testrail/mcp` and check that the `0.6` tag in `docker-compose.yml` is listed, or load the image again (step 2).

Without Compose, the equivalent `docker run` is:

```zsh
docker run -d --name testrail-mcp --restart unless-stopped \
  --read-only --cap-drop ALL --security-opt no-new-privileges:true \
  -p 8000:8000 \
  -e TESTRAIL_ON_PREM_INSTANCE=https://testrail.corp.example \
  testrail/mcp:0.6.0
```

## 4. Check that it runs

```zsh
curl http://localhost:8000/health
```

answers `200`. Then open `http://<server-host>:8000/` in a browser: the documentation page shows your instance URL in its form, already filled in and read-only.

If the container exits instead, `docker compose logs` tells you why. The two startup errors are a missing or malformed `TESTRAIL_ON_PREM_INSTANCE`; see Upgrading and troubleshooting.

## 5. Connect an agent

The documentation page at the server's root URL is the place to do this, because it generates the exact command for your instance and server address:

1. Choose read-only or read-write access. Read-only adds `mode=read-only` to the snippets, so the agent can read TestRail data but not change it. The page doesn't offer this choice when the server is set up read-only for everyone (see Configuration, Access tiers).
2. Enter your TestRail email and API key in the form. They stay in the browser; the page only uses them to fill in the snippets below it.
3. Pick your MCP host (Claude Code, Claude Desktop, Codex CLI, Cursor, GitHub Copilot in VS Code, Zed, Windsurf, or a generic MCP host).
4. Run the command or paste the configuration it shows.

For Claude Code, for example, the page produces a command of this shape:

```zsh
claude mcp add testrail "http://<server-host>:8000/mcp?INSTANCE-URL=https://testrail.corp.example" \
  --transport http --scope user \
  --header "Authorization: Basic <base64 of email:api-key>"
```

Run `claude mcp list` to confirm it shows as connected, then ask the agent something simple such as "list my TestRail projects".

**At this point, API keys cross your network unencrypted.** The server answers on port 8000 on every network interface of this host, over plain HTTP. Every request your agent sends carries `Authorization: Basic …`, which is only base64 of your email and API key: anyone who can see that traffic can decode it and act in TestRail as you. Docker opens published ports with its own firewall rules, so a host firewall such as `ufw` or `firewalld` does not close this port. Only use it this way on a test machine, and do step 6 before anyone else connects.

## 6. Put it behind TLS (required before real use)

The server has no TLS of its own, so your reverse proxy is what keeps API keys off the network in readable form. Make both changes:

1. Publish the server through your reverse proxy with TLS, and have the proxy forward the `X-Forwarded-Proto` and `X-Forwarded-Host` headers so the documentation page generates `https://` URLs. The Configuration article has a sample proxy block.
2. Close the plain-HTTP port to everything but the proxy. With the proxy on the same host, change the `ports` entry in `docker-compose.yml` to `"127.0.0.1:${TESTRAIL_MCP_PORT:-8000}:8000"` (with `docker run`, `-p 127.0.0.1:8000:8000`) and restart the container. If the proxy runs on another host, restrict the port to the proxy with a network firewall instead. Skipping this leaves the open port accepting API keys over plain HTTP, proxy or not.

Then reconnect each agent with the `https://` command the documentation page now shows. To check: from another machine, `curl http://<server-host>:8000/health` should fail to connect, and `curl https://<proxy-host>/health` should answer `200`.

## More documentation

- [MCP for TestRail Server: Overview](docs/01-overview.md)
- [MCP for TestRail Server: Configuration](docs/03-configuration.md)
- [MCP for TestRail Server: Upgrading and Troubleshooting](docs/04-upgrading-and-troubleshooting.md)
