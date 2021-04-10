Quick filters to import!

***

## No Name Brackets <>

Removes name brackets from chat that appears from the player talking. You can change the color easily by changing the child filter's `%MATCH%:` to `&b%MATCH%:%r` or other colors you may want.

```
{"name":"Brackets","active":true,"findString":"^\\\u003c.*\\\u003e","findType":"regex","replaceType":"children","replaceTo":"Welcome","notifySound":"none","soundPitch":1.0,"soundVolume":1.0,"replaceTextColor":false,"textColor":"#FFFFFFFF","replaceBackgroundColor":false,"backgroundColor":"#FFFFFFFF","children":[{"name":"Replace Bracket","active":true,"findString":"(?\u003c\u003d\\\u003c).*?(?\u003d\u003e)","findType":"regex","replaceType":"fullmessage","replaceTo":"\u00267%MATCH%:","notifySound":"none","soundPitch":1.0,"soundVolume":1.0,"replaceTextColor":false,"textColor":"#FFFFFFFF","replaceBackgroundColor":false,"backgroundColor":"#FFFFFFFF","children":[],"order":0}],"order":0}
```

***

## Markdown Formatting

Spice up your messages with \*italics\* \*\*bold\*\* and more. Just like discord!

```
{"name":"Markdown","active":true,"findString":"Hello","findType":"all","replaceType":"children","replaceTo":"Welcome","notifySound":"none","soundPitch":1.0,"soundVolume":1.0,"replaceTextColor":false,"textColor":"#FFFFFFFF","replaceBackgroundColor":false,"backgroundColor":"#FFFFFFFF","processors":["chat"],"children":[{"name":"Strikethrough","active":true,"findString":"~~(.+)~~","findType":"regex","replaceType":"onlymatch","replaceTo":"\u0026m$1","notifySound":"none","soundPitch":1.0,"soundVolume":1.0,"replaceTextColor":false,"textColor":"#FFFFFFFF","replaceBackgroundColor":false,"backgroundColor":"#FFFFFFFF","processors":["chat"],"children":[],"order":6},{"name":"Underline","active":true,"findString":"__(.+)__","findType":"regex","replaceType":"onlymatch","replaceTo":"\u0026n$1","notifySound":"none","soundPitch":1.0,"soundVolume":1.0,"replaceTextColor":false,"textColor":"#FFFFFFFF","replaceBackgroundColor":false,"backgroundColor":"#FFFFFFFF","processors":["chat"],"children":[],"order":7},{"name":"Bold Italics","active":true,"findString":"\\*\\*\\*(.+)\\*\\*\\*","findType":"regex","replaceType":"onlymatch","replaceTo":"\u0026l\u0026o$1","notifySound":"none","soundPitch":1.0,"soundVolume":1.0,"replaceTextColor":false,"textColor":"#FFFFFFFF","replaceBackgroundColor":false,"backgroundColor":"#FFFFFFFF","processors":["chat"],"children":[],"order":8},{"name":"Bold","active":true,"findString":"\\*\\*(.+)\\*\\*","findType":"regex","replaceType":"onlymatch","replaceTo":"\u0026l$1","notifySound":"none","soundPitch":1.0,"soundVolume":1.0,"replaceTextColor":false,"textColor":"#FFFFFFFF","replaceBackgroundColor":false,"backgroundColor":"#FFFFFFFF","processors":["chat"],"children":[],"order":9},{"name":"Italics","active":true,"findString":"\\*(.+)\\*","findType":"regex","replaceType":"onlymatch","replaceTo":"\u0026o$1","notifySound":"none","soundPitch":1.0,"soundVolume":1.0,"replaceTextColor":false,"textColor":"#FFFFFFFF","replaceBackgroundColor":false,"backgroundColor":"#FFFFFFFF","processors":["chat"],"children":[],"order":10}],"order":2}
```