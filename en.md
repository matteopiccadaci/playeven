---
layout: default
title: PlayEven Privacy Policy
lang: en
---

[Italiano](index.md) · [English](en.md) · [Français](fr.md) · [Español](es.md) · [Português](pt.md) · [Deutsch](de.md)

# PlayEven Privacy Policy

*Last updated: December 13, 2026*

This privacy policy applies to the **PlayEven** app for iPhone, including its Home Screen Widget and Live Activity on the Lock Screen and Dynamic Island.

## At a Glance

- PlayEven requires no account and runs no developer servers: your data stays on your device and in iCloud (CloudKit).
- Zero data reaches the developer: PlayEven contains no ads, no analytics, and no tracking SDKs.
- Shared groups use Apple's iCloud sharing (CKShare): only people who receive the group invite link can access that group.

## 1. Data Controller

Matteo Piccadaci, email [matteopiccadaci02@gmail.com](mailto:matteopiccadaci02@gmail.com).

Data processing complies with the European Union General Data Protection Regulation (GDPR, Regulation (EU) 2016/679).

## 2. Data Stored on Your Device

- **Groups and players:** group name, player roster, skill ratings and overall scores (visible and editable in the app only to group administrators), generated teams, pair constraints, and local app preferences.
- **Matches and attendance:** match history, scores, goalscorers, own goals, notes, upcoming matches (date, time, format, and optional venue), RSVP responses (In, Maybe, Out), and participants' display names.
- **Live match and Widget:** an ongoing live match stays stored locally on your iPhone until the final whistle and may update the local Live Activity (`ActivityKit`). A snapshot of the next match (group name, date, venue, attendance counts, and your optional RSVP) is shared solely on-device between PlayEven and its Widget via a local App Group.
- **Local reminders:** if you enable a match reminder, PlayEven schedules a local notification on your iPhone through iOS notifications, without contacting any server.
- **WhatsApp poll screenshot import:** if you import a screenshot of WhatsApp poll votes via the system photo picker or pasteboard, text recognition (Apple Vision) runs entirely on your iPhone without granting Photo Library access; screenshots are neither saved nor sent off-device, and any remembered name-to-player mappings stay stored strictly locally on your device.
- **Backups, exports, and sharing:** JSON export files (roster and match history) and shared images (tactical pitch, match summary card) stay completely under your control and are sent only to the people or apps you choose.

## 3. iCloud Sync and Group Sharing (CloudKit)

PlayEven relies exclusively on Apple's iCloud (CloudKit) infrastructure to sync and share groups:

- **Creator's private database:** when you create a group, its data is stored in your Apple ID's private iCloud database.
- **Link sharing (CKShare):** to invite others, PlayEven creates a read/write iCloud share link. Anyone who opens that link joins the group via Apple's shared iCloud database and can view and update players, matches, attendance, and their own display name. Inside the app, viewing and editing player ratings and group settings remain restricted to the creator and designated administrators.
- **Silent notifications:** Apple CloudKit uses silent background push notifications solely to let devices know when a group has updated.
- **No developer access:** data is stored by Apple under iCloud's terms and privacy policy. The developer of PlayEven cannot access or read your groups.

## 4. Data Leaving Your Device

Only the group data synced via iCloud (CloudKit) described in Section 3, within your Apple account and shared strictly with people who have the group link. PlayEven never sends data to developer servers or third parties.

## 5. No Ads and No Tracking

PlayEven displays no advertisements, includes no third-party analytics, telemetry, or profiling libraries, and does not track you across apps or websites.

## 6. Control, Retention, and Deletion

- **Group creator:** you can remove any participant at any time (immediately revoking their access to the shared group) or delete the group for everyone directly inside the app.
- **Participants:** you can leave a group at any time from the group settings, immediately removing it from your device.
- **Uninstalling and iCloud:** uninstalling PlayEven removes local data from your device; groups stored in your private iCloud database can also be managed or deleted in iPhone Settings under iCloud.
- **Support:** because PlayEven stores no data on developer servers, for any questions about your data email [matteopiccadaci02@gmail.com](mailto:matteopiccadaci02@gmail.com): we respond within 30 days, free of charge.

## 7. Your Rights (GDPR)

Under Articles 15–22 of the GDPR, you have the right to access, rectify, erase, and export your data: administrators can export rosters and matches in open JSON format, and iCloud data always remains under your Apple ID's control. You also have the right to lodge a complaint with your local data protection authority or with the Italian supervisory authority ([www.garanteprivacy.it](https://www.garanteprivacy.it)).

## 8. Changes

If this policy is updated, the latest version will be available directly inside the app (Group Settings › About › Privacy Policy) with the updated date.

## Contact

For questions, bug reports, or feedback about PlayEven, write to [matteopiccadaci02@gmail.com](mailto:matteopiccadaci02@gmail.com).
