a set of place method return the game status:
- login (IsLoggedIn)
- cid (localContentID)
- currentWorld 
- homeWorld
- oid (ObjectID)
- tid (TargetObjectID)
- nid (NameID)
- name
- job (ClassJob)
- hp
- mp
- gp
- cp
- buff
- pos (Position)
- rot (Rotation)
- where (TerritoryType)
- coord
```http
POST /query/ HTTP/1.1
Host: 127.0.0.1:12019

hp
```
```http
POST /query/ HTTP/1.1
Host: 127.0.0.1:12019

pos
```
```http
POST /query/ HTTP/1.1
Host: 127.0.0.1:12019

coord
```