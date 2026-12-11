---
slug: december-2026-update
title: December 2026 Updates
authors: [bpepple]
tags: [features, database, bugfix, opencollective]
date: 2027-01-01
---
December saw the launch of Metron's contribution review system, along with fuller edit history for issues and a number of fixes to how history and modified dates are recorded. Here's the full rundown.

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

## More Complete Edit History

To give reviewers a full picture of every change, history tracking has been added to **variants**, **credits**, and **attributions**. Variant cover changes now appear on an issue's history page alongside its other edits, with a column showing which item changed.

Several problems with the history pages were fixed along the way:

- **Reprints and associated series** - Linking issue A as a reprint of issue B only recorded the change on A. B's next unrelated edit then showed the link as if it had been made in that edit, by that editor. Both sides are now recorded.
- **Changes made from the other side** - The same problem happened when a link was made from the related object, such as adding an issue to an arc from the arc. The issue's history now records the change.
- **Readable names** - Reprint and associated series changes showed raw database rows instead of names, and links to objects that have since been deleted could vanish, making a removal look like no change. Deleted objects now show as `#<id> (deleted)`.

## Fewer Unnecessary API Updates

Removing a link that didn't exist, such as taking a character off an issue it was never on, still marked the object as modified. API clients that sync with `modified_gt` would then download it again for no reason. Only objects that are actually linked or unlinked are now marked as modified. On the other hand, clearing all of an object's links didn't mark the unlinked objects as modified, which could leave cached API responses out of date. That's fixed too.

## Behind the Scenes

- **Django 6.1.4** - Metron was upgraded to Django 6.1.4.
- **Thumbnail storage** - Thumbnail records moved from a separate Redis store to the database, using sorl-thumbnail's default store. sorl-thumbnail is deprecating every other store.

<!-- TODO: Tooling Releases (no new releases of Mokkari, Metron-Tagger, Darkseid, Izaya, or Heggra so far this month) -->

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
