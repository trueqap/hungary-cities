# Hungary Cities & Budapest Districts / Magyarország Településai és Budapest Kerületei

A comprehensive JSON database of all Hungarian settlements and Budapest districts with ZIP codes.

Magyarország összes településének és Budapest kerületeinek JSON adatbázisa irányítószámokkal.

## Data / Adatok

- **3177 settlements** / **3177 település**
- **23 Budapest districts** / **23 Budapest kerület**
- **3154 other cities/villages** / **3154 egyéb város/község**

## Format / Formátum

```json
[
    {
        "zip": "1011",
        "city": "Budapest I. kerület (Várkerület)"
    },
    {
        "zip": "8127",
        "city": "Aba"
    }
]
```

## Usage / Használat

### JavaScript

```javascript
const cities = require('./hungary-cities.json');

// Find by ZIP code / Keresés irányítószám alapján
const city = cities.find(c => c.zip === '1051');

// Filter Budapest districts / Budapest kerületek szűrése
const budapest = cities.filter(c => c.city.startsWith('Budapest'));
```

### PHP

```php
$cities = json_decode(file_get_contents('hungary-cities.json'), true);

// Find by ZIP code / Keresés irányítószám alapján
$city = array_filter($cities, fn($c) => $c['zip'] === '1051');

// Filter Budapest districts / Budapest kerületek szűrése
$budapest = array_filter($cities, fn($c) => str_starts_with($c['city'], 'Budapest'));
```

### HTML Select / HTML legördülő

```html
<select name="city">
    <option value="">Válassz települést...</option>
    <!-- Populated from JSON -->
</select>
```

## License / Licenc

MIT - Free to use / Szabadon felhasználható

## Contributing / Közreműködés

Feel free to open issues or pull requests if you find any errors or want to add more data.

Ha hibát találsz vagy bővítenéd az adatokat, nyugodtan nyiss issue-t vagy pull requestet.
