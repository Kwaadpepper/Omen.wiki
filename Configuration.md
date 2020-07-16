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
  * [omen.fileOperationTimeLimit](#oemnfileoperationtimelimit)
  * [omen.fileOperationMemoryAlloc](#omenfileoperationmemoryalloc)
  * [omen.fileOperationMaxMemoryAlloc](#omenfileoperationmaxmemoryalloc)
  * [omen.fileOperationImageDriver](#omenfileoperationimagedriver)
  * [omen.minimumFileLength](#omenminimumfilelength)
  * [omen.overwriteOnFileCopy](#omenoverwriteonfilecopy)
  * [omen.overwriteOnFileMove](#omenoverwriteonfilemove)
  * [omen.title](#omentitle)
  * [omen.assetPath](#omenassetpath)
  * [omen.doubleClickToOpen](#omendoubleclicktoopen)
  * [omen.locale](#omenlocale)
  * [omen.forceLocale](#omenforcelocale)
  * [omen.locales](#omenlocales)
  * [omen.breadcrumbEllipsis](#omenbreadcrumbellipsis)
  * [omen.documentEmbedViewer](#omendocumentembedviewer)
  * [omen.enableShorcuts](#omenenableshorcuts)
  * [omen.shorcuts](#omenshorcuts)
  * [omen.csp](#omencsp)useXFrameOptions
  * [omen.useXFrameOptions](#oemnusexframeoptions)
  * *[omen.omenIsLoaded](#omenomenisloaded)*


### Overriding elements

If you want so, you can publish some elements on your main project to override them.
Available elements are `--tag=config, --tag=assets, --tag=views, --tag=lang` eg:

`php artisan vendor:publish --provider="Kwaadpepper\Omen\Providers\OmenServiceProvider" --tag=lang`


### Customizing config

The config file can be found in `app/config/omen.php` [after you published it](#overriding-elements).

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.debug
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`config('app.debug')`<br>
description:&nbsp;*(Boolean)* You can change this value on your laravel config file or turn on debug here, it will turn on debug for the entire laravel project.
<br>

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.urlPrefix
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`omenfilemanager`<br>
description:&nbsp;*(String)* Set a string here to set the base url used to display omen file manager. Be warn that it will not work if it matches an existing file or an already existing route.
<br>

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.publicDisk
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`config('filesystems.public')`<br>
description:&nbsp;*(Laravel Disk config array)* This is the disk used for uploaded files, you can set the system you like, local storage, S3 or FTP. As supported by Laravel. The disk can be public or private.
<br>

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.publicPath
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`omen/uploads`<br>
description:&nbsp;*(String)* The relative path where to store uploaded files
<br>

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.privateDisk
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`config('filesystems.default')`<br>
description:&nbsp;*(Laravel Disk config array)* This is the disk used for omen working files, you can set the system you like, local storage, S3 or FTP. As supported by Laravel. The disk has to be private. It is recommended to be local.
<br>

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.privatePath
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`omen/private`<br>
description:&nbsp;*(String)* The relative path where to store omen working files. It has to be different from public folder.
<br>

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.defaultVisibility
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`private`<br>
description:&nbsp;*(String)* The visibility set for uploaded file.<br>
accepted:&nbsp;&nbsp;`private` or `public`
<br>

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.showFileTypes
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`[ 'file', 'image', 'video', 'audio', 'archive' ]`<br>
description:&nbsp;*(Array)* File types to display, this does not prevent from uploading some file types, yet?<br>
<br>

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.autorizedUploadExtensions
default:

    [
        'ext_img'       => ['jpg', 'jpeg', 'png', 'gif', 'bmp', 'svg', 'ico'],
        'ext_file'      => ['doc', 'docx', 'rtf', 'pdf', 'xls', 'xlsx', 'txt', 'csv', 'html', 'xhtml', 'psd', 'sql', 'log', 'fla', 'xml', 'ade', 'adp', 'mdb', 'accdb', 'ppt', 'pptx', 'odt', 'ots', 'ott', 'odb', 'odg', 'otp', 'otg', 'odf', 'ods', 'odp', 'css', 'ai', 'kmz', 'dwg', 'dxf', 'hpgl', 'plt', 'spl', 'step', 'stp', 'iges', 'igs', 'sat', 'cgm', 'tiff'],
        'ext_video'     => ['mov', 'mpeg', 'm4v', 'mp4', 'avi', 'mpg', 'wma', "flv", "webm"],
        'ext_audio'     => ['mp3', 'mpga', 'm4a', 'ac3', 'aiff', 'mid', 'ogg', 'wav'],
        'ext_archive'   => ['zip', 'rar', 'gz', 'tar', 'iso', 'dmg', '7z']
    ]
description:&nbsp;*(Array)* You have to mention somewhere in the array every authorized file extension to be uploaded.<br>
It does not have to be split like that, all extension on this array tree are taken in account. If a file ext is not in this list it will be refused on upload. 
<br>

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.deniedUploadExtensions
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`[ 'php', 'exe', 'msi' ]`<br>
description:&nbsp;*(Array)* Place here file extension to refuse on upload. Also files in upload storage with one of these extension won't be shown.
<br>

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.maxUploadSize
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`false`<br>
description:&nbsp;*(False|Integer|String)* PHP will handle uploaded files on its own before letting access eventually. It's handled by two configs in php.ini `upload_max_filesize` and `post_max_size`, they have to be set to a sufficient value. If then you want to restrict uploaded file size, set a value here in bits or in string eg: '3M' or just a byte size like `3145728`
<br>

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.fileOperationTimeLimit
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ini_get('max_execution_time') ?? 30`<br>
description:&nbsp;*(Integer)* The time limit for some operations such as image crop etc. It will default to php.ini value or 30 seconds if set to 0.
<br>

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.fileOperationMemoryAlloc
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`true`<br>
description:&nbsp;*(Boolean)* This will force omen to allocate sufficient memory for some file operation such as image crop, resize etc.
<br>

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.fileOperationMaxMemoryAlloc
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`64M`<br>
description:&nbsp;*(String|Integer)* Set a value here to set the maximum amount of memory that Omen should allocate to make some file operation such as image resize, crop,...
<br>

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.fileOperationImageDriver
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`gd`<br>
description:&nbsp;*(String)* The library to use for image processing, make sure that one of php-gd or php-imagick are installed.
accepted:&nbsp;&nbsp;`gd` or `imagick`
<br>

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.minimumFileLength
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`3`<br>
description:&nbsp;*(Integer)* The minimum filename length for upload operation, rename and create operation also.
<br>

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.overwriteOnFileCopy
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`false`<br>
description:&nbsp;*(Boolean)* Overwrite file on copy operation of not.
<br>

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.overwriteOnFileMove
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`true`<br>
description:&nbsp;*(Boolean)* Overwrite file on move operation of not.
<br>

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.title
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Omen file manager`<br>
description:&nbsp;*(Boolean)* The page title to display
<br>

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.assetPath
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`vendor/omen`<br>
description:&nbsp;*(String)* Change this if you want to modify omen asset path/url
<br>

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.doubleClickToOpen
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`true`<br>
description:&nbsp;*(Boolean)* Set to true to double on files to trigger the default action (view, or download), if set to false a single click will trigger this action.
<br>

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.locale
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`config('app.locale', 'en')`<br>
description:&nbsp;*(String)* Change this to set omen default locale
<br>

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.forceLocale
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`null`<br>
description:&nbsp;*(Null|String)* Setting something like `de` will force the usage of German and won't allow any change of the specific locale

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.locales
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Omen available translations on every release**<br>
description:&nbsp;*(Array)* This contains locales that omen should allow user to display with
<br>

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.breadcrumbEllipsis
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`true`<br>
description:&nbsp;*(Boolean)* If true the breadcrumb will try to ellipse itself at some point to make it readable, if set to false, a scroll bar will be display instead.
<br>

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.documentEmbedViewer
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`https://docs.google.com/gview?url=###URL###&embedded=true`<br>
description:&nbsp;*(Url String|False)* An url which will be loaded in an iframe to display office documents (Writer/Word/Powerpoint/Calc/Excel/...). You will have to set ###URL### somewhere to let omen pass the file url allowing for your endpoint to load the actual file. Default is google viewer. If you want to disable this feature just put false in it.
<br>

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.enableShorcuts
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`true`<br>
description:&nbsp;*(Boolean)* Enable keyboard based shortcuts (hotkeys)
<br>

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.shorcuts
default:

    [
        'u' => 'upload',
        'i' => 'iconview',
        'l' => 'listview',
        'f' => 'newfile',
        'g' => 'newdirectory',
        'j' => 'about',
        'q' => 'leftpannel',
        '1' => 'filterfiles',
        '2' => 'filterarchives',
        '3' => 'filterimages',
        '4' => 'filtervideo',
        '5' => 'filteraudio',
        'r' => 'reload',
        'a' => 'sortalpha',
        'd' => 'sortdate',
        's' => 'sortsize',
        't' => 'sorttype'
    ]
description:&nbsp;*(Array)* These are the letter of keyboard allowed to work with alt, eg: press <kbd>ALT</kbd>&nbsp;**+**&nbsp;<kbd>J</kdb> will display the about modal page.
<br>

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.csp
default:

    [
        'default-src' => ["'self'", "data:", "blob:"],
        'script-src' => ["resource://pdf.js/"],
        'style-src' => ["'self'"],
        'frame-src' => ["'self'"],
        'object-src' =>  ["'self'", "blob:"],
        'base-uri' => ["'self'", "resource://pdf.js/web/"],
        'media-src' =>  ["'self'", "blob:"]
    ]

description:&nbsp;*(Array)* Normally you wont have to touch this, however it controls the CSP header sent to the client, there are some work around. But this should be as restrictive as possible for security reasons. [You can check here the rules generated](https://csp-evaluator.withgoogle.com/)
<br>

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.useXFrameOptions
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`true`<br>
description:&nbsp;*(Boolean)* Send X-Frame-Options header, `false` => `deny`, `true` => `sameorigin`. Please do note that **TinyMCE requires you to set this to true, as it uses an IFrame.
<br>

<p align=right><a href="#configuration">↑ up</a></p>

#### omen.omenIsLoaded
default:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`true`<br>
description:&nbsp;*(Boolean)* **Do not touch this, this is kind of a hack to allow omen to load without publishing config first.
<br>