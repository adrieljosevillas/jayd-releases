<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
  <img src="assets/logo-light.svg" width="104" alt="JayD logo">
</picture>

<h1>JayD</h1>

<p><strong>Keep your passwords, notes, plans, calendar and spending in one encrypted Windows app.</strong><br>
JayD is for people who want their private things together on their own PC, instead of spread over separate apps and websites.<br>
It's free, works offline, and needs no account.</p>

<p>
  <a href="https://github.com/adrieljosevillas/jayd-releases/releases/latest/download/JayD-Setup.exe"><img src="assets/download.png" height="54" alt="Download for Windows"></a>
  &nbsp;
  <a href="https://apps.microsoft.com/detail/9NP8BXWRKQZW"><picture><source media="(prefers-color-scheme: dark)" srcset="https://get.microsoft.com/images/en-us%20light.svg"><img src="https://get.microsoft.com/images/en-us%20dark.svg" height="54" alt="Get it from Microsoft"></picture></a>
</p>

<p>
  <a href="https://github.com/adrieljosevillas/jayd-releases/releases/latest"><img src="https://img.shields.io/github/v/release/adrieljosevillas/jayd-releases?label=latest&color=0a6fe0" alt="Latest version"></a>
  <img src="https://img.shields.io/badge/Windows_11-64--bit-0a6fe0" alt="Windows 11, 64-bit">
  <img src="https://img.shields.io/badge/price-free-0a6fe0" alt="Free">
</p>

<p>
  <a href="#what-you-can-do">Features</a> ·
  <a href="#install">Install</a> ·
  <a href="#privacy-and-security">Privacy and security</a> ·
  <a href="#questions">Questions</a> ·
  <a href="https://github.com/adrieljosevillas/jayd-releases/releases">What's new</a>
</p>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.webp">
  <img src="assets/hero-light.webp" alt="JayD's Home screen with a money overview, a six-month chart and upcoming plans">
</picture>

</div>

## What you can do

<table>
  <tr>
    <td width="50%" valign="top">
      <picture><source media="(prefers-color-scheme: dark)" srcset="assets/accounts-dark.webp"><img src="assets/accounts-light.webp" alt="Accounts screen with saved logins as cards"></picture>
      <h3>Accounts</h3>
      <p>Save your logins and copy a username or password in one click. Make strong passwords, and see which ones are weak or reused.</p>
    </td>
    <td width="50%" valign="top">
      <picture><source media="(prefers-color-scheme: dark)" srcset="assets/pages-dark.webp"><img src="assets/pages-light.webp" alt="Pages screen with a trip note open"></picture>
      <h3>Pages</h3>
      <p>Write notes with headings, checklists and Markdown. Attach files to a page or an account, and they're encrypted too.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <picture><source media="(prefers-color-scheme: dark)" srcset="assets/plans-dark.webp"><img src="assets/plans-light.webp" alt="Plans board with Later, Now and Done columns"></picture>
      <h3>Plans</h3>
      <p>Move tasks between Later, Now and Done, with due dates, priorities and labels.</p>
    </td>
    <td width="50%" valign="top">
      <picture><source media="(prefers-color-scheme: dark)" srcset="assets/calendar-dark.webp"><img src="assets/calendar-light.webp" alt="Calendar month view with events and due plans"></picture>
      <h3>Calendar</h3>
      <p>Add one-time or repeating events and get Windows reminders while JayD is running. Plans with a due date show up here as well.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <picture><source media="(prefers-color-scheme: dark)" srcset="assets/money-dark.webp"><img src="assets/money-light.webp" alt="Money screen with monthly totals and a chart"></picture>
      <h3>Money</h3>
      <p>Track what comes in and goes out by category, in your own currency, and compare the last six months.</p>
    </td>
    <td width="50%" valign="top">
      <picture><source media="(prefers-color-scheme: dark)" srcset="assets/convert-dark.webp"><img src="assets/convert-light.webp" alt="Convert screen with PDF tools"></picture>
      <h3>Convert</h3>
      <p>Change images, PDFs and documents to other formats. Split, merge, rotate and compress PDFs. Your files stay on your PC.</p>
    </td>
  </tr>
</table>

You can also sort items into Spaces, pin the ones you use most, restore things from Trash, and set a light or dark theme, an accent color or your own wallpaper.

## Install

1. **[Download JayD for Windows](https://github.com/adrieljosevillas/jayd-releases/releases/latest/download/JayD-Setup.exe)** (about 160 MB) and open the file.
2. If Windows says it protected your PC, choose **More info**, then **Run anyway**. The installer isn't code-signed yet, so Windows doesn't recognize it. The Microsoft Store version is signed by Microsoft.
3. Choose a 6-digit PIN and save your Recovery Key somewhere safe, away from your PC. Versions before 1.1.1 called it the Rescue Kit.

JayD keeps itself up to date. You can turn that off in Preferences.

> [!TIP]
> The download and the [Microsoft Store version](https://apps.microsoft.com/detail/9NP8BXWRKQZW) keep separate vaults, so pick one and stay with it. New versions can reach the Store later.

## Privacy and security

- **Encrypted on your PC.** Your vault is an encrypted database (SQLCipher), and your PIN is strengthened with Argon2id and a key that Windows protects for your user account.
- **Yours only.** There are no ads or analytics, and the publisher never receives your vault.
- **Locks itself.** JayD can lock when you step away, and when Windows locks or sleeps. After 10 wrong PINs in a row, the PIN stops working and you need your Recovery Key, or Google if you turned that on.
- **Backups you control.** Save an encrypted Snapshot anywhere you like and restore it with your Recovery Key.
- **Sync is optional.** To use JayD on more than one PC, sign in with Google in Sync. JayD can only use its own hidden folder in your Google Drive, and items are encrypted before they leave your PC. Attachments don't sync.

> [!IMPORTANT]
> Nobody else holds a key to your vault. If you lose your PIN, your Recovery Key and every other way in, it can't be recovered.

Read the [Privacy Policy](https://adrieljosevillas.github.io/privacy/) and the [Terms and Conditions](https://adrieljosevillas.github.io/terms/).

## Questions

<details>
<summary><strong>Is JayD really free?</strong></summary>
<br>

Yes. There's no paid version, and you don't need an account. If you turn on sync, it uses a little of your own Google Drive space.

</details>

<details>
<summary><strong>Is it open source?</strong></summary>
<br>

No. This repository holds the installers, the policies and this page. The "Source code" files that GitHub adds to each release contain only those pages.

</details>

<details>
<summary><strong>I forgot my PIN. What now?</strong></summary>
<br>

Choose **Forgot PIN?** on the lock screen and enter your Recovery Key. Then choose a new PIN.

From version 1.4.0, you can also let Google do this. Turn on **Reset your PIN with Google** in Sync before you need it. Then **Forgot PIN?** lets you sign in with Google and choose a new PIN on that PC. Leave it off if other people use your Windows account, because they could do the same while your browser is signed in to Google.

</details>

<details>
<summary><strong>How do I move to a new PC?</strong></summary>
<br>

If you sync with Google, install JayD on the new PC, choose **I already use JayD on another PC**, and sign in with the same Google account. Then enter your Recovery Key, or your PIN if you turned that on in Sync (version 1.2.0 or newer). Attachments don't sync, so use a Snapshot if you need them.

Without sync, make a Snapshot in Preferences and copy it to the new PC. Install JayD there, choose **Restore from a Snapshot file** on the first screen, and enter your Recovery Key.

</details>

<details>
<summary><strong>Which files can it convert?</strong></summary>
<br>

| From | To |
| --- | --- |
| JPG, PNG, WEBP, BMP, GIF, TIFF | Any of the others, or one PDF |
| HEIC | JPG, PNG, or one PDF |
| PDF | PNG, Word (text only, without pictures or table lines) |
| Markdown | PDF |
| Word, Excel, PowerPoint | PDF (needs Microsoft Office on your PC) |

Files can be up to 200 MB each.

</details>

<details>
<summary><strong>How do I check my download?</strong></summary>
<br>

The [release page](https://github.com/adrieljosevillas/jayd-releases/releases/latest) lists a SHA-256 value for every file. In PowerShell, run this in your Downloads folder and compare the two:

```powershell
Get-FileHash .\JayD-Setup.exe
```

</details>

## Help and ideas

Found a problem or want something added? [Open an issue](https://github.com/adrieljosevillas/jayd-releases/issues/new/choose). Issues are public, so never include passwords, PINs, Recovery Keys or Snapshots.

<div align="center">
<br>
<sub>Made by <a href="https://github.com/adrieljosevillas">Adriel Jose Villas</a>. The screenshots show made-up data.</sub>
</div>
