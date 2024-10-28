In this example we are goin to make dialog to show/edit information about some item.

## The item
Simple item containing ID, name, unit price, amount and measuring unit.

```C#
using CommunityToolkit.Mvvm.ComponentModel;
using System;

namespace AvaloniaDialogManagerDemo.Models
{
    public class ItemModel : ObservableObject
    {
        public string ID { get; }
        public string Name { get; set; }
        public double UnitPrice { get; set; }
        public double Amount { get; set; }
        public string MeasuringUnit { get; set; }

        public ItemModel(string name, double unitPrice, double amount, string measuringUnit)
        {
            ID = Guid.NewGuid().ToString();
            Name = name;
            UnitPrice = unitPrice;
            Amount = amount;
            MeasuringUnit = measuringUnit;
        }
    }
}
```

## Creating new dialog

Create new view model to ViewModels folder.

```C#
using AvaloniaDialogManagerDemo.Models;
using CommunityToolkit.Mvvm.ComponentModel;
using System.Threading.Tasks;

namespace AvaloniaDialogManagerDemo.ViewModels
{
    public partial class DialogItemViewModel : DialogViewModelBase
    {
        [ObservableProperty]
        private string name = "";
        [ObservableProperty]
        private double unitPrice = 0;
        [ObservableProperty]
        private double amount = 0;
        [ObservableProperty]
        private string measuringUnit = "";


        public DialogItemViewModel(ItemModel? item)
        {
            if (item != null)
            {
                name = item.Name;
                unitPrice = item.UnitPrice;
                amount = item.Amount;
                measuringUnit = item.MeasuringUnit;
            }
        }

        public override void ButtonPressed(string button)
        {
            if(button != "Cancel" && string.IsNullOrEmpty(Name) ||
                button != "Cancel" && string.IsNullOrEmpty(MeasuringUnit))
            {
                _ = FillAllFieldsMessage();
                return;
            }

            Result = new DialogResult(button, new ItemModel(Name, UnitPrice, Amount, MeasuringUnit));
        }

        private async Task FillAllFieldsMessage()
        {
            await DialogManager.ShowDialog(new DialogMessageViewModel("Fill all fields"), "Item", ["Ok"]);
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
             mc:Ignorable="d" x:Class="AvaloniaDialogManagerDemo.Views.DialogItemView"
             xmlns:vm="using:AvaloniaDialogManagerDemo.ViewModels"
             x:DataType="vm:DialogItemViewModel">

  <Grid RowDefinitions="Auto,Auto,Auto,Auto" ColumnDefinitions="120, 120" Margin="10">

    <Label Grid.Row="0" Grid.Column="0" Content="Name" Margin="5"/>
    <TextBox Grid.Row="0" Grid.Column="1" Text="{Binding Name}" Margin="5"/>

    <Label Grid.Row="1" Grid.Column="0" Content="Unit price" Margin="5"/>
    <NumericUpDown Grid.Row="1" Grid.Column="1" Value="{Binding UnitPrice}" Margin="5"/>

    <Label Grid.Row="2" Grid.Column="0" Content="Measuring unit" Margin="5"/>
    <TextBox Grid.Row="2" Grid.Column="1" Text="{Binding MeasuringUnit}" Margin="5"/>

    <Label Grid.Row="3" Grid.Column="0" Content="Amount" Margin="5"/>
    <NumericUpDown Grid.Row="3" Grid.Column="1" Value="{Binding Amount}" Margin="5"/>

  </Grid>
  
</UserControl>
```

## Using the dialog

```C#
var result = await DialogManager.ShowDialog(new DialogItemViewModel(null), "Create new item", ["Ok", "Cancel"]);
if (result.ButtonPressed == "Ok" && result.ReturningObject != null)
{
    ItemModel CreatedItem = (ItemModel)result.ReturningObject;
}
```