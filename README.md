# CaliberHTTP — Git-Native `.http` Studio & Local API Runner for VS Code

![CaliberHTTP Banner](store-assets/banner.png)

**Zero Login. Zero Telemetry. Zero Cloud Lock-In.**

CaliberHTTP (`v1.1.0`) is a local-first API client for **VS Code, Cursor, Windsurf, and VSCodium** combining plain-text `.http` / `.rest` files with a two-way Visual Request Studio.

- **Storefront & Docs:** https://imgolamrabbani.github.io/caliberhttp/
- **Release `v1.1.0` (`.vsix`):** https://github.com/imgolamrabbani/caliberhttp/releases/tag/v1.1.0
- **Engineering Deep-Dive (Dev.to):** https://dev.to/imgolamrabbani/why-we-built-a-git-native-http-studio-in-vs-code-with-zero-login-and-pure-node-20-267m

---

## 1-Command Install (`v1.1.0`)

```bash
curl -LO https://github.com/imgolamrabbani/caliberhttp/releases/download/v1.1.0/caliberhttp-1.1.0.vsix && code --install-extension caliberhttp-1.1.0.vsix
```

---

## Screenshots

![CaliberHTTP Visual Studio & .http Two-Way Sync](store-assets/screenshot-1-studio.png)
![CaliberHTTP Multi-Step Request Chaining & Assertions](store-assets/screenshot-2-chaining.png)
![CaliberHTTP Schema Drift Diff & Local 127.0.0.1 Mock Server](store-assets/screenshot-3-drift-mock.png)

---

## Free vs. Pro

| Capability | Free ($0 Forever) | Pro ([Early Bird $19](https://buy.polar.sh/polar_cl_npSDaxVmLTXH6L1DLkqhgS5PR8ASl9JpLa4u93CrKhy) / [$5/mo](https://buy.polar.sh/polar_cl_Ketm5jzX0mRUKWHftGO2F8gYvmYPBQ53SFMbm1VUoXg)) |
|---|---|---|
| Unlimited `.http` / `.rest` Collections + Two-Way Visual Studio | Full | Full |
| OpenAPI 3.0/3.1 JSON → `.http` Collection Importer (`v1.1.0`) | Full | Full |
| Environments (`caliber.env.json`, `.env`, `{{$uuid}}`), GraphQL, cURL, 100-Run History | Full | Full |
| Multi-Step Request Chaining & `@assert` Runner (JUnit / MD / JSON) | — | Included |
| Response Snapshot Diff & Schema Drift Detector | — | Included |
| Local `127.0.0.1` Mock Server (`.http` & OpenAPI 3.x) | — | Included |
| HAR-to-`.http` Batch Importer & AES-256-GCM Secret Vault | — | Included |

- **Get Pro ($19 Early Bird One-Time):** https://buy.polar.sh/polar_cl_npSDaxVmLTXH6L1DLkqhgS5PR8ASl9JpLa4u93CrKhy
- **Get Pro ($5/mo):** https://buy.polar.sh/polar_cl_Ketm5jzX0mRUKWHftGO2F8gYvmYPBQ53SFMbm1VUoXg

---

Part of the [Zero-Dollar Micro-Product Studio](https://imgolamrabbani.github.io/) — local-first, zero-telemetry developer tools.
