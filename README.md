# Jarvis

A mobile-friendly Jarvis chat interface. The current version is a UI preview and
does not connect to an AI service, so it will not answer questions yet.

## Run locally

From this directory, start a static web server:

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000` on your computer. To open it on a phone on the same
Wi-Fi network, use your computer's local IP address instead of `localhost`.

## Get a phone link

To get a link that works outside your local network, publish these static files
with a web host that provides HTTPS. Once hosted, open the URL in your phone's
browser and use its **Add to Home Screen** option to install the app-like
shortcut. No public URL is created until the site is deployed.

## Connect AI

The chat currently displays a preview notice instead of pretending to answer.
Connect a server-side AI provider before using it as an assistant. Do not put
provider API keys in browser JavaScript or other publicly served files.
