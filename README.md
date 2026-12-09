# OS Cheat Sheet

An offline, single-page study sheet for an operating systems course: interactive calculators
for the algorithms you get examined on, plus worked lecture notes with the slide figures.

Open `index.html` in a browser. No build step, no dependencies, no network — everything is in
the one file plus the `images/` folder.

## Calculators

| Tab | What it does |
| --- | --- |
| **CPU Scheduling** | FCFS, SJF with preemption (SRTF), EDF with preemption, Round Robin. Gantt chart, exam-style `Process ID / Start Time` answer row, per-process completion / turnaround / waiting / response with the arithmetic shown, and a comparison table. Supports a **context switch overhead** (default 0) and a **niceness → CPU share** calculator using Linux CFS weights. |
| **Page Replacement** | FIFO, OPT, LRU, MRU, Clock (second chance), LFU, MFU. Frame-by-frame grid in the exam's own layout, fault/hit counts, a **Belady's anomaly sweep** across frame counts, and an **Effective Access Time** calculator (demand paging, TLB, and the combined three-path tree). |
| **Disk Scheduling** | FCFS, SSTF, SCAN, C-SCAN, LOOK, C-LOOK, LIFO. Head-movement diagram, the `(a−b) + (c−d) + …` working, total head movement, and optional total seek time. |

Every algorithm is checked against the lecture slides' and textbook's own worked examples.

## Lecture notes

One tab per deck — Process Scheduling, More Scheduling, Memory Management, Paging, Virtual
Memory, Paging Policy, Storage, File Systems, Networking, Virtual Machines — each with the
important slide figures, the definitions, step-by-step methods for the mathy parts, and worked
problems.

## Definitions

A searchable glossary of every term across all ten decks, with a live filter box.

## Layout

```
index.html     the whole cheat sheet
images/<deck>/ slide figures referenced by the page
```

The lecture PDFs themselves are not committed (see `.gitignore`).
