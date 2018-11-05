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
