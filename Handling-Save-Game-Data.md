Save game data coming from Nimblebit's servers has to be decompressed and parsed before it can be interpreted in any meaningful way. The decompression of same data is handled by the [decompress save module](../lib/decompress-save.ts) and uses web inflate. Likewise, the compression of save data is handled by the [compress save module](../lib/compress-save.ts) and uses basic web deflate.

Parsing save data into anything meaningful proved quite difficult. In the end, I choose to parse save game data to objects from Nimblebit's custom form. Nimblebit's save data looks something like this:

```js
[key]value[key]
```

and can get more complicated when you have nested blocks. Something like this:

```js
[key1][key2]value2[key2][key3][key4]value4[key4][key5]value5[key5][key3][key1]
```

which should properly be parsed into:

```js
{
    key1: {
        key2: value2,
        key3: {
            key4: value4,
            key5: value5
        }
    }
}
```

It is the responsibility of the [save parser module](../lib/save-parser.ts) to handle parsing saves to and from json. The [modify save module](../lib/modify-save.ts) handles modifying of a JSON version of save game data. If you are wondering how the actual TinyTower app handlers parsing save game data, it is just a bunch of if statements and they parse each block individually.