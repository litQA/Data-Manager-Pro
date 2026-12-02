# Changelog

## 1.2.0.23-beta

### Changes
- The plugin target is the formal MCreator 2026.3 build 2026.3.48716, with `202600348716` added to the supported version list.
- The plugin loader, Procedure/Variable APIs and supported 26.3 generator procedure templates were compared against the formal source; no template change was required.

### Known Limitations
- Real-machine validation in the formal MCreator 2026.3 build is still pending.

## 1.2.0.22-beta

### New Content
- Forge 1.12.2 support with the full file, text, JSON, ZIP, URL, collection and custom-loot procedure set.
- Cross-mod data aggregation for Forge 1.12.2 through the loaded mod list and each `ModContainer` source, supporting both jar and directory mods.

### Changes
- The Forge 1.12.2 server-start trigger is called from both the client and dedicated-server proxies, so custom loot loaders run in single-player and on servers.
- Forge 1.12.2 helpers use the legacy `ResourceLocation`, NBT, registry, potion, enchantment and item APIs and compile for Java 8.
- The Forge 1.12.2 loot cache records the first matching mod source in mod-list order and does not depend on a server instance.

### Known Limitations
- Forge 1.12.2 has no data-pack merge or reload hook for this cache. Re-run `Load Loot Folder Into Cache` with `force` enabled after changing a data file.
- Duplicate loot targets in Forge 1.12.2 resolve to the first loaded mod source; the plugin does not merge the duplicate file bodies.

## 1.2.0.21-beta

### Fixes
- Forge and NeoForge server-start triggers no longer close the generated procedure class early. The loot helpers now stay inside the class body on every supported Forge and NeoForge version.

## 1.2.0.20-beta

### Fixes
- Fabric server-start procedures now initialize the generated server holder before registering the loader callback, so loot caches resolve the active server and custom loot no longer falls back to air.
- The Fabric server holder now registers its lifecycle listeners only once, preventing duplicate registrations when several procedures use the server-start trigger.

## 1.2.0.19-beta

### Fixes
- Fabric 1.21.1 server-start procedures now emit the class declaration required by that generator's trigger template, so generated procedures compile.
- Loot folder scans rename their local resource-output class to prevent MCreator from adding the unrelated `com.ibm.icu.util.Output` import.

## 1.2.0.18-beta

### New Content
- MCreator 2026.3 EAP support with Forge 1.20.1, 1.20.4, 1.21.1 and 26.3; NeoForge 1.21.1, 1.21.4, 1.21.8, 26.1.2, 26.2 and 26.3; Fabric 1.20.1, 1.21.1, 1.21.8, 1.21.11, 26.1.2, 26.2 and 26.3.
- Fabric support for the file, JSON, collection and custom-loot procedures.
- A generated Fabric server holder that captures the server through the Fabric lifecycle events.
- The 2026.3 server-start trigger uses the loader-specific event API on Forge, NeoForge and Fabric.

### Changes
- `plugin.json` now targets MCreator 2026.3 EAP and reports version `1.2.0.18-beta`.
- The archive, documentation and generator directories now use the 2026.3 names and the `file-manager-pro-2026.3.zip` archive name.
- The 1.21.11 and 26.x templates use `Identifier` and `entity.level().getServer()` instead of the removed `ResourceLocation` and `Entity.getServer()` APIs.
- Fabric helper templates fully qualify the pack resource output, supplier and pack type names.
- Fabric enchantment checks use `EnchantmentHelper` on 1.20.1 and the enchantment-component map on 1.21.1 and newer.
- The obsolete 1.17.1, 1.18.2, 1.19.2, 1.19.4 and 1.20.6 generator directories were removed from the release.

### Fixes
- JSON object clear operations collect their keys through `entrySet()`, so the generated code does not depend on the mutability of a `keySet()` view.
- Fabric helper/loot templates compile without implicit nested-class imports from an aggregate Fabric API jar.
- The 1.21.11 and 26.x resource identifier calls no longer reference the removed `ResourceLocation` type.

### Known Limitations
- Fabric server-dependent data-pack and loot procedures require the generated procedure loader to run. A mod with no external-trigger procedure does not initialize the server holder.
- No Minecraft 26.3 merged jar was available for bytecode validation; the 26.3 templates were checked against the 26.3 generator sources and compiled against the 26.2 API jar.

## 1.1.0.17-beta

### Fixes
- Forge 1.18.2 loot helpers now use that version's resource API: `getResource` returns a `Resource`, `listResources` returns a `Collection<ResourceLocation>`, and streams are opened with `Resource.getInputStream()`.
- Forge 1.17.1 datapack reads and cached loot streams now use `Resource.getInputStream()` as well, matching the same pre-1.19 resource contract.

## 1.1.0.16-beta

### Fixes
- Forge 1.19.2 loot folder scanning now uses the 1.19.2 `ResourceManager.listResources(...)` map API, because that version's `PackResources` has no `ResourceOutput` callback type.

## 1.1.0.15-beta

### Fixes
- NeoForge 1.20.6 loot helpers now construct `ResourceLocation` with the version's public constructor and resolve potion effects as `Holder<MobEffect>`, matching the 1.20.5+ effect registry change.
- Forge 1.18.2 now opens datapack resources through `ResourceManager.getResource(...).open()`, matching the Optional-based resource API used from 1.18.2 onward.
- The Forge 1.17.1 loot folder scanner now uses the 1.17.1 `ResourceManager.listResources` contract (`Collection<ResourceLocation>` plus `getResource`) instead of the newer map-returning API.

## 1.1.0.14-beta

### Fixes
- Loot item expressions now carry the `/*@ItemStack*/` type hint used by MCreator's `MCItem` conversion macros. Assigning a loot result to an `MCItem` variable no longer emits `new ItemStack(ItemStack)` and compiles on NeoForge 1.21.8.

## 1.1.0.13-beta

### Fixes
- Loot item procedures now expose the standard `MCItem` Blockly output type, so their sockets connect to item slots and other item-stack inputs instead of only accepting other loot sockets.

## 1.1.0.12-beta

### Fixes
- Looting modifiers now roll a random bonus from zero through the enchantment level instead of adding the full level. With base count 1 and Looting III, the result is 1-4, matching the vanilla distribution.

## 1.1.0.11-beta

### New Content
- `Server Started (Integrated And Dedicated)` global trigger for running server-side setup on both singleplayer and dedicated servers.

### Changes
- The cache-loading workflow documentation now uses the new trigger instead of the dedicated-server-only `Server Load` trigger.

### Fixes
- Loot folder caches are populated in singleplayer because cache loading no longer depends on `FMLDedicatedServerSetupEvent`.

## 1.1.0.10-beta

### Fixes
- Datapack JSON reads on generators that return a resource handle now catch the checked stream-open failure, removing the `unreported exception IOException` compile error in generated procedures.

## 1.1.0.9-beta

### Changes
- The NeoForge 1.21.4 and 1.21.8 branches resolve potion effects through `Registry#get(ResourceLocation)`. The NeoForge 1.21.1 branch keeps `Registry#getHolder(ResourceKey)`.

### Fixes
- NeoForge 1.21.4 and 1.21.8 no longer emit `getHolder(ResourceKey)` for potion effects, removing the `cannot find symbol` compile error in generated procedures.

## 1.1.0.8-beta

### New Content
- `Custom Loot Item (First Match)` and `Cached Loot Item (First Match)` procedures that take an entity and a block but no condition ID, return the drop of the first condition whose predicate matches, and return air when nothing matches.

### Changes
- `Custom Loot Drop Count` and `Cached Loot Drop Count` use the blue number-block colour.

### Known Limitations
- Condition-ID procedures do not fall through to another condition when the selected condition exists but its predicate does not match the entity; they return air.
- First-match procedures stop at the first matching predicate even when its final drop count is zero.

## 1.1.0.7-beta

### Changes
- `Custom Loot Drop Count` and `Cached Loot Drop Count` now take an entity, evaluate condition predicates in file order, and return the final drop count of the first matching condition.

### Fixes
- Loader and cached loot procedures include the shared helper template, so generated code can resolve `fmproReadDatapackJson` and `fmproRl`.

### Known Limitations
- The count procedures return `0` when no condition matches the entity; they do not fall through to later conditions after a predicate match with a zero-count drop.

## 1.1.0.6-beta

### New Content
- `JsonLootCache` variable type for one loaded loot folder, available in local and global session scopes.
- `Load Loot Folder Into Cache` procedure that scans direct `.json` children of a data-pack folder, indexes roots by `type` and `target_block`, and keeps the first path when several files share a target.
- `Cached Loot Item`, `Cached Loot Condition Count` and `Cached Loot Item By ID` procedures that read the loaded cache instead of a file path.

### Changes
- Custom loot block inputs use the `MCItemBlock` type, so provided block states and block selectors connect directly.
- Custom loot procedures declare a `blockstate` dependency and are offered in block-related procedures, matching the provided-block-state default.
- Exact-file loot procedures pass their block input through the standard block-state conversion.

### Fixes
- Loot block inputs no longer request a `BlockState` socket that no built-in provider offers.

### Known Limitations
- The loot cache does not expire automatically. Call the loader again after `/reload`, or set `force` to true, to rebuild it.
- A cache describes one loot folder. Use separate cache variables for separate folders.
- A failed or empty folder scan keeps the previous cache contents unless `force` is true.
- The 1.17.1 folder scan uses `ResourceManager.listResources`; later generators enumerate data-pack resources through `PackResources`.

## 1.0.0.4-beta

### Fixes
- ZIP insertion derives its temporary file name from a fixed prefix, so archives with very short names are handled.

### Known Limitations
- Custom loot NBT is interpreted as legacy JSON NBT. Minecraft 1.20.6 and newer convert the values into the `CustomData` component; typed data components and component patches are not represented.
- The custom loot condition count and item procedures require a running server. Integrated-server single-player worlds satisfy this requirement.
- Data-pack reads use the current server resource manager. Cache entries are cleared when `/reload` replaces that manager.
- Nested loops of the same family share fixed iterator names and shadow each other.
- Custom loop iterators are visible blocks in the File and JSON categories; they are intended for use inside their matching loop.
- The `JsonElement` variable type is an internal helper exposed by the JSON iteration procedures.
- Fabric generators are not supported by this release.
- MCreator 2026.3 is outside the support matrix of this release.

## 1.0.0.3-beta

### New Content
- Custom loot procedures `Custom Loot Item`, `Custom Loot Condition Count`, and `Custom Loot Item By ID` that read JSON conditions from the server data pack, validate `type` and `target_block`, evaluate enchantment, potion and held-item predicates, and build the resulting ItemStack with count modifiers and NBT data.
- File, JSON object, JSON array, list and map variable types for local, global and session scopes.
- File and folder procedures for the game root, config folder, mods folder, arbitrary paths, names, parent paths, existence checks, folder creation, deletion, renaming, folder iteration and the current folder-loop file.
- UTF-8 text procedures for reading, line reading, streaming line iteration, overwriting, appending and writing lists of lines.
- JSON procedures for reading and writing objects and arrays, data-pack object reads, typed object and array getters, object and array mutation, deep array copy, array iteration, emptiness and value-type predicates.
- ZIP procedures for extracting archives and adding files to an existing or new archive.
- URL download procedure with a blocking download to a target file.
- Collection procedures for lists and maps, including typed getters, iteration, index lookup, mutation, sorting helpers and map key iteration.

### Changes
- The custom loot condition index is one-based, matching the documented `index - 1` lookup algorithm.
- The custom loot reader caches parsed files until the server resource manager is replaced by a data-pack reload.
- Collection block identifiers, variable types and toolbox categories use the `fmpro_` prefix to avoid collisions with the official File Manager and Collection plugins.

### Fixes
- Map insertion inspects the value input it actually uses, so MCItem values are converted correctly.
- Folder iteration exposes a visible current-file block instead of a hidden helper.
- ZIP append rewrites the archive through a temporary file so the central directory remains valid.
- Data-pack paths accept `data/<namespace>/<path>`, `namespace:path` and bare paths, with `minecraft` as the default namespace.
- Client-side custom loot calls return an empty ItemStack or zero without parsing files.
- JSON array and object clear operations remove entries without relying on map-view mutability.

### Known Limitations
- Custom loot NBT is interpreted as legacy JSON NBT. Minecraft 1.20.6 and newer convert the values into the `CustomData` component; typed data components and component patches are not represented.
- The custom loot condition count and item procedures require a running server. Integrated-server single-player worlds satisfy this requirement.
- Data-pack reads use the current server resource manager. Cache entries are cleared when `/reload` replaces that manager.
- Nested loops of the same family share fixed iterator names and shadow each other.
- Custom loop iterators are visible blocks in the File and JSON categories; they are intended for use inside their matching loop.
- The `JsonElement` variable type is an internal helper exposed by the JSON iteration procedures.
- Fabric generators are not supported by this release.
- MCreator 2026.3 is outside the support matrix of this release.
