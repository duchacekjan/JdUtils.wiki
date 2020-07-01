# Extensions
Extensions helps with keep occuring codes when designing custom controls
## FindTemplatePart
Native search in control's template by name returns object. This extension adds extra check for correct type of found part and cast is to that type. If part is not found or is different type, extension returns null.
### Original:
```csharp
var part = Template.FindName("PART_Button", this) as Button;
```
### With extension:
```csharp
var part = this.FindTemplateName<Button>("PART_Button");
```
## FindName
Native search in control's components by name returns object. This extension adds extra check for correct type of found part and cast is to that type. If part is not found or is different type, extension returns null.
### Original:
```csharp
var part = FindName("TestButton", this) as Button;
```
### With extension:
```csharp
var part = this.FindName<Button>("TestButton");
```
## SetValueSafe
When designing custom control, often is neccessary access template parts which are assigned when OnApplyTemplate is invoked. If you try to access it before, all those elements can be null. Therefore it is necessary always checks if the part is not null before accessign its properties. This extension helps with this problem.
### Original:
```csharp
var part = Template.FindName("PART_Button", this) as Button;
if (part != null)
{
    part.Content = "NewContent";
}
```
### With extension:
```csharp
var part = this.FindTemplateName<Button>("PART_Button");
part.SetValueSafe(s => s.Content, "NewContent");
```

## IfNotNull
Extension executes method only when source object is not null. Practical use is when you want to assign event handler to part of the template.
### Original:
```csharp
var part = Template.FindName("PART_Button", this) as Button;
if (part != null)
{
    part.Click += OnPartButtonClick;
}
```
### With extension:
```csharp
this.FindTemplateName<Button>("PART_Button")
    .IfNotNull(button =>
    {
        button.Click += OnPartButtonClick;
    });
```
## AndIfNotNull
Extension executes method only when source object is not null. Practical use is when you want to assign event handler to part of the template.
This method is extends **[IfNotNull](https://github.com/duchacekjan/JdUtils/wiki/Examples#ifnotnull)** to support FluentAPI.
### Original:
```csharp
var part = Template.FindName("PART_Button", this) as Button;
if (part != null)
{
    part.Click += OnPartButtonClick;
}
```
### With extension:
```csharp
var part = this.FindTemplateName<Button>("PART_Button")
    .AndIfNotNull(button =>
    {
        button.Click += OnPartButtonClick;
    });
```
## ExecuteCmd
Extension safely executes ICommand.Execute method with checking for ICommand.CanExecute. Intended usage is for raising command from code behind.
### Original:
```csharp
//Without parameter
ICommand commandWithoutParameter;
if (commandWithoutParameter?.CanExecute(null) == true)
{
    commandWithoutParameter.Execute(null);
}
//With parameter
ICommand commandWithParameter;
var parameter = 0;
if (commandWithParameter?.CanExecute(parameter) == true)
{
    commandWithParameter.Execute(parameter);
}
```
### With extension:
```csharp
//Without parameter
ICommand commandWithoutParameter;
commandWithoutParamters.ExecuteCmd();
//With parameter
ICommand commandWithParameter;
var parameter = 0;
commandWithParameter.ExecuteCmd(parameter);
```