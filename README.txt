OLI TYPING ARENA  -  Practice. Play. Improve.
=============================================

FILES (keep all together in one folder, exactly like this)
  OLI-TYPING-ARENA/
    index.html        <- the app page
    style.css         <- design
    script.js         <- all the logic (practice, custom text, 4 games, results, settings)
    manifest.json     <- makes it installable (PWA)
    service-worker.js <- makes it work offline
    assets/icon-192.png, assets/icon-512.png

QUICK TRY ON YOUR PC (no install)
  Double-click index.html. Everything works (practice, games, saving).
  (Install + offline need hosting - see below.)

HOST FREE ON GITHUB PAGES (needed for "Install App")
  1. Go to https://github.com and create a free account.
  2. Click "+" (top right) > New repository. Name: oli-typing-arena. Choose "Public". Create it.
  3. Click "uploading an existing file". Open the OLI-TYPING-ARENA folder on your PC,
     select ALL files inside it (index.html, style.css, script.js, manifest.json,
     service-worker.js AND the assets folder) and drag them into the page.
     (Do not upload the zip itself; upload the files.)
  4. Click "Commit changes".
  5. Go to Settings > Pages. Under "Branch" choose "main" and folder "/ (root)". Save.
  6. Wait 1-2 minutes. Your link will be:  https://YOUR-USERNAME.github.io/oli-typing-arena/

INSTALL ON WINDOWS
  1. Open your link in Chrome or Edge. Wait for the message "Ready to work offline".
  2. Click the "Install App" button in the app (or the install icon at the right end
     of the address bar, or menu > "Install OLI TYPING ARENA").
  3. It opens like a normal app and appears in the Start menu. Works offline after that.

IF YOU CHANGE A FILE LATER
  Change CACHE = 'oli-typing-arena-v1' to v2 in service-worker.js, upload again.

TIPS FOR CUSTOM TEXT (your teacher's pages)
  Custom Text > paste the text > START TYPING. At the end you see correct (green),
  wrong (red) and missing (orange) letters plus a list of words to practise.
