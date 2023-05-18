`AntJson` supports two styles of usage for all user needs. In one you can place declarations of your annotaded structures only in one `*.cpp` file. When in another you can declare them whatever you want.

### Static
> Note: to use this style comment `#define ANT_MULTI_FILE_CONSTRUCTORS` definition in `antjson.h`

This is the style when you have `all-in-one` declarations of annotations. This is easy and you don't need to define two methods for supporting multi-file feature.

In code it will look like in one/many headers you define your structs:
```c++
// account.h
struct Account {
	std::string username;
	std::string description;

	Account() = default;  
	explicit Account(const std::string& json);
	static int isEqualScheme(const std::string& json);
}

// customers.h
#include "account.h"
struct Customers {
	std::string region;
	int regionCode;
	std::vector<Account> users;
}
```
And in one file you writting annotations for all connected structs:
```c++
// customer-service.cpp
AntJson(
	Account, 
	AntValue("username", username, AntString)
	AntValue("description", description, AntString)
)

AntJson(
	Customers,
	AntValue("region", region, AntString)
	AntValue("region_code", regionCode, AntInt)
)
```
> Note: in this case order of JSON annotations is important

### Flexible
> Note: to use this style  `#define ANT_MULTI_FILE_CONSTRUCTORS` definition in `antjson.h` should be active

As in static style we'll need to define `constructor` and `isEqualScheme` methods. But also we need to define two methods:
```
// Replace `T` with type of structure
static inline int fromJson(Ant::JsonNode* source, T* dest);
static inline Ant::JsonNode* toJsonScheme();
```

In code it will look like in one/many headers you define your structs:
```c++
// account.h
struct Account {
	std::string username;
	std::string description;

	Account() = default;  
	explicit Account(const std::string& json);
	static int isEqualScheme(const std::string& json);
	static inline int fromJson(Ant::JsonNode* source, Account* dest);
	static inline Ant::JsonNode* toJsonScheme();
}

// account.cpp
AntJson(
	Account, 
	AntValue("username", username, AntString)
	AntValue("description", description, AntString)
)
```

```c++
// customers.h
#include "account.h"
struct Customers {
	std::string region;
	int regionCode;
	std::vector<Account> users;
}

// customers.cpp
AntJson(
	Customers,
	AntValue("region", region, AntString)
	AntValue("region_code", regionCode, AntInt)
)
```
### (DRY) Dont Repeat Yourself
> Note: if you use the macro function below don't forget to define default constructor: 
> `MyStruct() = default;`

All this logic of declaration is hidded in `[AntUtilsDefine](https://github.com/AntJson/AntJson/wiki/CPP-Functions-reference#antutilsdefine)` macro. To not write constructors and other functions just use `AntUtilsDefine(structType)` and it will be expanded to:
###### Static style
```c++
//
// AntUtilsDefine(MyStruct)
//
explicit MyStruct(const std::string& json);
static int isEqualScheme(const std::string& json);
```
###### Flexible style
```c++
//
// AntUtilsDefine(MyStruct)
//
explicit MyStruct(const std::string& json);
static int isEqualScheme(const std::string& json);
static inline int fromJson(Ant::JsonNode* source, MyStruct* dest);
static inline Ant::JsonNode* toJsonScheme();
```