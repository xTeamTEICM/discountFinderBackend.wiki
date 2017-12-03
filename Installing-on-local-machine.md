You must have installed those tools on your pc
* Git (CMD or Terminal)
* [XAMPP](https://www.apachefriends.org/xampp-files/7.1.11/xampp-win32-7.1.11-0-VC14-installer.exe)
* [Composer](https://getcomposer.org/Composer-Setup.exe)

[ You must add the app/bin files from php into the system's path, you must can run the php from cmd or terminal ]

Open the terminal or cmd run those commands <br />
`git clone https://github.com/xTEAMTEICM/discountFinderBackend` <br />
`cd discountFinderBackend` <br />
`git checkout dev` <br />
`php composer.phar install` <br />
`php artisan passport:keys` <br />
`php artisan serve --host [HOST/IP] --port [PORT]` <br />