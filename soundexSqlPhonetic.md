Gets [Soundex] phonetic (SQL) of english text.

```javascript
english.soundexSqlPhonetic(txt, [ext]);
// txt: english text
// ext: extended Soundex? (false)
```

```javascript
const english = require('extra-english');

english.soundexSqlPhonetic('Robert');
// 'R163'

english.soundexSqlPhonetic('Rupert');
// 'R163'

english.soundexSqlPhonetic('Tymczak');
// 'T520'

english.soundexSqlPhonetic('Tymczak', true);
// 'T52'

english.soundexSqlPhonetic('Ashcraft', true);
// 'A2613'

english.soundexSqlPhonetic('Ashcroft', true);
// 'A2613'
```

[Soundex]: https://en.wikipedia.org/wiki/Soundex
