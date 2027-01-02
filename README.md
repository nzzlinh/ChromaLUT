# ChromaLUT

An Android app that turns `.cube` and HaldCLUT looks into looks a **Sony α6000** applies itself, in the viewfinder and in its JPEGs. See how a look will come out, then send it to the camera over Wi-Fi.

**[Download the APK](https://github.com/nzzlinh/ChromaLUT/releases)** (Android 10 or later)

> **Early version.** Installing Recipe Lab over USB-OTG works on a real phone and α6000. How closely the preview matches the camera's own JPEGs has not been measured yet, so take the colour figures as estimates.

<p>
  <img src="images/install.png" width="200" alt="Installing Recipe Lab on the camera over a USB-OTG cable">
  <img src="images/connect.png" width="200" alt="Guide: hold C1 on the camera to show its QR code">
  <img src="images/looks.png" width="200" alt="A film look from the built-in browser, before and after">
  <img src="images/preview.png" width="200" alt="Preview of a look, before and after">
  <img src="images/accuracy.png" width="200" alt="Tone curve and estimated colour error of a look">
</p>

## What it does
- Has 60 free film looks built in: color negative, slide, black and white, instant and creative. See each on your own photo and send it to the camera. They work without internet.
- Imports `.cube` 3D LUTs and HaldCLUT pictures, and keeps them in a library on the phone.
- Previews each look as the camera will render it, with the estimated colour error.
- Sends looks to the camera's 16 slots over the camera's own Wi-Fi.
- Calibrates the preview to your camera from a RAW+JPEG photo.
- Checks the camera's firmware and installs Recipe Lab over a USB-OTG cable.

## What you need
- **Sony α6000 (ILCE-6000) with firmware 3.21.** Other cameras are not supported.
- **The [3D LUT fork of Recipe Lab](https://github.com/nzzlinh/recipe-lab-sony-pmca)** on the camera. ChromaLUT can download and install it.

Installing Recipe Lab changes the software on your camera. Sony has not approved this, and you do it at your own risk.

## Install
1. Download the newest `ChromaLUT-….apk` from [Releases](https://github.com/nzzlinh/ChromaLUT/releases).
2. Open it, and allow your browser or file app to install apps when Android asks.

Then, in the app:
1. Connect the camera with a USB-OTG cable and tap **Check FW & install Recipe Lab**.
2. In Recipe Lab on the camera, hold **C1** for about a second. A QR code appears.
3. Tap **Scan camera QR** in the app and point the phone at the camera's screen.

Every release has a `.sha256` file. All versions are signed with the certificate with this SHA-256:
`4F:1E:D4:90:2F:26:77:01:B1:4A:14:A7:C2:51:E7:74:6B:56:7C:A4:58:70:26:F2:14:0A:88:15:47:22:76:E9`

## Good to know
- No account, no ads, no tracking. See the [privacy policy](PRIVACY-POLICY.md).
- ChromaLUT is free. A paid Pro version with extra features may follow later.
- The source code is not published; this repository holds the releases. See the [terms of use](LICENSE.txt).
- Found a problem? [Open an issue](https://github.com/nzzlinh/ChromaLUT/issues). To support the project: [Ko-fi](https://ko-fi.com/linhnguyenduy).

ChromaLUT is an independent, unofficial app and is not affiliated with, endorsed or sponsored by Sony, Fujifilm or any other camera or film maker. The built-in film looks are approximations, not made or approved by the makers of the films. They are by Pat David, Marc Roovers, Jan Lohse, Jeremie Louvaert and slay (slaycamera.com), under CC BY-SA 4.0, CC BY 4.0 and MIT; the app names the author, licence and source of each. Sample photo in the screenshots: John K Thorne, CC0, via Wikimedia Commons.
