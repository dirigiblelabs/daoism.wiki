Under construction. Check back later.

Description

DAOism is a framework mapping persistent records to application (JSON) entities to provide customizable common data operations for this entity.

## Modules
### daosim/dao
Description

**Example**: description
<pre>
//create ORM 
var orm = {
    dbName: "TBL_A",
    properties: [
        {
            name: "id",
            dbName: "A_ID",
            id: true,
            required: true,
            type: "Long"
        },{
            name: "text",
            dbName: "A_TEXT",
            type: "String"
        }
    ]
};

//Get a DAO for this ORM
var dao = require('daoism/dao').get(orm);

// CRUD an entity using the DAO
var id = dao.insert({
              shortText: "aaa"
            });
var entity = dao.find(id);            
var numberOfrecords = dao.count();
var entities = dao.list();
dao.update({
      shortText: "bbb"
    });
dao.remove(id);
</pre>
How to test the example:

For full description of the capabilities of the module and reference how to use it refer to [DAO wiki page](https://github.com/dirigiblelabs/daoism/wiki/1.-DAO)

#### API
* `get()`

    Factory method for new HttpController instances.
    - `orm` Object

      (**required**) An object relation mapping configuration object.

    - `logCtxName` String

      (_optional_) The name for the log/loggers/Logger instance that will be used by the DAO object produced by this factory method.

    - `dataSource` DataSource object

      (_optional_) The DataSource object to use with this DAO instance. If none is supplied, the default DataSource is assumed.

      _Returns_: a new DAO instance

      _Example_: `var http = require("daoism/dao").get(orm);`

* `DAO`

    The constructor function of the DAO class. The module exposes the class in case it is needed for extensions, for example for more specific handling of CRUD operations.

    _Example_: New DAO instance (same as invoking `get` as described above)
    <pre>
    var DAO = require("daoism/dao").DAO;
    var dao = new DAO();
    </pre>

### daosim/orm
Description.

Example
How to test the example

For more extensive documentation and examples refer to the [ORM wiki](https://github.com/dirigiblelabs/daoism/wiki/2.-ORM).

#### API
* `ORM`

    The constructor function of the ORM class.

* `get`

    Factory function for ORM instances.


### daosim/statements
Description.

Example
How to test the example

For more extensive documentation and examples refer to the [Statements wiki](https://github.com/dirigiblelabs/daoism/wiki/3.-Statements).

#### API
* `Statements`

    The constructor function of the Statements class.

* `get`

    Factory function for Statements instances.

### daosim/ormstatements
Description.

Example
How to test the example

For more extensive documentation and examples refer to the [ORMStatements wiki](https://github.com/dirigiblelabs/daoism/wiki/4.-ORM-Statements).

#### API
* `ORMStatements`

    The constructor function of the ORMStatements class.

* `get`

    Factory function for ORMStatements instances.

### daosim/dialects/dialects
Description.

Example
How to test the example

For more extensive documentation and examples refer to the [Dialects wiki](https://github.com/dirigiblelabs/daoism/wiki/5.-Dialects).

#### API
* `Dialects`

    The constructor function of the Dialects class.

* `get`

    Factory function for Dialects instances.
