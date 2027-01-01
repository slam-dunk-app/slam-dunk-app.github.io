# slam-dunk-app.github.io

The SLAM Dunk website, served by GitHub Pages.

- `index.html`: the home page. In `media/`, `viewer.mp4` and `hub-map.webp`
  show a real recording replayed in the hub's viewer, and `backends.webp` is
  the hub's 3D view of one recording processed with each backend at half speed
  (`SLAM_DUNK_HUB_RATE=0.5`). `board.webp` is the hub's calibration board. The
  phone screens are stills of the app's design mock; in `calibration.webp` it
  films a generated photo of a laptop with `board.webp` put on its screen, and
  the green dots lie on the board's corners, drawn larger than in the app. The
  white dots the app shows for the views taken so far are left out.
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
