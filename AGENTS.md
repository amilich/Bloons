# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

This is a static archive of a high-altitude balloon project ("SubOrbital Balloon") from 2014–2015. It has three directories:

- `Website/` — Static HTML/CSS/JS site (Bootstrap + jQuery). No build step.
- `Code/` — Python 2 scripts for Raspberry Pi sensor logging (require physical hardware) and a Java data-trimming utility (`Trim.java`).
- `Data/` — Collected flight data logs and path images.

### Running the website

The only runnable component in a standard dev environment is the static website:

```
python3 -m http.server 8080 --directory /workspace/Website
```

There are no package managers, no build tools, no linters, and no automated tests in this repository.

### Code directory caveats

- The Python scripts (`LogData.py`, `Test.py`) are Python 2 and require physical Raspberry Pi I2C sensors and `gpsd`. They cannot run on a standard dev machine.
- `Trim.java` compiles with `javac Trim.java` but has hardcoded paths (`/Users/Andrew/Downloads/...`) and won't produce meaningful output without the referenced data files at those paths.

### Development notes

- No linter is configured. No test framework exists.
- The website uses jQuery 1.11.1, Bootstrap 3, and several jQuery plugins (Isotope, FancyBox, Vegas). All assets are vendored locally; no CDN dependencies are required for core functionality.
