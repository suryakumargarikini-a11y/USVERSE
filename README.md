# USVERSE
Two hearts. One home. An entire universe.

Android-first private cooperative home for two partners. Phase 0 contains design and environment evidence. Application scaffolding begins in Phase 1 after approval.

Start with [roadmap](ROADMAP.md), [architecture](ARCHITECTURE.md), [dependencies](DEPENDENCIES.md) and [development log](DEVELOPMENT_LOG.md). The security, storage and sync documents define the boundaries that every feature must preserve.

On the development host run `flutter doctor -v`, `flutter devices` and `adb devices -l` using the SDK platform-tools directory if necessary. Resolve doctor findings before validating Android. Use the project Gradle wrapper once generated. For private GitHub hosting, after authorization and installation of GitHub CLI run `gh auth login`, `gh auth status`, then from the committed repository run `gh repo create usverse --private --source=. --remote=origin --push`.
