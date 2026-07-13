# Changelog

All notable changes to the AmiBroker ODBCA AFL Plug-in are documented here.

## [1.8.0] - 2026-07-13

### Fixed

- **Runtime timestamp alignment bug in `GetArrayHelper()` (Functions.cpp)**

  The AFL functions `odbcGetArray()` and `odbcGetArraySQL()` incorrectly applied
  `DAILY_MASK` (EOD markers: Hour=31, Minute=63) to SQL timestamps occurring at
  exactly midnight (00:00:00) on intraday charts. This produced a 64-bit timestamp
  value vastly larger than any intraday timestamp in AmiBroker's DateTime array,
  causing the alignment loop to skip all remaining bars and fill them with the
  previous bar's value.

  **Root cause:** `GetArrayHelper()` unconditionally set `DAILY_MASK` for midnight
  timestamps without checking whether the current chart was daily or intraday.
  Compare `GetQuotesEx()` in Plugin.cpp which correctly guarded this with
  `nPeriodicity == 24*60*60`.

  **Fix:** Detect whether AmiBroker's DateTime array uses daily format by checking
  if the first bar has EOD markers (Hour=31, Minute=63). Only apply DAILY_MASK
  when the chart is daily. For intraday charts, midnight timestamps now use the
  standard format (Hour=0, Minute=0, Second=0), matching AmiBroker's internal
  representation.

  Verified that the sequence `2026-05-28 23:45`, `2026-05-29 00:00`,
  `2026-05-29 00:15` now remains consecutive and correctly aligned.

### Changed

- **Build system upgraded from Visual C++ 6 / VS2005 to Visual Studio 2022**

  New project files created:
  - `ODBCA.sln` (VS2022 solution format v17)
  - `ODBCA.vcxproj` (MSBuild project format)
  - `ODBCA.vcxproj.filters` (source organization)

  Build configurations: Debug/Release x Win32/x64. All four configurations
  build successfully with zero compiler errors.

- **Precompiled header modernized (StdAfx.h)**

  Removed `#include <vc60defines.h>` which was a VC6 compatibility header not
  available in VS2022. All functionality it provided is natively supported by
  modern MSVC.

- **ADK headers relocated to `Include/` subfolder**

  `Plugin.h` and `Plugin_Legacy.h` (AmiBroker Development Kit v2.1a, dated
  2024-08-18) are placed in `Include/` to separate the read-only ADK from
  project source. The include path is configured in the project file.

### Retained

- ANSI / MBCS character set (no Unicode migration)
- Original MFC architecture and coding style
- All exported AFL functions and their signatures
- Data plugin interface (GetQuotes/GetQuotesEx)
- Binary compatibility with existing AmiBroker installations
- Registry-based configuration storage (TJP key)
- All original source files preserved with minimal modification

## [1.7.0] - 2006-07-21

- Last modification date of original source code by Tomasz Janeczko.
- Original project targeted Visual C++ 6 with VS2005 upgrade.
