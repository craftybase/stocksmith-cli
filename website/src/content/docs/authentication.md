---
title: Authentication
description: How the Stocksmith CLI resolves and stores your API token.
---

API keys are available on the Business and Growth plans, trials on those plans included.
Create one in Stocksmith under **Settings → API Keys**.

## Logging in

```sh
stocksmith auth login          # interactive prompt (hidden input)
echo "$KEY" | stocksmith auth login   # from stdin (CI)
stocksmith auth login --token "$KEY"  # explicit flag
```

On success your account name + token are stored in `~/.stocksmith/config.toml` (mode `0600`).

## Status & logout

```sh
stocksmith auth status   # shows account, masked key, and API URL
stocksmith auth logout   # removes stored credentials
```

## Token resolution precedence

The token is resolved in this order — first match wins:

1. `--token` flag
2. `STOCKSMITH_API_TOKEN` environment variable
3. stored profile (`~/.stocksmith/config.toml`)

A missing token yields a clear error and exit code `3`.

## Writing data

The CLI cannot send a request body, so creating and updating records is not possible. The one
change it can make is a delete, with `stocksmith api DELETE <path>` and a key that is allowed
to change data. A successful delete returns no body, and the CLI then prints a `parse JSON`
error even though the record was deleted.
