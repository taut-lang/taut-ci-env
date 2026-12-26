# `taut-ci-env` — Prebuilt Multi-Arch CI Environments for `taut-lang`

100% Pure-Taut-governed (`0` Python files) prebuilt Ubuntu 24.04 multi-arch (`linux/amd64` + `linux/arm64`) CI container images so `taut-lang/*` workflows drop environment setup from 3–5 minutes to `< 15s` and stay strictly under the `<= 10m` CI target.

## What Is Baked Into `/opt/taut-ci-env/`

All versions and SHA-256 checksums are pinned in [`versions.json`](versions.json) and continuously audited against [`docker/Dockerfile.ubuntu`](docker/Dockerfile.ubuntu) and [`.github/workflows/build-images.yml`](.github/workflows/build-images.yml) by the Pure-Taut validator (`tools/ci_env/main.taut`):

| Component | Version / Pin | Install Location |
|---|---|---|
| Base OS | `ubuntu:24.04` (`linux/amd64`, `linux/arm64`) | `/` |
| `taut` (`+ tautc`, `std/`) | `v0.8.0` (SHA-256 verified) | `/opt/taut-ci-env/bin/taut`, `/opt/taut-ci-env/share/taut/std` |
| Pre-warmed `std_meta` | Pre-warmed during image build | `/opt/taut-ci-env/share/taut/std_meta` |
| `kova` + `libkova.so` | `v1.4.0` (SHA-256 verified) | `/opt/taut-ci-env/bin/kova`, `/opt/taut-ci-env/lib/libkova.so` |
| `taut-lean` | `nightly` @ `32a0cbb5f23f` (SHA-256 verified) | `/opt/taut-ci-env/bin/taut-lean` |
| `lint_style` (`taut-kit`) | `0.7.0` @ `22521fc6dc84` (`--backend kova --opt O2`) | `/opt/taut-ci-env/bin/lint_style` |
| Lean 4 (`elan`) | `leanprover/lean4:v4.36.0` | `/opt/taut-ci-env/elan/bin/{lean,lake}` |
| SMT Solvers | `z3`, `cvc5` (where available on arch) | `/usr/bin/` |
| Compilers & Linkers | `clang`, `llvm`, `lld`, `gcc`, `g++` | `/usr/bin/` |
| Emulators & Dev Libs | `qemu-system-{aarch64,riscv64,x86}`, `qemu-user`, `libbz2-dev`, `zlib1g-dev`, `python3-dev`, `zstd` | `/usr/bin/`, `/usr/lib/` |

## Usage in GitHub Actions (Linux `amd64` & `arm64`)

Use the tagged image (or pin an immutable `@sha256:...` digest from the `image-manifest` workflow artifact) directly as a job `container:` and pair it with `actions/cache/restore@v4` + early `actions/cache/save@v4` checkpoints keyed on `/opt/taut-ci-env/share/taut/taut_cache_key`:

```yaml
jobs:
  verify-and-test:
    runs-on: ubuntu-24.04 # or ubuntu-24.04-arm (same multi-arch image!)
    container:
      image: ghcr.io/taut-lang/taut-ci-env:2026.12-taut0.8.0-kova1.4.0-lean4.36.0
      # For hermetic pinning, use: ghcr.io/taut-lang/taut-ci-env@sha256:<digest>
    env:
      TAUT_CACHE_DIR: /tmp/taut-cache
    steps:
      - uses: actions/checkout@v4

      - name: Read baked toolchain cache key
        id: tc
        run: echo "key=$(cat /opt/taut-ci-env/share/taut/taut_cache_key)" >> "$GITHUB_OUTPUT"

      - name: Restore Taut incremental verification & object cache
        id: taut_cache
        uses: actions/cache/restore@v4
        with:
          path: /tmp/taut-cache
          key: taut-cache-v1-${{ runner.os }}-${{ runner.arch }}-${{ steps.tc.outputs.key }}-${{ hashFiles('taut.toml', 'taut.lock') }}-${{ github.sha }}
          restore-keys: |
            taut-cache-v1-${{ runner.os }}-${{ runner.arch }}-${{ steps.tc.outputs.key }}-${{ hashFiles('taut.toml', 'taut.lock') }}-
            taut-cache-v1-${{ runner.os }}-${{ runner.arch }}-${{ steps.tc.outputs.key }}-

      - name: Build & verify
        run: |
          taut check .
          taut build cmd/app/main.taut --backend kova --opt O2 -o build/app

      - name: Early cache checkpoint (preserve warmed TAUT_CACHE_DIR even if downstream tests fail)
        if: steps.taut_cache.outputs.cache-hit != 'true'
        uses: actions/cache/save@v4
        continue-on-error: true
        with:
          path: /tmp/taut-cache
          key: taut-cache-v1-${{ runner.os }}-${{ runner.arch }}-${{ steps.tc.outputs.key }}-${{ hashFiles('taut.toml', 'taut.lock') }}-${{ github.sha }}
```

## Local Pure-Taut Validation Gates

Zero Python is used anywhere in this repository. Validate `versions.json`, Dockerfile/workflow sync, and PUBLIC firewall compliance with Pure Taut:

```bash
taut fmt --check tools
taut check tools/ci_env/main.taut
taut test --backend kova tools/ci_env/ci_env_test.taut
taut build --backend kova --opt O2 tools/ci_env/main.taut -o build/ci_env_check && ./build/ci_env_check --root .
lint_style --strict --deny-warnings --max-file-loc 1450 --dag-config arch_dag.txt .
```
