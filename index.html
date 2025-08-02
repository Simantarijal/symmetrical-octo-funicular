<!DOCTYPE html>

<html lang="en">

<head>

    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Mobile Minecraft Clone</title>

    <style>

        * {

            margin: 0;

            padding: 0;

            box-sizing: border-box;

        }

        body {

            font-family: 'Courier New', monospace;

            background: linear-gradient(135deg, #87CEEB, #98FB98);

            overflow: hidden;

            touch-action: manipulation;

        }

        #gameContainer {

            width: 100vw;

            height: 100vh;

            position: relative;

        }

        #canvas {

            display: block;

            background: linear-gradient(to bottom, #87CEEB 0%, #98FB98 100%);

            cursor: crosshair;

        }

        #ui {

            position: absolute;

            top: 0;

            left: 0;

            width: 100%;

            height: 100%;

            pointer-events: none;

            z-index: 100;

        }

        #inventory {

            position: absolute;

            bottom: 20px;

            left: 50%;

            transform: translateX(-50%);

            display: flex;

            gap: 10px;

            pointer-events: all;

        }

        .block-btn {

            width: 60px;

            height: 60px;

            border: 3px solid #333;

            border-radius: 8px;

            cursor: pointer;

            transition: all 0.2s;

            display: flex;

            align-items: center;

            justify-content: center;

            font-size: 12px;

            font-weight: bold;

            color: #333;

            text-shadow: 1px 1px 0px rgba(255,255,255,0.5);

        }

        .block-btn:hover, .block-btn.active {

            transform: scale(1.1);

            border-color: #FFD700;

            box-shadow: 0 0 10px rgba(255, 215, 0, 0.5);

        }

        .grass { background: linear-gradient(to bottom, #90EE90, #228B22); }

        .dirt { background: linear-gradient(to bottom, #D2691E, #8B4513); }

        .stone { background: linear-gradient(to bottom, #A9A9A9, #696969); }

        .wood { background: linear-gradient(to bottom, #DEB887, #8B7355); }

        .leaves { background: linear-gradient(to bottom, #9ACD32, #556B2F); }

        .water { background: linear-gradient(to bottom, #4169E1, #0000CD); }

        #controls {

            position: absolute;

            top: 20px;

            right: 20px;

            display: flex;

            flex-direction: column;

            gap: 10px;

            pointer-events: all;

        }

        .control-btn {

            padding: 10px 15px;

            background: rgba(0, 0, 0, 0.7);

            color: white;

            border: none;

            border-radius: 5px;

            cursor: pointer;

            font-size: 14px;

            transition: all 0.2s;

        }

        .control-btn:hover {

            background: rgba(0, 0, 0, 0.9);

            transform: scale(1.05);

        }

        #modeIndicator {

            position: absolute;

            top: 20px;

            left: 20px;

            background: rgba(0, 0, 0, 0.7);

            color: white;

            padding: 10px 15px;

            border-radius: 5px;

            font-size: 14px;

            pointer-events: none;

        }

        #touchControls {

            position: absolute;

            bottom: 20px;

            right: 20px;

            display: flex;

            flex-direction: column;

            gap: 10px;

            pointer-events: all;

        }

        .touch-btn {

            width: 50px;

            height: 50px;

            background: rgba(0, 0, 0, 0.7);

            color: white;

            border: none;

            border-radius: 50%;

            font-size: 20px;

            cursor: pointer;

            transition: all 0.2s;

            display: flex;

            align-items: center;

            justify-content: center;

        }

        .touch-btn:active {

            background: rgba(0, 0, 0, 0.9);

            transform: scale(0.95);

        }

        @media (max-width: 768px) {

            .block-btn {

                width: 50px;

                height: 50px;

                font-size: 10px;

            }

            

            #inventory {

                bottom: 10px;

                gap: 5px;

            }

            

            #controls {

                top: 10px;

                right: 10px;

            }

            

            .control-btn {

                padding: 8px 12px;

                font-size: 12px;

            }

        }

    </style>

</head>

<body>

    <div id="gameContainer">

        <canvas id="canvas"></canvas>

        <div id="ui">

            <div id="modeIndicator">Build Mode</div>

            

            <div id="controls">

                <button class="control-btn" onclick="toggleMode()">Toggle Mode</button>

                <button class="control-btn" onclick="clearWorld()">Clear World</button>

                <button class="control-btn" onclick="generateTerrain()">Generate Terrain</button>

            </div>

            <div id="inventory">

                <div class="block-btn grass active" data-type="grass">Grass</div>

                <div class="block-btn dirt" data-type="dirt">Dirt</div>

                <div class="block-btn stone" data-type="stone">Stone</div>

                <div class="block-btn wood" data-type="wood">Wood</div>

                <div class="block-btn leaves" data-type="leaves">Leaves</div>

                <div class="block-btn water" data-type="water">Water</div>

            </div>

            <div id="touchControls">

                <button class="touch-btn" onmousedown="startMoving('up')" onmouseup="stopMoving()" ontouchstart="startMoving('up')" ontouchend="stopMoving()">↑</button>

                <div style="display: flex; gap: 10px;">

                    <button class="touch-btn" onmousedown="startMoving('left')" onmouseup="stopMoving()" ontouchstart="startMoving('left')" ontouchend="stopMoving()">←</button>

                    <button class="touch-btn" onmousedown="startMoving('right')" onmouseup="stopMoving()" ontouchstart="startMoving('right')" ontouchend="stopMoving()">→</button>

                </div>

                <button class="touch-btn" onmousedown="startMoving('down')" onmouseup="stopMoving()" ontouchstart="startMoving('down')" ontouchend="stopMoving()">↓</button>

            </div>

        </div>

    </div>

    <script>

        const canvas = document.getElementById('canvas');

        const ctx = canvas.getContext('2d');

        

        // Set canvas size to full viewport

        function resizeCanvas() {

            canvas.width = window.innerWidth;

            canvas.height = window.innerHeight;

        }

        resizeCanvas();

        window.addEventListener('resize', resizeCanvas);

        // Game state

        let world = {};

        let selectedBlock = 'grass';

        let isBuilding = true;

        let camera = { x: 0, y: 0 };

        let blockSize = 40;

        let moving = { up: false, down: false, left: false, right: false };

        // Block colors

        const blockColors = {

            grass: ['#90EE90', '#228B22'],

            dirt: ['#D2691E', '#8B4513'],

            stone: ['#A9A9A9', '#696969'],

            wood: ['#DEB887', '#8B7355'],

            leaves: ['#9ACD32', '#556B2F'],

            water: ['#4169E1', '#0000CD']

        };

        // Initialize with some terrain

        function generateTerrain() {

            world = {};

            const width = Math.floor(canvas.width / blockSize) + 4;

            const height = Math.floor(canvas.height / blockSize) + 4;

            

            // Generate simple terrain

            for (let x = -width/2; x < width/2; x++) {

                const groundHeight = Math.floor(height/2 + Math.sin(x * 0.1) * 3);

                

                for (let y = groundHeight; y < height/2 + 5; y++) {

                    if (y === groundHeight) {

                        setBlock(x, y, 'grass');

                    } else if (y < groundHeight + 3) {

                        setBlock(x, y, 'dirt');

                    } else {

                        setBlock(x, y, 'stone');

                    }

                }

                

                // Add some trees

                if (Math.random() < 0.1 && x % 3 === 0) {

                    const treeHeight = 3 + Math.floor(Math.random() * 3);

                    for (let i = 1; i <= treeHeight; i++) {

                        setBlock(x, groundHeight - i, 'wood');

                    }

                    // Add leaves

                    for (let lx = -2; lx <= 2; lx++) {

                        for (let ly = -2; ly <= 1; ly++) {

                            if (Math.random() < 0.7) {

                                setBlock(x + lx, groundHeight - treeHeight + ly, 'leaves');

                            }

                        }

                    }

                }

            }

        }

        function setBlock(x, y, type) {

            const key = `${x},${y}`;

            if (type) {

                world[key] = type;

            } else {

                delete world[key];

            }

        }

        function getBlock(x, y) {

            return world[`${x},${y}`];

        }

        function drawBlock(x, y, type) {

            const screenX = (x * blockSize) - camera.x + canvas.width / 2;

            const screenY = (y * blockSize) - camera.y + canvas.height / 2;

            

            if (screenX < -blockSize || screenX > canvas.width || 

                screenY < -blockSize || screenY > canvas.height) {

                return;

            }

            const colors = blockColors[type];

            const gradient = ctx.createLinearGradient(screenX, screenY, screenX, screenY + blockSize);

            gradient.addColorStop(0, colors[0]);

            gradient.addColorStop(1, colors[1]);

            

            ctx.fillStyle = gradient;

            ctx.fillRect(screenX, screenY, blockSize, blockSize);

            

            // Add block outline

            ctx.strokeStyle = '#333';

            ctx.lineWidth = 1;

            ctx.strokeRect(screenX, screenY, blockSize, blockSize);

            

            // Add some texture

            ctx.fillStyle = 'rgba(255, 255, 255, 0.1)';

            ctx.fillRect(screenX + 2, screenY + 2, blockSize - 4, 2);

        }

        function render() {

            // Clear canvas with sky gradient

            const gradient = ctx.createLinearGradient(0, 0, 0, canvas.height);

            gradient.addColorStop(0, '#87CEEB');

            gradient.addColorStop(1, '#98FB98');

            ctx.fillStyle = gradient;

            ctx.fillRect(0, 0, canvas.width, canvas.height);

            // Draw world

            const startX = Math.floor((camera.x - canvas.width/2) / blockSize) - 1;

            const endX = Math.floor((camera.x + canvas.width/2) / blockSize) + 1;

            const startY = Math.floor((camera.y - canvas.height/2) / blockSize) - 1;

            const endY = Math.floor((camera.y + canvas.height/2) / blockSize) + 1;

            for (let x = startX; x <= endX; x++) {

                for (let y = startY; y <= endY; y++) {

                    const block = getBlock(x, y);

                    if (block) {

                        drawBlock(x, y, block);

                    }

                }

            }

            // Draw grid in build mode

            if (isBuilding) {

                ctx.strokeStyle = 'rgba(255, 255, 255, 0.2)';

                ctx.lineWidth = 1;

                

                for (let x = startX; x <= endX; x++) {

                    const screenX = (x * blockSize) - camera.x + canvas.width / 2;

                    ctx.beginPath();

                    ctx.moveTo(screenX, 0);

                    ctx.lineTo(screenX, canvas.height);

                    ctx.stroke();

                }

                

                for (let y = startY; y <= endY; y++) {

                    const screenY = (y * blockSize) - camera.y + canvas.height / 2;

                    ctx.beginPath();

                    ctx.moveTo(0, screenY);

                    ctx.lineTo(canvas.width, screenY);

                    ctx.stroke();

                }

            }

        }

        function getWorldCoords(clientX, clientY) {

            const rect = canvas.getBoundingClientRect();

            const canvasX = clientX - rect.left;

            const canvasY = clientY - rect.top;

            

            const worldX = Math.floor((canvasX - canvas.width/2 + camera.x) / blockSize);

            const worldY = Math.floor((canvasY - canvas.height/2 + camera.y) / blockSize);

            

            return { x: worldX, y: worldY };

        }

        // Event handlers

        canvas.addEventListener('click', (e) => {

            const coords = getWorldCoords(e.clientX, e.clientY);

            

            if (isBuilding) {

                setBlock(coords.x, coords.y, selectedBlock);

            } else {

                setBlock(coords.x, coords.y, null);

            }

        });

        // Touch support

        canvas.addEventListener('touchstart', (e) => {

            e.preventDefault();

            const touch = e.touches[0];

            const coords = getWorldCoords(touch.clientX, touch.clientY);

            

            if (isBuilding) {

                setBlock(coords.x, coords.y, selectedBlock);

            } else {

                setBlock(coords.x, coords.y, null);

            }

        });

        // Inventory selection

        document.querySelectorAll('.block-btn').forEach(btn => {

            btn.addEventListener('click', () => {

                document.querySelectorAll('.block-btn').forEach(b => b.classList.remove('active'));

                btn.classList.add('active');

                selectedBlock = btn.dataset.type;

            });

        });

        // Movement

        function updateMovement() {

            const speed = 5;

            if (moving.up) camera.y -= speed;

            if (moving.down) camera.y += speed;

            if (moving.left) camera.x -= speed;

            if (moving.right) camera.x += speed;

        }

        function startMoving(direction) {

            moving[direction] = true;

        }

        function stopMoving() {

            moving.up = moving.down = moving.left = moving.right = false;

        }

        // Keyboard controls

        document.addEventListener('keydown', (e) => {

            switch(e.code) {

                case 'ArrowUp':

                case 'KeyW':

                    moving.up = true;

                    break;

                case 'ArrowDown':

                case 'KeyS':

                    moving.down = true;

                    break;

                case 'ArrowLeft':

                case 'KeyA':

                    moving.left = true;

                    break;

                case 'ArrowRight':

                case 'KeyD':

                    moving.right = true;

                    break;

                case 'Space':

                    e.preventDefault();

                    toggleMode();

                    break;

            }

        });

        document.addEventListener('keyup', (e) => {

            switch(e.code) {

                case 'ArrowUp':

                case 'KeyW':

                    moving.up = false;

                    break;

                case 'ArrowDown':

                case 'KeyS':

                    moving.down = false;

                    break;

                case 'ArrowLeft':

                case 'KeyA':

                    moving.left = false;

                    break;

                case 'ArrowRight':

                case 'KeyD':

                    moving.right = false;

                    break;

            }

        });

        // UI functions

        function toggleMode() {

            isBuilding = !isBuilding;

            document.getElementById('modeIndicator').textContent = isBuilding ? 'Build Mode' : 'Destroy Mode';

        }

        function clearWorld() {

            world = {};

        }

        // Game loop

        function gameLoop() {

            updateMovement();

            render();

            requestAnimationFrame(gameLoop);

        }

        // Start the game

        generateTerrain();

        gameLoop();

        // Prevent context menu on long press

        canvas.addEventListener('contextmenu', e => e.preventDefault());

    </script>

</body>

</html>