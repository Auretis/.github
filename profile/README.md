# Auretis

AI E2E tests with deterministic Playwright verdicts.

## Get started

Install the CLI:

```sh
curl -fsSL https://downloads.auretis.ai/install.sh | sh
```

Gate a GitHub Actions job on your tests with [run-action](https://github.com/Auretis/run-action):

```yaml
- uses: Auretis/run-action@v1
  with:
    slug: <your-suite>
    token: ${{ secrets.AURETIS_TOKEN }}
```

Let your coding agent write and run tests with the [Auretis skill](https://github.com/Auretis/skills):

```sh
npx skills add auretis/skills
```

## Links

- Website: [auretis.ai](https://auretis.ai)
- Docs: [docs.auretis.ai](https://docs.auretis.ai)
