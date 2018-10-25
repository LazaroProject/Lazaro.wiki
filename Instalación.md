## Requisitos
* Pharo 6.1
* Para que Lázaro sea capaz de leer el contenido dentro de Pharo es necesario instalar al menos un TTS en el Sistema Operativo.
Actualmente Lázaro soporta:
### En Linux
* Espeak
* Say
* SpdSay
* Festival
* GNUStep

### En Windows 32bits
*  ESpeak

## Instalación
* Abrir una imagen de Pharo.
* Ejecutar en un Playground:
```
Metacello new
  baseline: 'Lazaro';
  repository: 'github://LazaroProject/Lazaro:master';
  load.
``` 
* Ir a `System > Settings > Software Configuration Manager > Lazaro` y seleccionar el TTS de preferencia.

## Requirements
* Pharo 6.1
* Lázaro needs a TTS to be able to read the content inside Pharo, so we need to install at least one. We are currently supporting:

### On Linux
* Espeak
* Say
* SpdSay
* Festival
* GNUStep

### On Windows 32bits
*  ESpeak

## Installation

* Open a Pharo image.
* Execute in a Playground:
```
Metacello new
  baseline: 'Lazaro';
  repository: 'github://LazaroProject/Lazaro:master';
  load.
``` 

* Go to `System > Settings > Software Configuration Manager > Lazaro` and select the TTS you prefer.
