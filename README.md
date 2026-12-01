# Lorien Tube rules

Compiled ad-block rules and YouTube page selectors for the Lorien Tube apps (Android and macOS).

This repository holds **data only**: rule files built from public, maintained filter lists
(uBlock Origin filters, EasyList, EasyPrivacy) and the apps' YouTube selector file, each with a
`.sha256` digest and a manifest. No code, no keys, nothing personal.

The apps check for a newer revision once a day, verify the digest, schema and revision, try it
on a hidden page first, and roll back to the last good copy (or the copy built into the app) if
anything breaks.

Files here are published automatically by a daily job; please don't edit them by hand.
