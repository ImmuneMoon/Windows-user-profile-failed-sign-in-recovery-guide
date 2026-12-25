# 📋 Universal Windows Profile & App Recovery Guide

![Windows 10 | 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows&logoColor=white)
![Fixes temporary profiles and failed sign-ins](https://img.shields.io/badge/Fixes-temporary%20profile%20%7C%20failed%20sign--in-6f42c1)
![Tools: Registry Editor, SFC](https://img.shields.io/badge/Tools-Registry%20Editor%20%7C%20SFC-5c2d91)
[![Last updated](https://img.shields.io/github/last-commit/ImmuneMoon/Windows-user-profile-failed-sign-in-recovery-guide?label=updated)](https://github.com/ImmuneMoon/Windows-user-profile-failed-sign-in-recovery-guide/commits/main)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey)](LICENSE)

**📄 [Download the PDF](Windows-user-profile-failed-sign-in-recovery-guide.pdf)**

## 📖 Overview
The **Universal Windows Profile & App Recovery Guide** is a step-by-step troubleshooting manual designed to help users resolve the common Windows issue where a user profile becomes corrupted (often due to sudden power loss or system crashes), causing Windows to boot into a looping "Temporary Profile." 

This guide provides a reliable method to restore your original user profile without needing to reinstall the operating system or lose personal data.

## ⚠️ Important Disclaimer
**Proceed with caution.** Phase 1 of this guide requires modifying the Windows Registry (`regedit`). 
* Incorrectly modifying the registry can cause serious, system-wide issues. 
* Always ensure you are following the exact paths and modifying the correct keys as specified in the guide.
* It is highly recommended to back up the registry or create a System Restore point before beginning.

## 🚀 How to Use
Download the PDF above, or read on below. Follow the instructions in order from Phase 1 to Phase 3.

---

<!-- guide:start -->

## Why This Happens
This issue is commonly triggered when an unexpected power drop (such as a thunderstorm outage) or an aggressive program hang abruptly cuts off a user registry hive while files are actively writing. Windows flags the user profile as corrupted on the next boot cycle and shunts your login sequence into a looping temporary path.

## Phase 1: Breaking the Profile Loop via Registry Editor
1. Boot into Windows. If you are permanently stuck on a flashing "Preparing Windows" interface, press and hold the machine's physical power switch for 10 seconds to force a deep shutdown, then launch into Safe Mode.
   * **To reach Safe Mode:** at the sign-in screen, hold **Shift** while you click the power icon at the bottom right and choose **Restart**. If Windows can't reach the sign-in screen, force it off as above while it's starting, two or three times in a row, until it shows a blue **Automatic Repair** screen; then click **Advanced options**.
   * On the blue **Choose an option** screen, click **Troubleshoot** ▸ **Advanced options** ▸ **Startup Settings** ▸ **Restart**. When the numbered list appears, press **4** (or **F4**) for **Enable Safe Mode**.
   * Sign in to an account with administrator rights. The temporary profile is fine for this.
2. Press the `Windows Key + R` to prompt the Run field, input `regedit`, and hit **Enter**.
   * Click **Yes** when Windows asks **Do you want to allow this app to make changes to your device?** The **Registry Editor** window opens.
3. In the left panel directory tree, expand the folders to drill down into this exact path:
   `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList`
   * **Quicker way:** click in the address bar just under the menu at the top of Registry Editor, delete what's there, type or paste the path above, and press **Enter**.
   * **Optional backup first:** right-click `ProfileList`, choose **Export**, save the file to your Desktop with a name you'll recognise, and click **Save**. Double-clicking that file later puts these entries back as they were.
4. Expand the `ProfileList` category folder and scan the bottom of the list for your unique account string keys (e.g., look for "twin folders" where one ends in `-1001` and the other ends in `-1001.bak`).
   * The ending may be another number, such as `-1000` or `-1002`, and the pair isn't always at the bottom. Account keys are long names that start with `S-1-5-21-`.
   * **To be sure it's yours:** click a key and look in the right pane for `ProfileImagePath`. Its **Data** column shows `C:\Users\` followed by an account's folder name. The pair for your account both show your folder.
   * **If there's only the `.bak` key** and no twin, skip the first rename in step 5 and just do the second (remove `.bak`).
5. **Execute the Registry Swap:**
   * Right-click the folder without `.bak` (the one ending natively in `-1001`), select **Rename**, and append `.old` to the end of the text string.
   * Right-click the folder with `.bak` (the one ending in `-1001.bak`), select **Rename**, and carefully delete the `.bak` extension so it ends cleanly with just the profile numbers.
6. Click on your newly targeted clean folder. Look over at the right-side configuration pane:
   * Double-click the `State` item, change the Value data field to `0`, and click **OK**.
   * Double-click the `RefCount` item (if visible in your menu), shift its data value to `0`, and click **OK**.
   * The clean folder is the one you just renamed, whose name no longer ends in `.bak`. Double-clicking an item opens a small edit box: select everything in the **Value data** box, type `0`, and click **OK**.
   * **The window:** Registry Editor saves each change as you make it. Close it with the **X** at the top right.
## Phase 2: Resolving System File Inconsistencies
1. Click your Start menu icon, input `cmd`, right-click **Command Prompt**, and choose **Run as administrator**.
   * Click **Yes** when Windows asks for permission. The window's title starts with **Administrator:**, which means it can repair system files.
2. Input `sfc /scannow` and press **Enter**.
   * `sfc` is the System File Checker built into Windows. `/scannow` tells it to check every protected system file now and replace damaged ones from a stored copy.
3. Allow the scanning utility to cross 100% verification to repair broken or open structural dependencies left behind by the sudden system power cuts.
   * It prints **Beginning system scan. This process will take some time.**, then counts up **Verification** to **100% complete**. It can take a while, often several minutes or more.
   * **Went well:** **Windows Resource Protection did not find any integrity violations.** or **Windows Resource Protection found corrupt files and successfully repaired them.**
   * **If it says it found corrupt files but was unable to fix some of them:** run `DISM /Online /Cleanup-Image /RestoreHealth` in the same window (it repairs Windows' stored copy of its files from Windows Update, so it needs the internet, and can take a while), then run `sfc /scannow` again.
   * **If it says you must be an administrator:** the window wasn't opened with **Run as administrator**. Close it and go back to step 1.
   * **The window:** don't close it while the scan is running, because that stops the scan. Once it shows its result and the prompt comes back, you can close it.
4. Exit out of all panels and choose **Start > Power > Restart** to load back into your genuine profile workspace.

## Phase 3: Optional Universal App Cache Purge (For Any Broken App)
If you land safely on your authentic desktop background but find that a specific desktop application instantly locks up, crashes, or refuses to launch due to lingering "dirty" data blocks left behind by the power cut, you can clear its local data profile:

1. Press the `Windows Key + R` combination on your keyboard.
2. Input `%appdata%` into the empty Run dialog field and hit **Enter**.
   * `%appdata%` is a shortcut to your account's app settings folder (`C:\Users\<your user name>\AppData\Roaming`). It opens in File Explorer.
3. In the folder that opens, look for the directory named after the software developer or the application itself (e.g., the name of the program that froze).
4. Right-click and **Delete** that specific application folder completely.
   * Close the app first. If Windows says the folder or a file in it is open in another program (unsure of the exact wording), the app is still running: close it, or end it in Task Manager (**Ctrl+Shift+Esc**, click the app, **End task**), then delete again.
   * This resets the app's settings and anything it saved only on this PC, and you'll usually have to sign in to it again. The folder goes to the Recycle Bin, so if you lose something you needed, open **Recycle Bin** on the desktop, right-click the folder, and choose **Restore**.
5. **Optional Second Location:** If you do not see the app name there, press `Windows Key + R` again, type `%localappdata%`, press **Enter**, and check for the folder there.
   * `%localappdata%` is the same idea for app data kept only on this PC (`C:\Users\<your user name>\AppData\Local`).
6. **Launch the software:** Windows will instantly rebuild a fresh, completely uncorrupted version of these directories the next time you fire up the application, clearing away any localized software glitches.
7. **Empty it from the Recycle Bin** once the app works again. Most apps keep your saved sign-in in that folder, so don't leave it lying around: open **Recycle Bin** on the desktop, right-click the folder, choose **Delete**, then **Yes**.

<!-- guide:end -->

## ☕ Support the Project

If you find this project helpful and want to support further development by Fulllion Creative Works, consider leaving a tip!

* [Donate via PayPal](https://www.paypal.com/donate/?hosted_button_id=LCDZX75HR4CLC)
* [Support on Ko-fi](https://ko-fi.com/fulllion)

---
© 2026 Fulllion Creative Works. All rights reserved.
