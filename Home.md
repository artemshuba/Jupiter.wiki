# What is Jupiter?
Jupiter is a micro framework library that simplifies development of UWP apps. It is partly based on [Template10](https://github.com/Windows-XAML/Template10). Most of my personal Windows 10 apps (like [Meridian](https://www.microsoft.com/store/apps/9wzdncrdmsq3), [Colibri](https://www.microsoft.com/store/apps/9wzdncrdmspr), [Fit Diary](https://www.microsoft.com/store/apps/9nblggh0cfsh), [Moodflow](https://www.microsoft.com/store/apps/9wzdncrdmspm)) were built with this library.

**Why not just use Template10?**

Template10 is a great library but I found it too excessive for my projects. It contains many things that I never use but doesn't contains some things that I use very often.
Jupiter does not contain many features and controls from Template10. So if you need for example Hamburger Menu control you should better to use Template10.

# Getting started
How easy is to start building app with Jupiter?

1. Create new Universal Windows App project and add reference to Jupiter.
1. Make sure your App class from App.xaml and App.xaml.cs inherites JupiterApp class.
1. Replace everything in your App class with Start method. You can navigate to your Main page in this method.

#### Here is contents of the App.xaml.cs for minimal UWP Jupiter app:
````csharp
sealed partial class App : Jupiter.Application.JupiterApp
{
   public override void OnStart(StartKind startKind, IActivatedEventArgs args)
   {
      NavigationService.Navigate(typeof(MainPage));`
   }
}
````

That's it. Pretty simple, isn't it?

# NuGet package
Since currently I'm is the only one user of this library it's not published to NuGet yet. If there will be requests I will do it.