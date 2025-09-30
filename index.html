<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Simple Tetris with Smooth Fall</title>
<style>
  body {
    background: #000;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    margin: 0;
    color: white;
    font-family: monospace;
  }
  #tetris {
    width: 200px;
    height: 400px;
    background: #222;
    display: grid;
    grid-template-columns: repeat(10, 20px);
    grid-template-rows: repeat(20, 20px);
    gap: 1px;
  }
  .cell {
    width: 20px;
    height: 20px;
    background: #111;
  }
  .filled {
    background: #0ff;
  }
  /* Different colors for blocks */
  .I { background: cyan; }
  .J { background: blue; }
  .L { background: orange; }
  .O { background: yellow; }
  .S { background: green; }
  .T { background: purple; }
  .Z { background: red; }
</style>
</head>
<body>

<div id="tetris"></div>

<script>
  const width = 10;
  const height = 20;
  const tetris = document.getElementById('tetris');

  // Create grid cells
  const cells = [];
  for(let i=0; i<width*height; i++) {
    const cell = document.createElement('div');
    cell.classList.add('cell');
    tetris.appendChild(cell);
    cells.push(cell);
  }

  // Tetromino shapes
  const tetrominoes = {
    I: [[1, width+1, 2*width+1, 3*width+1],
        [width, width+1, width+2, width+3],
        [1, width+1, 2*width+1, 3*width+1],
        [width, width+1, width+2, width+3]],
    J: [[0, width, 2*width, 2*width+1],
        [width, width+1, width+2, 2],
        [0, 1, width+1, 2*width+1],
        [width, width+1, width+2, 2*width+2]],
    L: [[1, width+1, 2*width+1, 2*width],
        [width, width+1, width+2, 2*width],
        [0, 1, width+1, 2*width+1],
        [width+2, 2*width, 2*width+1, 2*width+2]],
    O: [[0,1,width,width+1],
        [0,1,width,width+1],
        [0,1,width,width+1],
        [0,1,width,width+1]],
    S: [[1, 2, width, width+1],
        [0, width, width+1, 2*width+1],
        [1, 2, width, width+1],
        [0, width, width+1, 2*width+1]],
    T: [[1, width, width+1, width+2],
        [1, width+1, width+2, 2*width+1],
        [width, width+1, width+2, 2*width+1],
        [1, width, width+1, 2*width+1]],
    Z: [[0,1, width+1, width+2],
        [2, width+1, width+2, 2*width+1],
        [0,1, width+1, width+2],
        [2, width+1, width+2, 2*width+1]]
  };

  let currentPosition = 4;
  let currentRotation = 0;
  let currentTetromino = 'T'; // start shape

  // Draw Tetromino
  function draw() {
    tetrominoes[currentTetromino][currentRotation].forEach(index => {
      cells[currentPosition + index].classList.add(currentTetromino);
    });
  }

  // Undraw Tetromino
  function undraw() {
    tetrominoes[currentTetromino][currentRotation].forEach(index => {
      cells[currentPosition + index].classList.remove(currentTetromino);
    });
  }

  // Check collision with bottom or filled blocks
  function collision(pos = currentPosition, rot = currentRotation) {
    return tetrominoes[currentTetromino][rot].some(index => {
      let newPos = pos + index + width;
      return (newPos >= width * height) || cells[newPos].classList.contains('filled');
    });
  }

  // Freeze tetromino when it hits bottom or another block
  function freeze() {
    tetrominoes[currentTetromino][currentRotation].forEach(index => {
      cells[currentPosition + index].classList.add('filled');
      cells[currentPosition + index].classList.remove(currentTetromino);
    });
  }

  // Move down by one cell
  function moveDown() {
    undraw();
    if (!collision()) {
      currentPosition += width;
    } else {
      // Freeze and spawn new tetromino
      freeze();
      clearLines();
      spawnNewTetromino();
      return; // don't draw current anymore, new tetromino will draw
    }
    draw();
  }

  // Move left
  function moveLeft() {
    undraw();
    if (!atLeftEdge() && !leftCollision()) currentPosition -= 1;
    draw();
  }

  // Move right
  function moveRight() {
    undraw();
    if (!atRightEdge() && !rightCollision()) currentPosition += 1;
    draw();
  }

  // Rotate
  function rotate() {
    undraw();
    let nextRotation = (currentRotation + 1) % 4;
    if (!rotationCollision(nextRotation)) {
      currentRotation = nextRotation;
    }
    draw();
  }

  // Check edges and collisions helpers
  function atLeftEdge() {
    return tetrominoes[currentTetromino][currentRotation].some(index => (currentPosition + index) % width === 0);
  }

  function atRightEdge() {
    return tetrominoes[currentTetromino][currentRotation].some(index => (currentPosition + index) % width === width - 1);
  }

  function leftCollision() {
    return tetrominoes[currentTetromino][currentRotation].some(index => cells[currentPosition + index - 1]?.classList.contains('filled'));
  }

  function rightCollision() {
    return tetrominoes[currentTetromino][currentRotation].some(index => cells[currentPosition + index + 1]?.classList.contains('filled'));
  }

  function rotationCollision(rot) {
    return tetrominoes[currentTetromino][rot].some(index => {
      let pos = currentPosition + index;
      if (pos < 0 || pos >= width * height) return true;
      if (cells[pos].classList.contains('filled')) return true;
      // check edge cases (wrap-around)
      let x = pos % width;
      let baseX = currentPosition % width;
      // prevent wrap-around when rotating near edges
      if (Math.abs(x - baseX) > 2) return true;
      return false;
    });
  }

  // Clear full lines
  function clearLines() {
    for (let row = 0; row < height; row++) {
      let isFull = true;
      for (let col = 0; col < width; col++) {
        if (!cells[row * width + col].classList.contains('filled')) {
          isFull = false;
          break;
        }
      }
      if (isFull) {
        for (let col = 0; col < width; col++) {
          cells[row * width + col].classList.remove('filled');
          cells[row * width + col].className = 'cell';
        }
        // Move all rows above down
        for (let r = row -1; r >= 0; r--) {
          for (let c = 0; c < width; c++) {
            if (cells[r * width + c].classList.contains('filled')) {
              cells[(r+1) * width + c].classList.add('filled');
              cells[(r+1) * width + c].classList.remove('cell');
              cells[r * width + c].classList.remove('filled');
            } else {
              cells[(r+1) * width + c].className = 'cell';
            }
          }
        }
      }
    }
  }

  // Spawn new tetromino at top
  function spawnNewTetromino() {
    currentTetromino = Object.keys(tetrominoes)[Math.floor(Math.random() * 7)];
    currentRotation = 0;
    currentPosition = 4;
    if (collision()) {
      alert('Game Over!');
      clearInterval(gameInterval);
    } else {
      draw();
    }
  }

  // Controls
  document.addEventListener('keydown', e => {
    switch(e.key) {
      case 'ArrowLeft': moveLeft(); break;
      case 'ArrowRight': moveRight(); break;
      case 'ArrowUp': rotate(); break;
      case 'ArrowDown': moveDown(); break;
    }
  });

  // Game loop: fall one step every 500ms
  let gameInterval = setInterval(moveDown, 500);

  // Start game
  draw();
</script>

</body>
</html>
