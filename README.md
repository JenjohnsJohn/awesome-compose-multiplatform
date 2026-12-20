# awesome-compose-multiplatform

Compose Multiplatform resources for shared UI and per-platform behavior.

**Developer preview · MIT**

## Choose a starting point

- [Compose Multiplatform](https://github.com/JetBrains/compose-multiplatform) — Start with the sample matching the targets you can run.
- [Kotlin Multiplatform](https://kotlinlang.org/docs/multiplatform/get-started.html) — Choose shared business logic alone if the UI has platform-specific navigation.
- [Compose resources](https://kotlinlang.org/docs/multiplatform/compose-multiplatform-resources.html) — Share strings and drawables across targets. Test fallback locale behavior.
- [Coroutines](https://github.com/Kotlin/kotlinx.coroutines) — Cancel obsolete loads when selection changes. Keep ownership outside composables.

## Try it

Render a two-pane inbox on desktop and a list on mobile. Select a message, resize the desktop window and check that selection survives. Compare keyboard focus with touch navigation.

Search the [catalog](resources.json) with Python 3. Tests check local links and filtering. Verify compatibility, license and availability upstream before adopting.

## Check locally

```sh
python3 -m unittest
python3 search.py 'Compose Multiplatform'
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
