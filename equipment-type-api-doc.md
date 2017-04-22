# # Equipment Type (/equipmenttypes)

* POST /equipmenttypes

Slim framework directs the request to create() in src/Controller/EquipmentTypeController.php.

create() calls createEquipmentType() in src/Core/CoreService.php (line 58 in EquipmentTypeController.php), which then calls createEquipmentType() in src/Core/DAO.php (line 509 CoreService.php).

**Input:**

    Unique identifiers are "name" and "_id". "_id" is used internally.
    Each Equipment Type Attribute in Equipment Type document must have unique name.

    "required" - Forces Equipment to have an attribute.
    "unique" - Enforces uniqueness of given Equipment Attribute. For example, laptop's serial number.
    "data_type" - Not supported in current version. It is required to have 'data_type' field in request JSON but it is unused and unchecked.
    "regex" - Enforces value of Equipment Attribute to follow regex format.
    "enum" - true = set, false = unset. Enforces value of Equipment Attribute to be one of the 'enum_values' element.
    "enum_values" - If enum is set, value of Equipment Attribute must be one of the 'enum_values' element.

    * "data_type" is unsupported due to current way of searching.
    Nested search (searching for attribute's fields) and conditional search is not possible.
    This is one of the milestone on next release.

    Sample request JSON:

    {
      "name" : "laptop",
      "comments" : "some comments here.",
      "equipment_type_attributes": [
        {
          "name": "serial_number",
          "required": true,
          "unique": true,
          "data_type" : "string",
          "regex" : "some regex string",
          "help_comment" : "some comment",
          "enum" : false,
          "enum_values" : [
            "value1", "value2", "value3"
          ]
        },
        {
          "name": "serial_number1",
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
      ]
    }

**Output:**

    {
      "ok": true,
      "message": "Successfully created EquipmentType 'laptop' !",
      "equipment_type": {
        "_id": {
          "$id": "58fba0747f8b9ac057b09636"
        },
        "name": "laptop",
        "comments": "some comments here.",
        "equipment_type_attributes": [
          {
            "_id": {
              "$id": "58fba0747f8b9ac057b09637"
            },
            "name": "serial_number",
            "required": true,
            "unique": true,
            "data_type": "string",
            "regex": "some regex string",
            "help_comment": "some comment",
            "enum": false,
            "enum_values": [
              "value1",
              "value2",
              "value3"
            ],
            "equipment_type_id": {
              "$id": "58fba0747f8b9ac057b09636"
            },
            "logs": [
              {
                "_id": {
                  "$id": "58fba0747f8b9ac057b09638"
                },
                "reference_id": {
                  "$id": "58fba0747f8b9ac057b09637"
                },
                "document_type": "equipment_type_attribute",
                "action_type": "create",
                "timestamp": "2017-04-22 14:27:00",
                "action_by": "some_user",
                "action_via": "hard coded web",
                "changes": []
              }
            ]
          },
          {
            "_id": {
              "$id": "58fba0747f8b9ac057b09639"
            },
            "name": "serial_number1",
            "required": true,
            "unique": true,
            "data_type": "string",
            "regex": "some regex string",
            "help_comment": "some comment",
            "enum": false,
            "enum_values": [
              "value1",
              "value2",
              "value3"
            ],
            "equipment_type_id": {
              "$id": "58fba0747f8b9ac057b09636"
            },
            "logs": [
              {
                "_id": {
                  "$id": "58fba0747f8b9ac057b0963a"
                },
                "reference_id": {
                  "$id": "58fba0747f8b9ac057b09639"
                },
                "document_type": "equipment_type_attribute",
                "action_type": "create",
                "timestamp": "2017-04-22 14:27:00",
                "action_by": "some_user",
                "action_via": "hard coded web",
                "changes": []
              }
            ]
          }
        ],
        "logs": [
          {
            "_id": {
              "$id": "58fba0747f8b9ac057b0963b"
            },
            "reference_id": {
              "$id": "58fba0747f8b9ac057b09636"
            },
            "document_type": "equipment_type",
            "action_type": "create",
            "timestamp": "2017-04-22 14:27:00",
            "action_by": "some_user",
            "action_via": "hard coded web",
            "changes": []
          }
        ]
      }
    }

* GET /equipments/?field=value

Slim framework directs the request to find() in src/Controller/EquipmentTypeController.php

find() calls getEquipmentType() in src/Core/CoreService.php (line 31 in LogController.php), which then calls getEquipmentType() in src/Core/DAO.php (line 519 in CoreService.php).

**Input:** URL query parameters is under the format: /?field=value. Spaces are denoted with underscores (_) and additional key, value parameters are separated by &. If URL query parameter is empty, this route performs “Get all”.

**Output:** JSON document with following keys: “ok” - boolean, “msg” - string (message), “n” - integer (number of equipment types), “equipment_types” - array of Equipment Type documents.

* PUT /equipmenttypes
* DELETE/equipmenttypes
