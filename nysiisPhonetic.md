Gets [NYSIIS] phonetic of english text.

```javascript
english.nysiisPhonetic(txt, [ext]);
// txt: english text
// ext: extended NYIIS? (false)
```

```javascript
const english = require('extra-english');

english.nysiisPhonetic('Mckee');
// 'MCY'

english.nysiisPhonetic('Mackie');
// 'MCY'

english.nysiisPhonetic('Macintosh');
// 'MCANT'

english.nysiisPhonetic('Heitschmidt');
// 'HATSNAD'
```

[Caverphone]: https://en.wikipedia.org/wiki/Caverphone
