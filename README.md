# alpacatools.org

Static website for **alpacatools**: landing page plus Impressum, AGB and Datenschutz. Plain HTML/CSS, no build step, no external resources. Served by GitHub Pages from `main` (root).

## Local preview

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## GitHub Pages setup

1. Repo → Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)`.
2. Custom domain is set via the `CNAME` file (`alpacatools.org`).
3. DNS at the registrar:

| Type  | Host  | Value |
|-------|-------|-------|
| A     | `@`   | 185.199.108.153 |
| A     | `@`   | 185.199.109.153 |
| A     | `@`   | 185.199.110.153 |
| A     | `@`   | 185.199.111.153 |
| AAAA  | `@`   | 2606:50c0:8000::153 |
| AAAA  | `@`   | 2606:50c0:8001::153 |
| AAAA  | `@`   | 2606:50c0:8002::153 |
| AAAA  | `@`   | 2606:50c0:8003::153 |
| CNAME | `www` | alpaca-tools.github.io |

4. Once the certificate is issued, enable **Enforce HTTPS** in the Pages settings.

## When the MCP server goes live

Update section 5 of `datenschutz.html` (hosting provider, data processed, retention) and check `agb.html`.
