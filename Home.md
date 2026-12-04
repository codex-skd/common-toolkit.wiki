# Common Toolkit

**Common Toolkit** is a **library mod** for Fabric, Forge and NeoForge with shared infrastructure for other mods: dynamic JSON-driven registries with client sync, data-driven gear sets and brewing mixes, networking and registration helpers, creative-tab filling, menu/screen/codec utilities and a few debugging commands. On its own it adds no content; install it when another mod requires it.

> Common Toolkit is a rewrite/port of **Placebo** by **Shadows_of_Fire** (MIT License) under a new mod id, package and API. It is **not** a drop-in replacement for Placebo. The original's Patreon cosmetic system was removed. See [Credits and license](Credits-and-License).

## Versions

| Minecraft | Loader | Common Toolkit | Java | Branch |
|---|---|---|---|---|
| 1.21.1 | NeoForge 21.1.259 | 0.0.0-beta.9 | 21 | `minecraft/1.21.1/neoforge-21.1.259/main` |
| 1.21.1 | Forge 52.1.21 | 0.0.0-beta.3 | 21 | `minecraft/1.21.1/forge-52.1.21/main` |
| 1.21.1 | Fabric 0.19.5 (API 0.116.17) | 0.0.0-beta.3 | 21 | `minecraft/1.21.1/fabric-0.19.5/main` |
| 26.1.2 | NeoForge 26.1.2.78 | 0.0.0-beta.3 | 25 | `minecraft/26.1.2/neoforge-26.1.2.78/main` |
| 26.1.2 | Forge 64.1.4 | 0.0.0-beta.3 | 25 | `minecraft/26.1.2/forge-64.1.4/main` |
| 26.1.2 | Fabric 0.19.5 (API 0.155.3) | 0.0.0-beta.3 | 25 | `minecraft/26.1.2/fabric-0.19.5/main` |
| 26.2 | NeoForge 26.2.0.57 | 1.2.2 | 25 | `minecraft/26.2/neoforge-26.2.0.57/main` |
| 26.2 | Forge 65.1.4 | 0.0.0-beta.3 | 25 | `minecraft/26.2/forge-65.1.4/main` |
| 26.2 | Fabric 0.19.5 (API 0.161.0) | 0.0.0-beta.3 | 25 | `minecraft/26.2/fabric-0.19.5/main` |
| 26.3 | NeoForge 26.3.0.26-beta | 0.0.0-beta.3 | 25 | `minecraft/26.3/neoforge-26.3.0.26-beta/main` |
| 26.3 | Forge 66.0.11 | 0.0.0-beta.3 | 25 | `minecraft/26.3/forge-66.0.11/main` |
| 26.3 | Fabric 0.19.5 (API 0.161.0) | 0.0.0-beta.3 | 25 | `minecraft/26.3/fabric-0.19.5/main` |
| 26.2 | NeoForge 26.2.0.45-beta *(legacy)* | 1.0.2 | 25 | `minecraft/26.2/neoforge-26.2.0.45-beta/main` |
| 26.2 | NeoForge 26.2.0.37-beta *(legacy)* | 1.0.2 | 25 | `minecraft/26.2/neoforge-26.2.0.37-beta/main` |
| 26.2 | NeoForge 26.2.0.32-beta *(legacy)* | 0.0.0-beta.2 | 25 | `minecraft/26.2/neoforge-26.2.0.32-beta/main` |

### What is the same everywhere

The features, data formats, commands and config are the same in every build, on every loader. A few helpers that depend on NeoForge-only systems (data attachments, data maps, custom ingredient types, global loot modifiers and similar) are not available on Fabric and Forge; they are marked with a comment in the source of those branches. The legacy 26.2 betas have exactly the same source as the current 26.2 build (26.2.0.57).

### What changes between builds

- **Minecraft API names**: the 26.x builds use Minecraft's newer names, the 1.21.1 build the older ones. The most visible for users of the API: `Identifier` (26.x) vs `ResourceLocation` (1.21.1), and `ItemStackTemplate` (26.x) vs `ItemStack` (1.21.1) in item codecs such as `WeightedItemStack`. `OptionalTemplateCodec` exists only on 26.x.
- **Java**: 21 for 1.21.1, 25 for 26.1.2, 26.2 and 26.3.
- **Mod loader**: networking, events and registration are implemented on each loader's own API (NeoForge payloads, Forge `SimpleChannel`, Fabric API networking); the public helper classes keep the same names.

## Pages

- [Getting started](Getting-Started): installing it, and depending on it from another mod.
- [Commands and configuration](Commands-and-Configuration)
- [Dynamic registries](Dynamic-Registries): JSON-driven, reloadable registries with tags and client sync.
- [Gear sets and brewing mixes](Gear-Sets-and-Brewing-Mixes): the two data-driven systems included.
- [Developer utilities](Developer-Utilities): networking, registration, creative tabs, menus, codecs, datagen and more.
- [Credits and license](Credits-and-License)

Source code: [codex-skd/common-toolkit](https://github.com/codex-skd/common-toolkit) · Bugs and suggestions: [issue tracker](https://github.com/codex-skd/common-toolkit/issues)
