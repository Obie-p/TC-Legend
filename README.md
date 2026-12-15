# Colour Legend – Trimble Connect 3D Viewer extension

Colours objects in the 3D Viewer by any property value (Phase, Profile, Material, a UDA, and so on)
and shows a matching legend in a side panel. Each legend row has a checkbox to show or hide that group.

## Files
- `index.html`: the whole extension (UI + Workspace API calls)
- `manifest.json`: tells Connect where the extension lives
- `icon.png`: add your own small icon (e.g. 48×48)

## Deploy
1. Host the files on a free **HTTPS** static host. GitHub Pages is the simplest, and you can do it all in
   the browser without installing git:
   1. Sign in at github.com (a free account is fine) and click **New repository**.
      Name it e.g. `tc-legend` and set it to **Public**. (Pages on a free account only works for public repos.
      The code holds nothing secret, and any hosted page's source can be viewed anyway.)
   2. In the new repo, click **Add file → Upload files** and drop in `index.html`, `manifest.json`
      and `icon.png`. Click **Commit changes**.
   3. Go to **Settings → Pages**. Under *Build and deployment*, set Source to **Deploy from a branch**,
      Branch to **main**, folder **/ (root)**, then **Save**.
   4. Wait a minute or two. The site appears at `https://<your-username>.github.io/tc-legend/`.
      Check that `https://<your-username>.github.io/tc-legend/manifest.json` opens in the browser.

   GitHub Pages sends the CORS header Connect needs (`Access-Control-Allow-Origin: *`), so there's
   nothing extra to configure. Any other static host works too, as long as it serves HTTPS and allows CORS
   on `manifest.json`.
2. In `manifest.json`, replace `YOUR-HOST/tc-legend` with your real address, e.g.
   `https://<your-username>.github.io/tc-legend`. You can edit the file directly on GitHub
   (open it → pencil icon → **Commit changes**). Pages republishes in about a minute.
3. In Trimble Connect for Browser: **Project Settings → Apps & Capabilities → Add Custom**,
   then paste the URL of `manifest.json` (not `index.html`).
4. Open the 3D Viewer. The extension shows up as a side panel.

## Use
1. Load your models in the 3D Viewer.
2. Click **Scan loaded models**. This reads properties for every loaded object and lists every
   property found (most common first), named `PropertySet.Property`.
3. Pick a property and click **Apply colours**.
   - Tick **Keep existing colours** to leave the view's colours alone. The legend then shows the
     colour each group already has. If a group holds several colours, the most common one is shown
     and the row is marked *mixed colours*.
   - Pick **(Current colour in view)** to group objects by their colour alone, for example after
     colouring them with Connect's own tools. Click a label to type a name for that colour.
4. Use the checkboxes to show or hide groups. **Hide others** hides objects that don't have the
   property. **Reset** restores the original colours.

## Notes
- Colours and the legend are per viewer session. Everyone who opens the extension sees
  the same legend for the same property.
- Scanning very large models takes a while, because properties are read in batches of 500.
- Rescan after loading or unloading models.
- The palette has 16 colour-blind-friendly colours. If there are more values, colours repeat.
  Edit `PALETTE` at the top of the script to change them.
