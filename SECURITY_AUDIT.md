# PVSim Vulnerability Check (2026-04-13)

## Scope
- Python GUI/runtime code (`pvsim.py`)
- Core simulator C++ sources (`src/*.cc`)
- Dependency declarations (`setup.py`)

## Checks Performed
- Pattern scan for potentially dangerous APIs in Python/C++.
- Manual review of all high-signal findings.
- Attempted dependency vulnerability scan with `pip-audit`.

## Findings

### 1) Unsafe dynamic evaluation in preferences parsing (fixed)
- **Location:** `pvsim.py` `Prefs._set_attr` and `Prefs.get`.
- **Issue:** Used `eval(...)` on persisted config values, allowing arbitrary code execution if config storage is tampered with.
- **Fix:** Replaced `eval(...)` with `ast.literal_eval(...)`.

### 2) Potential stack/heap overflow from unbounded copy of CLI argument (fixed)
- **Location:** `src/PVSimMain.cc`.
- **Issue:** `strcpy(gProjFullPathName, arg)` copied unbounded input into a fixed-size buffer (`max_nameLen`).
- **Fix:** Replaced with bounded `strncpy(...)` plus explicit NUL termination.
- **Hardening:** Added bound check while deriving `gProjName` to avoid writing beyond its fixed buffer.

### 3) Shell execution feature in project language (requires trust model)
- **Location:** `src/VLCompiler.cc` (`shell` command handling via `popen`).
- **Risk:** User/project-controlled commands can execute on host. This is likely intentional functionality.
- **Recommendation:** Document this as a trusted-project-only feature and consider adding an explicit safe-mode flag to disable shell directives by default.

## Dependency Scan Status
- `pip-audit` installation failed in this CI/container due environment proxy/network restrictions (403).
- A maintainer-provided local `pip-audit` run found 34 vulnerabilities across 11 packages in the local Python environment.
- Added `make security-audit` and `make security-upgrade` targets to make repeatable auditing/upgrading straightforward for maintainers.

## Maintainer Follow-up (from local `pip-audit` output)
- Note: these are environment/package-layer findings (not all are direct PVSim runtime dependencies).
- Recommended minimum versions:
  - certifi >= 2024.7.4
  - cryptography >= 46.0.6
  - fonttools >= 4.60.2
  - idna >= 3.7
  - jinja2 >= 3.1.6
  - pillow >= 12.1.1
  - pygments >= 2.20.0
  - requests >= 2.33.0
  - setuptools >= 78.1.1
  - ujson >= 5.12.0
  - urllib3 >= 2.6.3
