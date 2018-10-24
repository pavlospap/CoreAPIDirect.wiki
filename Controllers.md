* [Inheritance](https://github.com/pavlospap/CoreAPIDirect/wiki/Controllers#inheritance)
* [Controllers with DTOs](https://github.com/pavlospap/CoreAPIDirect/wiki/Controllers#controllers-with-dtos)
  * [Mapping](https://github.com/pavlospap/CoreAPIDirect/wiki/Controllers#mapping)
* [Controllers without DTOs](https://github.com/pavlospap/CoreAPIDirect/wiki/Controllers#controllers-without-dtos)
* [Routing](https://github.com/pavlospap/CoreAPIDirect/wiki/Controllers#routing)
  * [Use entity names in singular](https://github.com/pavlospap/CoreAPIDirect/wiki/Controllers#use-entity-names-in-singular)
* [Relationships](https://github.com/pavlospap/CoreAPIDirect/wiki/Controllers#relationships)
  * [Foreign keys](https://github.com/pavlospap/CoreAPIDirect/wiki/Controllers#foreign-keys)
* [Repositories](https://github.com/pavlospap/CoreAPIDirect/wiki/Controllers#repositories)
* [Custom actions](https://github.com/pavlospap/CoreAPIDirect/wiki/Controllers#custom-actions)
  * [Action helpers](https://github.com/pavlospap/CoreAPIDirect/wiki/Controllers#action-helpers)
* [Logging](https://github.com/pavlospap/CoreAPIDirect/wiki/Controllers#logging)
## Inheritance
Every controller class must inherit a base controller class. There are two types of base controller classes. One that supports DTOs:
```csharp
public abstract class ControllerApi<TKey, TEntity, TOutDto, TInDto>
```
and one that does not:
```csharp
public abstract class ControllerApi<TKey, TEntity>
```
## Controllers with DTOs
When you use a controller that supports DTOs, then you need to specify the entity's primary key type *(TKey)*, the entity type *(TEntity)*, the DTO type for a GET request *(TOutDto)* and the DTO type for a POST, PUT or PATCH request *(TInDto)*:
```csharp
public class SchoolsController : ControllerApi<int, School, SchoolOutDto, SchoolInDto>
```
You can create base controller classes, if you want, to share functionality between your controllers:
```csharp
public abstract class ControllerBase<TKey, TEntity, TOutDto, TInDto> : ControllerApi<TKey, TEntity, TOutDto, TInDto>
```
```csharp
public class LessonsController : ControllerBase<string, Lesson, LessonOutDto, LessonInDto>
```
Or, in case you don't want to define the entity's primary key type for every controller:
```csharp
public abstract class ControllerBase<TEntity, TOutDto, TInDto> : ControllerBase<int, TEntity, TOutDto, TInDto>
```
```csharp
public class StudentsController : ControllerBase<Student, StudentOutDto, StudentInDto>
```
#### Mapping
When you use a controller with DTOs, you need to take care of the mapping between entities and DTOs, by creating a service that implements the ```CoreApiDirect.Mapping.IApiMapper``` interface. The below implementation uses, internally, the ```AutoMapper.IMapper``` interface:
```csharp
internal class ApiMapper : IApiMapper
{
    private readonly IMapper _mapper;

    public ApiMapper(IMapper mapper)
    {
        _mapper = mapper;
    }

    public TDestination Map<TDestination>(object source)
    {
        return _mapper.Map<TDestination>(source);
    }

    public void Map<TSource, TDestination>(TSource source, TDestination destination)
    {
        _mapper.Map(source, destination);
    }
}
```
Then, you need to add this service in the ```ConfigureServices``` method:
```csharp
services.AddScoped<IApiMapper, ApiMapper>();
```
## Controllers without DTOs
When you use a controller that does not support DTOs, then you need to specify the entity's primary key type *(TKey)* and the entity type *(TEntity)*:
```csharp
public class LogEventsController : ControllerApi<int, LogEvent>
```
You can create base controller classes, if you want, to share functionality between your controllers:
```csharp
public abstract class ControllerBase<TKey, TEntity> : ControllerApi<TKey, TEntity>
```
```csharp
public class LogDetailController : ControllerBase<int, LogDetail>
```
Or, in case you don't want to define the entity's primary key type for every controller:
```csharp
public abstract class ControllerBase<TEntity> : ControllerBase<int, TEntity>
```
```csharp
public class SystemInfoController : ControllerBase<SystemInfo>
```
## Routing
You must add an attribute of type ```CoreApiDirect.Controllers.ApiRouteAttribute``` to every controller, in order for that controller's route to be generated. In the attribute's constructor you must add all the entity types that will be used, in sequence:
```csharp
[ApiRoute(typeof(School), typeof(Lesson), typeof(Book))]
public class BooksController : ControllerApi<int, Book, BookOutDto, BookInDto>
```
In the above example, the generated route (when the default value of the [RoutePrefix](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#routeprefix) option is used) would be:
```
"api/schools/{schoolid}/lessons/{lessonid}/books"
```
#### Use entity names in singular
If you want an entity's name to be used in singular you need to use the attribute ```CoreApiDirect.Entities.SingularUrlAttribute```, like it is shown [here](https://github.com/pavlospap/CoreAPIDirect/wiki/Entities#singularurlattribute). In that case, for the below example:
```csharp
[ApiRoute(typeof(School), typeof(Student), typeof(ContactInfo))]
public class ContactInfoController : ControllerApi<int, ContactInfo, ContactInfoOutDto, ContactInfoInDto>
```
the generated route would be:
```
"api/schools/{schoolid}/students/{studentid}/contactinfo"
```
## Relationships
Currently, the library supports two kinds of relationships:

* ***One to Many***

  For example, ```School``` -> ```Student```:

  *https://www.example.com/api/schools/1/students*
* ***One to One***

  For example, ```Student``` -> ```ContactInfo```:

  *https://www.example.com/api/schools/1/students/1/contactinfo*

#### Foreign keys
The library will fill every foreign key that is needed in a POST request. In the following example:

  *https://www.example.com/api/schools/1/students*

with a request body like this:
```json
{
   "firstName":"Lisa",
   "lastName":"Clark",
   "dateOfBirth":"11/11/1999"
}
```
the property:
```csharp
public int SchoolId { get; set; }
```
of the ```Student``` entity
will be given the value ```1``` from the route.
## Repositories
The library adds a repository service for every [entity](https://github.com/pavlospap/CoreAPIDirect/wiki/Entities), by implementing the ```CoreApiDirect.Repositories.IRepository<TEntity, TKey, TDbContext>``` interface. The service's implementation class inherits the ```CoreApiDirect.Repositories.Repository<TEntity, TKey, TDbContext>``` class.
>*To generate the repository services, the library will collect every entity, wherever it is, as long as it is somewhere under the root path.*

You can create your own repository services, with custom behaviour implemented, like the example below, providing the entity type, the entity's primary key type and the data context's type:
```csharp
public interface ISchoolsRepository : IRepository<School, int>
{
    Task<int> GetStudentNumber(int schoolId);
}
```
```csharp
public class SchoolsRepository : Repository<School, int, AppDbContext>, ISchoolsRepository
{
    private readonly AppDbContext _dbContext;

    public SchoolsRepository(AppDbContext dbContext)
        : base(dbContext)
    {
        _dbContext = dbContext;
    }

    public async Task<int> GetStudentNumber(int schoolId)
    {
        var school = await _dbContext.Set<School>().Include(p => p.Students).FirstOrDefaultAsync(p => p.Id == schoolId);
        return await Task.FromResult(school.Students.Count());
    }
}
```
## Custom actions
You can add custom actions to your controllers. In the bellow example, we create a custom action, making use of our own repository service, which is injected in the constructor:
```csharp
[ApiRoute(typeof(School))]
public class SchoolsController : ControllerApi<int, School, SchoolOutDto, SchoolInDto>
{
    private readonly ISchoolsRepository _schoolsRepository;

    public SchoolsController(ISchoolsRepository schoolsRepository)
    {
        _schoolsRepository = schoolsRepository;
    }

    [HttpGet("{id}/studentnum")]
    public async Task<IActionResult> GetStudentNumber(int id)
    {
        int number = await _schoolsRepository.GetStudentNumber(id);
        return Ok(ResponseBuilder.AddData(new { number }).Build());
    }
}
```
#### Action helpers
To help you, with your custom actions, the base controllers provide some useful properties:
* You can build your responses using the:
  ```csharp
  protected IResponseBuilder ResponseBuilder
  ```
  >*This will be the default response builder, unless you have set a different implementation in the [ResponseBuilderType](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#responsebuildertype) option.*
* You can manipulate your data storage objects using the provided repository:
  ```csharp
  protected IRepository<TEntity, TKey> Repository
  ```
* In case you use DTOs in your controllers, you can use the mapper service that you added, as shown on the [Mapping](https://github.com/pavlospap/CoreAPIDirect/wiki/Controllers#mapping) section:
  ```csharp
  protected IApiMapper ApiMapper
  ```
* You can access the library options:
  ```csharp
  protected CoreOptions Options
  ```
## Logging
All the models that are sent, and the data that are being returned from the HTTP requests, can be logged, depending on the value of the [LogData](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#logdata) option.

You can log anything, inside a controller, using one of the following, provided by the base controllers, methods. In case the data you want to log is not of the type ```string```, it will be logged with a JSON format.
```csharp
protected void LogTrace(object data)
```
```csharp
protected void LogDebug(object data)
```
```csharp
protected void LogInformation(object data)
```
```csharp
protected void LogWarning(object data)
```
```csharp
protected void LogError(object data)
```
```csharp
protected void LogCritical(object data)
```