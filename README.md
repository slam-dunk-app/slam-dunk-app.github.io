# slam-dunk-app.github.io

The SLAM Dunk website, served by GitHub Pages.

- `index.html`: the home page. In `media/`, `viewer.mp4` and `hub-map.webp`
  show a real recording replayed in the hub's viewer, the phone screens are
  stills of the app's design mock, and `aprilgrid.svg` and `calibration.svg`
  are drawn: calibration isn't in the app yet, and the backend section has
  placeholder text until there are more backends than OpenVINS.
- `pair.html` (`/pair`): where the hub's pairing code leads when the app isn't
  installed. The code is a link, `https://slam-dunk-app.github.io/pair#v=1&hub=…`;
  see `docs/phone-transfer.md` in
  [slam-dunk](https://github.com/slam-dunk-app/slam-dunk).
- `.well-known/assetlinks.json`: lets that link open the app (Android App
  Links). It lists the package `io.github.slam_dunk_app.slamdunk` and the
  SHA-256 of the certificates it's signed with: the release key, and a debug key
  for development. Add a developer's debug key here for links to open their
  builds.
- `.nojekyll`: serve the files as they are, including `.well-known`.
