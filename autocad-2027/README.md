# Autodesk plot comparisons for ezdxf PR 1569

Tested on 2026-12-25 with the English AutoCAD engine in Civil 3D 2027 (acad.exe 26.0s), using DWG To PDF.pc3. The same model-space window was used for every plot, from (-5, -953) to (151, 15). The PDF contains vector crops of those plots. Captions and translations were added outside the samples. All compared plots identify the text font as DejaVuSans.

Open AutoCAD-1569.pdf for the visual key and all 40 cases. For an independent check, install the included DejaVu Sans font before opening the DXF files. Verify the font in the plot. A substituted font can change the wraps. The original source style specified a filename only. The new source also sets the font family.

Files 01-04 correspond to the four columns on pages 2-5. Files 05 and 06 correspond to the 20 additional Arabic cases on pages 6-7. File 07 is the upstream reference in the lower part of page 1. The samples are synthetic labels for typography tests.

The code is in dark13b/ezdxf at e487f09556bbec30d9b422b3bb8300eb993f1a0e.
From a checkout with its dependencies and DejaVu Sans available, use the following commands.

    python examples_dxf/create_mtext_rtl_examples.py --outdir default
    python examples_dxf/create_mtext_rtl_examples.py --outdir shaped --harfbuzz

The second command uses the optional rtl extra (uharfbuzz 0.57.0 here). Set EZDXF_BIDI_CHARACTER_TEST to a local copy of Unicode 16.0.0 BidiCharacterTest.txt for the optional conformance test. It checks the UAX #9 helper independently of MTEXT-specific decisions.

The CAD target is visual placement. Exact spacing, shaping across separate TEXT entities, explicit joiners, and other CAD engines/locales remain outside the verified result. The drawing add-on still lacks complete RTL glyph rendering.
