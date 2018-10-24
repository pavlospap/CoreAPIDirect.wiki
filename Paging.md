In case of a GET request, when we want to get all the resources:

*https://www.example.com/api/schools/1/students*

the library supports ***Paging***. That depends on the [PageSize](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#pagesize) and [MaxPageSize](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#maxpagesize) options, or the [PageSize](https://github.com/pavlospap/CoreAPIDirect/wiki/Query-string#pagesize) and [PageNumber](https://github.com/pavlospap/CoreAPIDirect/wiki/Query-string#pagenumber) query string parameters. In the following example, we request the second page of the students. The [PageSize](https://github.com/pavlospap/CoreAPIDirect/wiki/Usage#pagesize) will have it's default value:

*https://www.example.com/api/schools/1/students?pagenumber=2*

The response contains the ***X-Paging*** header (which is in JSON format), and contains information about the total number of the records, the page size, the total number of pages, the current page, the previous page's URL, and the next page's URL. Those URLs contain all the query string parameters of the initial request.

So, for the following request:

*https://www.example.com/api/schools/1/students?validateroute=true&validatequerystring=true&relateddatalevel=0&pagenumber=2&pagesize=2&search=ar&fields=firstname,lastname&sort=lastname%252B&filter=firstname%2520like%2520Mar%2520or%2520lastname%2520like%2520Mar*

the *X-Paging* header would look like this:

```json
{
   "totalCount":6,
   "pageSize":2,
   "currentPage":2,
   "totalPages":3,
   "previousPageUrl":"https://www.example.com/api/schools/1/students?validateRoute=True&validateQueryString=True&relatedDataLevel=0&pageNumber=1&pageSize=2&caseSensitiveSearch=False&search=ar&fields=firstname,lastname&sort=lastname%252B&filter=firstname%2520like%2520Mar%2520or%2520lastname%2520like%2520Mar",
   "nextPageUrl":"https://www.example.com/api/schools/1/students?validateRoute=True&validateQueryString=True&relatedDataLevel=0&pageNumber=3&pageSize=2&caseSensitiveSearch=False&search=ar&fields=firstname,lastname&sort=lastname%252B&filter=firstname%2520like%2520Mar%2520or%2520lastname%2520like%2520Mar"
}
```
>*The operators in the query string parameters are double encoded.*