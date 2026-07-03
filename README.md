# urban-waddle
It's about wallpaper chugging according to mood
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Interactive Art Canvas</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.9.0/p5.min.js"></script>
    <style>
        body {
            margin: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            display: flex;
            height: 100vh;
            background-color: #121212;
            color: #e0e0e0;
            overflow: hidden;
        }

        /* Left Sidebar Controls */
        #controls {
            width: 320px;
            padding: 30px;
            background-color: #1e1e1e;
            box-shadow: 2px 0 10px rgba(0,0,0,0.5);
            display: flex;
            flex-direction: column;
            gap: 25px;
            z-index: 10;
        }

        h2 {
            margin-top: 0;
            color: #ffffff;
            font-size: 1.5rem;
            border-bottom: 1px solid #333;
            padding-bottom: 10px;
        }

        .control-group {
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        label {
            font-size: 0.9rem;
            color: #aaa;
        }

        input[type="range"] {
            width: 100%;
            accent-color: #00adb5;
        }

        /* Right Canvas Area */
        #canvas-container {
            flex-grow: 1;
            display: flex;
            justify-content: center;
            align-items: center;
            background-color: #111;
            position: relative;
        }
    </style>
</head>
<body>

    <div id="controls">
        <h2>Living Canvas</h2>
        
        <div class="control-group">
            <label for="timeSlider">Time of Day (Atmosphere)</label>
            <input type="range" id="timeSlider" min="0" max="100" value="20">
        </div>

        <div class="control-group">
            <label for="starSlider">Star/Particle Density</label>
            <input type="range" id="starSlider" min="0" max="200" value="50">
        </div>

        <div class="control-group">
            <label for="windSlider">Wind Speed (Wave Motion)</label>
            <input type="range" id="windSlider" min="1" max="10" value="3">
        </div>
    </div>

    <div id="canvas-container"></div>

    <script>
        // --- P5.JS CREATIVE ART LOGIC ---
        let timeSlider, starSlider, windSlider;
        let stars = [];

        function setup() {
            // Attach the canvas to our HTML container
            let container = document.getElementById('canvas-container');
            let canvas = createCanvas(container.clientWidth, container.clientHeight);
            canvas.parent('canvas-container');

            // Reference our HTML sliders
            timeSlider = document.getElementById('timeSlider');
            starSlider = document.getElementById('starSlider');
            windSlider = document.getElementById('windSlider');

            // Generate random star positions ahead of time
            for (let i = 0; i < 200; i++) {
                stars.push({
                    x: random(width),
                    y: random(height * 0.6),
                    size: random(1, 3)
                });
            }
        }

        function draw() {
            // 1. Technical Input Mapping
            let timeVal = timeSlider.value;
            let starCount = starSlider.value;
            let windSpeed = windSlider.value * 0.02;

            // 2. Creative Output: Dynamic Sky Color
            // Transitions from Sunset Orange to Twilight, then Deep Cosmic Blue
            let sunset = color('#ff7e5f');
            let twilight = color('#2c3e50');
            let midnight = color('#0f2027');
            
            let skyColor;
            if (timeVal < 50) {
                skyColor = lerpColor(sunset, twilight, timeVal / 50);
            } else {
                skyColor = lerpColor(twilight, midnight, (timeVal - 50) / 50);
            }
            background(skyColor);

            // 3. Render Stars (Quantity controlled by slider)
            fill(255, 255, 255, map(timeVal, 0, 100, 50, 255)); // Stars fade in as it gets darker
            noStroke();
            for (let i = 0; i < starCount; i++) {
                ellipse(stars[i].x, stars[i].y, stars[i].size);
            }

            // 4. Render Dynamic Mountains/Waves using Math (Trigonometry)
            // The wind slider speeds up the frameCount multiplier, changing the wave speed
            stroke('#111');
            fill(20, 24, 30);
            beginShape();
            vertex(0, height);
            for (let x = 0; x <= width; x += 10) {
                let y = height * 0.7 + sin(x * 0.005 + frameCount * windSpeed) * 30;
                vertex(x, y);
            }
            vertex(width, height);
            endShape(CLOSE);
        }

        // Keep canvas responsive if browser window changes size
        function windowResized() {
            let container = document.getElementById('canvas-container');
            resizeCanvas(container.clientWidth, container.clientHeight);
        }
    </script>
</body>
</html>
