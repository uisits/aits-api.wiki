# UIS ITS AITS API

This package is a collection of AITS api's. It provides and easy way to integrate and use AITS api endpoints in Laravel applications.

## Installation
- Install the package by running
```bash
composer require uisits/aits-api
```
- Publish the config file:
```bash
php artisan vendor:publish --tag=aits-api
```
- Lastly, configure the environment variables.

# API'S
- [Basic Learner](https://github.com/uisits/aits-api/wiki/Basic-Learner)
- [Course Detail](https://github.com/uisits/aits-api/wiki/Course-Detail)
- [Student Advisor](https://github.com/uisits/aits-api/wiki/Student-Advisor)
- [Student Holds](https://github.com/uisits/aits-api/wiki/Student-Hold)
- [Student Override](https://github.com/uisits/aits-api/wiki/Student-Override)
- [Student Roster](https://github.com/uisits/aits-api/wiki/Student-Roster)


## Development Setup
- Clone the repository to your local machine 
```bash
git clone git@github.com:uisits/aits-api.git
```
- Install a new laravel app by following the laravel installation documentation
- Update the `composer.json` file and add the local package from path:
```php
"repositories": [
  {
    "type": "path",
    "url": "../uis-its-aits"
  }
],
```
- Run ```composer require uisits/aits-api```
