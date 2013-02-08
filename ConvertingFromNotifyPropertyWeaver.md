So recently [NotifyPropertyWeaver](https://github.com/SimonCropp/NotifyPropertyWeaver) was deprecated. The reason for this are as follows.

 * Too much duplicate code for me to between NotifyPropertyWeaver and PropertyChanged.Fody
 * Fody provide a much simple upgrade model
 * Fody has some performance improvements over NotifyPropertyWeaver. They were too complex to port into NotifyPropertyWeaver
 * Competing projects was confusing people approaching ILWeaving

So version 2.1.0.0 of NotifyPropertyWeaver now has a built in warning to say it is deprecated and to move over to using Fody+PropertyChanged. Here are the steps to do that conversion.

 1. Select all project with NotifyPropertyWeaver installed
 2. Disable NotifyPropertyWeaver. `Project > NotifyPropertyWeaver > Disable`
 3. Uninstall NotifyPropertyWeaver. `Tools > Options > Installed > NotifyPropertyWeaver > Uninstall`
 4. Install [Fody](http://visualstudiogallery.msdn.microsoft.com/074a2a26-d034-46f1-8fe1-0da97265eb7a). 
 5. Restart Visual Studio
 6. Select all project from step 1
 7. Enable Fody. `Project > Fody > Enable`
 8. Add the PropertyChanged nuget package. `Install-Package PropertyChanged.Fody`. See [Using the package manager console](http://docs.nuget.org/docs/start-here/using-the-package-manager-console) for more info. 

Feature conversion. There is (almost) a one-to-one mapping of features between NotifyPropertyWeaver and PropertyChanged. Have a look through the doco https://github.com/SimonCropp/PropertyChanged/wiki/_pages. 

If you have any problems/questions create an [issue](https://github.com/SimonCropp/PropertyChanged/issues) or contact me directly at simon.cropp@gmail.com or https://twitter.com/SimonCropp