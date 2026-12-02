# IMPACT Trainer Hub

The trainer website for the IMPACT Study (Josse Lab, York University): the exercise program with videos, the pain and soreness modifications, the cycling calculators and the training rationale.

This is a read-only copy for trainers. It runs entirely in the browser and has no AI built in.

The site asks for a trainer passcode. The Hub's text is stored encrypted in `data/hub-data.enc` and is unlocked in the browser with the passcode. Videos and images are not encrypted.

## Updating the site

1. Edit the content in the IMPACT Trainer Hub app as usual.
2. On the Hub's home page, click **Export data for GitHub**.
3. The export has to be locked with the passcode before it goes on GitHub: give it to Claude to produce a new `data/hub-data.enc`, then replace the old one in this repository. Never upload the unlocked `impact-hub-data.json` here.
4. If you added or changed an exercise video, the site has to be rebuilt so the new video is included.

GitHub Pages republishes the site a minute or two after each change.
