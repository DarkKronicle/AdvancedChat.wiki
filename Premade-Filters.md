Quick filters to import!

***

## No Name Bracks <>

Removes name brackets from chat that appears from the player talking. You can change the color easily by changing the child filter's `%MATCH%:` to `&b%MATCH%:%r` or other colors you may want.

```
{"name":"No Brackets","active":true,"findString":"^\\\u003c.+?\\\u003e","findType":"regex","replaceType":"children","replaceTo":"Nothing...","notifySound":"NONE","soundPitch":1.0,"soundVol":1.0,"replaceTextColor":false,"replaceBackgroundColor":false,"color":{"red":0,"green":0,"blue":0,"alpha":255,"color":-16777216},"children":[{"name":"Chat","active":true,"findString":"(?\u003c\u003d\\\u003c).*?(?\u003d\\\u003e)","findType":"regex","replaceType":"fullmessage","replaceTo":"%MATCH%:","notifySound":"NONE","soundPitch":1.0,"soundVol":1.0,"replaceTextColor":false,"replaceBackgroundColor":false,"color":{"red":0,"green":0,"blue":0,"alpha":255,"color":-16777216},"children":[]}]}
```