Decorators are a way to add metadata or modify the behavior of certain classes and class members. This metadata helps in functionalities like mutator generation and runtime type handling. Currently, two key decorators are used in the engine: @enumerable and @type.

## `@enumerable`
The `@enumerable` decorator can be used to mark a getter in a class as enumerable. This causes the getter to be included in mutators and subsequently be displayed in the editor.

### Usage
Apply the decorator to a class's getter method aswell as the class itself to make the getter an enumerable property of the class.

### Example
The decorator is used on the size getter to make it visibile in the editor. To also allow changes to the size a corresponding setter is defined. If the setter is omitted the property will be readonly.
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

## `@type`
The `@type(_constructor)` decorator can be used to specify the type (constructor) of an attribute in a class's metadata. This allows the intended type of an attribute to be known at runtime (by the editor). An attribute with a decorated type will always show up in the editor even if its value is undefined. Additionally decorated non primitve types become valid drop targets in the editor. This can be used to allow dropping of resources or nodes onto attributes to create a reference.

**Note**: Attributes with a specified meta-type will always be included in mutators, regardless of their type. Objects that are not of type `Mutable` will be displayed via their `toString` method in the editor.

### Usage
Apply the decorator to an attribute (getter, field or accessor) within a class.

### Example: Undefined value
The `size` will show up as editable even though its value is undefined.
```typescript
export class SomeScript extends FudgeCore.ComponentScript {
  // decorate the Number type
  @FudgeCore.type(Number)
  public size: number;
}
```

### Example: Node reference

The `ref` will show up as a drop target on which a node can be dropped to set it. This allows for configuring references to other nodes within in the same graph via the editor.

```typescript
export class SomeScript extends FudgeCore.ComponentScript {
  // decorate the Node type
  @FudgeCore.type(Node)
  public ref: Node;
}
```

## Combining decorators

Multiple decorators can be used on the same property. For example a getter can be made enumerable aswell as have its meta-type specified.
```typescript
@enumerable
export class Material extends Mutable implements SerializableResource {
  #coat: Coat;

  @type(Coat)
  @enumerable
  public get coat(): Coat {
    return this.#coat;
  }
}
```