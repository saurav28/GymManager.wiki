1. Added procfile as Heroku configuration.
2. Provisioned clear db mysql add on for the application.
3. Read the clear db credentials and changed the values in db.php 
4. Run heroku run php artisan migrate to generate the tables.