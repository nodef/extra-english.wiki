Gets [Soundex] phonetic of english text.

```javascript
english.soundexPhonetic(txt, [ext]);
// txt: english text
// ext: extended Soundex? (false)
```

```javascript
const english = require('extra-english');

english.soundexPhonetic('Robert');
// 'R163'

english.soundexPhonetic('Rupert');
// 'R163'

english.soundexPhonetic('Tymczak');
// 'T522'

english.soundexPhonetic('Tymczak', true);
// 'T522'

english.soundexPhonetic('Ashcraft', true);
// 'A2613'

english.soundexPhonetic('Ashcroft', true);
// 'A2613'
```

[Soundex]: https://en.wikipedia.org/wiki/Soundex
