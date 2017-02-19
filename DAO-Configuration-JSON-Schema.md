_Note that despite that we use JSON schema to describe the ORM configuration for DAO, there are properties that are functions and are referred to as Object to comply with the specification. Refer to the notes below for details._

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
          },
          "value": {
            "type": "Object"
          },
          "dbValue": {
            "type": "Object"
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
              "type": "object"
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
    "properties"
  ]
}
</pre>

A few comments that JSOn schema cannot cover:
* _type_ is a valid type supported by the Database enterprise API. Note that it's the application type, not the SQL type. 
* _size_ is required only for the type String. The concrete dialect will choose the appropriate SQL character type (VARCHAR, NVARCHAR, CLOB, etc) for the size that you specify.
* _value_ is a transformation function that may be optionally supplied to convert from db record raw value to the JS value in the application entity. The function is invoked with argument the db record raw value and must return a valid JS value.
* _dbValue_ is a transformation function that may be optionally supplied to convert from JS application entity value to  db record value. The function is invoked with argument the JS entity value and must return a valid db record value for the field.
* _association-name_ is in fact a string that you choose to name the association you describe an need in this entity, i.e. it is variable and not 'association-name' necessarily
* _dao_ is a factory function for the related entity DAO instances

