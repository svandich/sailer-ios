<p align="center">
  <img src="docs/icon.svg" width="96" alt="Sailer logo">
</p>

# Sailer for iPhone

An iPhone and iPad app for [U-Cursos](https://www.u-cursos.cl), Universidad de
Chile's course platform: the iOS version of
[Sailer for Android](https://github.com/svandich/sailer-android). It shows the site's
sections as native screens; what has none opens in the real site.

**Status:** early. It runs on an iPhone and signs in with a real account, but much
of it hasn't been tried on a device yet, sending anything included.
See [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md#whats-been-checked).

## What it does

- Native sign-in, and signing back in on its own when the session expires.
- Every section as a native page: forum with its threads, grades, material,
  assignments, mail, polls, news, members, charts, forms.
- The calendar as Summary, Agenda, Day, 3-day, Week and Month.
- Attendance: your own chart and, for whoever takes the roll, the list and a QR
  scanner.
- Previews of images, PDFs and compressed files.
- "Open in Sailer" in the share sheet, for links to the site from other apps.
- Themes Ralsei, UCursos+, Classic and Cobalt2, light or dark, with matching app
  icons. Spanish and English.

## Install

It needs iOS 17 and, for now, a Mac with Xcode 16 to build it:

```sh
brew install xcodegen
xcodegen
open Sailer.xcodeproj
```

Pick your team in *Signing & Capabilities* and run it on your iPhone. A free
Apple account works, but apps signed with one stop opening after 7 days;
TestFlight and the App Store need the paid Apple Developer Program.

## Privacy

- Your password is only sent to u-cursos.cl, over HTTPS, through the site's own
  sign-in form. It's kept in the Keychain, on this device only.
- No analytics, ads or trackers, and no servers of its own. The site's own
  trackers are blocked.
- Certificate errors are never ignored.
- Signing out deletes the saved credentials.

---

Sailer is an independent project and is not affiliated with Universidad de
Chile or U-Cursos. Library licenses: [Licenses.txt](Sailer/Resources/Licenses.txt).
