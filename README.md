# Image to ASCII Art Converter

A small Java application that downloads an image by URL and converts it into ASCII art: text made of characters that together reproduce the picture.

![Result example](pics/result.png)

Built as a training project during the Java part of my Android development course (January 2024). The HTTP server and the web page were provided by the course; the converter logic is my own work.

## How it works

1. The image is downloaded from the given URL.
2. Its aspect ratio is checked against the configured maximum. If the image is too wide, a `BadImageSizeException` is thrown.
3. The image is scaled down proportionally to fit the maximum width and height.
4. The scaled image is redrawn in grayscale.
5. Each pixel's brightness (0–255) is mapped to a character by the color schema: darker areas get denser characters, lighter areas get lighter ones.
6. Every character is written twice in a row to compensate for the height of text lines, and the result is returned as a `String`.

![Brightness to characters](pics/symbols.png)

## Project structure

| Class / interface | Purpose |
|---|---|
| `TextGraphicsConverter` | Converter interface: `convert(url)` plus size, ratio and schema settings |
| `TextGraphicsConverterMyVersion` | My implementation of the converter |
| `TextColorSchema` | Interface that maps a brightness value to a character |
| `TextColorDefault` | Default schema: `# $ @ % * + - '` |
| `BadImageSizeException` | Thrown when the image aspect ratio exceeds the limit |
| `GServer` | Local HTTP server with a simple web page (provided by the course) |
| `Main` | Entry point: starts the server, or converts an image directly to the console |

## Settings

The converter can be configured before conversion:

    converter.setMaxWidth(300);
    converter.setMaxHeight(300);
    converter.setMaxRatio(4);
    converter.setTextColorSchema(schema);

- **Max width / max height:** the image is scaled down proportionally if it exceeds either limit.
- **Max ratio:** maximum allowed width-to-height ratio of the source image.
- **Color schema:** any implementation of `TextColorSchema` can replace the default character set.

![Different size settings](pics/parameters.png)

## Run

Open the project in IntelliJ IDEA and run `Main`. The server starts on `http://localhost:8888`: paste an image URL into the page and press convert.

## Tech

Java, `javax.imageio`, `java.awt` (image scaling and grayscale conversion), `com.sun.net.httpserver`.
