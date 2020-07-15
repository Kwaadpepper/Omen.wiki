<img align="left" width="120" height="120" src="https://user-images.githubusercontent.com/6019313/82305874-8ad0d800-99be-11ea-8655-6d3ab5deb43f.png" alt="Omen project icon">

# &nbsp;&nbsp;&nbsp; Omen: yet another Laravel file manager

&nbsp;
&nbsp;

## Why this project ?

Just because I feel the only usable [Laravel](https://laravel.com/) filemanager ([UniSharp's file manager](https://github.com/UniSharp/laravel-filemanager)) is missing some features and because some people like me liked the [Responsive file manager project](https://www.responsivefilemanager.com/) but this last one has very outdated libs inside and won't fit nicely because of its code from another age. I gave [a try to adapt it to Laravel](https://github.com/Kwaadpepper/laravel-responsivefilemanager) but I had to give up since cleaning up and refactoring was so hard, it does not use the MVC model at all.

So to make it short now  wrote this from scratch using techs I like : coffee script, sass and php.

This project can be used as a standalone or with [TinyMCE](https://www.tiny.cloud/) or [CKEditor](https://ckeditor.com/)


***

* [Installation](https://github.com/Kwaadpepper/Omen/wiki/Installation#installation)
* [Configuration](https://github.com/Kwaadpepper/Omen/wiki/Configuration)
* Developpement
* How to contribute
* About CSRF
* About CSP policies
* More about HTTP Headers


**Missing Features**

I am working on my spare time so improvement could be slow at some time, but the goal for this project is to be feature rich. Here is a list of features to be implemented.

-   [ ] Cross domain support for tinymce and ckeditor
-   [ ] Video stream, with optionnal ffmepg => Mpeg-Dash or HLS  https://github.com/pascalbaljetmedia/laravel-ffmpeg
-   [ ] Keep ratio function on image resize
-   [ ] Global search for files
-   [ ] Change file or directory visibility
-   [ ] More global actions such as mass delete
-   [ ] Thumbnails for images
-   [ ] Allow delete non empty dir, Confirm delete non empty dirs
-   [ ] More front end unit test with Dusk
-   [ ] A reset filter button