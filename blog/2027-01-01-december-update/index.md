---
slug: december-2026-update
title: December 2026 Updates
authors: [bpepple]
tags: [api, features, database, bugfix, opencollective]
date: 2027-01-01
---
December saw the launch of Metron's contribution review system, along with fuller edit history for issues, write access to reading lists through the API, faster pages across the site, and a number of fixes to how history and modified dates are recorded. There's also a new release of Mokkari. Here's the full rundown.

<!-- truncate -->

## Monthly Statistics

During December the [Metron Project](https://metron.cloud/) added the following to its database:

- Users: **TODO**
- Issues: **TODO**
- Creators: **TODO**
- Characters: **TODO**
- Reading Lists: **TODO**

## Contribution Review System

The [review system for contributions](https://github.com/Metron-Project/metron/discussions/690) we asked for feedback on last month is now live. Thanks to everyone who weighed in. The [announcement post](/blog/contribution-review-system) covers how it works: which edits are held for approval, tiers, points and accuracy, flags, feedback, and notifications.

Since then, the review page has picked up a few improvements:

- **Image previews** - Changes to an image field show a thumbnail of the new image, linking to the full size, while the change is waiting for review.
- **Comic Vine and GCD links** - A change to a Comic Vine or GCD ID shows each ID as a link to the page it points to, so reviewers can check it quickly.
- **Discussion notifications** - A comment on a change used to notify only the contributor, so a contributor's reply reached nobody. Now everyone in the discussion is notified, including the reviewer and anyone else who has commented.
- **Consistent results** - Approving, rejecting, withdrawing, or reverting a change that's already live now shows the result at the top of the page and refreshes it, just like a held change. Before, a rejection's comment on a live change didn't appear until the page was reloaded.

## More Complete Edit History

To give reviewers a full picture of every change, history tracking has been added to **variants**, **credits**, and **attributions**. Variant cover changes now appear on an issue's history page alongside its other edits, with a column showing which item changed.

Several problems with the history pages were fixed along the way:

- **Reprints and associated series** - Linking issue A as a reprint of issue B only recorded the change on A. B's next unrelated edit then showed the link as if it had been made in that edit, by that editor. Both sides are now recorded.
- **Changes made from the other side** - The same problem happened when a link was made from the related object, such as adding an issue to an arc from the arc. The issue's history now records the change.
- **Readable names** - Reprint and associated series changes showed raw database rows instead of names, and links to objects that have since been deleted could vanish, making a removal look like no change. Deleted objects now show as `#<id> (deleted)`.

## Fewer Unnecessary API Updates

Removing a link that didn't exist, such as taking a character off an issue it was never on, still marked the object as modified. API clients that sync with `modified_gt` would then download it again for no reason. Only objects that are actually linked or unlinked are now marked as modified. On the other hand, clearing all of an object's links didn't mark the unlinked objects as modified, which could leave cached API responses out of date. That's fixed too.

## Reading List API

Reading lists can now be built and edited through the API, so a script or reader app can manage your lists without the web forms. You can create, edit, and delete lists you own, and add, move, and remove their items:

- `POST /api/reading_list/` creates a list.
- `PATCH`, `PUT`, and `DELETE /api/reading_list/{id}/` edit or delete a list.
- `POST /api/reading_list/{id}/items/add/` adds issues in reading order, at the end or the beginning of the list. Issues already on the list are skipped, and if any ID doesn't exist, nothing is added.
- `PATCH /api/reading_list/{id}/items/{item_id}/update/` moves an item to a new position or changes its issue type.
- `DELETE /api/reading_list/{id}/items/{item_id}/remove/` removes an item.

Fields such as `list_type` and `issue_type` accept either the code (`TIE_IN`) or the label the read endpoints return (`Tie-In`), so a client can send back a value it read. The API allows only what the site allows, and a list you can't manage returns a 403. Members of the reading list editor group can now also read Metron's private lists through the API, as they already could on the site.

## Reading List and Collection Fixes

- **Issue order** - Adding a series or arc to a reading list sorted issue numbers as text, so `#10` could land before `#9` when they shared a cover date. Ranges could also skip an issue or include one outside the range. Issues are now ordered by cover date and then store date, and numeric ranges compare by value. Existing lists keep their current order.
- **Collection ranges** - Adding a range of issues from a series to your collection had the same problem, and a range like `9`-`11` could add nothing at all. A start number greater than the end number is now rejected, and you're told when a range matches no issues.
- **Read dates** - Adding a read older than your latest one overwrote the item's read date, and some edits left the read status out of step with its read dates. The read status now always follows the recorded read dates, and existing items have been corrected. Read dates and ratings also didn't update an item's modified date, so API clients syncing with `modified_gt` missed them.
- **Editing collection items** - Saving any change to an item marked read, such as its quantity, recorded a new read. A read is now only recorded when you tick "read". Switching an item to an issue already in your collection now shows an error instead of failing.
- **Reading charts** - The "Last 30 Days" and "Last 12 Months" charts showed the most recent days and months that had reads, so reads from years ago could appear. They now show only reads from those periods.
- **Adding to the beginning of a list** - This is now much faster for long lists, and adding a series or arc now updates the list's modified date for API clients.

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

## Tooling Releases

### Mokkari 5.3.0

[Mokkari 5.3.0](https://github.com/Metron-Project/mokkari/releases/tag/v5.3.0) adds methods for the new reading list write endpoints, so you can create, edit, and delete reading lists and add, move, and remove their items from Python.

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
