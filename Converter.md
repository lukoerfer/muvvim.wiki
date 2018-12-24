The namespace `MvvmUtil.Converter` provides generic templates of the `IValueConverter` and `IMultiValueConverter` interfaces. They enable the type-safe implementation of data binding converters without manually dealing with casts and type checking.

The four provided classes are

* `Converter<ValueType, TargetType>`
* `Converter<ValueType, ParameterType, TargetType>`
* `MultiConverter<ValueType, TargetType>`
* `MultiConverter<ValueType, ParameterType, TargetType>`

where `ValueType`, `ParameterType` and `TargetType` are generic type parameters for the data binding input, parameter and output types. To implement a data binding converter based on one of the classes above, one simply has to override the two methods `Convert` and `ConvertBack`. Converters that do not provide a backwards conversion should throw a `NotSupportedException`.

There exist various sub namespaces that provide ready-to-use converters for specific use cases, e.g. `MvvmUtil.Converter.Boolean`. All of these converters are based on one of the template classes above and therefor provide an example on how to implement a type-safe converter with MvvmUtil.

The code below shows an example on how to use the single input `Converter` template without parameter support:

    public sealed class BooleanOppositeConverter : Converter<bool, bool>
    {
        protected sealed override bool Convert(bool value)
        {
            return !value;
        }

        protected sealed override bool ConvertBack(bool value)
        {
            return !value;
        }
    }