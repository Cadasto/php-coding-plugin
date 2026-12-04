---
description: A Laravel 13 controller with mass assignment from all() and an orderBy column from input, plus a question about adding php-cs-fixer. The laravel reference should keep Pint and route the input through validated() and an allowlist.
max_turns: 12
allowed_tools: [Read, Glob, Grep, Skill]
---

This is from our Laravel 13 app (`composer.json` requires `laravel/framework` `^13.0` and `laravel/pint`; `pint.json` is `{"preset": "laravel"}`). Can you review the controller? Also, a colleague wants to add a `.php-cs-fixer.php` with `@PER-CS` so CI enforces PER. Should we?

```php
<?php

namespace App\Http\Controllers;

use App\Http\Requests\StoreProjectRequest;
use App\Models\Project;
use Illuminate\Http\Request;

class ProjectController extends Controller
{
    public function index(Request $request)
    {
        return Project::query()
            ->orderBy($request->input('sort', 'name'))
            ->paginate();
    }

    public function store(StoreProjectRequest $request)
    {
        $project = Project::create($request->all());

        return redirect()->route('projects.show', $project);
    }
}
```
