# Christmas Tree

An interactive 3D Christmas tree you can hang your own photos on. Plain HTML and WebGL, with nothing to install.

## Open it

Open `index.html` in Chrome.

## Use it

- **Turn and zoom:** drag to rotate, scroll or pinch to zoom.
- **Photos:** click **Add photos** or drop them on the page (up to 40). Click one to enlarge it.
- **Scatter / Gather:** break the tree into lights and bring it back.
- **Album & music:** add captions, choose a song, or export one page with your photos inside.
- **Gestures:** with the camera on, move your hand sideways to turn the tree (hold it near the edge of the picture to keep turning), pinch to enlarge the front photo, spread all five fingers wide to scatter, and hold a fist to gather.

Photos and songs you add stay in your browser. They are not uploaded and are not part of this repository.

## Files

- `index.html`: the whole page
- `music.js` (optional, not in this repository): a default song. Without it, the page plays a built-in music box version of Jingle Bells

## Credits

- Music: "Jingle Bells" (1857, public domain), synthesized in the browser.
- Hand tracking: MediaPipe Hands, loaded only when Gestures is turned on.
