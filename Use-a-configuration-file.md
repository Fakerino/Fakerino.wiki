# Use a configuration file
With a configuration file you could use all the power of Fakerino and fake more complex object in one shot instead of call several times the same functions.

The default configuration tag (could be modified see [Advance configuration](https://github.com/niklongstone/Fakerino/wiki/Advance-configuration)) that Fakerino uses for recognize an element is:
    
    fake
this means that for configure multiple element:
 - every complex elements has to be under the main **fake** tag
 - each element name has to start with the **fake** tag name (ex: fake1, fake2, ..)


below an example of configuration in Php:
#####Php configuration example
    //conf.php
    <?php
    $conf['fake'] = array(
    'fake1' => array(
        'Name' => array('length' => 3),
        'Surname' => null
    ),
    'fake2' => array(
        'Name' => array('length' => 6),
        'Surname' => null
    ));

With the above configuration you could fake the whole fake1 structure or the second one in a very easy way.
    echo $fakerino->fake('fake1');
    echo $fakerino->fake('fake2');

You could also continue to use the basic fake calls everytime ($fakerino->fake('Name');).

**Note**  
The fake elements must have the first letter in uppercase (**N**ame, **S**urname).

####Examples of supported configurations.
#####Xml configuration
    <?xml version="1.0"?>
    <fake>
        <fake1>
            <Name/>
            <Surname/>
        </fake1>
    </fake>

#####Ini configuration
    [fake]
    fake1[]=Name
    fake1[]=Surname
