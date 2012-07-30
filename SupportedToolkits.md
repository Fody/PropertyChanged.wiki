There are several toolkits for which the `EventInvokerName` is derived. For these toolkits it is not necessary to set the `EventInvokerNames` property of the `WeavingTask`.

*Note*: Any toolkit that exposes a string based event invoker can be supported by configuring `EventInvokerNames`. See [WeavingTaskOptions].

## Details 

### [Caliburn Micro](http://caliburnmicro.codeplex.com/) 

 * For `Caliburn.Micro.PropertyChangedBase` uses `NotifyOfPropertyChange` 

### [Caliburn](http://caliburn.codeplex.com/)

 * For `Caliburn.PresentationFramework.PropertyChangedBase` uses `NotifyOfPropertyChange`

### [Catel](http://catel.codeplex.com/)
 
 * For `Catel.Data.DataObjectBase` uses `RaisePropertyChanged`
 * For `Catel.Data.ObservableObject` uses `RaisePropertyChanged`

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

### [Windows Phone Essentials](http://wp7essentials.codeplex.com/)

 * For `WindowsPhoneEssentials.ComponentModel.NotifyPropertyChanged` uses `OnPropertyChanged`