# Ideology, Constraint, Stability

Static prototype website for the `Ideology, Constraint, Stability` research programme.

## Local preview

Open `index.html` directly in a browser.

## GitHub Pages

Recommended repository name:

```text
flavioazevedo/ideology.cc
```

Pages settings:

```text
Source: Deploy from a branch
Branch: main
Folder: / (root)
Custom domain: ideology.cc
Enforce HTTPS: enabled after DNS verification
```

The `CNAME` file is already included and points GitHub Pages to:

```text
ideology.cc
```

## DNS records

At the domain registrar or DNS provider for `ideology.cc`, point the apex domain to GitHub Pages:

```text
A     @     185.199.108.153
A     @     185.199.109.153
A     @     185.199.110.153
A     @     185.199.111.153
AAAA  @     2606:50c0:8000::153
AAAA  @     2606:50c0:8001::153
AAAA  @     2606:50c0:8002::153
AAAA  @     2606:50c0:8003::153
```

Optional `www` redirect:

```text
CNAME www   flavioazevedo.github.io
```

DNS can take time to propagate. Once GitHub verifies the domain, enable `Enforce HTTPS`.

## Draft indexing

The site currently includes:

- `<meta name="robots" content="noindex,nofollow">` on each page
- `robots.txt` with `Disallow: /`
- a visible draft banner

Remove or revise those before public release.
