# Developpement

[Generalitiies](generalities)<br>
[Generalitiies](generalities)<br>


## Generalities
The general approach is the following:

- An api with laravel
- A front office written with coffee script
- Sass compiled CSS

Things should be automated as mush as possible.

### API

- Every route should be named and place in the API group, also a specific controller should be used for the task. An already existing one can be used only if it has sense to regroup functions.<br>
- Each controller method should be as short as possible. And one or more specific test should be proposed in a separated file.<br>
- The right HTTP method should be used for the function. Also, parameters has to be checked.<br>
- Each php file has to comply with PSR-2, PSR-7 and camelCase must be used for file naming, and every thing except class names, for these use PascalCase.<br>
- String manipulation has to be UTF-8 friendly for i18n sake. As Laravel requires `php-mbstring` ([mbstring extension](https://www.php.net/manual/fr/mbstring.installation.php)), you can either us built-in laravel helper methods, or use `mb_` functions or implements one if it is justified. Also there are already mb function in [OmenHelper](https://github.com/Kwaadpepper/Omen/blob/master/src/app/OmenHelper.php)
<br>

### 