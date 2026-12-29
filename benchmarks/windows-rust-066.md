[Paper Reader](../README.md) · [Türkçe](windows-066.tr.md)

# Paper Reader 0.6.6 · Windows

After three seconds minimized, the edited page returned in **53.04 ms** in Paper Reader 0.6.6 and **92.25 ms** in 0.6.5. That is **42.5% less waiting** across the two medians. The five individual times ranged from 45.95 to 59.49 ms and from 83.35 to 107.73 ms respectively.

The previous reader discarded its rendered page on minimize. Restoring it started a fresh render, even when the document and window size were unchanged. The new reader reuses a completed view for up to 15 seconds. It releases the worker cache and drawing buffer immediately. It keeps the view only when the page images total at most 16 MiB and available RAM exceeds 768 MiB. On timeout, a different view or a size change, the page renders again.

The short-lived cache has a memory cost. While minimized, median private memory increased from 16.30 to 22.12 MiB. That uses each run’s samples from 0.6 to 2.6 seconds after minimization, then the median across runs. After restore the values were 21.69 and 22.12 MiB.

Both Paper Reader versions ran on the same Windows PC. The older 2.2.4 preview figures are historical. The main change targets window restore. Small launch or tab differences may vary from run to run.

| Task | 0.6.5 ms | 0.6.6 ms | 2.2.4 ms | 0.6.5 MiB | 0.6.6 MiB | 2.2.4 MiB |
|:--|--:|--:|--:|--:|--:|--:|
| One PDF | 99.83 | 95.28 | 509.23 | 11.10 | 11.21 | 72.53 |
| Ten PDFs, last tab | 138.33 | 120.94 | 806.93 | 13.93 | 14.21 | 110.91 |
| Switch tabs | 42.69 | 35.94 | 43.14 | 16.75 | 15.60 | 79.93 |
| Switch after edits | 42.78 | 37.86 | 52.38 | 27.38 | 20.44 | 81.57 |
| Restore | 92.25 | 53.04 | 65.48 | 21.69 | 22.12 | 75.95 |

![Time to page display](../media/reader-066/time.svg)

![Private working set](../media/reader-066/memory.svg)

[Measurements](windows-066.csv) · [Five runs](windows-066-runs.csv) · [Tab switches](windows-066-switches.csv) · [Raw samples](windows-066-samples.csv) · [Paid editor comparison](windows-065.md)

## Method and limitations

For the launch comparison we alternated the order of the two builds over five rounds per case. The chart shows those medians. The first, separate single-PDF attempt for 0.6.6 took 400.22 ms. Starting the process accounted for 295.66 ms of it. That observation is included in the samples, outside the alternating series. The original 0.6.5 measurement was 119.79 ms. The slowest ten-PDF launch in the alternating series, 411.07 ms on 0.6.6, is included. The OS disk cache was left intact.

- Windows 11 Pro, Intel Core Ultra 7 155H, 16 GB RAM, Intel Arc. Display 2880 × 1800 at 200%. Both Paper Reader client areas were 2640 × 1624. The paid editor used 2880 × 1704.
- The ten marked PDF copies totalled 501 pages and 48,479,866 bytes in the same order. File hashes were verified before and after. No documents or screenshots are included.
- We timed launch to the requested marker on the window surface. This measures the first page of the last tab, not rendering all 501 pages. Each Paper Reader restore value is the median of five restores. The historical build had one launch per case and one restore.
- After one warm-up pass we measured the median of ten Ctrl+Tab switches, pasted the same 480 × 264 uncompressed bitmap into each tab without saving, and repeated the pass. We checked the image on every return and after restoring the window, minimized for about three seconds.
- Paper Reader received targeted Ctrl+Tab events through its window input queue. We sampled the page marker directly on its window. Historical tests used different foreground and keyboard automation. The paid editor’s historical launch times include focus delays. Small differences cannot establish a speedup on their own.
- Memory is median private working set for the main process and its children. Samples were taken roughly every 250 ms, from two to four seconds after display on launch and restore, and from the first command through the last destination during each switch pass. Shared pages and the separate updater are excluded. No AI inference ran.

## After 15 seconds

In a separate check with ten unedited PDFs, median private memory during the longer minimize interval was 11.28 MiB between seconds 2 and 13, then 6.43 MiB between seconds 16 and 18. The same page came back after 18.5 seconds. This check exercises the timeout and is excluded from the five edited-tab restores.

## Historical paid editor comparison

Only the Paper Reader 0.6.6 column uses these new measurements. The historical editor launch measurements include a focus delay. See the [earlier methodology](windows-224.md) and [values](windows-066-paid.csv).

![Time](../media/reader-066/time-paid.svg)

![Memory](../media/reader-066/memory-paid.svg)
