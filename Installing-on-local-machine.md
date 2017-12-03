You must have installed those tools on your pc
* Git (CMD or Terminal)
* XAMPP
* Composer

[ You must add the app/bin files from php into the system's path, you must can run the php from cmd or terminal ]

Open phpmyadmin and create a database (any-name)
Run the SQL code (init the database) ([LINK](https://github.com/xTeamTEICM/discountFinderBackend/wiki/Database-Script))

Open the terminal or cmd run those commands
`git clone https://github.com/xTEAMTEICM/discountFinderBackend` \n
`cd discountFinderBackend`\n
`git checkout dev`\n
`php composer install`\n
`php artisan passport:keys`\n
`php server --host [HOST/IP] --port [PORT]`\n
