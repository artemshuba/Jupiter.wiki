Jupiter was built for use with MVVM pattern. It is not necessary, but without this Jupiter is basically useless.

# ViewModel
There is a ViewModelBase class which is base class for all of your ViewModels. It contains all necessary stuff for binding, commands and navigation.

#### Here is a minimal sample of ViewModel:
````csharp
public class MainViewModel : ViewModelBase
{
        private string _title;

        #region Commands

        public DelegateCommand DoActionCommand { get; private set; }

        public DelegateCommand<object> GoToSecondPageCommand { get; private set; }

        #endregion

        public string Title
        {
            get { return _title; }
            set { Set(ref _title, value); }
        }

        protected override void InitializeCommands()
        {
            DoActionCommand = new DelegateCommand(() =>
            {
                Title = "Hey, it's Jupiter app!";
            });

            GoToSecondPageCommand = new DelegateCommand<object>(parameter =>
            {
                NavigationService.Navigate(typeof(SecondPage), parameter);
            });
        }
    }
````

**Set**

You should use Set method in your properties to update and values and notify UI about changes. This method calls PropertyChanged event inside.

This method also checks if the new value differs from the old one and returns true if it does. So if you need to call some code only if property has changed you can use it like this:

````csharp
public string Title
{
   get { return _title; }
   set 
   { 
       if (Set(ref _title, value))
           IsSaveButtonEnabled = true; //enable button only if title was changed
   }
}
````


**DelegateCommand**

Jupiter provides `DelegateCommand` and `DelegateCommand<T>` classes to implement commands.

**InitializeCommands method**

This is a place where commands should be initialized. It will be called automatially on ViewModel creation.

**Navigation**

There is a NavigationService provided to each ViewModel to navigate between pages. You can pass any objects as a parameter to target page. If you want to prevent navigating back (for example you are navigating from the Login page to the Main page) you can use `clearHistory: true` param of Navigate method.

Sometimes you may need to access to NavigationService globally. You can use `JupiterApp.Current.NavigationService` property for this.
