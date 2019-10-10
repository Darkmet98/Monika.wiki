# 1º - Extraer los archivos Rpy del videojuego

## Requisitos
* [unrpyc](https://github.com/CensoredUsername/unrpyc/releases)

## Pasos que seguir

1. Descargue el archivo llamado «un.rpyc»

2. Cópialo dentro de la carpeta «game» del directorio del videojuego a traducir.
3. Ejecuta el juego y espera a que llegue a la pantalla de inicio. Cuando esté, abre de nuevo la carpeta y podrás ver como se han generado unos nuevos archivos denominados «.rpy». Estos son los archivos que se van a usar para traducir el videojuego.

# 2º - Generar los archivos de traducción

## Requisitos
* RenPy SDK

## Pasos que seguir
1. Te descargas la versión de RenPy correspondiente a tu sistema operativo y lo extraes.
2. Ahora mueve la carpeta del videojuego dentro de la carpeta generada al extraer el SDK y lo ejecutas. 
3. Le das al nombre que contiene la carpeta del videojuego (en este caso, «DDLC-1.1.1-pc») y le das a «Generar Traducciones»
4. Escribes el idioma deseado y le das de nuevo a «Generar Traducciones».
5. Esperas un rato y cuando te salga esta ventana, prosigue al siguiente paso.


# 3º Usar Monika para exportar e importar los archivos

## Requisitos
Monika

## Pasos que seguir

1. Ahora ve a la carpeta game/tl/(tu idioma) y encontraras una serie de carpetas y/o archivos con la extensión «.rpy»

2. Copia el programa a esa carpeta y crea un archivo llamado «Characters.map»

3. Este archivo es el que va a contener todos los nombres de los personajes para saber a quién estamos traduciendo, si abrimos un rpy («script-ch0.rpy» por ejemplo) podemos ver estas «tags»:
  
4. Los nombres normalmente se localizan en el archivo «script.rpy» o en «definitions.rpy» de la carpeta «game», por lo cual, nos dirigimos a esa carpeta y abrimos esos archivos:  

5. A simple vista podemos encontrar algunos nombres en scripts, pero no están todos. Si buscamos más en definitions, como por ejemplo «define mc» encontramos el resto:
  
6. Ahora que ya sabemos quién habla, en el archivo «Characters.map» escribimos los personajes que hablan de la siguiente forma:
tag=nombre
  
7. Y guardamos.
8. Ahora volviendo a la carpeta donde estábamos de primeros situados, usaremos como ejemplo el archivo «script-ch0.rpy» para traducir su texto. Abrimos una terminal y escribimos la siguiente línea:
Monika -export "script-ch0.rpy"

9. Y se generará un archivo llamado «script-ch0.po»

10. Este archivo es el que nos permitirá traducir el videojuego, ya puedes usar tu herramienta de traducción asistida favorita (Como PoEdit, Weblate o MemoQ…).

11. Una vez finalizada la traducción, en la misma consola escribimos la siguiente línea:
Monika -import "script-ch0.rpy"

12. Ahora se habrá generado un archivo llamado «script-ch0_new.rpy», borramos el original, lo renombramos con el mismo nombre que tenía el original y procedemos a la siguiente sección.

# 4º Insertar el selector de idiomas en el videojuego

## Pasos que seguir

1. En la carpeta «game» del videojuego, abrimos con tu editor de textos favorito el archivo «screens.rpy».

2. Buscamos «screen preferences()» y nos vamos al final de ese bloque.

3. Añadimos al final del hbox este código y guardamos.
*     hbox:
*         vbox:
*             style_prefix "radio"
*             label _("Language")
*             textbutton _("English") action Language(None)
*             textbutton _("Spanish") action Language("Spanish")

(Cambia Spanish por tu idioma).
 
# 5º- Comprobando los cambios

## Pasos que seguir

1. Iniciamos el juego y nos vamos a ajustes, seleccionas tu idioma. 
2. Y le das a nueva partida.

