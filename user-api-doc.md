# # User (/users)

* **POST /users**

Slim framework directs the request to create() in src/Controller/UserController.php.

create() calls createUser() in src/Core/CoreService.php (line 79 in UserController.php), which then calls createUser() in src/Core/DAO.php (line 82 CoreService.php).

**Input:**

Sample request JSON:

    {
    	"username" : "bkang61",
    	"email" : "bkang61@gatech.edu"
    }


**Output:**

    {
      "ok": true,
      "msg": "Successfully created new user.",
      "user": {
        "_id": {
          "$id": "58fbb2897f8b9abf57b0963a"
        },
        "username": "bkang61",
        "email": "bkang61@gatech.edu",
        "current_loans": [],
        "past_loans": [],
        "logs": [
          {
            "_id": {
              "$id": "58fbb2897f8b9abf57b0963b"
            },
            "reference_id": {
              "$id": "58fbb2897f8b9abf57b0963a"
            },
            "document_type": "user",
            "action_type": "create",
            "timestamp": "2017-04-22 15:44:09",
            "action_by": "hardcodedweb",
            "action_via": "hardcodedweb",
            "changes": []
          }
        ]
      }
    }

* **GET /users/?field=value**

Slim framework directs the request to find() in src/Controller/UserController.php

find() calls getUser() in src/Core/CoreService.php (line 48 in UserController.php), which then calls getUser() in src/Core/DAO.php (line 115 in CoreService.php). 

**Input:** URL query parameters is under the format: /?field=value. Spaces are denoted with underscores (_) and additional key, value parameters are separated by &. If URL query parameter is empty, this route performs “Get all”.

**Output:** JSON document with following keys: “ok” - boolean, “msg” - string (message), “n” - integer (number of users), “users” - array of User documents.

* **PUT /users**

Slim framework directs the request to updateOne() in src/Controller/EquipmentTypeController.php

updateOne() calls updateEquipmentType() in src/Core/CoreService.php (line 72 in EquipmentTypeController.php), which then calls updateEquipmentType(), updateEquipmentTypeAttribute(), addEquipmentTypeAttribute(), removeEquipmentTypeAttribute() in src/Core/DAO.php (line 566-589 in CoreService.php).

**Input:**

Either '_id' or 'name' must be present in the request JSON as an identifier.

'update_equipment_type' updates an Equipment Type document's fields.
This cannot be used to update Equipment Type Attribute.

'update_equipment_type_attributes' updates Equipment Type Attributes in an Equipment Type document.
'_id' is not update-able and must be presented.
All other fields are optional.

"unique" - Setting unique from false to true does not affect current Equipments until their next update.
Uniqueness check will be applied on the next update or new Equipments.

"data_type" - This is unsupported in current version.

"regex" - Just like "unique", changing this does not affect current Equipments until their next update.
Regular expression check will be applied to new Equipments or current Equipment's next update.

"enum" - Just like "unique", changing this does not affect current Equipments until their next update.
Enum check will be applied to new Equipments or current Equipment's next update.

'add_equipment_type_attributes' adds new Equipment Type Attribute in an Equipment Type document.
All fields are expected in the JSON. This won't affect current Equipments until their next update.

'remove_equipment_type_attributes' removes Equipment Type Attributes in an Equipment Type document.
MongoId strings are expected. Remove won't be allowed if there is an Equipment Attribute that has this Equipment Type Attribute.

Updating this document may not always work as expected since all Equipment documents are dependent
on this document. Please refer to the error message for details.

Sample request JSON:

    {
    	"_id" : "58e81cc37f8b9ac4571ef7c6",
        "name" : "laptop",

    	"update_equipment_type" :
    	{
    		"name" : "laptop2",
    		"comments" : "Changed laptop to laptop2."
    	},

    	"update_equipment_type_attributes" :
    	[
    		{
    			"_id" : "58e81cc37f8b9ac4571ef7c6",
    			"name" : "serial_number",
    			"required" : true,
    			"unique" : true,
    			"data_type" : "string",
    			"regex" : "some regex string",
    			"help_comment" : "some comment.",
    			"enum" : false,
    			"enum_values" : ["value1", "value2", "value3"]
    		}
    	],

    	"add_equipment_type_attributes" :
    	[
    		{
    			"name": "serial_number4",
    			"required": true,
    			"unique": true,
    			"data_type" : "string",
    			"regex" : "some regex string",
    			"help_comment" : "some comment",
    			"enum" : false,
    			"enum_values" : [
    				"value1", "value2", "value3"
    			]
    		}
    	],

    	"remove_equipment_type_attributes" :
    	[
    		"58e81cc37f8b9ac4571ef7c7"
    	]
    }

**Output:**
JSON document with following keys: “ok” - boolean, “msg” - string (message), “updated_equipment_type” - updated Equipment Type document.

* **DELETE/users**

Slim framework directs the request to delete() in src/Controller/EquipmentTypeController.php

delete() calls deleteEquipmentType() in src/Core/CoreService.php (line 94 in EquipmentTypeController.php), which then calls  deleteEquipmentType() in src/Core/DAO.php (line 632 in CoreService.php).

**Input:**

Bulk delete is not supported. Either '_id' or 'name' must be present in the request JSON.

Sample request JSON:

    {
        "_id" : "58e81cc37f8b9ac4571ef7c6",
        "name" : "laptop"
    }

**Output:**

JSON document with following keys: “ok” - boolean, “msg” - string (message)
