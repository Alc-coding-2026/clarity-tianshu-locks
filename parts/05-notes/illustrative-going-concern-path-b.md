# Note 2(b) — Going concern Path B / 持續經營（路徑 B）— pair with AR MURGC

**Live Allen lock 2026-12-01 (HKT). Merged at 616b26db (PR #27). Public locks republish is a later step.**

**Path B is a pair (Note 2 + AR MURGC).** Write **Note 2 first** (this page is the disclosure home), then the auditor's-report MURGC paragraph on [`../../03-ar/murgc-path-b.md`](../../03-ar/murgc-path-b.md). If Note 2 is Path B, the AR must include the MURGC paragraph. If the AR has the MURGC paragraph, Note 2 must be the Path B note. Do not use one without the other.

**Language:** English face is house authority. 繁體中文 is editorial house ZH, not an official HKICPA / CR translation. Lock AR and Note 2 Chinese as shown, including the wording difference **重大不確定性** (AR) vs **重大不確定因素** (Note 2). Do not silently harmonize.

**Approval:** [`../../review/approvals/2026-12-01-gc-path-b-murgc-pair.json`](../../review/approvals/2026-12-01-gc-path-b-murgc-pair.json)

**Source:** wiki specimens at `main` (`wiki/docs/05-notes/n02-basis-policies.md` Path B section; `wiki/docs/03-ar/uq-pathb.md`). Wording copied character-for-character. Do not invent.

## Rules

- **Use when:** net liabilities + material external creditors (bank, trade) → material uncertainty **NOT** fully resolved. AR is unmodified (UQ) + MURGC. Opinion is not modified in respect of this matter.
- **Path A remains the live lock** when letters of support resolve going concern: clean UQ, **no** MURGC paragraph, **no** “notwithstanding the material uncertainty.” Path A: [`illustrative-going-concern-path-a.md`](./illustrative-going-concern-path-a.md) (Allen 2026-09-19 / 2026-10-23). Do not change Path A specimen wording.
- **Path 0 (net assets):** delete the entire GC sub-section; no Path B Note 2; no MURGC.
- “notwithstanding the material uncertainty described below” / 「儘管存在下述之重大不確定因素」 is **required** on Path B Note 2 and **forbidden** on Path A.
- The locked Path B Note 2 recites shareholders' letters of support (plural “letters of support” / 「該等財務支援函」), same shape as Path A Variant S. **Reciting letters does not convert Path B into Path A.** Do not invent a director-letter or holding-company Path B variant (wiki has only this shareholder form). Do not invent a no-letter Path B note; if no letters have been provided, do not use this exact specimen — that would need a later Allen election.
- Do **not** apply Path A Form Dated to Path B. Path B net-liabilities sentence stays **Form 結算日** as in the wiki: “As at the balance sheet date, the Company's total liabilities exceeded its total assets by HK$[NET_LIABILITIES_AMOUNT].” / 「於結算日，本公司之總負債超出其總資產港幣[淨負債金額]。」 Chinese currency stays **港幣**, no 元.
- Do **not** use the locked break-up / deregistration EOM ([`../03-ar/eom-breakup-basis.md`](../03-ar/eom-breakup-basis.md)) for Path B, and do **not** use Path B MURGC for a break-up pack.
- AR points to **Note 2**; Note 2 is the disclosure home. If the going-concern sub-section is numbered other than 2(b), keep the AR “Note 2” pointer aligned to the actual note that contains this wording; do not invent a new AR formula beyond the locked paragraph.

---

## 1. How to write Note 2 (write this first)

This is the disclosure home. Paste the locked block as Note 2(b) (or the actual going-concern sub-section number). Replace only `[NET_LIABILITIES_AMOUNT]` / `[淨負債金額]`.

### English

```
(b) Going concern

The financial statements have been prepared on a going concern basis
notwithstanding the material uncertainty described below.

As at the balance sheet date, the Company's total liabilities exceeded
its total assets by HK$[NET_LIABILITIES_AMOUNT]. This condition
indicates a material uncertainty that may cast significant doubt on
the Company's ability to continue as a going concern.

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
(b) 持續經營

儘管存在下述之重大不確定因素，本財務報表已按持續經營基準編製。

於結算日，本公司之總負債超出其總資產港幣[淨負債金額]。該情況顯示
存在重大不確定因素，可能對本公司持續經營之能力構成重大疑問。

本公司股東已提供支援函，確認彼等承諾提供充足之財務支持，以使本
公司能夠在不超過本財務報表批准日期起計十二個月之期間內償還到期
之債務。

基於該等財務支援函，董事信納本公司將有足夠營運資金以於其到期時
償還其財務責任。因此，本財務報表已按持續經營基準編製。
```

### Placeholders

| Token | Fill from |
| --- | --- |
| `[NET_LIABILITIES_AMOUNT]` / `[淨負債金額]` | Single net-liabilities figure at the balance sheet date (total liabilities exceeded total assets) |

---

## 2. Then write the AR MURGC paragraph (the other half of the pair)

**Placement:** after **Basis for Opinion**, before **Directors' Responsibilities**.

**Heading:** `MATERIAL UNCERTAINTY RELATED TO GOING CONCERN` / `與持續經營相關之重大不確定性`. This is **not** an “Emphasis of Matter” heading. Do not use the locked break-up / deregistration EOM for this.

The full AR module (same wording) is [`../../03-ar/murgc-path-b.md`](../../03-ar/murgc-path-b.md).

### English

```
MATERIAL UNCERTAINTY RELATED TO GOING CONCERN

We draw attention to Note 2 in the financial statements, which indicates
that the Company is in a net liabilities position. A material uncertainty
exists that may cast significant doubt on the Company's ability to continue
as a going concern. Our opinion is not modified in respect of this matter.
```

### 中文

```
與持續經營相關之重大不確定性

謹請 閣下注意財務報表附註2，當中顯示 貴公司處於淨負債狀況。
此情況存在重大不確定性，可能對 貴公司持續經營能力構成重大疑問。
本核數師之意見並無就此作出修訂。
```

> **AR-only optional swap (do not invent a matching Note 2 sentence):** wiki allows replacing “is in a net liabilities position” → “is in a net current liabilities position” in the AR paragraph only. Note 2 wiki has no net-current-liabilities specimen. **Do not use this AR swap unless Allen later locks a matching Note 2 sentence.** Do not invent that Note 2 sentence.

---

## Related

- AR MURGC module (pair): [`../../03-ar/murgc-path-b.md`](../../03-ar/murgc-path-b.md)
- Path A (live lock — clean UQ, no MURGC): [`illustrative-going-concern-path-a.md`](./illustrative-going-concern-path-a.md)
- Unmodified AR shell: [`../03-ar/standard.md`](../03-ar/standard.md)
- Break-up / dereg EOM (not this path): [`../03-ar/eom-breakup-basis.md`](../03-ar/eom-breakup-basis.md)
- Wiki source (Note 2): [`../../wiki/docs/05-notes/n02-basis-policies.md`](../../wiki/docs/05-notes/n02-basis-policies.md)
- Wiki source (AR): [`../../wiki/docs/03-ar/uq-pathb.md`](../../wiki/docs/03-ar/uq-pathb.md)
- GC matrix: [`../../wiki/docs/99-appendices/gc-reference.md`](../../wiki/docs/99-appendices/gc-reference.md)

## 中文摘要

**Allen 2026-12-01（HKT）現行鎖定，已於 616b26db（PR #27）合併。公開 locks republish 為其後步驟。** 路徑 B 為成對披露：先寫附註 2（本頁為披露本文），再於核數師報告加入「與持續經營相關之重大不確定性」段（見 [`murgc-path-b.md`](../../03-ar/murgc-path-b.md)）。二者必須一齊使用。適用於淨負債且有重大外部債權人、重大不確定性尚未完全消除之情況；意見仍為無保留，並就此事項不作修訂。路徑 A 仍為現行鎖定（支援函已消除持續經營疑慮：清潔無保留、無 MURGC、不得寫「儘管存在下述之重大不確定因素」）。本頁中文為編輯繁體，非正式翻譯。附註 2 用「重大不確定因素」，核數師報告用「重大不確定性」，不得擅自劃一。
