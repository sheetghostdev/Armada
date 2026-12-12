# Armada

A turn-based naval strategy game on a tiny hex planet. Android test builds.

## Install and get updates with Obtainium

1. Install [Obtainium](https://github.com/ImranR98/Obtainium/releases) on your Android phone.
2. In Obtainium tap **Add App** and paste: `https://github.com/sheetghostdev/armada`
3. Tap **Add**, then **Install**. Allow installs from Obtainium if Android asks.
4. When a new version is released, Obtainium shows an update. Tap **Update**.

## Releasing a new version (maintainer)

1. Replace `app/src/main/assets/index.html` with the latest game build.
2. Commit, then tag and push: `git tag v0.2.0 && git push origin main --tags`
3. GitHub Actions builds a signed APK and attaches it to a new release. Obtainium picks it up.

Signing key: `signing/armada.jks` keeps every build signed the same way so updates install over the old version. Keep this file; losing it means testers must uninstall and reinstall.
