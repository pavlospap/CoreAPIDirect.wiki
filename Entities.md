* [Inheritance](https://github.com/pavlospap/CoreAPIDirect/wiki/Entities#inheritance)
* [Key name convensions](https://github.com/pavlospap/CoreAPIDirect/wiki/Entities#key-name-convensions)
* [Primary key type](https://github.com/pavlospap/CoreAPIDirect/wiki/Entities#primary-key-type)
* [Attributes](https://github.com/pavlospap/CoreAPIDirect/wiki/Entities#attributes)
  * [SearchKeyAttribute](https://github.com/pavlospap/CoreAPIDirect/wiki/Entities#searchkeyattribute)
  * [SingularUrlAttribute](https://github.com/pavlospap/CoreAPIDirect/wiki/Entities#singularurlattribute)
## Inheritance
Every entity class must inherit the ```CoreApiDirect.Entities.Entity<TKey>``` class:
```csharp
public class School : Entity<int>
```
You can create base entity classes, if you want, to share properties, or functionality, between your entities:
```csharp
public abstract class EntityBase<TKey> : Entity<TKey>
```
```csharp
public class Lesson : EntityBase<string>
```
Or, in case you don't want to define the primary key type for every entity:
```csharp
public abstract class EntityBase : EntityBase<int>
```
```csharp
public class Student : EntityBase
```
## Key name convensions
The entity's primary key is defined in the ```CoreApiDirect.Entities.Entity<TKey>``` class and it's name is *Id*. Any foreign key must be named after the target entity name, plus the suffix *Id*:
```csharp
public int SchoolId { get; set; }
```
Also, the target entity must be defined as a property whose name is the target entity's name:
```csharp
public School School { get; set; }
```
>*If that property is missing, then an exception of type* ```System.InvalidOperationException``` *is thrown.*
## Primary key type
The entity's primary key type can be a ```string```, an ```int``` or, maybe, something else.
>*Different entities can have different primary key types.*
## Attributes
#### *SearchKeyAttribute*

For a property to be used as a [search](https://github.com/pavlospap/CoreAPIDirect/wiki/Query-string#search) key, when such is provided by the URL's query string:

*https://www.example.com/api/schools?search=university*

you need to add the ```CoreApiDirect.Entities.SearchKeyAttribute``` attribute to the property:
```csharp
[SearchKey]
public string Name { get; set; }
```
>*If you add this attribute to a non* ```string``` *property, then an exception of type* ```System.InvalidOperationException``` *is thrown.*
 #### *SingularUrlAttribute*

If you want the entity's name to be used in singular, when the route is [generated](https://github.com/pavlospap/CoreAPIDirect/wiki/Controllers#routing):

*https://www.example.com/api/schools/1/students/1/contactinfo*

you have to add, to the entity class, an attribute of the type ```CoreApiDirect.Entities.SingularUrlAttribute```:
```csharp
[SingularUrl]
public class ContactInfo : Entity<int>
```
>*You can learn more about this attribute [here](https://github.com/pavlospap/CoreAPIDirect/wiki/Controllers#use-entity-names-in-singular).*