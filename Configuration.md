# Configuration

* [Overriding elements](#overriding-elements)
* [Customizing config](#customizing-config)
  * [omen.debug](#omendebug)
  * [omen.urlPrefix](#omenurlprefix)
  * [omen.debug](#omendebug)
  * [omen.debug](#omendebug)


### Overriding elements

If you want so, you can publish some elements on your main project to override them.
Available elements are `--tag=config, --tag=assets, --tag=views, --tag=lang` eg:

`php artisan vendor:publish --provider="Kwaadpepper\Omen\Providers\OmenServiceProvider" --tag=lang`


### Customizing config

The config file can be found in `app/config/omen.php` [after you published it](#overriding-elements).

#### omen.debug
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`config('app.debug')`<br>
description:&nbsp;*(Boolean)* You can change this value on your laravel config file or turn on debug here, it will turn on debug for the entire laravel project.


#### omen.urlPrefix
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`omenfilemanager`<br>
description:&nbsp;*(String)* Set a string here to set the base url used to display omen file manager. Be warn that it will not work if it matches an existing file or an already existing route.