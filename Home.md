Fakerino is a fake data generator and it can potentially generates every kind of data,
from simple Username and Password to complex financial functions.

The usage of Fakerino is mainly oriented to facilitate testing operation,
like fill forms, database population, TDD, BDD, system mocks, and much more.

The logical approach is very simple, Fakerino allows the developer to extends custom fake data types, but also provides some basic default fake types.

The Fakerino default fake data is a a random string, so if the developer would like to fake something not yet supported by Fakerino (or will make a wrong call),
simply the result will be a string, without blocking the fake process.

With a configuration file(optional), Fakerino could also return a particular aggregation type of data,
for example It can generate fake data to describe a ”Person”.
Fakerino can also fill with fake data a database table, a PHP entity object or render a custom template.

