# Spotify connection setup

In the Spotify developer dashboard, enable the Web API and register the callback URL shown by Switchboard. Save the client ID in plugin settings. Add the client secret for application-only access. While the app is in development mode, add each user under User Management.

Switchboard authorizes at accounts.spotify.com and sends authenticated API calls only to api.spotify.com under /v1. Use relative routes such as /me. The API reference comes from raw.githubusercontent.com. Activity output previews are unavailable in this version.

After upgrading from an earlier version, re-enter OAuth settings and create new connections. Update saved calls to use the new connections.
