# AUDIT — University Physics Volume 2, spoken edition (package audit summary)

Generated at packaging time, 2026-12-12, and regenerated 2026-12-13 from
the final manifest of record
`FINAL_MANIFEST.csv` (SHA256 5215ffaf13cc8247ff456a71ef73558987f5364309e76493796e240b725ee3bf) — every figure in this document is
generated from that manifest or measured directly from the packaged audio;
none is hand-carried. The 2026-12-13 regenerations: a first refresh
corrected the package totals after a corrected page; a second corrected
the no-audio accounting sentence, the player labels, and the front
door's numbering statement; a third placed each no-audio
page's note at its place in both players and corrected the no-audio
document's player-entry sentence; a fourth was the release packaging
re-run behind the full release audit 16 (December 13, 2026); and this
fifth regeneration is the corrected-edition packaging behind the full
release audit 17 (December 13, 2026), which passed the whole book at
zero confirmed defects — twelve answer-key pages were replaced with
their corrected audio in this re-run, and every other page is unchanged.

- Pages packaged: 753
- Total packaged bytes: 2,192,906,205
- Total running time, measured directly from the packaged audio (as-played basis): 137036.4 s = 38.07 h
- Total running time, manifest-column basis: 136906.0 s (a standing measurement-basis difference, recorded in the release audit)
- Codec, all pages: MP3, 24,000 Hz, mono (0 exceptions)
- Metadata: file tags on every packaged file carry no field other than the encoder stamp — 0 files with extra tags; no ID3v1 tag on any file (per the release audit)

## Release gate of record
- FULL release audit 8 (December 11, 2026): PASS, zero confirmed defects — receipt: `audit-receipts/RECEIPT_RELEASE_AUDIT_8.md`
- A further check of the corrected pages, completed December 12, 2026, found four pages whose spoken values differed from the printed book; those four pages were corrected and checked again clean — receipt: `audit-receipts/RECEIPT_CORRECTION_FOUR_PAGES_RECHECK.md`. This package is built from the book as corrected.
- A further check after that (Release Audit 9, December 12, 2026) found one more page with a spoken value differing from the printed book; that page was corrected and checked again clean, and this package carries the corrected page — receipt: `audit-receipts/RECEIPT_CORRECTION_D1_PAGE_0210.md`.
- Release Audit 10 (December 12, 2026) verified the 15 print pages that carry no audio in this edition: every speakable passage on them is absent in print or already spoken on a neighbouring page. Those pages are named in `PRINT_PAGES_WITHOUT_AUDIO.md` and are carried in the manifest as closure rows — this is the coverage check the no-audio document rests on.
- FULL release audit 16 (December 13, 2026): PASS, zero confirmed defects — the whole book audited again in full after the corrections above.
- FULL release audit 17 (December 13, 2026): PASS, zero confirmed defects — the whole book audited again in full after the answer-key figure descriptions were restored on twelve pages; this package is assembled from the audio that audit verified, regenerated at packaging time behind it.
- Earlier release audits 4–7, the independent publication audit, and the correction receipts stand in `audit-receipts/` as the dated record of what each one found and what was corrected after it. Release audit 7 was completed before the end-of-chapter numbering correction recorded in `RECEIPT_CORRECTION_R24_NUMBERING.md`; release audit 8 covers the whole book again after that correction.

## Self-verification (the 2026-12-13 regenerations, latest the Audit 17 corrected-edition packaging)
- Files hashed: 753 / matched against the final manifest: 753
- Pages whose packaged audio differs from the pre-correction packaging manifest: 12 (print page 725, 726, 731, 734, 737, 743, 749, 750, 752, 755, 757, 758) — those pages were corrected after that package was generated; this regeneration replaced exactly those pages and changed no other audio
- The package `FINAL_MANIFEST.csv` is a byte copy of the book-level manifest of record (SHA256 5215ffaf13cc8247ff456a71ef73558987f5364309e76493796e240b725ee3bf); every packaged file's size and SHA256 were recomputed against it in this run: 753 of 753 matched
- Totals measured directly from the packaged copies: 2,192,906,205 bytes; 137036.4 s as-played
