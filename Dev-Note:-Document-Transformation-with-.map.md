In JavaScript you can transform virtually any set of documents into any format using a simple pattern:

```javascript
var results = sources.map( transform );
```

Let `sources` be a collection of input files and let `transform` contain the (messy) document generation logic:

```javascript
var transform( src ) {
  // Perform document translation for a single document
}
```

This pattern showed up in the first few commits of HackMyResume and still exists [to this day][code]:

```javascript
results = targets.map( function(t) {
  return single( t, theme, targets );
});
```

[code]: https://github.com/hacksalot/HackMyResume/blob/master/src/verbs/generate.js#L103-L105
