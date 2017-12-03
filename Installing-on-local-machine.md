You must have installed those tools on your pc
* Git (CMD or Terminal)
* XAMPP
* Composer

[ You must add the app/bin files from php into the system's path, you must can run the php from cmd or terminal ]

Open phpmyadmin and create a database (any-name)  <br />
Run the SQL code (init the database) ([LINK](https://github.com/xTeamTEICM/discountFinderBackend/wiki/Database-Script)) <br />

Open the terminal or cmd run those commands <br />
`git clone https://github.com/xTEAMTEICM/discountFinderBackend` <br />
`cd discountFinderBackend` <br />
`git checkout dev` <br />
`php composer install` <br />
`php artisan passport:keys` <br />
`php artisan serve --host [HOST/IP] --port [PORT]` <br />