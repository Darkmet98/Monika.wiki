# 1º - Estrarre i file Rpy dal gioco

## Requisiti
* [unrpyc](https://github.com/CensoredUsername/unrpyc/releases)

## I passi da seguire
1. Scarica il file chiamato «un.rpyc»
![](https://i.imgur.com/AKnd2Al.png)
2. Copialo nella cartella «game» che si trova all'interno del videogioco che vuoi tradurre.
![](https://i.imgur.com/pTiQkh1.png)
3. Esegui il gioco e attendi finché non visualizzi la schermata di inizio. Dopodiché, apri nuovamente la cartella e dovresti trovare dei nuovi file in formato «.rpy». Quest'ultimi sono i file che verranno usati per tradurre il gioco.
![](https://i.imgur.com/zRhhd4U.png)

# 2º - Creare i file di traduzione

## Requisiti
* [RenPy SDK](https://www.renpy.org/release/7.2.0)

## I passi da seguire
1. Scarica ed estrai la versione di RenPy adatta al tuo sistema operativo.
![](https://i.imgur.com/62VdoRH.png)
2. Sposta la cartella del videogioco all'interno di quella che hai ottenuto estraendo lo SDK. Fatto ciò, esegui il file «renpy.exe». 
![](https://i.imgur.com/QqlBFfz.png)
![](https://i.imgur.com/roPV5Yu.jpg)
3. Seleziona la frase corrispondente al nome della cartella del gioco (in questo caso «DDLC-1.1.1-pc») e clicca su «Generate Translation».
![](https://i.imgur.com/DG93vGn.jpg)
4. Inserisci la lingua desiderata e clicca nuovamente su «Generate Translation».
![](https://i.imgur.com/Xi8Os3M.jpg)
5. Attendi pazientemente e, una volta apparsa la finestra sottostante, prosegui al passo successivo.
![](https://i.imgur.com/id9LmRg.jpg)

# 3º Come usare Monika per esportare ed importare i file

## Requisiti
[Monika](https://github.com/Darkmet98/Monika/releases)

## I passi da seguire

1. Vai nella cartella "game/tl/(lingua scelta)" e troverai una serie di cartelle e/o file con estensione «.rpy»
![](https://i.imgur.com/u9TJDAU.png)
2. Incolla il programma all'interno di quella cartella e crea un nuovo file chiamato «Characters.map»
![](https://i.imgur.com/TLXiSmC.png)
3. Questo file conterrà i nomi di tutti i personaggi, così facendo potrai sapere chi pronuncia quale frase. Ad esempio, se apri un file rpy come «script-ch0.rpy» potrai vedere dei «tag»:
![](https://i.imgur.com/xSdQHPm.png)
4. I nomi solitamente si trovano nel file «script.rpy» oppure in «definitions.rpy» nella cartella «game», pertanto, apri quest'ultima cartella e cerca quei file:  
![](https://i.imgur.com/wgRKEam.png)
![](https://i.imgur.com/WsStQX5.png)
5. A prima vista potresti trovare dei nomi in "scripts", tuttavia non sono al completo. Se ad esempio cerchi «define mc» in "definitions", troverai i nomi mancanti:
![](https://i.imgur.com/SZwPB5P.png)
6. Adesso sai chi dice cosa, quindi inserisci i nomi di chi parla all'interno del file «Characters.map» in questa forma: tag=nome

![](https://i.imgur.com/uKJ0kag.png)

7. Fai "Salva".
8. Torna nella cartella in cui si trova il file «Characters.map», apri il prompt dei comandi e scrivi la seguente stringa.
`Monika -export "script-ch0.rpy"`
(Sostituire «script-ch0.rpy» con il nome del file dal quale vuoi estrarre il testo.)

![](https://i.imgur.com/I5OZMaG.png)

9. Verrà generato un file chiamato «script-ch0.po»

![](https://i.imgur.com/joUnKeN.png)

10. Grazie a questo file potrai tradurre il gioco, infatti puoi già tradurre il testo tramite il tuo programma preferito (es. PoEdit, Weblate o MemoQ...).
11. A traduzione ultimata esegui la seguente stringa dal prompt dei comandi:
`Monika -import "script-ch0.rpy"`
![](https://i.imgur.com/h64jvrM.png)
12. Dovresti aver ottenuto un file chiamato «script-ch0_new.rpy». Cancella l'originale e rinomina il nuovo affinché abbia lo stesso nome dell'originale.

![](https://i.imgur.com/vRBAet1.png)
![](https://i.imgur.com/Pxs0AW1.png)

# Adesso hai due scelte davanti, dare la possibilità al giocatore di scegliere la lingua dalle impostazioni del gioco o forzare il gioco affinché si avvii nella lingua da te scelta.

# 4º Scelta 1 - Forza il gioco affinché si avvii nella lingua scelta

## I passi da seguire

1. Apri il file «options.rpy» che si trova all'interno della cartella «game» del videogioco.

![](https://i.imgur.com/mLl63y0.png)

2. Inserisci queste due stringhe di testo a inizio file (sostituisci «Italian» con la lingua da te scelta).

*     define config.default_language = "Italian"
*     define config.language = "Italian"

![](https://i.imgur.com/9zb0yH6.png)

3. Salva il file

# 4º Scelta 2 - Inserisci la lingua scelta nelle impostazioni del gioco

## I passi da seguire

1. Apri il file «screens.rpy» che si trova all'interno della cartella «game» del videogioco.

![](https://i.imgur.com/Eh66RQn.png)

2. Cerca «screen preferences()» e vai alla fine del blocco di codice.
![](https://i.imgur.com/jsokjDO.png)

3. Inserisci il seguente testo alla fine lla fine di "hbox" e salva le modifiche.
*     hbox:
*         vbox:
*             style_prefix "radio"
*             label _("Language")
*             textbutton _("English") action Language(None)
*             textbutton _("Italian") action Language("Italian")
![](https://i.imgur.com/EVgysYh.png)
* (Cambia Italian nella lingua scelta).

4. Avvia il gioco, vai in "Impostazioni" e scegli la lingua.
![](https://i.imgur.com/pusUwCb.png)
 
# 5º- Testa le modifiche

## I passi da seguire

Avvia il gioco e controlla che tutto funzioni correttamente
![](https://i.imgur.com/igJQg3u.png)
