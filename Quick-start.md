# Quick start

if your project use composer you could easily include the class with use statement, than initializate the class and then call the fake() method everytime you need.
    
    use Fakerino/Fakerino  //include the Fakerino class
    $fakerino = Fakerino::create(); //initialize the class, 
    echo $falerino->fake('Name');  //echo a fake Name


**Note**  
If you don't use composer you must include the class autoloader in your Fakerino project folder, so instead of the use Fakerino/Fakerino; line you will have something like:

    include('../fakerino/vendor/autoload.php');
