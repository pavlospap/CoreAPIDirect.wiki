* [Flow steps](https://github.com/pavlospap/CoreAPIDirect/wiki/Flow#flow-steps)
* [Methods](https://github.com/pavlospap/CoreAPIDirect/wiki/Flow#methods)
* [Generic steps](https://github.com/pavlospap/CoreAPIDirect/wiki/Flow#generic-steps)
* [Specific steps](https://github.com/pavlospap/CoreAPIDirect/wiki/Flow#specific-steps)

The library supports the ability, in addition to [ASP.NET Core Filters](https://docs.microsoft.com/en-us/aspnet/core/mvc/controllers/filters), to apply custom business logic, before or after the actions of the [supported HTTP methods](https://github.com/pavlospap/CoreAPIDirect/wiki/HTTP-methods#supported-methods) are executed.
## Flow steps
In order to create flow steps, you need to create some classes, inheriting the following ones, depending on when you want to apply your logic, the HTTP method you are using and, in most cases, the usage of controllers [with DTOs](https://github.com/pavlospap/CoreAPIDirect/wiki/Controllers#controllers-with-dtos) or [without](https://github.com/pavlospap/CoreAPIDirect/wiki/Controllers#controllers-without-dtos):

* Before the deletion of an entity during a ```DELETE``` request:
  ```csharp
  public class FlowStepBeforeDelete<TEntity>
  ```
* Before the insertion of an entity during a ```POST``` request:
  * Using DTOs:
    ```csharp
    public class FlowStepBeforePost<TInDto, TEntity>
    ```
  * Without using DTOs:
    ```csharp
    public class FlowStepBeforePost<TEntity>
    ```
* Before the insertion or the update of an entity during a ```POST```, ```PUT``` or ```PATCH``` request:
  * Using DTOs:
    ```csharp
    public class FlowStepBeforeSave<TInDto, TEntity>
    ```
  * Without using DTOs:
    ```csharp
    public class FlowStepBeforeSave<TEntity>
    ```
* Before the update of an entity during a ```PUT``` or ```PATCH``` request:
  * Using DTOs:
    ```csharp
    public class FlowStepBeforeUpdate<TInDto, TEntity>
    ```
  * Without using DTOs:
    ```csharp
    public class FlowStepBeforeUpdate<TEntity>
    ```
* After the deletion of an entity during a ```DELETE``` request:
  ```csharp
  public class FlowStepAfterDelete<TEntity>
  ```
* After the insertion of an entity during a ```POST``` request:
  * Using DTOs:
    ```csharp
    public class FlowStepAfterPost<TInDto, TEntity>
    ```
  * Without using DTOs:
    ```csharp
    public class FlowStepAfterPost<TEntity>
    ```
* After the insertion or the update of an entity during a ```POST```, ```PUT``` or ```PATCH``` request:
  * Using DTOs:
    ```csharp
    public class FlowStepAfterSave<TInDto, TEntity>
    ```
  * Without using DTOs:
    ```csharp
    public class FlowStepAfterSave<TEntity>
    ```
* After the update of an entity during a ```PUT``` or ```PATCH``` request:
  * Using DTOs:
    ```csharp
    public class FlowStepAfterUpdate<TInDto, TEntity>
    ```
  * Without using DTOs:
    ```csharp
    public class FlowStepAfterUpdate<TEntity>
    ```
>*The library will collect every class you will create, wherever it is, as long as it is somewhere under the root path.*

>*Every flow step returns a ```Microsoft.AspNetCore.Mvc.IActionResult``` which, by default, is ```null```. When the result is not ```null```, it is used as the HTTP method's action result. Furthermore, if that step is executed **before** the HTTP method's actual action, and return a result which is not ```null```, it will cause the process to be stopped, before that action is executed.*
## Methods
In the flow step classes that support DTOs, you need to override the following method:
```csharp
public virtual async Task<IActionResult> ExecuteAsync(TInDto dto, TEntity entity)
```
>*The provided entity is, already, mapped with the DTO.*

For the flow step classes that does not support DTOs, you need to override the following method:
```csharp
public virtual async Task<IActionResult> ExecuteAsync(TEntity entity)
```
## Generic steps
You can create a flow step that applies some logic to all of your entities. For example, you may want to trim every ```string``` property value before the insertion or the update of an entity, both for your controllers that support DTOs:
```csharp
public class FlowStepBeforeSaveBase<TInDto, TEntity> : FlowStepBeforeSave<TInDto, TEntity>
{
    public override async Task<IActionResult> ExecuteAsync(TInDto dto, TEntity entity)
    {
        StringPropertyTrimmer.Trim(entity);
        return await base.ExecuteAsync(dto, entity);
    }
}
```
and for those who doesn't:
```csharp
public class FlowStepBeforeSaveBase<TEntity> : FlowStepBeforeSave<TEntity>
{
    public override async Task<IActionResult> ExecuteAsync(TEntity entity)
    {
        StringPropertyTrimmer.Trim(entity);
        return await base.ExecuteAsync(entity);
    }
}
```
>*The term **'generic step'** means **'a step for all'** and has nothing to do with the **C# Generics** concept.*
## Specific steps
You can create a flow step that applies some logic to a specific entity, like one with a controller that supports DTOs. For example, you can return a ```400 Bad Request``` status, with a message, when someone inserts or updates a ```School``` entity with a ```YearOfEstablishment``` property value less than ```1700```. You can achieve this by creating the following class:
```csharp
public class SchoolFlowStepBeforeSave : FlowStepBeforeSaveBase<SchoolInDto, School>
{
    private readonly IResponseBuilder _responseBuilder;
    private readonly IStringLocalizer<SharedResource> _localizer;

    public SchoolFlowStepBeforeSave(
        IResponseBuilder responseBuilder,
        IStringLocalizer<SharedResource> localizer)
    {
        _responseBuilder = responseBuilder;
        _localizer = localizer;
    }

    public override async Task<IActionResult> ExecuteAsync(SchoolInDto dto, School entity)
    {
        if (entity.YearOfEstablishment != null && entity.YearOfEstablishment < 1700)
        {
            return new BadRequestObjectResult(_responseBuilder.AddError(_localizer["YearOfEstablishmentError"]).Build());
        }

        return await base.ExecuteAsync(dto, entity);
    }
}
```
>*When you create both specific and generic steps like above, you need to take care of your classes's inheritance so that, both generic and specific steps, are applied. In the above scenario we need the ```SchoolFlowStepBeforeSave``` class to inherit our ```FlowStepBeforeSaveBase<SchoolInDto, School>``` class, and not the library's ```FlowStepBeforeSave<SchoolInDto, School>``` class, in order to achieve this. So, the specific flow step, which inherits the generic step, will be used for the ```School``` entity, and the generic flow step for all the others.*

Another example, this time for an entity with a controller that does not support DTOs, is the following, where we want the ```OS``` property value from the ```SystemInfo``` entity always to be saved with upper-case chars:
```csharp
public class SystemInfoFlowStepBeforeSave : FlowStepBeforeSaveBase<SystemInfo>
{
    public override async Task<IActionResult> ExecuteAsync(SystemInfo entity)
    {
        entity.OS = entity.OS.ToUpper();
        return await base.ExecuteAsync(entity);
    }
}
```
>*The ```SystemInfoFlowStepBeforeSave``` class should inherit our ```FlowStepBeforeSaveBase<SystemInfo>``` class, and not the library's ```FlowStepBeforeSave<SystemInfo>``` class, for the same reasons as the previous example.*