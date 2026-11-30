# signotec-stpadserver-bridge

> Copyright © 2026 Florian Hesse / [Comnic-IT](https://comnic-it.de) · License: MIT (see [`LICENSE`](LICENSE))

Docker image that runs signoPAD-API/Web 3.5.0 (Windows build) under Wine
on a Linux host. The Linux server then acts as a central WSS endpoint for a
LAN-connected signotec pad (Sigma / Omega / Gamma / Delta / Alpha / Zeta).

Browser clients talk HTTPS/WSS to a TLS-terminating reverse proxy of your
choice (Apache, Nginx, Caddy, …). The proxy forwards WS traffic into the
container, and the container speaks TCP/IP to the pad on the LAN.

## Why not the official Linux build?

signotec also ships `signoPAD-API/Web` for Linux
(`signoPAD-API_Web_Linux_3.5.0.zip`), but that build only implements
Default mode. Default mode can capture a signature but cannot display a
PDF on the pad, so the signer only sees a bare "please sign" screen. For
a large Delta 10.1, showing the document is the main reason to buy it.

The Windows build of `signoPAD-API/Web` implements the full API mode:
load a PDF onto the pad, scroll, and sign directly on the document.

This image packs the Windows build into an Ubuntu + Wine container that
runs on the Linux server. In hands-on testing every relevant command
worked: `searchForPads(IP=...)`, `Device.open`, `Pdf.load`,
`Display.setPDF`, `Signature.confirm`, `Signature.saveAsStream`.

## Build & run

The host only needs `docker`. The Dockerfile downloads and extracts the
signotec installer itself.

```bash
docker build -t signotec-stpadserver:wine .

# manual one-shot run (host network so the container can reach the pad LAN)
docker run --rm --network host signotec-stpadserver:wine 0.0.0.0 49494
```

To set up everything at once, including systemd and the Apache reverse proxy:

```bash
sudo bash install.sh
```

`install.sh` injects the reverse-proxy snippet into an existing Apache SSL
vhost. By default this is `/etc/apache2/sites-enabled/default-ssl.conf`.
If your vhost lives in a different file, set `APACHE_SITE`:

```bash
sudo APACHE_SITE=/etc/apache2/sites-enabled/my-site-ssl.conf bash install.sh
```

If the file does not exist, the script skips the snippet and prints a
warning. `SIGNOTEC_IMAGE_TAG` changes the image tag (default
`signotec-stpadserver:wine`); the systemd unit is installed with the same tag.

## What happens during `docker build`

The Dockerfile has two stages:

* Stage 1 (extract) downloads
  `signotec_signoPAD-API_Web_3.5.0.exe` from
  [downloads.signotec.com](https://downloads.signotec.com/signoPAD-API_Web/),
  briefly runs the InstallShield wrapper under Wine to get the inner
  MSI, then unpacks `MSI → Data1.cab → flat binary list`. The repo
  contains no signotec binaries; every build fetches them from the
  vendor.
* Stage 2 (runtime) is Ubuntu 22.04 Jammy + Wine 32/64 + the
  extracted binaries. `WINEDLLOVERRIDES` makes Wine load the native
  MSVC runtime DLLs that ship with signotec, because their Boost.Asio uses
  `?_Throw_Cpp_error@std`, which Wine's own `msvcp140` stub lacks.

By default the container listens on `0.0.0.0:49494` and speaks plain WS
without TLS. Apache or Nginx handles TLS with your existing certificate.

## TLS reverse proxy

Example snippet for an Apache 2 SSL vhost (see
[`apache/ssl-signotec.snippet`](apache/ssl-signotec.snippet)):

```apache
ProxyPass        /signotec-ws/ ws://127.0.0.1:49494/
ProxyPassReverse /signotec-ws/ ws://127.0.0.1:49494/
```

Browsers then connect to `wss://<host>/signotec-ws/` with your own TLS
certificate and origin. This works for multiple hostnames or IPs
without reconfiguring the pad server.

## Client-side code

The browser loads signotec's official `STPadServerLib-3.5.0.js` and
connects through the TLS endpoint. For the JavaScript code this behaves
the same as a station PC with a USB-attached pad: same API mode, same
`Pdf.load` + `Display.setPDF` flow.

## Operations

```bash
docker ps --filter name=signotec-stpadserver
journalctl -u signotec-stpadserver -f
sudo systemctl restart signotec-stpadserver
```

## Files

| File                                          | Purpose                                          |
|-----------------------------------------------|--------------------------------------------------|
| `Dockerfile`                                  | Multi-stage build: extract installer + runtime   |
| `wine-entrypoint.sh`                          | Wine prefix init + server start                  |
| `systemd/signotec-stpadserver.service`        | systemd unit for auto-start                      |
| `apache/ssl-signotec.snippet`                 | Example reverse-proxy snippet for Apache         |
| `install.sh`                                  | Full setup script (sudo)                         |

## License

Code in this repository: MIT, © 2026 Florian Hesse / Comnic-IT
(https://comnic-it.de).

The signotec binaries fetched at build time belong to
[signotec GmbH](https://www.signotec.com) and are subject to their own
license terms. They are not stored in this repo; every build downloads
them from the signotec download portal.
