# Codex Auth Converter

Static browser-only converter from a ChatGPT session JSON dump to a `CLIProxyAPI` / Codex OAuth credential JSON.

Live: <https://codex.raclaw.ru>

## What it does

- Accepts pasted JSON or a local `.json` file.
- Extracts `accessToken`, account id, email, and JWT expiry.
- Produces `auth-cliproxyapi-codex.json` for CLIProxyAPI import.
- Runs fully in the browser. Tokens are not uploaded anywhere.

## Important note about refresh tokens

ChatGPT session JSON usually does not contain a real OAuth `refresh_token`.
When no real refresh token is present, the converter uses `sessionToken` as a formal `refresh_token` field so strict import validation can pass.
That fallback may not support automatic refresh after the JWT expires.

## Development

This is a single-file static app:

```bash
python3 -m http.server 8000
# open http://127.0.0.1:8000
```

## Deployment

Any static host works. The current live deployment is served by Caddy from `/srv/codex.raclaw.ru/public`.

## License

MIT
