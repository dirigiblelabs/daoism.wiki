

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
* association-name is in fact a string that you choose to name the association you describe an need in this entity, i.e. it is variable and not 'association-name' necessarily
