

Features in this list are also explained in the GitHub Wiki.  
- [**Examples - General**](https://github.com/friflo/Friflo.Json.Fliox/wiki/Examples-~-General)  
- [**Examples - Optimization**](https://github.com/friflo/Friflo.Json.Fliox/wiki/Examples-~-Optimization)  

Every new version is backward compatible to earlier versions.  
Exceptions are labeled as  **Breaking change** / **Changed behavior**. These changes are made only on rarely used features.

Releases on nuget are available at  
[![nuget](https://img.shields.io/nuget/v/Friflo.Engine.ECS?logo=nuget&logoColor=white)](https://www.nuget.org/packages/Friflo.Engine.ECS)

Detailed information for each release at
[GitHub - Release Tags](https://github.com/friflo/Friflo.Json.Fliox/releases)

# Releases
- **2.0.0**  
    **New Features**
    - Introduced Systems, System Groups with command buffers and performance monitoring.
    Details at [README - Systems](https://github.com/friflo/Friflo.Json.Fliox/blob/main/Engine/README.md#systems)
    - Added support for Native AOT.
    Details at [Wiki ⋅ General - Native AOT](https://github.com/friflo/Friflo.Json.Fliox/wiki/Examples-~-General#native-aot).
    - Enabled sharing a single [QueryFilter](https://github.com/friflo/Friflo.Engine-docs/blob/main/api/QueryFilter.md) instance by multiple queries.
    Changing a query filter - e.g. adding more constrains - directly changes the result set of all queries using the `queryFilter`.
    ```cs
    var query = store.Query<....>(queryFilter);
    ```
    - Added [CommandBuffer.Synced](https://github.com/friflo/Friflo.Engine-docs/blob/main/api/CommandBuffer.Synced.md) intended to record entity changes in [parallel query jobs](https://github.com/friflo/Friflo.Json.Fliox/wiki/Examples-~-Optimization#parallel-query-job).

    **Performance**
    - Improved bulk creation of entities by 3x - 4x with [Archetype.CreateEntities(int count)](https://github.com/friflo/Friflo.Engine-docs/blob/main/api/Archetype.CreateEntities(int).md).
    See performance comparison at [ECS Benchamrks](https://github.com/friflo/Friflo.Json.Fliox/blob/main/Engine/README.md#ecs-benchmarks).
    - Reduced memory footprint of an entity from 48 bytes to 16 bytes.
    See column **Allocated** in [ECS Benchamrks](https://github.com/friflo/Friflo.Json.Fliox/blob/main/Engine/README.md#ecs-benchmarks).
    - Decreased initial component type registration from 80 ms to 23 ms (Mac Mini M2).
    Note: Component type registration runs only once per process on the first ECS API call.

    **Fixes**
    - Fixed issue related to JSON serialization. See #45 
    Before: Component types with unsupported field types caused an exception.
    Fix: These unsupported field types are now ignored by JSON serializer.
    - Parallel queries: fixed entities - of type `ChunkEntities` - used as last parameter in a `ArchetypeQuery.ForEach()`. See #50
    ```cs
    query.ForEach((..., entities) => { ... });
    ```
    Before: `entities` returned always the same set of entities.
    Fix: `entities` now returns the entities assigned to a thread.
    - Adding a Signal handler to an entity already having a Signal handler replaced the existing one. See #46

    **Project**
    - Simplify project structure for **Friflo.Engine.ECS**.
    Reduced number of files / folders in [Engine](https://github.com/friflo/Friflo.Json.Fliox/tree/main/Engine) folder from 21 to 7.
    - Moved documentation and examples from `README.md` to [GitHub ⋅ Wiki](https://github.com/friflo/Friflo.Json.Fliox/wiki) pages.





- **1.28.0**    Optimize performance of `Add<>()`, `Set<>()` and `Remove<>()` introduced in **1.26.0**.

- **1.26.0**    ![new](images/new.svg) Features:  
                Add 10 `CreateEntity()` overloads to create entities with components without any structural change in [EntityStoreExtensions](https://github.com/friflo/Friflo.Engine-docs/blob/main/api/EntityStoreExtensions.md).  
                Add 10 overloads to `Add<>()`, `Set<>()` and `Remove<>()` entity components with one/none structural change in [EntityExtensions](https://github.com/friflo/Friflo.Engine-docs/blob/main/api/EntityExtensions.md).  
                Add [ArchetypeQuery.ToEntityList()](https://github.com/friflo/Friflo.Engine-docs/blob/main/api/ArchetypeQuery.ToEntityList().md) returning the entities as a list which can be used for structural changes.  
                Emit events on create / delete entity via [EntityStore.OnEntityCreate](https://github.com/friflo/Friflo.Engine-docs/blob/main/api/EntityStore.OnEntityCreate.md) and
                [EntityStore.OnEntityDelete](https://github.com/friflo/Friflo.Engine-docs/blob/main/api/EntityStore.OnEntityDelete.md).

- **1.25.0**    ![new](images/new.svg) Switched project to more permissive license LGPL v3.0. Before AGPL v3.0.
                See [#41](https://github.com/friflo/Friflo.Json.Fliox/discussions/41).

- **1.24.0**    ![new](images/new.svg) Add support for component fields of type: `sbyte, ushort, uint, ulong`.
                See [Issue #38](https://github.com/friflo/Friflo.Json.Fliox/issues/38).

- **1.23.0**    Support integration in Unity as nuget package.  
                Supports Mono & AOT/IL2CPP builds. Tested on Windows & macOS.

- **1.19.0**    Add `ArchetypeQuery.ForEachEntity()` for convenient query iteration.  
                Support / fix using vector types - e.g. `Vector3` - as component fields for .NET 7 or higher.  

- **1.18.0**    Introduced `EntityList` to apply an entity batch to all entities in the list.  
                Add `Entity.Enabled` to enable/disable an entity.  
                Add `Entity.EnableTree()` / `Entity.DisableTree()` to enable/disable recursively the child entities of an entity.

- **1.17.0**    Introduced `CreateEntityBatch` to optimize creation of entities.  
                Added DebugView's for all IEnumerable<> types to enable one click navigation to their elements in the debugger.  
                E.g. the expanded properties ChildEntities and Components in the examples screenshot.  
                **Breaking change**: Changed property `Entity.Batch` to method `Entity.Batch()`.

- **1.16.0**    Add support for entity batches and bulk batch operations to apply multiple entity changes at once.  
                **Changed behavior** of the Archetype assigned to entities without components & tags.  
                *Before:* Entities were not stored in this specific Archetype. `Archetype.Entities` returned always an empty result.  
                *Now:*    Entities are stored in this Archetype.  

- **1.15.0**    Reduced the number of properties shown for an entity in the debugger. See screenshot in Examples. 

- **1.14.0**    Add support for parallel (multi threaded) query job execution.

- **1.13.0**    Add support for target framework .NET Standard 2.1 or higher.

- **1.12.0**    Add additional query filters like `WithoutAnyTags()` using an
                [ArchetypeQuery](https://github.com/friflo/Friflo.Engine-docs/blob/main/api/ArchetypeQuery.md).  

- **1.11.0**    Support to filter entity changes - like adding/removing components/tags - in queries using an
                [EventFilter](https://github.com/friflo/Friflo.Engine-docs/blob/main/api/EventFilter.md).  

- **1.10.0**    Add support for [CommandBuffer](https://github.com/friflo/Friflo.Engine-docs/blob/main/api/CommandBuffer.md)'s.  

