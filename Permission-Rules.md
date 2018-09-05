## Permission Rules

```

     +-------------------+		+----------------+		|          {Operation, 
  <--|  Permission Rules |<-----| Authentication |------<-----------Entity,
     +-------------------+		+----------------+		|           Entity Data}

   API

```


A Permission Rule is made of the following:

* Permission Name : A short human readable name to refer to permission rule
* Permission Description : A longer permission rule description (optional) 
* Entity : Which Entity to match against [Ticket, Note, * (match any entity)]
* Qualification : A Request Qualification which will be matched against API Request Map. More info [here](Qualifications)
* Order : The order in which permissions should be checked [Integer: 0-999]
* Default : To be considered as a default permission rule [`true`/`false`]

When any request comes into the Application, the request is first authenticated (The signed JWT is verified to confirm identity). 

After authentication, The request is checked for permission against all matching permission rules given to the authenticated user (by an Admin) and all Default Perimission Rules in `Order`. As soon as the first qualifying rule providing permission to perform the requested operation is found,  the request is allowed to move along the application pipeline. 

If there are no permission rules defined, all inbound requests will be denied. This behavior can be easily changed with a catch-all permission rule which will allow all inbound operations:

```
 Entity: * ,
 Qualification: nil,
 Order: 999,
 Default: true,
```

To allow any Read operation, you can define a permission rule as follows:

```
 Entity: * ,
 Qualification: (api-op = "read")
 Order: 999,
 Default: false,
```

All Users by default start with no permissions, Unless any permissions rules were created with `Default = true`

A system admin can create permission rules and assign them to Users (or User Groups) providing them with access of varying degrees.

Permission rule checking is completely skipped for any request being sent as an Admin.

### Anatomy of a Permission Rule

Each permission rule is made up of the following

* Operation : Defines what operation will be allowed, this can be one of the following: Create, Read, Update, Delete
* Entity : Defines the entity on which the operation can be performed. For example: Ticket, Location
* Field : Only valid when defining a Create or Update Permission Rule. Dictates if a specific field can be Updated. This will allow for much more fine-grained field level access control
* Qualification : Check if Qualification matches the Data in the entity, and if it does then access is granted.

### Order of Permission Rule Matching

1. An inbound request will be matched against all Entity Level rules assigned to the user, for the `Operation`.
2. If none of the above match, Then all rules with a qualification will be matched.
3. If none match, Then all field level rules will be matched with no Qualification will be matched.
4. If none of the above match, Then all field level rules with a qualification will be matched.

Since, Qualification based rules require comparison against Entity data present in the DB, The API will request the Entity Data from the DB after step 1 above.
This data will be passed along the processing pipeline.

Field based rules, will also need to check is the Update operation is modifying the data in any fields which do not have permission for.

#### Sample Permission Rules

##### Allow All Ticket Operations

This will require 4 permission rules.

* Rule 1 : [Operation = Create ; Entity = Ticket]
* Rule 2 : [Operation = Read   ; Entity = Ticket]
* Rule 3 : [Operation = Update ; Entity = Ticket]
* Rule 4 : [Operation = Delete ; Entity = Ticket]

##### Allow User to only View Ticket and Add Notes to the Ticket

This will require 2 Permission Rules

* Rule 1 : [Operation = Read   ; Entity = Ticket]
* Rule 2 : [Operation = Create ; Entity = Note]

##### Allow User to View Tickets and only Modify Location and Priority Fields

This will require 3 Permission Rules

* Rule 1 : [Operation = Read   ; Entity = Ticket]
* Rule 2 : [Operation = Update ; Entity = Ticket ; Field = Location]
* Rule 3 : [Operation = Update ; Entity = Ticket ; Field = Priority] 

##### Allow User to only Create and Update tickets if Location starts with "US-"

* Rule 1 : [Operation = Read   ; Entity = Ticket ; Qualification = `<Location> LIKE "US-%"`]
* Rule 2 : [Operation = Update ; Entity = Ticket ; Qualification = `<Location> LIKE "US-%"`]
* Rule 3 : [Operation = Create ; Entity = Ticket ; Qualification = `<Location> LIKE "US-%"`]

##### Allow User to View Tickets and Add Notes on Tickets which have Location that starts with "US-"

* Rule 1 : [Operation = Read   ; Entity = Ticket ; Qualification = `<Location> LIKE "US-%"`]
* Rule 2 : [Operation = Create ; Entity = Note   ; Qualification = `<Location> LIKE "US-%"`]

(Children Entities (Note), will have access to all Parent fields, for Matching against Qualification)

##### Allow User to View Tickets and Update only Priority Field on Tickets which have Location that starts with "US-"

* Rule 1 : [Operation = Read   ; Entity = Ticket ;                    Qualification = `<Location> LIKE "US-%"`]
* Rule 2 : [Operation = Update ; Entity = Ticket ; Field = Priority ; Qualification = `<Location> LIKE "US-%"`]

### Permission Groups

Permission rules can be grouped together. This will allow an Admin to easily assign a group of related permission to an User (or User Group).
