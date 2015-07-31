composer require "askedio/l5cp-module:dev-l5cp-user"


* Fork
* Rename.. l5cp-yourmodule
* Search src for Askedio\Laravelcp\Module
* Replace with Askedio\Laravelcp\Yourmodule
* Search src for l5cp-module
* Replace wwith l5cp-yourmodule
* Register as a provider         Askedio\Laravelcp\Module\Providers\LaravelcpServiceProvider::class,


src\Providers\LaravelcpServiceProvider.php 