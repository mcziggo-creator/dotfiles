# Environment Context
> Machine: Windows 11, user `hanne`

## Folder Structure
```
C:\Users\hanne\Projects\
├── Python\     # Python/ML projects
├── Rstudio\    # R projects
└── C++\        # C++ projects
```

## Shell
- **PowerShell 7.6.0** (x64) — always use this, not Windows PowerShell 5.1
- Profile location: `C:\Users\hanne\Documents\PowerShell\Microsoft.PowerShell_profile.ps1`
- Profile auto-loads on startup:
  - mise (Python version management)
  - MSVC compiler (via VS Dev Shell)

---

## Tools

### mise — Global Version Manager
- **Version**: 2026.4.6
- **Config**: `C:\Users\hanne\.config\mise\config.toml`
- Manages Python versions globally and per-project
- Per-project override: add `.mise.toml` to project root

```toml
# .mise.toml example
[tools]
python = "3.11"
```

### Python
- **Version**: 3.12.13 (managed by mise)
- **Package manager**: uv 0.11.5

#### Starting a new Python project
```powershell
cd C:\Users\hanne\Projects\Python\my-project
uv init
uv add numpy pandas   # add packages
```

#### Picking up an existing project
```powershell
uv sync
```

#### Notes
- miniconda is installed at `C:\Users\hanne\miniconda3` but not on PATH
- Use conda manually if a package requires it (e.g. CUDA libraries)
- Never install ML packages globally

---

### R
- **Version**: R 4.5.3 (installed at `C:\Program Files\R\R-4.5.3`)
- **Package manager**: renv 1.2.0
- `Rscript` is on PATH; `R` conflicts with a PowerShell built-in alias — use `Rscript` in terminal
- IDE: RStudio

#### Starting a new R project
1. Open RStudio → File → New Project → New Directory
2. In the RStudio console:
```r
renv::init()          # set up isolated library
install.packages(...)  # install packages
renv::snapshot()       # write renv.lock
```

#### Picking up an existing project
```r
renv::restore()
```

#### Workspace-style projects (shared renv)
Some projects under `Rstudio\` are workspaces: one RStudio project containing multiple related analysis sub-folders, all sharing a single `renv` at the workspace root.

Layout:
```
Workspace\
  renv\
  renv.lock
  .Rprofile
  function_lib.R   # shared helpers
  SubProject1\
    data\
    output\
    SubProject1.R
  SubProject2\
    ...
```

Sub-folders are **not** separate RStudio projects (no `.Rproj` inside them). They source shared helpers from the workspace root and write all output to their own `output\` folder.

---

### C++
- **Compiler**: MSVC 19.44 (Visual Studio Build Tools 2022, v17.14.29)
- **Package manager**: vcpkg (at `C:\Users\hanne\vcpkg`)
- **Build system**: CMake (included with Build Tools)
- **IDE**: VS Code with CMake Tools and C/C++ extensions
- `VCPKG_ROOT` environment variable set to `C:\Users\hanne\vcpkg`

#### Starting a new C++ project
Create `vcpkg.json` in project root:
```json
{
  "name": "my-project",
  "version": "0.1.0",
  "dependencies": [
    "fmt",
    "nlohmann-json"
  ]
}
```

Create `CMakeLists.txt`:
```cmake
cmake_minimum_required(VERSION 3.20)
project(my-project)

find_package(fmt CONFIG REQUIRED)

add_executable(main main.cpp)
target_link_libraries(main fmt::fmt)
```

Build:
```powershell
cmake -B build -DCMAKE_TOOLCHAIN_FILE="$env:VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake"
cmake --build build
```

---

## Key File Locations
| Tool | Location |
|------|----------|
| PS7 profile | `C:\Users\hanne\Documents\PowerShell\Microsoft.PowerShell_profile.ps1` |
| mise config | `C:\Users\hanne\.config\mise\config.toml` |
| vcpkg | `C:\Users\hanne\vcpkg` |
| R | `C:\Program Files\R\R-4.5.3` |
| miniconda | `C:\Users\hanne\miniconda3` |
| VS Build Tools | `C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools` |
