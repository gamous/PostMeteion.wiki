a set of place method or post json to place waymark

some waymark presets [here](https://github.com/Em-Six/FFXIVWaymarkPresets/wiki)

place method:
- *Json (PaisleyPark style like echo of method now/tmp)
- save (alias: backup)
- load (alias: restore)
- clear
- now
- tmp

```http
POST /place/ HTTP/1.1
Host: 127.0.0.1:12019

now
```
```http
POST /place/ HTTP/1.1
Host: 127.0.0.1:12019

{"A":{"X":-159,"Y":-2,"Z":-164,"ID":0,"Active":false}}
```