# RFS2027 assembly review

Interactive 3D model of the RFS2027 rocket-deployed boat: printed hull and lid, thrusters, carrier PCB v2.6,
every module, wire, screw and nut. Open `index.html` in any browser, or host it with GitHub Pages:

1. Create a new public repository on GitHub (for example `rfs2027-review`).
2. Upload `index.html` (and this README) to it: **Add file -> Upload files**, then **Commit changes**.
3. Go to **Settings -> Pages**. Under *Build and deployment*, set **Source** to *Deploy from a branch*,
   **Branch** to `main` and folder `/ (root)`, then **Save**.
4. After a minute the page is live at `https://<your-username>.github.io/rfs2027-review/`.
   Send that link to reviewers.

Everything (geometry and part data) is inside `index.html`; it only loads three.js and two fonts from public CDNs.
Drag to rotate, scroll or pinch to zoom, tap a part to see what it is, where it sits, how it is held and when it is installed.
