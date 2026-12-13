# Progressive Web App (PWA) Deployment

These files are referenced in export_presets.cfg and used to generate the HTML5 export:
* godot.html - Custom Html Shell used to generate our loading page. Its text, in English and German, is in `PAGE_TEXTS`: the page opens in the browser's first language, as the app's Automatic language setting does, or in the one a link asks for (`planetarium.html?lang=de`), and its English · Deutsch links switch it while the app downloads. The app's Automatic setting follows a language chosen either way; nothing remembers it for the next visit. The installed app opens without `?lang=`.
* jupiter-xxx.png - Icon images (3 sizes) included in PWA export.

These are used after export:
* pale_blue_dot_453x614.jpg - Our splash image, shown by godot.html while the app loads. We've opted not to set Boot Splash in Project Settings because it forces us to use a .png file, which is slow to load in web browsers.
* .htaccess - The server's settings for an app directory (below).
* post_export.py - Prepares an export for upload (below).

#### Deploying
1. Export the Web preset to `export/planetarium.html`, or to `export/planetarium-dev.html` for a dev build (settings below).
2. From the project directory, run the post-export script, adding `-dev` for a dev build:
   ```
   python web/post_export.py
   python web/post_export.py -dev
   ```
   It first checks that `export/` has every file the export should have written; if any is missing, it lists them and changes nothing. Then it:
   * patches Godot's service worker, `planetarium.service.worker.js`: it adds pale_blue_dot_453x614.jpg to `CACHED_FILES`, which otherwise caches only the files Godot writes, so the installed app shows the splash image offline too; it gives a dev build caches of its own; and it lets a link with a query, such as `?lang=de`, use the cached page (see *Updates*);
   * copies in pale_blue_dot_453x614.jpg and `.htaccess` from `web/`, replacing any earlier copy;
   * replaces `planetarium.wasm` and `planetarium.pck` with gzipped `planetarium.wasm.gz` and `planetarium.pck.gz`, cutting a first visit's download from about 400 MB to 240 MB;
   * deletes `planetarium.png`, the boot splash that Godot writes but godot.html never shows;
   * zips the upload, `.htaccess` included, as `export/app.zip`.

   With `-dev`, each of those names takes the suffix: `planetarium-dev.*` and `app-dev.zip`. Running it twice does no harm. To get the uncompressed files back, re-export.
3. Upload the zip to the app's directory on the server, `app/` or `app-dev/`, and extract it there. The first time, also delete the old uncompressed `.wasm` and `.pck` there; they are never sent again.
4. Check that the server sends the gzipped files under the original names, here for the dev build:
   ```
   curl -sI https://www.ivoyager.dev/app-dev/planetarium-dev.wasm
   curl -sI https://www.ivoyager.dev/app-dev/planetarium-dev.pck
   ```
   Each should answer `200 OK` with `Content-Encoding: gzip` and a `Content-Type` of `application/wasm` or `application/octet-stream`. Otherwise the app can't load: flush SiteGround's cache and check again before suspecting the `.htaccess`.

#### .htaccess
The server must be set up to use .htaccess files. Each app directory on the server needs `web/.htaccess`, which the post-export script puts in the upload; edit it there, not in `export/`. It uses only Apache's mod_headers, mod_mime and mod_rewrite, nothing particular to one host.

The two `Header` lines for cross-origin isolation were supposed to be unnecessary from Godot 4.5.x, but the app didn't run without them in our first attempt.

`Cache-Control: no-cache` has the browser ask the server before it uses a file from its HTTP cache, which costs a short "not modified" answer when the file hasn't changed. The service worker keeps the offline copy, and without this header a new release's worker could take a file from the HTTP cache that belongs to an older release.

The rest answers a request for `<name>.wasm` or `<name>.pck` with `<name>.wasm.gz` or `<name>.pck.gz` whenever that file exists, labeled with the original's `Content-Type` and with `Content-Encoding: gzip`, so the browser unpacks it as it arrives. Godot's loader, its progress bar and the service worker all see the original bytes, and every browser that can run the app accepts gzip. `RemoveType` and `AddEncoding` are what make that work: by default Apache labels a `.gz` as a gzip file to download, which the browser won't unpack.

#### Updates
Godot's service worker keeps a cache for its own release: the small files when it installs, the `.wasm` and `.pck` when the app first fetches them. It answers each request from that cache, and from the network when the cache lacks the file. So a worker whose cache lacks the `.pck` while the server has a newer release starts one release's engine with the next one's data. Across an engine upgrade that fails ("Is the .pck file missing?"), and otherwise it runs the new release under the old worker.

godot.html therefore moves to the newest release before it starts the engine. When a worker serves the page and the browser is online, it has the browser check the server for a newer worker. If one installs within `UPDATE_CHECK_TIMEOUT_MS`, the page sends it Godot's `'claim'` message and reloads once it is in control. The new worker has deleted the old release's caches, so everything comes from one release. A start that can't learn of a new worker in time runs the release it has, and the next start updates. The app has no update prompt: there would be nothing left for it to offer.

A worker that takes over deletes every cache whose name begins with its `CACHE_PREFIX`, and Godot makes that prefix from the project name, so the release and a dev build on the same site would delete each other's caches. The post-export script adds the build's suffix to a dev build's prefix (`I, Voyager - Pla-dev-sw-cache-`). The release's prefix doesn't change, so its worker still finds the caches its predecessors left.

Godot's worker matches a navigation to its cached page with the query included, so a link such as `planetarium.html?lang=de` loaded the page from the network, and offline not at all. The post-export script has it match without the query.

None of this reaches a visitor whose installed app predates it: their old page and worker run before any new code does. Uninstalling the app clears it, and closing all its windows and tabs usually does.

#### Notes
Shadows are disabled for Compatibility renderer (this affects web export). See comments in ivoyager_core/tree/dynamic_light.gd.

#### TODO
* **Re-export and test before the next upload: the v0.2.1.dev1 export does not load.** Chrome compiles WebGL shaders on Windows through ANGLE and FXC, where one atmosphere-limb program took 74-85 s against Chrome's 30 s GPU watchdog, so the app never got past "Building the Solar System...". Since 2026-09-27 an atmosphere shader's whole first draw, five programs, takes 9-18 s on the development laptop, so an export should now load, though no browser has confirmed it yet. A first visit, at the fitted Off atmosphere tier, still spends about a minute of that laptop's CPU compiling (57 s of shader programs), and more on a slower one. See *The web export* and *What a first run costs* in `ivoyager_core/GRAPHICS_PROFILING.md`.
* **Test the export in real Chrome and Firefox, never in the Claude desktop app's built-in browser.** That browser shares a renderer and a GPU process with the app's own UI, and a long shader compile freezes the whole app.

#### Export Settings
* Resources/Filters to export... `*.ivbinary, *.cfg, planetarium/ai/*.txt` (for any export!)
* Options/HTML/Export Icon `On`
* Options/HTML/Custom HTML Shell `res://web/godot.html`
* Options/HTML/Canvas Resize Policy `Adaptive`
* Options/HTML/Focus Canvas on Start `On`
* Options/Progressive Web App/Enabled `On`
* Options/Progressive Web App/Ensure Cross Origin Isolation Headers `On`
* Options/Progressive Web App/Display `Standalone`
* Options/Progressive Web App/Orientation `Any`
* Options/Progressive Web App/Icon 144x144 `res://web/jupiter-144.png`
* Options/Progressive Web App/Icon 180x180 `res://web/jupiter-180.png`
* Options/Progressive Web App/Icon 512x512 `res://web/jupiter-512.png`
* Options/Progressive Web App/Background Color `<Black>`
