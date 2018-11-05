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
