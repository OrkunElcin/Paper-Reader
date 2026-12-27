[Paper Reader](../README.md) / [Screenshot gallery](../GALLERY.md)

# Ten PDF tabs on Windows

A local preview of the changes in Windows 2.2.4 took **43 ms** to switch tabs and **52 ms** with an unsaved image in every tab. The corresponding medians in the earlier Paper Reader preview were **100 ms** and **100 ms**. The newer run used **6.92 MiB more** private RAM during edited switches and **12.08 MiB more** after restoring the window.

Only the new Paper Reader column was measured in the most recent session. The earlier preview and the paid PDF editor (2025.3) come from the [previous test](preview-windows.md). The new executable was measured before the release version number changed. Results apply to this computer and workload.

![Time to display the requested page](../media/v224/time.svg)

![Private physical memory including helpers](../media/v224/memory.svg)

## Measurements

| Task | Reader | Time (ms) | Main process (MiB) | With helpers (MiB) |
| :--- | :--- | ---: | ---: | ---: |
| Open one PDF | Paper Reader · earlier | 704.71 | 62.81 | 71.87 |
| Open one PDF | Paid PDF editor | 7,357.55 | 91.78 | 91.78 |
| Open one PDF | Paper Reader · current | 509.23 | 62.87 | 72.53 |
| Open ten PDFs | Paper Reader · earlier | 911.93 | 102.71 | 111.76 |
| Open ten PDFs | Paid PDF editor | 8,645.04 | 106.07 | 106.07 |
| Open ten PDFs | Paper Reader · current | 806.93 | 103.21 | 110.91 |
| Switch tabs | Paper Reader · earlier | 100.45 | 72.50 | 81.60 |
| Switch tabs | Paid PDF editor | 316.44 | 351.67 | 351.67 |
| Switch tabs | Paper Reader · current | 43.14 | 72.20 | 79.93 |
| Switch after edits | Paper Reader · earlier | 99.66 | 65.68 | 74.65 |
| Switch after edits | Paid PDF editor | 332.60 | 356.52 | 356.52 |
| Switch after edits | Paper Reader · current | 52.38 | 73.83 | 81.57 |
| Restore window | Paper Reader · earlier | 167.00 | 57.02 | 63.87 |
| Restore window | Paid PDF editor | 534.39 | 348.05 | 348.05 |
| Restore window | Paper Reader · current | 65.48 | 68.72 | 75.95 |

[All readings in CSV](windows-224.csv) · [Individual tab timings](windows-224-switches.csv)

## Method and limitations

- **Workload.** Ten marked PDF copies in the same order, 501 pages and 48,479,866 bytes in total. The first document had 11 pages. File hashes were checked after testing.
- **Launch.** Each run started a new process. Timing stopped once the requested page marker appeared in the foreground. With ten PDFs, that was the last tab. We checked the other nine tabs separately.
- **Switching.** After a warm-up pass, each interval ran from sending Ctrl+Tab until the destination marker appeared. We took the median of ten switches, pasted a 480 × 264 image into each document without saving and repeated the test. We verified the edits on return. After about three seconds minimized, we timed the last page becoming visible again.
- **Memory.** The median private working set includes the reader and its helpers. We sampled about four times a second throughout each switch pass and from two to four seconds after launch or restore. Shared pages and an independent updater are excluded. The updater briefly reached 2,072 MiB of total working set in the earlier test, a different metric.
- **Computer.** Windows 11 Pro, Intel Core Ultra 7 155H, 16 GB RAM, Intel Arc Graphics, 2880 × 1800 at 200% scaling. Paper Reader had a 2640 × 1624 client area. The other editor had 2880 × 1704. Each used its own layout. No model inference or translation task ran during the tests.
- **Variation.** Launches and window restores each had a single observation per reader and workload. Disk cache, focus, different methods of sending keystrokes, screen sampling and memory reclamation can change results. The paid editor lost focus for about 0.9 s and 2.3 s during the one-file and ten-file launches. Both intervals count toward elapsed time. The measurements cannot isolate the effect of each code change.
