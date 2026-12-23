> Filed as [open-noodle/gallery#1530](https://github.com/open-noodle/gallery/issues/1530) on 2026-12-23.

# Title

Tags page no longer shows archived photos (regression from #651)

# Description

Since #651, the web Tags page leaves out archived photos. A tag can look empty, or show fewer photos than it has, although the photo's info panel lists the tag. Before #651, and in stock Immich, archived photos showed under their tags.

**Steps to reproduce**
1. Tag two photos `Travel/North America/USA/New York/Brooklyn`.
2. Archive one of them.
3. Open Tags → Travel → North America → USA → New York → Brooklyn.

**Expected:** both photos, as before #651. The archived one is still tagged, and albums and the viewer show it.

**Actual:** only the photo that is not archived. Every parent (`New York`, `USA`, …, `Travel`) is also one short. With only archived photos under a tag, the tag looks empty.

![The archived photo, tagged Travel/North America/USA/New York/Brooklyn](issue2-1-archived-photo-with-tag.png)
![Tags → … → Brooklyn shows 1 of its 2 photos](issue2-2-tags-page-brooklyn.png)
![The missing photo is in the Archive](issue2-3-archive-page.png)

**Cause**
- #651 (fix for #647, empty tag view for Space members) changed the Tags page's timeline options (`web/src/routes/(user)/tags/[[photos=photos]]/[[assetId=id]]/+page.svelte:49-55`) from `{ tagId }` to `{ tagId, visibility: Timeline, withSharedSpaces: true }`.
- **Before:** no visibility was sent, so the server's default applied (`withDefaultVisibility`, `server/src/utils/database.ts:136`: archive + timeline) and archived tagged photos were included.
- **Now:** `visibility: Timeline` leaves them out. The page also can't ask for them alongside, because the server refuses `withSharedSpaces` with archive: "withSharedSpaces is only supported for non-archived, non-trashed assets" (`server/src/gallery/utils/timeline-scope.ts:67`). So the fix for Space members removed archived photos for everyone, owners included.

**Possible fixes**
- **Server:** allow `withSharedSpaces` (and `withPartners`) with the default visibility (archive + timeline) for the owner's own photos, so the page can drop `visibility: Timeline`.
- **Web:** have the Tags page also fetch the user's own archived photos for the tag (`visibility: Archive`, without `withSharedSpaces`) and merge them in.

# Gallery version

v6.0.0-rc.1 (also v6.0.0-rc.0; the change is in both)

# Platform

Web, Server

# Logs or screenshots

(paste [api.log](api.log))

# Additional context

- **Reproduced** on a v6.0.0-rc.0 test server (official image, `sourceCommit c1c8c00`; the Tags page and the server rule are unchanged in rc.1) and seen on rc.1 with real photos. The log shows the same tag with the page's current options and with its options before #651.
- **The apps' search has the same limit, by design** (`gallery-ios/Sources/CoreModel/Search/SearchScope.swift:75-79`): search from Photos sends `visibility: timeline` with `withSharedSpaces`/`withPartners`, so archived photos aren't in its results or tag counts. The "Archived" filter switches to archived photos *only*, and search inside an album includes both. So the same archived, tagged photo counts under its tag in its album's search but not in Photos search, and no screen shows timeline and archive together. The server-side fix above would make both possible.
