Faced a problem when moving the application from Wamp stack on a windows based machine to mamp stack

Following is how this can be solved

1.composer install
2.php artisan key:generate  
3.php artisan cache:clear
4.php artisan migrate

More details here

https://stackoverflow.com/questions/32697861/moving-laravel-project-between-computers