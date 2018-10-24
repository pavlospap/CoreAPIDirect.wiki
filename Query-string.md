* [Query string parameters](https://github.com/pavlospap/CoreAPIDirect/wiki/Query-string#query-string-parameters)
  * [ValidateRoute](https://github.com/pavlospap/CoreAPIDirect/wiki/Query-string#validateroute)
  * [ValidateQueryString](https://github.com/pavlospap/CoreAPIDirect/wiki/Query-string#validatequerystring)
  * [RelatedDataLevel](https://github.com/pavlospap/CoreAPIDirect/wiki/Query-string#relateddatalevel)
  * [PageSize](https://github.com/pavlospap/CoreAPIDirect/wiki/Query-string#pagesize)
  * [PageNumber](https://github.com/pavlospap/CoreAPIDirect/wiki/Query-string#pagenumber)
  * [CaseSensitiveSearch](https://github.com/pavlospap/CoreAPIDirect/wiki/Query-string#casesensitivesearch)
  * [QueryParams](https://github.com/pavlospap/CoreAPIDirect/wiki/Query-string#queryparams)
    * [Search](https://github.com/pavlospap/CoreAPIDirect/wiki/Query-string#search)
    * [Fields](https://github.com/pavlospap/CoreAPIDirect/wiki/Query-string#fields)
    * [Sort](https://github.com/pavlospap/CoreAPIDirect/wiki/Query-string#sort)
    * [Filter](https://github.com/pavlospap/CoreAPIDirect/wiki/Query-string#filter)
      * [Comparison operators](https://github.com/pavlospap/CoreAPIDirect/wiki/Query-string#comparison-operators)
      * [Logical operators](https://github.com/pavlospap/CoreAPIDirect/wiki/Query-string#logical-operators)
## Query string parameters
These are the parameters that we set in the URL's query string, in order to override the options, to search, sort or filter the data and, generally, to manipulate, in any way, our results.

>***Remember**. Every parameter and every field, that are used in the URL's query string, are **case-insensitive**. From that rule are excluded, obviously, any filter values*.

The ```CoreApiDirect.Url.QueryString``` class has the following properties:
#### *ValidateRoute*
Overrides the value of the [ValidateRoute](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#validateroute) option:

*https://www.example.com/api/schools/1/students/1?validateroute=true*
#### *ValidateQueryString*
Overrides the value of the [ValidateQueryString](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#validatequerystring) option:

*https://www.example.com/api/schools/1/students?validatequerystring=true*
#### *RelatedDataLevel*
Overrides the value of the [RelatedDataLevel](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#relateddatalevel) option:

*https://www.example.com/api/schools/1?relateddatalevel=1*
#### *PageSize*
Overrides the value of the [PageSize](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#pagesize) option:

*https://www.example.com/api/schools/1/students?pagesize=5*
#### *PageNumber*
The default value is ```1```. It indicates the index of the page, that will be returned from a GET request:

*https://www.example.com/api/schools/1/students?pagenumber=2*
>*The minimum value is ```1```. That means that, if you put a value less than ```1```, the library will use the value ```1``` instead.*
#### *CaseSensitiveSearch*
Overrides the value of the [CaseSensitiveSearch](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#casesensitivesearch) option:

*https://www.example.com/api/schools?casesensitivesearch=true*
#### *QueryParams*
The ```CoreApiDirect.Query.Parameters.QueryParams``` class has the following properties:
* #### *Search*
  The default value is ```null```. It indicates the keyword that will be used to search the resources, [case-sensitive](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#casesensitivesearch) or not, based on the properties that contain the [SearchKeyAttribute](https://github.com/pavlospap/CoreAPIDirect/wiki/Entities#searchkeyattribute):
  
  *https://www.example.com/api/schools?search=pennsylvania*

  >*The search is, always, performed on the resource, not on the resource's related data.*
* #### *Fields*
  Indicates the fields that will be included in the query, that will be executed in the database, and the response's payload.

  If this parameter is present, the value of the [RelatedDataLevel](https://github.com/pavlospap/CoreAPIDirect/wiki/Query-string#relateddatalevel) is nonessential, since the returned data, including the related, are depended on the parameter's value. If the parameter is not present, all the resource's fields will be returned and, possibly, some of the resource's related data, according to the [RelatedDataLevel](https://github.com/pavlospap/CoreAPIDirect/wiki/Query-string#relateddatalevel) value.

  >*Using the **Fields** parameter, means that we get only the fields that are, explicitly, specified in the parameter, and nothing else.*

  When we want to get some resource fields, like the school ```Name``` and the ```YearOfEstablishment```, we need to do something like this:

  *https://www.example.com/api/schools?fields=name,yearofestablishment*

  If we want to get some fields from the resource's related data, for example, if we want to get the ```Name``` of the school's lessons, and the lesson's books, we need to do the following:

  *https://www.example.com/api/schools?fields=lessons.name,lessons.books.name*

  Finally, when we want to get every field from the school's lessons, including all the lesson's related data, we need to do this:

  *https://www.example.com/api/schools?fields=lessons.**

  >*Not using the **Fields** parameter is not the same as setting ```fields=*```. In the first case the amount of the related data returned depends on the **RelatedDataLevel** value. In the second case **all** the related data will be returned.*
* #### *Sort*
  Indicates the way the data will be sorted in the query, that will be executed in the database.

  >*The operators, ascending (+) and descending (-), must be double encoded and positioned **after** the field.*

  When we want to sort the data according to a resource's field, like the school ```Name```, we need to do something like this:

  *https://www.example.com/api/schools?sort=name%252B*

  If we want to sort some resource's related data, for example, the school's lessons according to the ```Name``` property, we need to do the folowing:

  *https://www.example.com/api/schools?sort=lessons.name%252D*

  You can add as many sort rules as you like, for different resources:

  *https://www.example.com/api/schools?sort=lessons.name%252B,lessons.books.name%252D*

  or for the same one:

  *https://www.example.com/api/schools?sort=students.firstname%252B,students.lastname%252D*

  >*In the last example the sort rules are applied in the same order that they are specified. That means that we are going to get the school students sorted in ascending order by their ```FirstName``` and, then, in descending order by their ```LastName```.*

* #### *Filter*
  Indicates the conditions that will be included in the WHERE clause of the query, that will be executed in the database.

  When we want to filter the resources with one of it's own properties, we just need to use that property in the filter.

  Sometimes, we want to filter our resources by their related data. For example, when we want to get all the schools that have a student with the ```FirstName``` equal to ```"Mark"```, we need to use the field ```students.firstname``` in our filter. Keep in mind that, in that case, we filter the schools, not the students. That means that the result **will not contain** all the schools, but it **will contain** all the students for every school returned.

  On the other hand, when we want to filter the resource's related data, then we need to set the field, in our filter, in a, slightly, different way. For the above example, that would mean that we want to get only the school's students with the ```FirstName``` equal to ```"Mark"```. So, we need to set the filter with the field ```students!.firstname```. The difference here is the use of the exclamation mark (!). That way we are filtering the students, not the schools. The result, now, **will contain** all the schools, but **only** the school students that meet the filter we set.

  So, the use of the field ```lessons.books.name``` means that we want to filter the schools by the name of the school's lesson books, but the use of the field ```lessons.books!.name``` means that we want to get all the schools and we will filter only the books by their ```Name```.

  >*Remember that all the filter operators must be double encoded.*

  * #### *Comparison operators*
    Having all that in mind, below are some examples for every comparison operator available.
    >*Beware that some of the operators include empty spaces. You should use them exactly as they appear inside the parentheses below.*

    * ***Equal*** *(=)*

      Get the schools where the ```YearOfEstablishment``` is equal to ```1891```:

      *https://www.example.com/api/schools?filter=yearofestablishment%253D1891*

      Get the schools that have a lesson with the name ```Chemistry```:

      *https://www.example.com/api/schools?filter=lessons.name%253DChemistry*

      Get all the schools but only the lessons with the name ```Chemistry```:

      *https://www.example.com/api/schools?filter=lessons!.name%253DChemistry*
    * ***Not Equal*** *(<>)*

      Get the schools where the ```YearOfEstablishment``` is not equal to ```1891```:

      *https://www.example.com/api/schools?filter=yearofestablishment%253C%253E1891*
    * ***Greater*** *(>)*

      Get the schools where the ```YearOfEstablishment``` is greater than ```1851```:

      *https://www.example.com/api/schools?filter=yearofestablishment%253E1851*
    * ***Greater Or Equal*** *(>=)*

      Get the schools where the ```YearOfEstablishment``` is greater or equal to ```1851```:

      *https://www.example.com/api/schools?filter=yearofestablishment%253E%253D1851*
    * ***Less*** *(<)*

      Get the schools where the ```YearOfEstablishment``` is less than ```1891```:

      *https://www.example.com/api/schools?filter=yearofestablishment%253C1891*
    * ***Less Or Equal*** *(<=)*

      Get the schools where the ```YearOfEstablishment``` is less or equal to ```1891```:

      *https://www.example.com/api/schools?filter=yearofestablishment%253C%253D1891*
    * ***Like*** *( like )*

      Get the schools where the ```Name``` is like ```"University"```:

      *https://www.example.com/api/schools?filter=name%2520like%2520University*
    * ***Not Like*** *( not like )*

      Get the schools where the ```Name``` is not like ```"University"```:

      *https://www.example.com/api/schools?filter=name%2520not%2520like%2520University*
    * ***Null*** *( null )*

      Get the schools where the ```YearOfEstablishment``` is ```null```:

      *https://www.example.com/api/schools?filter=yearofestablishment%2520null%2520*
    * ***Not Null*** *( not null )*

      Get the schools where the ```YearOfEstablishment``` is not ```null```:

      *https://www.example.com/api/schools?filter=yearofestablishment%2520not%2520null%2520*
    * ***In*** *( in )*

      Get the schools where the ```YearOfEstablishment``` is in ```[1851, 1891]```:

      *https://www.example.com/api/schools?filter=yearofestablishment%2520in%25201851%252C1891*

      >*The values must be separated with commas (,) which are, also, double encoded.*

    * ***Not In*** *( not in )*

      Get the schools where the ```YearOfEstablishment``` is not in ```[1851, 1891]```:

      *https://www.example.com/api/schools?filter=yearofestablishment%2520not%2520in%25201851%252C1891*

      >*The values must be separated with commas (,) which are, also, double encoded.*
  * #### *Logical operators*
    We can combine any comparison operator with the use of, one or more, logical operators.
    * ***And*** *( and )*

      Get the schools where the ```YearOfEstablishment``` is not equal to ```1851``` and, also, not equal to ```1891```:

      *https://www.example.com/api/schools?filter=yearofestablishment%253C%253E1851%2520and%2520yearofestablishment%253C%253E1891*
    * ***Or*** *( or )*

      Get the schools where the ```YearOfEstablishment``` is equal to ```1851``` , or equal to ```1891```:

      *https://www.example.com/api/schools?filter=yearofestablishment%253D1851%2520or%2520yearofestablishment%253D1891*