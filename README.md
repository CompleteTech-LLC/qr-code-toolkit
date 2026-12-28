<!-- showcase:banner:start -->
<p align="center">
  <img src="docs/images/banner.png" alt="qr-code-toolkit by CompleteTech LLC" width="100%">
</p>
<!-- showcase:banner:end -->

<!-- showcase:nav:start -->
**CompleteTech LLC** · [All repositories](https://github.com/CompleteTech-LLC) · [Docs](docs/) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)
<!-- showcase:nav:end -->

<div align="center">

# QR Code Toolkit

<!-- showcase:badges:start -->
![Node 22+](https://img.shields.io/badge/node-22%2B-1E3A8A?logo=nodedotjs&logoColor=white)
![Type Web app](https://img.shields.io/badge/type-Web%20app-005ADD)
![License MIT](https://img.shields.io/badge/license-MIT-64748B)
[![CI](https://github.com/CompleteTech-LLC/qr-code-toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/CompleteTech-LLC/qr-code-toolkit/actions/workflows/ci.yml)
<!-- showcase:badges:end -->

<!-- showcase:tagline:start -->
<!-- showcase:tagline:generated sha256=abc27c25c9d6ac0d3a0855d407b355fa0aa8bdd4448f3f0305560453d8e76cff -->
**Self-hosted QR code generator with customizable SVG designs, PNG export, dynamic destinations, and optional YOURLS integration.**
<!-- showcase:tagline:end -->

</div>

---

## About

QR Code Toolkit helps you create, style, and manage QR codes on your own server. Use a **static code** when the payload should work without a redirect server. Use a **dynamic code** when you need to change the destination after printing. Printed dynamic codes depend on the public URL of your deployment.

## Features

- URL, text, email, phone, SMS, vCard, MeCard, map, Wi-Fi, event, social, and cryptocurrency payload builders.
- SVG designs with colors, gradients, five distinct body shapes, three eye frames, two eye balls, templates, and built-in or uploaded logos.
- PNG export using standard QR modules and foreground/background colors.
- Saved QR records, editable dynamic destinations, and audit history.
- Landing pages for audio, video, PDFs, social links, app links, galleries, ratings, and feedback.
- Optional YOURLS short URLs and statistics; local redirect fallback works without credentials.
- Light, dark, and system themes.

Samples use example addresses. Supply your own destination, media, contact information, Wi-Fi credentials, or wallet address before using a QR code. Scan-test the final export, especially after changing contrast, shapes, or logos.

## Tech Stack

The UI uses React, TypeScript, and Vite. Express serves the API and built application. [See the architecture](docs/architecture.md) for storage, QR rendering, and YOURLS integration.

## Quick Start

Requires Node.js 22.12 or newer and npm.

```sh
git clone https://github.com/CompleteTech-LLC/qr-code-toolkit.git
cd qr-code-toolkit
npm ci
cp .env.example .env
npm run dev
```

In a second terminal, run `npm run dev:web`, then open **http://localhost:5173**. The API runs at **http://localhost:3000**. No account or external service is required for local QR generation. Both development servers bind to loopback by default.

### Verify your first code

1. Create a static URL code and scan the export with a phone to verify the payload and contrast.
2. For a dynamic code, set `APP_PUBLIC_URL` to the address scanners can reach. Save the code, scan it, then edit its destination and scan the original export again. See [local development](docs/local-development.md) for the network settings.
3. Before publishing dynamic codes, [configure your deployment](docs/deployment.md) and back up the data and uploads. [The architecture guide](docs/architecture.md) explains how redirects and landing pages are stored.

## Deployment

### Build and run

```sh
npm run build
npm start
```

Open **http://localhost:3000** to use the built application. Configure `.env` for your deployment; see [deployment](docs/deployment.md) and [security](SECURITY.md).

### Configuration

| Variable | Purpose |
| --- | --- |
| `HOST` / `PORT` | API bind address and port; defaults to `127.0.0.1:3000` |
| `APP_PUBLIC_URL` | Public origin used in dynamic QR links |
| `DATA_FILE` | JSON database path; default `.local/data/db.json` |
| `UPLOAD_DIR` | Upload directory; default `.local/uploads` |
| `ADMIN_TOKEN` | Optional token protecting record management APIs and uploads |
| `YOURLS_API_URL` | Your YOURLS API endpoint |
| `YOURLS_SIGNATURE` | Server-side YOURLS API signature |
| `YOURLS_SHORT_DOMAIN` | Short URL origin for your YOURLS instance |
| `HTTPS_CERT_FILE` / `HTTPS_KEY_FILE` | Optional server TLS certificate and key |

With `ADMIN_TOKEN` set, API clients must send `x-admin-token` on protected routes. The bundled UI does not have a token login screen; for remote browser use, put the application behind an authenticated reverse proxy. See the route guidance in [deployment](docs/deployment.md).

## Notes

### Edit a saved QR code

Select a saved QR code, then choose **Edit QR** to load its current content and design into the editor. Update the fields and choose **Update saved QR**; the record and its audit history refresh after saving. Select a content type or cancel editing to return to creating a new record.

A dynamic QR keeps the same encoded link when its destination or landing content changes, so existing prints continue to work. A static QR encodes its content directly: changing that content requires a new print. Design changes also require a new print to appear on the printed code.

### API example

```sh
curl http://localhost:3000/api/qr/custom \
  -H 'Content-Type: application/json' \
  -d '{"data":"https://example.com","file":"svg","size":300}' \
  --output qr.svg
```

### Development checks

```sh
npm run typecheck
npm test
npm run build
npm run smoke:qr
npm audit
```

Smoke output is written to ignored `.local/smoke/`. [Contributions](CONTRIBUTING.md) are welcome.

### Current limitations

This is a single-user, single-process application, not a multi-tenant hosted service. JSON storage has no transactional or multi-process guarantees. Back up the data file and uploads; use a database before scaling.

PNG exports do not include SVG shape, gradient, or logo styling. PDF/EPS export is not implemented. Uploaded logo references in SVG exports need a reachable asset URL and are not embedded for offline portability. The picker exposes only distinct rendering styles. Legacy shape names in saved records and API requests remain accepted as aliases of the same geometry; templates use canonical picker values. Legacy `erf*`/`brf*` eye-flip fields are retained for compatibility but have no rendering effect and are not exposed as controls. YOURLS statistics require a configured instance; local fallback statistics report zero. The included YOURLS plugin is an optional integration scaffold.

Google Fonts and user-configured media can cause browser requests to external services. No deployment credentials, private infrastructure configuration, generated data, or source repository history are included.

## License

Released under the [MIT License](LICENSE). Third-party dependencies retain their own licenses. Product names and logos belong to their respective owners and do not imply endorsement.

<!-- showcase:credit:start -->
<!-- generated-by: github-showcase-skill v=1.0.0 std=ct-std-v1 -->
<p align="center"><sub>README styled with <a href="https://github.com/CompleteTech-Skills/github-showcase-skill">github-showcase-skill</a> by CompleteTech LLC · <a href="https://github.com/CompleteTech-Skills/github-showcase-skill#quick-start">Get the skill</a></sub></p>
<!-- showcase:credit:end -->

<!-- showcase:footer:start -->
<p align="center">
  <a href="https://www.complete.tech">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo-dark.png">
      <img src="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo.png" alt="CompleteTech LLC" width="200">
    </picture>
  </a>
  <br>
  Built by <a href="https://www.complete.tech">CompleteTech LLC</a> · Innovation at Every Integration
</p>
<!-- showcase:footer:end -->
