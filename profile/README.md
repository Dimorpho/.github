<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Dimorpho/.github/main/profile/dimorpho-logo-fond-sombre.svg">
    <img src="https://raw.githubusercontent.com/Dimorpho/.github/main/profile/dimorpho-logo-fond-clair.svg" alt="Dimorpho" width="420">
  </picture>
</p>

<p align="center">An open source panel for containerized servers, hosted by you.</p>

## Status

**Very early development. Nothing is usable yet.**

Everything described on this page is planned, not available.

## What it will do

Dimorpho is a self-hosted panel for servers that run in containers: game servers, and any other type of server. The goal is to let you create, manage and monitor them from a web interface that runs on your own machines.

### Planned features

- **Server management:** create, manage and monitor any type of containerized server from the web interface.
- **Pterodactyl egg support:** import eggs in the `PTDL_v2` JSON format, so existing server configurations can be reused.
- **Add-on system:** install modules that add features to the panel and to the servers.
- **Pterodactyl 2 add-on support:** install add-ons packaged as `.pteroext` files.
- **Dimorpho extensions:** a native extension format designed to be simple to develop for, with official extensions planned for launch.
- **Marketplace (later):** a place to find add-ons and eggs.

## Components

| Repository | Role |
| --- | --- |
| `panel` | The web interface and the API |
| `daemon` | The program installed on each machine to run the server containers (binary: `dimorphod`) |
| `extensions` | The official extensions |
| `eggs` | The official eggs (planned for later) |
| `docs` | The documentation (planned for later) |

## Contributing

The project is just getting started, so ideas and feedback are as welcome as code.

- **Have an idea or a question?** Open an issue in the repository it relates to.
- **Want to write code?** Open an issue first, so the approach can be discussed before you spend time on it.
