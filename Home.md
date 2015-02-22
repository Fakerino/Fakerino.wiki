Fakerino is a fake data generator and it can potentially generates every kind of data,
from simple Username and Password to complex financial functions.

The usage of Fakerino is mainly oriented to facilitate testing operation,
like fill forms, database population, TDD, BDD, system mocks, and much more.

The logical approach is very simple, Fakerino allows the developer to extends custom fake data types, but also provides some basic default fake types.

Without any particular hack, Fakerino simply return a random string, thus If the develop would like to fake something not yet supported by Fakerino (or will make a wrong call),
simply the result will be a random string, this for prevent an empty value, and to allow a very quick use of the tool.

With a configuration file(optional), Fakerino could also return a particular aggregation type of data,
for example It can generate fake data to describe a ”Person”.

