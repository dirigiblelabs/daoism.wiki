SQL Query Builder API
Provides a fluent API for building SQL queries. The operations in the API gather the necessary parameters for a builder function for a query. It's up to you to make sure you have supplied all necessary parameters before trying to build a query.
Builders can be redefined as appropriate.

Inspired by Squel.

Getting a query builder instance:
`require('daoism/statements').get().builder()`

Examples:

Note: A full set of examples is available at [qb_tests.js](https://github.com/dirigiblelabs/daoism/blob/master/daoism/TestCases/daoism/qb_tests.js)

INSERT:
<pre>
var qb = require('daoism/statements').get().builder()
        .insert().into('TBL_A')
		.set({
			name: 'id',
			dbName:'ID',
			type: 'Int'
		})
		.set({
			name: 'text',
			dbName:'TEXT',
			type: 'String'
		}, 'abc');
</pre>

`qb.toString()' produces `INSERT INTO TBL_A(ID, TEXT) VALUES(?, 'abc')`

`qb.toParams().parameters` produces `[{name:"id", dbName:"ID", type:"Int"}]`

SELECT
<pre>
qb = require('daoism/statements').get().builder().builder()
	.select().from('TBL_A')
	.field('ID', 'id')
	.field('NAME')
	.where('TEXT LIKE %%?', [{name:'text', dbName:'TEXT'}])
	.where('TEXT IS NOT NULL')
	.order('TEXT')
	.order('NAME', false)
	.left_join('ID', 'd', 'd.id=b.id')
	.left_join('OTHER_ID', 'c', 'c.id=b.id')	
	.limit(10).offset(0);
</pre>

`qb.toString()` produces `SELECT ID AS id, NAME FROM TBL_A LEFT JOIN ID 'd' ON d.id=b.id LEFT JOIN OTHER_ID 'c' ON c.id=b.id WHERE TEXT LIKE %? AND TEXT IS NOT NULL ORDER BY TEXT ASC, NAME DESC OFFSET 0 ROWS FETCH FIRST 10 ROWS ONLY`

`qb.toParams().parameters` produces `[{name:"text", dbName:"TEXT"}]`


Getting the default builder functions: `require('daoism/statements').get().builder().builders`

Getting the insert builder function: `require('daoism/statements').get().builder().builders.insert`

The available builder functions out-of-the-box are: createtable, droptable, insert, update, select, delete. Each produces a valid sql string that can be a parameterized statement, based on the parameters gathered beforehand by apporpriate api operation on this query builder instance.

The toString() operation returns an sql (parameterized) string. The toParams returns an object with two properties: sql, containing the result of toString() and parameters - an array of parametric fields in the order they are read form the sql statement. Calling toParams is useful for executing statement.toXXX methods in correct order on a parametric statement.



