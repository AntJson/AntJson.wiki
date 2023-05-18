## Introduction
> To use this usage style macro definition `#define ANT_MULTI_FILE_CONSTRUCTORS` should be defined in `antjson.h` header

## Macro functions references
There is only 3 macro to use and one of them have has 2 ways of usage.

| Macro                  | Designation                                                                                   |
| ---------------------- | --------------------------------------------------------------------------------------------- |
| AntJson                | Base macro container that accepts other macros and creates functions implementation           |
| AntValue (base typed)  | Describes field as primitive type field in json: like int/float/bool/null                     |
| AntValue (array typed) | Describes field as array with primitive types only                                            |
| AntStruct              | Describes field as nested struct of current field                                             |
| AntStructArray         | Describes field as array with complex structure (should point on another described structure) |

### AntJson
###### Reference:
```c++
AntJson([StructName], [Other antjson macro functions], ...)
```

###### Example:
```c++
struct Account {
	std::string username;
	std::string password;
};

AntJson(
	Account, // Struct name
	...      // Other macro params
)
```

### AntValue
This macro can be used in two different ways: as primitive type field description and primitive array type description.
#### Primitive type
###### Reference:
```c++
AntValue([JsonKey], [fieldName], [FieldType])
```

###### Example:
```c++
struct Account {
	std::string username;
	std::string password;
};

AntJson(
	Account,
	AntValue(
		"first_name", // JsonKey
		username,     // Field name in struct
		AntString     // Type of field
	)
)
```

###### From JSON:
```json5
{
	"first_name": "SayMyName", // "first_name" -> Account.username
	"last_name": "Empty"       // It won't cause we didn't decorated this field
}
```
#### Array with primitives
Note: all array support uses `std::vector` as base type
###### Reference:
```c++
AntValue([JsonKey], [fieldName], AntArray, [ArrayFieldType])
```

###### Example:
```c++
struct Cookies {
	std::vector<std::string> data;
};

AntJson(
	Cookies,
	AntValue(
		"cookies", // JsonKey
		data,      // Field name in struct
		AntArray,  // Indicates that this field is primitive array
		AntString  // Type of array elements 
	)
)
```

###### From JSON:
```json5
{
	"cookies": ["1", "2", "3"] // "cookies" -> Cookies.data
}
```

### AntStruct
Describes field as nested struct.
> Both of structures should be described with macro decorators

###### Reference:
```c++
AntStruct([JsonKey], [FieldName], [StructType])
```
###### Example:
```c++
struct PresonalInfo {
	std::string firstName;
	std::string lastName;
}

AntJson(
	PersonalInfo,
	AntValue("first_name", firstName, AntString)
	AntValue("last_name", lastName, AntString)
)

struct Account {
	std::string ID;
	std::string password;
	PersonalInfo userData;
}
AntJson(
	Account,
	AntValue("id", ID, AntString)
	AntValue("password", password, AntString)
	AntStruct("information", userData, PersonalInfo)
)
```
This is correct decoration for unpacking JSON object like this:
```json5
{
	"id": "43895JKLHR78ewn",           // -> Account.ID
	"password": "IghY73jsd9e",         // -> Account.password
	"information": {                   //
		"first_name": "SayMyName", // -> Account.userData.firstName
		"last_name": "Emptyness"   // -> Account.userData.firstName
	}
}
```

### AntStructArray
This function should be used for describing struct field as an array elements with type of other structure.

###### Example:
> Note: all array support uses `std::vector` as base type
```c++
struct User {
	std::string name;
	std::string description;
};
AntJson(
	User,
	AntValue("name", name, AntString)
	AntValue("desc", description, AntString)
)

struct Customers {
	std::string region;
	std::vector<User> users;
}
AntJson(
	Customers,
	AntValue("region", region, AntString)
	AntStructArray("users", users, User)
)
```
This is the correct description for JSON like this:
```json5
{
	"region": "US",                              // -> Customers.region
	"users": [                                   //
		{                                    //
			"name": "John",              //  -> Customers.users[0].name
			"desc": "He likes pineapple" //  -> Customers.users[0].description
		},                                   //
		{                                    //
			"name": "Nick",              //  -> Customers.users[1].name
			"desc": "Old man"            //  -> Customers.users[1].description
		}
	]
}
```
### AntUtilsDefine
###### Reference:
```c++
AntUtilsDefine(structType)
```
###### Example:
```c++
struct Account {
	AntUtilsDefine(Account);
}
```

This macro will be expanded to code in `Static` mode:
```c++
struct Account {
	explicit Account(const std::string& json);  
	static int isEqualScheme(const std::string& json);
}
```
And in `Flexible` mode:
```c++
struct Account {
	explicit Account(const std::string& json);  
	static int isEqualScheme(const std::string& json);
	static int fromJson(Ant::JsonNode* source, Account* dest);  
	static inline Ant::JsonNode* toJsonScheme();
}
```