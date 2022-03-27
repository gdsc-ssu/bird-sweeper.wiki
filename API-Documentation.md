## Sign Up
Register new single user.

### URL
`POST /api/sign/signUp`

### Request Data
**URL Params**
|Parameter|Type|Description|Requirement Type|
|:---:|:---:|:---:|:---:|
|||||

**Headers**
|Parameter|Type|Description|Requirement Type|
|:---:|:---:|:---:|:---:|
|||||

**Body**
|Parameter|Type|Description|Requirement Type|
|:---:|:---:|:---:|:---:|
|username|string|user's unique name|Required|
|password|string|user's password|Required|
|name|string|user's legal name|Required|
|team|string|user's affiliated department|Required|
|phone|string|user's phone number|Required|
|email|string|user's email address|Required|

### Response Parameter
|Parameter|Type|Description|
|:---:|:---:|:---:|
|username|string|user's unique name|
|password|string|user's encrypted password|
|name|string|user's legal name|
|team|string|user's affiliated department|
|phone|string|user's phone number|
|email|string|user's email address|

### Example
```
```


## Login
Returns jwt token about a single user.

### URL
`POST /api/sign/login`

### Request Data
**URL Params**
|Parameter|Type|Description|Requirement Type|
|:---:|:---:|:---:|:---:|
|||||

**Headers**
|Parameter|Type|Description|Requirement Type|
|:---:|:---:|:---:|:---:|
|||||

**Body**
|Parameter|Type|Description|Requirement Type|
|:---:|:---:|:---:|:---:|
|username|string|user's unique name|Required|
|password|string|user's password|Required|

### Response Parameter
|Parameter|Type|Description|
|:---:|:---:|:---:|
|username|string|user's unique name|
|token|string|user's token|

### Example
```
```


## Get User Info
Returns jwt token about a single user.

### URL
`GET /api/user/{username}`

### Request Data
**URL Params**
|Parameter|Type|Description|Requirement Type|
|:---:|:---:|:---:|:---:|
|username|string|user's unique name|Required|

**Headers**
|Parameter|Type|Description|Requirement Type|
|:---:|:---:|:---:|:---:|
|X-AUTH-TOKEN|string|authenticated token|Required|

**Body**
|Parameter|Type|Description|Requirement Type|
|:---:|:---:|:---:|:---:|
|||||

### Response Parameter
|Parameter|Type|Description|
|:---:|:---:|:---:|
|username|string|user's unique name|
|password|string|user's encrypted password|
|name|string|user's legal name|
|team|string|user's affiliated department|
|phone|string|user's phone number|
|email|string|user's email address|

### Example
```
```


## Get Dispenser List
Returns dispenser list of logged-in user.

### URL
`GET /api/dispenser`

### Request Data
**URL Params**
|Parameter|Type|Description|Requirement Type|
|:---:|:---:|:---:|:---:|
|||||

**Headers**
|Parameter|Type|Description|Requirement Type|
|:---:|:---:|:---:|:---:|
|X-AUTH-TOKEN|string|authenticated token|Required|

**Body**
|Parameter|Type|Description|Requirement Type|
|:---:|:---:|:---:|:---:|
|||||

### Response Parameter
|Parameter|Type|Description|
|:---:|:---:|:---:|
|id|string|dispenser's unique id|
|code|string|dispenser's code|
|location|string|address where the dispenser is located|
|latitude|string||
|longitude|string||
|status|string|NORMAL, NO_FEED, FULL_TRASH, ERROR_CAMERA, ERROR_CONNECT|
|feedCnt|string|number of feedings|
|createdUser|string||
|createdDate|string||
|updatedDate|string||

### Example
```
```


## Insert dispenser
Add new single dispenser.

### URL
`POST /api/dispenser`

### Request Data
**URL Params**
|Parameter|Type|Description|Requirement Type|
|:---:|:---:|:---:|:---:|
|||||

**Headers**
|Parameter|Type|Description|Requirement Type|
|:---:|:---:|:---:|:---:|
|X-AUTH-TOKEN|string|authenticated token|Required|

**Body**
|Parameter|Type|Description|Requirement Type|
|:---:|:---:|:---:|:---:|
|code|string|dispenser's code|Required|
|location|string|address where the dispenser is located|Required|
|latitude|string||Required|
|longitude|string||Required|

### Response Parameter
|Parameter|Type|Description|
|:---:|:---:|:---:|
|id|string|dispenser's unique id|
|code|string|dispenser's code|
|location|string|address where the dispenser is located|
|latitude|string||
|longitude|string||
|status|string|NORMAL, NO_FEED, FULL_TRASH, ERROR_CAMERA, ERROR_CONNECT|
|feedCnt|string|number of feedings|
|createdUser|string||
|createdDate|string||
|updatedDate|string||

### Example
```
```


## Binding Dispenser and User
Assigning responsible dispensers to user.

### URL
`POST /api/dispenser/{dispenserId}/user`

### Request Data
**URL Params**
|Parameter|Type|Description|Requirement Type|
|:---:|:---:|:---:|:---:|
|dispenserId|long|dispenser's unique id|Required|

**Headers**
|Parameter|Type|Description|Requirement Type|
|:---:|:---:|:---:|:---:|
|X-AUTH-TOKEN|string|authenticated token|Required|

**Query Param**
|Parameter|Type|Description|Requirement Type|
|:---:|:---:|:---:|:---:|
|username|string||Required|

### Response Parameter
|Parameter|Type|Description|
|:---:|:---:|:---:|
|id|string|dispenser's unique id|
|code|string|dispenser's code|
|location|string|address where the dispenser is located|
|latitude|string||
|longitude|string||
|status|string|NORMAL, NO_FEED, FULL_TRASH, ERROR_CAMERA, ERROR_CONNECT|
|feedCnt|string|number of feedings|
|createdUser|string||
|createdDate|string||
|updatedDate|string||

### Example
```
```


## Insert dispenser Status
Status history data input from the dispenser every n hours.

### URL
`POST /api/dispenser/{dispenserId}`

### Request Data
**URL Params**
|Parameter|Type|Description|Requirement Type|
|:---:|:---:|:---:|:---:|
|dispenserId|long|dispenser's unique id|Required|

**Headers**
|Parameter|Type|Description|Requirement Type|
|:---:|:---:|:---:|:---:|
|X-AUTH-TOKEN|string|authenticated token|Required|

**Body**
|Parameter|Type|Description|Requirement Type|
|:---:|:---:|:---:|:---:|
|code|string||Required|
|feedPercent|integer||Required|
|trashPercent|integer||Required|
|motionStatus|string|NORMAL, ERROR|Required|
|motorStatus|string|NORMAL, ERROR|Required|

### Response Parameter
|Parameter|Type|Description|
|:---:|:---:|:---:|
|dispenser|Dispenser|dispenser's info|
|version|integer|update version|
|feedPercent|integer|percentage of food left in the trough|
|trashPercent|integer|percentage of trash in trash cans|
|motionStatus|string|NORMAL, ERROR|
|motorStatus|string|NORMAL, ERROR|
|createdDate|string||


### Example
```
```


## Get dispenser detail
Get dispenser's detail information.

### URL
`GET /api/dispenser/{dispenserId}`

### Request Data
**URL Params**
|Parameter|Type|Description|Requirement Type|
|:---:|:---:|:---:|:---:|
|dispenserId|long|dispenser's unique id|Required|

**Headers**
|Parameter|Type|Description|Requirement Type|
|:---:|:---:|:---:|:---:|
|X-AUTH-TOKEN|string|authenticated token|Required|

**Body**
|Parameter|Type|Description|Requirement Type|
|:---:|:---:|:---:|:---:|
|||||

### Response Parameter
|Parameter|Type|Description|
|:---:|:---:|:---:|
|dispenser|Dispenser|dispenser's info|
|version|integer|update version|
|feedPercent|integer|percentage of food left in the trough|
|trashPercent|integer|percentage of trash in trash cans|
|motionStatus|string|NORMAL, ERROR|
|motorStatus|string|NORMAL, ERROR|
|createdDate|string||


### Example
```
```