# Advance Configuration

The default Fakerino configuration parameters are the follows:

    fakerinoTag = fake
    locale = en_GB 
    fakeFilePath = /data          

**fakerinoTag** is used to identify complex object to fake inside the configuration.  
**locale** and **fakeFilePath** must point to your fake file folder directory, if the path is not correct Fakerino simply will return a random string instead of picking up the right fake value from the fake file.

It's possible to override every parameters using a configuration file. 
######Example of custom configuration
```
//conf.php
<?php
$conf['locale'] = "en_US";
$conf['fakerinoTag'] = "mycustom";
$conf['fakeFilePath'] = "/your/file/path";  //without slash at the end

$conf['mycustom'] = array(
'mycustom-one' => array(
    'Name' => array('length' => 3),
    'Surname' => null
),
'mycustom-two' => array(
    'Name' => array('length' => 6),
    'Surname' => null
));
```

