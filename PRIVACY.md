# JayD privacy policy

Effective December 3, 2026

This policy explains what JayD does with your information. In short, it stays on your PC unless you choose to sync it or save it somewhere else. JayD has no ads or analytics, and its publisher doesn't receive your vault.

## Vault and files

JayD keeps your saved accounts, pages, plans, events, and money entries in an encrypted vault on your Windows device. Your PIN unlocks the vault on that device. JayD also saves preferences and wallpaper on that PC. File conversion runs on your device and writes outputs to the location you choose.

The email addresses and passwords you save in Accounts are stored in your encrypted vault. JayD’s developer doesn’t collect those credentials. If you enable sync, JayD sends encrypted vault entries to your own Google Drive.

Files you attach to an account or page are copied into the encrypted vault on that PC, up to 25 MB each. They are included in your encrypted Snapshots. They are never sent through sync. The original file stays where it was, and a copy you save from JayD isn't encrypted. Attachments are deleted when you remove them or when their account or page is permanently deleted, including when that deletion comes from another synced PC. Snapshots you made earlier still contain them.

Activity Log keeps up to 30 days of activity in the encrypted vault on this PC. It records actions such as editing an item, opening an account, copying a credential, or saving a copy of an attachment. The activity record contains the action, time, and item reference. It does not store the copied credential or the attachment's name or contents, or travel through sync or Snapshots.

You can view and delete vault items in JayD. Your Recovery Key and encrypted Snapshots are files saved to locations you choose, and you can remove them through Windows. Keep your Recovery Key separate from your Snapshots.

## Optional sync

Sync is off until you turn it on. It sends encrypted vault item contents and metadata such as record identifiers and update times. It goes straight from your PC to your own Google Drive, and JayD's publisher doesn't receive it. Windows encryption protects the sign-in saved on your PC. You can sign out in JayD to stop syncing on that PC.

### Google Drive

Google Drive sync needs JayD 1.1.0 or newer. You sign in with Google in your browser, so JayD never sees your Google password. JayD asks for one permission: to use a hidden folder of its own in your Google Drive. It can't see, change, or delete your other files.

- **What JayD gets from Google:** your Google account's email address, which it shows in Sync, and a sign-in token. Both are saved only on your PC.
- **What JayD stores in Google Drive:** your encrypted items and an encrypted copy of your vault key that only your Recovery Key opens. Unless you turn on the PIN described next, Google can't read them.
- **If you let your PIN open JayD on a new PC:** this needs JayD 1.2.0 or newer and is off until you enter your PIN in Sync. JayD then stores one more encrypted copy of your vault key, which your PIN opens. JayD never sends the PIN itself. But a PIN has only 6 digits, so anyone who can copy that file from your Google account, including Google, could try every PIN until one works and then read your items. Turn on 2-Step Verification for your Google account, or leave this off and use your Recovery Key. You can turn it off in Sync, which deletes the file.
- **If you let Google reset your PIN:** this needs JayD 1.4.0 or newer, and it's off until you turn it on in Sync, separately on each PC. JayD then stores a random key in its hidden folder. That key works only together with an encrypted file that stays on your PC, so Google can't open anything with it. But anyone who can use your Windows account could use the two together, for example while your browser is signed in to Google. They could then choose a new PIN and open JayD. You can turn it off in Sync, which deletes the key.
- **What it's used for:** only to keep your PCs in sync and to reset your PIN if you turned that on. JayD doesn't sell this information, share it, use it for ads, or use it to train AI. No person at JayD can read it.
- **Deleting it:** signing out in JayD leaves the encrypted copy in Google Drive. To delete it, open Google Drive on the web, then **Settings → Manage apps → JayD → Options → Delete hidden app data**. To remove JayD's access as well, disconnect it there.

JayD's use of information received from Google APIs follows the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. Google handles your account under its own privacy policy.

## Updates

The version downloaded from GitHub checks GitHub for updates when it starts and every few hours, unless you turn off automatic updates in Preferences. As with any website, GitHub receives your IP address and handles it under its own privacy practices. Nothing from your vault is sent.

Microsoft handles Store installations and updates under its own privacy practices.

## Changes to this policy

When this policy changes, the new version comes with a JayD update and shows a new effective date. You can read the current one in JayD under Preferences, in About.

## Contact

For questions about JayD or this policy, contact the publisher through [JayD support on GitHub](https://github.com/adrieljosevillas/jayd-releases/issues). Issues are public. Keep passwords, PINs, Recovery Keys, Snapshots, and other private information out of issues.
