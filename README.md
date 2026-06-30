# Mutinies Website

Static landing page for **Mutinies**, a 3D multiplayer physics party game about cute animal pirates, Feathers, Captain turns, and one enormous cannon.

This folder is intentionally isolated from the future game repository:

```text
Mutinies/
  Docs/
  mutinies-website/
  mutinies-game/        # future separate game repo
```

## Local Preview

Open `index.html` directly, or run a simple local server:

```powershell
python -m http.server 8080
```

Then visit `http://localhost:8080`.

## GitHub Pages Setup

1. Create a GitHub repository named `mutinies-website`.
2. Copy or push the contents of this folder into that repository.
3. In GitHub, go to `Settings` -> `Pages`.
4. Set source to `Deploy from a branch`.
5. Select branch `main` and folder `/ (root)`.
6. Save, then wait for GitHub Pages to publish.

## Custom Domain Setup

Domain:

```text
playmutinies.com
```

Purchased at Porkbun.

Optional defensive domains worth checking later:

```text
mutiniesgame.com
mutinies.gg
mutinies.io
```

Keep this file at the repo root:

```text
CNAME
```

With exactly:

```text
playmutinies.com
```

In the GitHub Pages custom domain field, enter:

```text
playmutinies.com
```

At Porkbun, create these DNS records:

```text
Type   Host  Answer
A      @     185.199.108.153
A      @     185.199.109.153
A      @     185.199.110.153
A      @     185.199.111.153
CNAME  www   your-github-username.github.io
```

Once DNS resolves, enable `Enforce HTTPS` in GitHub Pages.

## Launch Checklist

- Buy `playmutinies.com`.
- Create the GitHub repo.
- Push this website folder.
- Enable GitHub Pages.
- Add the custom domain and DNS records.
- Replace placeholder Steam, trailer, Discord, and social links.
- Replace placeholder hero/logo assets when final art is ready.

## Current Assets

- `assets/images/mutinies-logo-concept.png`: copied from the root concept image.
- `assets/images/mutinies-logo-web.png`: cropped website copy of the concept logo.
- `assets/images/mutinies-hero-placeholder.png`: generated placeholder key art for the landing page.

These are temporary launch assets and should be replaced with final brand art, gameplay screenshots, and trailer stills later.
