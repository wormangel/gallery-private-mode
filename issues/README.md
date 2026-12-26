# Issues for open-noodle/gallery

The drafts the issues were filed from, with the evidence; once filed, the issues on GitHub are the reference.

Found while testing tags for the Private mode proposal (2026-12-23). Each folder is one issue, written against the repo's issue form (Title, Description, Gallery version, Platform, Logs or screenshots, Additional context).

| Folder | Issue | Filed |
|---|---|---|
| [1-ios-5.12-leaf-tags](1-ios-5.12-leaf-tags/issue.md) | iOS app 5.12.0 on a v6 server: search filters list only leaf tags | [#1526](https://github.com/open-noodle/gallery/issues/1526) (2026-12-23); to be closed 2026-12-24: works on the v6 app, version mismatch accepted |
| [2-tags-page-archived](2-tags-page-archived/issue.md) | Tags page no longer shows archived photos (regression from #651) | [#1530](https://github.com/open-noodle/gallery/issues/1530) (2026-12-23); fix: PR [#1576](https://github.com/open-noodle/gallery/pull/1576) (2026-12-25; CI green; tested on wormpics 2026-12-26; awaiting review) |
| [3-member-parent-tags](3-member-parent-tags/issue.md) | Tags page: a Space member sees no photos under the owner's parent tags (Search does show them) | [#1600](https://github.com/open-noodle/gallery/issues/1600) (2026-12-26); found while writing #1576; candidate for private-mode PR 1 (parent tags everywhere) |

**Filing:** the form's "Logs or screenshots" field renders as a shell code block, so paste the `.log` files there and drag the screenshots into the Description.

**Evidence:** API calls and screenshots come from a throwaway v6.0.0-rc.0 test server with demo photos (server address shown as `$SERVER`). The decode log comes from the iOS app's own code generator, run on the v5.12.0 and v6.0.0-rc.1 API specs.
