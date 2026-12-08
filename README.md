# Ex07 – Drawing using HTML5 Canvas

## Date: 06/12/2026

## AIM:

To design and develop a web application using HTML5 Canvas and JavaScript to transform a photograph of Lionel Messi into a Van Gogh-inspired painting using curved brushstrokes, colours and artistic effects.

## DESIGN STEPS:

### Step 1:
Create an HTML5 web page with a Canvas element to display the digital artwork.

### Step 2:
Create an image upload option to select a photograph of Lionel Messi.

### Step 3:
Use JavaScript to obtain the Canvas 2D context and process the uploaded image.

### Step 4:
Use pixel sampling, paths and curved drawing methods to generate artistic brushstrokes.

### Step 5:
Apply blue, yellow and golden colours with swirling patterns to create a Van Gogh-inspired painting effect.

### Step 6:
Provide a download option to save the final artwork as a PNG image.

### STEP 7:
Validate the HTML and CSS code and execute the web application using Django Localhost.

## ALGORITHM:

1. Create an HTML5 page with a Canvas element.
2. Add a file input to upload a photograph.
3. Load the selected image using JavaScript.
4. Obtain the Canvas 2D rendering context.
5. Read image pixel data using getImageData().
6. Sample pixels and determine their colours.
7. Generate curved brushstrokes using Canvas drawing methods.
8. Apply artistic colour blending and swirling effects.
9. Display the final painting on the Canvas.
10. Provide a button to download the artwork as a PNG file.

## PROGRAM:
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Messi - Van Gogh Inspired Canvas Art</title>
    <style>
        * { box-sizing: border-box; }
        body {
            margin: 0;
            min-height: 100vh;
            font-family: Arial, Helvetica, sans-serif;
            color: #f7f2df;
            text-align: center;
            background: radial-gradient(circle at top, #244f78, #10243e 58%, #091729);
            padding: 28px 16px 44px;
        }
        .app {
            width: min(960px, 100%);
            margin: 0 auto;
            padding: 26px;
            border: 1px solid rgba(255,255,255,.16);
            border-radius: 22px;
            background: rgba(7, 20, 37, .78);
            box-shadow: 0 18px 55px rgba(0,0,0,.35);
        }
        h1 { margin: 0 0 8px; font-size: clamp(1.55rem, 4vw, 2.4rem); }
        .subtitle { color: #c8d7e6; margin: 0 auto 22px; line-height: 1.5; max-width: 680px; }
        .controls {
            display: flex;
            justify-content: center;
            align-items: center;
            flex-wrap: wrap;
            gap: 12px;
            margin: 18px 0 22px;
        }
        input[type="file"] {
            max-width: 100%;
            padding: 11px;
            border: 1px solid #7da4c7;
            border-radius: 10px;
            color: #f7f2df;
            background: #142f4d;
        }
        button {
            border: 0;
            border-radius: 10px;
            padding: 12px 19px;
            font-size: 15px;
            font-weight: 700;
            cursor: pointer;
            color: #11243a;
            background: #f1c75b;
            transition: transform .15s, filter .15s;
        }
        button:hover { transform: translateY(-2px); filter: brightness(1.07); }
        button:disabled { opacity: .45; cursor: not-allowed; transform: none; }
        .canvas-wrap {
            width: min(680px, 100%);
            margin: 0 auto;
            padding: 10px;
            border-radius: 16px;
            background: linear-gradient(135deg, #e5b94f, #244f78, #172d4b);
            box-shadow: 0 12px 34px rgba(0,0,0,.4);
        }
        canvas {
            display: block;
            width: 100%;
            height: auto;
            background: #102c4b;
            border-radius: 9px;
        }
        #status { min-height: 24px; margin: 16px 0 0; color: #d9e6ef; font-size: 14px; }
        .note { margin: 12px auto 0; color: #aabed0; font-size: 12px; line-height: 1.5; max-width: 680px; }
    </style>
</head>
<body>
    <main class="app">
        <h1>Messi — A Starry Night Portrait</h1>
        <p class="subtitle">Upload a photo of Lionel Messi and turn it into a Van Gogh-inspired canvas painting with swirling brushstrokes and blue-and-gold colours.</p>

        <div class="controls">
            <input type="file" id="photoInput" accept="image/*" aria-label="Choose a Messi photo">
            <button id="paintButton" disabled>Paint Portrait</button>
            <button id="downloadButton" disabled>Download PNG</button>
        </div>

        <div class="canvas-wrap">
            <canvas id="artCanvas" width="640" height="640"></canvas>
        </div>
        <p id="status" role="status">Choose a photo to begin.</p>
        <p class="note">Tip: Use a clear, front-facing or three-quarter portrait for the best result. The selected image is processed locally in your browser and is not uploaded to a server.</p>
    </main>

    <script>
        const canvas = document.getElementById('artCanvas');
        const ctx = canvas.getContext('2d');
        const photoInput = document.getElementById('photoInput');
        const paintButton = document.getElementById('paintButton');
        const downloadButton = document.getElementById('downloadButton');
        const statusText = document.getElementById('status');

        const SIZE = 640;
        const SOURCE_SIZE = 480;
        let selectedImage = null;
        let hasArtwork = false;

        // Draw the opening message on the canvas.
        function drawWelcome() {
            const gradient = ctx.createLinearGradient(0, 0, SIZE, SIZE);
            gradient.addColorStop(0, '#173e68');
            gradient.addColorStop(1, '#091b32');
            ctx.fillStyle = gradient;
            ctx.fillRect(0, 0, SIZE, SIZE);
            ctx.fillStyle = '#f3cd69';
            ctx.textAlign = 'center';
            ctx.font = 'bold 28px Georgia';
            ctx.fillText('YOUR PORTRAIT,', SIZE / 2, 285);
            ctx.fillText('REIMAGINED AS ART', SIZE / 2, 325);
            ctx.font = '16px Arial';
            ctx.fillStyle = '#d6e3ef';
            ctx.fillText('Choose a photo to start painting', SIZE / 2, 370);
            drawStars();
        }

        function drawStars() {
            const stars = [
                [90, 100, 3], [520, 110, 4], [570, 250, 2], [105, 480, 3],
                [545, 520, 3], [440, 65, 2], [210, 555, 2], [60, 300, 2]
            ];
            ctx.save();
            stars.forEach(([x, y, r]) => {
                ctx.beginPath();
                ctx.arc(x, y, r, 0, Math.PI * 2);
                ctx.fillStyle = '#f5d36f';
                ctx.shadowColor = '#f5d36f';
                ctx.shadowBlur = 12;
                ctx.fill();
            });
            ctx.restore();
        }

        // Crop the selected photograph into a square off-screen canvas.
        function preparePhoto(image) {
            const source = document.createElement('canvas');
            source.width = SOURCE_SIZE;
            source.height = SOURCE_SIZE;
            const sourceCtx = source.getContext('2d', { willReadFrequently: true });
            const scale = Math.max(SOURCE_SIZE / image.width, SOURCE_SIZE / image.height);
            const cropWidth = SOURCE_SIZE / scale;
            const cropHeight = SOURCE_SIZE / scale;
            const cropX = (image.width - cropWidth) / 2;
            const cropY = (image.height - cropHeight) / 2;
            sourceCtx.drawImage(image, cropX, cropY, cropWidth, cropHeight, 0, 0, SOURCE_SIZE, SOURCE_SIZE);
            return sourceCtx.getImageData(0, 0, SOURCE_SIZE, SOURCE_SIZE);
        }

        function clamp(value, min, max) {
            return Math.max(min, Math.min(max, value));
        }

        // Blend sampled photo colours with a blue-and-gold painterly palette.
        function painterlyColour(r, g, b, x, y) {
            const brightness = (r + g + b) / 3;
            const palette = brightness > 175
                ? [244, 194, 87]       // warm golden highlights
                : brightness < 75
                    ? [27, 64, 111]    // deep ultramarine shadows
                    : [65, 119, 153];   // blue-teal midtones
            const blend = brightness > 175 ? 0.22 : 0.28;
            const wave = (Math.sin(x * 0.035) + Math.cos(y * 0.03) + 2) / 4;
            const amount = blend * (0.65 + wave * 0.55);
            const nr = Math.round(r * (1 - amount) + palette[0] * amount);
            const ng = Math.round(g * (1 - amount) + palette[1] * amount);
            const nb = Math.round(b * (1 - amount) + palette[2] * amount);
            return `rgb(${clamp(nr, 0, 255)}, ${clamp(ng, 0, 255)}, ${clamp(nb, 0, 255)})`;
        }

        // Create a spiral brushstroke in the background.
        function drawSpiral(cx, cy, radius, colour, lineWidth, rotation) {
            ctx.save();
            ctx.beginPath();
            for (let i = 0; i <= 90; i++) {
                const t = i / 90;
                const angle = rotation + t * Math.PI * 3.2;
                const r = radius * (1 - t * 0.78);
                const x = cx + Math.cos(angle) * r;
                const y = cy + Math.sin(angle) * r * 0.58;
                if (i === 0) ctx.moveTo(x, y);
                else ctx.lineTo(x, y);
            }
            ctx.strokeStyle = colour;
            ctx.lineWidth = lineWidth;
            ctx.lineCap = 'round';
            ctx.globalAlpha = 0.55;
            ctx.stroke();
            ctx.restore();
        }

        function paintPortrait() {
            if (!selectedImage) return;
            statusText.textContent = 'Painting in progress…';
            paintButton.disabled = true;
            downloadButton.disabled = true;

            // Use a short delay so the status message appears before drawing starts.
            setTimeout(() => {
                try {
                    const pixels = preparePhoto(selectedImage);
                    const data = pixels.data;
                    const scale = SIZE / SOURCE_SIZE;

                    ctx.fillStyle = '#102b4b';
                    ctx.fillRect(0, 0, SIZE, SIZE);

                    // Paint small curved strokes sampled from the photograph.
                    const step = 4;
                    for (let y = 2; y < SOURCE_SIZE - 2; y += step) {
                        for (let x = 2; x < SOURCE_SIZE - 2; x += step) {
                            const index = (y * SOURCE_SIZE + x) * 4;
                            const r = data[index];
                            const g = data[index + 1];
                            const b = data[index + 2];
                            const brightness = (r + g + b) / 3;

                            // A gentle vortex flow gives the strokes a swirling direction.
                            const dx = x - SOURCE_SIZE * 0.52;
                            const dy = y - SOURCE_SIZE * 0.47;
                            const swirl = Math.atan2(dy, dx) + 0.42 * Math.sin(x * 0.025) + 0.22 * Math.cos(y * 0.03);
                            const angle = swirl + 0.35;
                            const length = 5 + (brightness / 255) * 8 + Math.random() * 3;
                            const x1 = x * scale;
                            const y1 = y * scale;
                            const x2 = x1 + Math.cos(angle) * length;
                            const y2 = y1 + Math.sin(angle) * length;
                            const bend = (Math.random() - 0.5) * 7;

                            ctx.beginPath();
                            ctx.moveTo(x1, y1);
                            ctx.quadraticCurveTo(
                                (x1 + x2) / 2 - Math.sin(angle) * bend,
                                (y1 + y2) / 2 + Math.cos(angle) * bend,
                                x2, y2
                            );
                            ctx.strokeStyle = painterlyColour(r, g, b, x, y);
                            ctx.globalAlpha = 0.72 + Math.random() * 0.25;
                            ctx.lineWidth = 2 + Math.random() * 2.5;
                            ctx.lineCap = 'round';
                            ctx.stroke();
                        }
                    }
                    ctx.globalAlpha = 1;

                    // Add decorative night-sky swirls around the outside of the portrait.
                    drawSpiral(100, 105, 78, '#e9bd55', 5, 0.2);
                    drawSpiral(540, 120, 86, '#75b7c8', 5, 1.1);
                    drawSpiral(100, 535, 72, '#75b7c8', 4, 2.2);
                    drawSpiral(545, 520, 82, '#e9bd55', 5, 2.8);
                    drawStars();

                    // Add a fine golden frame.
                    ctx.strokeStyle = '#e9bd55';
                    ctx.lineWidth = 7;
                    ctx.strokeRect(9, 9, SIZE - 18, SIZE - 18);
                    ctx.strokeStyle = 'rgba(255, 239, 190, 0.65)';
                    ctx.lineWidth = 1.5;
                    ctx.strokeRect(19, 19, SIZE - 38, SIZE - 38);

                    hasArtwork = true;
                    downloadButton.disabled = false;
                    statusText.textContent = 'Your Van Gogh-inspired Messi portrait is ready!';
                } catch (error) {
                    console.error(error);
                    statusText.textContent = 'Could not process this image. Please choose another photo.';
                } finally {
                    paintButton.disabled = false;
                }
            }, 40);
        }

        photoInput.addEventListener('change', (event) => {
            const file = event.target.files && event.target.files[0];
            if (!file) return;
            if (!file.type.startsWith('image/')) {
                statusText.textContent = 'Please select an image file.';
                return;
            }
            const reader = new FileReader();
            reader.onload = () => {
                const image = new Image();
                image.onload = () => {
                    selectedImage = image;
                    paintButton.disabled = false;
                    statusText.textContent = 'Photo loaded. Click Paint Portrait.';
                    hasArtwork = false;
                    downloadButton.disabled = true;
                };
                image.onerror = () => {
                    statusText.textContent = 'This image could not be opened. Try another file.';
                };
                image.src = reader.result;
            };
            reader.onerror = () => statusText.textContent = 'Could not read this file.';
            reader.readAsDataURL(file);
        });

        paintButton.addEventListener('click', paintPortrait);

        downloadButton.addEventListener('click', () => {
            if (!hasArtwork) return;
            const link = document.createElement('a');
            link.download = 'messi-van-gogh-canvas-art.png';
            link.href = canvas.toDataURL('image/png');
            link.click();
        });

        drawWelcome();
    </script>
</body>
</html>

```

## OUTPUT:
![alt text](<Screenshot 2026-12-08 111203.png>)
![alt text](<Screenshot 2026-12-08 111258.png>)
![alt text](messi-van-gogh-canvas-art.png)
## RESULT:

Thus, a Van Gogh-inspired digital painting application was successfully designed and developed using HTML5 Canvas and JavaScript.