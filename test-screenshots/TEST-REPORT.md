# Hotel Invoice Offset Prototype — Manual Test Report

Date: 2026-12-02
URL: http://127.0.0.1:8765/hotel-invoice-manage.html

## Results

| Step | Description | Result | Screenshot |
|------|-------------|--------|------------|
| 1 | Invoice list shows positive & negative amounts (negatives in red) | **PASS** | `01-invoice-list-positive-negative.png` |
| 2 | Click 上传发票 on first positive (123.00) → 「建议合并上传」 confirm modal with 取消 / 仅上传本条 / 合并上传 | **PASS** | `02-suggest-merge-confirm-modal.png` (+ desktop `02-suggest-merge-confirm-modal.webp`) |
| 3 | Click 「合并上传」 → merge modal opens, bills pre-checked, proposed total ≥ 0 (123.00) | **PASS** | `03-merge-upload-modal.png` (+ desktop webp/png) |
| 4 | Close merge → 上传发票 → 「仅上传本条」 → single upload modal | **PASS** | `04-single-upload-modal.png` (+ desktop webp/png) |
| 5 | Toolbar 「合并上传发票」 opens merge modal | **PASS** | `05-toolbar-merge-upload-modal.png` (+ desktop webp/png) |

## Notes
- Negative amounts use class `amount-neg` and render in red in the UI.
- Step 3: current bill (123.00) pre-checked; proposed total 123.00 ≥ 0.
- Step 5: toolbar opens merge modal with no pre-selection (amount 0.00) as expected for bulk entry.
