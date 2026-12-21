# pi-kilo

Kilo Gateway provider extension for pi.

## Install

```bash
pi install npm:@ravshansbox/pi-kilo
```

Add `-l` to install it in project settings.

## Usage

Pi loads the extension from `./index.ts` and registers a `kilo` provider that signs in through the Kilo device-auth flow and fetches free text-capable tool-calling models.

After logging in, the extension refreshes the available free models from `https://api.kilo.ai/api/openrouter/models` and exposes them through the `kilo` provider. During login the verification URL is opened automatically using `open` on macOS, `xdg-open` on Linux, and `start` on Windows; if that fails the URL is shown in the pi instructions instead.

## Development

```bash
pnpm install
pnpm run check
```

## Releases

A push to `main` that passes the release checks creates a release, even for docs or CI changes. Features and breaking changes keep their usual version bumps; other changes get a patch release. Rapid pushes can be combined into one release.
