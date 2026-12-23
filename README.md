# Cal – Web Calculator

A simple calculator that runs in the browser, built with plain HTML, CSS and JavaScript. No frameworks, dependencies or build step.

## Features

- Addition, subtraction, multiplication and division
- Parentheses for grouping, such as `(2+3)*4`
- Clear (`C`) and backspace (`<`) buttons
- A short prompt if you press `=` on an empty display
- Centred card layout on a purple background

## Getting Started

```bash
git clone https://github.com/krishna-prasath-kp/Cal.git
cd Cal
```

Then open `index.html` in any modern browser.

## Usage

| Button | Action |
|---|---|
| `0`–`9` | Enter digits |
| `+` `-` `×` `÷` | Operators (`×` shows as `*`, `÷` as `/`) |
| `(` `)` | Parentheses (see Known Issues for `(`) |
| `=` | Calculate the result |
| `<` | Delete the last character |
| `C` | Clear the display |

## Project Structure

```
Cal/
├── index.html   # Layout and buttons
├── style.css    # Styling
└── script.js    # Button handling and calculation
```

## How It Works

`script.js` attaches a click handler to every button. Most buttons append their `id` to the display. `C` and `<` edit the display text, and `=` evaluates it with JavaScript's `eval()`.

## Known Issues

- The `(` button inserts `()`. Press `<` once to remove the extra `)`.
- There is no decimal point button.
- Invalid expressions such as `5--3` show no error message.
- Pressing `÷` twice starts a JavaScript comment, so `8//2` returns `8`.
- Pressing `×` twice calculates a power, so `2**3` returns `8`.
- Numbers with a leading zero may be read as octal, so `010+1` returns `9`.
- Dividing by zero shows `Infinity`, and `0/0` shows `NaN`.
- Keyboard input is not supported.

## Roadmap

- [ ] Fix the `(` button
- [ ] Add a decimal point button
- [ ] Replace `eval()` with a proper expression parser
- [ ] Show clear error messages
- [ ] Add keyboard support
- [ ] Make the layout adapt to small screens

## Contributing

Suggestions and pull requests are welcome

## Website URL 

https://calculator-app.wasmer.app/

## Author

**Krishna Prasath P** – [@krishna-prasath-kp](https://github.com/krishna-prasath-kp)
