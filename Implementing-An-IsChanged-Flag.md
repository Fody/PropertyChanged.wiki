A common scenario around INotifyPropertyChanged is the use of an “IsChanged” flag. This could  be used to help decide if an object needs to be saved back to a database.
This can be done in the following way.

## A model class with a IsChanged property

    public class Person : INotifyPropertyChanged
    {
      public string Name { get; set; }
      public event PropertyChangedEventHandler PropertyChanged;
      public bool IsChanged { get; set; }
    }

## What gets compiled

    public class Person : INotifyPropertyChanged
    {
      string name;
      bool isChanged;
      public event PropertyChangedEventHandler PropertyChanged;

      public virtual void OnPropertyChanged(string propertyName)
      {
        var propertyChanged = PropertyChanged;
        if (propertyChanged != null)
        {
          propertyChanged(this, new PropertyChangedEventArgs(propertyName));
        }
      }

      public string Name
      {
        get { return name; }
        set
        {
          name = value;
          IsChanged = true;
          OnPropertyChanged("Name");
        }
      }

      public bool IsChanged 
      {
        get { return isChanged; }
        set
        {
          isChanged = value;
          OnPropertyChanged("IsChanged");
        }
      }
    }

You will notice that IsChanged is set to `true` inside the set of Name.

Note that after "saving/persisting" the object it is your responsibility to set the IsChanged property back to false.