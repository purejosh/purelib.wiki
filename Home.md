# Versioning Policy

This page describes how PureLib is versioned and how I intend to maintain it going forward. This is the versioning policy used for all PureLib releases and the reference for anyone who depends on the library.

## The format

```text
MAJOR.MINOR.PATCH+MCVERSION
```

For example, `2.4.0+26.1`.

- **`MAJOR`** primarily identifies the Minecraft version line.
- **`MINOR`** increments when new API is added within the current line.
- **`PATCH`** increments for bugfixes that don't change the API.
- **`+MCVERSION`** records the Minecraft version this build targets. It is informational, as Fabric ignores build metadata when comparing versions.

## Minecraft version lines

Each Minecraft version gets its own `MAJOR` number:

```text
1.x.y+1.21.11   Minecraft 1.21.11
2.x.y+26.1      Minecraft 26.1
3.x.y+26.2      Minecraft 26.2
```

`MAJOR` increments on every Minecraft update, so any build for a newer version outranks every build for an older one under semver. That makes ranges meaningful: `>=2.0.0 <3.0.0` selects any 26.1 build and rejects everything else.

In practice, `MAJOR` represents the Minecraft version line. Breaking API changes within the same Minecraft version line are avoided whenever possible, but if one becomes necessary, `MAJOR` is still incremented to preserve semantic versioning guarantees.

## Compatibility guarantee

Within a Minecraft version line:

- `PATCH` releases are source and binary compatible.
- `MINOR` releases are source and binary compatible.
- `MAJOR` releases may contain breaking changes.

Consumers may safely update between `MINOR` and `PATCH` releases within the same Minecraft version line.

## Bump rules

| Change | Bump |
|---|---|
| Breaking change (signature, removal, behavior) | `MAJOR` |
| New method, class, overload, or builder option | `MINOR` |
| Bugfix, no API change | `PATCH` |
| Documentation, metadata, icon | none |
| Update to a new Minecraft version | `MAJOR`, with `MINOR` and `PATCH` reset to 0 |

When a change is ambiguous, I treat it as breaking. If a consumer's code would still compile but could behave differently at runtime, that's a breaking change. I avoid this in practice by adding an overload rather than changing an existing method.

## Deprecation instead of removal

Within a Minecraft version line, public APIs are never removed. Replacements are added alongside the old method, which is marked `@Deprecated(forRemoval = true)` with a Javadoc pointer to the replacement.

Deprecated APIs remain functional for the remainder of that Minecraft version line and are removed only when PureLib moves to the next Minecraft version, when the `MAJOR` bump is happening anyway.

A breaking change within the same Minecraft version line is the rare exception, not the workflow. If one is genuinely required, I bump `MAJOR` honestly rather than disguising it as a `MINOR` bump.

## For consumers

Pin an exact version in `build.gradle`:

```groovy
modImplementation "maven.modrinth:purelib:1.4.0+1.21.11"
```

Use a range plus the `minecraft` field in `fabric.mod.json`:

```json
"depends": {
  "minecraft": "~1.21.11",
  "purelib": ">=1.0.0 <2.0.0"
}
```

Both lines are required. The range gates by Minecraft version line, while the `minecraft` field gates by the actual Minecraft version.

Build metadata does not participate in version precedence, meaning `1.0.0+1.21.11` and `1.0.0+1.21.12` are considered equivalent for ordering purposes. Neither dependency declaration alone is sufficient.

Keep the range as wide as your mod allows. Only raise the lower bound when your mod depends on API added in a specific `MINOR` release.