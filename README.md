# Arc Text Generator 🌈

A simple HTML web application that draws text on an arc using HTML5 Canvas.

## Features

- **Text Input**: Enter any text to display on an arc
- **Font Size Control**: Adjust the font size from 10-500px
- **Angle Control**: Set start and end angles (in degrees) to position your text
- **Canvas Drawing**: 1080 x 1080 pixel canvas with arc text rendering
- **Download**: Save your creation as a PNG image

## Usage

1. Open `index.html` in your web browser
2. Enter your desired text in the "Text" field
3. Adjust the font size (in pixels)
4. Set the start angle (where text begins)
5. Set the end angle (where text ends)
6. Click "Draw Text" to render the text on the canvas
7. Click "Download" to save the canvas as an image

## Angle Reference

- 0° = Right (3 o'clock position)
- 90° = Bottom (6 o'clock position)
- 180° = Left (9 o'clock position)
- 270° = Top (12 o'clock position)
- 360° = Right (complete circle back to start)

## Examples

- **Semi-circle arc (bottom)**: Start Angle: 180°, End Angle: 360°
- **Semi-circle arc (top)**: Start Angle: 0°, End Angle: 180°
- **Full circle**: Start Angle: 0°, End Angle: 360°
- **Quarter circle**: Start Angle: 0°, End Angle: 90°

## Technical Details

- Canvas size: 1080 x 1080 pixels
- Export format: PNG
- No external dependencies - pure HTML, CSS, and JavaScript

## Live Demo

Simply open `index.html` in any modern web browser. No build process or server required!