## Command List
- fb:greeting
- fb:get-start


## fb:greeting
Set facebook messenger greeting text

```shell
php artisan fb:greeting {greeting}
```

Arguments

| Name     	| Required 	|
|----------	|----------	|
| greeting 	| Yes      	|

## fb:get-start
Set start button

```shell
php artisan fb:get-start {payload?} {--d | delete : delete the start button}
```

Arguments

| Name    	| Required 	| Extra                                       	|
|---------	|----------	|---------------------------------------------	|
| payload 	| Yes      	| If `delete` option is true, can be optional 	|

Options

| Name     	| Required 	|
|----------	|----------	|
| delete 	| No      	|
