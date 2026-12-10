# UK Travel API (Covid)

Website to show the countries in which you're allowed to visit during covid mapped.

Two small Go services written in 2021. `APIServer` scrapes the GOV.UK page that listed the red, amber and green countries for entering England and serves the lists as JSON. `WebServer` is a personal portfolio site (home, about, projects, social pages) with a `/travel` page that draws the three lists on a Google GeoChart world map in red, amber and green.

## How it works

```mermaid
flowchart LR
    gov[GOV.UK red/amber/green guidance page] -->|scraped with Colly| api[APIServer :8080]
    api -->|GET /all as JSON| web[WebServer :443]
    web -->|/travel page| map[Google GeoChart in the browser]
```

- `APIServer` exposes `GET /all`, `/red`, `/amber` and `/green`. Every request scrapes the GOV.UK page again; there is no caching. Country names are mostly passed through as-is, with a few mapped to ISO codes so the map recognises them.
- `WebServer` serves the HTML templates in `WebServer/templates` and static files over HTTPS on port 443. The `/travel` page fetches `http://api:8080/all`, so the hostname `api` must resolve to the API server. That only works out of the box under Docker Compose.
- Both `main.go` files declare command-line flags (ports, IPs, certificate paths) but never call `flag.Parse()`, so the flags have no effect and the defaults are always used.

## Requirements

- Docker with Docker Compose (recommended), or Go to build each service directly
- A TLS certificate and key for the web server at `WebServer/certs/certificate.crt` and `WebServer/certs/private.key`. The `certs` folders are gitignored, so you need to create them yourself.

## Running

Untested since 2021. The scraper depends on the 2021 layout of a GOV.UK page, so it will most likely return empty lists now.

### With Docker Compose

From the root of the repository, create a self-signed certificate, then build and start both services:

```
mkdir -p WebServer/certs
openssl req -x509 -newkey rsa:2048 -nodes -days 365 -subj "/CN=localhost" \
  -keyout WebServer/certs/private.key -out WebServer/certs/certificate.crt
docker compose up --build
```

Then open `https://localhost/travel` and accept the certificate warning. The API is also published on `http://localhost:8080/all`.

### Building with Go

You'll need Go, see https://golang.org/doc/install. From the root of the repository:

```
cd APIServer && go build -o apiserver . && ./apiserver
```

Open another terminal and go back to the root of the repository. The web server must be run from inside `WebServer` so it can find `templates`, `static` and `certs`:

```
cd WebServer && go build -o webserver . && ./webserver
```

On Windows the binaries are `apiserver.exe` and `webserver.exe`. The web server listens on port 443, which needs elevated privileges on Linux. Run this way, the `/travel` page fails unless `api` resolves to the machine running the API server (for example via a hosts file entry).

## Status

Archived. Built in 2021 while the UK used a red/amber/green list for international travel; that system was withdrawn later in 2021, so the project has nothing left to show.
