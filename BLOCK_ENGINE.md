# BlockEngine

BlockEngine is a Paper/Spigot plugin derived from
[craft-engine](https://github.com/Xiao-MoMi/craft-engine) (GPL-3.0). It packages
the full custom-block / shaped-block / cube mechanism of craft-engine as a
self-contained, independently distributable plugin under the name **BlockEngine**.

This fork is intended to be installed *instead of* craft-engine; the two plugins
cannot be loaded simultaneously because they share internal class names. The
upstream NMS bridge JAR (`craft-engine-nms-helper`) hard-codes the
`net.momirealms.craftengine` Java package in many of its method signatures, so
BlockEngine intentionally keeps that internal package name to remain compatible
with the bridge — only the *plugin identity* (plugin.yml `name`, data folder,
JAR file name, branding) is rebranded.

## What is included

The complete block mechanism from craft-engine, unchanged:

- `core/src/main/java/.../core/block/**` — block model, properties, behaviors
  (~50 source files), state/behavior factories, parsers, packs.
- `bukkit/src/main/java/.../bukkit/block/**` — Paper/Spigot bridge for blocks
  (~75 files): block manager, block listener, behaviors implementations
  (Crop, Door, Falling, Slab, Sofa, Strippable, Multi-/Double-High,
  Hanging, Fence, Bouncing, Bush, Grass, Liquid-flowable, Stackable,
  Surface-spreading, Toggleable lamp, Chime, Wall-torch particle,
  Sturdy-base, Spreading, Switch, Pressure plate, ButtonNoteblock helper, …).
- `bukkit/legacy/src/main/java/.../bukkit/**` — legacy 1.20.x compatibility.
- All supporting infrastructure required by the block mechanism:
  - NMS bridge consumer code (FastNMS, CollisionEntity, StorageContainer
    references — provided by the upstream `craft-engine-nms-helper` Maven
    artifact).
  - Network packet plumbing (`bukkit/.../plugin/network/**`, custom payload
    protocol classes, packet ID helper).
  - World/chunk injection (`bukkit/.../plugin/injector/**`,
    `core/.../world/chunk/InjectedHolder`).
  - Resource-pack generator (`core/.../pack/**`, including the obfuscation
    bundle).
  - Item / recipe / advancement / loot integration needed by custom blocks.
  - Event dispatch (`bukkit/.../api/event/**`).

## What is removed

`bukkit/compatibility` — the third-party plugin adapter modules
(MythicMobs, Skript, WorldGuard / WorldEdit / FAWE, GriefDefender,
GriefPrevention, ItemBridge, LevelerBridge, ModelEngine / BetterModel,
Geyser/Floodgate, AdvancedSlimePaper, PacketEvents, PlaceholderAPI). These
were shims for *other* plugins and are not required for the block mechanism
itself. They are dropped to make BlockEngine genuinely independent.

The S3 resource-pack host was likewise unaffected and remains.

## Build

Requires JDK 21 and the gradle wrapper.

```sh
export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64
./gradlew build -x test
```

Outputs (in `target/`):

- `block-engine-paper-plugin-<version>.jar` — Paper plugin (1.20.5+).
- `block-engine-bukkit-plugin-<version>.jar` — Spigot plugin.

## Plugin identity

| field        | value                                                |
| ------------ | ---------------------------------------------------- |
| Plugin name  | `BlockEngine`                                        |
| Data folder  | `plugins/BlockEngine/`                               |
| Authors      | `Aethrius`, `XiaoMoMi`                               |
| License      | GPL-3.0 (inherited from upstream)                    |

## Block-mechanism analysis

A short overview of the architecture copied from upstream:

### Core layer (`core/.../block`)

- `BlockManager` — registry of custom block types, parsing of pack files
  under `blocks/`.
- `BlockBehavior` + `BlockBehaviorFactory` — pluggable behavior contracts
  hooked at place/break/use/attack/random-tick.
- `ImmutableBlockState`, `BlockStateProperty`, `BlockStateVariantProvider`
  — immutable state model + variant selection (analogous to Mojang's
  block-state JSON but extended).
- `CustomBlock` + `CustomBlockType` — type-level metadata (drops, tools,
  hardness, sound group, light, occlusion, …).
- Parsers under `core/.../block/parser` for shapes, model overrides,
  block-state predicates and the various recipe / loot integrations.

### Behavior catalogue (`bukkit/.../block/behavior`)

Concrete `BlockBehavior` implementations that drive cube and shaped blocks:
crop, sapling/grass/bush, slab, sofa, double-/multi-high, hanging,
falling, fence, door, wall-torch particles, strippable wood,
toggleable lamp, switch / pressure plate, near-liquid, stackable,
spreading / surface-spreading, sturdy-base, chime, simple-particle,
bouncing, attached-stem, change-over-time, button, liquid-flowable, etc.

### Transport / NMS

- `bukkit/.../plugin/network/**` registers a Netty channel handler that
  rewrites packets (chunk data, multi-block-change, particle, sound,
  block update, level-event) so vanilla clients render the custom
  block as the chosen visual base block.
- `bukkit/.../plugin/injector/**` patches world generation, biome
  filters, loot tables and feature/state-provider registries with
  custom variants supplied by FastNMS.
- `core/.../world/chunk/InjectedHolder` is the injected
  `PalettedContainer` / `LevelChunkSection` holder that lets custom
  block IDs co-exist with the vanilla state ID space.

### Resource pack

- `core/.../pack/**` builds a runtime resource pack (block models,
  item-models, blockstate JSON, atlas, sounds, custom font glyphs)
  from the user's pack-format directory and serves it through one of
  the registered `ResourcePackHost` implementations
  (`self`, `external`, `lobfile`, `s3`, `alist`, `dropbox`,
  `onedrive`, `gitlab`).

All of the above is preserved verbatim from upstream craft-engine —
only the third-party-plugin adapters in `bukkit/compatibility` were
removed and the plugin metadata rebranded.

## Credits

Original project: [craft-engine](https://github.com/Xiao-MoMi/craft-engine)
by XiaoMoMi and contributors. BlockEngine is a derivative work licensed
under the same GPL-3.0 terms.
