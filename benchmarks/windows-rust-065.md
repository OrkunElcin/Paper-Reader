[Paper Reader](../README.md) · [Türkçe](windows-065.tr.md)

# Paper Reader 0.6.5 · Windows

On Windows, **Paper Reader 0.6.5** displayed one 11-page PDF in **0.120 s**. When launched with ten PDFs, it showed the last tab in **0.137 s**. Median tab switches took **35.0 ms** before edits and **46.5 ms** with an unsaved image on every tab. Restoring the minimized window took **91.2 ms**, up from 65.5 ms in the earlier test.

Only Paper Reader was measured again. The 2.2.4 preview and paid editor results are historical. Caching, focus and input delivery can affect the comparison.

![Time to page display](../media/reader-065/time.svg)

![Private working set](../media/reader-065/memory.svg)

| Task | Paper Reader ms | 2.2.4 ms | Paid ms | Paper Reader MiB | 2.2.4 MiB | Paid MiB |
|:--|--:|--:|--:|--:|--:|--:|
| One PDF | 119.79 | 509.23 | 7357.55 | 10.84 | 72.53 | 91.78 |
| Ten PDFs, last tab | 137.11 | 806.93 | 8645.04 | 14.34 | 110.91 | 106.07 |
| Switch tabs | 35.02 | 43.14 | 316.44 | 16.78 | 79.93 | 351.67 |
| Switch after edits | 46.48 | 52.38 | 332.60 | 24.05 | 81.57 | 356.52 |
| Restore window | 91.23 | 65.48 | 534.39 | 22.05 | 75.95 | 348.05 |

[Measurements](windows-065.csv) · [Individual switches](windows-065-switches.csv) · [Samples and events](windows-065-samples.csv) · [Previous benchmark](windows-224.md)

## Method and limitations

- Windows 11 Pro, Intel Core Ultra 7 155H, 16 GB RAM, Intel Arc. Display 2880 × 1800 at 200%. Both Paper Reader client areas were 2640 × 1624. The paid editor used 2880 × 1704.
- The ten marked PDF copies totalled 501 pages and 48,479,866 bytes in the same order. File hashes were verified before and after. No documents or screenshots are included.
- One observation per launch and restore. The timer stopped when the requested page marker appeared on the window surface. Seeing the last tab does not imply that every page has rendered. The disk cache was not cleared.
- After one warm-up pass we measured the median of ten Ctrl+Tab switches, pasted the same 480 × 264 uncompressed bitmap into each tab without saving, and repeated the pass. We checked the image on every return and after restoring the window, minimized for about three seconds.
- Paper Reader received targeted Ctrl+Tab events through its window input queue. We sampled the page marker directly on its window. Historical tests used different foreground and keyboard automation. The paid editor’s historical launch times include focus delays. Small differences cannot establish a speedup on their own.
- Memory is median private working set for the main process and its children. Samples were taken roughly every 250 ms, from two to four seconds after display on launch and restore, and from the first command through the last destination during each switch pass. Shared pages and the separate updater are excluded. No AI inference ran.
