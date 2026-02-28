# chasefranklin.co splash page

Minimal static site for GitHub Pages.

## Deploy on GitHub Pages

1. Create a GitHub repo (for example `chasefranklin.co`), then push this folder.
2. In the repo settings, open **Pages**.
3. Set source to **Deploy from a branch**.
4. Choose branch `main` and folder `/ (root)`.
5. In **Custom domain**, set `chasefranklin.co` (the `CNAME` file already matches).
6. Enable **Enforce HTTPS** once DNS is propagating.

## DNS records for apex + www

Set these records where your domain is managed:

- `A` `@` -> `185.199.108.153`
- `A` `@` -> `185.199.109.153`
- `A` `@` -> `185.199.110.153`
- `A` `@` -> `185.199.111.153`
- `CNAME` `www` -> `<your-github-username>.github.io`

Then set forwarding from `www.chasefranklin.co` to `https://chasefranklin.co` if your DNS provider supports it.
