# cewok

Base64 and hex detection tool: cewok examines an unknown string, names the likely encodings and decodes it layer by layer.

## A familiar moment

You find a value in a config file or a cookie that ends in `==` and want to know what is inside. Sometimes the answer is base64 of gzip of JSON, and unwrapping that by hand takes four commands and a guess at each step.

## Usage

```sh
cewok 'H4sIAAAAAAAAA6tWykvMTVWyUkpKLEpV'
pbpaste | cewok --all
cewok --depth 2 --raw token.txt > out.bin
```

Each layer is printed with its name and size, and the last one is shown in full if it is text.

## Recognized layers

- Standard and URL safe base64, padded or not.
- Base32 and base16.
- Percent encoding and HTML entities.
- Gzip, zlib and raw deflate.
- JSON Web Token structure, header and payload only.

## Ambiguity

Many short strings are valid in several encodings at once; `cafe` is both hex and base64. cewok scores each candidate by how plausible the decoded bytes are, favouring valid UTF-8, known magic numbers and balanced JSON, and discards the rest. With `--all` you see the rejected readings and their scores, which helps when the data really is random binary.

## Tokens and secrets

A decoded JWT is shown without checking its signature, and the output says so on the first line. Decoding is not verification. Nothing is sent anywhere, which is the reason to use a local program rather than a web page for strings that may be live credentials.

## Guard rails

Decompression stops at 50 MiB unless `--max` raises it, so a hostile bomb cannot fill the disk. Recursion stops at eight layers by default. Binary results are summarised with a hex preview and never dumped to a terminal, because stray control sequences can leave the session unreadable.

## Return values

0 means at least one layer was decoded, 1 means the input did not look encoded and 2 means it could not be read.

## Whitespace

Line breaks and spaces inside the input are removed before decoding, as PEM blocks and email bodies wrap long values. The `-----BEGIN` armour lines are recognised and set aside, and their label is reported as the outermost layer.

## JSON output

With `--json` the result is an array of layers, each giving the codec, input length, output length and score. That is enough to script a reverse transformation when you need to edit the inner value and wrap it up again. The `--wrap` command does this for you, taking the edited payload and the recorded layer list.

## Character sets

A decoded result that is not UTF-8 is tested for UTF-16 by looking for the alternating zero bytes typical of Latin text, which is common in values produced by Windows services. The detected charset is shown next to the preview.

## What it does not do

It does not break encryption. Output that looks uniformly random is reported as such, with its length, and a length that is a multiple of sixteen is mentioned as a hint of a block cipher.

## Batch mode

`--lines` treats every input line as a separate value and prints one summary row for each, useful when a database column holds a mixture of encodings. The summary row lists the layer chain only, so secrets stored in such a column are not spilled onto the screen.
