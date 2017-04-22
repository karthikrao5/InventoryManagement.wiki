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
Slim framework directs the request to get() in src/Controller/LoanController.php

get() calls getLoan() in src/Core/CoreService.php (line 70 in LoanController.php), which then calls getLoan() in src/Core/DAO.php (line 232 in CoreService.php).

**Input:** URL query parameters is under the format: /?field=value. Spaces are denoted with underscores (_) and additional key, value parameters are separated by &. If URL query parameter is empty, this route performs “Get all”.

This API searches for the exact match and does not support nested search or conditional search.
'searchField' can be "username".

**Output:** JSON document with following keys: “ok” - boolean, “msg” - string (message), “n” - integer (number of loans), “loans” - array of Loan documents.

* **PUT /loans**

Slim framework directs the request to update() in src/Controller/LoanController.php

update() calls updateLoan() in src/Core/CoreService.php (line 53 in LoanController.php), which then calls updateLoan(), addEquipmentToLoan(), removeEquipmentFromLoan() in src/Core/DAO.php (line 276-293 in CoreService.php) based on the request JSON.

**Input:**

Sample request JSON:

    {
        "_id" : "58fbbbf07f8b9ac357b09638",

        "update_loan" : {
            "loaned_date" : "2017-01-01 00:00:00",
            "due_date" : "2017-01-01 00:00:00"
        },

        "add_equipments" : [
            "58fbbbf07f8b9ac357b09638"
        ],

        "remove_equipments" : [
            "58fbbbf07f8b9ac357b09638"
        ]
    }

**Output:**
JSON document with following keys: “ok” - boolean, “msg” - string (message), “loan” - updated Loan document.

* **DELETE/loans**

Slim framework directs the request to delete() in src/Controller/LoanController.php

delete() calls deleteLoan() in src/Core/CoreService.php (line 99 in EquipmentTypeController.php), which then calls  deleteLoan() in src/Core/DAO.php (line 632 in CoreService.php).

**Input:**

Bulk delete is not supported. '_id' must be present in the request JSON.

Sample request JSON:

    {
        "_id" : "58fbbbf07f8b9ac357b09638"
    }

**Output:**

JSON document with following keys: “ok” - boolean, “msg” - string (message)
