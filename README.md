# CarTube

A single-file YouTube player for the Tesla in-car browser: `index.html` with
inline CSS and JavaScript, no build step.

Hosted at <https://cjkiou.github.io/tesla-tube/> (GitHub Pages, repo
`cjkiou/tesla-tube`, file `index.html` at the repo root).

Playback uses **only** the official YouTube IFrame Player API
(`https://www.youtube.com/iframe_api`, `playsinline=1`, `rel=0`). There is no
stream extraction and no proxy, and the player is never hidden or shrunk for
audio-only playback — that would break YouTube's terms. When a video ends,
the next one in the queue plays automatically.

Features:

- **Queue** — paste a bare 11-character video ID or a `watch?v=`, `youtu.be/`,
  `/shorts/`, `/embed/` or `/live/` link; titles come from the YouTube oEmbed
  endpoint and thumbnails from `i.ytimg.com`. Queue and position persist in
  `localStorage`.
- **Search** — YouTube Data API v3 (`type=video`, `videoEmbeddable=true`,
  `maxResults=20`), using your signed-in token if there is one, otherwise an
  API key saved in Settings.
- **My lists** — Google sign-in (OAuth 2.0 redirect flow, `response_type=token`,
  scope `https://www.googleapis.com/auth/youtube.readonly`) to play or import
  Liked videos and your own playlists (paginated, up to 500 items per import;
  private/deleted videos are skipped). Watch Later can't be read — the API
  hasn't allowed it since 2016.
- **Settings** — OAuth client ID and YouTube Data API key, saved in
  `localStorage` in this browser only.

## Google Cloud setup

One-time setup so sign-in and search work. You need a Google account and a
Google Cloud project (the free tier is fine).

### 1. Enable the YouTube Data API v3

1. Go to the [Google Cloud Console](https://console.cloud.google.com/) and
   create (or select) a project.
2. Open **APIs & Services → Library**, search for **YouTube Data API v3**, and
   click **Enable**.

### 2. OAuth consent screen (External)

1. Go to **APIs & Services → OAuth consent screen**.
2. Choose **External** as the user type and complete the required fields
   (app name e.g. `CarTube`, support email — your own email).
3. On the **Scopes** step, add the scope
   `https://www.googleapis.com/auth/youtube.readonly`.
4. On the **Test users** step, add **yourself** (the Google account you sign
   in with in the car) as a test user. Until the app is verified/published,
   only test users can sign in — that's fine for personal use.
5. Save. (You can leave the app in "Testing" publishing status.)

### 3. Create a Web application OAuth client

1. Go to **APIs & Services → Credentials → Create credentials → OAuth client ID**.
2. Choose **Web application**.
3. Under **Authorized JavaScript origins**, add:

   ```
   https://cjkiou.github.io
   ```

   Origins are scheme + host only: **no path and no trailing slash**
   (`https://cjkiou.github.io/tesla-tube/` here gives “Invalid Origin: URIs
   must not contain a path”). Leaving this field's value in the wrong box is
   the most common cause of `redirect_uri_mismatch` — see Troubleshooting.

4. Under **Authorized redirect URIs** (a different field further down — do
   not leave it empty), tap **+ Add URI** and add:

   ```
   https://cjkiou.github.io/tesla-tube/
   ```

5. Create it and copy the **Client ID**
   (`something.apps.googleusercontent.com`).

### 4. Paste the client ID into CarTube

1. Open CarTube in any browser.
2. Go to the **Settings** tab, paste the OAuth client ID, and tap
   **Save client ID**.
3. Go to the **My lists** tab and tap **Sign in with Google**. Your browser
   redirects to Google and back to
   `https://cjkiou.github.io/tesla-tube/` with the token in the URL fragment;
   CarTube reads it, checks the anti-CSRF `state`, strips it from the URL with
   `history.replaceState`, and stores it (with its expiry) in `localStorage`.
   If any API call later returns 401, CarTube signs you out automatically.
   **Sign out** revokes the token at `https://oauth2.googleapis.com/revoke`.

Note: the redirect URI is taken from the page's own URL
(`origin + pathname`), so in the hosted deployment it is exactly
`https://cjkiou.github.io/tesla-tube/` as registered above. If you fork the
repo to a different GitHub Pages path, register that URL instead.

#### Troubleshooting: “Error 400: redirect_uri_mismatch”

Google compares the `redirect_uri` CarTube sends with the Authorized redirect
URIs registered on the OAuth client **byte-for-byte**. If they differ at all,
sign-in is blocked with that error. Checklist:

1. In CarTube open **Settings** and read the exact redirect URI shown under
   the OAuth client ID (on the hosted site it is
   `https://cjkiou.github.io/tesla-tube/` — with the trailing slash, and
   without `index.html`).
2. In **Google Cloud Console → APIs & Services → Credentials**, open the
   **Web application** OAuth client whose ID is used by CarTube and make sure
   an entry under **Authorized redirect URIs** is *exactly* that string.
   Common mismatches: missing trailing slash (`…/tesla-tube`), extra
   `index.html` (`…/tesla-tube/index.html`), or the URI registered on a
   *different* client/project than the one whose ID is in CarTube.
3. Make sure the client type is **Web application**, not **Desktop app** —
   Desktop clients only accept loopback (`http://localhost…`) redirect URIs
   and will always produce this error for a hosted page.
4. Click **Save**, then wait a few minutes before retrying — client changes
   can take a few minutes to take effect. Also double-check the ID pasted in
   CarTube Settings is this client's ID, not an API key or a client secret.

### 5. (Optional) API key for signed-out search

Search also works without signing in if you provide an API key:

1. **APIs & Services → Credentials → Create credentials → API key**.
2. (Recommended) Restrict the key to the **YouTube Data API v3** and to the
   HTTP referrer `https://cjkiou.github.io/*`.
3. Paste it into CarTube's **Settings → YouTube Data API key** and save.

If you're signed in, search uses your OAuth token instead of the key.

## Push a link from your phone

Two ways to get a video from your phone into the queue in the car. Neither
needs an account beyond what's above.

### Option A — link that carries the video (no setup)

CarTube reads a video ID from its own URL: `?v=VIDEO_ID` (or `?url=` followed
by a URL-encoded YouTube link). When such a link opens, the video is added to
the queue and played, and the parameter is stripped from the address bar.

So from your phone messaging app (iMessage, WhatsApp, Telegram, RCS…):

1. Copy the YouTube link and take just the 11-character ID, e.g. from
   `https://youtu.be/dQw4w9WgXcQ` the ID is `dQw4w9WgXcQ`.
2. Send yourself (or open in the Tesla browser's web version of the same
   messenger) this link:

   ```
   https://cjkiou.github.io/tesla-tube/?v=dQw4w9WgXcQ
   ```

3. In the car, open that message in the Tesla browser (e.g.
   `web.whatsapp.com` or `web.telegram.org`) and tap the link — CarTube
   opens with the video queued and playing.

### Option B — true push via ntfy.sh (no tapping in the car)

CarTube can listen for links posted to a private-ish topic on the free
[ntfy.sh](https://ntfy.sh) relay and add/play them automatically while the
CarTube page is open in the Tesla browser. It polls every 10 seconds.

1. In CarTube **Settings → Push topic**, tap **Generate topic** (creates a
   random `cartube-…` topic), **Save push topic**, and copy the topic into
   your phone. Treat the topic like a password: anyone who knows it can post
   links into your queue (they can only add videos, nothing else).
2. On your phone, get a YouTube link there. Easiest options:
   - **ntfy app** (iOS/Android, free): subscribe to the topic to confirm, or
     just publish — new message → topic → paste the YouTube link → send.
   - **iOS Shortcut** (works from a copied link in any messaging app):
     create a shortcut with *Get Clipboard* → *URL* action set to
     `https://ntfy.sh/YOURTOPIC`, method POST, request body = the clipboard
     text. Then copy a link in Messages/WhatsApp and run the shortcut.
   - **curl** from anywhere: `curl -d 'https://youtu.be/dQw4w9WgXcQ' https://ntfy.sh/YOURTOPIC`
3. With CarTube open in the car, the link arrives within ~10 seconds: it's
   titled via oEmbed, appended to the queue, played, and the Queue tab shows
   “Received from your phone: …”.

Notes: the page must be open for Option B (it's a static page — there's no
server to wake it up). Messages are cached by ntfy.sh for a limited time;
links sent while CarTube is closed are not replayed later, so use Option A
for those. You can also self-host ntfy and change `PUSH_BASE_URL` in
`index.html` if you prefer not to use the public relay.

## Local development / testing

Just open `index.html` in a browser, or serve the folder statically:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000/
```

For local sign-in testing you'd need to register
`http://localhost:8000/` as a redirect URI too — or simply test the hosted
deployment.

## Notes on the Tesla browser

- Touch targets are at least 56px high, and the layout stacks to one column
  under 900px wide.
- Sign-in uses a full-page redirect, not a popup — car browsers handle
  popups badly.
- Inputs disable autocomplete/autocapitalisation/autocorrect/spellcheck, and
  Enter is handled with a `keydown` listener that only acts on Enter, so
  digits and Backspace work normally on the Tesla on-screen keyboard.
