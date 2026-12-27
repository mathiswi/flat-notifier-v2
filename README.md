# flat-notifier-v2

Watches a Kleinanzeigen apartment search and sends new listings to Telegram or Discord. Written in Go, runs as an AWS Lambda every 5 minutes.

My newer project [flat-radar](https://github.com/mathiswi/flat-radar) covers the same idea with a dashboard and a second source.

## How it works

- The search page and the known listing IDs from DynamoDB are fetched concurrently, then compared.
- Each new ID is stored before its details are scraped, so a crash can't send the same listing twice.
- One broken listing page is logged and skipped. The other listings still go out.
- Parser tests run against saved HTML pages, without network access.
- The infrastructure is defined with AWS CDK, also in Go. GitHub Actions tests and deploys every push to `main`.

## Run locally

Requires Go 1.25+ and Docker (for DynamoDB Local).

```sh
export OVERVIEW_URL="<Kleinanzeigen search URL>"
make dev       # start DynamoDB Local and run once
make test      # run the tests
```

Without a configured channel, a local run only prints the listings.

## Deploy

Requires the AWS CDK CLI and AWS credentials.

```sh
make deploy
```

| Variable | Description |
|---|---|
| `OVERVIEW_URL` | Kleinanzeigen search URL |
| `TELEGRAM_TOKEN`, `TELEGRAM_CHAT_ID` | Telegram bot and chat |
| `DISCORD_TOKEN`, `DISCORD_USER_ID` | Discord bot and the user to message |

`OVERVIEW_URL` and at least one channel are required.
