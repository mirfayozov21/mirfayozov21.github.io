# Do'kon hisobi — Telegram Mini App

Shop name: **Globus kans** (stationery shop). When the owner says "Globus kans" or "do'kon ilovasi", this repo is the app.

Owner speaks Uzbek; reply to them in Uzbek, briefly (they use a phone).

## What this is
A Telegram Mini App for a shop's bookkeeping. Single file: `index.html` (HTML + CSS + vanilla JS, no build step).
Live at https://mirfayozov21.github.io (GitHub Pages, deploys automatically from `main`).
Opened from the owner's Telegram bot via BotFather → Menu Button → that URL.

## Features (bottom nav tabs)
Nav (Dec 2026 redesign): 4 tabs — Asosiy (`home`), Kassa (`sale`), Yetkazib beruvchi (`sup`), Boshqa (`more`, `pMore`: menu to `exp`, `cust` org/debt via `moreCust`, `staff`, startBal).
`exp`/`cust`/`staff` highlight Boshqa; back from them returns to Boshqa. UI says "Yetkazib beruvchi" (not "Postavshik"); data value `SUPCAT="Postavshikka"` is unchanged.
Home = last closed day (`saleSplit(xs,true)`) + `unclosed()` warnings for the last 3 days (tap → `saleSheet(null, smena, date)`) + "Kassani yopish"; one "Diqqat" card (supplier due, salary, orgs to call); "Pulimiz" (balances, supplier debt, customer debt).
Kassa form = 3 steps (umumiy savdo; kartalar va bank in a 2×2 grid; kassadan chiqimlar).
Suppliers: "+ Yangi yetkazib beruvchi" always on the list; delete allowed only with zero debt — with history sets `v.hidden=true` (kept so `normalize()` doesn't recreate it; unhidden on a new delivery), without history removes it.
Staff: "+ Xodim qo'shish" on top; delete = "Ishdan ketdi" (`active:false`, history kept) if history exists, else full delete; "Ishdan ketganlar" list with "Ishga qaytarish".
Boshqa also has "Barcha ma'lumotlarni o'chirish" (`wipeAll`, double confirm; keeps a copy in localStorage `dokon_v2_backup`, restorable on that device via `restoreAll`; owner "Rahbar" is re-seeded).
Staff have optional `pos` (lavozim, free text + quick chips `POS`); shown via `posOf()`/`posBdg()` (boss shows `role`).
Older per-tab notes below still describe each section's logic.
- **Asosiy** — total supplier debt card on top (tap → Postavshik), today's sales by payment method, account balances, supplier payment warnings, debts, month summary.
- **Savdo** — sales per cash shift (`smena`: 1 = 08:00–18:00, 2 = 18:00–23:00; old entries have none).
  "Kassani yopish" form order: umumiy savdo (`total`) → humo → uzcard → hisob raqam (`bank`) → karta; `naqd` = total − those (auto).
  Same form records expenses of the shift as normal exp ops `{acc (naqd|karta|bank, chosen per row), saleId, smena}` (shown in Rasxod; replaced on edit, deleted with the sale).
  Rows of type Avans/Oylik become staff pay ops (`cat:"Oylik", staffId, ptype, month` — avans: month of date, oylik: previous month) and show in Xodimlar → "Berilgan pullar" (each line shows source via `payFromStaff()`: "🧾 N-kassadan · Naqd/Karta/Bank" or the account);
  the staff sheet lists that month's pays and a full "Barcha to'lovlar tarixi" (`staffPayLine()`).
  Kassa rows of type "🤝 Qarzga" (credit sale) become customer debts `D.cust {type:"debt", name, amount, note, saleId, smena}`
  (not expenses): they reduce "Kassada qolishi kerak" and the naqd balance (`balances()` subtracts debts with `saleId`); shown in Klientlar.
  Both the kassa rows and the Rasxod form offer "⭐ Rahbar oldi" (= avans to `bossOf()`), "👔 Avans", "👔 Oylik", "🎁 Bonus" (staff picker); month via `payMonth()`
  (oylik and bonus = previous month). Bonus pays (`ptype:"bonus"`) raise the month total in `salaryInfo()` (total = salary + max(set bonus, bonus paid)), so they never eat into the salary remainder.
  Money accounts are `naqd`, `karta`, `bank` ("Umumiy bank hisobi"): humo/uzcard/bank sales
  all land in `bank`; old ops/start values with acc `humo`/`uzcard` are mapped via `accOf()`. Day/month totals sum both shifts.
- **Rasxod** — current balances (jami + naqd/karta/bank) on top; expense source picker shows each balance (`accChipsBal`); expenses by category and source account; transfers between accounts (`kind:"tr"`).
  Category `Postavshikka` = payment to a supplier: it is applied to that supplier's unpaid deliveries
  (oldest due date first) and is NOT counted as an operating expense.
- **Postavshik** — one row per supplier (filters: "Qarzimiz bor" / "Hammasi"); tap → `vendSheet`: deliveries, payments with source (`payFrom()`: account or "🧾 N-kassadan"), merge with another supplier (`mergeVendor`).
  `vkey()` ignores case, extra spaces and apostrophe variants; `normalize()` → `dedupeVendors()` merges same-key suppliers.
  Kassa closing rows of type "🚚 Postavshikka" (`__sup`) become exp ops `{cat:"Postavshikka", vendor, saleId, smena}` applied via `applyPay` (unapplied on edit/delete).
- Supplier deliveries (date, amount, credit days → due date, "N kun qoldi / o'tib ketdi"),
  partial payments, invoice photos; saved supplier list (`D.vendors`) to pick from.
- **Mijozlar** (nav tab `cust`) — segment switch (`custSeg`): "🏢 Tashkilotlar" (`pOrgs`, default) and "🤝 Qarzlar" (`pDebts`, the old Klientlar page).
  Tashkilotlar = organizations CRM `D.orgs` `{id, name, kind (davlat|xususiy|bank|klinika|maktab|bogcha|boshqa), status (yes|talk|no),
  phone, contact, pos, next (next contact date), note, notes:[{id,date,text}], created}`; search `orgQ`, filters `orgSt`/`orgKind`,
  "Bugun bog'lanish kerak" list (next ≤ today, status ≠ yes); `orgSheet(id)` = card + call button + contact log + edit.
  1C data is NOT in this app (rule: CRM only reads 1C; 1C analysis stays out of this public repo).
- **Klientlar (Qarzlar segment)** — customer debts (`type:"debt"`) and repayments (`type:"pay"`); "Oxirgi yozuvlar" list (last 30 entries).
- **Xodimlar** — staff (`D.staff`: salary, payDay, hasBonus, start time, since, active), monthly bonus (`D.bonus`),
  salary/advance payments = expense ops `{cat:"Oylik", staffId, ptype:"avans"|"oylik", month:"YYYY-MM"}`
  (month = whose salary it is; salary of month M is due on payDay of M+1), attendance `D.att` `{staffId, date, in, out}`
  with monthly totals. Schedule per staff: `start`, `end`, `dayOff` (0=Sunday..6), `trackFrom` (absences counted only from this date).
  Day swaps/exceptions in `D.dayx` `{staffId, date, type:"work"|"off"}` override the weekly day off.
  Owner "Xikmatillo" (`role:"Rahbar"`, salary 0, `noAtt:true`) is seeded once via `D.bossInit`: no attendance, shows money taken this month.
  Stats: planned days, came, absent dates, worked on day off, late (in > start), early (out < end), hours.

## Data
One object `D = {ops, sups, cust, start, vendors, staff, bonus, att, dayx, orgs}`:
- `ops`: `{kind:"sale", date, smena?, total?, naqd, humo, uzcard, karta, bank}`, `{kind:"exp", cat, acc, amount, vendor?}`, `{kind:"tr", acc, to, amount}`
- `sups`: deliveries `{sup, amount, date, days, photos:[path], pays:[{amount, acc, date, op?}]}`.
  A pay with `op` belongs to an expense op (counted once, via the op, in `balances()`).
- `vendors`: `{name, phone, days}`; `cust`: `{name, type, amount, acc?, date}`; `start`: opening balances per account.

Stored per Telegram user in Telegram CloudStorage (JSON split into keys `d0..dN`, count in `dn`)
plus a localStorage mirror (`dokon_v2`). Keep backward compatibility in `normalize()` — never break existing data.

## Photos
Receipt ("chek") photos: sale ops and exp ops have optional `photos:[path]` (kassa closing step 7 and Rasxod form),
via the shared `photoBox()` + `withPhotos()` helpers (upload on save; already-uploaded paths kept on retry).
Invoice photos go to Supabase Storage, project `eormaktfhkaygogibtul`, public bucket `nakladnoy`
(insert-only policy for anon; 3 MB limit; jpeg/png/webp). Client compresses to ≤1600px JPEG before upload.
The publishable key in `index.html` is public by design; never put a secret/service_role key in this repo.

## Navigation
Back button: Telegram `BackButton` (fallback `#backBtn` outside Telegram). Order: photo viewer → previous sheet
(sheet functions are wrapped by `_wrap` to record a stack; reopening a sheet already in the stack truncates it) →
close sheet → previous tab (any nav tab other than Asosiy goes back to Asosiy). New sheet functions must be added to the `_wrap` list.

## Second app: shaxsiy/ (owner's personal finances)
`shaxsiy/index.html` → https://mirfayozov21.github.io/shaxsiy/ — separate Telegram bot, same single-file style.
Tabs: Asosiy (accounts in UZS/USD, net worth via `D.rate`), Kirim-chiqim (`kind:"inc"|"exp"|"tr"`; `tr` between
different currencies stores `amountTo` and updates `D.rate`), Qarzlar (`D.debts` `{dir:"gave"|"took", cur, amount, acc?, due, pays}`),
Kredit (`D.loans` `{total, monthly, day, cur, pays}`; pays with `pre:true` = paid before tracking, no account;
optional `sched:[{date, prin, int}]` = bank schedule with different amounts/dates, see `schedInfo()`; one-time seeded loans are
recorded in `D.seeds` so they are never re-added after the user deletes them; seeds: `ixtiyor-2026`, `agrobank-mikroqarz-2026`, `avo-bank-2026`, `tbc-bank-2026`, `xalq-bank-2026` (+ fix `xalq-bank-2026-v2`, and `dekabr-2026-tolandi` = `fixDec()`: every loan's schedule/monthly payment up to Dec 2026 marked paid via a pay `{acc:null, note}` = "ilovadan tashqari")).
  A loan with `monthly:0` and no `sched` is a simple balance ("Grafiksiz"): no due date/warnings, payments just reduce it.
Dec 2026 redesign (dark green/cream/gold, Manrope; no bottom nav): pages `home` (dashboard: gold balance card = all accounts in UZS,
warnings, "Jami qolgan qarz" 6-month line from `oweAt()`, "Pul oqimi" sankey from `flowData()`, loan tickets, debts) and `hist` (Tarix, all
events from `events()`). Header buttons: Tarix, ⋯ (`moreSheet`: accounts, qarz berdim, loanSheet, trSheet, chiqim, rate).
Kirim (`opSheet` inc) REQUIRES a note (where the money came from). `paySheet` pays any open loan or took-debt from an account (pays may carry `note`).
`borrowSheet` (Qarz olish): person → debt `{dir:"took", dest, note}`; bank → loan `{dest, note, got}`; `dest` = dokon|balans|shaxsiy|boshqa,
only `balans` touches accounts (debt.acc, or an inc op `{cat:"Kredit", loan:id}` for bank loans). Note is required.
`D = {accs, ops, debts, loans, rate}`; storage keys are separate from the shop app: localStorage `shaxsiy_v1`,
CloudStorage `p0..pN` + `pn`. Do not share code paths/keys between the two apps.

## Access lock (both apps)
`OWNER_IDS` near the top of each `index.html` (owner Telegram ID 1243874281). Anyone else (or a plain browser) sees
"Ruxsat yo'q" with their own ID. To give a staff member access, add their ID to `OWNER_IDS` in the shop app.
For Playwright tests, stub `window.Telegram.WebApp.initDataUnsafe.user.id` with an allowed ID.

## Working on it
- Test in headless Chromium (Playwright) with `telegram.org` and `cdn.jsdelivr.net` routed to stubs;
  supabase.co is not reachable from the sandbox, so mock `window.supabase`.
- Commit to `main` and push; Pages updates in ~1 minute.
