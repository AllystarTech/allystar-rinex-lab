# GNSS RINEX Analyzer (Navigation)

A zero-build, in-browser analyzer for RINEX v3/v4 navigation files. Loads a `.nav/.rnx` file locally and visualizes per-satellite parameters and system time offsets (STO). No data leaves your browser.

## Features
- RINEX 3/4 parsing (EPH; partial STO support per RINEX 4)
- Parameter charts per satellite and message type
- System Time Offsets (STO) summary by constellation
- HTML report export

## Usage
- Open `rinex_nav_analyzer.html` in a modern browser
- Select a RINEX navigation file (`.nav`, `.rnx`, `.rnxnav`, `.txt`, `.dat`, `.gz`)
- Choose a PRN and message type; select parameters; Plot

## Development
This is a single-file app. No build required.

## License
This project is licensed under the GNU General Public License v3.0 (GPL-3.0). See `LICENSE`.

SPDX-License-Identifier: GPL-3.0-only

## Third-Party
- Chart.js 4.4.1 vendored as `vendor/chart.umd.min.js` (MIT). License in `vendor/CHARTJS_LICENSE.txt`. See also `THIRD_PARTY_NOTICES.md`.
