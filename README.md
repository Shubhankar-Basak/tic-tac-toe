<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>Tic Tac Toe - Dark Theme</title>
  <style>
    @media screen and (orientation: landscape) and (max-width: 768px) {
      body::before {
        content: "Please rotate your device to portrait mode";
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background: #121212;
        color: #fff;
        display: flex;
        justify-content: center;
        align-items: center;
        z-index: 9999;
        text-align: center;
        padding: 20px;
      }
      .container {
        display: none;
      }
    }

    body {
      background-color: #121212;
      color: #ffffff;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
      font-family: Arial, sans-serif;
    }
    .container {
      text-align: center;
      width: 100%;
      max-width: 400px;
      padding: 10px;
    }
    .board {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      grid-template-rows: repeat(3, 1fr);
      gap: 5px;
      margin: 20px auto;
      width: 100%;
      max-width: 350px;
      aspect-ratio: 1 / 1;
    }
    .cell {
      background-color: #1e1e1e;
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: 2.5em;
      cursor: pointer;
      border-radius: 8px;
      user-select: none;
    }
    .status {
      font-size: 1.2em;
      margin-top: 10px;
      word-wrap: break-word;
    }
    h1 {
      font-size: 1.8em;
    }
    .footer {
      margin-top: 15px;
      font-size: 0.9em;
      color: #bbbbbb;
    }
    button {
      background-color: #333;
      color: #fff;
      border: none;
      padding: 10px 20px;
      margin-top: 15px;
      border-radius: 5px;
      cursor: pointer;
      font-size: 1em;
    }
    button:hover {
      background-color: #444;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>Tic Tac Toe</h1>
    <div class="board" id="board"></div>
    <div class="status" id="status"></div>
    <button onclick="createBoard()">Restart</button>
    <div class="footer">created by Shubhankar Basak</div>
  </div>

  <script>
    const board = document.getElementById('board');
    const status = document.getElementById('status');
    let cells = [];
    let currentPlayer = 'X';
    let gameActive = true;

    function createBoard() {
      board.innerHTML = '';
      cells = [];
      for (let i = 0; i < 9; i++) {
        const cell = document.createElement('div');
        cell.classList.add('cell');
        cell.dataset.index = i;
        cell.addEventListener('click', handleCellClick, { once: true });
        board.appendChild(cell);
        cells.push(cell);
      }
      currentPlayer = 'X';
      gameActive = true;
      status.textContent = `${currentPlayer}'s turn`;
    }

    function handleCellClick(e) {
      const cell = e.target;
      if (!gameActive) return;
      cell.textContent = currentPlayer;
      if (checkWinner()) {
        status.textContent = `${currentPlayer} won!`;
        gameActive = false;
        setTimeout(createBoard, 2000);
      } else if (cells.every(cell => cell.textContent !== '')) {
        status.textContent = "It's a draw!";
        gameActive = false;
        setTimeout(createBoard, 2000);
      } else {
        currentPlayer = currentPlayer === 'X' ? 'O' : 'X';
        status.textContent = `${currentPlayer}'s turn`;
      }
    }

    function checkWinner() {
      const winPatterns = [
        [0, 1, 2], [3, 4, 5], [6, 7, 8],
        [0, 3, 6], [1, 4, 7], [2, 5, 8],
        [0, 4, 8], [2, 4, 6]
      ];
      return winPatterns.some(pattern => {
        const [a, b, c] = pattern;
        return (
          cells[a].textContent &&
          cells[a].textContent === cells[b].textContent &&
          cells[a].textContent === cells[c].textContent
        );
      });
    }

    createBoard();
  </script>
</body>
</html>
