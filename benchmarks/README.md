[← Paper Reader](../README.md) · [Türkçe](README.tr.md)

# PDF performance on Windows

## Paper Reader Rust 0.6.7

**Windows 11** · Paper Reader Rust 0.6.7, SumatraPDF 3.6.1 and a paid PDF editor opened the same documents. The ten-PDF test stops at the first page of the last tab. Each chart row has its own scale.

Rust used the least private memory in these four tests. The gap on one PDF was just 0.38 MiB. SumatraPDF restored the minimized window 4.36 ms sooner. The paid editor opened in a smaller window. These measurements cover page display and exclude AI inference. Small timing differences can fall within measurement noise.

![Time to visible page](../media/rust-067/time.svg)

![Private working set](../media/rust-067/memory.svg)

[Method and results](windows-rust-067.md) · [Medians](windows-rust-067.csv) · [Runs](windows-rust-067-runs.csv) · [Samples](windows-rust-067-samples.csv) · [Edits](windows-rust-067-edited.csv)

[Previous Rust benchmark](windows-rust-066.md)

<details>
<summary>Archive · Paper Reader 2.1.4</summary>

[← Paper Reader](../README.md) · [Türkçe](README.tr.md) · [Six launches](installed-trials.csv) · [Memory and CPU samples](installed-timeline.csv)

# Opening an 11-page PDF on Windows

**26 December 2026** · Windows 11 Pro · Intel Core Ultra 7 155H · 16 GB RAM

We opened one article in **Paper Reader 2.1.4** and **one paid PDF editor**. Paper Reader was already running in the system tray. The editor started a new process on each launch. This comparison reflects that setup on one PC. Results can change with startup settings, background tasks and update schedules.

![Private RAM over 25 seconds, including the editor’s temporary update process](../media/installed.svg)

## What used the memory?

The editor’s updater ran for a median of 11.66 seconds. Its memory use exceeded 1 GiB for about 10 seconds and peaked near 2 GiB. The editor’s main process peaked at 93.6 MiB. At 25 seconds, **both apps used about 92 MiB** including helpers.

Each value below is the median of three launches. A window can appear before the first page is readable.

| Metric | Paper Reader 2.1.4 | Paid PDF editor |
|---|---:|---:|
| First window | 0.77 s | 6.36 s |
| Filename in window title | 0.77 s | 7.80 s |
| Peak RAM, main process | 70.2 MiB | 93.6 MiB |
| Peak RAM, including helpers | 92.0 MiB | 2,134.8 MiB |
| Total RAM at 10 s | 91.9 MiB | 2,134.1 MiB |
| Main process RAM at 25 s | 70.2 MiB | 89.4 MiB |
| Total RAM at 25 s | 92.0 MiB | 92.0 MiB |
| CPU time over 10 s, including helpers | 0.92 s | 11.05 s |
| CPU time over 25 s, including helpers | 3.28 s | 21.09 s |

## How to read the results

- **Launch.** In each round we used File Explorer’s **Open with** menu, first for the editor and then for Paper Reader. We opened the same 3.98 MiB PDF, kept each app’s usual layout and closed its window between launches. We started timing when we selected the app. We did not run chat, translation or OCR tasks.
- **First page.** Screen capture confirmed readable content by 1.04, 1.22 and 1.18 seconds for Paper Reader and by 9.44 seconds for the editor in round two. Two editor captures failed. Capture time includes recording overhead, so we report no first-page speed ratio.
- **RAM.** We sampled private working sets about every 51 ms. Total RAM sums the main app and its active helpers at the same instant. Paper Reader includes the tray and background helpers. The editor includes the update service and updater. Standalone model servers are excluded. Each peak is the highest simultaneous total in a run. The line chart uses the median of the nearest samples at 50 ms intervals.
- **CPU.** We added the user and kernel CPU time used during the stated interval across processes and cores. CPU seconds can exceed elapsed seconds. Very short processes may fall between samples.
- **Background activity.** An editor process from round two continued running after its window closed. It may have influenced later timings. We recorded its RAM separately in `prior_editor_excluded_mib` and excluded its RAM and CPU from the third launch.

## Data and a separate test

[Launch records](installed-trials.csv) · [Time series](installed-timeline.csv) · [Sample PDF test](synthetic.md)

In the CSV files, E identifies the editor and P identifies Paper Reader. Negative times mark the baseline just before selection. An empty page capture field means we could not confirm the time visually.

The [separate test with 4- and 80-page PDFs](synthetic.md) starts both readers as new processes and excludes update services. It uses a different comparison product. The two tests measure different scenarios.

</details>
