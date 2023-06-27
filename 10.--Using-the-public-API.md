**Workgroups and projects** can also be accessed with the **public API**. The documentation for the 
*iGrafx P360 Live Mining API* can be found  [here](https://public-api.logpickr.com).

To do so, we use ``curl``.

For instance, we can use the `GET` HTTP method to access the list of available projects:
````commandline
curl -X GET "http://localhost:8080/pub/projects" -H "accept: application/json"
````

With the same method, we can **access** a project graph model:
````commandline
curl -X GET "http://localhost:8080/pub/project/<Your Project ID>/graph" -H "accept: application/json" 
````

In a similar manner, the projects' **datasources** are returned by:
````commandline
curl -X GET "http://localhost:8080/pub/datasources?id=<Your Project ID>" -H "accept: application/json"
````

Furthermore, with the HTTP method `POST`, several actions can be done.

The project's **column mapping** cant be posted:
````commandline
curl -X POST "http://localhost:8080/pub/project/<Your Project ID>/column-mapping" -H "accept: */*" -H "Content-Type: application/json" -d "{\"fileStructure\":{\"charset\":\"UTF-8\",\"delimiter\":\";\",\"quoteChar\":\"\\\"\",\"escapeChar\":\"\\\\\",\"eolChar\":\"\\\\",\"header\":true,\"commentChar\":\"#\",\"fileType\":\"csv\",\"sheetName\":\"string\"},\"columnMapping\":{\"caseIdMapping\":{\"columnIndex\":0},\"activityMapping\":{\"columnIndex\":0},\"timeMappings\":[{\"columnIndex\":0,\"format\":\"string\"}],\"dimensionsMappings\":[{\"name\":\"Activity\",\"columnIndex\":0,\"isCaseScope\":true,\"aggregation\":\"FIRST\"}],\"metricsMappings\":[{\"name\":\"Activity\",\"columnIndex\":0,\"unit\":\"string\",\"isCaseScope\":true,\"aggregation\":\"FIRST\"}]}}"
````
Additionally, to **reset** all project data except it's name, description and user rights, we can use the subsequent `curl` command:
````commandline
curl -X POST "http://localhost:8080/pub/project/<Your Project ID>/reset" -H "accept: */*"
````
Finally, `DELETE` methods can be used.

For instance, we can use that method to **stop** the train task for a project:
````commandline
curl -X DELETE "http://localhost:8080/pub/train/<Your Project ID>" -H "accept: */*"
````