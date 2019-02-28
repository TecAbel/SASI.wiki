Welcome to the SASI wiki!

# Sistema Administrativo de Servicios Informáticos
## Introducción
SASI es un sistema de información desarrollado por Abelardo Aqui Arroyo para Grupo Columbia.
Diariamente en la empresa Grupo Columbia que se dedica al soporte técnico, se enfrenta a no solo el soporte en sí, sino también a la administración de sus procesos.

Dentro de la empresa existen procesos de negocio tales como dar de alta clientes y sus respectivos equipos de cómputo, así como describir el por qué de su llegada a soporte técnico, diagnóstico y demás información requerida para su tratamiento posterior.

Por el momento, GC procesa esta información a mano, en un formato impreso en excel. El formato es útil, pero el que la información se lleve en papel causa problemáticas como: el técnico no cuenta con el formato en todo momento, el seguimiento de un equipo es pobre, se puede perder el formato y con él la información del equipo, no existe un registro de la información del cliente como tal y se puede perder el contacto con éste, etc.

Por estas razones, nace la necesidad de adquirir un software a la medida, que no añada prácticas, sino, que digitalice las prácticas que ya se tienen, de modo que no se añadirá responsabilidad al técnico mas que seguir anotando exactamente la misma información pero en formularios.

## Las bases de SASI

Primeramente, los problemas de GC se pueden resolver con una base de datos, pero resulta tedioso digitar comandos SQL para una inserción de datos y la consulta de estos mismos, así que lo que se necesita es sí una base de datos pero también una interfaz de usuario (GUI).

Partiendo del hecho, de que todos los técnicos en GC tienen a su alcance un equipo celular o algún otro dispositivo con acceso a internet se acordó desarrollar una aplicación web, para sin importar el dispositivo se pueda acceder a la misma información.

### Lenguajes sobre los que se construirá
* PHP 7 o superior
* HTML5
* CSS3

### Sistema manejador de base de datos
* MySQL Server

### Herramientas automatizadas
* Visual Studio Code
* Sublimetext 3
* MySQL workbench