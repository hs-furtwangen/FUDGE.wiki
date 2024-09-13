Decorators are a way to add metadata or modify the behavior of classes and class members. This metadata influences functionalities such as mutator generation and runtime type handling. The following decorators are avaiblable within the FudgeCore:

## `@enumerable()`
The `@enumerable()` decorator can be used to mark a getter in a class as enumerable. This causes the getter to be included in mutators and subsequently displayed in the editor.

### Usage
Apply the decorator to both a class's getter method and the class itself to make the getter an enumerable property of the class.

### Example
The decorator is used on the `size` getter to make it appear in the editor. To allow changes to the `size`, a corresponding setter is defined. If the setter is omitted, the property will be read-only.
```typescript
// apply the decorator to the class.
@FudgeCore.enumerable
export class SomeScript extends FudgeCore.ComponentScript {
  #size: number = 1;

  // apply the decorator to the getter
  @FudgeCore.enumerable
  public get size(): number {
    return this.#size;
  }

  // define a setter to allow writing
  public set size(_size: number) {
    this.#size = _size;
  }
}
```

## `@type(_constructor)`
The `@type(_constructor)` decorator can be used to specify the type (constructor) of an attribute in a class's metadata. This allows the intended type of an attribute to be known at runtime (by the editor). An attribute with a decorated meta-type will always appear in the editor, even if its value is undefined. Additionally, decorated non-primitive types become valid drop targets in the editor. This can be used to allow the dropping of resources or nodes onto attributes to create a reference.

**Note**: Attributes with a specified meta-type will always be included in mutators, regardless of their type. Objects that are not of type Mutable will be displayed via their toString method in the editor.

### Usage
Apply the decorator to an attribute (getter, field or accessor) within a class.

### Example: Undefined value
The `size` attribute will appear as editable, even if its value is undefined.
```typescript
export class SomeScript extends FudgeCore.ComponentScript {
  // decorate the Number type
  @FudgeCore.type(Number)
  public size: number;
}
```

### Example: Resource/Node reference

The `ref` attribute will appear as a drop target where a node can be dropped to set it. This allows for configuring references to other nodes within the same graph via the editor. For information on how to serialize/deserialize the node reference, check [[Serialization#serializing-references]].

```typescript
export class SomeScript extends FudgeCore.ComponentScript {
  // decorate the Node type
  @FudgeCore.type(FudgeCore.Node)
  public ref: FudgeCore.Node;
}
```

## Combining decorators

Multiple decorators can be applied to the same property. For example, a getter can be both made enumerable and have its meta-type specified.
```typescript
@enumerable // mark class for enumerable
export class Material extends Mutable implements SerializableResource {
  #coat: Coat;

  @type(Coat) // decorate type
  @enumerable // make enumerable
  public get coat(): Coat {
    return this.#coat;
  }
}
```