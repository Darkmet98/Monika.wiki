# 1º - Extraer los archivos Rpy del videojuego

## Requisitos
* [unrpyc](https://github.com/CensoredUsername/unrpyc/releases)

## Pasos que seguir

1. Descargue el archivo llamado «un.rpyc»
![](https://i.imgur.com/AKnd2Al.png)
2. Cópialo dentro de la carpeta «game» del directorio del videojuego a traducir.
![](https://i.imgur.com/pTiQkh1.png)
3. Ejecuta el juego y espera a que llegue a la pantalla de inicio. Cuando esté, abre de nuevo la carpeta y podrás ver como se han generado unos nuevos archivos denominados «.rpy». Estos son los archivos que se van a usar para traducir el videojuego.
![](https://i.imgur.com/zRhhd4U.png)

# 2º - Generar los archivos de traducción

## Requisitos
* [RenPy SDK](https://www.renpy.org/release/7.2.0)

## Pasos que seguir
1. Te descargas la versión de RenPy correspondiente a tu sistema operativo y lo extraes.
![](https://i.imgur.com/62VdoRH.png)
2. Ahora mueve la carpeta del videojuego dentro de la carpeta generada al extraer el SDK y lo ejecutas. 
![](https://i.imgur.com/QqlBFfz.png)
![](https://i.imgur.com/3g9eMEZ.png)
3. Le das al nombre que contiene la carpeta del videojuego (en este caso, «DDLC-1.1.1-pc») y le das a «Generar 
Traducciones»
![](https://i.imgur.com/v26B2Ly.png)
4. Escribes el idioma deseado y le das de nuevo a «Generar Traducciones».
![](https://i.imgur.com/SvEEIJv.png)
5. Esperas un rato y cuando te salga esta ventana, prosigue al siguiente paso.
![](https://i.imgur.com/pw3GJVU.png)

# 3º Usar Monika para exportar e importar los archivos

## Requisitos
[Monika](https://github.com/Darkmet98/Monika/releases)

## Pasos que seguir

1. Ahora ve a la carpeta game/tl/(tu idioma) y encontraras una serie de carpetas y/o archivos con la extensión «.rpy»
![](https://i.imgur.com/u9TJDAU.png)
2. Copia el programa a esa carpeta y crea un archivo llamado «Characters.map»
![](https://i.imgur.com/TLXiSmC.png)
3. Este archivo es el que va a contener todos los nombres de los personajes para saber a quién estamos traduciendo, si abrimos un rpy («script-ch0.rpy» por ejemplo) podemos ver estas «tags»:
![](https://i.imgur.com/xSdQHPm.png)
4. Los nombres normalmente se localizan en el archivo «script.rpy» o en «definitions.rpy» de la carpeta «game», por lo cual, nos dirigimos a esa carpeta y abrimos esos archivos:  
![](https://i.imgur.com/wgRKEam.png)
![](https://i.imgur.com/WsStQX5.png)
5. A simple vista podemos encontrar algunos nombres en scripts, pero no están todos. Si buscamos más en definitions, como por ejemplo «define mc» encontramos el resto:
![](https://i.imgur.com/SZwPB5P.png)
6. Ahora que ya sabemos quién habla, en el archivo «Characters.map» escribimos los personajes que hablan de la siguiente forma: tag=nombre


![](https://i.imgur.com/uKJ0kag.png)

7. Y guardamos.
8. Ahora volviendo a la carpeta donde estábamos de primeros situados, usaremos como ejemplo el archivo «script-ch0.rpy» para traducir su texto. Abrimos una terminal y escribimos la siguiente línea:
`Monika -export "script-ch0.rpy"`


![](https://i.imgur.com/I5OZMaG.png)

9. Y se generará un archivo llamado «script-ch0.po»


![](https://i.imgur.com/joUnKeN.png)


10. Este archivo es el que nos permitirá traducir el videojuego, ya puedes usar tu herramienta de traducción asistida favorita (Como PoEdit, Weblate o MemoQ…).
11. Una vez finalizada la traducción, en la misma consola escribimos la siguiente línea:
`Monika -import "script-ch0.rpy"`
![](https://i.imgur.com/h64jvrM.png)
12. Ahora se habrá generado un archivo llamado «script-ch0_new.rpy», borramos el original, lo renombramos con el mismo nombre que tenía el original y procedemos a la siguiente sección.


![](https://i.imgur.com/vRBAet1.png)
![](https://i.imgur.com/Pxs0AW1.png)

# 4º Insertar el selector de idiomas en el videojuego

## Pasos que seguir

1. En la carpeta «game» del videojuego, abrimos con tu editor de textos favorito el archivo «screens.rpy».


![](https://i.imgur.com/Eh66RQn.png)

2. Buscamos «screen preferences()» y nos vamos al final de ese bloque.
![](https://i.imgur.com/jsokjDO.png)

3. Añadimos al final del hbox este código y guardamos.
*     hbox:
*         vbox:
*             style_prefix "radio"
*             label _("Language")
*             textbutton _("English") action Language(None)
*             textbutton _("Spanish") action Language("Spanish")
![](https://i.imgur.com/EVgysYh.png)
* (Cambia Spanish por tu idioma).
 
# 5º- Comprobando los cambios

## Pasos que seguir

1. Iniciamos el juego y nos vamos a ajustes, seleccionas tu idioma.
![](https://i.imgur.com/pusUwCb.png)
2. Y le das a nueva partida.
![](https://i.imgur.com/igJQg3u.png)

