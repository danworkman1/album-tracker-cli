# Privacy

Album Tracker is a personal tool run by its owner for their own use. It is not
offered as a service to anyone else.

## What it accesses

- **Google Calendar** (`calendar.events`): to add a reminder event for each
  album you choose, and to check whether that event already exists. It doesn't
  read or change any other events.
- **Spotify** (`user-follow-read`): to read the list of artists you follow, so
  releases by those artists can be highlighted. Nothing is written to Spotify.

## What it stores, and where

- **Web app:** the Google and Spotify refresh tokens, encrypted, plus the
  release list and your followed artists' names, in a Cloudflare D1 database on
  the owner's own Cloudflare account. The site sits behind Cloudflare Access, so
  only the owner can open it.
- **CLI:** the same tokens in local files on the machine that runs it.

Nothing is sold, shared with anyone else, or used for advertising or analytics.

## Removing access

Revoke access at any time from your Google account
(https://myaccount.google.com/permissions) or Spotify account
(https://www.spotify.com/account/apps/). Removing the app's database deletes
everything it stored.

## Contact

Open an issue at https://github.com/danworkman1/album-tracker-cli/issues.
