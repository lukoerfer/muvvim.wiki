Inside the `MvvmUtil.Binding` namespace classes that somehow alter or simplify WPF bindings are defined. Right now, only one class is provided, called ...

## `ParentBinding`
The motivation to use a `ParentBinding` can be found when trying to access properties of a general scope inside the context of a container item. The general solution to such a problem may look similar to this:

    Binding="{Binding RelativeSource={RelativeSource FindAncestor, AncestorType={x:Type <SomeControl>}}, Path=DataContext.<SomeProperty>}"

Sadly, this solution is rather verbose and complex. Using `ParentBinding`, the same solution becomes simple and clear, after the according namespace (`bindings` in this example) is defined:

    Binding="{bindings:ParentBinding <SomeProperty>}"

