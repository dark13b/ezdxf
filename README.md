# ezdxf PR #1569 (Issue #1259) — 20-Case RTL/BiDi MTEXT Visual Repro Package

This package contains a 20-case DXF test matrix comparing:
- **`source.dxf`**: original `MTEXT` entities (R2018) using `DejaVuSans.ttf`.
- **`upstream.dxf`** (+ `upstream.json`): exploded with upstream `ezdxf` (`bd679d78131fc1fc3eae5982290ff104ed2804ec`).
- **`candidate.dxf`** (+ `candidate.json`): exploded with PR #1569 candidate branch (`fix/1259-rtl-mtext-explode`).
- **`reproduce.py`**: reproducible generator & DXF audit/manifest script.
- **`DejaVuSans.ttf`**: free TrueType font (DejaVu Fonts, https://dejavu-fonts.github.io/).

## Visual Verification Steps (AutoCAD / BricsCAD / LibreCAD)

1. Install **`DejaVuSans.ttf`** so your CAD application uses the exact same font metrics.
2. Open **`source.dxf`**, **`upstream.dxf`**, and **`candidate.dxf`** side by side at the same zoom level.
3. Compare each of the 20 layers (original `MTEXT` vs `upstream` exploded vs `candidate` exploded).
   Passing `doc.audit()` alone does **not** prove visual CAD correctness.

## Regenerating Locally (Windows PowerShell)

```powershell
$env:EZDXF_DISABLE_C_EXT = "1"
$env:PYTHONPATH = "$PWD/upstream-src/src"
python reproduce.py source source.dxf
python reproduce.py explode source.dxf upstream.dxf
$env:PYTHONPATH = "$PWD/candidate-src/src"
python reproduce.py explode source.dxf candidate.dxf
```

## Cases Requiring Specific AutoCAD Visual Verification

All 20 cases pass DXF audit (`0` errors, `0` unexploded `MTEXT` entities remaining). Both `EN_CONTROL` and `EN_LRM` (pure-LTR with `U+200E`) are byte-identical between `upstream.json` and `candidate.json`.

The following cases explicitly need visual comparison against AutoCAD's `MTEXT` rendering before claiming visual parity:
1. **`HE_TAB`** (`\pxt20,45;שלום\tעולם שני`): currently keeps logical tab-field order (`שלום` at left anchor, `עולם שני` reordered inside the second field at the tab stop). Verify whether AutoCAD reverses fields or anchors RTL tabs from the right margin.
2. **`AR_STROKES` & `AR_COLUMNS`** (`تسليح الجسر 250 mm` -> `mm 250` vs `AR_MIXED` `(B-12) — 250 mm` -> `250 mm`): strict UAX #9 applies W2 (`EN -> AN` after Arabic `AL`) + N1/N2, flipping `250 mm` to `mm 250` when immediately preceded by Arabic without intervening Latin. Verify whether AutoCAD matches UAX #9 here.
3. **`AR_INLINE`, `AR_JOIN`, `AR_NUM`, `AR_MIXED`**: verify Arabic contextual joining, `ZWJ` preservation, punctuation/bracket mirroring, and entity splits across inline color/height changes in AutoCAD.
4. **`AR_JUSTIFY`**: verify right-alignment of unexpanded/last lines in RTL justified paragraphs against AutoCAD.
5. **All remaining RTL/mixed/wrapped/fraction cases**: capture before/after screenshots comparing `source.dxf`, `upstream.dxf`, and `candidate.dxf`.
