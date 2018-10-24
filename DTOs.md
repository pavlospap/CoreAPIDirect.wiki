* [Usage](https://github.com/pavlospap/CoreAPIDirect/wiki/DTOs#usage)
* [Inheritance](https://github.com/pavlospap/CoreAPIDirect/wiki/DTOs#inheritance)
* [Key name convensions](https://github.com/pavlospap/CoreAPIDirect/wiki/DTOs#key-name-convensions)
* [Primary key type](https://github.com/pavlospap/CoreAPIDirect/wiki/DTOs#primary-key-type)
## Usage
The usage of DTOs is optional. You can find out more, about the DTOs, in the [Controllers](https://github.com/pavlospap/CoreAPIDirect/wiki/Controllers) section.
## Inheritance
Every DTO class, that is used in a GET method, must inherit the ```CoreApiDirect.Dto.OutDto<TKey>``` class:
```csharp
public class SchoolOutDto : OutDto<int>
```
>*DTO classes that are used in a POST, PUT or PATCH request, do not need to inherit any class.*

>*The rest of the current page documentation, is reffered in DTOs that are used in a GET request.*

You can create base DTO classes, if you want, to share properties between your DTOs:
```csharp
public abstract class OutDtoBase<TKey> : OutDto<TKey>
```
```csharp
public class LessonOutDto : OutDtoBase<string>
```
Or, in case you don't want to define the primary key type for every DTO:
```csharp
public abstract class OutDtoBase : OutDtoBase<int>
```
```csharp
public class StudentOutDto : OutDtoBase
```
## Key name convensions
The DTO's primary key is defined in the ```CoreApiDirect.Dto.OutDto<TKey>``` class and it's name is *Id*.
## Primary key type
The DTO's primary key can be a ```string```, an ```int``` or, maybe, something else.
>*Different DTOs can have different primary key types.*