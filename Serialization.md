# Concept
Related to [[Mutation]] is the concept of Serialization. While mutation is used to modify existing objects, serialization is used to recreate objects. It creates a simple object of the type `Serialization` which holds information needed to recreate an object identical to the one it originated from,  In the simplest form, the serialization object stores the type of the object to recreate and a mutator holding the values. However, serialization may, and often does, significantly differ from mutation.  

# Human readable
Serialization also serves the purpose of storing information in separate files in a human readable format using the JSON-methods. Thus, serialization-objects are created in such a way, as to yield a neatly formatted strings when using `JSON.stringify()` and turn into valid serialization-objects with `JSON.parse()`.  

# Process
As serialization is used to create copies of existing objects at runtime or to store objects as strings or recreate them from strings, this simple scheme depicts the process:  
```plaintext
 [Serializable] → (serialize) → [Serialization] → (stringify) → [String] → (save or send)
                                       ↓                            ↓                  ↓         
               [Serializable] ← (deserialize) ← [Serialization] ← (parse) ← (load) ← [Medium]
```

# Interface
A class implementing the interface `Serializable` requires the implementation of the methods ` public serialize(): Serialization` and `public async deserialize(_serialization: Serialization): Promise<Serializable>`. In order to use the serialization-Methods of the classes `Serializer` and [[Project]], the objects to serialize or deserialize must be instances of classes implementing this interface.

# Namespace registration
In order to use the serialization with classes created in other namespaces outside of FUDGE, register the namespace with the Serializer or the Project using `Project.registerScriptNamespace(_namespace: Object)` or `Serializer.registerNamespace(_namespace: Object)` respectively.

# Serializing references
References from a `ComponentScript` to other nodes or their attached components can be serialized using a path through the hierarchy. A path is only available if the ComponentScript and the referenced object are part of the same graph. During deserialization, this path is used to locate the referenced object. The paths rely solely on the indices of children and components, so during deserialization, nodes or their components should **NOT** be removed from the graph, as this could cause paths to resolve to incorrect objects.

## Example
The ref attribute references another node and is decorated to be editable via the editor (see [[Decorators#type_constructor]]). During serialization, a path is determined using Node.PATH_FROM_TO(_from: Node | Component, _to: Node | Component). During deserialization, this path is resolved with Node.FIND(_from: Node | Component, _path: string). The path is resolved only after the graph has been fully deserialized to ensure that all nodes and their components are available.
The `ref` attribute references another node ([it is also decorated to make it editable via the editor]([[Decorators#type_constructor]])). A path is searched during serialization using: `Node.PATH_FROM_TO(_from: Node | Component, _to: Node | Component)`. During deserialization this path is resolved using `Node.FIND(_from: Node | Component, _path: string)`. The path is resolved only after the graph got deserialized to assure all other nodes and their components are available.
```typescript
export class SomeScript extends FudgeCore.ComponentScript {
  @FudgeCore.type(FudgeCore.Node)
  public ref: FudgeCore.Node;

  public serialize(): FudgeCore.Serialization {
    let serialization: FudgeCore.Serialization = {
      ref: FudgeCore.Node.PATH_FROM_TO(this, this.ref) // find a path and serialize it
    };

    return serialization;
  }

  public async deserialize(_serialization: FudgeCore.Serialization): Promise<FudgeCore.Serializable> {
    if (_serialization.ref) {
      const hndNodeDeserialized: FudgeCore.EventListenerUnified = () => {
        const hndGraphDeserialized: FudgeCore.EventListenerUnified = (_event: Event) => {
          this.ref = FudgeCore.Node.FIND(this, _serialization.ref); // resolve the path
        };
        this.node.addEventListener(FudgeCore.EVENT.GRAPH_DESERIALIZED, hndGraphDeserialized, true);
      };
      this.addEventListener(FudgeCore.EVENT.NODE_DESERIALIZED, hndNodeDeserialized);
    }

    return this;
  }
}
```
