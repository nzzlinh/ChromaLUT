# Privacy Policy — ChromaLUT (3D LUT Studio for α6000)

*Last updated: January 2, 2027*

**ChromaLUT** is a companion app for converting 3D LUTs and syncing them over local Wi-Fi Direct to a Sony α6000 running the Recipe Lab 3D LUT Fork. We do not track you and do not sell data. The only data we ever receive is a log that you choose to send.

## 1. Data We Collect
**Nothing without your action.** All LUT files, sample photos, camera calibration curves (`curves.json`), and settings remain strictly on your device in app-private storage.

**Logs you send.** The app keeps a log of its last steps on your phone. When you open "Send log" it shows you the log, and it is sent only when you tap "Send to the developer". A report holds the app version, the phone model and Android version, the steps the app took, what the camera answered (model, firmware, battery, error codes), and the note you may add. It holds no photos, looks, passwords, Wi-Fi names or serial numbers. Reports are used only to find and fix problems, are stored with Cloudflare, and are deleted after 90 days. Your IP address is used to limit the number of reports and is not stored with them. To have a report deleted earlier, write to us with its number. With "Share or copy" you decide yourself where the log goes.

**Photos you share.** Frames and their text are made on your phone. When you tap Share, Instagram or Facebook, the framed photo goes to the app you choose, and that app's own policy then applies. Framed photos keep the camera model, lens, exposure, date and the name of the film look, but not the location or serial numbers.

## 2. Permissions Used & Why
- **Camera (`android.permission.CAMERA`):** Used **only** to scan the local Wi-Fi QR code displayed on your camera's screen (`Sync recipes` / `Transfer to phone`). Camera frames are processed strictly in-memory on-device and are never saved or transmitted.
- **Wi-Fi (`ACCESS_WIFI_STATE`, `ACCESS_NETWORK_STATE`, `CHANGE_NETWORK_STATE`):** Used **only** to connect directly to your camera's Wi-Fi hotspot for transferring `.RLT` LUTs, `.YML` recipes, and photos. This traffic never leaves your local camera link.
- **Internet (`INTERNET`):** Used **only** when you install or download Recipe Lab in the app, or send a log. For Recipe Lab, the app fetches one file from its GitHub release (`github.com`). GitHub sees your IP address, as with any download. See [GitHub's privacy statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).
- **USB (host mode):** Used **only** to check your camera's model, firmware and battery and to install Recipe Lab on it. What the camera reports is shown to you and not stored.
- **File / Photo Picker (Android Storage Access Framework):** Used **only** when you explicitly choose a `.cube`, `.png` HaldCLUT, `.ARW`/`.JPG` photo, or `curves.json` file to import, or photos to put a frame around.
- **Your photo gallery:** Photos you download from the camera, and photos you frame, are saved in your phone's gallery (albums "ChromaLUT" and "ChromaLUT framed"). When Recipe Lab noted which look a photo was taken with, the app writes the name of that look into the blank description of the downloaded copy. The app needs no permission for this and sees only the photos it saved or you picked.

## 3. Third-Party Services, Analytics & Ads
- **No analytics SDKs** (no Firebase Analytics, no Crashlytics, no telemetry).
- **No advertising SDKs.**
- **GitHub** hosts the Recipe Lab file that the app downloads on request.
- **Ko-fi and GitHub links** ("Support the project", "Report a problem") open in your browser only when you tap them; those sites' own policies then apply.
- **Cloudflare** receives and stores the logs you choose to send.
- **No automatic uploads, no user accounts.**

## 4. Deleting Your Data
Uninstalling **ChromaLUT** (or clearing app storage in Android Settings) permanently deletes all imported LUTs, calibration curves, and cached preview photos stored by the app. Photos saved in your gallery stay there until you delete them.

## 5. Trademark & Independence Notice
ChromaLUT is an independent, unofficial application and is not affiliated with, endorsed, or sponsored by Sony Corporation, Fujifilm, Kodak, Leica, Canon, Ricoh, or Hasselblad.

## 6. Contact
For privacy questions or support, please open an issue at:  
`https://github.com/nzzlinh/ChromaLUT/issues`
