## Install Symfony Standard Edition

#Unpack symfony-framework-standard-edition
#Change repository in composer.json

### Install new library

```
composer.phar require doctrine/doctrine-fixtures-bundle:2.1.*@dev
```

### Run:

```
composer install -vvv --prefer-dist
```


### Install a new bundle and his dependencies for a project

```
composer require -vvv --prefer-dist PACKAGE=VERSION
```