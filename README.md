# ghostcoins.app (GitHub Pages deploy)

Static export of the GhostCoins shielded XCH wallet, served by GitHub Pages.

- Source: `C:\Users\micha\workspace\dig_network\chia_shielded_transactions\apps\wallet`
  (Next.js 15 static export, `output: "export"`; artifact is `apps/wallet/out/`).
- Built with `NEXT_PUBLIC_SITE_URL=https://ghostcoins.app` plus the
  `NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID` / `NEXT_PUBLIC_POOL_LAUNCHER_ID` values from
  `apps/wallet/.env.local` (public client values, inlined at build time).
- Runtime dependencies are third-party: api.coinset.org and WalletConnect/Reown relays.
- GitHub Pages cannot attach the recommended CSP/security headers
  (`packages/shared/next.config.helper.mjs`).

## Update

```
cd C:\Users\micha\workspace\dig_network\chia_shielded_transactions
npm ci
NEXT_PUBLIC_SITE_URL=https://ghostcoins.app npm run build:wallet
# copy apps/wallet/out/* here (keep CNAME, .nojekyll, README.md)
git add -A && git commit -m "Update build" && git push
```
