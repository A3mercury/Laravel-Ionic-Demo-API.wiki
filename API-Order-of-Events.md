## Pre-added code
#### CorsMiddleware.php

```
<?php

namespace App\Http\Middleware;

use Closure;

class CorsMiddleware
{
    public function handle($request, Closure $next)
    {
        return $next($request)
            ->header('Access-Control-Allow-Origin', '*')
            ->header('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE, OPTIONS')
            ->header('Access-Control-Allow-Headers', 'Minimum-App-Version, Origin, Content-Type, X-Auth-Token, authorization, X-Requested-With');
    }
}
```

#### Kernel.php

```
protected $middlewareGroups = [
   'web' => [
      ...
      \App\Http\Middleware\CorsMiddleware::class,
   ],
```

#### Migrations

Users:
```
Schema::create('users', function (Blueprint $table) {
   $table->increments('id');
   $table->string('first_name');
   $table->string('last_name');
   $table->string('email')->unique();
   $table->string('password');
   $table->boolean('is_super')->nullable();
   $table->rememberToken();
   $table->timestamps();
});
```

Tasks:
```
Schema::create('tasks', function (Blueprint $table) {
   $table->increments('id');
   $table->integer('user_id')->unsigned();
   $table->foreign('user_id')->references('id')->on('users')->onUpdate('restrict')->onDelete('restrict');
   $table->string('title');
   $table->timestamps();
});
```

TaskItems:
```
Schema::create('task_items', function (Blueprint $table) {
   $table->increments('id');
   $table->integer('task_id')->unsigned();
   $table->foreign('task_id')->references('id')->on('tasks')->onUpdate('restrict')->onDelete('restrict');
   $table->string('label');
   $table->timestamp('completed')->nullable();
   $table->timestamps();
});
```

#### Seeders

UserSeeder:
```
public function run()
{
   $austin = User::create([
      'first_name' => 'Austin',
      'last_name'  => 'Andrews',
      'email'      => 'a5mercuryhu@gmail.com',
      'password'   => Hash::make('password'),
   ]);

   $bob = User::create([
      'first_name' => 'Bob',
      'last_name'  => 'Smith',
      'email'      => 'bobbert@email.com',
      'password'   => Hash::make('password'),
   ]);

   $coach = User::create([
      'first_name' => 'Coach',
      'last_name'  => 'Rags',
      'email'      => 'coach@harding.edu',
      'password'   => Hash::make('scud'),
      'is_super'   => true,
   ]);
}
```

TaskSeeder:

```
public function run()
{
   $tasks = [
      [
         'user_id' => 1,
         'title'   => 'Shopping List',
      ],
      [
         'user_id' => 1,
         'title'   => 'Reminders',
      ],
      [
         'user_id' => 1,
         'title'   => 'Books',
      ],
      [
         'user_id' => 2,
         'title'   => 'Shopping List',
      ],
      [
         'user_id' => 2,
         'title'   => 'Reminders',
      ],
   ];

   foreach ($tasks as $task) {
      Task::create($task);
   };
}
```

TaskItemSeeder:
```
public function run()
{
   $items = [
      // Shopping list
      [
         'task_id' => 1,
         'label'   => 'Eggs'
      ],
      [
         'task_id' => 1,
         'label'   => 'Cheese'
      ],
      [
         'task_id' => 1,
         'label'   => 'Bread'
      ],
      [
         'task_id' => 1,
         'label'   => 'Milk'
      ],
      [
         'task_id' => 1,
         'label'   => 'Coffee'
      ],
      [
         'task_id' => 1,
         'label'   => 'Paper towels'
      ],
      [
         'task_id' => 1,
         'label'   => 'Chicken'
      ],
      [
         'task_id' => 4,
         'label'   => 'Chips'
      ],
      [
         'task_id' => 4,
         'label'   => 'Bean dip'
      ],
      // Reminders
      [
         'task_id' => 2,
         'label'   => 'Pay rent'
      ],
      [
         'task_id' => 2,
         'label'   => 'Code daily'
      ],
      [
         'task_id' => 2,
         'label'   => 'Work out'
      ],
      // Books
      [
         'task_id' => 3,
         'label'   => 'Harry Potter and the Half Blood Prince'
      ],
      [
         'task_id' => 3,
         'label'   => 'Blue Ocean Strategy'
      ],
      [
         'task_id' => 3,
         'label'   => 'Ben Shapiro: Evil in America'
      ],
   ];

   foreach ($items as $item) {
      TaskItem::create($item);
   }
}
```

#### Routes

