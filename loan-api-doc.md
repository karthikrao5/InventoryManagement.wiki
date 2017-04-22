# # Loan (/loans)

* **POST /loans**

Slim framework directs the request to create() in src/Controller/LoanController.php.

create() calls createLoan() in src/Core/CoreService.php (line 32 in LoanController.php), which then calls createLoan() in src/Core/DAO.php (line 238 CoreService.php).

**Input:**

All fields must be presented.

    {
    	"username" : "bkang61",
    	"equipments" : [
    		"58f66d9e7f8b9a5a26c477ec"
    	],
    	"loaned_date" : "2017-01-01 00:00:00",
    	"due_date" : "2017-05-01 23:59:59"
    }

**Output:**

        {
      "ok": true,
      "msg": "Successfully created loan.",
      "loan": {
        "_id": {
          "$id": "58fbbbf07f8b9ac357b09638"
        },
        "username": "bkang61",
        "equipments": [
          {
            "_id": {
              "$id": "58fbaa6e7f8b9ac057b0963c"
            },
            "department_tag": "math-12342",
            "gt_tag": null,
            "equipment_type_name": "laptop",
            "comments": "some comment",
            "attributes": [
              {
                "_id": {
                  "$id": "58fbaa6e7f8b9ac057b0963d"
                },
                "name": "serial_number",
                "value": "DS6AF5DS4F6-454645DSF",
                "equipment_type_attribute_id": {
                  "$id": "58fbaa697f8b9ac457b09637"
                },
                "equipment_type_id": {
                  "$id": "58fbaa697f8b9ac457b09636"
                },
                "equipment_id": {
                  "$id": "58fbaa6e7f8b9ac057b0963c"
                },
                "logs": [
                  {
                    "_id": {
                      "$id": "58fbaa6e7f8b9ac057b0963e"
                    },
                    "reference_id": {
                      "$id": "58fbaa6e7f8b9ac057b0963d"
                    },
                    "document_type": "equipment_attribute",
                    "action_type": "create",
                    "timestamp": "2017-04-22 15:09:34",
                    "action_by": "some_user",
                    "action_via": "hard coded web",
                    "changes": []
                  }
                ]
              },
              {
                "_id": {
                  "$id": "58fbaa6e7f8b9ac057b0963f"
                },
                "name": "serial_number1",
                "value": "DS6AF5DS4F6-454645DSF",
                "equipment_type_attribute_id": {
                  "$id": "58fbaa697f8b9ac457b09639"
                },
                "equipment_type_id": {
                  "$id": "58fbaa697f8b9ac457b09636"
                },
                "equipment_id": {
                  "$id": "58fbaa6e7f8b9ac057b0963c"
                },
                "logs": [
                  {
                    "_id": {
                      "$id": "58fbaa6e7f8b9ac057b09640"
                    },
                    "reference_id": {
                      "$id": "58fbaa6e7f8b9ac057b0963f"
                    },
                    "document_type": "equipment_attribute",
                    "action_type": "create",
                    "timestamp": "2017-04-22 15:09:34",
                    "action_by": "some_user",
                    "action_via": "hard coded web",
                    "changes": []
                  }
                ]
              }
            ],
            "status": "loaned",
            "loaned_to": "bkang61",
            "equipment_type_id": {
              "$id": "58fbaa697f8b9ac457b09636"
            },
            "created_on": "2017-04-22 15:09:34",
            "last_updated": "2017-04-22 16:24:16",
            "logs": [
              {
                "_id": {
                  "$id": "58fbaa6e7f8b9ac057b09641"
                },
                "reference_id": {
                  "$id": "58fbaa6e7f8b9ac057b0963c"
                },
                "document_type": "equipment",
                "action_type": "create",
                "timestamp": "2017-04-22 15:09:34",
                "action_by": "some_user",
                "action_via": "hard coded web",
                "changes": []
              },
              {
                "_id": {
                  "$id": "58fbb9187f8b9ac257b0963c"
                },
                "reference_id": {
                  "$id": "58fbaa6e7f8b9ac057b0963c"
                },
                "document_type": "equipment",
                "action_type": "edit",
                "timestamp": "2017-04-22 16:12:08",
                "action_by": "some_user",
                "action_via": "hard coded web",
                "changes": [
                  {
                    "field_name": "loaned_to",
                    "old_value": null,
                    "new_value": "bkang61"
                  },
                  {
                    "field_name": "status",
                    "old_value": "inventory",
                    "new_value": "loaned"
                  }
                ]
              }
            ]
          }
        ],
        "loaned_date": "2017-01-01 00:00:00",
        "due_date": "2017-05-01 23:59:59",
        "logs": [
          {
            "_id": {
              "$id": "58fbbbf07f8b9ac357b0963b"
            },
            "reference_id": {
              "$id": "58fbbbf07f8b9ac357b09638"
            },
            "document_type": "loan",
            "action_type": "create",
            "timestamp": "2017-04-22 16:24:16",
            "action_by": "hardcodedweb",
            "action_via": "hardcodedweb",
            "changes": []
          }
        ]
      }
    }

* **GET /loans/?field=value**

Slim framework directs the request to find() in src/Controller/EquipmentTypeController.php

find() calls getEquipmentType() in src/Core/CoreService.php (line 31 in EquipmentTypeController.php), which then calls getEquipmentType() in src/Core/DAO.php (line 519 in CoreService.php).

**Input:** URL query parameters is under the format: /?field=value. Spaces are denoted with underscores (_) and additional key, value parameters are separated by &. If URL query parameter is empty, this route performs “Get all”.

**Output:** JSON document with following keys: “ok” - boolean, “msg” - string (message), “n” - integer (number of equipment types), “equipment_types” - array of Equipment Type documents.

* **PUT /equipmenttypes**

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

* **DELETE/loans**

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
