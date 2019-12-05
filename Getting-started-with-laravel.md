https://laravel.com/docs/6.x

1. Install Bitnami Mamp
2. composer create-project --prefer-dist laravel/laravel blog
3. php artisan serve
4. Already comes with a created .env file. .env file should not be committed into source control
5. Symfony translation error https://stackoverflow.com/questions/58975559/symfony-component-debug-exception-fatalerrorexception-laravel-error

Authentication

1. composer require laravel/ui --dev

2 .php artisan ui vue --auth

Will generate the classes

3. generate the auth model with users table.

php artisan migrate

