#summary Supported Toolkits

= Introduction =

There are several toolkits for which the `EventInvokerName` is derived. For these toolkits it is not necessary to set the `EventInvokerNames` property of the `WeavingTask`.

*Note*: Any toolkit that exposes a string based event invoker can be supported by configuring *EventInvokerNames*. See WeavingTaskOptions.

= Details =

|| *Toolkit* || *Base Class* || *EventInvokerName used* ||
|| [http://caliburnmicro.codeplex.com/ Caliburn Micro] || Caliburn.Micro.PropertyChangedBase || NotifyOfPropertyChange ||
|| [http://caliburn.codeplex.com/ Caliburn] || Caliburn.PresentationFramework.PropertyChangedBase || NotifyOfPropertyChange ||
|| [http://catel.codeplex.com/ Catel] || See http://catelfody.codeplex.com/ ||  ||
|| [http://jounce.codeplex.com/ Jounce] || Jounce.Core.Model.BaseNotify || RaisePropertyChanged ||
|| [http://jounce.codeplex.com/ Jounce] || Jounce.Core.ViewModel.BaseViewModel || RaisePropertyChanged ||
|| [http://compositewpf.codeplex.com/ Prism] || Microsoft.Practices.Prism.ViewModel.NotificationObject || RaisePropertyChanged ||
|| [http://cinch.codeplex.com/ Cinch] || Cinch.ViewModelBase || NotifyPropertyChanged ||
|| [http://mvvmlight.codeplex.com/ MVVMLight] || GalaSoft.MvvmLight.ObservableObject || RaisePropertyChanged ||
|| [http://mvvmlight.codeplex.com/ MVVMLight] || GalaSoft.MvvmLight.ViewModelBase || RaisePropertyChanged ||
|| [http://wp7essentials.codeplex.com/ Windows Phone Essentials] || WindowsPhoneEssentials.ComponentModel.NotifyPropertyChanged || OnPropertyChanged ||