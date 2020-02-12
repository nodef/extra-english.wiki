Gets [Cologne] phonetic of english text.

```javascript
english.colognePhonetic(txt);
// txt: english text
```

```javascript
const english = require('extra-english');

english.colognePhonetic('Muller-Ludensheidt');
// '65752682'

english.colognePhonetic('Miller-Ladenshed');
// '65752682'

english.colognePhonetic('Harry');
// '7'

english.colognePhonetic('Hari');
// '7'
```

[Cologne]: https://en.wikipedia.org/wiki/Cologne_phonetics
