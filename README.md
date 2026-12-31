# CutCheck

[Open CutCheck in your browser](https://1wonderofu10-afk.github.io/cutcheck/) · Drop a UTF-8 SRT file up to 5 MB or paste its text. Adjust the limits and download the plain text report. Reports may contain dialogue. Keep them private.

Check an SRT subtitle file for timing and readability issues offline, in a browser. The interface is in Russian.

[Руководство на русском](README.ru.md)

## Who uses this and why it matters

CutCheck is designed for video editors who need to check subtitles before delivering a cut. A short caption can disappear too quickly to read, and a mistyped timestamp can leave two captions on screen at once. Reviewing a timeline by eye can miss both. CutCheck lists the affected blocks with their original timestamps and text so an editor can locate them in the source file. The check runs locally, which lets editors inspect unpublished dialogue without uploading a client’s transcript. External usage has not yet been measured.

## Quick start

1. Download the project via **Code → Download ZIP** and extract it.
2. Open **index.html** in a browser. Choose **example.srt** or click **Проверить пример**.
3. Block 2 overlaps block 1 by 200 ms and is too fast. In a copy of the sample change the second time range to `00:00:02,000 --> 00:00:04,000`. Load the copy to see zero warnings.
4. Choose your own UTF-8 SRT. Edit the original in your subtitle editor and check the new export. CutCheck never modifies it.

## Limits

The defaults flag more than two lines, over 32 characters per line or over 17 characters per second. These are review prompts, not delivery requirements. Separate blocks with blank lines. Use HH:MM:SS,mmm timestamps. Correct out-of-order blocks before checking overlaps again. Advanced styling and positioning are unsupported.

## Maintenance and reporting

Project contact: [@1wonderofu10-afk](https://github.com/1wonderofu10-afk). Open an issue with your browser version, expected and actual output, and a small made-up SRT sample. Never post private transcripts.

Run `node test.cjs` with Node.js 18+ to test parsing. The app itself requires no installation.

[MIT license](LICENSE)
