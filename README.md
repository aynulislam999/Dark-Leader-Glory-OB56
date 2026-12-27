# DARK-LEADER-GLORY-V5


## Advanced features (Buy Credits, Owner panel, Glory AI, backups)

Set these in the server environment (never in HTML/JS):

| Variable | Purpose |
|---|---|
| `OWNER_PASSWORD` | Owner login password (default `darkleader999`). Must differ from `ADMIN_PASSWORD`. Change it in production. |
| `ADMIN_PASSWORD` | Admin login password (default `dark`). Change it in production. |
| `GEMINI_API_KEY` | Enables Glory AI online mode (Google Gemini, including screenshot understanding). Without it Glory AI answers from its built-in guide. Optional: `GEMINI_MODEL`. |
| `IMGBB_API_KEY` | Enables screenshot attachments on support tickets (uploaded to imgbb from the server). |
| `PAYMENT_ADDRESS` | Optional fallback USDT (BEP-20) wallet. Normally the owner sets the wallet in Admin -> Owner Control. |
| `BSC_RPC_URLS` | Optional comma-separated BNB Smart Chain RPC URLs (defaults to public nodes). |
| `AUTO_BACKUP_HOURS` | Hours between automatic backups (default 6, last 10 are kept in `backups/`). |
| `RAILWAY_VOLUME_MOUNT_PATH` / `DATA_PERSISTENT` | Set when the app folder is on persistent storage (silences the data-safety warning). |

Owner-only: credit price, signup bonus, payment wallet/settings, restore backup. Admin: users, coupons, discounts, notices, support, UI settings, payments monitor, backup download.
New data files: `settings.json`, `purchases.json`, `discounts.json`, `support.json` (all included in backups).


## Pages
- `/` login · `/dashboard` user panel · `/buy` Buy Credits (USDT BEP-20) · `/glory-ai` Glory AI + support · `/change-password` · `/about` `/privacy-policy` `/terms`
- `/admin-panel` admin & owner panel (owner-only settings are enforced on the server)
- `/index` the Aurora live console (guilds, bot accounts, live log)
