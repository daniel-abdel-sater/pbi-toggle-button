# Halo Slicer — Privacy Policy

**Publisher:** DanBi Studio
**Visual:** Halo Slicer (Power BI custom visual)
**Effective date:** 2026-05-07
**Applies to:** the Halo Slicer custom visual distributed via Microsoft AppSource and direct `.pbiviz` download.

DanBi Studio respects your privacy. This policy describes how the Halo Slicer custom visual handles report data and what is stored on your behalf, and is limited to the visual itself — not Power BI Desktop, the Power BI Service, or any other product.

## 1. How Halo Slicer handles your data

Halo Slicer runs entirely inside Power BI's visual sandbox in your browser or Power BI Desktop. It reads only the columns you bind to its field wells (`Field` and `Default Selection`), uses them to render buttons and propagate slicer filters, and never transmits report data anywhere. The visual makes no network calls, contacts no third-party servers, and loads no remote scripts, fonts, images, or map tiles. The `privileges` array in its capability manifest is empty, which means Power BI itself enforces that the visual cannot reach the public internet.

## 2. Data Sharing

DanBi Studio does not receive, share, sell, or process any data from your reports. There is no analytics SDK, error-reporting service, or licensing server in the visual.

Microsoft AppSource may collect aggregate licensing and usage telemetry under Microsoft's own terms; that data flow is between you and Microsoft and is governed by Microsoft's privacy policy, not ours.

## 3. Cookies and Local Storage

Halo Slicer does not set browser cookies and does not write to `localStorage` or `sessionStorage`. It uses Power BI's `persistProperties` API to save a small number of values **inside your `.pbix` report file** (not on your device or any server) so the visual can rehydrate state across page navigation and report reloads:

- The user's currently selected values per bound field (`toolbar.selectedValues`, a JSON map keyed by the column's queryName).
- Per-card "Apply to" slot index assignments (`<card>IndexMap`), so per-toggle format-pane overrides survive field reordering.
- A one-time sentinel that auto-disables Power BI's default visual title bar and background fill on first load (`toolbar.pbiDefaultsApplied`, plus the `title.show=false` and `background.show=false` writes it triggers).

These values are part of your report file. They travel with the `.pbix` only when you share the report.

## 4. Your Data Rights

Because Halo Slicer does not collect personal data, DanBi Studio is not a "data controller" under GDPR Article 4 with respect to this visual, and there is no personal data for us to access, correct, export, or delete. The same is true under the CCPA — we do not "sell" or "share" personal information because none is collected. Any rights you have over data inside your `.pbix` are governed by your own organization's data handling, not by us.

## 5. Retention

Zero. We retain no data from your reports because we never receive any.

## 6. Security

The visual runs in Power BI's sandbox with no network egress permitted. There is no remote endpoint, no API key, no authentication channel — and therefore no transmission to secure. State that survives across sessions lives in your own `.pbix` file under your organization's existing security and access controls.

## 7. Children's Privacy

Halo Slicer is a developer tool intended for Power BI report authors. It is not directed to children under 13, and DanBi Studio does not knowingly collect personal information from anyone — including children — through this visual.

## 8. Changes to this policy

If this policy changes, the new version will replace this file in the visual's distribution package and on DanBi Studio's website. The "Effective date" at the top of the document indicates when the current version took effect.

## 9. Governing Law

This policy is governed by the laws of Lebanon, with venue in the courts of Beirut.

## 10. Contact

Questions about this policy or about Halo Slicer's data handling can be sent to **[support@danbistudio.com](mailto:support@danbistudio.com)**. We aim to respond within two business days.

---

See also: [DanBi Studio's general privacy policy](https://danbistudio.com/privacy).
