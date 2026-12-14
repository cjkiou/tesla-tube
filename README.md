# tesla-tube (CarTube)

A single-page YouTube player for the Tesla browser, meant for use while parked or charging.

- Paste YouTube links or IDs into a saved queue, or search with your own YouTube Data API v3 key (stored only in the browser).
- Sign in with Google (read-only) to queue your own playlists or Liked videos. Watch Later can't be read: YouTube's API hasn't returned it since 2016.
- Uses YouTube's official IFrame Player API, so youtube.com is never opened.
- Drive mode pauses and hides video. Optional auto-lock uses location speed to lock above 8 km/h.

Live at: https://cjkiou.github.io/tesla-tube/

## Google sign-in setup (for "My lists")

1. In Google Cloud Console, create a project and enable **YouTube Data API v3**.
2. Under **APIs & Services → OAuth consent screen**, choose External, fill in the app name, add the scope `youtube.readonly`, and add your Google account under **Test users**.
3. Under **Credentials → Create credentials → OAuth client ID**, choose **Web application**:
   - Authorized JavaScript origins: `https://cjkiou.github.io`
   - Authorized redirect URIs: `https://cjkiou.github.io/tesla-tube/`
4. Paste the client ID into the page's **Settings** and click **Save client ID**, then use **My lists → Sign in with Google**.

The sign-in token lasts about an hour and is kept only in that browser. **Sign out** revokes it.
