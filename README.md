# Semaphore UI for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Semaphore UI Community](https://github.com/semaphoreui/semaphore)
— an automation web UI for Ansible, Terraform/OpenTofu,
Bash and Python — for TerraMaster NAS devices running
TOS 7.0+.

Single container with embedded SQLite; no external
database. Tasks run inside the container. Sign in as
`admin` with the initial password generated on first
start and saved as `.password` in the app folder, then
change it in the UI; no credential is packaged.
Packaged from the official Docker Hub image,
`semaphoreui/semaphore-community:v2.20.24`
(amd64 + arm64). This is the Community build; no
Pro/Enterprise features are included.

## License

Semaphore UI is released under the **MIT**
license; see `upstream-LICENSE.txt`.

## First run

It serves plain HTTP and holds credentials, SSH keys
and secrets, so use it only on a trusted LAN and never
expose it to the internet. The first download is
about 333 MB.

## Package contents

The submitted package
(`semaphore-ui-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`,
`semaphore-ui-fe2131art.lang` and
`semaphore-ui-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
submitted packages.
