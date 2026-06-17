<!DOCTYPE html>
<html>
<head>
    <title>Tic Tac Toe</title>
    <style>
        body { text-align: center; font-family: sans-serif; background: #222; color: #fff; }
        .board { display: grid; grid-template-columns: repeat(3, 100px); gap: 5px; justify-content: center; margin-top: 20px; }
        .cell { width: 100px; height: 100px; background: #333; font-size: 36px; display: flex; align-items: center; justify-content: center; cursor: pointer; border-radius: 8px; }
        .cell:hover { background: #444; }
    </style>
</head>
<body>
    <h2>Tic Tac Toe (X-O Game)</h2>
    <h3 id="status">X ගේ වාරය</h3>
    <div class="board" id="board"></div>
    <br>
    <button onclick="resetGame()" style="padding: 10px 20px; font-size: 16px; border-radius: 5px; cursor: pointer;">Reset Game</button>

    <script>
        const board = document.getElementById('board');
        const status = document.getElementById('status');
        let turn = 'X';
        let state = Array(9).fill('');

        function createBoard() {
            board.innerHTML = '';
            state.forEach((val, i) => {
                const cell = document.createElement('div');
                cell.className = 'cell';
                cell.innerText = val;
                cell.addEventListener('click', () => makeMove(i));
                board.appendChild(cell);
            });
        }

        function makeMove(i) {
            if (state[i] === '' && !checkWin()) {
                state[i] = turn;
                if (checkWin()) {
                    status.innerText = turn + " දිනුවා! 🎉";
                } else if (!state.includes('')) {
                    status.innerText = "සමලක් වුණා! 🤝";
                } else {
                    turn = turn === 'X' ? 'O' : 'X';
                    status.innerText = turn + " ගේ වාරය";
                }
                createBoard();
            }
        }

        function checkWin() {
            const wins = [[0,1,2],[3,4,5],[6,7,8],[0,3,6],[1,4,7],[2,5,8],[0,4,8],[2,4,6]];
            return wins.some(w => state[w[0]] && state[w[0]] === state[w[1]] && state[w[0]] === state[w[2]]);
        }

        function resetGame() {
            state = Array(9).fill('');
            turn = 'X';
            status.innerText = "X ගේ වාරය";
            createBoard();
        }
        createBoard();
    </script>
</body>
</html>
