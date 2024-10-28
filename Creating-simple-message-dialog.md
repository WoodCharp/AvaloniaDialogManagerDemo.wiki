# Creating simple message dialog

In this example we are goin to make simple message dialog.

## Creating new dialog

Create new view model to ViewModels folder.

```C#
using CommunityToolkit.Mvvm.ComponentModel;

namespace AvaloniaDialogManagerDemo.ViewModels
{
    public partial class DialogMessageViewModel : DialogViewModelBase
    {
        [ObservableProperty]
        private string message;

        public DialogMessageViewModel(string msg)
        {
            message = msg;
        }

        public override void ButtonPressed(string button)
        {
            Result = new DialogResult(button);
        }
    }
}
```

Next create new view to Views folder.

```AXML
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
             xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
             mc:Ignorable="d" x:Class="AvaloniaDialogManagerDemo.Views.DialogMessageView"
             xmlns:vm="using:AvaloniaDialogManagerDemo.ViewModels"
             x:DataType="vm:DialogMessageViewModel">
  
  <TextBlock Text="{Binding Message}" HorizontalAlignment="Center" VerticalAlignment="Center" TextWrapping="Wrap"/>
  
</UserControl>
```

## Using the dialog

```C#
DialogResult result = await DialogManager.ShowDialog(new DialogMessageViewModel("Message content"), "Message title", ["Yes", "No", "Cancel"]);

if(result.ButtonPressed == "Yes")
{
    //Do something
}
else if(result.ButtonPressed == "No")
{
    //Do something different
}
```