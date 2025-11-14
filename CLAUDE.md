# CLAUDE.md - Fast-F1 Codebase Guide for AI Assistants

**Last Updated:** 2025-11-14
**Version:** 3.0.4
**Repository:** https://github.com/theOehrly/Fast-F1

## Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Structure](#codebase-structure)
3. [Core Architecture](#core-architecture)
4. [Development Setup](#development-setup)
5. [Testing Guidelines](#testing-guidelines)
6. [Code Conventions](#code-conventions)
7. [Documentation Standards](#documentation-standards)
8. [Common Workflows](#common-workflows)
9. [Key Implementation Patterns](#key-implementation-patterns)
10. [AI Assistant Guidelines](#ai-assistant-guidelines)

---

## Project Overview

**Fast-F1** is a Python library for accessing and analyzing Formula 1 timing data, telemetry, and related metadata.

### Key Features

- Access to F1 timing data, telemetry, session results from F1's live timing API (2018+)
- Historical F1 data support via Ergast API (pre-2018)
- All data exposed as extended Pandas DataFrames with F1-specific methods
- Automatic caching and rate limiting for API requests
- Integration with Matplotlib for visualization
- WebSocket client for live timing data recording

### Technical Requirements

- **Python:** 3.8 - 3.11 (actively tested)
- **Core Dependencies:** pandas, numpy, scipy, matplotlib, requests, requests-cache
- **Optional:** websockets (for live timing), seaborn, plotly (for examples)
- **Line Length:** 120 characters (flake8), moving to 79 for new code
- **Linter:** flake8

---

## Codebase Structure

```
Fast-F1/
├── fastf1/                      # Main package source
│   ├── __init__.py              # Public API exports (get_session, Cache, set_log_level)
│   ├── core.py                  # Core classes: Session, Laps, Lap, Telemetry (3,335 lines)
│   ├── events.py                # Event scheduling: EventSchedule, Event (1,090 lines)
│   ├── _api.py                  # Low-level F1 API interface (1,651 lines)
│   ├── api.py                   # Deprecated public API wrapper (34 lines)
│   ├── req.py                   # Caching and rate limiting system (656 lines)
│   ├── plotting.py              # Matplotlib helpers and team colors (463 lines)
│   ├── utils.py                 # Utility functions (227 lines)
│   ├── logger.py                # Logging management (162 lines)
│   ├── legacy.py                # Backward compatibility (273 lines)
│   ├── version.py               # Version string
│   │
│   ├── ergast/                  # Ergast API integration
│   │   ├── interface.py         # Main Ergast class (1,414 lines)
│   │   ├── structure.py         # Response parsing (576 lines)
│   │   ├── legacy.py            # Deprecated functions
│   │   └── sphinx.py            # Documentation extensions
│   │
│   ├── livetiming/              # Live timing WebSocket client
│   │   ├── __init__.py          # SignalRClient
│   │   ├── client.py            # WebSocket management
│   │   ├── data.py              # LiveTimingData loader
│   │   └── __main__.py          # CLI: python -m fastf1.livetiming save <file>
│   │
│   ├── signalr_aio/             # Async SignalR protocol implementation
│   │   ├── _connection.py
│   │   ├── transports/
│   │   ├── hubs/
│   │   └── events/
│   │
│   ├── internals/               # Internal utilities
│   │   └── pandas_extensions.py # Fast DataFrame creation (~10x speedup)
│   │
│   ├── testing/                 # Test fixtures and reference data
│   │   ├── reference_values.py
│   │   ├── reference_data/      # Cached API responses for offline testing
│   │   └── manual_test_all.py
│   │
│   └── tests/                   # Test suite
│       ├── test_api.py
│       ├── test_core.py
│       ├── test_events.py
│       ├── test_ergast.py
│       ├── test_laps.py
│       ├── test_telemetry.py
│       ├── test_cache.py
│       ├── test_plotting.py
│       └── mpl-baseline/        # Matplotlib baseline images
│
├── docs/                        # Sphinx documentation
│   ├── index.rst
│   ├── api.rst
│   ├── core.rst
│   ├── events.rst
│   ├── ergast.rst
│   ├── time_explanation.rst     # Critical: Time vs SessionTime vs Date
│   ├── howto_accurate_calculations.rst
│   ├── contributing/            # Contributing guides
│   │   ├── contributing.rst
│   │   ├── coding_guide.rst
│   │   ├── devenv_setup.rst
│   │   └── testing.rst
│   └── examples/                # Example documentation
│
├── examples/                    # Example scripts (rendered in docs)
├── scripts/                     # Development scripts
├── setup.py                     # Package setup (reads version from fastf1/version.py)
├── setup.cfg                    # Package configuration and dependencies
├── pytest.ini                   # Pytest configuration
├── conftest.py                  # Pytest fixtures and configuration
├── requirements-dev.txt         # Development dependencies
├── .pre-commit-config.yaml      # Pre-commit hooks (flake8)
└── .github/workflows/           # CI/CD pipelines
    ├── tests.yml                # Test on Python 3.8-3.11
    ├── docs.yml                 # Build documentation
    └── release.yml              # PyPI publishing
```

---

## Core Architecture

### Data Model Hierarchy

```
Session (Main entry point)
├── event: Event                 # Reference to race weekend
├── laps: Laps                   # All lap timing data (DataFrame)
│   └── [single row] → Lap       # Single lap (Series)
├── car_data: dict[driver → Telemetry]  # Car telemetry per driver
├── pos_data: dict[driver → Telemetry]  # Position data per driver
├── results: SessionResults      # Final session results (DataFrame)
│   └── [single row] → DriverResult     # Single driver result (Series)
├── weather_data: DataFrame      # Weather conditions
├── track_status: DataFrame      # Track flags (SC, VSC, Yellow, Red)
└── race_control_messages: DataFrame    # Steward messages

Event (pd.Series)
├── Metadata: RoundNumber, Country, Location, EventName, EventDate
├── Session names: Session1, Session2, Session3, Session4, Session5
└── Session dates: Session1Date, Session2Date, etc.

EventSchedule (pd.DataFrame)
└── Multiple Event rows (one per race weekend)

Telemetry (pd.DataFrame)
├── Metadata: session, driver
├── Time columns: Time, SessionTime, Date
├── Channels: Speed, RPM, Throttle, Brake, DRS, nGear, X, Y, Z, Distance
└── Methods: add_distance(), add_driver_ahead(), get_interval()

Laps (pd.DataFrame)
├── Metadata: session
├── 25+ columns: Time, Driver, LapTime, LapNumber, Stint, Sector1/2/3Time, etc.
└── Methods: pick_driver(), pick_fastest(), pick_quicklaps(), etc.
```

### Data Flow

```
User: fastf1.get_session(year, round, session_name)
        ↓
events.py: Create Event → Create Session object
        ↓
User: session.load(laps=True, telemetry=True, weather=True, messages=True)
        ↓
core.py Session.load() orchestrates:
        ├─ _load_drivers_results() → Ergast API → SessionResults
        ├─ _load_laps_data() → timing_data() → Laps
        ├─ _load_telemetry() → car_data() + position_data() → Telemetry
        ├─ _load_weather_data() → weather_data() → DataFrame
        └─ _load_race_control_messages() → race_control_messages() → DataFrame
        ↓
Post-processing:
        ├─ _fix_missing_laps_retired_on_track()
        ├─ _set_laps_deleted_from_rcm()
        └─ _calculate_quali_like_session_results()
        ↓
Data ready for analysis
```

### Caching & Rate Limiting

All API requests flow through the `Cache` system (fastf1/req.py):

1. **Check local cache** (pickle or requests_cache)
2. **Apply rate limiting:**
   - Soft: Minimum delay between requests (sleep if too fast)
   - Hard: Maximum requests per interval (raise RateLimitExceededError)
3. **Make HTTP request** via requests library
4. **Store in cache**
5. **Return parsed data**

**Key Methods:**
- `Cache.enable_cache(path)` - Enable caching (default behavior)
- `Cache.clear_cache()` - Clear all cached data
- `Cache.offline_mode()` - Work entirely offline (no network requests)
- `Cache.ci_mode(True)` - CI testing mode (only request uncached data)

### Time Synchronization

Three different time representations:
- **Date**: Absolute UTC timestamp (datetime)
- **SessionTime**: Relative to session start (timedelta, from API)
- **Time**: Relative to first sample in dataset (timedelta, recalculated on slicing)

**Anchors:**
- `Session._t0_date` - Conversion anchor point
- `Session._session_start_time` - Official session start

**Critical:** See `docs/time_explanation.rst` for detailed explanation.

### Pandas Extension Pattern

All data classes extend pandas objects to preserve native pandas operations while adding F1-specific methods:

```python
class Telemetry(pd.DataFrame):
    _metadata = ['session', 'driver']  # Preserved during slicing

    @property
    def _constructor(self):
        return Telemetry  # Controls type of sliced results

class Laps(pd.DataFrame):
    _metadata = ['session']

    @property
    def _constructor(self):
        return Laps

    @property
    def _constructor_sliced(self):
        return Lap  # Single-row selection returns Lap, not Laps
```

---

## Development Setup

### Initial Setup

```bash
# Clone repository
git clone https://github.com/theOehrly/Fast-F1.git
cd Fast-F1

# Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # Linux/macOS
# or: venv\Scripts\activate.bat  # Windows

# Install in editable mode
python -m pip install -e .

# Install development dependencies
python -m pip install -r requirements-dev.txt

# [Optional] Install pre-commit hooks
pip install pre-commit
pre-commit install
```

### Branch Strategy

- **Main branch:** `master` (not `main`)
- **Feature branches:** Create from `master`, never work directly in `master`
- **Naming:** Use descriptive names (e.g., `feature/add-sprint-support`, `fix/lap-deletion-bug`)

### Pre-commit Hooks

Configured in `.pre-commit-config.yaml`:
- flake8 linting
- Custom flake8 line length check (moving to 79 characters for new code)

Run manually:
```bash
pre-commit run --all-files
```

---

## Testing Guidelines

### Test Configuration

**pytest.ini:**
```ini
[pytest]
minversion = 6.0
testpaths = fastf1 docs examples scripts
python_files = test_*.py
addopts = --doctest-glob="*.rst" --xdoctest --mpl --mpl-baseline-path=fastf1/tests/mpl-baseline
```

**conftest.py fixtures:**
- `reference_laps_data` - 2020 Italian GP Race (cached, used across tests)
- `fastf1_setup` (autouse) - Enables cache, CI mode, debug mode for all tests

### Test Markers

| Marker | Purpose | Flag |
|--------|---------|------|
| `@pytest.mark.f1telapi` | Requires F1 API connection | Skip with `--no-f1-tel-api` |
| `@pytest.mark.ergastapi` | Requires Ergast API | Run with `--ergast-api` |
| `@pytest.mark.prjdoc` | Project structure/docs tests | Run with `--prj-doc` |
| `@pytest.mark.slow` | Very slow tests (30+ min) | Run with `--slow` |

### Running Tests

```bash
# Run all tests (default: skips ergastapi, slow, prjdoc)
pytest -ra

# Run with F1 API access (uses cache, doesn't hammer API)
pytest -ra

# Skip F1 API tests
pytest -ra --no-f1-tel-api

# Run only project structure tests
pytest -ra --prj-doc

# Run slow tests (discouraged, makes hundreds of API requests)
pytest -ra --slow

# Run with coverage
pytest --cov=fastf1 --cov-report=html
```

### Test Organization

```
fastf1/tests/
├── test_api.py              # _api.py functions
├── test_cache.py            # Caching/rate limiting
├── test_core.py             # Session, Laps, Lap classes
├── test_events.py           # Event scheduling
├── test_ergast.py           # Ergast interface
├── test_laps.py             # Laps methods
├── test_telemetry.py        # Telemetry operations
├── test_plotting.py         # Plotting functions
├── test_input_data_handling.py  # Edge cases
└── mpl-baseline/            # Visual regression baselines
```

### Writing Tests

**Pattern 1: Using reference data fixture**
```python
@pytest.mark.f1telapi
def test_laps_get_car_data(reference_laps_data):
    session, laps = reference_laps_data
    # Test uses cached 2020 Italian GP Race data
    fastest = laps.pick_fastest()
    telemetry = fastest.get_telemetry()
    assert 'Speed' in telemetry.columns
```

**Pattern 2: Constructor/type tests (no API)**
```python
def test_constructor():
    laps = fastf1.core.Laps({'LapNumber': (1, 2, 3)})
    assert isinstance(laps, fastf1.core.Laps)
    assert isinstance(laps.iloc[0], fastf1.core.Lap)
```

**Pattern 3: Mock-based tests**
```python
def test_cache_used(tmpdir):
    import requests_mock
    with requests_mock.Mocker() as m:
        m.get('https://api.example.com/data', json={'result': 'ok'})
        # Test with mocked HTTP
```

### CI/CD Testing

GitHub Actions runs on every push/PR:
- **tests.yml:** Python 3.8, 3.9, 3.10, 3.11 on Ubuntu
- **Flake8 linting:** Standard (120 char) + diff check (79 char for new code)
- **Documentation build:** Sphinx with nitpick mode
- **README render test:** Validates PyPI rendering

---

## Code Conventions

### Naming Conventions

| Item | Format | Example |
|------|--------|---------|
| Module files | lowercase_underscore | `core.py`, `_api.py`, `events.py` |
| Classes | PascalCase | `Session`, `Laps`, `Telemetry` |
| Functions/methods | snake_case | `get_session()`, `pick_fastest()` |
| Private methods | `_leading_underscore` | `_load_laps_data()` |
| Internal modules | `_leading_underscore` | `_api.py` (becoming private) |
| Driver code | 3-letter uppercase | `'HAM'`, `'VER'`, `'BOT'` |
| Driver number | String (not int) | `'44'`, `'33'`, `'1'` |
| Team name | Official title case | `'Mercedes'`, `'Red Bull'`, `'Ferrari'` |
| Session abbreviation | Uppercase | `'FP1'`, `'FP2'`, `'Q'`, `'S'`, `'R'` |
| Tyre compound | Uppercase | `'SOFT'`, `'MEDIUM'`, `'HARD'`, `'WET'` |
| Time columns | `*Time` suffix | `LapTime`, `Sector1Time`, `PitInTime` |
| SessionTime columns | `*SessionTime` suffix | `Sector1SessionTime`, `LapStartTime` |

### Import Organization

```python
# Standard library
import os
import logging
from typing import Optional, List, Dict, Union

# Third-party
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

# FastF1 internal
from fastf1 import events
from fastf1.core import Session, Laps
from fastf1.logger import soft_exceptions
```

**Public API (user-facing):**
```python
import fastf1
fastf1.get_session()
fastf1.Cache.enable_cache()
fastf1.set_log_level('INFO')
```

### Type Annotations

- Use Python 3.8+ typing: `Optional[T]`, `Union[T1, T2]`, `List[T]`, `Dict[K, V]`
- Annotate public function parameters and return types
- Use pandas type stubs where available: `pd.DataFrame`, `pd.Series`

Example:
```python
def get_session(
    year: Union[int, str],
    gp: Union[int, str],
    identifier: Optional[str] = None,
    *,
    force_ergast: bool = False
) -> Session:
    """Load a session."""
    ...
```

### Error Handling

**Two philosophies:**

1. **User code:** Hard errors (raise exceptions immediately)
   ```python
   if not self.laps:
       raise DataNotLoadedError("Laps data not loaded. Call session.load() first.")
   ```

2. **Data loading code:** Soft errors (catch, log, continue)
   ```python
   @soft_exceptions("timing data", "Failed to load timing data", _logger)
   def _load_laps_data(self):
       # If this fails, log error and continue
       # Controlled by LoggingManager.debug flag
   ```

**Custom Exceptions:**
```python
class DataNotLoadedError(Exception): ...
class NoLapDataError(Exception): ...
class InvalidSessionError(Exception): ...
class RateLimitExceededError(Exception): ...
```

### Code Style

- **Linter:** flake8
- **Line length:** 120 characters (legacy), moving to 79 for new code
- **Docstrings:** NumPy style
- **Format:** Use modern Python 3.8+ syntax (walrus operator `:=`, f-strings)
- **Comments:** Explain "why", not "what" (code should be self-documenting)

**flake8 config (setup.cfg):**
```ini
[flake8]
max-line-length = 120
extend-ignore = W503
extend-select = W504
exclude = fastf1/signalr_aio
```

### Deprecation Pattern

When deprecating functionality:
```python
import warnings

def old_function():
    warnings.warn(
        "old_function is deprecated and will be removed in version X.Y. "
        "Use new_function instead.",
        FutureWarning,
        stacklevel=2
    )
    # Keep implementation for backward compatibility
```

---

## Documentation Standards

### Docstring Format

Use **NumPy style** docstrings:

```python
def pick_fastest(self, only_qualifying_laps: bool = True) -> 'Lap':
    """Return the lap with the fastest lap time.

    This method identifies the lap with the minimum lap time from
    the Laps object. Deleted laps are excluded by default.

    Parameters
    ----------
    only_qualifying_laps : bool, default True
        Only consider laps that meet qualifying criteria (accuracy,
        no pit stops, not deleted).

    Returns
    -------
    Lap
        The fastest lap as a Lap object (pd.Series subclass).

    Raises
    ------
    ValueError
        If no valid laps are found.

    Examples
    --------
    >>> session = fastf1.get_session(2023, 1, 'Q')
    >>> session.load()
    >>> fastest = session.laps.pick_fastest()
    >>> print(fastest['LapTime'])

    See Also
    --------
    pick_quicklaps : Get all laps within a time delta of the fastest lap.
    """
    ...
```

**Sections:**
- One-line summary (imperative mood: "Return", not "Returns")
- Extended description (optional)
- `Parameters` - All parameters with types and descriptions
- `Returns` - Return type and description
- `Raises` - Exceptions that may be raised
- `Examples` - Usage examples (doctest format)
- `See Also` - Related functions/methods

### Documentation Structure

```
docs/
├── index.rst                # Landing page
├── api.rst                  # API reference index
├── core.rst                 # Core module API
├── events.rst               # Events module API
├── ergast.rst               # Ergast integration
├── plotting.rst             # Plotting API
├── time_explanation.rst     # Time concepts (critical!)
├── howto_accurate_calculations.rst  # Best practices
├── contributing/
│   ├── contributing.rst
│   ├── coding_guide.rst
│   ├── devenv_setup.rst
│   └── testing.rst
└── examples/                # Example gallery
```

### Building Documentation

```bash
# Install documentation dependencies
pip install -r requirements-dev.txt

# Build documentation
cd docs
make html

# View documentation
open _build/html/index.html  # macOS
xdg-open _build/html/index.html  # Linux
start _build\html\index.html  # Windows
```

**Sphinx runs in nitpick mode** - all warnings are treated as errors.

### Writing Examples

Examples should be:
- **Simple:** Focus on one concept
- **Self-contained:** Include all necessary imports
- **Commented:** Explain key steps
- **Tested:** Use doctest format where possible

Example:
```python
"""
Example: Plotting fastest lap telemetry
========================================

This example shows how to plot telemetry data for the fastest lap.
"""
import fastf1
import matplotlib.pyplot as plt

# Load session data
session = fastf1.get_session(2023, 'Bahrain', 'Q')
session.load()

# Get fastest lap
fastest = session.laps.pick_fastest()
telemetry = fastest.get_telemetry()

# Plot speed vs distance
fig, ax = plt.subplots()
ax.plot(telemetry['Distance'], telemetry['Speed'])
ax.set_xlabel('Distance (m)')
ax.set_ylabel('Speed (km/h)')
ax.set_title('Fastest Lap - Speed Trace')
plt.show()
```

---

## Common Workflows

### Loading and Analyzing Session Data

```python
import fastf1
from fastf1 import plotting

# Enable cache (always recommended)
fastf1.Cache.enable_cache('cache/')

# Load session
session = fastf1.get_session(2023, 'Monaco', 'Race')
session.load()

# Access session data
laps = session.laps
results = session.results
weather = session.weather_data

# Filter laps
driver_laps = laps.pick_driver('HAM')
fastest = driver_laps.pick_fastest()
quick_laps = driver_laps.pick_quicklaps()

# Get telemetry
telemetry = fastest.get_telemetry()
car_data = fastest.get_car_data()
pos_data = fastest.get_pos_data()
weather = fastest.get_weather_data()

# Plotting
plotting.setup_mpl()
team_color = plotting.team_color('Mercedes')
```

### Comparing Two Drivers

```python
import fastf1
import matplotlib.pyplot as plt

session = fastf1.get_session(2023, 1, 'Q')
session.load()

# Get fastest laps
ver_lap = session.laps.pick_driver('VER').pick_fastest()
ham_lap = session.laps.pick_driver('HAM').pick_fastest()

# Get telemetry
ver_tel = ver_lap.get_telemetry()
ham_tel = ham_lap.get_telemetry()

# Add distance for alignment
ver_tel = ver_tel.add_distance()
ham_tel = ham_tel.add_distance()

# Plot comparison
fig, ax = plt.subplots()
ax.plot(ver_tel['Distance'], ver_tel['Speed'], label='VER')
ax.plot(ham_tel['Distance'], ham_tel['Speed'], label='HAM')
ax.legend()
plt.show()
```

### Working with Event Schedules

```python
import fastf1

# Get full season schedule
schedule = fastf1.get_event_schedule(2023)
print(schedule[['EventName', 'EventDate', 'EventFormat']])

# Get specific event
event = fastf1.get_event(2023, 'Monaco')
print(event['Session1'])  # 'Practice 1'
print(event['Session1Date'])  # datetime

# Get all sessions for an event
for i in range(1, 6):
    session_name = event[f'Session{i}']
    if pd.notna(session_name):
        print(f"{session_name}: {event[f'Session{i}Date']}")
```

### Debugging Data Loading

```python
import fastf1
from fastf1.logger import LoggingManager

# Enable debug mode (raise exceptions instead of logging)
LoggingManager.debug = True

# Set log level to DEBUG
fastf1.set_log_level('DEBUG')

# Enable cache
fastf1.Cache.enable_cache('cache/')

# Load session
session = fastf1.get_session(2023, 1, 'Q')
session.load()
# With debug mode, any data loading issues will raise exceptions
```

### Offline Development

```python
import fastf1

# Enable cache and offline mode
fastf1.Cache.enable_cache('cache/')
fastf1.Cache.offline_mode(enabled=True)

# Now all requests will only use cached data
# No network requests will be made
session = fastf1.get_session(2023, 1, 'Q')
session.load()  # Only succeeds if data is cached
```

---

## Key Implementation Patterns

### Pandas Extension Classes

When extending pandas DataFrames/Series:

```python
class CustomDataFrame(pd.DataFrame):
    # Metadata to preserve during slicing
    _metadata = ['session', 'custom_attr']

    @property
    def _constructor(self):
        """Controls type returned by DataFrame operations."""
        return CustomDataFrame

    @property
    def _constructor_sliced(self):
        """Controls type returned for single-row selection."""
        return CustomSeries  # Returns Series subclass, not DataFrame

class CustomSeries(pd.Series):
    _metadata = ['session', 'custom_attr']

    @property
    def _constructor(self):
        return CustomSeries

    @property
    def _constructor_expanddim(self):
        """Controls type when expanding to DataFrame."""
        return CustomDataFrame
```

### Soft Exception Handling

For data loading code that should continue on errors:

```python
from fastf1.logger import soft_exceptions

@soft_exceptions(
    description="timing data",
    message="Failed to load timing data",
    logger=_logger
)
def _load_timing_data(self):
    # If this fails:
    # - Exception is logged
    # - Execution continues
    # - Unless LoggingManager.debug = True (then raises)
    ...
```

### API Request Caching

All API functions should use the cache wrapper:

```python
from fastf1.req import Cache

@Cache.api_request_wrapper
def get_data(api_path: str, **params):
    """Fetch data from API with automatic caching and rate limiting."""
    url = f"https://api.example.com/{api_path}"
    response = requests.get(url, params=params)
    response.raise_for_status()
    return response.json()
```

### Fast DataFrame Creation

For performance-critical DataFrame creation:

```python
from fastf1.internals.pandas_extensions import create_df_fast

# ~10x faster than pd.DataFrame(data)
# Bypasses pandas validation
df = create_df_fast(
    data_dict,
    columns=['Col1', 'Col2', 'Col3'],
    dtypes={'Col1': 'int64', 'Col2': 'float64', 'Col3': 'object'}
)
# Falls back to standard DataFrame creation on error
```

### Time Synchronization

When working with time data:

```python
class Session:
    def __init__(self):
        self._t0_date = None  # Anchor for Date ↔ Time conversion
        self._session_start_time = None  # Official session start

    def _to_timedelta(self, timestamp):
        """Convert SessionTime to Time (relative to _t0_date)."""
        if isinstance(timestamp, str):
            return pd.to_timedelta(timestamp)
        return timestamp
```

---

## AI Assistant Guidelines

### When Working on Fast-F1

1. **Always enable caching in tests:**
   ```python
   fastf1.Cache.enable_cache('test_cache/')
   ```

2. **Use reference data when possible:**
   - Avoid making live API requests during development
   - Use `reference_laps_data` fixture in tests
   - Tests should be fast and repeatable

3. **Respect the pandas extension pattern:**
   - Don't break DataFrame/Series subclassing
   - Always set `_metadata` and `_constructor` properties
   - Test that slicing returns correct types

4. **Understand time representations:**
   - Read `docs/time_explanation.rst` before working with time
   - Date, SessionTime, and Time are different concepts
   - Use appropriate column based on use case

5. **Follow soft exception pattern for data loading:**
   - Use `@soft_exceptions` decorator
   - Don't let one data source failure break entire load
   - Log errors, don't raise (unless in debug mode)

6. **Maintain backward compatibility:**
   - Don't break existing public APIs
   - Use deprecation warnings before removing features
   - Keep legacy functions working (with warnings)

7. **Write comprehensive docstrings:**
   - NumPy style
   - Include examples
   - Cross-reference related functions

8. **Add tests for new features:**
   - Unit tests for individual functions
   - Integration tests with `reference_laps_data`
   - Visual regression tests for plotting (use `@pytest.mark.mpl_image_compare`)

9. **Update documentation:**
   - Add RST file for new modules
   - Update API reference
   - Add examples to gallery if applicable

10. **Run full test suite before PR:**
    ```bash
    flake8 fastf1 examples scripts
    pytest -ra
    cd docs && make html
    ```

### Common Pitfalls to Avoid

1. **Don't use integer driver numbers:**
   - Use strings: `'44'`, not `44`
   - Driver numbers are stored as strings throughout

2. **Don't hammer the API:**
   - Always use caching
   - Respect rate limits
   - Use `Cache.ci_mode(True)` in tests

3. **Don't assume data completeness:**
   - Not all sessions have all data types
   - Check for `None` before accessing data
   - Handle missing data gracefully

4. **Don't ignore the signalr_aio package:**
   - It's a minimal implementation
   - Don't apply linting to it (excluded in setup.cfg)

5. **Don't mix time representations:**
   - Be explicit about Date vs SessionTime vs Time
   - Convert appropriately when comparing

6. **Don't modify pandas behavior unexpectedly:**
   - Users expect standard pandas operations to work
   - Only add custom methods, don't override pandas methods

### Quick Reference Commands

```bash
# Setup
git clone https://github.com/theOehrly/Fast-F1.git
cd Fast-F1
python -m pip install -e .
python -m pip install -r requirements-dev.txt

# Testing
pytest -ra                          # Run all tests
pytest -ra --no-f1-tel-api         # Skip API tests
pytest -ra fastf1/tests/test_core.py  # Run specific test file
pytest -ra -k "test_lap"           # Run tests matching pattern

# Linting
flake8 fastf1 examples scripts

# Documentation
cd docs && make html

# Pre-commit
pre-commit run --all-files

# Run example
python examples/example_name.py
```

### Key Files to Read

1. **fastf1/core.py** - Understand Session, Laps, Telemetry classes
2. **fastf1/events.py** - Understand Event and EventSchedule
3. **fastf1/_api.py** - Understand low-level API interface
4. **fastf1/req.py** - Understand caching and rate limiting
5. **docs/time_explanation.rst** - Understand time representations
6. **docs/howto_accurate_calculations.rst** - Best practices
7. **conftest.py** - Understand test fixtures and configuration

### Useful Resources

- **Documentation:** https://docs.fastf1.dev
- **GitHub:** https://github.com/theOehrly/Fast-F1
- **Issues:** https://github.com/theOehrly/Fast-F1/issues
- **Discussions:** https://github.com/theOehrly/Fast-F1/discussions
- **Ergast API:** http://ergast.com/mrd/
- **F1 Live Timing:** https://livetiming.formula1.com (API base URL)

---

## Version History

- **3.0.4** (Current) - 2025-11-14
  - Added RIC in plotting.py (#418)
  - Fixed typos in documentation (#402)
  - Fixed incorrect references in docs, enabled Sphinx nitpick mode
  - Improved laps-picking functions (#376)

---

## Acknowledgments

**Author:** Oehrly (https://github.com/theOehrly)
**License:** MIT
**Status:** Actively maintained, community contributions welcome

**Note:** FastF1 is an unofficial project and is not associated with Formula 1 companies. F1, FORMULA ONE, FORMULA 1, FIA FORMULA ONE WORLD CHAMPIONSHIP, GRAND PRIX and related marks are trade marks of Formula One Licensing B.V.

---

*This CLAUDE.md file is maintained for AI assistants working with the Fast-F1 codebase. For user-facing documentation, see https://docs.fastf1.dev*
