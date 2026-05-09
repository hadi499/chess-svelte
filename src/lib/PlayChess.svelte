<script>
  import { Chess } from "chess.js";
  const game = new Chess();

  let board = $state(game.board());
  let currentTurn = $state(game.turn() === "w" ? "white" : "black");
  let whiteTime = $state(600);
  let blackTime = $state(600);
  let capturedByWhite = $state("");
  let capturedByBlack = $state("");
  let selectedSquare = $state(null);
  let validMoves = $state([]);
  let isCheck = $state(false);

  // BARU: State untuk melacak langkah terakhir dan array notasi
  let lastMove = $state(null);
  let moveHistory = $state([]);

  // BARU: Derived state untuk mengelompokkan notasi menjadi "1. e4 c5"
  let groupedHistory = $derived(
    Array.from({ length: Math.ceil(moveHistory.length / 2) }, (_, i) => ({
      no: i + 1,
      w: moveHistory[i * 2],
      b: moveHistory[i * 2 + 1] || "",
    })),
  );

  const unicodePieces = {
    w: { p: "♙", r: "♖", n: "♘", b: "♗", q: "♕", k: "♔" },
    b: { p: "♟", r: "♜", n: "♞", b: "♝", q: "♛", k: "♚" },
  };

  let formattedWhite = $derived(
    `${Math.floor(whiteTime / 60)
      .toString()
      .padStart(2, "0")}:${(whiteTime % 60).toString().padStart(2, "0")}`,
  );
  let formattedBlack = $derived(
    `${Math.floor(blackTime / 60)
      .toString()
      .padStart(2, "0")}:${(blackTime % 60).toString().padStart(2, "0")}`,
  );

  $effect(() => {
    const timer = setInterval(() => {
      if (currentTurn === "white") {
        whiteTime--;
        if (whiteTime <= 0) alert("Waktu habis! Hitam Menang!");
      } else {
        blackTime--;
        if (blackTime <= 0) alert("Waktu habis! Putih Menang!");
      }
    }, 1000);
    return () => clearInterval(timer);
  });

  // BARU: Efek untuk otomatis scroll ke bawah saat notasi bertambah
  $effect(() => {
    if (moveHistory.length) {
      const list = document.getElementById("historyList");
      if (list) list.scrollTop = list.scrollHeight;
    }
  });

  function playSound(isCapture) {
    const ctx = new AudioContext();
    const osc = ctx.createOscillator();
    const gainNode = ctx.createGain();
    osc.connect(gainNode);
    gainNode.connect(ctx.destination);
    osc.frequency.value = isCapture ? 600 : 300;
    osc.type = "sine";
    gainNode.gain.setValueAtTime(1, ctx.currentTime);
    gainNode.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.1);
    osc.start();
    osc.stop(ctx.currentTime + 0.1);
  }

  /** @returns {import('chess.js').Square} */
  function getAlgebraic(r, c) {
    return /** @type {import('chess.js').Square} */ (
      String.fromCharCode(97 + c) + (8 - r)
    );
  }

  function handleSquareClick(r, c) {
    const squareId = getAlgebraic(r, c);
    const pieceOnSquare = game.get(squareId);

    if (!selectedSquare) {
      if (pieceOnSquare && pieceOnSquare.color === game.turn()) {
        selectedSquare = squareId;
        validMoves = game.moves({ square: squareId, verbose: true });
      }
    } else {
      const moveData = validMoves.find((m) => m.to === squareId);
      if (selectedSquare === squareId) {
        selectedSquare = null;
        validMoves = [];
      } else if (moveData) {
        let moveParam = { from: selectedSquare, to: squareId };
        if (moveData.promotion) moveParam.promotion = "q";

        game.move(moveParam);

        // BARU: Simpan lokasi langkah terakhir dan perbarui histori
        lastMove = { from: selectedSquare, to: squareId };
        moveHistory = game.history();

        if (moveData.captured) {
          const capturedColor = moveData.color === "w" ? "b" : "w";
          const capturedUnicode =
            unicodePieces[capturedColor][moveData.captured];
          if (moveData.color === "w") capturedByWhite += capturedUnicode;
          else capturedByBlack += capturedUnicode;
        }

        playSound(moveData.captured ? true : false);
        board = game.board();
        isCheck = game.inCheck();
        currentTurn = game.turn() === "w" ? "white" : "black";
        selectedSquare = null;
        validMoves = [];

        if (game.isCheckmate()) {
          setTimeout(
            () =>
              alert(
                `Skakmat! Pemain ${currentTurn === "white" ? "Hitam" : "Putih"} Menang!`,
              ),
            100,
          );
        }
      } else if (pieceOnSquare && pieceOnSquare.color === game.turn()) {
        selectedSquare = squareId;
        validMoves = game.moves({ square: squareId, verbose: true });
      } else {
        selectedSquare = null;
        validMoves = [];
      }
    }
  }

  function resetGame() {
    game.reset();
    board = game.board();
    currentTurn = "white";
    whiteTime = 600;
    blackTime = 600;
    capturedByWhite = "";
    capturedByBlack = "";
    selectedSquare = null;
    validMoves = [];
    isCheck = false;

    // BARU: Bersihkan histori saat direset
    lastMove = null;
    moveHistory = [];
  }
</script>

<div class="game-container">
  <div class="controls">
    <h2>
      Giliran: {currentTurn === "white" ? "Putih" : "Hitam"}
      {#if isCheck}
        <span class="check-alert">(SKAK!)</span>
      {/if}
    </h2>
  </div>

  <div class="layout-utama">
    <div class="player-panel">
      <h3>Pemain Hitam</h3>
      <div class="timer" class:active-timer={currentTurn === "black"}>
        {formattedBlack}
      </div>
      <div class="graveyard" id="graveyard-white">{capturedByBlack}</div>
    </div>

    <div class="board-area">
      <div class="ranks">
        {#each [8, 7, 6, 5, 4, 3, 2, 1] as rank}
          <span>{rank}</span>
        {/each}
      </div>
      <div class="board-wrapper" class:board-check={isCheck}>
        <div id="chessboard">
          {#each board as row, r}
            {#each row as squareObj, c}
              {@const sqId = getAlgebraic(r, c)}
              {@const pieceChar = squareObj
                ? unicodePieces[squareObj.color][squareObj.type]
                : ""}
              {@const isValidMove = validMoves.some((m) => m.to === sqId)}

              <div
                class="square {(r + c) % 2 === 0 ? 'light' : 'dark'}"
                class:selected={selectedSquare === sqId}
                class:last-move-from={lastMove && lastMove.from === sqId}
                class:last-move-to={lastMove && lastMove.to === sqId}
                class:valid-move={isValidMove}
                class:has-enemy={isValidMove && squareObj !== null}
                onclick={() => handleSquareClick(r, c)}
              >
                {pieceChar}
              </div>
            {/each}
          {/each}
        </div>
      </div>
      <div class="files">
        {#each ["A", "B", "C", "D", "E", "F", "G", "H"] as file}
          <span>{file}</span>
        {/each}
      </div>
    </div>

    <div class="player-panel">
      <h3>Pemain Putih</h3>
      <div class="timer" class:active-timer={currentTurn === "white"}>
        {formattedWhite}
      </div>
      <div class="graveyard" id="graveyard-black">{capturedByWhite}</div>
    </div>
  </div>

  <!-- BARU: Panel Histori diletakkan di bawah papan catur -->
  <div class="history-container">
    <h3 style="margin: 0 0 10px 0; font-size: 16px; color: #bdc3c7;">
      Notasi Langkah:
    </h3>
    <div class="history-list" id="historyList">
      {#each groupedHistory as move}
        <div class="history-item">
          <span class="move-num">{move.no}.</span>
          <span class="move-w">{move.w}</span>
          <span class="move-b">{move.b}</span>
        </div>
      {/each}
    </div>
  </div>

  <button class="action-btn reset-btn" onclick={resetGame}
    >Reset Permainan</button
  >
</div>
