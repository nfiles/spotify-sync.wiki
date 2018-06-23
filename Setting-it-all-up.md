# Getting your Spotify API credentials

1. Navigate to https://developer.spotify.com/dashboard/applications and log in with your Spotify account
2. Click "Create a Client ID" and follow the instructions (example name: `spotify-api-dev`)
3. If Spotify doesn't do it automatically, navigate to `spotify-api-dev` in the dashboard.
4. Click "Edit Settings" and add "http://localhost:5000/signin-spotify" in the "Redirect URIs" section.
5. Click "Show Client Secret" and take note of both the Client ID and Client Secret
6. In your favorite terminal, navigate to the `$/src/SpotifySync.Web` directory and enter the following commands, substituting the client id and secret

```sh
dotnet user-secrets set ClientId "<Client Id>"
dotnet user-secrets set ClientSecret "<Client Secret>"

# run the site!
dotnet run
```