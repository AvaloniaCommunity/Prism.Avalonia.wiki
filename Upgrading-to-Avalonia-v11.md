**_Coming Soon!_**

This page will assist you with upgrading your application to the latest Avalonia v11, which is currently in preview.

## DataTemplates and DataTypes

This is a breaking change that affects your Views.

Developers must define the `DataType` property of the `DataTemplate` and `ItemTemplate` elements.


## Tips To Avoid Issues

### Use CompileBindings

When using [Compiled Bindings](https://docs.avaloniaui.net/docs/data-binding/compiledbindings) in your XAML, not only will your applications perform better, but it will also allow the compiler will throw an error immediately so that you do not get any surprises at runtime.

To allow all child nodes will inherit this property, so you can enable it in your root node and disable it for a specific child if needed. Below are the 3 key properties which must be set to use in this fashion.

1. `xmlns:vm="using:NAMESPACE.OF.VIEWMODEL"`
2. `x:CompileBindings="True"`
3. `x:DataType="vm:YOURVIEWMODEL"`

For more information, see the official documentation of Compiled Bindings to better assist your project's needs.

**Sample:**

```xml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:vm="using:SampleMvvmApp.ViewModels"
             xmlns:system="clr-namespace:System;assembly=mscorlib"
             x:Class="SampleMvvmApp.Views.DashboardView"
             x:CompileBindings="True"
             x:DataType="vm:DashboardViewModel">
```