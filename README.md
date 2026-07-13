# AmiBroker ODBCA AFL Plugin

> **ODBC/SQL Universal AFL Plugin for AmiBroker** — Query ODBC databases directly from AFL formulas.

Based on the original AmiBroker ODBCA plugin (c) Tomasz Janeczko, amibroker.com.
Modernized for **Visual Studio 2022**, **x64**, with a **critical runtime bug fix** for midnight timestamp alignment on intraday charts.

[![Build](https://img.shields.io/badge/Build-Passing-brightgreen)]()
[![Platform](https://img.shields.io/badge/Platform-x64%20%7C%20Win32-blue)]()
[![VS2022](https://img.shields.io/badge/VS-2022-purple)]()
[![License](https://img.shields.io/badge/License-AmiBroker%20ADK-orange)]()

---

## Quick Start

### Prerequisites

| Requirement | Version |
|-------------|---------|
| **Visual Studio** | 2022 Community (or Pro/Enterprise) |
| **Workload** | Desktop development with C++ |
| **Components** | MSVC v143, Windows 10/11 SDK, C++ MFC (x64 & x86) |
| **AmiBroker** | 5.30+ (64-bit recommended) |

### Build

```cmd
# Open solution
devenv ODBCA.sln

# Or build from command line (x64 Release)
MSBuild ODBCA.sln /p:Configuration=Release /p:Platform=x64
```

**Output:** `bin\Release\x64\ODBCA.dll`

### Install

```cmd
# Copy to 64-bit AmiBroker plugins folder
copy bin\Release\x64\ODBCA.dll "C:\Program Files\AmiBroker64\Plugins\ODBCA.dll"
```

> ⚠ **Critical:** The DLL **must be named `ODBCA.dll`** (not `ODBC.dll`) to register as an **AFL plugin**. The filename determines plugin type:
> - `ODBCA.dll` → AFL plugin (exposes `odbcGetArray`, etc.)
> - `ODBC.dll` → Data plugin (different interface)

### Restart AmiBroker

Close and reopen AmiBroker. Verify in **File → Database Settings → Configure** — the ODBC configuration dialog should appear.

---

## AFL Function Reference

| Function | Returns | Description |
|----------|---------|-------------|
| `odbcOpenDatabase( connStr )` | `bool` | Opens ODBC connection for AFL queries |
| `odbcSetFieldNames( symField, dateField )` | `bool` | Sets column names for symbol & datetime |
| `odbcGetArray( table, symbol, field )` | `array` | Query: `SELECT field, dateField FROM table WHERE symField='symbol' ORDER BY dateField ASC` |
| `odbcGetArraySQL( "SQL" )` | `array` | Custom SQL (must return: value, datetime) |
| `odbcGetValue( table, symbol, field )` | `float/string` | Single value from latest row |
| `odbcGetValueSQL( "SQL" )` | `float/string` | Single value via custom SQL |
| `odbcExecuteSQL( "SQL" )` | `bool` | Execute arbitrary SQL (DDL/DML) |
| `odbcGetLastError()` | `string` | Last ODBC error message |
| `odbcDisplayErrors( bool )` | `bool` | Enable/disable error popups |

### Example Usage

```afl
// 1. Open connection (once per session, typically in initialization)
odbcOpenDatabase("DRIVER={ODBC Driver 17 for SQL Server};SERVER=localhost;DATABASE=MarketData;UID=user;PWD=pass;");

// 2. Set field names to match your SQL table columns
odbcSetFieldNames("Symbol", "DateTime");

// 3a. Get array from table (handles midnight correctly!)
Close = odbcGetArray("IntradayBars", "AAPL", "Close");
Volume = odbcGetArray("IntradayBars", "AAPL", "Volume");

// 3b. Or use custom SQL for complex queries
// SQL MUST return: value_column, datetime_column (in that order)
OI = odbcGetArraySQL("SELECT OpenInterest, DateTime FROM FuturesBars WHERE Symbol='ES' ORDER BY DateTime ASC");

// 4. Plot
Plot(Close, "Close", colorGreen);
Plot(Volume, "Volume", colorBlue, styleHistogram | styleOwnScale);
```

---

## The Midnight Bug — Fixed in Unofficial v1.8.0

### The Problem

On **intraday charts**, SQL timestamps at exactly **00:00:00 (midnight)** caused:
- First midnight value repeated the previous bar's value
- All subsequent bars shifted by one position
- Complete alignment failure from midnight onward

```text
SQL Data:           AmiBroker Bars (Before Fix):
2026-05-28 23:45 → 100.50     23:45 → 100.50  ✓
2026-05-29 00:00 → 100.55     00:00 → 100.50  ✗ (repeats previous!)
2026-05-29 00:15 → 100.60     00:15 → 100.55  ✗ (shifted)
...                              ...          ✗ (all wrong)
```

### Root Cause

In `GetArrayHelper()` (`Functions.cpp`), the code **unconditionally** converted midnight timestamps to `DAILY_MASK` (AmiBroker's end-of-day sentinel: `Hour=31, Minute=63`):

```cpp
// BUGGY: No check for chart type!
if (hour == 0 && minute == 0 && second == 0) {
    datevalue.Date = DAILY_MASK;  // Sets Hour=31, Minute=63
}
```

This worked for **daily charts** (where AmiBroker also uses `DAILY_MASK`), but **broke intraday charts** where midnight is a normal bar with `Hour=0, Minute=0`. The `DAILY_MASK` value is numerically massive compared to intraday timestamps, so the alignment loop skipped all remaining bars.

### The Fix (Unofficial v1.8.0)

**Detect chart type at runtime** by inspecting AmiBroker's `DateTime` array:

```cpp
// Robust detection: sample multiple bars across the array
BOOL bDailyChart = FALSE;
if (nSize > 0 && datearray != NULL) {
    int eodCount = 0, validCount = 0;
    int sampleCount = min(10, nSize);
    
    for (int i = 0; i < sampleCount; i++) {
        int idx = (nSize > 1) ? (i * (nSize - 1) / (sampleCount - 1)) : 0;
        AmiDate barDate = datearray[idx];
        
        if (barDate.Date != 0) {           // Valid bar?
            validCount++;
            if (barDate.PackDate.Hour == DATE_EOD_HOURS &&   // Hour=31
                barDate.PackDate.Minute == DATE_EOD_MINUTES) // Minute=63
            {
                eodCount++;
            }
        }
    }
    
    // Daily chart if ALL valid bars have EOD markers
    if (validCount > 0 && eodCount == validCount)
        bDailyChart = TRUE;
}

// Only use DAILY_MASK on daily charts
if (bDailyChart && hour == 0 && minute == 0 && second == 0) {
    datevalue.Date = DAILY_MASK;
} else {
    // Normal intraday timestamp (including midnight = 00:00:00)
    datevalue.PackDate.Hour = hour;
    datevalue.PackDate.Minute = minute;
    datevalue.PackDate.Second = second;
}
```

### Result

```text
SQL Data:           AmiBroker Bars (After Fix):
2026-05-28 23:45 → 100.50     23:45 → 100.50  ✓
2026-05-29 00:00 → 100.55     00:00 → 100.55  ✓ (midnight works!)
2026-05-29 00:15 → 100.60     00:15 → 100.60  ✓
...                              ...          ✓
```

**Daily charts still work correctly** — they continue to use `DAILY_MASK` for all bars.

---

## Building from Source

### Project Structure

```
ODBCA/
├── ODBCA.sln                 # VS2022 Solution
├── ODBCA.vcxproj             # VS2022 Project (4 configs: Debug/Release x Win32/x64)
├── ODBCA.vcxproj.filters     # Source organization
├── Include/                  # AmiBroker ADK (read-only)
│   ├── Plugin.h              # ADK v2.1a (2024-08-18)
│   └── Plugin_Legacy.h       # Legacy format conversions
├── *.cpp, *.h                # Plugin source
├── res/ODBC.rc2              # Resources
├── README.md                 # This file
└── CHANGELOG.md              # Version history
```

### Configurations

| Config | Platform | Output | Use Case |
|--------|----------|--------|----------|
| Release | x64 | `bin\Release\x64\ODBCA.dll` | **Production (recommended)** |
| Release | Win32 | `bin\Release\Win32\ODBCA.dll` | 32-bit AmiBroker |
| Debug | x64 | `bin\Debug\x64\ODBCA.dll` | Development |
| Debug | Win32 | `bin\Debug\Win32\ODBCA.dll` | Development |

### Key Settings (preserved from original)

- **Character Set:** Multi-Byte (MBCS) — *not Unicode*
- **MFC:** Dynamic Link (Shared DLL)
- **Runtime:** Multi-threaded DLL (`/MD` / `/MDd`)
- **Precompiled Headers:** `stdafx.h` via `StdAfx.cpp`
- **Exports:** `__declspec(dllexport)` via `PLUGINAPI` macro

---

## Installation Details

### AmiBroker Plugin Detection

AmiBroker scans `Plugins\` folder at startup for DLLs exporting `GetPluginInfo()`. The ODBCA plugin registers as:

| DLL Name | Plugin Type | Plugin ID |
|----------|-------------|-----------|
| `ODBCA.dll` | AFL (`PLUGIN_TYPE_AFL`) | `ODBS` |
| `ODBC.dll` | Data (`PLUGIN_TYPE_DATA`) | `ODBS` |

### Configuration Storage

Settings stored in Windows Registry under `HKEY_CURRENT_USER\Software\TJP\Broker\ODBC\`:
- DSN connection string
- Table/field name mappings
- Custom SQL queries
- Auto-refresh interval

Access via **File → Database Settings → Configure** (ODBCA plugin).

---

## Testing the Midnight Fix

```afl
// Test script: verify midnight alignment
odbcOpenDatabase("your_connection_string");
odbcSetFieldNames("Symbol", "DateTime");

// Query that includes midnight bars
result = odbcGetArraySQL("
    SELECT Value, DateTime 
    FROM TestData 
    WHERE Symbol='MIDNIGHT_TEST' 
      AND DateTime >= '2026-05-28 23:30' 
      AND DateTime <= '2026-05-29 00:30'
    ORDER BY DateTime ASC
");

Plot(result, "Midnight Test", colorRed);

// Expected: consecutive bars at 23:45, 00:00, 00:15 with distinct values
// Before fix: 00:00 repeated 23:45 value, 00:15 got 00:00 value, etc.
```

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "ODBC driver returned exception" | Verify DSN in ODBC Data Source Administrator (`odbcad32.exe`). Test connection there first. |
| Plugin not in AmiBroker | Ensure DLL is named `ODBCA.dll` in `Plugins\` folder. Restart AmiBroker. |
| "Unsupported, old AmiBroker version" | Requires AmiBroker 5.30+ (SiteInterface size check). |
| Midnight still misaligned | 1. Rebuild x64 Release<br>2. Copy `bin\Release\x64\ODBCA.dll` → `Plugins\`<br>3. **Fully restart AmiBroker** (not just reload formula) |
| Build errors | Install "Desktop development with C++" workload + MFC components in VS Installer |

---

## License

Original code copyright (C) **Tomasz Janeczko**, amibroker.com. All rights reserved.

You may use this code in your own projects provided that:
1. You are a registered user of AmiBroker
2. The software you write using it is for **personal, non-commercial use only**

For commercial use, obtain a separate license from **amibroker.com**.

---

## Changelog

### Unofficial v1.8.0 (2026-07-13)
- **FIXED:** Critical midnight timestamp alignment bug on intraday charts (`GetArrayHelper`)
- **MODERNIZED:** VS2022 project (x64/Win32, MFC, MBCS)
- **REMOVED:** `vc60defines.h` dependency
- **ADDED:** Robust daily/intraday chart detection (samples 10 bars)
- **BUILD:** All 4 configurations compile cleanly

### v1.7.0 (2017-06-02)
- Last original release by Tomasz Janeczko

---

## Contributing

This is a maintenance fork of the official AmiBroker ODBCA plugin.  
For bugs or improvements:
1. Verify against original ADK behavior
2. Preserve MBCS, MFC, binary compatibility
3. Minimal, targeted changes only

---

## References

- [AmiBroker Development Kit (ADK)](https://gitlab.com/amibroker/adk)
- [Plugin.h / Plugin_Legacy.h](Include/) — Read-only ADK headers