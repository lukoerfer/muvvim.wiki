Inside the `MvvmUtil.Binding` namespace classes that somehow alter or simplify WPF bindings are defined.

## `ParentBinding`
The motivation to use a `ParentBinding` can be found when trying to access properties of a general scope inside the context of a container item. The general solution to such a problem may look similar to this:

    Binding="{Binding RelativeSource={RelativeSource FindAncestor, AncestorType={x:Type ItemsControl}}, Path=DataContext.<SomeProperty>}"

Sadly, this solution is rather verbose and complex. Using `ParentBinding`, the same solution becomes simple and clear:

    Binding="{bindings:ParentBinding <SomeProperty>}"

