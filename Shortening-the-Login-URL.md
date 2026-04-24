# Shortening the Login URL

The Custom Login module generates a URL that your players use to access the character selection screen. By default, this URL looks something like this:

```
https://yourdomain.com/modules/custom-login/assets/screens/index.html
```

If Foundry runs under a subpath (reverse proxy), it may be even longer:

```
https://yourdomain.com/foundry/modules/custom-login/assets/screens/index.html
```

This works perfectly, but it's not the friendliest thing to type or remember. You can shorten it to something clean like `https://tinyurl.com/mygame` using a free URL shortener.

---

## How to shorten the URL

### Step 1 — Get your login URL

1. In Foundry, go to **Settings → Module Settings → Custom Login**
2. Click **Open Welcome Editor**
3. Click **Save and Close** — the URL is displayed at the bottom of the dialog
4. Copy it

### Step 2 — Choose a URL shortener

Both services below are free and require no account to create a basic link:

| Service | Link | Notes |
|---|---|---|
| **TinyURL** | [tinyurl.com](https://tinyurl.com) | No account needed; lets you choose a custom alias (e.g. `tinyurl.com/mygame`) |
| **Bitly** | [bitly.com](https://bitly.com) | Free account required; cleaner links and click tracking |

### Step 3 — Create the short link

**TinyURL (no account needed):**
1. Go to [tinyurl.com](https://tinyurl.com)
2. Paste your URL in the box
3. (Optional) Type a custom alias in the **Custom alias** field — e.g. `mygame`
4. Click **Shorten**
5. Copy the result and share it with your players

**Bitly (free account required):**
1. Go to [bitly.com](https://bitly.com) and sign in
2. Click **Create new** → **Link**
3. Paste your URL
4. (Optional) Edit the back half of the link — e.g. `mygame`
5. Click **Create**
6. Copy the result and share it with your players

---

## Important

The short URL is just a redirect — it still points to your Foundry server. This means:

- **Your server must be online and reachable** when players click the link. If Foundry is offline, the link will not work regardless of the shortener.
- **If your server IP or domain changes**, update the short link. The short link itself does not fix connectivity issues.
- You only need to create the short link once unless your Foundry address changes.
````