# Running Chikaterasu on Windows (native GROMACS + Git Bash)

Chikaterasu is a bash script, but it runs unchanged on Windows under
**Git Bash** (installed with Git for Windows). No WSL needed.

Tested with: GROMACS 2026.3, CUDA 13.4, Visual Studio 2026 (MSVC 19.51),
Windows 11, RTX 30-series GPU (CUDA arch 86). A 1UBQ test run reached
about 260 ns/day.

## 1. Requirements

- Git for Windows (provides `bash`, `sed`, `awk`, `seq`)
- GROMACS for Windows, either self-built (below) or a prebuilt binary
- For GPU runs: NVIDIA driver + CUDA Toolkit

## 2. Building GROMACS natively (Visual Studio generator)

```powershell
cmake `
  -S C:\path\to\gromacs `
  -B C:\path\to\gromacs-build `
  -G "Visual Studio 18 2026" -A x64 `
  -DGMX_GPU=CUDA `
  -DCMAKE_CUDA_ARCHITECTURES=86 `
  -DGMX_FFT_LIBRARY=fftpack `
  -DGMX_BUILD_TESTS=OFF `
  -DCMAKE_INSTALL_PREFIX="C:\path\to\install"

cmake --build C:\path\to\gromacs-build --config Release --parallel 8
cmake --build C:\path\to\gromacs-build --config Release --target install
```

Notes:

- **FFTW:** `-DGMX_BUILD_OWN_FFTW=ON` does not work with Visual Studio
  generators. Use `fftpack` (built in), MKL (`-DGMX_FFT_LIBRARY=mkl`),
  or a self-built FFTW. With a GPU, the CPU FFT matters little.
- **Always use `--config Release`.** Visual Studio defaults to Debug,
  which is very slow for MD.
- Set `CMAKE_CUDA_ARCHITECTURES` to your GPU (86 = RTX 30xx, 89 = RTX 40xx).

### Known issue in 2026.3-dev: `genion.cpp` fails with new MSVC (19.5x)

Error: `C3615 constexpr function ... _Calc_bits cannot result in a constant expression`.

Cause: the new STL's `std::shuffle` needs `min()` of the random engine to be
`constexpr`, but `src/gromacs/random/threefry.h` has an old MSVC 2015
workaround that makes it non-constexpr. Fix: replace the `#if !defined(_MSC_VER)`
block around `min()` with

```cpp
static constexpr result_type min() { return std::numeric_limits<result_type>::min(); }
```

Check first whether your GROMACS version already contains this fix.
It is fixed in a recent 2027 version.

## 3. PATH setup

Add to your **user** PATH:

- `<install>\bin` (contains `gmx.exe`)
- the CUDA `bin` folder (contains `cudart64_*.dll`, `cufft64_*.dll`)

Symptom of a missing CUDA DLL: `gmx.exe` exits silently with no output.
Open a **new** terminal afterwards and check:

```
gmx --version
```

It should show `GPU support: CUDA` and the installed data prefix.

## 4. Running the script

```bash
cd /x/github/chikaterasu     # drive X: appears as /x/
./chikaterasu.sh 1           # debug level 1: pdb2gmx only
./chikaterasu.sh             # full run
```

From PowerShell, open Git Bash in the current folder with:

```powershell
& "C:\Program Files\Git\git-bash.exe" --cd="$PWD"
```

## 5. Gotchas

- **Line endings:** keep LF. The repo's `.gitattributes` enforces this for
  `*.sh`, `*.mdp` and `*.conf`. CRLF causes `$'\r': command not found`.
- **Interactive prompts** (`-chainsep interactive`, `read -p`) work in a real
  Git Bash window.
- **GUI** not yet tested for windows.
- Check the log for the GPU being used (nonbonded task on the GPU).