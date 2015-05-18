# Functionalities

 - **Loop** generates N number of fake data.
 - **Fill entity** sets fake data inside a given Entity/Object.
 - **Fill table** sets fake data inside a given Entity/Object.
 - **File fake data**, allows to extends Fakerino with your own fake data.
 - **Custom fake class**, allows to extends Fakerino with your own class fake data.

### Loop
The loop, allows to generate multiple fake data in one row of code.

    $fakerino->fake('Name')->num(100);

The num() method is also available for [complex fake data](https://github.com/niklongstone/Fakerino/wiki/Advance-Configuration) and fillTable.

### Fill table
The fillTable method supports Mysql, Sqlite, PostgresSQL, Oracle, Microsoft SQL.
```PHP $fakerino->num(100)->fillTable('tableName');```  

The database connection must be set trough configuration's values.
```PHP
//mysql example
$conf['database'] = array(
    'dbname' => 'mydb',
    'user' => 'user',
    'password' => 'secret',
    'host' => 'localhost',
    'driver' => 'pdo_mysql',
);
//sqlite example
$conf['database'] = array(
    'path' => __DIR__ . '/mytable.sqlite',
    'driver' => 'pdo_sqlite'
);
```
for further database configuration please read [Doctrine Dbal configuration](http://doctrine-dbal.readthedocs.org/en/latest/reference/configuration.html)

### Fill entity
The fill entity method, receive an Entity class in input and insert fake in every public properties and non public properties exposed by a public method setter.
```
$myEntity = new MyEntity();
$fakerino->fillEntity($myEntity);

class MyEntity
{
    public $one;
    private $two;
    static public $four;

    public function setTwo($two)
    {
        $this->two = $two;
    }
}
```
*Note* The pubblic setter name must start with 'set' (example: setMyVar)