# Configuration

* [Overriding elements](#overriding-elements)
* [Customizing config](#customizing-config)
  * [omen.debug](#omendebug)
  * [omen.urlPrefix](#omenurlprefix)
  * [omen.publicDisk](#omenpublicdisk)
  * [omen.publicPath](#omenpublicpath)
  * [omen.privateDisk](#omenprivatedisk)
  * [omen.privatePath](#omenprivatepath)
  * [omen.defaultvisibility](#omendefaultvisibility)
  * [omen.autorizedUploadExtensions](#omenautorizeduploadextensions)
  * [omen.deniedUploadExtensions](#omendenieduploadextensions)
  * [omen.maxUploadSize](#omenmaxuploadsize)
  * [omen.showFileTypes](#omenshowfiletypes)
  * [omen.showFileTypes](#omenshowfiletypes)
  * [omen.showFileTypes](#omenshowfiletypes)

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

#### omen.autorizedUploadExtensions
default:<br>
    [
        'ext_img'       => ['jpg', 'jpeg', 'png', 'gif', 'bmp', 'svg', 'ico'],
        'ext_file'      => ['doc', 'docx', 'rtf', 'pdf', 'xls', 'xlsx', 'txt', 'csv', 'html', 'xhtml', 'psd', 'sql', 'log', 'fla', 'xml', 'ade', 'adp', 'mdb', 'accdb', 'ppt', 'pptx', 'odt', 'ots', 'ott', 'odb', 'odg', 'otp', 'otg', 'odf', 'ods', 'odp', 'css', 'ai', 'kmz', 'dwg', 'dxf', 'hpgl', 'plt', 'spl', 'step', 'stp', 'iges', 'igs', 'sat', 'cgm', 'tiff'],
        'ext_video'     => ['mov', 'mpeg', 'm4v', 'mp4', 'avi', 'mpg', 'wma', "flv", "webm"],
        'ext_audio'     => ['mp3', 'mpga', 'm4a', 'ac3', 'aiff', 'mid', 'ogg', 'wav'],
        'ext_archive'   => ['zip', 'rar', 'gz', 'tar', 'iso', 'dmg', '7z']
    ]
description:&nbsp;*(Array)* You have to mention somewhere in the array every authorized file extension to be uploaded.<br>
It does not have to be split like that, all extension on this array tree are taken in account. If a file ext is not in this list it will be refused on upload. 

#### omen.deniedUploadExtensions
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[ 'php', 'exe', 'msi' ]
description:&nbsp;*(Array)* Place here file extension to refuse on upload. Also files in upload storage with one of these extension won't be shown.

#### omen.maxUploadSize
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`false`<br>
description:&nbsp;*(False|Integer|String)* PHP will handle uploaded files on its own before letting access eventually. It's handled by two configs in php.ini `upload_max_filesize` and `post_max_size`, they have to be set to a sufficient value. If then you want to restrict uploaded file size, set a value here in bits or in string eg: '3M' or just a byte size like `3145728`<br>


