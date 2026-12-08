# DentaCapture Pro — Offline Android APK Project (GitHub Actions Ready)

This is a complete, native Android project wrapping **DentaCapture Pro** (guided clinical dental photography + patient medical file + FDI odontogram + offline IndexedDB storage) so it runs **100% offline** on any Android phone or tablet—with native camera permissions, gallery import, PDF printing, Downloads export, and the custom DentaCapture Pro app icon.

## How to Get Your APK via GitHub (No Android Studio Needed)

1. **Create a new GitHub repository** (e.g. `dentacapture-pro-android`) on github.com.
2. **Upload all files from this folder** (make sure the `.github/workflows/build-apk.yml` file is included!) and commit to the `main` branch.
   - Via Git CLI:
     ```bash
     git init
     git add .
     git commit -m "Initial DentaCapture Pro offline Android app"
     git branch -M main
     git remote add origin https://github.com/YOUR_USERNAME/dentacapture-pro-android.git
     git push -u origin main
     ```
3. **Download your APK**:
   - Open your repository on GitHub → click the **Actions** tab → click the **Build DentaCapture Pro Android APK** workflow run.
   - Once it finishes (~2 minutes), scroll down to **Artifacts** and click **DentaCapture-Pro-Android-APK** to download `DentaCapture-Pro-Offline.apk`.
4. **Install on Android**: Transfer the `.apk` to your Android phone/tablet, tap it, allow "Install from unknown sources" if prompted, and launch **DentaCapture Pro** completely offline!
