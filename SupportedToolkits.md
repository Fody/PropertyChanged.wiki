There are several toolkits for which the `EventInvokerName` is derived. For these toolkits it is not necessary to set the `EventInvokerNames` property of the `WeavingTask`.

*Note*: Any toolkit that exposes a string based event invoker can be supported by configuring `EventInvokerNames`. See [Options](Options).

## Details 


### [Caliburn Micro](http://caliburnmicro.codeplex.com/) 

 * For `Caliburn.Micro.PropertyChangedBase` uses `NotifyOfPropertyChange` 


### [Catel](http://catel.codeplex.com/) See [Catel Fody](http://catelfody.codeplex.com/)
 

### [Jounce](http://jounce.codeplex.com/)
 
 * For `Jounce.Core.Model.BaseNotify` uses `RaisePropertyChanged` 
 * For `Jounce.Core.ViewModel.BaseViewModel` uses `RaisePropertyChanged` 


### [Prism](http://compositewpf.codeplex.com/) 

 * For `Microsoft.Practices.Prism.ViewModel.NotificationObject` uses `RaisePropertyChanged`


### [Cinch](http://cinch.codeplex.com/)
 
 * For `Cinch.ViewModelBase` uses `NotifyPropertyChanged`


### [MVVMLight](http://mvvmlight.codeplex.com/) 
 
 * For `GalaSoft.MvvmLight.ObservableObject` uses `RaisePropertyChanged`
 * For `GalaSoft.MvvmLight.ViewModelBase` uses `RaisePropertyChanged`


### [ReactiveUI](http://www.reactiveui.net/)

 * For `ReactiveUI.ReactiveObject` uses `raisePropertyChanged` 


### [MugenMvvmToolkit](https://github.com/MugenMvvmToolkit/MugenMvvmToolkit)

 * For `NotifyPropertyChangedBase` uses `OnPropertyChanged`


### [MvvmCross](http://github.com/mvvmcross/mvvmcross)

 * For `Cirrious.MvvmCross.ViewModels.MvxNotifyPropertyChanged` uses `RaisePropertyChanged`