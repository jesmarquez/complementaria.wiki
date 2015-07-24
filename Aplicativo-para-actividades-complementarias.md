Welcome to the complementaria wiki!

Actualización de symfony.

1. php composer.phar self-update
2. php composer.phar update

Actualización del aplicativo en servidor de producción
1. git pull origin master
2. php app/console cache:clear --env=prod --no-debug
3. php app/console assetic:dump --env=prod --no-debug
4. chmod -R 777 app/cache/
5. chmod -R 777 app/logs/
