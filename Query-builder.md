# How it's works

##select example
```php
$query = $dbc->select("titre")
	     ->from("page")
	     ->where("ID_page", "=", 1)
	     ->get();
```


## insert example
```php

$dbc = \core\App::getDb();

$dbc->insert("titre", "test")
    ->insert("contenu", "test")
    ->insert("url", "ma super url")
    ->insert("meta_description", "ma super meta")
    ->insert("balise_title", "ma super title balise")
    ->into("page")
    ->set();
```


## update example
```php

$dbc = \core\App::getDb();

$dbc->update("titre", "test")
    ->from("page")
    ->where("ID_page", "=", 2)
    ->set();
```


## delete example
```php

$dbc = \core\App::getDb();

$dbc->delete()
    ->from("page")
    ->where("ID_page", "=", 7)
    ->del();
```

