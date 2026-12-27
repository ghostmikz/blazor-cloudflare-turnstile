# Blazor Cloudflare Turnstile

A Blazor login page protected by Cloudflare Turnstile, a captcha service.

## How it works

1. The login page shows the Turnstile widget.
2. The visitor passes the check and the page gets a token.
3. The server sends the token to Cloudflare to confirm it.

## Built with

.NET 10, Blazor and Cloudflare Turnstile.

## Run

Needs the .NET 10 SDK and your own Turnstile keys from the Cloudflare dashboard.

1. Put your site key in the `initCaptcha` call in `Components/Pages/Login.razor`.
2. Save your secret key with .NET User Secrets, so it stays out of the code:
   ```bash
   dotnet user-secrets init
   dotnet user-secrets set "CloudflareTurnstile:SecretKey" "<your secret key>"
   ```
3. Start the app:
   ```bash
   dotnet watch
   ```

The demo login is `admin` / `password`. The page also has a debug button that skips the captcha, so remove it before real use.
