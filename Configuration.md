# Configuration

* [Overriding elements](#overriding-elements)
* [Customizing config](#customizing-config)
  * [omen.debug](#omendebug)
  * [omen.urlPrefix](#omenurlprefix)
  * [omen.publicDisk](#publicdisk)
  * [omen.publicPath](#publicpath)
  * [omen.privateDisk](#privatedisk)
  * [omen.privatePath](#privatepath)
  * [omen.defaultvisibility](#defaultvisibility)
  * [omen.showFileTypes](#showfiletypes)
  * [omen.showFileTypes](#showfiletypes)
  * [omen.showFileTypes](#showfiletypes)
  * [omen.showFileTypes](#showfiletypes)
  * [omen.showFileTypes](#showfiletypes)
  * [omen.showFileTypes](#showfiletypes)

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

#### omen.publicDisk
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`config('filesystems.public')`<br>
description:&nbsp;*(Laravel Disk config array)* This is the disk used for uploaded files, you can set the system you like, local storage, S3 or FTP. As supported by Laravel. The disk can be public or private.

#### omen.publicPath
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`omen/uploads`<br>
description:&nbsp;*(String)* The relative path where to store uploaded files

#### omen.privateDisk
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`config('filesystems.default')`<br>
description:&nbsp;*(Laravel Disk config array)* This is the disk used for omen working files, you can set the system you like, local storage, S3 or FTP. As supported by Laravel. The disk has to be private. It is recommended to be local.

#### omen.privatePath
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`omen/private`<br>
description:&nbsp;*(String)* The relative path where to store omen working files. It has to be different from public folder.

#### omen.defaultVisibility
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`private`<br>
description:&nbsp;*(String)* The visibility set for uploaded file.<br>
accepted:&nbsp;&nbsp;`private` or `public`

#### omen.showFileTypes
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`[ 'file', 'image', 'video', 'audio', 'archive' ]`<br>
description:&nbsp;*(Array)* File types to display, this does not prevent from uploading some file types, yet?<br>


