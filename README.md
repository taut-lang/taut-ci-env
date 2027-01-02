# `taut-ci-env` — Prebuilt Cross-OS CI Environments for `taut-lang`

100% Pure-Taut-governed (`0` Python files) prebuilt CI environments across **all 3 OSes**:
- **Linux (`linux/amd64` + `linux/arm64`)**: Multi-arch Ubuntu 24.04 GHCR container images (`ghcr.io/taut-lang/taut-ci-env:2026.12-taut0.9.0-next.4-kova1.6.0-lean4.36.0`) built strictly on Ubuntu runners (`build-images.yml`, zero macOS waste).
- **macOS ARM64 (`aarch64-apple-darwin`) & Slim Windows (`x86_64-pc-windows-msvc` + `aarch64-pc-windows-msvc`)**: Relocatable SHA-256-verified GitHub Release bundles (`v2026.12-taut0.9.0-next.4-kova1.6.0-lean4.36.0` + rolling `latest`), built ONLY on `v*` tags, weekly Monday 06:00 UTC schedule, or manual `workflow_dispatch` (`build-desktop-bundles.yml` — **never** on `pull_request` or routine `push: main`). Windows bundles package a **slim, flat zero-bloat toolset** (`tautc.exe`, `taut.exe`, `kova.exe`, `z3.exe`, `taut-lean.exe`, `lint_style.exe` + runtime `lib/kova.dll` and production `std/` — zero docs, static `.lib`, `.pdb`, headers, or duplicate binaries) so downstream Windows CI unpacks once in ~5–10s.
- **Reusable Windows Defender Exclusion Action (`actions/windows-defender-exclude`)**: Fail-safe, cross-platform composite helper that excludes `RUNNER_TEMP`, `RUNNER_TOOL_CACHE`, `GITHUB_WORKSPACE`, `LOCALAPPDATA`, `C:\t`, and `C:\taut-ci-z3` from Windows Defender real-time scanning (`Add-MpPreference -ExclusionPath ... -ErrorAction SilentlyContinue`, non-fatal on non-admin runners, zero-cost no-op on Linux/macOS).

Together with `taut-lang/taut-kit/.github/actions/setup-taut-kova`, `taut-lang/*` workflows drop environment setup from 3–5 minutes to `< 2s` (Linux container) / `< 10s` (macOS & Windows bundles) and stay well under the `<= 10m` CI target.

## What Is Baked Into `taut-ci-env`

All versions and SHA-256 checksums are pinned in [`versions.json`](versions.json) and continuously audited against [`docker/Dockerfile.ubuntu`](docker/Dockerfile.ubuntu), [`.github/workflows/build-images.yml`](.github/workflows/build-images.yml), and [`.github/workflows/build-desktop-bundles.yml`](.github/workflows/build-desktop-bundles.yml) by the Pure-Taut validator (`tools/ci_env/main.taut`):

| Component | Version / Pin | Linux GHCR (`/opt/taut-ci-env`) | macOS ARM64 (`.tar.gz`) | Slim Windows x64 & ARM64 (`.zip`) |
|---|---|---|---|---|
| `taut` (`+ tautc`, `std/`) | `v0.9.0-next.4` (SHA-256 verified) | `bin/taut`, `bin/tautc`, `share/taut/std` | `bin/taut`, `bin/tautc`, `share/taut/std` | `bin/taut.exe`, `bin/tautc.exe`, production `share/taut/std` (0 `*_test.taut`/docs) |
| Pre-warmed `std` cache | Pre-warmed at build time (`std_meta` / `.tautpkg`) | `share/taut/{std_meta,tautpkg}` | `share/taut/{std_meta,tautpkg}` | `share/taut/{std_meta,tautpkg}` |
| `kova` + shared lib | `v1.6.0` (SHA-256 verified) | `bin/kova`, `lib/libkova.so` | `bin/kova`, `lib/libkova.dylib` | `bin/kova.exe`, `lib/kova.dll` (0 `.lib`/headers) |
| `taut-lean` | `nightly` @ `947dc70b459f` | `bin/taut-lean` (SHA-256 verified) | `bin/taut-lean` (SHA-256 verified) | `bin/taut-lean.exe` (pinned SHA + embedded `.tolean`, 0 `.pdb`) |
| `lint_style` (`taut-kit`) | `0.9.0-next.4` @ `3c1a12164f5a` (`--backend kova --opt O2`) | `bin/lint_style` | `bin/lint_style` | `bin/lint_style.exe` (0 `.pdb`) |
| SMT Solvers (`z3`) | `5.5.0` (desktop SHA-256 verified) | `/usr/bin/z3`, `cvc5` | `bin/z3` (`5.5.0`, standalone) | `bin/z3.exe` (`5.5.0` + runtime DLLs only, 0 `.pdb`/`.lib`) |
| Lean 4 (`elan`) | `leanprover/lean4:v4.36.0` | `elan/bin/{lean,lake}` | Optional via `install-lean: 'true'` | N/A |
| Compilers, Linkers & QEMU | Ubuntu 24.04 apt | `clang`, `llvm`, `lld`, `gcc`, `g++`, `qemu-system-*`, `qemu-user`, `libbz2-dev`, `zlib1g-dev`, `python3-dev`, `zstd` | Apple Xcode CLI / runner | VS2022 LLVM / MSVC runner |

## Usage in GitHub Actions (All 3 OSes via `setup-taut-kova`)

### 1. Linux (`ubuntu-24.04` & `ubuntu-24.04-arm`) — Auto-Detected Container Fast-Path (`< 2s`, 0 Downloads)

Set `container.image` to the multi-arch GHCR tag (or immutable `@sha256:...` digest). `setup-taut-kova` auto-detects `/opt/taut-ci-env/bin/taut` with zero network calls and exports all tool paths, `lint-style-bin`, `taut_cache_key`, and `used-ci-env: container`:

```yaml
jobs:
  linux-ci:
    runs-on: ubuntu-24.04 # or ubuntu-24.04-arm (same multi-arch image!)
    container:
      image: ghcr.io/taut-lang/taut-ci-env:2026.12-taut0.9.0-next.4-kova1.6.0-lean4.36.0
      # For hermetic pinning, use: ghcr.io/taut-lang/taut-ci-env@sha256:<digest>
    steps:
      - uses: actions/checkout@v4

      - name: Wire pre-baked taut-ci-env container (<2s, 0 network)
        id: tc
        uses: taut-lang/taut-kit/.github/actions/setup-taut-kova@<taut-kit-sha>
        with:
          require-libkova: 'true'
          install-taut-lean: 'true'

      - name: Restore Taut incremental verification & object cache
        id: taut_cache
        uses: actions/cache/restore@v4
        with:
          path: ${{ runner.temp }}/taut-cache
          key: taut-cache-v1-${{ runner.os }}-${{ runner.arch }}-${{ steps.tc.outputs.taut_cache_key }}-${{ hashFiles('taut.toml', 'taut.lock') }}-${{ github.sha }}
          restore-keys: |
            taut-cache-v1-${{ runner.os }}-${{ runner.arch }}-${{ steps.tc.outputs.taut_cache_key }}-${{ hashFiles('taut.toml', 'taut.lock') }}-
            taut-cache-v1-${{ runner.os }}-${{ runner.arch }}-${{ steps.tc.outputs.taut_cache_key }}-

      - name: Verify, Lint & Build
        run: |
          taut check .
          "${{ steps.tc.outputs.lint-style-bin }}" --strict --deny-warnings --max-file-loc 1450 --dag-config arch_dag.txt .
          taut build cmd/app/main.taut --backend kova --opt O2 -o build/app
```

### 2. macOS ARM64 (`macos-latest`) & Slim Windows (`windows-2025` / `windows-11-arm`) — Defender Exclusion + 1-Shot Desktop Prebuilt Bundle (`ci-env-tag`)

Place `taut-lang/taut-ci-env/actions/windows-defender-exclude@<ref>` as Step 1 (before `actions/checkout@v4`) on Windows jobs or multi-OS matrix jobs (zero-cost no-op on Linux/macOS), then pass `ci-env-tag` (either rolling `'latest'` or pinned `'v2026.12-taut0.9.0-next.4-kova1.6.0-lean4.36.0'`) to `setup-taut-kova`. It downloads the single SHA-256-verified slim archive from `taut-lang/taut-ci-env` Releases (cached across runs via `actions/cache`), wires `taut`, `tautc`, `kova`, `libkova`/`kova.dll`, `taut-lean`, `lint_style`, `z3`, and pre-warmed `std_meta`, and falls back cleanly to per-tool installation if `ci-env-fallback: 'true'` (default):

```yaml
jobs:
  desktop-ci:
    strategy:
      matrix:
        os: [macos-latest, windows-2025, windows-11-arm]
    runs-on: ${{ matrix.os }}
    steps:
      - name: Exclude CI Paths from Windows Defender (no-op on macOS/Linux)
        uses: taut-lang/taut-ci-env/actions/windows-defender-exclude@main
        with:
          extra-paths: C:\tc,C:\b

      - uses: actions/checkout@v4

      - name: Setup Taut + Kova + Z3 + lint_style (1-shot prebuilt desktop bundle)
        id: tc
        uses: taut-lang/taut-kit/.github/actions/setup-taut-kova@<taut-kit-sha>
        with:
          ci-env-tag: 'v2026.12-taut0.9.0-next.4-kova1.6.0-lean4.36.0' # or 'latest'
          require-libkova: 'true'
          install-taut-lean: 'true'

      - name: Verify, Lint & Test
        run: |
          echo "used-ci-env=${{ steps.tc.outputs.used-ci-env }}"
          taut check .
          "${{ steps.tc.outputs.lint-style-bin }}" --strict --deny-warnings --max-file-loc 1450 --dag-config arch_dag.txt .
          taut test tests/ --backend kova
```

## Release Bundle Assets

Each desktop release tag (e.g. `v2026.12-taut0.9.0-next.4-kova1.6.0-lean4.36.0` and rolling `latest`) publishes:
- `taut-ci-env-<tag>-aarch64-apple-darwin.tar.gz`
- `taut-ci-env-<tag>-x86_64-pc-windows-msvc.zip` (slim flat zero-bloat toolset)
- `taut-ci-env-<tag>-aarch64-pc-windows-msvc.zip` (slim flat zero-bloat toolset)
- `SHA256SUMS.txt`
- `bundle-manifest.json`

## Local Pure-Taut Validation Gates

Zero Python is used anywhere in this repository. Validate `versions.json`, Dockerfile/workflow sync (including the zero-PR-waste policy on `build-desktop-bundles.yml`), and PUBLIC firewall compliance with Pure Taut:

```bash
taut fmt --check tools
taut check tools/ci_env/main.taut
taut test --backend kova tools/ci_env
taut build --backend kova --opt O2 tools/ci_env/main.taut -o build/ci_env_check && ./build/ci_env_check --root .
lint_style --strict --deny-warnings --max-file-loc 1450 --dag-config arch_dag.txt .
```
