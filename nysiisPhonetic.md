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

[NYSIIS]: https://en.wikipedia.org/wiki/New_York_State_Identification_and_Intelligence_System
