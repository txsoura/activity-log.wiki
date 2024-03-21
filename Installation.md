## Installation

To install this package you will need:
- Laravel 7 + (see compatibility table)
- PHP 7.2 +

You can install the package via composer:

```bash
composer require txsoura/activity-log
```

Once this installation has finished, you will need to add the service provider to the `providers` array in your app.php config as follows:
```php
Txsoura\ActivityLog\Providers\ActivityLogServiceProvider
```

Finally, you should run your database migrations. Activity Log will create one database table called `activity_logs`:

```bash
php artisan migrate
```
