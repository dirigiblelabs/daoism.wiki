

<pre>
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "type": "object",
  "properties": {
    "dbName": {
      "type": "string"
    },
    "properties": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "name": {
            "type": "string"
          },
          "dbName": {
            "type": "string"
          },
          "type": {
            "type": "string"
          },
          "id": {
            "type": "string"
          },
          "size": {
            "type": "integer"
          },
          "required": {
            "type": "boolean"
          }
        },
        "required": [
          "name",
          "dbName",
          "type"
        ]
      }
    },
    "associationSets": {
      "type": "object",
      "properties": {
        "association-name": {
          "type": "object",
          "properties": {
            "associationType": {
              "type": "string"
            },
            "joinId": {
              "type": "string"
            },
            "dao": {
              "type": "string"
            }
          },
          "required": [
            "associationType",
            "joinId",
            "dao"
          ]
        }
      },
      "required": [
        "comments"
      ]
    }
  },
  "required": [
    "dbName",
    "properties",
    "associationSets"
  ]
}
<pre>

A few comments that JSOn schema cannot cover:
* _type_ is a valid type supported by the Database enterprise API. Note that it's the application type, not the SQL type. 
* _size_ is required only for the type String. The concrete dialect will choose the appropriate SQL character type (VARCHAR, NVARCHAR, CLOB, etc) for the size that you specify.
* _association-name_ is in fact a string that you choose to name the association you describe an need in this entity, i.e. it is variable and not 'association-name' necessarily
