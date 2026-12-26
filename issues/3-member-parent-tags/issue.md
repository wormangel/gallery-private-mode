# Title

Tags page: a Space member sees no photos under the owner's parent tags (Search does show them)

# Description

Since #651, a Space member can browse the tags of photos shared with them on the web Tags page (#647). This only works for the tag placed on the photo itself, not for its parent tags. If the Space's owner tags a photo `Travel/Brooklyn`, the member can open `Travel/Brooklyn`, but `Travel` shows only the `Brooklyn` folder and no photos. The owner sees every photo under `Travel`.

The same member can already reach those photos another way: in Search, `POST /search/options` lists the owner's `Travel` with its count, and filtering by it returns the photos. So the Tags page hides nothing; it disagrees with Search.

**Steps to reproduce**
1. As user A, create a Space and add user B as a member (any role).
2. As A, tag a photo `Travel/Brooklyn` and add it to the Space.
3. As B, open Tags → Travel.

**Expected:** the photo, as A sees it, and as B gets it in Search when filtering by `Travel`.

**Actual:** only the `Brooklyn` folder, no photos. Under `Travel/Brooklyn` the photo is there.

**Cause**
- **The tag list holds only tags placed directly on a shared photo.** `TagRepository.getAll` → `ownedOrSpaceAccessible` (`server/src/repositories/tag.repository.ts:90`) checks `tag_asset` for the tag itself. A parent tag is linked to photos only through `tag_closure`, so the member gets `Travel/Brooklyn` but not `Travel`. The web tree (`TreeNode.fromTags`, `web/src/lib/utils/tree-utils.ts:33`) still shows `Travel` as a folder, but with `hasAssets` false, and the page renders a timeline only `{#if tag.hasAssets}` (`+page.svelte:99`).
- **The access check follows the same rule.** `requireTimelineTagAccess` (`server/src/gallery/utils/timeline-tag-access.ts`) uses `access.sharedSpace.checkTagAccess`, also `tag_asset` only. So even a direct request for the parent fails: `GET /timeline/buckets?tagId=<Travel>&withSharedSpaces=true` → 400 "Not found or no tag.read access".
- **Where the rule comes from.** `specs/2026-03-29-tags-filter-access-fix-design.md` (the filter panel's tag list) chose it on purpose: "joins through `tag_asset` directly, not `tag_closure` … For listing available tags, we want tags directly attached to assets." #651 reused that shape for the Tags page and its access check; its tests only use tags placed directly on photos.
- **Search already differs.** `/search/options` counts tags through `tag_closure` (`server/src/gallery/repositories/smart-facet.repository.ts:591-600`), so it lists every ancestor of a visible photo's tags, and `tagIds` filters are not access-checked (the query confines them to visible photos).

**Possible fix**
- List, for a member, the ancestors of the tags on photos shared with them (`tag_closure`), and let `checkTagAccess` grant the same tags. The tag timeline already filters through `tag_closure`, so it would then show the member exactly the shared photos under the parent, nothing more.
- This needs the enumerating test the repo asks for on an access change (AGENTS.md rule 7).
- It overlaps with discussion #891 ("Make all levels of tags filterable"), which changes the filter panel's half of the same rule.

# Gallery version

v6.0.0 (the code is unchanged on `main` at `3995dab`)

# Platform

Web, Server

# Logs or screenshots

```
Member of the owner's Space; the owner's photo tagged Travel/Brooklyn (medium test, TimelineService and GallerySearchService):
POST /search/options (withSharedSpaces, visibility timeline, tags):  Travel 1, Travel/Brooklyn 1
timeline tagIds=[Travel]:                                            the owner's photo
GET /tags:                                                           ["Travel/Brooklyn"]
timeline tagId=Travel (what the Tags page sends):                    400 Not found or no tag.read access
```

# Additional context

- Found while writing #1576 (the fix for #1530); that PR leaves this rule alone.
- Not a security boundary today: Search already exposes the same tags and photos to the member.
