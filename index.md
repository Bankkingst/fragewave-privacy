# Privacy Policy — fragewave uploader

Effective date: 2026-07-21

**fragewave uploader** is a personal, single-user desktop tool operated by the owner of the
FRAGEWAVE STUDIO YouTube channel. It is not distributed to, hosted for, or usable by anyone else.

## What the tool does

The tool uses the YouTube Data API v3, with the owner's explicit OAuth consent, to manage videos on
the owner's own channel only: locating the owner's recent uploads, updating a video's title,
description, tags and category (`videos.update`), setting a custom thumbnail (`thumbnails.set`), and
— after Google's compliance approval — uploading the owner's local video files (`videos.insert`).

OAuth scopes used: `https://www.googleapis.com/auth/youtube.upload` and
`https://www.googleapis.com/auth/youtube.force-ssl`.

## Data accessed

The tool processes only: video IDs, titles, publication times and privacy status of the owner's own
recent uploads, and the API responses to its own update/upload requests. It does not access viewer
data, comments, watch history, subscriptions, analytics, contacts, or any third-party channel.

## Data storage

OAuth credentials are stored only on the owner's own computer, in a location excluded from source
control, and are never transmitted anywhere except to Google's APIs via Google's official client
libraries. The tool has no server, database, telemetry, analytics collection, or advertising
integration. Video files, thumbnails and metadata remain local files under the owner's control.

## Data sharing and sale

No YouTube user data or API data is sold, shared, licensed, rented, or transferred to any third
party. No one other than the owner receives the OAuth credential or any API data.

## Retention, revocation and deletion

The local OAuth token is kept until the owner deletes it or revokes the app's access at
https://myaccount.google.com/permissions, either of which immediately ends the tool's API access.
There is no remote copy of any credential or user data to delete.

## Contact

Questions about this policy: contact the FRAGEWAVE STUDIO channel owner via the email address
registered on the Google Cloud project for this tool, or via the FRAGEWAVE STUDIO channel's
About page.
