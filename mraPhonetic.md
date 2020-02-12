Gets [Match Rating Approach] phonetic of english text.

```javascript
english.mraPhonetic(txt, [ext]);
// txt: english text
// ext: extended MRA? (false)
```

```javascript
const english = require('extra-english');

english.mraPhonetic('Byrne');
// 'BYRN'

english.mraPhonetic('Boern');
// 'BRN'

english.mraPhonetic('Smith');
// 'SMTH'

english.mraPhonetic('Smyth');
// 'SMYTH'
```

[Match Rating Approach]: https://en.wikipedia.org/wiki/Match_rating_approach
