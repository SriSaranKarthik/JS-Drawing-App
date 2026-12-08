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
<html>
<head>
    <title>Messi Painting</title>
    <style>
        body {
            font-family: Arial;
            background-color: lightblue;
            text-align: center;
        }

        .container {
            background-color: white;
            width: 550px;
            max-width: 90%;
            margin: 40px auto;
            padding: 20px;
            border-radius: 10px;
        }

        canvas {
            border: 2px solid navy;
            max-width: 100%;
            height: auto;
            margin-top: 15px;
        }

        button {
            background-color: navy;
            color: white;
            border: none;
            padding: 10px 15px;
            margin: 8px;
            cursor: pointer;
            border-radius: 5px;
        }

        button:hover {
            background-color: blue;
        }
    </style>
</head>
<body>

    <div class="container">
        <h2>Van Gogh Style Messi Painting</h2>
        <p>Upload a Messi photo and create a painting.</p>

        <input type="file" id="photo" accept="image/*">
        <br>
        <button onclick="makePainting()">Make Painting</button>
        <button onclick="downloadImage()">Download</button>
        <br>

        <canvas id="myCanvas" width="500" height="500"></canvas>
    </div>

    <script>
        var canvas = document.getElementById("myCanvas");
        var ctx = canvas.getContext("2d");
        var photo = new Image();
        var imageLoaded = false;

        // Load the selected photo
        document.getElementById("photo").onchange = function(event) {
            var file = event.target.files[0];

            if (file) {
                photo.onload = function() {
                    imageLoaded = true;
                    ctx.clearRect(0, 0, 500, 500);
                    ctx.drawImage(photo, 0, 0, 500, 500);
                };

                photo.src = URL.createObjectURL(file);
            }
        };

        // Draw the photo with simple curved brush strokes
        function makePainting() {
            if (imageLoaded == false) {
                alert("Please select a photo first");
                return;
            }

            ctx.drawImage(photo, 0, 0, 500, 500);
            var pixels = ctx.getImageData(0, 0, 500, 500).data;

            for (var y = 5; y < 500; y = y + 9) {
                for (var x = 5; x < 500; x = x + 9) {
                    var i = (y * 500 + x) * 4;
                    var r = pixels[i];
                    var g = pixels[i + 1];
                    var b = pixels[i + 2];

                    // Choose simple blue and yellow painting colours
                    if (b > r) {
                        ctx.strokeStyle = "#24558a";
                    } else if (r > 150 && g > 100) {
                        ctx.strokeStyle = "#e5bd4b";
                    } else {
                        ctx.strokeStyle = "#6b8799";
                    }

                    ctx.beginPath();
                    ctx.moveTo(x, y);
                    ctx.quadraticCurveTo(x + 5, y - 5, x + 10, y + 3);
                    ctx.lineWidth = 3;
                    ctx.lineCap = "round";
                    ctx.stroke();
                }
            }

            // Add a few simple swirls in the corners
            ctx.strokeStyle = "#f0c34e";
            ctx.lineWidth = 4;

            for (var j = 0; j < 4; j++) {
                ctx.beginPath();
                ctx.arc(60 + j * 125, 40, 20, 0, Math.PI * 1.5);
                ctx.stroke();
            }
        }

        // Save the canvas as an image
        function downloadImage() {
            var link = document.createElement("a");
            link.download = "messi-painting.png";
            link.href = canvas.toDataURL("image/png");
            link.click();
        }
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
