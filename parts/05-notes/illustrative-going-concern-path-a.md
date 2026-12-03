# Note 2(b) — Going concern Path A / 持續經營（路徑 A）

**Allen lock 2026-09-19** (parent / holding-company support variant topped up from HRise inactive golden face).  
Shareholder + director variants already in wiki `n02-basis-policies`; parent variant locked here for inactive/subsidiary shells.

**Allen lock 2026-10-23 (HKT)** — Path A net-liabilities sentence only. Both date styles below are accepted and locked. Neither is must-only. Support paragraphs on this page are unchanged.

**Rules (all Path A)**
- Net liabilities at BS date; support letter(s) resolve GC → **Clean UQ**; **no** MURGC EOM; **no** “notwithstanding the material uncertainty”.
- Net-liabilities sentence: **both** date styles are locked. Team may pick either. Do not invent a third. The point is whether a calendar date is shown (年月日 vs 結算日). Amounts in Allen’s exact source are examples — paste the placeholders.
  - **(a) Form 結算日** — in Variant P and Variant S below. 「於結算日」 / “as at the balance sheet date”, with 「總負債超出其總資產」 / “total liabilities exceeded its total assets by HK$…”. Chinese currency stays 港幣 (no 元).
  - **(b) Form Dated** — explicit year-end calendar date (the balance sheet date written as 年月日, not the approval date). 「於[年]年[月]月[日]日，本公司之淨負債為港元[淨負債金額]元。」 / “As at [DAY] [MONTH] [YEAR], the Company had net liabilities of HK$[NET_LIABILITIES_AMOUNT].” Chinese currency is 港元…元. Paste-ready block at the end of this page. Swap only that sentence into Variant P or Variant S.
- Single net-liabilities figure.
- Path 0 (net assets): **delete** entire GC sub-section.
- Path B (material external creditors unresolved): separate pair — Note 2 + AR MURGC — see [`illustrative-going-concern-path-b.md`](./illustrative-going-concern-path-b.md) and [`../03-ar/murgc-path-b.md`](../03-ar/murgc-path-b.md) (**live Allen lock 2026-12-01 (HKT)**; merged at 616b26db (PR #27)). Do not apply Form Dated from this lock to Path B.

---

## Variant P — Immediate / ultimate holding company support *(HRise top-up)*

**When:** subsidiary / group shell; GC support from **holding company** (not shareholders/directors).

**Specimen:** Form 結算日. To use Form Dated, replace only the net-liabilities sentence with the Path A block at the end of this page. Do not change the support paragraphs.

### English

```
Going concern

The financial statements have been prepared on a going concern basis.

As at the balance sheet date, the Company's total liabilities exceeded
its total assets by HK$[NET_LIABILITIES_AMOUNT].

The Company's immediate and ultimate holding company, [HOLDING COMPANY
NAME], has provided a letter of support confirming its commitment to
provide adequate financial support to enable the Company to meet its
obligations as they fall due for a period of not less than twelve months
from the date of approval of these financial statements.

Based on the letter of financial support, the directors are satisfied
that the Company will have sufficient working capital to meet its
financial obligations as and when they fall due. Accordingly, the
financial statements have been prepared on a going concern basis.
```

### 中文

```
持續經營

本財務報表已按持續經營基準編製。

於結算日，本公司之總負債超出其總資產港幣[淨負債金額]。

本公司之直接及最終控股公司[控股公司名稱]已提供支援函，確認其承諾
提供充足之財務支持，以使本公司能夠在不超過本財務報表批准日期起計
十二個月之期間內償還到期之債務。

基於該財務支援函，董事信納本公司將有足夠營運資金以於其到期時償還
其財務責任。因此，本財務報表已按持續經營基準編製。
```

**Provenance:** HRise Limited FINAL CLIENT (inactive single-year). Singular **letter** (holding company). If immediate ≠ ultimate, name the entity that actually gave the letter; do not invent dual support.

---

## Variant S — Shareholders' letters of support *(wiki Path A)*

**Specimen:** Form 結算日. To use Form Dated, replace only the net-liabilities sentence with the Path A block at the end of this page. Do not change the support paragraphs.

### English

```
Going concern

The financial statements have been prepared on a going concern basis.

As at the balance sheet date, the Company's total liabilities exceeded
its total assets by HK$[NET_LIABILITIES_AMOUNT].

The Company's shareholders have provided letters of support confirming
their commitment to provide adequate financial support to enable the
Company to meet its obligations as they fall due for a period of not
less than twelve months from the date of approval of these financial
statements.

Based on the letters of financial support, the directors are satisfied
that the Company will have sufficient working capital to meet its
financial obligations as and when they fall due. Accordingly, the
financial statements have been prepared on a going concern basis.
```

### 中文

```
持續經營

本財務報表已按持續經營基準編製。

於結算日，本公司之總負債超出其總資產港幣[淨負債金額]。

本公司股東已提供支援函，確認彼等承諾提供充足之財務支持，以使本
公司能夠在不超過本財務報表批准日期起計十二個月之期間內償還到期
之債務。

基於該等財務支援函，董事信納本公司將有足夠營運資金以於其到期時
償還其財務責任。因此，本財務報表已按持續經營基準編製。
```

---

## Form Dated — alternative net-liabilities sentence (Path A)

**Shared alternative for Variant P and Variant S.** Replace only the net-liabilities sentence. Leave every support paragraph as locked above. Do not use this sentence on Path B. Do not invent a third date style.

The calendar date is the year-end / balance sheet date written out (年月日), not the date the financial statements are approved.

Allen exact source (example amount — do not paste the figure): 於二零二五年十二月三十一日，本公司之淨負債為港元6,964,854.00元。

House Form 結算日 (example amount — the locked specimens above already use placeholders; Chinese currency on that form stays 港幣): 於結算日，本公司之總負債超出其總資產港幣6,964,854.00。

### English

```
As at [DAY] [MONTH] [YEAR], the Company had net liabilities of HK$[NET_LIABILITIES_AMOUNT].
```

### 中文

```
於[年]年[月]月[日]日，本公司之淨負債為港元[淨負債金額]元。
```

---

## Related

- Path B pair (live Allen lock 2026-12-01 (HKT); merged at 616b26db (PR #27)): [illustrative-going-concern-path-b.md](./illustrative-going-concern-path-b.md) · AR MURGC [../03-ar/murgc-path-b.md](../03-ar/murgc-path-b.md)
- GC matrix: [../../wiki/docs/99-appendices/gc-reference.md](../../wiki/docs/99-appendices/gc-reference.md)
- Fellow costs not recharged: [illustrative-fellow-costs-not-recharged.md](./illustrative-fellow-costs-not-recharged.md)
- Holding company Note 19: [illustrative-holding-company.md](./illustrative-holding-company.md)
