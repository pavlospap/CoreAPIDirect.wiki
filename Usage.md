* [Using default options](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#using-default-options)
* [Configuring options](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#configuring-options)
* [Options](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#options)
  * [RoutePrefix](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#routeprefix)
  * [ValidateRoute](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#validateroute)
  * [ValidateQueryString](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#validatequerystring)
  * [RelatedDataLevel](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#relateddatalevel)
  * [PageSize](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#pagesize)
  * [MaxPageSize](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#maxpagesize)
  * [ResponseBuilderType](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#responsebuildertype)
  * [LogData](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#logdata)
  * [CaseSensitiveSearch](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#casesensitivesearch)
  * [KnownQueryStringParameters](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#knownquerystringparameters)
## Using default options
You can add the library service in the ```ConfigureServices``` method, without specifying any options. In that case, the default options will be used:
```csharp
services.AddCoreApiDirect();
```
## Configuring options
You can add the library service, and configure the options, at the same time:
```csharp
services.AddCoreApiDirect(options =>
{
    options.MaxPageSize = 25;
    options.PageSize = 15;
});
```
Or, you can configure the library's options first, and, then, add the service:
```csharp
services.Configure<CoreOptions>(options =>
{
    options.MaxPageSize = 25;
    options.PageSize = 15;
});

services.AddCoreApiDirect();
```
>*If you configure the options seperately from adding the service, like above, and you have set a different value for the [RoutePrefix](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#routeprefix) option than the default, you must add the service **after** configuring the options, in order, for your configuration, to work properly.*
## Options
The ```CoreApiDirect.Options.CoreOptions``` class has the following properties:
#### *RoutePrefix*
The default value is ```"api"```. This is the prefix for every API route:

*https://www.example.com/api/schools*

#### *ValidateRoute*
The default value is ```false```. It can be overridden, for a specific request, through the URL's query string:

*https://www.example.com/api/schools/1/students/1?validateroute=true*

It indicates whether the route is going to be validated. If the validation is active, there could be two kind of errors:

* First, when a parent resource does not exist. In the following example, the student with *Id = 1* exists, but the school with *Id = 999* does not:

  *https://www.example.com/api/schools/999/students/1*

* Second, when the resource does not belong to a parent resource. In the following example, both the school with *Id = 2* and the student with *Id = 1* exist, but the student with *Id = 1* does not belong to the school with *Id = 2*:

  *https://www.example.com/api/schools/2/students/1*

In case this option is ```false```, the above requests would return a ```404 NotFound``` response, for the student with *Id = 1*, without any details.
>*A route validation is always performed for a POST request, even if this option's value is ```false```.*
#### *ValidateQueryString*
The default value is ```false```. It can be overridden, for a specific request, through the URL's query string:

*https://www.example.com/api/schools/1/students?validatequerystring=true*

It indicates whether the URL query string is going to be validated. If the validation is active, there could be three kind of errors:

* First, when there is an invalid parameter in the URL's query string:

  *https://www.example.com/api/schools/1/students?invalidparameter=true*

* Second, when a parameter's format is invalid. For example, if the ascending operator (+) is placed *before* the field name:

  https://www.example.com/api/schools/1/students?sort=%252Bfirstname
  >*The operators in the URL's query string parameters, like the ascending operator (+) in the above example, must be double encoded.*

* Third, when a field name is invalid:

  *https://www.example.com/api/schools/1/students?fields=firstname,invalidfield*

In case this option is ```false```, the invalid parameters are being ignored.
#### *RelatedDataLevel*
The default value is ```0```. It can be overridden, for a specific request, through the URL's query string:

*https://www.example.com/api/schools/1?relateddatalevel=1*

It declares how many levels of the resource's related data will be included in the request's response. So, if the ```School``` entity has a collection of ```Lesson``` entities, and every ```Lesson``` entity has a collection of ```Book``` entities, then, if the value of this option is ```2```, the following request:

*https://www.example.com/api/schools/1*

will return the school with *Id = 1*, it's lessons, and, also, every lesson's books. If the value is ```0```, then, no related data will be included in the response.
>*The minimum value is ```0```. That means that, if you put a value less than ```0```, the library will use the value ```0``` instead.*

>*If the [Fields](https://github.com/pavlospap/CoreAPIDirect/wiki/Query-string#fields) parameter is present in the URL's query string, this option is nonessential.*
#### *PageSize*
The default value is ```10```. It can be overridden, for a specific request, through the URL's query string:

*https://www.example.com/api/schools/1/students?pagesize=5*

It indicates the number of records that will be returned from a GET request.
>*The minimum value is ```1```. That means that, if you put a value less than ```1```, the library will use the value ```1``` instead.*
#### *MaxPageSize*
The default value is ```20```. It indicates the greatest value that can be used for the paze size, in the [options](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#pagesize), or, in the URL's [query string](https://github.com/pavlospap/CoreAPIDirect/wiki/Query-string#pagesize). In the following example, the value ```100``` will be ignored and the value ```20``` (the default *MaxPageSize* value) will be used instead.

*https://www.example.com/api/schools/1/students?pagesize=100*

>*The minimum value is ```1```. That means that, if you put a value less than ```1```, the library will use the value ```1``` instead.*
#### *ResponseBuilderType*
The default value is the ```CoreApiDirect.Response.ResponseBuilder``` type. If you want another implementation for every request's response, then you need to implement the ```CoreApiDirect.Response.IResponseBuilder``` interface and set your implementation to this option.
>*If no impementation is defined, then an exception of type* ```System.InvalidOperationException``` *is thrown.*
#### *LogData*
The default value is ```true```. It indicates whether the library will log, at the debug level, the models sent, and the data returned from the HTTP requests.
#### *CaseSensitiveSearch*
The default value is ```false```. It can be overridden, for a specific request, through the URL's query string:

*https://www.example.com/api/schools?casesensitivesearch=true*

It indicates whether the [search](https://github.com/pavlospap/CoreAPIDirect/wiki/Query-string#search), that is performed through a URL query string parameter, is case-sensitive. In the following example, if the value is ```false```, the library will perform a case-insensitive search for the specified keyword:

*https://www.example.com/api/schools?search=pennsylvania*

>*Depending on the database server's settings, this option may be nonessential. If the server is set to execute case-insensitive queries, then the value of this option will have no effect.*
#### *KnownQueryStringParameters*
A list of strings, containing known query string parameters, so that, if the option [ValidateQueryString](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#validatequerystring) is ```true```, no errors will be caused. For example, we should add the ```"culture"``` parameter:

```csharp
services.AddCoreApiDirect(options =>
{
    options.KnownQueryStringParameters.Add("culture");
})
```
to avoid errors when we set, a different than the default, culture in the URL:

*https://www.example.com/api/schools?culture=el*

>*By default, this list is empty.*