<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Dimorpho/.github/main/profile/dimorpho-logo-fond-sombre.svg">
    <img src="https://raw.githubusercontent.com/Dimorpho/.github/main/profile/dimorpho-logo-fond-clair.svg" alt="Dimorpho" width="420">
  </picture>
</p>

<p align="center">An open source panel to manage servers and applications in Docker, hosted by you.</p>

## Status

**Early development.** No version is published yet, and nothing is ready for production. Each part is built and tested on its own; they do not work together yet.

## Repositories

| Repository | Role | Today |
| --- | --- | --- |
| [`panel`](https://github.com/Dimorpho/panel) | The web interface and the API | Accounts, sign-in, machines with their ports, eggs, a live list of the servers, and extensions, with a provisional SDK, work. By the API, a server can be created, started, stopped, installed again and deleted on its machine. |
| [`daemon`](https://github.com/Dimorpho/daemon) | `dimorphod`, the program installed on each machine to host the servers | Runs servers with limits, a live console, files and SFTP, tested with a simulated panel. Backups are planned. |
| [`website`](https://github.com/Dimorpho/website) | The public site, the documentation and the community catalog | Pages, documentation, accounts and a signed catalog of eggs work. Extensions in the catalog are planned. |

The README of each repository lists exactly what works.

## Planned

This is what Dimorpho is being built to do:

- **Servers:** create them from an egg or a standard Docker image, then manage their console, files, databases, scheduled tasks and backups.
- **Machines:** add as many as you need, each with one command, and move servers between them.
- **People:** two-factor authentication, roles, shared access to a server and an activity log.
- **Pterodactyl eggs:** `PTDL_v1` and `PTDL_v2` files work without modification.
- **Extensions:** updates, more rights and pages for every account.
- **Catalog:** eggs and extensions from the community, reviewed by people and signed.
- **Migration:** move from Pterodactyl without changing the original installation.
- **Privacy:** anonymous telemetry only if you agree, and never anything about what you host.

## Contributing

- **An idea, a question or a bug?** Open an issue in the repository it relates to.
- **Code?** Open an issue first for anything larger than a fix. Outside contributions need the [contributor license agreement](https://github.com/Dimorpho/panel/blob/main/CLA.md).
- **A vulnerability?** Do not open a public issue. Use **Report a vulnerability** in the **Security** tab of the repository.

## License

[AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html) for the three repositories. The extension SDK, which is provisional, is under the MIT license.
