# Text Insight

A small, dependency-free text statistics tool that runs locally in a browser.

## Use

Open index.html in a modern browser, then type or paste text. Counts update as you type. Try the example or clear the field with the buttons. The app makes no network requests and does not persist the text. Clear and Try an example ask before discarding nonempty text. Copy your text before closing or reloading.

## Counting
Words are whitespace-separated. Characters are Unicode code points, including whitespace. Sentences are separated by runs of . ! or ? followed by whitespace or the end. Paragraphs are non-empty blocks separated by a blank line. Reading time is 200 words per minute, rounded up.

Counts are estimates, not language-aware analysis. Abbreviations, text without spaces, and unusual punctuation can produce unexpected results. One visible grapheme may contain several code points.

## Development and testing
Edit index.html and reload it. No build step or dependencies are needed. For a smoke test, empty input should show zero; "Hello world. Another sentence!" should show 4 words, 30 characters, 2 sentences, 1 paragraph and 1 min. Check the example and clear buttons, and keyboard navigation. With nonempty text, cancel each button's confirmation and verify the text stays; accept and verify the action completes. With an empty field, the example should load without a prompt.

## Contributing
Bug reports and improvements are welcome. Describe the problem and reproduction steps, explain changes, and test them in a browser. Keep the tool offline and free of tracking.

## License
MIT. See LICENSE.