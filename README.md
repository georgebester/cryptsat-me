# cryptsat-me

KeePassXC running in Docker via [jlesage/keepassxc](https://github.com/jlesage/docker-keepassxc), accessed through a browser (noVNC).

## Setup

1. Clone the repo:
   ```bash
   git clone git@github.com:georgebester/cryptsat-me.git
   cd cryptsat-me
   ```

2. Copy the example env file and edit it with your paths:
   ```bash
   cp .env.example .env
   nano .env
   ```

3. Start it:
   ```bash
   docker compose up -d
   ```

4. Open `http://localhost:3001` (or whatever `HOST_PORT` you set).

## Configuration

All host-specific config lives in `.env` (gitignored):

| Variable          | What it does                                  |
|-------------------|-----------------------------------------------|
| `TZ`              | Container timezone                            |
| `HOST_PORT`       | Port on the host to reach the web UI          |
| `DISPLAY_WIDTH`   | noVNC viewport width (lower = bigger on screen) |
| `DISPLAY_HEIGHT`  | noVNC viewport height                         |
| `QT_SCALE_FACTOR` | KeePassXC's internal UI scaling               |
| `CONFIG_PATH`     | Host directory for KeePassXC config           |
| `PASSWORDS_PATH`  | Host directory holding your `.kdbx` (mounted read-only) |

## Notes

- `PASSWORDS_PATH` is mounted **read-only** inside the container.
- HTTPS is disabled (`SECURE_CONNECTION=0`) because the self-signed cert breaks the login form in some browsers.
- If the UI is too small, lower `DISPLAY_WIDTH`/`HEIGHT` or open the noVNC side panel (hover the left edge of the page) for fit-to-window.
