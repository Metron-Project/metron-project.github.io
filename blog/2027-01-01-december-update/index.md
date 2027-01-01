---
slug: december-2026-update
title: December 2026 Updates
authors: [bpepple]
tags: [api, features, database, bugfix, wiki, mokkari, metron-tagger, darkseid, opencollective]
date: 2027-01-01
---
December was a busy month for the Metron Project, with new features, plenty of bug fixes, and performance improvements across the site, along with new releases of our tools. Here's the full rundown.

<!-- truncate -->

## Monthly Statistics

During December the [Metron Project](https://metron.cloud/) added the following to its database:

- Users: **846**
- Issues: **2,091**
- Creators: **462**
- Characters: **766**
- Reading Lists: **496**

## Contribution Review System

The [review system for contributions](https://github.com/Metron-Project/metron/discussions/690) we asked for feedback on last month is now live. Thanks to everyone who weighed in. The [announcement post](/blog/contribution-review-system) covers how it works: which edits are held for approval, tiers, points and accuracy, flags, feedback, and notifications.

Since then, the review page has picked up a few improvements:

- **Image previews** - Changes to an image field show a thumbnail of the new image, linking to the full size, while the change is waiting for review.
- **Comic Vine and GCD links** - A change to a Comic Vine or GCD ID shows each ID as a link to the page it points to, so reviewers can check it quickly.
- **Discussion notifications** - A comment on a change used to notify only the contributor, so a contributor's reply reached nobody. Now everyone in the discussion is notified, including the reviewer and anyone else who has commented.
- **Consistent results** - Approving, rejecting, withdrawing, or reverting a change that's already live now shows the result at the top of the page and refreshes it, just like a held change. Before, a rejection's comment on a live change didn't appear until the page was reloaded.
- **Tidier pages** - The review queue now tells "no changes match these filters" apart from an empty queue, the queue and flag queue are easier to read on mobile, and review statuses use the same colors on every page.

## More Complete Edit History

To give reviewers a full picture of every change, history tracking has been added to **variants**, **credits**, and **attributions**. Variant cover changes now appear on an issue's history page alongside its other edits, with a column showing which item changed.

Several problems with the history pages were fixed along the way:

- **Reprints and associated series** - Linking issue A as a reprint of issue B only recorded the change on A. B's next unrelated edit then showed the link as if it had been made in that edit, by that editor. Both sides are now recorded.
- **Changes made from the other side** - The same problem happened when a link was made from the related object, such as adding an issue to an arc from the arc. The issue's history now records the change.
- **Readable names** - Reprint and associated series changes showed raw database rows instead of names, and links to objects that have since been deleted could vanish, making a removal look like no change. Deleted objects now show as `#<id> (deleted)`.
- **Links credited to the wrong edit** - Objects that existed before Metron tracked history had a first record without their links, so their next edit looked as if it had added them all. Approving a trade paperback, for example, showed its reprinted issues' existing characters and teams as newly added, and reverting that change removed them. A change now covers only the links it made, and the latest history records have been corrected to match each object's current links.
- **Deleting several objects at once** - When one deletion removed several objects linked to the same issue or series, the first history record showed all of the links being removed. Each record now shows only its own, so the deletions can be reverted separately without losing links.

## Fewer Unnecessary API Updates

Removing a link that didn't exist, such as taking a character off an issue it was never on, still marked the object as modified. API clients that sync with `modified_gt` would then download it again for no reason. Only objects that are actually linked or unlinked are now marked as modified. On the other hand, clearing all of an object's links didn't mark the unlinked objects as modified, which could leave cached API responses out of date. That's fixed too.

## Reading List API

Reading lists can now be built and edited through the API, so a script or reader app can manage your lists without the web forms. You can create, edit, and delete lists you own, and add, move, and remove their items:

- `POST /api/reading_list/` creates a list.
- `PATCH`, `PUT`, and `DELETE /api/reading_list/{id}/` edit or delete a list.
- `POST /api/reading_list/{id}/items/add/` adds issues in reading order, at the end or the beginning of the list. Issues already on the list are skipped, and if any ID doesn't exist, nothing is added.
- `PATCH /api/reading_list/{id}/items/{item_id}/update/` moves an item to a new position or changes its issue type.
- `DELETE /api/reading_list/{id}/items/{item_id}/remove/` removes an item.

Changing many items of a long list one request at a time was slow and could leave a list half-changed if a request failed, so there are also bulk endpoints. Each runs as a single all-or-nothing change:

- `PUT /api/reading_list/{id}/items/order/` takes every item ID in its new order. Missing, unknown, or repeated IDs are rejected with a 400 naming them, which also stops an order built from an out-of-date read.
- `PATCH /api/reading_list/{id}/items/update/` changes the issue type of several items at once.
- `POST /api/reading_list/{id}/items/remove/` removes items by issue ID or item ID. IDs that aren't on the list are skipped and reported, so retrying is safe.

Fields such as `list_type` and `issue_type` accept either the code (`TIE_IN`) or the label the read endpoints return (`Tie-In`), so a client can send back a value it read. The API allows only what the site allows, and a list you can't manage returns a 403. Members of the reading list editor group can now also read Metron's private lists through the API, as they already could on the site.

## Reading List and Collection Fixes

- **Issue order** - Adding a series or arc to a reading list sorted issue numbers as text, so `#10` could land before `#9` when they shared a cover date. Ranges could also skip an issue or include one outside the range. Issues are now ordered by cover date and then store date, and numeric ranges compare by value. Existing lists keep their current order.
- **Collection ranges** - Adding a range of issues from a series to your collection had the same problem, and a range like `9`-`11` could add nothing at all. A start number greater than the end number is now rejected, and you're told when a range matches no issues.
- **Read dates** - Adding a read older than your latest one overwrote the item's read date, and some edits left the read status out of step with its read dates. The read status now always follows the recorded read dates, and existing items have been corrected. Read dates and ratings also didn't update an item's modified date, so API clients syncing with `modified_gt` missed them.
- **Editing collection items** - Saving any change to an item marked read, such as its quantity, recorded a new read. A read is now only recorded when you tick "read". Switching an item to an issue already in your collection now shows an error instead of failing.
- **Reading charts** - The "Last 30 Days" and "Last 12 Months" charts showed the most recent days and months that had reads, so reads from years ago could appear. They now show only reads from those periods.
- **Adding to the beginning of a list** - This is now much faster for long lists, and adding a series or arc now updates the list's modified date for API clients.

## Notifications

Notifications now have a home of their own. Every logged-in user has a notification bell in the navbar and a page at [/notifications/](https://metron.cloud/notifications/), and the optional email digest covers every kind of notification rather than only reviews. Your existing digest setting carries over, and old links to `/review/notifications/` redirect to the new page.

Review notifications are the first to use it, and wiki notifications, below, are the second.

## Wiki Overhaul

The [Metron wiki](https://metron.cloud/wiki/) is built on a copy of django-wiki that had fallen behind the rest of the site. It's now maintained as part of Metron itself, and it got a lot of attention this month:

- **Watch articles** - A Watch button in the article menu lets you follow an article. You'll be notified when someone else edits, deletes, or restores it, or changes its attachments or images. Creating or editing an article watches it automatically.
- **Matches the rest of the site** - Wiki pages now use the site's main layout, so they get the same navbar, messages, and light and dark themes as everything else.
- **Smoother editing** - Revision diffs, previews, and the attachment search now load in place without a full page reload, and the attachment search updates as you type. The move page uses a simple list of pages, and only offers the ones you can move an article to.
- **Italian translation** - The wiki's interface is now available in Italian, like the rest of the site.
- **Faster pages** - An article page now runs the same small number of queries however many sub-articles it has. One with 10 children used to take as many as 114. Search and the deleted articles list were sped up too.
- **Safer changes** - Switching to or merging a revision, restoring a deleted article, and changing images now require submitting a form, so following a link can no longer change an article. Revision diffs now require permission to read the article.
- **Lost and found** - Deleting an article was meant to move its sub-articles to "lost and found", but they were deleted along with it. They're now moved as intended.
- **History page fix** - Merging with, or switching to, older revisions on an article's history page silently did nothing. That's fixed.

A number of wiki features that were never turned on, including its separate account pages and several unused plugins, have been removed.

## Variant Cover Limit

An issue can now have at most 100 variant covers. The issue form sends several fields for each variant, so once an issue had about 125 of them, every attempt to edit it failed with an unexplained 400 error. Adding a variant past the limit now shows a clear message on the site, and returns a 400 naming the problem in the API. Issues already over 100 keep their variants, but can't gain more.

## One Account per Gmail Inbox

Gmail ignores dots and anything after a `+` in an address, and treats `gmail.com` and `googlemail.com` as the same, so one inbox could be used to register several accounts and get around the per-account API rate limits. Signing up with, or changing your email to, a variation of an address that's already registered is now rejected. Existing accounts aren't affected.

Password resets now accept any variation of your Gmail address too, and the email still goes to the address on your account. Signups that were never activated also stop blocking an address once their activation link has expired.

:::warning Reminder

As covered in the [API guidelines](https://metron.cloud/wiki/api/api-guidelines/), creating multiple accounts to get around the rate limits isn't allowed, and anyone who does so will be permanently banned.

The rate limits are there to maintain a good quality of service for all of our users, and we have better things to do with our time than deal with people trying to get around them. If you need a higher limit, [donors get an elevated daily rate limit](/blog/supporter-rate-limits).

:::

## API Fixes

- **Errors instead of crashes** - Non-numeric IDs in some pull list and wish list URLs, and malformed store dates on the pull list issues endpoint, returned a 500 error. They now return a 404 or a 400 naming the problem.
- **Consistent paging** - The wish list items, pull list series, and pull list issues results now have a stable order, so items can't repeat or go missing between pages.
- **Pull list `add_series`** - A missing or invalid `series_id` now returns a 400 keyed by the field (`{"series_id": [...]}`), matching the collection and wish list endpoints, instead of `{"detail": ...}`. The API documentation also had `series_id` listed as a query parameter. It's a body field, as the endpoint has always expected.
- **Faster collection listing** - Listing your collection through the API no longer runs an extra query for every item on the page.

## Faster Pages

The collection, reading list, and main database parts of the site were reviewed for slow queries:

- The first page of the reading lists went from about 157 ms to 8 ms, and the missing series page for large collections is about three times faster.
- Series pages no longer load every issue in a series just to show the first cover.
- Issue cards on series, arc, character, creator, team, and universe pages no longer run an extra query each to show the publisher.
- The review pages run fewer queries, and a reviewer's view of a change went from 43 queries to 27.

A few display bugs were fixed along the way. Publisher and imprint pages now show their number of series, universe pages show their number of issues and first appearance, and an issue's credits no longer merge two different creators who share a name.

## Behind the Scenes

- **Django 6.1.4** - Metron was upgraded to Django 6.1.4.
- **Thumbnail storage** - Thumbnail records moved from a separate Redis store to the database, using sorl-thumbnail's default store. sorl-thumbnail is deprecating every other store.
- **Messages** - Warning messages now stay on the screen until you close them, instead of disappearing after five seconds, so it's harder to miss a warning such as an unsaved wiki edit. Notices across the site also use softer colors that are easier to read and follow the dark theme, and messages no longer cover the navbar when you scroll.
- **Missing icons** - Two icons that never showed, on file upload fields and the "Check Your Email" page, have been replaced.

## Tooling Releases

### Mokkari 5.3.0

[Mokkari 5.3.0](https://github.com/Metron-Project/mokkari/releases/tag/v5.3.0) adds methods for the new reading list write endpoints, so you can create, edit, and delete reading lists and add, move, and remove their items from Python.

### Mokkari 5.4.0

[Mokkari 5.4.0](https://github.com/Metron-Project/mokkari/releases/tag/v5.4.0) adds methods for the bulk reading list endpoints, so you can reorder a whole list, change several items' issue types, or remove many items in a single call.

### Mokkari 5.4.1

[Mokkari 5.4.1](https://github.com/Metron-Project/mokkari/releases/tag/v5.4.1) is a bug fix release:

- A connection that drops partway through a response now raises `ApiError`, like other connection problems, instead of an error from the underlying `requests` library.
- Type checkers such as mypy now use Mokkari's type annotations.
- Writes to the SQLite cache are faster.

### Metron-Tagger 5.4.1

[Metron-Tagger 5.4.1](https://github.com/Metron-Project/metron-tagger/releases/tag/v5.4.1) fixes several bugs, including some that could lose metadata:

- **Duplicate page removal** - With `--comicinfo`, removing duplicate pages now keeps the page types, bookmarks, and other details of the remaining pages instead of resetting them. Only comics that had pages removed are updated, and a malformed `ComicInfo.xml` is reported and left alone instead of being overwritten with empty metadata.
- **Exporting to CBZ** - Steps that run after `--export-to-cbz --delete-original`, such as tagging, renaming, and sorting, now use the new CBZ files instead of failing on the deleted originals.
- **Dropped connections** - Losing the connection to Metron partway through a response no longer stops the run. The error is reported and tagging continues.

### Darkseid 10.0.1

[Darkseid 10.0.1](https://github.com/Metron-Project/darkseid/releases/tag/v10.0.1) is a bug fix and performance release:

- An existing ZIP file is now kept if exporting another archive over it fails.
- A price that can't be parsed in `MetronInfo.xml` is skipped instead of failing the whole read, and a damaged page in a CBZ returns `None` instead of raising an error.
- Importing `darkseid.comic` takes about 70 ms instead of 240 ms, since the PDF, CB7, and XML schema libraries are now loaded only when they're needed.
- Sizing pages and exporting now open each ZIP, TAR, or 7z archive once instead of once per page, and compiled schemas are reused between validations.

## OpenCollective

A huge thank you to everyone who has contributed to our [Open Collective](https://opencollective.com/metron)! Your support makes a real difference in keeping the Metron Project running and growing.

### What Your Contributions Support

Funds from Open Collective go directly toward:

- **Server hosting costs** - Keeping the Metron website and API available
- **Domain registration** - Annual domain name renewals
- **Future capacity increases** - Scaling resources as the database and user base grows

All expenses are transparent and publicly viewable on our [Open Collective page](https://opencollective.com/metron), so you can see exactly where every dollar goes.

### Support the Project

As covered in our [supporter rate limits post](/blog/supporter-rate-limits), donors now automatically get an elevated daily API rate limit. Any contribution, at any tier, genuinely helps keep Metron free for the whole community. If you're using Metron commercially, see our [commercial use post](/blog/commercial-api-use) as well.

---

Thanks to everyone who contributed issues, pull requests, and feedback this month, and happy holidays! As always, the project is open source and community contributions are welcome.
