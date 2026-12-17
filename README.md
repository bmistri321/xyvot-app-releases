# Xyvot app releases

Public beta APK downloads for Xyvot Manager and Chef (KDS). Source repos stay private; only signed beta APKs are published here.

## Current beta
- Manager beta 2.3.37: https://github.com/bmistri321/xyvot-app-releases/releases/download/manager-beta-v2.3.37/Manager-beta-2.3.37.apk
- Chef beta 1.0.91: https://github.com/bmistri321/xyvot-app-releases/releases/download/chef-beta-v1.0.91/KDS-beta-1.0.91.apk

## How updates reach installed apps (dev only)
- Version JSON stays on dev.xyvot.com (`/manager/manager-version-beta.json`, `/kds/kds-version-beta.json`) with `apkUrlGithub` pointing at the release asset.
- `apkUrl` stays on dev.xyvot.com because older installed builds allowlist only that host; the dev APK URL 307-redirects to the GitHub release asset, so the APK bytes come from GitHub, not Vercel or Supabase.
- Builds after 2.3.37 / 1.0.91 also allowlist github.com, so a later release can point `apkUrl` straight at GitHub once those builds are installed.

## Next beta release
1. Create a prerelease here (tag `manager-beta-vX.Y.Z` / `chef-beta-vX.Y.Z`) and upload the signed APK.
2. In xyvot-site `dev-website`: update the `vercel.json` redirect destinations and both version JSON files (version, hashes, `apkUrlGithub`). Do not commit APK binaries to the website repo.
3. Verify the GitHub asset and the dev link both download with the JSON SHA-256.
