# Available Fake Data

Generating fake data is really easy, you can just call the Fakerino fake method with the desired type:
```PHP 
$fakerino->fake('nameFemale');
```
**NOTE** The name inside the fake method is NOT case sensitive.

Below a list of the current supported fake data.

##Framework custom data
 * Text,  
  options:  
  * length (default:[3-20])
  * addChar (used to add new chars to the default ones 0123456789abcdefghijklmnopqrstuvwxyz)
 * Integer,   
  options:  
  * length (default: [1-5]),  
  * negative: true|false (default:false),  
  * type: decimal, hex, octal, binary (default: decimal)

##ODS data
Fakerino, from version 0.2.0 integrates the [Open Data Sample Project](https://github.com/niklongstone/open-data-sample), you can access to all the ODS data by simply call the filename.

for more information see the [List of available fake files] (https://github.com/niklongstone/open-data-sample/tree/master/data)

If you need more data, you can add it without any particular programming skill, the ODS data files are a simple text files separated by new line.
