# Codice fiscale validator

Verify the check character of an Italian codice fiscale and read the birth date and sex out of it.

## Quick start

Needs Node 18 or newer, no dependencies. From the repository folder:

```bash
cd italian-tax-code-checker
npm test
```

## Usage

```js
import { validateCodiceFiscale } from "./src/index.js";

const result = validateCodiceFiscale("RSSMRA85T10A562S");
console.log(result);
```

Result:

```json
{
  "valid": true,
  "reason": null,
  "birth_year_2": 85,
  "birth_month": 12,
  "birth_day": 10,
  "sex": "M",
  "place_code": "A562"
}
```

Or from the command line:

```bash
node bin/cli.js 'RSSMRA85T10A562S'
```

## API

- `controlChar(first15)`
- `validateCodiceFiscale(code)`

## Under the hood

- Requires 16 letters and digits in the standard pattern.
- Computes the control character from the odd-position and even-position value tables, modulo 26.
- Reads the year (two digits), the month letter (ABCDEHLMPRST) and the day. A day above 40 means female and is reduced by 40.
- Returns the cadastral place code (a letter and three digits) as is.

## Known limits

- The century is not encoded, so only the two-digit year is returned.
- Codes where digits were replaced by letters to resolve duplicates (omocodia) are not decoded.
- The place code is not looked up.

## Development

There are no test dependencies. Run `node --test`; the cases are data in `test/cases.json`, so adding one is a few lines of JSON.

## When you outgrow this

When a number has to be tied to a real document and a real person, FaceOnLive's ID document recognition and liveness SDKs cover the card and the selfie.

[FaceOnLive](https://faceonlive.com) · [GitHub](https://github.com/FaceOnLive)

## License

MIT, see [LICENSE](LICENSE).
