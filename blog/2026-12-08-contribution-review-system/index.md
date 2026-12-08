---
slug: contribution-review-system
title: Metron's New Contribution Review System
date: 2026-12-08T12:00
authors: [ bpepple ]
tags: [ metron, database, features ]
---
Last month we asked for feedback on [a review system for contributions](https://github.com/Metron-Project/metron/discussions/690). Thanks to everyone who weighed in. The system is now live on Metron. This post covers how it works and what changes for you as a contributor.

<!-- truncate -->

## Why

Until now, any edit from an activated account went live right away, and the only way to tell someone about a problem with their edit was by email. As more people contribute each month, that hasn't kept up. The review system has two goals: protect the quality of the data, and give contributors feedback on Metron itself so they can learn the [editing guidelines](https://metron.cloud/wiki/user-documentation/editing-guidelines/).

It only covers edits made on the website. API write access is still limited to a small trusted group.

## How Edits Are Handled

What happens to an edit depends on what's being edited and on the contributor's tier.

- **Publishers, series, and imprints** - Creating or editing one of these is always held until a reviewer approves it, no matter who makes the change. A single change to a publisher or series can update every issue under it and make API clients re-download all of them, so these changes are reviewed before they go live.
- **Everything else** - Issues, creators, characters, teams, and the rest depend on your tier:
  - **T0** - Edits are held until a reviewer approves them.
  - **T1** - Edits go live right away and are reviewed afterwards. A reviewer can approve them or revert them.
  - **T2 and T3** - Edits go live and don't need review.

**Everyone except site admins starts at T0.** That means for now, most edits will wait for approval before they show up on the site. As contributors build up approved edits and move to T1, this will happen less often.

When a change is held, you'll see a "Submitted for review" message after saving. While a change to an object is waiting, nobody else can edit that object, and its page shows "Change pending review" in place of the Edit button. A new series that's still waiting for approval doesn't exist yet, so you can't add issues to it until it's approved. You can withdraw a held change of your own at any time.

## Tiers, Points, and Accuracy

Each contributor has points and an accuracy score, and together they set your tier.

- **Points** - When a reviewer approves your change, you get 1 point for each field you changed and 1 for each related record, such as a credit or variant, that you added, changed, or removed. Points never go down.
- **Accuracy** - Starts at 100. It goes up by 1 for every 100 points you earn, and goes down when:
  - a review of your change is rejected or reverted (−1)
  - an approved change of yours is later flagged and found to be wrong (−2)
  - a review decision you made is flagged and found to be wrong (−3)

| Tier | Points | Accuracy | What it means |
|---|---|---|---|
| T0 | 0 | — | Edits are held until approved |
| T1 | 1,000 | 90+ | Edits go live and are reviewed afterwards |
| T2 | 10,000 | 95+ | Edits don't need review. Can review lower-impact changes |
| T3 | 50,000 | 95+ | Can also review publisher, series, and imprint changes |

Tiers can go down as well as up. If your accuracy drops below your tier's minimum, you'll move back down until it recovers. These numbers are a starting point and may be adjusted once we see how they work in practice.

To start with, site admins are the only reviewers. More people will join them as contributors reach T2 and T3.

## Feedback

When reviewers reject or revert a change, they leave a comment explaining why. They can also pick from a list of common problems, such as cover date versus store date, credit roles, or reprints, each linking to the matching section of the editing guidelines. You can reply in the comments on the change.

Once a change has been decided, its status and the review notes are shown in a new Review column on the object's history page, so other contributors can learn from them too. Changes that are still waiting are only visible to the contributor and the people who can review them.

## Flags

If you're T1 or above and you think an approved change or a review decision was wrong, you can flag it. Flags are resolved by T3 contributors and site admins who weren't involved in the change. If a flag on a change is upheld, the change can be reverted. If a flag on a review decision is upheld, any accuracy the contributor lost because of that decision is given back.

## Notifications

A bell in the navbar shows how many unread notifications you have. You'll be notified when your change is approved, rejected, or reverted, when someone comments on it, when it's flagged, and when your tier changes. If you'd prefer email, you can choose a daily or weekly digest under **Review notification emails** in your profile settings. It's off by default.

## Your Contributions

The new **My contributions** page, linked from your profile, shows your tier, points, accuracy, and how far you are from the next tier. It also lists your recent score changes and all of your submitted changes, with their status and any comments. Your tier is also shown as a badge on your profile.

## Wrapping Up

This is a big change to how Metron works, and there will be rough edges. Please be patient while reviewers work through the queue, especially in the first few weeks while everyone starts at T0. If you run into a bug or have suggestions, please open an [issue on GitHub](https://github.com/Metron-Project/metron/issues) or join the [discussion](https://github.com/Metron-Project/metron/discussions/690).

Thanks to everyone who contributes to Metron, and to those who helped shape this system.
