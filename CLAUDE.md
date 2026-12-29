# Tic Tac Toe
Android app for two players on one device.
The spec is SPEC.md. Read it before you write code.
The assignment brief is a1-llms.txt. If anything disagrees with it, the brief wins.

## Stack
Kotlin, Jetpack Compose, Material 3. One module: app. minSdk 33.
Versions only in gradle/libs.versions.toml.

## Commands
./gradlew assembleDebug
./gradlew test

## Kotlin rules
- No `!!`. Handle the null or change the type.
- Fixed sets of values are enums or sealed types; `when` has no `else`.
- `val` by default; `var` only when the value really changes.
- Game rules are plain functions, outside composables, with unit tests.

## State rules
- For each value, say how long it must live.
- The board survives rotation: rememberSaveable, simple types only.
- Turn and result are computed from the board, never stored separately.
- No mutableStateOf without remember or rememberSaveable.

## UI rules
- Colours, type and shapes from MaterialTheme only. No dynamic colour.
- Spacing from MaterialTheme.spacing; no fixed height on text.
- Every string in resources, in English and Hebrew.
- start/end, never left/right.
- Modifier order: size, clickable, then padding. Tap targets ≥ 48 dp.
- Composables take data in and send events out.
- Small components, each with @ThemePreviews.

## Never
- XML layouts, Fragments, AppCompat, Material 2
- Hard-coded versions, colours or strings
- ViewModel, navigation or a database
- Libraries, permissions or features not in SPEC.md

## Done means
- It builds, tests pass, and you ran it.
- You listed every file you changed and why.

## When unsure
Ask. Do not guess.
