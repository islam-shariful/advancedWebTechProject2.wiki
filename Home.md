### TODO after cloning
* Rename `.env.example` file to `.env`
* `composer install` or `composer install --ignore-platform-reqs`
* `php artisan key:generate`

### To Run
* `php artisan serve`


***

### Issue[1]
**Artisan migrate could not find driver || [Illuminate\Database\QueryException] could not find driver (SQL: select * from information_schema.tables where table_schema = homestead and table_name = migrations) [PDOException] could not find driver**
### Solution
* Open `php.ini`
* Search `pdo_mysql`, remove the semicolon from the beginning and save
* Restart the server

### Issue[2]
**Unable to guess the MIME type as no guessers are available (have you enabled the php_fileinfo extension?)**
### Solution
* Open `php.ini`
* Search `extension=php_fileinfo.dll` or only `fileinfo`, remove the semicolon from the beginning and save
* Restart the server

### Issue[2]
**Illuminate\Broadcasting\BroadcastException: Failed to connect to Pusher. in file**
### Solution
* [Click Here For Solutions](https://github.com/laravel/framework/issues/16478)

***
***
***

### To find `php.ini`
**In Xampp**
* Click `Config` of `Apache`
* Select `PHP(php.ini)`

**Manual PHP**
* Go to `C:\Program Files\php`
* Select `php.ini`