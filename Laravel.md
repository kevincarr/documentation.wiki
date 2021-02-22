# Installing Laravel 
1. Run `composer global require laravel/installer` to make sure you have the latest laravel
2. Run `composer require livewire/livewire`
3. Run `laravel new NAME_OF_PROJECT --jet --stack=livewire --teams`
   - [Jetstream with teams](https://www.youtube.com/watch?v=uSrKKgeFraw)
4. Run `cd NAME_OF_PROJECT` to go inot the new folder/project
5. Create a database
    - Through PhpMyAdmin or terminal
      1. Run `mysql -u root -p`
      2. Enter password
      3. Run `create database DATABASE_NAME;`
          - Wrap the database name if you are using dases(-) in the name.
            Example: Run create database `DATABASE-NAME`;
      4. Run `quit`
6. Edit .env with correct database credentials
7. Run `php artisan storage:link`
8. Run `php artisan key:generate`
9. Create default error pages:
    - Run `php artisan vendor:publish`
      - Look for the errors item
        - [##] Tag: laravel-errors
        - > `##`
11. Uncomment out the profile picture feature
    - `config/jetstream.php`
```
    'features' => [
        . . .
        Features::profilePhotos(),
        . . .
    ],
```
10. Run `php artisan migrate:fresh`
99. Run `npm install` to install frontend dependencies.
100. Run `php artisan serve`
      - Through laragon: Run `npm run watch` to listen for front_end changes.