

| Common task    |      HTTP method (by path)      |  Status |
|----------|:-------------|:------:|
|Get list of Quality of Services for a file | GET /api/v1/qos-management/qos/file | |
|Get list of Quality of Services for a directory | GET /api/v1/qos-management /qos/dir | |
|Get  of  Quality of Service for a file |  GET /api/v1/qos-management/qos/file/{DISK/TAPE/DISK+TAPE} | |
|Get  of  Quality of Service for a directory |  GET /api/v1/qos-management/qos/dir/{TAPE/DISK} | |
|Get Current qos Status   | GET /api/v1/qos-management/namespace/{path} | |
|Update qos for the specified Object   | POST /api/v1/qos-management/namespace/{path} | |

Status: Implemented, Test, Production

###  1. Get list of Quality of Services (qos).
Get the  list of available qos  corresponding to some specific quality of services supported by dCache back-end. For example, storage requirements such as flexible allocation of disk or tape storage space.

#####  Prerequisites

...

#####  HTTP request
####  

```
GET /api/v1/qos-management/qos/
```
#####  Request headers
####  
....


#####  Response headers
####  
....

#####  Response message body
#### 

|name| Value |Description | Requirement |
|----------|:-------------|:------|:------|
| status | String |  "200" |Mandatory |
| message  | String | "successful" |Mandatory|
| name  | String | List of available capabilities|Optional|



#####   Response status
###

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "200" |
| error  | String | "successful" |

#####  Error Response 
###


* The user is not authorized 

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "401" |
| error  | String | "Permission denied" |


* Internal Server Error

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "500" |
| error  | String | "internal Server Error" |



###

#####  Example
```
GET api/v1/qos-management/qos/   HTTP/1.1
```
The following shows successful response:
```
HTTP/1.1 200 OK
Content-Type: application/json


{
   "status" : "200",
   "message" : "successful",
   "name" : ["DISK", "TAPE", "DISK + TAPE"]
}
```

The following shows error response:

```
{
   "status" : "401",
   "error"  : "Permission denied"
}


```

### 2. GET data for specific qos. 
###

Query data for a specific qos.
A qos is described by the mean of structures listed in the following table.


#####  Prerequisites

The user must have granted access. ????



##### HTTP request
##### 

```
GET /api/v1/qos-management/qos/{DISK|TAPE|DISK+TAPE}
```
#####  Request headers
####  
....


#####  Response headers
####  
....
###### Response Object
######

|Name | Type |Description | Requirement|
|----------|:-------------|:------|:------|
| status | String |  HTTP exception number, for example"200" OK | Mandatory  |
| message | String |  Text describing weather the call was successful  | Optional |
| error | String |  Text describing the reason of exception or error  | Optional |
| BackendCapability |JSON Object | Data describing specific qos.|Optional |

###### BackendCapability Object
######

|BackendCapability| Type |Description | Requirement|
|----------|:-------------|:------|:------|
| name | String |  This structure describes the name of a capability. For example storage requirements such as flexible allocation of DISK or TAPE, or both DISK + TAPE storage space. |Optional |
| metadata |JSON Object | Data describing specific qos, for example latency, bandwidth etc.| ???|
| targets | Array | Indicates possible transition status, for example object stored on TAPE could be stored as well on the DISK.   | Optional|


###### Provided values of  metadata items.
######

|metadata | Type |Description |Requirement|
|----------|:-------------|:------|:------|
| latency | String | Contains the provided maximum time to first byte (in milliseconds) | Optional|
| bandwidth |String |The maximum amount of data that can travel through a 'channel'|Optional |




#####  Prerequisites

The user must have granted access. ????

#####  Example

Get data for qos "DISK".
 
```
GET /api/v1/qos-management/qos/DISK HTTP/1.1
```
##### Response message body


###### 
#### 
```

HTTP/1.1 200 OK
Content-Type: application/json

{
  "status" : "200",
  "message" : "successful"
  "BackendCapability" : 
  {
   "name" : "DISK",
   "metadata" : {
        "latency" : "30",
        "bandwidth": "70"
        }
   "targets" : [ ]
  }

  ```

#### 

Get data for "TAPE" qos.
 
```
GET /api/v1/qos-management/qos/TAPE HTTP/1.1

```

##### Response message body

  ```

HTTP/1.1 200 OK
Content-Type: application/json

  {
    "status" : "200",
    "message" : "successful"
    "BackendCapability" : 
    "name" : "TAPE",
    "metadata" : {
        "latency" : "30",
        "bandwidth": "70"
         }
   "targets" : ["DISK + TAPE"]
  }
  
  ```



###### 
#### 

Get data for qos "DISK + TAPE".
 
```
GET /api/v1/qos-management/qos/DISK+TAPE  HTTP/1.1
```

##### Response message body

  ```

HTTP/1.1 200 OK
Content-Type: application/json

  {
    "status" : "200",
    "message" : "successful"
    "BackendCapability" : {
            "name" : "DISK + TAPE",
            "metadata" : {
                "latency" : "30",
                "bandwidth": "70"
            }
            "targets" : ["TAPE"]
            }
  
}
```




##### Response status
###
|name|  |Description |
|----------|:-------------|:------|
| status | String |  "200" |
| message  | String | "successful" |

##### Error Response status 
###


* The user is not authorized to make this transition.

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "401" |
| error  | String | "Permission denied" |


* The capabilities is not known or supported.


|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "400" |
| error  | String | "Not supported" |


* The path does not exist.


|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "404" |
| error  | String | "Bad Request" |

* Internal Server Error

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "500" |
| error  | String | "internal Server Error" |



###  Get Current Status 

Gets the current status of the object, (including transition status),  for the object specified by path.

#####  Prerequisites

The user must have granted read access to the specified item. ????

##### HTTP request
  
```
GET /avi/v1/qos-management/namespace/{path}
```

#####  Request headers
####  
....


#####  Response headers
####  
....

##### Response message body

Response body returns JSON object described by the following structures.

|name| Value |Description | Requirement |
|----------|:-------------|:------|:------|
| status | String |  "200" |Mandatory |
| message  | String | "successful" |Mandatory|
| status  | String | |Mandatory --???|

##### Example 

 
```
GET /api/v1/qos-management/qos/myFolder/myFile/  HTTP/1.1
```

The following shows successful response:

  ```

HTTP/1.1 200 OK
Content-Type: application/json

{
"status" : "200",
"message" : "successful",
"status" : "TAPE"

}
  
```




##### Error Response status
###


* The user is not authorized to make this transition

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "401" |
| error  | String | "Permission denied" |


* The specified capabilities is not known/supported


|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "400" |
| error  | String | "Not supported" |

* The specific transition is not supported

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "400" |
| error  | String | "Not known" |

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


### Update CDMI Object 

###

 Starts a  object transition to the specified capabilities. ????
  
#####  Prerequisites

The user must have granted read access to the specified item. ????

#####  HTTP request

```
POST /api/v1/qos-management/namespace/{path}
```
#####  Request headers
####  

```
Accept: application/json
Content-Type: application/json
```

#####  Response headers
####  
....

#####  Request message body
```
{
"qos" : "TAPE"
}
```

where qos is transition status from one qos to another.

List of possible transition states are given in the following table.


|qos| current state  | transition|
|----------|:-------------|:------|
| DISK  | TAPE | DISK + TAPE |
| TAPE  | DISK + TAPE | TAPE |

#####  Response message body


|name|  |Description |
|----------|:-------------|:------|
| status | String |  "200" |
| message  | String | "successful" |


#####  Error Response 
###


* The user is not authorized to make this transition

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "401" |
| error  | String | "Permission denied" |


* The qos is not known/supported


|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "400" |
| error  | String | "Not supported" |

* The specific transition is not supported

|name| Value | Description|
|----------|:-------------|:------|
| status | String |  "501" |
| error  | String | "Not Implemented" |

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


#####  Example

```
 
POST  /api/v1/qos-management/namespace/{path}/  HTTP/1.1
Accept: application/json
Content-Type: application/json

```

The following shows successful response:

```

HTTP/1.1 200 OK
Content-Type: application/json

{
"status" : "200"
"message" : "Transition was successful"
}
```








