<!DOCTYPE html>
<html>
<head>
    <title>Simple JS Pac-Man</title>
    <style>
        body { background: #111; display: flex; flex-direction: column; align-items: center; color: white; font-family: sans-serif; }
        canvas { border: 4px solid #222; background: #000; box-shadow: 0 0 20px rgba(0,0,0,0.5); }
        .stats { margin: 10px; font-size: 20px; }
    </style>
</head>
<body>
    <div class="stats">Score: <span id="score">0</span></div>
    <canvas id="gameCanvas" width="570" height="390"></canvas>

<script>
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");
const scoreEl = document.getElementById("score");

const TILE_SIZE = 30;
let score = 0;

// 1 = Wall, 0 = Pellet, 2 = Empty
const map = [
    [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
    [1,0,0,0,0,0,0,0,1,0,0,0,0,0,0,0,0,0,1],
    [1,0,1,1,0,1,1,0,1,0,1,1,0,1,1,0,1,0,1],
    [1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1],
    [1,0,1,1,0,1,0,1,1,1,1,1,0,1,0,1,1,0,1],
    [1,0,0,0,0,1,0,0,0,1,0,0,0,1,0,0,0,0,1],
    [1,1,1,1,0,1,1,1,2,1,2,1,1,1,0,1,1,1,1],
    [1,0,0,0,0,1,0,0,0,0,0,0,0,1,0,0,0,0,1],
    [1,0,1,1,0,1,0,1,1,1,1,1,0,1,0,1,1,0,1],
    [1,0,0,0,0,0,0,0,0,1,0,0,0,0,0,0,0,0,1],
    [1,0,1,1,0,1,1,0,1,0,1,1,0,1,1,0,1,0,1],
    [1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1],
    [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1]
];

const player = { x: 1, y: 1, dirX: 0, dirY: 0, nextDirX: 0, nextDirY: 0 };
const ghost = { x: 9, y: 7, dirX: 1, dirY: 0 };

// Controls
window.addEventListener("keydown", (e) => {
    if (e.key === "ArrowUp")    { player.nextDirX = 0;  player.nextDirY = -1; }
    if (e.key === "ArrowDown")  { player.nextDirX = 0;  player.nextDirY = 1;  }
    if (e.key === "ArrowLeft")  { player.nextDirX = -1; player.nextDirY = 0;  }
    if (e.key === "ArrowRight") { player.nextDirX = 1;  player.nextDirY = 0;  }
});

function update() {
    // Attempt to change direction if path is clear
    if (map[player.y + player.nextDirY][player.x + player.nextDirX] !== 1) {
        player.dirX = player.nextDirX;
        player.dirY = player.nextDirY;
    }

    // Move Player
    if (map[player.y + player.dirY][player.x + player.dirX] !== 1) {
        player.x += player.dirX;
        player.y += player.dirY;
    }

    // Eat Pellet
    if (map[player.y][player.x] === 0) {
        map[player.y][player.x] = 2;
        score += 10;
        scoreEl.innerText = score;
    }

    // Simple Ghost AI (Move toward player)
    if (Math.random() > 0.3) { // Add slight randomness so it's not impossible
        if (ghost.x < player.x && map[ghost.y][ghost.x+1] !== 1) ghost.x++;
        else if (ghost.x > player.x && map[ghost.y][ghost.x-1] !== 1) ghost.x--;
        else if (ghost.y < player.y && map[ghost.y+1][ghost.x] !== 1) ghost.y++;
        else if (ghost.y > player.y && map[ghost.y-1][ghost.x] !== 1) ghost.y--;
    }

    // Collision Check
    if (player.x === ghost.x && player.y === ghost.y) {
        alert("Game Over! Score: " + score);
        location.reload();
    }
}

function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    for (let y = 0; y < map.length; y++) {
        for (let x = 0; x < map[y].length; x++) {
            const tile = map[y][x];
            if (tile === 1) {
                ctx.fillStyle = "#1919A6";
                ctx.fillRect(x * TILE_SIZE, y * TILE_SIZE, TILE_SIZE, TILE_SIZE);
            } else if (tile === 0) {
                ctx.fillStyle = "#ffb8ae";
                ctx.beginPath();
                ctx.arc(x * TILE_SIZE + 15, y * TILE_SIZE + 15, 2, 0, Math.PI * 2);
                ctx.fill();
            }
        }
    }

    // Draw Pac-Man
    ctx.fillStyle = "yellow";
    ctx.beginPath();
    ctx.arc(player.x * TILE_SIZE + 15, player.y * TILE_SIZE + 15, 12, 0.2 * Math.PI, 1.8 * Math.PI);
    ctx.lineTo(player.x * TILE_SIZE + 15, player.y * TILE_SIZE + 15);
    ctx.fill();

    // Draw Ghost
    ctx.fillStyle = "red";
    ctx.fillRect(ghost.x * TILE_SIZE + 5, ghost.y * TILE_SIZE + 5, 20, 20);
}

function gameLoop() {
    update();
    draw();
    setTimeout(gameLoop, 150); // Control game speed
}

gameLoop();
</script>
</body>
</html>
