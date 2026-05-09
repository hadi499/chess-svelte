<script>
  import { Chess } from "chess.js";
  import ChessPiece from "./ChessPiece.svelte";
  const game = new Chess();

  let board = $state(game.board());
  let currentTurn = $state("white");
  let whiteTime = $state(600);
  let blackTime = $state(600);
  let capturedByWhite = $state("");
  let capturedByBlack = $state("");
  let selectedSquare = $state(null);
  let validMoves = $state([]);
  let isCheck = $state(false);

  let lastMove = $state(null);
  let moveHistory = $state([]);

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
    if (moveHistory.length) {
      const list = document.getElementById("historyList");
      if (list) list.scrollTop = list.scrollHeight;
    }
  });

  // ─── MODE ───
  let mode = $state("select"); // "select" | "setup" | "play"
  let setupSelected = $state(null); // { type, color } | null (null = penghapus)
  let setupTurn = $state("w"); // "w" | "b" — giliran pertama setelah setup

  const pieceTypes = [
    { type: "k", label: "Raja" },
    { type: "q", label: "Menteri" },
    { type: "r", label: "Benteng" },
    { type: "b", label: "Gajah" },
    { type: "n", label: "Kuda" },
    { type: "p", label: "Pion" },
  ];

  function startStandard() {
    game.reset();
    syncFromGame();
    mode = "play";
  }

  function startCustom() {
    game.clear();
    board = game.board();
    currentTurn = "white";
    capturedByWhite = "";
    capturedByBlack = "";
    selectedSquare = null;
    validMoves = [];
    isCheck = false;
    lastMove = null;
    moveHistory = [];
    setupSelected = null;
    setupTurn = "w";
    mode = "setup";
  }

  function syncFromGame() {
    board = game.board();
    currentTurn = game.turn() === "w" ? "white" : "black";
    isCheck = game.inCheck();
    capturedByWhite = "";
    capturedByBlack = "";
    selectedSquare = null;
    validMoves = [];
    lastMove = null;
    moveHistory = [];
  }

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

  function handleSetupClick(r, c) {
    const sqId = getAlgebraic(r, c);
    if (setupSelected) {
      game.put(setupSelected, sqId);
    } else {
      game.remove(sqId);
    }
    board = game.board();
  }

  function beginCustomGame() {
    const boardPart = game.board();
    const ranks = boardPart
      .map((row) =>
        row
          .map((sq) => {
            if (!sq) return "1";
            const ch = sq.type;
            return sq.color === "w" ? ch.toUpperCase() : ch;
          })
          .join(""),
      )
      .map((rank) => rank.replace(/1{2,}/g, (m) => m.length.toString()))
      .join("/");
    const fen = `${ranks} ${setupTurn} - - 0 1`;
    game.load(fen);
    syncFromGame();
    mode = "play";
  }

  function clearCustomBoard() {
    game.clear();
    board = game.board();
    setupSelected = null;
  }

  function handleSquareClick(r, c) {
    if (mode === "setup") {
      handleSetupClick(r, c);
      return;
    }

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

  function undoMove() {
    const undone = game.undo();
    if (!undone) return;
    board = game.board();
    currentTurn = game.turn() === "w" ? "white" : "black";
    isCheck = game.inCheck();
    moveHistory = game.history();
    selectedSquare = null;
    validMoves = [];
    const verboseHistory = game.history({ verbose: true });
    if (verboseHistory.length > 0) {
      const prev = verboseHistory[verboseHistory.length - 1];
      lastMove = { from: prev.from, to: prev.to };
    } else {
      lastMove = null;
    }
  }

  function resetGame() {
    game.reset();
    syncFromGame();
  }
</script>

<!-- ═══════════ MODE SELECTION ═══════════ -->
{#if mode === "select"}
  <div class="mode-select-overlay">
    <div class="mode-select-card">
      <h2 style="margin:0 0 10px; color:#f1c40f;">Mode Analisa Papan Catur</h2>
      <p style="color:#bdc3c7; margin:0 0 24px;">Pilih cara menyusun papan:</p>
      <div class="mode-buttons">
        <button class="action-btn mode-btn standard" onclick={startStandard}>
          <span style="font-size:24px;">♟♞</span>
          Set Semua Bidak
        </button>
        <button class="action-btn mode-btn custom" onclick={startCustom}>
          <span style="font-size:24px;">+</span>
          Atur Bidak Kustom
        </button>
      </div>
    </div>
  </div>

  <!-- ═══════════ SETUP MODE ═══════════ -->
{:else if mode === "setup"}
  <div class="game-container">
    <div class="controls">
      <h2 style="color: #f1c40f; margin: 0;">Atur Posisi Bidak</h2>
    </div>

    <div class="layout-utama setup-layout">
      <div class="setup-panel">
        <div class="setup-section">
          <span class="setup-label">Putih:</span>
          {#each pieceTypes as pt}
            <button
              class="setup-piece-btn"
              class:active={setupSelected?.type === pt.type &&
                setupSelected?.color === "w"}
              onclick={() => (setupSelected = { type: pt.type, color: "w" })}
              title={pt.label + " Putih"}
            >
              <ChessPiece type={pt.type} color="w" />
            </button>
          {/each}
        </div>
        <div class="setup-section">
          <span class="setup-label">Hitam:</span>
          {#each pieceTypes as pt}
            <button
              class="setup-piece-btn"
              class:active={setupSelected?.type === pt.type &&
                setupSelected?.color === "b"}
              onclick={() => (setupSelected = { type: pt.type, color: "b" })}
              title={pt.label + " Hitam"}
            >
              <ChessPiece type={pt.type} color="b" />
            </button>
          {/each}
        </div>
        <div class="setup-section">
          <button
            class="action-btn erase-btn"
            class:active={setupSelected === null}
            onclick={() => (setupSelected = null)}
          >
            🗑 Penghapus
          </button>
          <button class="action-btn clear-btn" onclick={clearCustomBoard}>
            Hapus Semua
          </button>
        </div>
        <div class="setup-section">
          <span class="setup-label">Giliran Pertama:</span>
          <button
            class="action-btn turn-btn"
            class:active={setupTurn === "w"}
            onclick={() => (setupTurn = "w")}>Putih</button
          >
          <button
            class="action-btn turn-btn"
            class:active={setupTurn === "b"}
            onclick={() => (setupTurn = "b")}>Hitam</button
          >
        </div>
        <div class="setup-actions">
          <button class="action-btn start-btn" onclick={beginCustomGame}>
            Mulai Permainan
          </button>
          <button class="action-btn back-btn" onclick={() => (mode = "select")}>
            Kembali
          </button>
        </div>
      </div>

      <div class="board-area">
        <div class="ranks">
          {#each [8, 7, 6, 5, 4, 3, 2, 1] as rank}
            <span>{rank}</span>
          {/each}
        </div>
        <div class="board-wrapper">
          <div id="chessboard">
            {#each board as row, r}
              {#each row as squareObj, c}
                {@const sqId = getAlgebraic(r, c)}
                <div
                  class="square {(r + c) % 2 === 0 ? 'light' : 'dark'}"
                  role="gridcell"
                  tabindex="0"
                  onclick={() => handleSetupClick(r, c)}
                  onkeydown={(e) =>
                    e.key === "Enter" || e.key === " "
                      ? handleSetupClick(r, c)
                      : null}
                >
                  {#if squareObj}
                    <ChessPiece type={squareObj.type} color={squareObj.color} />
                  {/if}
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
    </div>
  </div>

  <!-- ═══════════ PLAY MODE ═══════════ -->
{:else if mode === "play"}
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
                {@const isValidMove = validMoves.some((m) => m.to === sqId)}
                <div
                  role="gridcell"
                  tabindex="0"
                  class="square {(r + c) % 2 === 0 ? 'light' : 'dark'}"
                  class:selected={selectedSquare === sqId}
                  class:last-move-from={lastMove && lastMove.from === sqId}
                  class:last-move-to={lastMove && lastMove.to === sqId}
                  class:valid-move={isValidMove}
                  class:has-enemy={isValidMove && squareObj !== null}
                  onclick={() => handleSquareClick(r, c)}
                  onkeydown={(e) =>
                    e.key === "Enter" || e.key === " "
                      ? handleSquareClick(r, c)
                      : null}
                >
                  {#if squareObj}
                    <ChessPiece type={squareObj.type} color={squareObj.color} />
                  {/if}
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
    </div>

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

    <button class="action-btn undo-btn" onclick={undoMove}
      >Undo Langkah</button
    >
    <button
      class="action-btn back-btn"
      style="margin-bottom: 15px;"
      onclick={() => (mode = "select")}>Kembali ke Menu</button
    >
  </div>
{/if}

<style>
  .mode-select-overlay {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 70vh;
    padding: 20px;
  }
  .mode-select-card {
    background: #34495e;
    border-radius: 16px;
    padding: 40px 50px;
    text-align: center;
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.5);
  }
  .mode-buttons {
    display: flex;
    gap: 24px;
    justify-content: center;
    flex-wrap: wrap;
  }
  .mode-btn {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 10px;
    padding: 24px 32px;
    font-size: 16px;
    border-radius: 12px;
    cursor: pointer;
    border: 2px solid transparent;
    transition: 0.2s;
    min-width: 180px;
  }
  .mode-btn.standard {
    background: #27ae60;
    color: #fff;
  }
  .mode-btn.standard:hover {
    background: #2ecc71;
    border-color: #fff;
  }
  .mode-btn.custom {
    background: #2980b9;
    color: #fff;
  }
  .mode-btn.custom:hover {
    background: #3498db;
    border-color: #fff;
  }

  .setup-panel {
    background: #34495e;
    border-radius: 12px;
    padding: 16px 14px;
    display: flex;
    flex-direction: column;
    gap: 14px;
    width: 170px;
    min-width: 170px;
    box-sizing: border-box;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
  }
  .setup-layout {
    align-items: flex-start;
  }
  .setup-section {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
  }
  .setup-label {
    color: #bdc3c7;
    font-weight: 600;
    font-size: 13px;
    width: 100%;
    margin-bottom: 2px;
  }
  .setup-piece-btn {
    background: #2c3e50;
    border: 2px solid transparent;
    border-radius: 8px;
    cursor: pointer;
    padding: 2px;
    width: 44px;
    height: 44px;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: 0.15s;
    flex-shrink: 0;
  }
  .setup-piece-btn:hover {
    border-color: #3498db;
    background: #3a5068;
  }
  .setup-piece-btn :global(svg) {
    width: 38px;
    height: 38px;
  }
  .setup-piece-btn.active {
    border-color: #f1c40f;
    background: #3a5068;
    box-shadow: 0 0 12px rgba(241, 196, 15, 0.4);
  }
  .erase-btn {
    background: #c0392b;
    font-size: 14px;
    padding: 8px 16px;
  }
  .erase-btn:hover {
    background: #e74c3c;
  }
  .erase-btn.active {
    box-shadow: 0 0 12px rgba(231, 76, 60, 0.6);
    border: 2px solid #f1c40f;
  }
  .clear-btn {
    background: #7f8c8d;
    font-size: 14px;
    padding: 8px 16px;
  }
  .clear-btn:hover {
    background: #95a5a6;
  }
  .turn-btn {
    background: #2c3e50;
    font-size: 14px;
    padding: 8px 20px;
  }
  .turn-btn:hover {
    background: #3a5068;
  }
  .turn-btn.active {
    background: #f1c40f;
    color: #1a252f;
  }
  .setup-actions {
    display: flex;
    gap: 12px;
    flex-wrap: wrap;
    padding-top: 8px;
    border-top: 1px solid #4a6274;
  }
  .start-btn {
    background: #27ae60;
    font-size: 15px;
    padding: 10px 24px;
    font-weight: bold;
  }
  .start-btn:hover {
    background: #2ecc71;
  }
  .back-btn {
    background: #7f8c8d;
    font-size: 14px;
    padding: 8px 16px;
  }
  .back-btn:hover {
    background: #95a5a6;
  }
  .undo-btn {
    background: #e67e22;
    font-size: 14px;
    padding: 8px 16px;
    margin-bottom: 6px;
  }
  .undo-btn:hover {
    background: #f39c12;
  }
</style>
