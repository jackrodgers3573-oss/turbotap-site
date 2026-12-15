# turbotapdragracing.com — GitHub Pages site

Static site for Turbo Tap Drag Racing: landing page, privacy policy, support page,
and app-ads.txt for AdMob verification. No trackers, no external fonts/scripts.

Resulting URLs once live:
- https://turbotapdragracing.com/            (marketing URL)
- https://turbotapdragracing.com/privacy/    (privacy policy URL for App Store Connect + AdMob)
- https://turbotapdragracing.com/support/    (support URL)
- https://turbotapdragracing.com/app-ads.txt (AdMob verification)

## Easy steps for Jack

### 1. Create the GitHub repo
1. Go to github.com, sign in as jackrodgers3573-oss.
2. Click + (top right) -> New repository.
3. Name it: turbotapdragracing.com  (any name works; this one is clear)
4. Set it Public (required for free GitHub Pages). Do NOT add a README/.gitignore.
5. Click Create repository.

### 2. Upload the site files
1. Unzip turbotap-site.zip on your computer.
2. In the new repo, click "uploading an existing file" (or Add file -> Upload files).
3. Drag in ALL contents of the unzipped folder: index.html, app-ads.txt, CNAME,
   icon-1024.png, and the privacy and support folders. (Drag the contents, not
   the outer folder, so index.html sits at the repo root.)
4. Click Commit changes.

### 3. Turn on GitHub Pages
1. In the repo, click Settings -> Pages (left sidebar).
2. Under "Build and deployment", Source: Deploy from a branch.
3. Branch: main, folder: / (root). Click Save.
4. Under "Custom domain", type turbotapdragracing.com and click Save.
   (The CNAME file in the repo already contains this; GitHub may fill it in.)
5. Wait for the DNS check to pass (can take a few minutes to a few hours),
   then tick "Enforce HTTPS" when it becomes available.

### 4. Porkbun DNS records
1. Go to porkbun.com -> Account -> Domain Management.
2. Click the DNS/details icon next to turbotapdragracing.com.
3. Delete any existing A / ALIAS / CNAME records for the root (@) and www
   that Porkbun added by default (parking records).
4. Add these four A records (Host: leave blank or @, TTL: default/600):
   - A   @   185.199.108.153
   - A   @   185.199.109.153
   - A   @   185.199.110.153
   - A   @   185.199.111.153
5. Add one CNAME record:
   - CNAME   www   jackrodgers3573-oss.github.io
6. Save. DNS usually propagates within an hour; worst case a few hours.

### 5. Email forwarding for support@ (recommended)
The site lists support@turbotapdragracing.com. Set up free forwarding so it
reaches your real inbox:
1. Porkbun -> Domain Management -> turbotapdragracing.com -> Email Forwarding.
2. Add: support@turbotapdragracing.com -> your personal email.
3. Confirm if Porkbun sends a verification email.

### 6. Verify it's live
- Open https://turbotapdragracing.com/ — landing page loads over HTTPS.
- Open https://turbotapdragracing.com/app-ads.txt — shows one line:
  google.com, pub-6101999314092810, DIRECT, f08c47fec0942fa0
- Then paste the privacy/support/marketing URLs into App Store Connect,
  and the privacy URL into AdMob Privacy & messaging.
