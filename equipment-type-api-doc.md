# # Equipment (/equipments)

* POST /equipments



* GET /equipments/?field=value

Slim framework directs the request to find() in src/Controller/EquipmentController.php.

find() calls getEquipment() in src/Core/CoreService.php (line 76 in EquipmentController.php), which then calls getEquipment() in src/Core/DAO.php (line 332 in CoreService.php).

******Input:****** URL query parameters is under the format: /?field=value. Spaces are denoted with underscores (_) and additional key, value parameters are separated by &. If URL query parameter is empty, this route performs “Get all”.

******Output:****** JSON document with following keys: “ok” - boolean, “msg” - string (message), “n” - integer (number of equipments), “equipments” - array of Equipment documents.

* PUT /equipments
* DELETE/equipments
