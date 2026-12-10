CONEK — web version (Teach · Engage · Assess)
=============================================

Files in this folder
  index.html             the app (everything is inside this one file)
  sw.js                  lets the app open offline after the first visit
  manifest.webmanifest   lets Chrome/Edge install it as an app
  icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png, conek.ico   app icons

Put it online for free with GitHub Pages
  1. Sign in at https://github.com.
  2. New site: click "+" (top right) > New repository, give it a name (for example: conek),
     choose Public, then click "Create repository".
     Already have one (for example jgm-apps/iconek)? Just open it.
  3. Click "Add file" > "Upload files" (on a new repository: "uploading an existing file").
     Open this folder, select ALL the files inside it and drag them into the box.
     Drag the files themselves, not the folder. Then click "Commit changes".
     If GitHub asks, let the new index.html replace the old one.
  4. Settings > Pages. Under "Build and deployment": Source "Deploy from a branch",
     Branch "main" and "/ (root)". Click Save.
  5. Wait 1–2 minutes. Your app is at:
        https://YOUR-GITHUB-NAME.github.io/REPOSITORY-NAME/
     (for jgm-apps/iconek:  https://jgm-apps.github.io/iconek/ )

  Updating later: upload the new files the same way. Conek checks for a new version each
  time it opens online. If you still see the old one, press Ctrl+Shift+R (Cmd+Shift+R on a Mac).
  The version is shown at the bottom of the Theme panel.

  If you see "404 File not found":
  - the file must be called exactly  index.html  (not "index (1).html") and sit at the top of
    the repository, not inside a folder;
  - Settings > Pages must say "Deploy from a branch", main, / (root).

Install it on your laptop
  Windows: run "Install Conek.bat" (from Conek-for-Windows.zip) for a Desktop and Start-menu icon.
  Open your address in Chrome or Edge and click the Install icon in the address bar
  (or menu > "Install Conek"). After the first visit it also opens offline.
  Live class, screen sharing and the maths editor need the internet.

Add it to Google Sites
  - As a button/link: Insert > Button, paste your GitHub Pages address.
  - As a page: Pages > + > Full page embed > By URL, paste the address.
    (Inside Google Sites some features may be limited — full screen, microphone, camera
    and saving files. Use "Open in new window" for those.)

Notes
  - Your work is saved in the browser on each device. Use Save > Download session /
    Upload session to move work between devices.
  - PowerPoint (.pptx), Word (.docx) and PDF files open as slides. From Google Slides,
    choose File > Download > Microsoft PowerPoint (or PDF).

LIVE CLASS (students join on their own devices)
- Open Conek from your GitHub Pages address (not a downloaded file), with internet.
- Class > Live class > Start live class. "Show on the board" opens the join screen:
  students scan the QR code or open the link and type the code.
- Let students in (Let in / Let everyone in), then "Start the lesson". Keep your tab open
  during the lesson — your laptop connects everyone.
- Feedback tab: every sticker and kind word students give each other.
- Class work > Progress: who is working, stuck, done or away from the task (with time away).
- Some strict school Wi-Fi networks block these direct connections — try it once at school
  before the lesson. If a phone keeps saying "connecting", switch it to mobile data (or the
  other way round).

SHORTER JOIN LINKS
  Students can also open your address and type the code on the join screen.
  Even shorter, free: rename your repository to  YOUR-GITHUB-NAME.github.io
  (Settings > General > Repository name). Your address becomes
  https://YOUR-GITHUB-NAME.github.io/
  Your own domain (about $10–15 a year): buy one, then Settings > Pages > Custom domain,
  add the DNS records GitHub shows you, and tick "Enforce HTTPS".

Conek has no AI features.
