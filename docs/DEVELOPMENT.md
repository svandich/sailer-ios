# Sailer for iPhone — development

A port of the Android app. Where both do the same thing, the Android code is the
reference, and its `docs/DEVELOPMENT.md` explains the site's quirks.

## Layout

- **`SailerKit/`**: a Swift package with everything that isn't a screen. It only
  uses Foundation and SwiftSoup, so it builds and is tested on Linux too.
  - `Base/` dates, the site's encoding, URLs, regular expressions.
  - `Page/` HTML to `SitePage` (`PageParser`), forms, rosters, charts, and
    `SiteRoutes`: whether an address is native, a download or a web page.
  - `Site/` requests (`SiteClient`), the menu, scripts for the web pages.
  - `Calendar/` iCal, repetitions, the month page.
  - `Look/` themes and colors.
  - `Model/` what each screen holds and does, without the screen.
- **`Sailer/`**: the SwiftUI app.
  - `App/` sign-in and session (`SiteWeb`), navigation (`AppModel`), Keychain.
  - `Look/`, `Page/`, `Calendar/`, `Screens/` the views.
- **`OpenInSailer/`**: the share sheet's "Abrir en Sailer" (an action extension). iOS
  only opens links in an app the website itself names, and U-Cursos doesn't name
  Sailer. The button shows for any web link, as iOS can't filter them by site, and
  opens the app through its own scheme (`sailer://open?url=…`). iOS has no public
  way for an action to open its app: it goes through the responder chain, and
  if that ever stops working the button says so and offers to copy the link.
- **`project.yml`**: the Xcode project, for [XcodeGen](https://github.com/yonaskolb/XcodeGen).
  Run `xcodegen` after adding files; `Sailer.xcodeproj` and each `Info.plist` are
  generated.

The session belongs to a hidden `WKWebView`, which signs in with the site's own
form; `SiteClient` borrows its cookies.

## Bug reports

"Reportar un problema", in each screen's menu, makes a `BugReport`: the page as the
site sent it, a picture of the screen and the user's comment. `ReportView` leaves it
in a mail to `dev.sailer@erz.cl`; nothing is sent until the user does. iOS doesn't let
an app act on its own crash: MetricKit tells of it the next time it's opened, and then
the report is offered, with the last page that was loaded (kept in the caches, and
deleted on signing out) and without a picture.

## Trying it with a real account

Use the scheme **Sailer (sólo lectura)**. Its native pages can't send anything but
downloads; the web pages still can. It installs beside the normal app, as
"Sailer Lectura". Debug builds (scheme **Sailer**) are an app of their own too,
"Sailer Debug" (`cl.erz.sailer.debug`); the release build is `cl.erz.sailer`.

## Tests

In Xcode, ⌘U. Without a Mac:

```sh
docker run --rm -v "$PWD:/src" -w /src/SailerKit swift:6.1 swift test --scratch-path /tmp/build
```

The tests' pages are made up. **Never add real pages: they carry people's data.**

## What's been checked

On an iPhone 15 with iOS 26.2, built with Xcode 26.3, scheme
**Sailer (sólo lectura)**, on 2026-12-30:

- A full sign-in with a real account. The bot check passed on its own, without
  showing the page.
- The side menu, in the light theme: scrolled from top to bottom, and six of its
  rows opened.
- *Ver en el sitio* from the calendar, mail, assignments, two courses and a
  community: the pages finish loading with no script error of their own.

`SailerKit`'s tests pass on Linux and macOS. There's none for the script that keeps
the site from taking Sailer for its own app (`SiteScripts.notTheirApp`).

Not tried on a device: sending anything (that scheme doesn't let the native pages),
the QR scanner, dark mode, the other themes and iPad.

To try first, as they depend most on how iOS behaves: recovering an expired
session; swiping back from a page; long forum threads; sending a form with files;
the QR scanner; "Abrir en Sailer" from Safari and WhatsApp, with the
app closed, open and signed out; reporting a problem, with and without an account in
Mail, and after a crash (MetricKit has never been seen delivering one here); changing the icon with the theme.

## Differences from Android

- Two theme colors are low in contrast, copied from Android as they are: white on
  Ralsei light's rose (about 2.0:1) and UCursos+ light's accent text (2.2:1).
