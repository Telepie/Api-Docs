# Telepie API Docs (v2)

Mintlify documentation for the Telepie v2 API, hosted at `doc.telepie.com`.

### Development

Install dependencies:

```
npm install
```

Preview locally:

```
npm run dev
```

Validate pages, navigation, and the strict build before deploying:

```
npm run validate
```

Check internal links:

```
npx mint broken-links
```

### Publishing changes

The Mintlify GitHub App deploys the `main` branch automatically. Push to `main` and the site updates after the build finishes.

### Custom domain

`doc.telepie.com` is configured in the Mintlify dashboard under Settings → Custom domain. Add the verification TXT records first, then point `CNAME doc.telepie.com` to `cname.mintlify.builders`.
