# Profile: Swift / SwiftPM

- Ecosystem: Swift 6, Swift Package Manager (`Package.swift`, `Package.resolved`), on macOS with Xcode or the Swift toolchain
- Task runner: `make` (`Makefile`, present on every macOS), one target per contract task
- Run a contract task: `make <task>` (e.g. `make check`)
- Dependency install: `swift package resolve`
- Add a dependency: `.package(url:from:)` in `Package.swift` and the product in the target's `dependencies` (only when approved); commit `Package.resolved`
- BDT: no maintained Cucumber runner for Swift, so this profile has no BDT section

## Contract Mapping

```make
check: typecheck lint format-check test validate-specs

typecheck:
	swift build --build-tests
lint:
	swiftlint lint --strict --quiet
format-check:
	swift format lint --strict --recursive Package.swift Sources Tests
test:
	mkdir -p build/test
	swift test --skip BlackboxTests --xunit-output build/test/junit.xml
validate-specs:
	.agents/skills/spec-system/bin/validate-specs
```

- Lint: [SwiftLint](https://github.com/realm/SwiftLint) with `.swiftlint.yml` (`included: [Package.swift, Sources, Tests]`; `disabled_rules: [trailing_comma]`, which contradicts `swift format`). Format: `swift format`, part of the Swift 6 toolchain, with its default configuration or a `.swift-format` file; `swift format --in-place --recursive …` fixes what `format-check` reports.
- Test durations: `--xunit-output` writes the time of every test, XCTest to `build/test/junit.xml`, Swift Testing to `build/test/junit-swift-testing.xml`. `.build/`, `.swiftpm/` and `build/` belong in `.gitignore`.

## Test Pyramid Tooling

| Level | Tooling | Run one level |
|---|---|---|
| Unit | Swift Testing (`import Testing`, `@Test`, `#expect`, `@Test(arguments:)` for tables); `@testable import <Module>` reaches internal declarations | `swift test --filter <Module>Tests` |
| Component | Swift Testing, one module with its collaborators faked behind protocols; devices (microphone, camera, files) behind a protocol | `swift test --filter <Module>Tests` |
| Integration | Swift Testing in the test target `IntegrationTests`: several modules, real files, devices still faked | `swift test --filter IntegrationTests` |
| Blackbox | Swift Testing in the test target `BlackboxTests`, without dependencies on the product's modules: it starts the built executable with `Foundation.Process` | `make blackbox` |

```make
blackbox:
	swift build
	BLACKBOX_COMMAND="$$(swift build --show-bin-path)/<product>" swift test --filter BlackboxTests
```

- The blackbox tests read the executable from `BLACKBOX_COMMAND` with `#require`, so that a run outside `make blackbox` fails instead of passing; `test` skips the target.
- A macOS app with a window is tested the same way: launch arguments replace its devices (e.g. an audio file instead of the microphone), and the app reports what the test checks (standard output or a file). The project names these test hooks in `AGENTS.md`. XCUITest needs an Xcode project and is not part of this profile.

## macOS App

- A SwiftUI or AppKit app is an `executableTarget` whose `@main` type is the `App`. `swift run` starts it without a bundle, enough for development; macOS then asks for device permissions on behalf of the terminal.
- Users get a bundle `<Name>.app`: the executable in `Contents/MacOS/`, `Contents/Info.plist` (`CFBundleIdentifier`, `CFBundleExecutable`, `CFBundleName`, `CFBundleShortVersionString`, `LSMinimumSystemVersion`, and a usage description for each protected device the app uses, e.g. `NSMicrophoneUsageDescription`; without it macOS denies the device), resources in `Contents/Resources/`. The `dist` task builds it.
- Resources of a target (images, sounds) are declared with `resources: [.process("Resources")]` and read through `Bundle.module`; `dist` copies the resource bundles of the bin path (`*.bundle`) into the app.

## Debug Leftovers

- `print(…)`, `debugPrint(…)`, `dump(…)` used for debugging
- Force unwraps (`!`) or `fatalError` added while debugging, commented-out code, unused imports

## Release

- `version`: none; the tag is the version, written into `CFBundleShortVersionString` by `dist`.
- `dist`: `swift build -c release` (add `--arch arm64 --arch x86_64` for a universal binary that also runs on Intel Macs), then from `$(swift build -c release --show-bin-path)`: a command line program is zipped into `dist/`; an app is assembled into its bundle (see macOS App), signed ad hoc (`codesign --force --deep --sign - <Name>.app`) and zipped with `ditto -c -k --keepParent <Name>.app dist/<Name>.zip`. An ad hoc signed app opens the first time through "Open" in the context menu; notarisation needs an Apple Developer ID and is a project fact.

Swift for macOS builds only on macOS runners: the job `check` of the pull request template and the job `build` of the release template run on a macOS runner instead of `ubuntu-latest`. `AGENTS.md` names the project's runner:

- `runs-on: macos-latest`, hosted by GitHub, with Swift from its default Xcode. Free for public repositories; private repositories pay macOS minutes at a multiple of Linux minutes, and an account without a budget for them gets no macOS runner.
- `runs-on: [self-hosted, macOS]`, a runner on a Mac of the team, with that Mac's Xcode and SwiftLint. Its jobs wait in the queue until the runner is online (GitHub fails a job after 24 h in the queue), so pull request checks and releases need it running. Configure it from a shell whose `PATH` has Homebrew (the runner keeps that `PATH` in its `.path` file). Only for private repositories: in a public one, every pull request from a fork would run its code on that Mac.

The other jobs stay on Linux: macOS runners have no Docker, which rendering the documents needs.

Pull Request steps (job `check` of the pull request template):

```yaml
      - name: SwiftLint
        run: command -v swiftlint >/dev/null || brew install swiftlint
      - run: make check
```

Release Build steps:

```yaml
      - name: SwiftLint
        run: command -v swiftlint >/dev/null || brew install swiftlint
      - run: make check
      # Only with release artifacts:
      - run: make dist
```
