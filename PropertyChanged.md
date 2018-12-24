WPF is heavily based on the `PropertyChanged` event. All MvvmUtil classes regarding this special event are managed inside the `MvvmUtil.PropertyChanged` namespace.

## `IRaisePropertyChanged`
The `IRaisePropertyChanged` interface works as a counterpart to the existing `INotifyPropertyChanged` interface. It enables raising `PropertyChanged` events from the public scope and therefor allows advanced handling like routing or dependencies. The implementation of the only method in the interface called `RaisePropertyChanged` should simply invoke the `PropertyChanged` event with the arguments specified by the parameter.

    public class SomeClass : INotifyPropertyChanged, IRaisePropertyChanged
    {
        public event PropertyChangedEventHandler PropertyChanged;

        public void RaisePropertyChanged(PropertyChangedEventArgs args)
        {
            PropertyChanged?.Invoke(this, args);
        }
    }

## `ItemObservableCollection`


## `PropertyChangedRouting`

## `PropertyChangedDependencies`