**After clone the repository!**

**First in cmd **

cd xampp/htdocs
git clone url/to/repository.git NameDirectory
cd NameDirectory

1. In PhpMyAdmin create a database with utf8_general_ci collation
2. In root directory project, create a file with name .env (Without extension).
3. Open .env_example copy content and paste in .env file
4. Fill this fields, based on your mysql data.

* _DB_DATABASE=database_name_
* _DB_USERNAME=phpmyadmin_username_
* _DB_PASSWORD=(if don't has password, just leave empty)._

**In cmd**

5. composer install
6. php artisan key:generate
7. php artisan config:clear

**If seed exists**
8. php artisan migrate --seed

**else**
8. php artisan migrate 

