# Kronidas and Warp, measured

Kronidas 0.2.0, as published, measured on January 1, 2027. Each number is the median of five rounds, taken in
turns. This is one Windows laptop, so expect other numbers on yours; [`tools/bench.ps1`](../tools/bench.ps1)
is there so you can check.

| | Kronidas 0.2.0 | Warp 2026.11.18 | |
|---|---:|---:|---|
| Memory, one tab | **95 MB** | 423 MB | 4.5 times less |
| Graphics memory, one tab | **74 MB** | 286 MB | 3.9 times less |
| Memory after 60 MB of output | **108 MB** | 457 MB | 4.2 times less |
| CPU while idle, of one core | **0.39 %** | 0.93 % | 2.4 times less |
| Window created | **146 ms** | 286 ms | 2.0 times sooner |
| Shell started | **121 ms** | 875 ms | 7.2 times sooner |
| Size on disk | **6.5 MB** | 400 MB | about 60 times less |
| Output, plain text | 56 MB/s | 54 MB/s | [varies a lot](#output-varies-a-lot) |
| Output, colored text | 59 MB/s | 55 MB/s | [varies a lot](#output-varies-a-lot) |
| CPU spent on that output | **0.7 s** | 2.0 s | 2.9 times less |

Kronidas is much lighter and starts sooner. It is not reliably faster at long output.

## Ten tabs with Claude Code

Somebody asked what ten tabs with Claude Code in each would take, so this was measured on the same day. It is
the memory of the terminal alone:

| | Kronidas 0.2.0 | Warp 2026.11.18 | |
|---|---:|---:|---|
| One tab, from the table above | **95 MB** | 423 MB | 4.5 times less |
| Ten tabs | **115 MB** | 562 MB | 4.9 times less |
| Ten tabs, after 30 MB of output in each | **130 MB** | 714 MB | 5.5 times less |

The rows of ten tabs are the mean of two runs, which were never more than 12 MB apart. Graphics memory was the
same with ten tabs as with one.

That leaves out Claude Code itself, which took about 85 MB in each tab in both terminals, so some 850 MB for
the ten. The ten PowerShells took 0.3 to 0.4 GB in Kronidas and 0.5 GB in Warp. All together that is around
1.3 GB and 2 GB.

- Claude Code 2.1.358 was open in every tab and had nothing to do. At work it may take more.
- The 30 MB of colored text went through each tab before Claude Code started, to stand in for a long day. It
  is not a day of use.
- Kronidas keeps 10,000 lines of history in each pane. How many Warp keeps was not checked. If it keeps more,
  that is part of the difference in the last row.
- The window had 1280 x 800 pixels, on the laptop screen at 150 %. In one of 2560 x 1500, Kronidas took 147 MB
  after the output, in a single run. Warp was not tried at that size.
- A game was open meanwhile, which would spoil a speed. These are amounts of memory, and with one tab and only
  its shell both terminals came within 10 MB of the first row.

## Output varies a lot

Every other number hardly moved from round to round. The speed of output in Kronidas did, and that of Warp
did not. These are all the rounds in MB/s, from slowest to fastest, with the same 124 columns of text:

| | Kronidas 0.2.0 | Warp 2026.11.18 |
|---|---|---|
| Plain, external screen at 100 % | 47.8, 52.8, **56.0**, 75.8, 90.6 | 53.5, 53.6, **53.7**, 53.9, 55.0 |
| Plain, laptop screen at 150 % | 28.1, 29.8, **31.4**, 32.3, 87.0 | 52.8, 53.6, **54.0**, 54.0, 54.3 |
| Colored, external screen at 100 % | 53.5, 55.1, **58.7**, 61.6, 72.8 | 52.0, 53.8, **54.7**, 54.7, 55.7 |
| Colored, laptop screen at 150 % | 29.2, 36.7, **63.2**, 69.8, 74.6 | 53.1, 53.6, **53.7**, 54.6, 55.2 |

So on the external screen both are about as fast, and on the laptop screen Kronidas was slower with plain
text in four rounds of five. The [next section](#why-it-varied) says why. This page used to say that Kronidas
0.1 was 1.6 times faster with plain text. That came from three rounds, too few for a number that moves this much.

## Why it varied

This was found on January 2, 2027, and the change is for the version after 0.2.0. The table at the top is still
about 0.2.0.

Kronidas reads and draws in one thread, and the console stops writing when the pipe between them is full. That
takes it less than 2 ms. A log of every turn of the loop showed two moments when nobody was reading:

- **Drawing.** Kronidas drew every 8 ms at most, counted from when it began to draw. In a slow round each frame
  waited for the screen, up to 13 ms, so the next one was due as soon as it ended. Kronidas then read one full
  pipe for each frame and spent 570 to 840 ms of a round of 630 to 900 ms waiting for the screen. In a fast
  round the frames did not wait, and some rounds went from one to the other halfway. What makes the screen
  take longer in some rounds was not found.
- **Sleeping.** When the pipe was empty it slept 4 ms, which kept even the fast rounds under about 90 MB/s.

Now, for 50 ms after a turn that read 64 KB or more, it draws every 16 ms at most and sleeps 1 ms. Either change
alone is not enough. These are the slowest and the fastest of five rounds of plain text, in MB/s, in a trial
that drew every 33 ms:

| | External screen | Laptop screen |
|---|---:|---:|
| Before | 32 to 46 | 32 to 86 |
| Sleeps less | 33 to 47 | 34 to 80 |
| Draws less often | 78 to 83 | 78 to 81 |
| Both | 175 to 196 | 174 to 190 |

And these are all the rounds of the change as it was left, in turns with the code of 0.2.0, from slowest to
fastest:

| | 0.2.0 | With the change |
|---|---|---|
| Plain, external screen at 100 % | 44.1, 70.1, 75.9, 83.5, 87.2, 91.2 | 179.5, 183.9, 189.9, 190.2, 190.5, 197.2 |
| Plain, laptop screen at 150 % | 27.2, 27.4, 28.4, 29.3, 29.6, 86.7 | 174.7, 184.5, 187.0, 187.7, 188.7, 189.7 |
| Colored, external screen at 100 % | 63.9, 66.1, 66.2, 69.8, 72.6, 72.9 | 99.1, 99.9, 99.9, 100.2, 100.2, 104.3 |
| Colored, laptop screen at 150 % | 48.0, 63.1, 66.8, 69.8, 72.1, 73.1 | 99.4, 100.1, 100.7, 100.8, 101.9, 102.1 |

CPU spent on the output went from 0.71 to 0.81 s down to 0.66 to 0.70 s. Idle CPU, in three more rounds on each
screen, was 0.42 to 0.44 % before and 0.43 to 0.44 % after. With the console that comes with Windows the speed
stayed at 19 MB/s, because there the console is what takes the time. Warp was not measured that day.

## Why output got faster in 0.1

This is from December 2026, before the first release. On December 26 Kronidas took in 17 MB/s and spent 3.5 seconds of CPU on it. Two things held it back, and
neither was enough alone. These are single runs in a smaller window, of 72 x 26 characters:

| Plain text | Console in Windows | Microsoft's newer console |
|---|---:|---:|
| Kronidas read 64 KB, then waited 4 ms | 17.5 MB/s | 18.5 MB/s |
| Kronidas reads up to 512 KB and does not wait while more comes | 27.4 MB/s | **92 MB/s** |

A console sits between a terminal and its shell. The one that comes with Windows, `conhost.exe`, did most
of the work. Kronidas now brings the newer one Microsoft publishes for terminals, `OpenConsole.exe`, as
Warp does. Without its two files Kronidas uses the one in Windows.

The version from before, measured again on December 28 in turns with the new one, gave 17.6 MB/s and 3.4
seconds, much as it had two days earlier. Between the two, memory went from 99 to 100 MB, and from 112 to
113 MB after the output. Idle CPU was 0.55 % and 0.61 %, with rounds of the new one from 0.53 to 0.63.

## What was compared

- Windows 11 (build 26300), Intel Core Ultra 9 275HX, 32 GB, plugged in, Balanced power plan.
- Kronidas 0.2.0, the Windows package of its release. Warp v0.2026.11.18.08.17.stable_01.
- One window of 1280 x 800 pixels with one tab running PowerShell 7.7.1, in front and focused, on an external
  screen of 3440 x 1440 at 100 %. The rounds on the laptop screen, 2560 x 1600 at 150 %, had a window of the
  same size at that scale, and only their output is used here.
- The fonts differ, so Kronidas showed 124 x 40 characters and Warp 124 x 44. Warp also showed a bar that
  asks to update it, which takes some of its rows.
- Kronidas had its usual settings. Warp was signed in, with AI features off, vertical tabs and a theme with a
  background picture. It started from a clean session, so it had no old tabs to bring back.
- A round began only when the computer was quiet, and counted only with the window in front, 124 columns and
  fewer than 2 of the 24 cores busy on average. Rounds taken while a game or a build was running were thrown
  away.

Warp does more than Kronidas, such as its AI features, its shared drive and its code editor. Part of the
difference is the cost of that.

## What each number means

- **Memory** is the private working set, the number Task Manager shows, about 12 seconds after starting. It adds
  up the terminal and its helpers, console hosts included. Shells are left out.
- **Graphics memory** is dedicated plus shared, as Windows counts it for those same processes.
- **CPU** is counted in processor cycles and given as time on one core at its base speed. Idle is ten
  seconds without touching anything.
- **Window created** is when the window exists, not when it is first drawn. **Shell started** is when the
  PowerShell process begins, not when its prompt is ready.
- **Size on disk** is the unpacked package of Kronidas and the folder where Warp is installed.
- **Output** is how fast a program could write 30 MB of each text. It includes the Windows console, and the
  terminal may still be drawing the last of it when the clock stops.

MB is 1,048,576 bytes, as in Task Manager.

Not measured: typing delay, scrolling smoothness, battery use, a whole day of work, and Linux.

## What changed in the method

Since the numbers of 0.1:

- Five rounds instead of three, and only on a quiet computer.
- The script sets the size of the window twice, because a window that opens on a screen of another scale
  shrinks when it is moved. Then it brings the window to the front.
- It used to type a path, and stopped on keyboards where the backslash needs a modifier. For the numbers of
  this page, a copy of it typed one word, the name of a script left for that time in a folder of `PATH`. Adding
  a folder to `PATH` only for the program does not reach Warp, which takes `PATH` from the registry.
- So that nobody has to do that, `tools/bench.ps1` now types `cd`, `cd kronidasbench` and `pwsh run.ps1`. The
  output comes from a second PowerShell inside the first one, and its start is not in the speed. This way was
  tried with Kronidas and not yet with Warp.

## Run it

Close the terminal first, and games, builds and anything else that keeps the computer busy. Then, in
PowerShell 7:

```powershell
tools/bench.ps1 kronidas.exe -Rounds 5
tools/bench.ps1 "C:\Program Files\Warp\warp.exe" -Rounds 5
```

The script opens the terminal, types three short lines into it and closes it, as many times as you say. It
keeps its files in `kronidasbench` in your home folder and deletes them at the end. Do not touch the computer
meanwhile, and leave out any round where `Focused` is not `True`. The terminal has to start with a single
PowerShell 7 tab. Warp brings back earlier tabs; `-Before` takes a script block that runs ahead of every round,
where you can put its session back to a clean one. Keep a copy of yours.
