# Guide

## Description
This is going to be the guide of how to effectively use MadeHub within your Hunhub installation.

### Menu
This is pretty easy at the moment, to add or change the menu you must edit one of the following lines.

`/views/layouts/main.php` [line 65](https://github.com/Felli/humhub-themes-MadeHub/blob/Felli-patch-1/views/layouts/main.php#L65) to [line 72](https://github.com/Felli/humhub-themes-MadeHub/blob/Felli-patch-1/views/layouts/main.php#L72).

### Favicon
This is also pretty easy to do, as you did in the above for menu, you'll need to change a few lines of code.

`/views/layouts/main.php` [line 34](https://github.com/Felli/humhub-themes-MadeHub/blob/Felli-patch-1/views/layouts/main.php#L34) to [line 46](https://github.com/Felli/humhub-themes-MadeHub/blob/Felli-patch-1/views/layouts/main.php#L46).

>### Theme CSS/LESS/SASS/SCSS/STYL
You don't have to use just any one Stylesheet for the theme to work, but it is recommended that you use at least both the CSS & LESS files, but if you delete the others then you MUST also delete them from the [head.php](https://github.com/Felli/humhub-themes-MadeHub/blob/dev/views/layouts/head.php) or your site may not work.

> SASS/SCSS/STYL were removed with next update.

_More will be added later..._