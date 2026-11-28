# HackTrack

A phone web app that helps you work out what type of hack you are facing and stop it.

- **Check**: tick the signs you see; get the likely attack type and the steps to shut it down.
- **Link**: paste a suspicious message or link; it is checked on-device and never opened.
- **Threats**: the seven common attack types with stop and prevention steps for iPhone and Android.
- **Shield**: a hardening checklist with a score.
- **Log**: a private incident log, stored only in the browser.

`index.html` is the standalone app: open it in a phone browser and use "Add to Home Screen".
`app.html` is the same page without the document wrapper (the published source); rebuild
`index.html` from it after edits.

HackTrack cannot scan a phone. Phone operating systems do not let a web page or app inspect
other apps, so it works from what the user observes.
