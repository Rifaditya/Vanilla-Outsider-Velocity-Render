# Changelog: Velocity Render (MC 26.4.1)

## `1.8.6+26.4.1` (2026-12-23)
- Ported to Minecraft 26.4.1 (Java 25, Gradle 9.9.0, Fabric Loom 1.20.2, Fabric Loader 0.20.1, Fabric API 0.170.0+26.4.1, DasikLibrary 1.14.0+26.4.1).
- Pinned version bounds to `>=26.4- <26.5-`.
- Migrated `DebugScreenEntriesMixin` for void `DebugScreenEntries.bootstrap(WritableRegistry<DebugScreenEntry>)`.
- Migrated `VelocityRenderCommand` to `BooleanArgument`, `IntegerArgument`, `StringArgument`, `CommandPermissionLevels`, and `SuggestionProviders.serverOnly`.
- Migrated `VelocityRenderCommandTest` to `SuggestionBox.fromFullTree` with `SuggestionContext` proxy.
- Switched `dasik-library` dependency to the Fabric artifact (`dasik-library-fabric:...:fabric`) and guarded `ModMenuIntegration` for headless test safety.
- Licensed under DSRL v1.0.
