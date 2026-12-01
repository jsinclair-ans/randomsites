# randomsites

Small personal sites, served with GitHub Pages.

| Site | Path | What it does |
|---|---|---|
| Christmas family order – The Railway Inn | [`railway-order/`](railway-order/) | Family members pick and customise dishes from the pub's Christmas Fayre (set menu, priced per person), Sunday Lunch and Main menus; exports a three-tab `.xlsx` (order by person, kitchen tally, Fayre booking form, cost summary) to hand to the restaurant. |

## Railway order – how it works

- **Single file:** `railway-order/index.html`, no build step.
- **Shared storage:** Supabase project `family-apps` (eu-west-2), tables `public.orders` and `public.bookings`. The browser uses the project's *publishable* key, which is meant to be public. Row-level security allows anonymous read/write on these two tables only, with size limits. There are no logins, so anyone with the link can edit; don't put sensitive details in it.
- **Separate events:** add `?e=some-name` to the URL (lowercase letters, numbers, hyphens) to start a fresh order list, e.g. `.../railway-order/?e=xmas-2026`. Without it the list is `railway-inn`.
- **Libraries:** supabase-js 2.119.0 (jsDelivr) and ExcelJS 4.4.0 (cdnjs). These are loaded at runtime.
- **Offline fallback:** if Supabase can't be reached, choices are kept on the device and can be sent with "Copy order as text".
- **Menu data:** the `MENUS` object near the top of the script. Prices are from the 2026 menus.

### Clearing old orders

In the Supabase SQL editor for `family-apps`:

```sql
delete from public.orders where event = 'railway-inn';
delete from public.bookings where event = 'railway-inn';
```
