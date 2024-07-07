
**Wiki page - work in progress...**

# Entity Relationships

An entity relationship is a *directed* link between two entities.

In this ECS relationships are modeled as components.  
*Directed* means that a link points from a **source** entity to a **target** entity.  
The entity to which a link is added is the **source** entity.

There are two interfaces used to define components with entity links:

1. `ILinkComponent` - An entity can have only one link component at a time.

2. `ILinkRelation`  - An entity can have multiple link relations - one per **target** entity.


Now you might ask why having specialized component types for entity links.  
You can simply add an `Entity` field to a component type and you are done.  
This is correct but the specialized component types provide the following benefits.

- The ability to query entities with a link to a specific **target** entity in O(1) using  
  `entity.GetIncomingLinks<...>()`

- Automatically removing links from all entities having a link to a **target** entity that is deleted.

- Gat all entities linked by a specific link component / relation in O(1) using  
  `store.GetAllLinkedEntities<...>()`


*Comparison to entity relationships in other ECS implementations.*  
Entity relationships in **flecs** and **BEVY** are modeled as component/entity pairs added to entities.

<br/>


## Link Component

A link component enables adding a link to another **target** entity.  
An entity can have only one link component at a time.  
Link components are added, removed and queried like common components with
```cs
    entity.AddComponent(new AttackComponent { target = entity2 });
    entity.RemoveComponent <AttackComponent>();
    entity.GetComponent    <AttackComponent>();
    entity.HasComponent    <AttackComponent>();
```

The following example illustrate the state changes by small text graphs on the right.  
Link components are represented by `→` icon.  
This example show the graph changes when adding link components or deleting entities.

```cs
struct AttackComponent : ILinkComponent {
    public  Entity  target;
    public  Entity  GetIndexedValue() => target;
}

public static void LinkComponents()
{
    var store   = new EntityStore();

    var entity1 = store.CreateEntity(1);
    var entity2 = store.CreateEntity(2);                            //              link components (drawn as →)
    var entity3 = store.CreateEntity(3);                            //              1     2     3
    
    // add a link component to entity (2) referencing entity (1)
    entity2.AddComponent(new AttackComponent { target = entity1 }); //              1  ←  2     3
    entity1.GetIncomingLinks<AttackComponent>();                    // { 2 }

    // update link component of entity (2). It links now entity (3)
    entity2.AddComponent(new AttackComponent { target = entity3 }); //              1     2  →  3
    entity1.GetIncomingLinks<AttackComponent>();                    // { }
    entity3.GetIncomingLinks<AttackComponent>();                    // { 2 }

    // deleting a linked entity (3) removes all link components referencing it
    entity3.DeleteEntity();                                         //              1     2
    entity2.HasComponent    <AttackComponent>();                    // false
}
```
<br/>



## Link Relation

A link relation enables adding multiple links to other **target** entities.  
There can be only one link relation per **target** entity.  
Link relations are added, removed and queried with
```cs
    entity.AddRelation(new AttackRelation { target = entity1 });
    entity.AddRelation(new AttackRelation { target = entity2 });
    entity.RemoveRelation <AttackRelation>(entity1);
    entity.GetRelations   <AttackRelation>();
```

The following example illustrate the state changes by small text graphs on the right.  
Link relations are represented by `→` icon.  
This example show the graph changes when adding link relations or deleting entities.

```cs
struct AttackRelation : ILinkRelation {
    public  Entity  target;
    public  Entity  GetRelationKey() => target;
}

public static void LinkRelations()
{
    var store   = new EntityStore();
    
    var entity1 = store.CreateEntity(1);
    var entity2 = store.CreateEntity(2);                            //              link relations (drawn as →)
    var entity3 = store.CreateEntity(3);                            //              1     2     3
    
    // add a link relation to entity (2) referencing entity (1)
    entity2.AddRelation(new AttackRelation { target = entity1 });   //              1  ←  2     3
    entity2.GetRelations    <AttackRelation>();                     // { 1 }
    entity1.GetIncomingLinks<AttackRelation>();                     // { 2 }
    
    // add another one. An entity can have multiple link relations
    entity2.AddRelation(new AttackRelation { target = entity3 });   //              1  ←  2  →  3
    entity2.GetRelations    <AttackRelation>();                     // { 1, 3 }
    entity3.GetIncomingLinks<AttackRelation>();                     // { 2 }
    
    // deleting a linked entity (1) removes all link relations referencing it
    entity1.DeleteEntity();                                         //                    2  →  3
    entity2.GetRelations    <AttackRelation>();                     // { 3 }
    
    // deleting entity (2) is reflected by incoming links query
    entity2.DeleteEntity();                                         //                          3
    entity3.GetIncomingLinks<AttackRelation>();                     // { }
}
```

<br/>


# Relation Component

<br/>


# Indexed Component


