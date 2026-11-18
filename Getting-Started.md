# Getting started

> Applies to all versions. API names differ between 1.21.1 and 26.x (see [Home](Home#what-changes-between-builds)).

## For players and modpacks

1. Install Fabric (with Fabric API), Forge or NeoForge for your Minecraft version (at least the version in the [versions table](Home#versions)).
2. Put the Common Toolkit JAR in the `mods` folder of the **server and every client** (it declares both sides and syncs registry data to clients).
3. Install the mods that depend on it.

Common Toolkit adds no blocks, items or gameplay by itself. It does load datapack files for its [gear sets and brewing mixes](Gear-Sets-and-Brewing-Mixes), which other mods and datapacks can provide.

## For developers

- Mod id: `common_toolkit`. Root package: `com.skd.commontoolkit`.
- It is not published to a Maven repository: build the JAR of the branch you target (`./gradlew build`, output in `build/libs/`) and add it to your project, for example:

```groovy
dependencies {
    implementation files("libs/common_toolkit-<minecraft>-<loader>-<loader version>-<version>.jar")
}
```

- Declare it as a required dependency: in `neoforge.mods.toml` (NeoForge), `mods.toml` (Forge) or `fabric.mod.json` (Fabric, under `depends`). NeoForge example:

```toml
[[dependencies.yourmod]]
    modId="common_toolkit"
    type="required"
    ordering="AFTER"
    side="BOTH"
```

Every release also publishes a `-sources.jar`.

Where to start:

| You want to… | Use | Page |
|---|---|---|
| Load your own JSON files from datapacks, reloadable, synced to clients | `DynamicRegistry` / `WeightedDynamicRegistry` | [Dynamic registries](Dynamic-Registries) |
| Register payloads with less boilerplate | `PayloadHelper`, `PayloadProvider` | [Developer utilities](Developer-Utilities#networking) |
| Register blocks, items, effects… from one place | `DeferredHelper` | [Developer utilities](Developer-Utilities#registration) |
| Put items into existing creative tabs | `TabFillingRegistry` | [Developer utilities](Developer-Utilities#creative-tabs) |
| Random mob equipment from data | `GearSetRegistry` | [Gear sets and brewing mixes](Gear-Sets-and-Brewing-Mixes#gear-sets) |
