To modify the behavior of the instance generator, such as producing Moose Model from Magic Draw XMI, you need to subclass `XAObjectInstanceGenerator`.

The most practical way is to subclass methods

* `addReference:to:at:`
* `classNameFor:type:`
* `setReference:to:at:`
* (maybe) `setXmiAttributesFrom:to:`

and just put `self halt` to them.

And then run the instantiating analyzer and fill in the code as it will fail.

## Methods

### `setXmiAttributesFrom: anElement to: anInstance`

This method processes XMI attributes; for now the most important is `xmi:id`, which contains the element's id, so you should set the id to the instance.

### `classNameFor: anElementName type: aTypeName`

This method should return the class name of the appropriate instance; the type name refers to `xmi:type` of the element, e.g. for `<packagedElement xmi:type="uml:Class" ...>` the arguments will be `anElementName = 'packagedElement'` and `aTypeName = 'uml:Class'`.

If you return `nil`, then the element and the children will not be processed (good for ignoring elements you are not interested in).

### `setReference: aChild to: aParent at: aName`

This method is called for connecting generally non-collection values.

In UML terms, `aParent` has an attribute called `aName` with multiplicity `1` or `0..1`, and `aChild` as the target value. Note also that an attribute can be represented in XMI as both an XML attribute, and as an XML element.

An example is provided at the end.

### `addReference: aChild to: aParent at: aName`

This is a collection-oriented alternative to the above. The difference is that the multiplicity is unbounded or unknown.

As a rule of thumb: for child nodes `addReference` will be called, and for attributes `setReference`, unless the attribute has been deemed multivalued by the type inference.

### Example

```xml
<packagedElement xmi:type='uml:Dependency' xmi:id='dep1'>
    <client xmi:idref='dep1_client1'/>
    <supplier xmi:idref='dep1_supplier1'/>
    <ownedComment xmi:type='uml:Comment' xmi:id='dep1_comment1' body='body of the comment' />
</packagedElement>
```

For this snippet several calls will be made

* `addReference: aDependency to: aClient name: 'client'`
* `addReference: aDependency to: aSupplier name: 'supplier'`

the attributes are:

* `aDependency` is an instance of a class representing 'uml:Dependency' (the name is determined by `classNameFor:type:`)
* `aClient` (`aSupplier`) are instances of objects that are referenced by the `xmi:idref` — the reference is automatically resolved by the tool, so you are working directly with the instances
* `aName` will be `client` or `supplier` depending on the currently processed element

For the comment, three more calls are made.

1. `setReference: aChild = 'body of the comment' to: aParent = aFamixComment name: #body`

Then you can set the value to the appropriate place for famix comment,

2. `addReference: aChild = aFamixComment to: aParent = aDependency name: #ownedElement`

This is the same as the `client`/`supplier` earlier.

and the third call is

`setReference: aChild = aDependency to: aParent = aFamixComment name: aName = #owner`

This is automatic call that enables the user to set an explicit reference to the owner from the child node.
Don't be confused by the naming — in XML the Dependency is the parent element of the Comment, however there the names refer to who the owner of the attribute is and who is the referenced target.

You can use this call (where `name = #owner`) to set some more abstract connections, e.g.

```st
	aName = #owner
		ifTrue: [ ^ aParent mooseModel: aChild mooseModel ].
```

If you want to customize the `#owner` selector, then subclass the `ownerReference` method.