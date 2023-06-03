The DialogService is used to create custom dialog windows (_pop-up window_) as either Modal or Non-Modal. Modal windows are ones that have a parent/owner window.

Check out our ***SampleDialogApp*** for implementation examples.

## How to Use

***WORK-IN-PROGRESS***

1. Create new View and ViewModel which inherits from `IDialogAware`
2. Register your dialog View and ViewModel with the Container
3. Call `.ShowDialog(...)`, DONE!

### Quick Start

This example is loosely based on our **SampleDialogApp**. You will need to create a new UserControl and ViewModel (_i.e. `MessageBoxView` and `MessageBoxViewModel`_).

Register your dialog View and ViewModel in your `App.axaml.cs`

```cs
using Prism.DryIoc;
using Prism.Ioc;

public partial class App : PrismApplication
{
  ...
  protected override void RegisterTypes(IContainerRegistry containerRegistry)
  {
    containerRegistry.Register<MainWindow>();
    containerRegistry.RegisterDialog<MessageBoxView, MessageBoxViewModel>();
  }
}
```

In your `View` you can optionally add a `Button` used for closing the dialog like an **OK** button.

```xml
<UserControl ...>
  <StackPanel>
    <Label Content="Hello, I'm a Dialog Box" />
    <Button Content="OK" Command="{Binding CmdResult}" />
  </StackPanel>
</UserControl>
```

## Coming Soon

* In PR #75, DialogService allows for an optional parent Window (owner of the dialog) to be passed it. By default, the main Window will be the owner.
* Make `Action<IDialogResult>` optional