# Stocksmith CLI

The official command-line interface for the [Stocksmith](https://stocksmith.io) Public API — manage your inventory from the terminal.

Full docs: **https://cli.stocksmith.dev**

You need a Stocksmith API key, which is available on the Business and Growth plans (trials on
those plans included). The CLI cannot send a request body, so it cannot create or update records.
To connect an AI assistant instead, see the
[Stocksmith AI connection](https://api.stocksmith.dev/agents/).

## Install

```sh
curl -fsSL https://cli.stocksmith.dev/install | bash
```

Or with Homebrew:

```sh
brew install craftybase/tap/stocksmith
```

Or with Go:

```sh
go install github.com/craftybase/stocksmith-cli/cmd/stocksmith@latest
```

## Quickstart

```sh
stocksmith auth login        # paste your API key
stocksmith materials list    # list materials
stocksmith materials list --json | jq '.materials[].name'
```

See [Getting Started](https://cli.stocksmith.dev/getting-started/) for more.

## License

[MIT](LICENSE)
