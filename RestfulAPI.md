
| Common task    |      HTTP method (by path)      |  Status |
|----------|:-------------|:------:|
| Get metadata for a folder | GET /avi/v1/namespace/{path} | Implemented|
| Get metadata for a folder including  children | GET /avi/v1/namespace/{path}/?children=true | Implemented|
| Query locality of file | GET /avi/v1/namespace/{path}/?locality=true | Implemented|
| Move a file | Move file/folder to another directory | Implemented|
| Create a folder | POST /api/v1/namespace/{parent-path}/ | - |

Status: Implemented, Test, Production


###  Get metadata for a folder/file

Get metadata for a folder/file on dCache by path.


##### Prerequisites

The user must have granted read access to the specified item.


##### HTTP request

```

GET /avi/v1/namespace/{path}/k

```

#####  Request headers
####  
....



#####  Response headers
####  

```
HTTP/1.1 200 OK
Content-Type: application/json
```k
#####  Response message body
#### 

|name| Value |Description | Requirement |
|----------|:-------------|:------|:------|
| mtime  | String | Object modification |Optional|
| fileType  | String | object's type |Optional|
| creationTime  | String | Object creation |Optional|
| size  | String | Object size|Optional|


#####  Error Response 
###


* The user is not authorized 

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "401" |
| error  | String | "Permission denied" |


* Syntax error in the path

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "400" |
| error  | String | "Bad request" |

* The path does not exist


|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "404" |
| error  | String | "Not Found" |

* Internal Server Error

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "500" |
| error  | String | "internal Server Error" |



##### Example


Here are examples of how to get the metadata of a folder/file.

```

1. GET /api/vi/namespace/public/ HTTP/1.1

```
The following shows successful response:

```
< HTTP/1.1 200 OK
< Date: Mon, 27 Jun 2016 13:24:38 GMT
* Server dCache/2.17.0-SNAPSHOT is not blacklisted
< Server: dCache/2.17.0-SNAPSHOT
< Content-Type: application/json
< Access-Control-Allow-Origin: *
< Access-Control-Allow-Methods: GET, POST, DELETE, PUT
< Access-Control-Allow-Headers: Content-Type, Authorization
< Vary: Accept-Encoding
< Content-Length: 101
< 
{
  "mtime" : 1466677540191,
  "fileType" : "DIR",
  "creationTime" : 1466677540191,
  "size" : 512
}

```


###  Get metadata for a folder including children

Query metadata for the specified folder's children


##### Prerequisites

The user must have granted read access to the specified item.


##### HTTP request

```

```

1. GET /api/vi/namespace/public/

2. GET /api/vi/namespace/public/file1

3. GET /api/vi/namespace/public/?children=true

4. GET /api/vi/namespace/public/?locality=true


```
| Name    |     Value     |  Description |
|----------|:-------------|:------|
| children | boolean | When set to true supplies the contents of the folder. Set to false by default. |
| locality | boolean | When set to true returns locality of file (ONLINE/NEARLINE/ONlINE + NEARLINE). |



### Response


If successful, this method returns Json object containing metadata of the folder/file.

### Error response


Please check [Error Responses] section for more details about how errors are returned.

### More examples

1. Query metadata of a folder

curl -v  -u admin:dickerelch   http://localhost:3880/api/v1/namespace/public/

Response

```

< HTTP/1.1 200 OK
< Date: Mon, 27 Jun 2016 13:24:38 GMT
* Server dCache/2.17.0-SNAPSHOT is not blacklisted
< Server: dCache/2.17.0-SNAPSHOT
< Content-Type: application/json
< Access-Control-Allow-Origin: *
< Access-Control-Allow-Methods: GET, POST, DELETE, PUT
< Access-Control-Allow-Headers: Content-Type, Authorization
< Vary: Accept-Encoding
< Content-Length: 101
< 
{
  "mtime" : 1466677540191,
  "fileType" : "DIR",
  "creationTime" : 1466677540191,
  "size" : 512
}

```
2. Query metadata of a file

curl -v  -u admin:dickerelch   http://localhost:3880/api/v1/namespace/public/testFile1

```
< HTTP/1.1 200 OK
< Date: Mon, 27 Jun 2016 14:41:17 GMT
* Server dCache/2.17.0-SNAPSHOT is not blacklisted
< Server: dCache/2.17.0-SNAPSHOT
< Content-Type: application/json
< Access-Control-Allow-Origin: *
< Access-Control-Allow-Methods: GET, POST, DELETE, PUT
< Access-Control-Allow-Headers: Content-Type, Authorization
< Vary: Accept-Encoding
< Content-Length: 105
< 
{
  "mtime" : 1467036980970,
  "fileType" : "REGULAR",
  "creationTime" : 1467036965593,
  "size" : 378
}
```
 
3. ### List the children of a folder

curl -v  -u admin:dickerelch   http://localhost:3880/api/v1/namespace/public/\?children\=true
 
 ###
 ###
```

< HTTP/1.1 200 OK
< Date: Mon, 27 Jun 2016 14:16:24 GMT
* Server dCache/2.17.0-SNAPSHOT is not blacklisted
< Server: dCache/2.17.0-SNAPSHOT
< Content-Type: application/json
< Access-Control-Allow-Origin: *
< Access-Control-Allow-Methods: GET, POST, DELETE, PUT
< Access-Control-Allow-Headers: Content-Type, Authorization
< Vary: Accept-Encoding
< Content-Length: 3611
< 
{
  "children" : [ {
    "fileName" : "testFile1",
    "isUploading" : false,
    "mtime" : 1467036980970,
    "fileType" : "REGULAR",
    "creationTime" : 1467036965593,
    "size" : 378
  }, {
    "fileName" : "testFile2",
    "isUploading" : false,
    "mtime" : 1467036982178,
    "fileType" : "REGULAR",
    "creationTime" : 1467036982096,
    "size" : 378
  } ],
  "mtime" : 1467036983408,
  "fileType" : "DIR",
  "creationTime" : 1466677540191,
  "size" : 512
}   
```

4. ### Query locality of a file

curl -v  -u admin:dickerelch   http://localhost:3880/api/v1/namespace/public/\?locality\=true
 ### 
 ### 
```
< HTTP/1.1 200 OK
< Date: Mon, 27 Jun 2016 14:43:39 GMT
* Server dCache/2.17.0-SNAPSHOT is not blacklisted
< Server: dCache/2.17.0-SNAPSHOT
< Content-Type: application/json
< Access-Control-Allow-Origin: *
< Access-Control-Allow-Methods: GET, POST, DELETE, PUT
< Access-Control-Allow-Headers: Content-Type, Authorization
< Vary: Accept-Encoding
< Content-Length: 136
< 
{
  "fileLocality" : "NEARLINE",
  "mtime" : 1467036980970,
  "fileType" : "REGULAR",
  "creationTime" : 1467036965593,
  "size" : 378
* Connection #0 to host localhost left intact
}
```


# Move



# Create a new folder


Create a new folder in a specified parent item or parent path.


### Prerequisites

To create a folder, the user must have granted the app write access to the parent folder of the new folder.


### HTTP request


```

POST /api/v1/namespace/{parent-path}/

```


### Request body


In the request body, supply a JSON representation of a folder.




```

{

"name" : "folderName"

}

```


### Example


Here is an example of how to create a new folder.

```

POST /api/vi/namespace/{parent-path}

Content-Type: application/json

Accept: application/json


{

"name": "folderName"

"forceCreate": "true"

}

```


| Name   |    Value      |  Description |
|----------|:-------------|:------|
| name | String | Name of the folder to be created. |
| forceOption | String | When a folder with a matching name exists, two `forceCreate` are available: `rename` or `replace`. If `forceCreate` is not provide and the folder exists error message will be returned. |


### Response


If successful, this method returns Json object summarizing metadata of the folder.


```

HTTP/1.1 201 Created

Content-type: application/json

{

"name" : "folderName"

}

```


### Error response


Please check [Error Responses] section for more details about how errors are returned.



# Change locality of a file-copy (SRM)



### Prerequisites

??.


### HTTP request


```

POST /api/v1/qos/{parent-path}/

```


### Request body


In the request body, supply a JSON representation of a folder.


```

{

"locality" : "ONLINE",

"lifeTime" : "8000",

}

```


### Example


Here is an example of how to create a new folder.

```

POST /api/vi/namespace/{parent-path}

Content-Type: application/json

Accept: application/json


{

"locality" : "ONLINE",

"lifeTime" : "8000",

}


```

#END




GET /avi/v1/namespace/{path}/?children=true

```
####

Please note that the children query parameter value should be set to true:

####

| QueryParam    |     Value     |  Description |
|----------|:-------------|:------|
| children | boolean | When set to true supplies the contents of the folder. Set to false by default. |

#####  Request headers
####  
....



#####  Response headers
####  
```
HTTP/1.1 200 OK
Content-Type: application/json
```

#####  Response message body
#### 

|name| Value |Description | Requirement |
|----------|:-------------|:------|:------|
| mtime  | String | Object modification |Optional|
| fileType  | String | object's type |Optional|
| creationTime  | String | Object creation |Optional|
| size  | String | Object size|Optional|
|children| JSON Object|JSON Object containing list of the children files of the folder  | Optional|


#####  Error Response 
###


* The user is not authorized 

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "401" |
| error  | String | "Permission denied" |


* Syntax error in the path

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "400" |
| error  | String | "Bad request" |

* The path does not exist

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "404" |
| error  | String | "Not Found" |

* Internal Server Error

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "500" |
| error  | String | "internal Server Error" |



##### Example


Here are examples of how to get the metadata for the children of  a folder.

```

1. GET /api/vi/namespace/public/?children=true HTTP/1.1

```
The following shows successful response:

```
< HTTP/1.1 200 OK
< Date: Mon, 27 Jun 2016 13:24:38 GMT
* Server dCache/2.17.0-SNAPSHOT is not blacklisted
< Server: dCache/2.17.0-SNAPSHOT
< Content-Type: application/json
< Access-Control-Allow-Origin: *
< Access-Control-Allow-Methods: GET, POST, DELETE, PUT
< Access-Control-Allow-Headers: Content-Type, Authorization
< Vary: Accept-Encoding
< Content-Length: 101
< 
{
  "mtime" : 1466677540191,
  "fileType" : "DIR",
  "creationTime" : 1466677540191,
  "size" : 512
}

```

