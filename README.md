![Feather Photos Manager for Windows 10 and 11, 64-bit. Pick a date range. Save to your PC.](https://github.com/user-attachments/assets/99f4227a-9172-4270-87ae-c5e85dc14c3f)

<p align="center"><a href="https://youtu.be/twu_x16tG-I"><strong>Watch the demo</strong></a> &nbsp; · &nbsp; <a href="https://github.com/bochkov1986/Feather-Photos-Manager-Releases/releases/tag/v0.144.13">View the 0.144.13 release</a> &nbsp; · &nbsp; <a href="HEBREW.md" lang="he">עברית</a></p>

**Feather Photos Manager** downloads photos and videos from Google Photos to your Windows PC. Choose an account and a date range, then let Feather sort your files into folders by year and month.

## Get Feather 0.144.13 · Public Beta

**[↓ Download Feather for Windows (64-bit)](https://github.com/bochkov1986/Feather-Photos-Manager-Releases/releases/download/v0.144.13/FeatherPhotosManager_Setup_0.144.13_Public_Beta.exe)**

\* **First download** — Microsoft Edge may say the installer “isn’t commonly downloaded” and ask you to confirm whether to keep it. This beta is unsigned, so Windows may also show **Unknown publisher**. Before opening the file, compare its SHA-256 with [Setup.sha256](https://github.com/bochkov1986/Feather-Photos-Manager-Releases/releases/download/v0.144.13/Setup.sha256).

Run the installer and open Feather from the Start menu. Choose your language and review the five documents. If you agree, select both checkboxes and continue.

**Already using 0.144.12?** Open **Settings → Check for updates** and choose **Update now**. Feather will restart. You don't need a GitHub account or token.

The `.fpu` file updates 0.144.12 only. GitHub’s *Source code* archives cannot install Feather.

![Feather workspace with a sample account, September 4–6 selected and a local Photos folder](https://github.com/user-attachments/assets/ef132de2-ced3-4016-ada5-6abf3420939b)

*Example download for September 4–6. Both dates are included.*

## Your first download

1. Choose **Add account** and select the Google account you want to use. Choose the search language that matches the dates you see in Google Photos.
2. Start with one day that has a few photos. Choose a destination folder and a date format. Check the account and dates at the top of the window.
3. Select **Download date range**. Sign in to Google in Chrome if prompted. You can stop the operation or review it in **Activity log**.
4. Open a few downloaded photos and videos. Check for missing files before you try a larger range.

Feather warns you about dates you’ve downloaded recently. You can switch accounts between downloads.

> **Before deleting anything**, verify the files and keep a separate backup. **Move to Trash** acts on the selected dates. **Empty Trash** can permanently delete **everything in that account’s Trash**, including items outside those dates.

## Updates on your schedule

By default, Feather checks GitHub at startup and every 15 minutes while open. An orange dot beside **Settings** indicates an available update. You can install it, ask for a reminder in an hour, or skip that version.

<details>
<summary><strong>Set up automatic installation</strong></summary>

Open **Settings → Update settings**. Enable **Install signed updates automatically**, choose a local time in 12- or 24-hour format and select **Save**.

Windows Task Scheduler can run the update while Feather is closed. Leave the PC awake and your Windows account signed in. Feather may reopen when installation finishes.

![Example of a daily update at 22:55 in 24-hour format](https://github.com/user-attachments/assets/56b6fa8a-c161-4bf1-90e1-77763a6434d8)

</details>

## Requirements and languages

- **Windows 10 or 11 (64-bit)** with Google Chrome, Microsoft Edge WebView2 Runtime and .NET Framework 4.8. Python is included.
- **Interface languages** include Arabic, English, Hebrew, Italian, Russian and Spanish.

## Privacy and support

Feather uses Chrome to work with Google Photos. It stores account details, settings, Chrome sessions and logs on this PC. Review the terms and privacy policy under **Settings → Legal & Privacy**.

For help, email [Dmitriy Bochkov](mailto:bochkov1986@gmail.com) with your Feather version and the steps that led to the problem. **Settings → Support report** saves a report on your PC. Remove private details before sharing it. Never send passwords, cookies or sign-in codes.

---

Feather Photos Manager is an independent application by **Dmitriy Bochkov (Rc Hobby il)**. Google does not sponsor or endorse it. The proprietary public beta is licensed for personal use or authorized evaluation.
