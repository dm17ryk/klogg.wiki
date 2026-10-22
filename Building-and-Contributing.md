# Building and Contributing

Build the repository when you need an unreleased change, want to contribute, or need a controlled diagnostic build. For normal installation, use [release packages](https://github.com/dm17ryk/klogg/wiki/Installation).

## Start with the repository instructions

Read the current [AGENTS.md](https://github.com/dm17ryk/klogg/blob/master/AGENTS.md), [BUILD.md](https://github.com/dm17ryk/klogg/blob/master/BUILD.md), and [CONTRIBUTING.md](https://github.com/dm17ryk/klogg/blob/master/CONTRIBUTING.md) before changing code. Keep configure/build output under `build_root`; do not configure CMake in the repository root.

The source requires C++17 and preserves Qt5/Qt6 compatibility paths. Actual CI kits and deployment targets are platform-specific. The inspected Windows workflow selects Qt 6.12.0, while other jobs can retain a different kit. The [CI workflow](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/.github/workflows/ci-build.yml) and the build's selected kit are more precise than an older README example naming a single Qt version.

## Windows helper workflow

Use a clean Visual Studio 2022 developer environment with the appropriate MSVC tools. Select an installed Qt kit matching the target architecture. The helper checks `CILOGG_QT_DIR`, then `QTDIR`; set one explicitly instead of assuming a machine-specific installation path.

In PowerShell, from the repository root:

```powershell
# Replace this example with your installed, matching MSVC Qt kit.
$env:CILOGG_QT_DIR = 'C:\Qt\6.12.0\msvc2022_64'
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\codex\build-windows.ps1 -Config RelWithDebInfo
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\codex\run-tests.ps1 -Config RelWithDebInfo
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\codex\run-cilogg-debug.ps1 -Config RelWithDebInfo
```

The path above is illustrative. Check the script parameters in your checkout if you need another generator, workspace, or configuration. Keep Qt runtime DLLs and plugins aligned with the kit used to compile the executable.

## Manual CMake flow

An illustrative non-Windows configure/build/test sequence is:

```bash
mkdir -p build_root
cd build_root
cmake -DCMAKE_BUILD_TYPE=RelWithDebInfo ..
cmake --build .
ctest --build-config RelWithDebInfo --verbose
```

Install the platform's compiler, CMake, Qt development components, and other dependencies listed in BUILD.md first. Multi-configuration generators require an explicit build configuration. Windows output normally resides under `build_root/output/<Config>`.

The actual test switch is `KLOGG_BUILD_TESTS`. Use `-DKLOGG_BUILD_TESTS=OFF` only when you intentionally do not build tests. A successful configure is not a passing build or test run.

## Regex backends

Build options include `KLOGG_USE_HYPERSCAN` and `KLOGG_USE_VECTORSCAN`; only one accelerated backend is selected at a time. With both disabled, the Qt regex path remains. Platform defaults differ by architecture. Backend choice is a compatibility/performance decision, so preserve the project's intended fallback behavior when contributing.

Other options are described in BUILD.md, including documentation, diagnostic, allocator, generic-CPU, and link-time-optimization settings. Do not mix artifacts from different cached Qt kits in one build directory.

## Validate a change

Add meaningful regression coverage in the appropriate unit/UI/integration suite. Run focused tests and the relevant required broader checks. A test runner selecting zero cases or an old binary is not evidence for the change. Inspect UI behavior when the change affects menus, selection, preview, or workflows.

The repository also requires code-impact/change-scope checks for product symbols where the indexed tools are available. Report unavailable tooling honestly rather than claiming it passed. Documentation-only changes need link/example checks rather than an unrelated full product build.

## Submit a contribution

Keep changes focused and use the repository's commit message conventions. Open an issue for major changes. Explain the user-visible problem, the resulting behavior, and the validation performed. Include relevant screenshots for UI changes, with synthetic/sanitized content.

For a public API or workflow change, update the CLI/Python/MCP documentation and the wiki page that users will follow. Keep source-generation, cancellation, exact-value, and bounded-result contracts intact for analysis features. Keep actions and automatic-response state consistent for communication work.

## Improve this wiki

Each page describes one workflow and links to the matching reference. Correct an exact label, example, or limitation where you find it; do not label a planned feature as released because its design document exists. Preserve the edition/source note and add evidence when a new implementation changes a documented behavior.

For feature requests and bug reports, use [Support and Reporting Issues](https://github.com/dm17ryk/klogg/wiki/Support-and-Reporting-Issues).


---

Documentation edition: **22 October 2026** · [Source snapshot](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65) · [Documentation home](https://github.com/dm17ryk/klogg/wiki/Home)
