# Campaign Control Room

A concept for the campaign ops side of a voice AI agent platform: watching a live collections campaign and reviewing its calls.

Live: https://lasthumancoder.github.io/campaign-control-room/

- **Campaign view:** connect, completion, promise-to-pay and failure rates by language. Failures are split into technical and setup, and an alert names the upload batch behind a drop.
- **Call review:** each call is a strip of who spoke when, with marks where it went wrong. Press play to walk the transcript. Keys: `Space` play, `1` pass, `2` fail, `J`/`K` next and previous.
- **Report issue:** attaches the evidence and suggests which team should get it.

It's one HTML file with no build step. Open `index.html` in a browser. All names, numbers and calls are made up, and Kaveri Small Finance Bank is fictional.
