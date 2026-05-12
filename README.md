# CalibreRMS CLI

The command-line interface for CalibreRMS — pull research notes, search
companies, query time-series data, drive AI-assisted note authoring,
and more.

## Install

Download the archive for your platform from the latest release at
<https://github.com/CalibreFinancialTechnology/crms-cli-releases/releases/latest>,
extract, and move the `crms` binary onto your `PATH`.

### macOS / Linux

```sh
# Example for macOS (Apple Silicon):
curl -sSL https://github.com/CalibreFinancialTechnology/crms-cli-releases/releases/latest/download/crms_<VERSION>_darwin_arm64.tar.gz \
  | tar -xz -C /usr/local/bin crms
```

### Windows

Download `crms_<VERSION>_windows_x86_64.zip`, extract `crms.exe`, and
add the folder to your `PATH`.

### Verify

```sh
crms version
```

## First-run

```sh
crms auth login --email you@yourorg.example --client <your-client-name>
```

On a TTY this opens your browser for SSO. For headless contexts, pipe a
PAT:

```sh
echo "$MY_PAT" | crms auth login --pat-stdin --email you@yourorg.example --client <your-client-name>
```

Once logged in:

```sh
crms research notes search --subject "BHP"
```

## Documentation

User guide, recipes, and full reference are in the CalibreRMS Knowledge
Base — ask your CalibreRMS admin for the link.

## Issues

Bugs and feature requests: open an issue on this repo. For sensitive
issues (security, customer data) contact CalibreFinancialTechnology
directly.

## License

See LICENSE (to be added by CalibreFinancialTechnology).
