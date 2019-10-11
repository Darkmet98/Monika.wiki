# 1º - Extraer los archivos Rpy del videojuego

## Requisitos
* [unrpyc](https://github.com/CensoredUsername/unrpyc/releases)

## Pasos que seguir

1. Descarga el archivo llamado «un.rpyc»
![](https://i.imgur.com/AKnd2Al.png)
2. Cópialo dentro de la carpeta «game» del directorio del videojuego a traducir.
![](https://i.imgur.com/pTiQkh1.png)
3. Ejecuta el juego y espera a que llegue a la pantalla de inicio. Cuando esté, abre de nuevo la carpeta y podrás ver como se han generado unos nuevos archivos denominados «.rpy». Estos son los archivos que se van a usar para traducir el videojuego.
![](https://i.imgur.com/zRhhd4U.png)

# 2º - Generar los archivos de traducción

## Requisitos
* [RenPy SDK](https://www.renpy.org/release/7.2.0)

## Pasos que seguir
1. Descargate la versión de RenPy correspondiente a tu sistema operativo y lo extraes.
![](https://i.imgur.com/62VdoRH.png)
2. Ahora, mueve la carpeta del videojuego dentro de la carpeta generada al extraer el SDK y ejecutas el programa llamado «renpy.exe». 
![](https://i.imgur.com/QqlBFfz.png)
![](https://i.imgur.com/3g9eMEZ.png)
3. Le das al nombre que contiene la carpeta del videojuego (en este caso, «DDLC-1.1.1-pc») y le das a «Generar 
Traducciones»
![](https://i.imgur.com/v26B2Ly.png)
4. Escribe el idioma deseado y le das de nuevo a «Generar Traducciones».
![](https://i.imgur.com/SvEEIJv.png)
5. Esperas un rato y cuando te salga esta ventana, prosigue al siguiente paso.
![](https://i.imgur.com/pw3GJVU.png)

# 3º Usar Monika para exportar e importar los archivos

## Requisitos
[Monika](https://github.com/Darkmet98/Monika/releases)

## Pasos que seguir

1. Ve a la carpeta game/tl/(tu idioma) y encontraras una serie de carpetas y/o archivos con la extensión «.rpy»
![](https://i.imgur.com/u9TJDAU.png)
2. Copia el programa a esa carpeta y crea un archivo llamado «Characters.map»
![](https://i.imgur.com/TLXiSmC.png)
3. Este archivo es el que va a contener todos los nombres de los personajes para saber a quién estamos traduciendo, si abres un rpy («script-ch0.rpy» por ejemplo) puedes ver estas «tags»:
![](https://i.imgur.com/xSdQHPm.png)
4. Los nombres normalmente se localizan en el archivo «script.rpy» o en «definitions.rpy» de la carpeta «game», por lo cual, dirígete a esa carpeta y abre esos archivos:  
![](https://i.imgur.com/wgRKEam.png)
![](https://i.imgur.com/WsStQX5.png)
5. A simple vista puedes encontrar algunos nombres en scripts, pero no están todos. Si buscas más en definitions, como por ejemplo «define mc» encontrarás el resto:
![](https://i.imgur.com/SZwPB5P.png)
6. Ahora que ya sabes quién habla, en el archivo «Characters.map», escribes los personajes que hablan de la siguiente forma: tag=nombre


![](https://i.imgur.com/uKJ0kag.png)

7. Y guardas.
8. Ahora, vuelves a la carpeta donde se localiza el archivo «Characters.map», usando como ejemplo el archivo «script-ch0.rpy» para traducir su texto. Abres una terminal y escribe la siguiente línea:
`Monika -export "script-ch0.rpy"`


![](https://i.imgur.com/I5OZMaG.png)

9. Y se generará un archivo llamado «script-ch0.po»


![](https://i.imgur.com/joUnKeN.png)


10. Este archivo es el que permitirá traducir el videojuego, ya puedes usar tu herramienta de traducción asistida favorita (Como PoEdit, Weblate o MemoQ…).
11. Una vez finalizada la traducción, en la misma consola escribe la siguiente línea:
`Monika -import "script-ch0.rpy"`
![](https://i.imgur.com/h64jvrM.png)
12. Ahora se habrá generado un archivo llamado «script-ch0_new.rpy», borra el original, lo renombras con el mismo nombre que tenía el original y procedes a la siguiente sección.


![](https://i.imgur.com/vRBAet1.png)
![](https://i.imgur.com/Pxs0AW1.png)

# Ahora, puedes seguir dos caminos, insertar un selector de idiomas o forzar a que el juego lea tu idioma específico

# 4º Ruta 1 - Obligar a que el juego lea tu idioma

## Pasos que seguir

1. En la carpeta «game» del videojuego, abre el archivo «options.rpy».

![](https://i.imgur.com/mLl63y0.png)

2. Inserta al principio del todo estas dos líneas (Cambia «Spanish» por tu idioma)

*     define config.default_language = "Spanish"
*     define config.language = "Spanish"

![](https://i.imgur.com/9zb0yH6.png)

3. Guarda el archivo

# 4º Ruta 2 - Insertar el selector de idiomas en el videojuego

## Pasos que seguir

1. En la carpeta «game» del videojuego, abres el archivo «screens.rpy».


![](https://i.imgur.com/Eh66RQn.png)

2. Busca «screen preferences()» y te vas al final de ese bloque.
![](https://i.imgur.com/jsokjDO.png)

3. Añade al final del hbox este código y guarda.
*     hbox:
*         vbox:
*             style_prefix "radio"
*             label _("Language")
*             textbutton _("English") action Language(None)
*             textbutton _("Spanish") action Language("Spanish")
![](https://i.imgur.com/EVgysYh.png)
* (Cambia Spanish por tu idioma).

4. Inicia el juego, vete a ajustes y seleccionas tu idioma.
![](https://i.imgur.com/pusUwCb.png)
 
# 5º- Comprobando los cambios

## Pasos que seguir

Inicia el juego y comprueba que todo funcione bien
![](https://i.imgur.com/igJQg3u.png)

