## Command List
- [fb:greeting](#fbgreeting)
- [fb:get-start](#fbget-start)
- [fb:menus](#fbmenus)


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

## fb:menus
Set persistent menu buttons

```shell
php artisan fb:menus {--type=* : Menu type} {--name=* : Menu name} {--url=* : Menu url or payload} {--d | delete : Delete the menus}
```

Demo
```shell
php artisan fb:menus --type=postback --name=Food --url=GET_FOOD_MENU --type=postback --name=dessert --url=GET_DESSERT_MENU --type=web_url --name="Our website" --url=https://www.facebook.com
```

**If you do not pass any options, will into interactive mode**

The option pair is limited to 5. [Persistent Menu Document](https://developers.facebook.com/docs/messenger-platform/thread-settings/persistent-menu)

Options

| Name     	| Required 	| Array 	|
|----------	|----------	|----------	|
| type          | No            | Yes           |
| name          | No            | Yes           |
| url           | No            | Yes           |
| delete 	| No      	| No            |


