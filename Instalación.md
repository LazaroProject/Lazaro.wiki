* Clonar este repositorio localmente con el comando `git clone https://github.com/LazaroProject/Lazaro.git`
* Agregar el repositorio de github en Monticello

ó usar Iceberg para evitar los pasos anteriores.
* Buscar `BaselineOfLazaro` en MonticelloBrowser -> seleccionar el paquete `BaselineOfLazaro` -> presionar el botón `Load`.
* Ejecutar 
```
Metacello new
  baseline: 'Lazaro';
  repository: 'github://LazaroProject/Lazaro:master';
  load.
``` 
en un Playground.
* Ir a settings y seleccionar el TTS de preferencia.