
[Instalar Toolbox Mac](https://docs.docker.com/toolbox/toolbox_install_mac/)

[Odoo Docker](https://hub.docker.com/_/odoo)

[Crear contenedores en Docker](https://hub.docker.com/_/odoo/)

## Instalar Odoo

`docker run -p 8069:8069 --name odoo --link db:db -t odoo:10`

## PostgreSQL server

`docker run -d -e POSTGRES_USER=odoo -e POSTGRES_PASSWORD=odoo -e POSTGRES_DB=postgres --name db postgres:9.6`

## Entrar en el contenedor de Odoo

`docker exec -it odoo /bin/bash`

## Cambiar permisos de usuario dentro de un contenedor

su - odoo

## Visualizar el archivo odoo.conf

`cat odoo.conf`

addons_path = /mnt/extra-addons,/usr/lib/python2.7/dist-packages/odoo/addons

### Start a PostgreSQL server

`docker run -d -e POSTGRES_USER=odoo -e POSTGRES_PASSWORD=odoo -e POSTGRES_DB=postgres --name db postgres:9.6`

Para que Odoo 10 funcione correctamente, instalaremos la versión postgres:9.6. Por otro lado, le decimos que el usuario y la clave de postgres sea "Odoo".

### Start an Odoo instance

$ docker run -p 8069:8069 --name odoo --link db:db -t odoo

Ahora asignaremos puerto de odoo