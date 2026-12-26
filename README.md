# Spotify

Playback, playlists and library on Spotify.

Maintained independently from [Switchboard](https://github.com/tader/switchboard).

## Installation

Open **Plugins → Community** in Switchboard and install **Spotify**. Alternatively use **Install from GitHub** with repository `tader/switchboard-plugin-spotify` and path `plugins/spotify`. Review the dependency preview and apply it.

Use Switchboard 0.26.0 or later for isolated host APIs. Review the listed destinations before approval. There are no plugin dependencies.

## Existing installations

Re-enter OAuth settings and create new connections after upgrading. Replace references to the old connections in saved calls and integrations. Revoke unused tokens at the provider.

In the Spotify developer dashboard, enable the Web API and register the callback URL shown by Switchboard. Save the client ID in plugin settings. Add the client secret for application-only access. While the app is in development mode, add each user under User Management.

Switchboard authorizes at accounts.spotify.com and sends authenticated API calls only to api.spotify.com under /v1. Use relative routes such as /me. The API reference comes from raw.githubusercontent.com. Activity output previews are unavailable in this version.

## Development

Use Node.js 24 and run `npm ci` and `npm run check`. The active entry point is `isolated.ts`. Switchboard reads the API and sign-in rules from `plugin.json`.

Keep `plugin.json` and `package.json` versions in sync. Commit version changes before tagging a release; `gh release create` does not bump versions. Switchboard follows the branch, tag or commit selected during installation.

## Releases

Release-please opens version and changelog pull requests from Conventional Commits. Merge the release PR to publish its tag and GitHub release. Plugin manifests are updated with their package versions. Family repositories maintain an independent version for each plugin.
