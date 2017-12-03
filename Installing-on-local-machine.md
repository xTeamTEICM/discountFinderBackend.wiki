You must have installed those tools on your pc
* Git (CMD or Terminal)
* XAMPP
* Composer

[ You must add the app/bin files from php into the system's path, you must can run the php from cmd or terminal ]

Open phpmyadmin and create a database (any-name)
Run the SQL code (init the database) ([LINK](https://github.com/xTeamTEICM/discountFinderBackend/wiki/Database-Script))

Open the terminal or cmd run those commands
`git clone https://github.com/xTEAMTEICM/discountFinderBackend`
`cd discountFinderBackend`
`git checkout dev`
`php composer install`
`php artisan passport:keys`
`php server --host [HOST/IP] --port [PORT]`
