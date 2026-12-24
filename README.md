# MyStudy HQ

A mobile-first CBSE study tracker PWA. It currently stores data locally in the browser on this device.

## Included
- Six CBSE subjects
- Chapter progress and revision status
- Daily planner and task completion
- Focus timer that logs completed sessions
- Test score tracking
- Mistake notebook
- Rule-based study analysis from saved data
- PWA manifest and offline service worker

## Run / publish
A PWA must be served over HTTPS (or localhost) to install. Upload all files in this folder to a static hosting service such as GitHub Pages or Netlify, then open the HTTPS link in Chrome on Android and choose **Install app** or **Add to Home screen**.

## Important
This first version stores information in this browser's local storage. Clearing browser data can erase it, and it does not sync across devices. Export/backup and cloud sync can be added next. The Study Mentor is currently rule-based, not connected to a live AI API.
