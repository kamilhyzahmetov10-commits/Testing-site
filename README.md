<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Крестики-нолики</title>
  <style>
    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      font-family: system-ui, -apple-system, sans-serif;
      background: #1e1e2e;
      color: #fff;
    }

    h1 {
      margin: 0 0 16px;
      font-size: 28px;
      font-weight: 600;
    }

    #status {
      margin-bottom: 20px;
      font-size: 20px;
      min-height: 28px;
      font-weight: 500;
    }

    #board {
      display: grid;
      grid-template-columns: repeat(3, 100px);
      grid-template-rows: repeat(3, 100px);
      gap: 8px;
      background: #313244;
      padding: 8px;
      border-radius: 12px;
    }

    .cell {
      background: #45475a;
      border: none;
      border-radius: 8px;
      font-size: 48px;
      font-weight: 700;
      color: #fff;
      cursor: pointer;
      transition: background 0.15s, transform 0.1s;
      display: flex;
      align-items: center;
      justify-content: center;
      user-select: none;
    }

    .cell:hover:not(:disabled) {
      background: #585b70;
    }

    .cell:active:not(:disabled) {
      transform: scale(0.96);
    }

    .cell.x { color: #89b4fa; }
    .cell.o { color: #f38ba8; }

    .cell.win {
      background: #a6e3a1;
      color: #1e1e2e;
    }

    .cell:disabled { cursor: default; }

    #reset {
      margin-top: 24px;
      padding: 12px 28px;
      font-size: 16px;
      font-weight: 600;
      background: #89b4fa;
      color: #1e1e2e;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      transition: background 0.15s;
    }

    #reset:hover { background: #b4befe; }
    #reset:active { transform: scale(0.97); }
  </style>
</head>
<body>
  <h1>Крестики-нолики</h1>
  <div id="status">Ход: X</div>
  <div id="board"></div>
  <button id="reset">Новая игра</button>

  <script>
    const boardEl = document.getElementById('board');
    const statusEl = document.getElementById('status');
    const resetBtn = document.getElementById('reset');

    const WIN_COMBOS = [
      [0,1,2], [3,4,5], [6,7,8], // строки
      [0,3,6], [1,4,7], [2,5,8], // столбцы
      [0,4,8], [2,4,6]           // диагонали
    ];

    let board, currentPlayer, gameOver;

    function init() {
      board = Array(9).fill('');
      currentPlayer = 'X';
      gameOver = false;
      statusEl.textContent = 'Ход: X';
      renderBoard();
    }

    function renderBoard() {
      boardEl.innerHTML = '';
      for (let i = 0; i < 9; i++) {
        const cell = document.createElement('button');
        cell.className = 'cell';
        cell.textContent = board[i];
        if (board[i]) {
          cell.classList.add(board[i].toLowerCase());
          cell.disabled = true;
        }
        cell.addEventListener('click', () => makeMove(i));
        boardEl.appendChild(cell);
      }
    }

    function makeMove(index) {
      if (gameOver || board[index]) return;

      board[index] = currentPlayer;

      const result = checkResult();
      if (result) {
        gameOver = true;
        highlightWin(result.combo);
        statusEl.textContent = result.winner
          ? `Победил: ${result.winner}!`
          : 'Ничья!';
        disableAll();
        return;
      }

      currentPlayer = currentPlayer === 'X' ? 'O' : 'X';
      statusEl.textContent = `Ход: ${currentPlayer}`;
      renderBoard();
    }

    function checkResult() {
      for (const combo of WIN_COMBOS) {
        const [a, b, c] = combo;
        if (board[a] && board[a] === board[b] && board[a] === board[c]) {
          return { winner: board[a], combo };
        }
      }
      if (board.every(cell => cell !== '')) {
        return { winner: null, combo: null };
      }
      return null;
    }

    function highlightWin(combo) {
      if (!combo) return;
      const cells = boardEl.querySelectorAll('.cell');
      renderBoard();
      const updatedCells = boardEl.querySelectorAll('.cell');
      combo.forEach(i => updatedCells[i].classList.add('win'));
    }

    function disableAll() {
      boardEl.querySelectorAll('.cell').forEach(cell => {
        cell.disabled = true;
      });
    }

    resetBtn.addEventListener('click', init);

    init();
  </script>
</body>
</html>
