# IBA DAT Viewer

A single-file, browser-based tool to open **iba `.dat` measurement files** without ibaAnalyzer, preview the signals, and export them to **Excel (.xlsx)** or **CSV**.

No installation, no server, no internet connection needed. Open `index.html` in a modern browser and it runs. Your `.dat` files are read locally in the browser and are **never uploaded anywhere**.

> **Not affiliated with iba AG.** This is an independent tool. "iba", "ibaPDA" and "ibaAnalyzer" are trademarks of their respective owner.

## Features

- Open one or many `.dat` files at once; files are sorted by start time
- Searchable channel list with select all, clear and **saved presets** (stored in your browser)
- **Preview plot** with one panel per channel (up to 8 at a time)
  - Mouse wheel: zoom time
  - Shift + mouse wheel: zoom a channel's vertical axis
  - Drag: pan
  - Double-click: reset
  - **Autoscale X** and **Autoscale Y** buttons
- **Resampling** to 1 s, 10 s, 1 min, 5 min, 15 min or 1 hour using Average, Min, Max, First or Last
- Export to **Excel** (with a `Channels` summary sheet: count, min, max, mean, std) or **CSV**
- Merge all files into one sheet, or keep each file separate
- Works offline; no external libraries

## How to use

1. Open `index.html` in Chrome or Edge (double-click the file, or use the hosted page).
2. Sign in if the login page is shown.
3. Click **Choose Files** and select one or more `.dat` files.
4. Search and tick the channels you need.
5. Click **Preview plot** to check the trends.
6. Pick a sampling interval and method if you want fewer rows (for example, 1 minute average).
7. Choose merge or separate, choose Excel or CSV, and click **Export**.

## How it works

| Step | What happens |
|---|---|
| Read | The file's text header gives the start time, sampling interval and channel names |
| Decode | Each channel's scrambled data address is decoded, then its run-length-compressed chunks are expanded into full value lists |
| Align | Channels of different length are trimmed or padded with blanks to the most common length |
| Time | Time of sample *i* = start time + *i* × interval |
| Resample | Values are grouped into clock-aligned intervals and reduced (average, min, max, first, last) |
| Export | CSV is plain text; `.xlsx` is built directly (zip + XML) with real numbers and date-time cells |

## Privacy and security

- All processing happens in your browser. No data leaves your computer.
- **The login page is only a basic gate, not real security.** The check runs inside the page, so anyone who can open the file can read or bypass it. Do not rely on it to protect anything sensitive. If you need real access control, host the tool on an internal server with proper authentication.

## Known limitations

- The `.dat` reader is a JavaScript port of the reverse-engineered, open-source [iba_py](https://github.com/ZisIsNotZis/iba.py) decoder, **not** iba's official library. Some files (other format versions, compressed or text channels, mixed sampling rates) may not load or may load incompletely. Always compare a few values against ibaAnalyzer before relying on the output.
- Channel units and descriptions are not available and are not shown.
- Timestamps are written to whole seconds in the Excel and CSV exports. For recordings sampled faster than 1 s, several rows can show the same time.
- Excel is limited to 1,048,575 rows per sheet; use CSV, a longer sampling interval or separate files for larger data.
- Very large files use a lot of browser memory.
- Averaging an on/off (0/1) channel gives the fraction of time it was on; use Max or Last for status signals.

## Browser support

Current versions of Chrome and Edge. Firefox and Safari should work but are less tested.

## Credits and licence

- The file-reading logic is derived from [iba_py](https://github.com/ZisIsNotZis/iba.py) by ZisIsNotZis, licensed under **AGPL-3.0**.
- This project is therefore also released under the **GNU Affero General Public License v3.0**. See the `LICENSE` file in this repository.
- Built with the help of Claude (Anthropic).
