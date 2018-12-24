The namespace `MvvmUtil.Converter` provides generic templates of the `IValueConverter` interface. This enables the type-safe implementation of data binding converters without manually dealing with casts and type checking.

The four provided classes are

* `Converter<ValueType, TargetType>`
* `Converter<ValueType, ParameterType, TargetType>`
* `MultiConverter<ValueType, TargetType>`
* `MultiConverter<ValueType, ParameterType, TargetType>`

where `ValueType`, `ParameterType` and `TargetType` are generic type parameters.

There exist various sub namespaces that provide ready-to-use converters for specific use cases, e.g. `MvvmUtil.Converter.Boolean`.