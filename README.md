

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Hangman Game</title>
<style>
  :root {
    --ink:#20243a;
    --purple:#6754c8;
    --light:#f4f2ff;
    --muted:#6d7185;
  }

  * { box-sizing:border-box; }

  body {
    margin:0;
    min-height:100vh;
    padding:24px;
    font-family:Arial, Helvetica, sans-serif;
    color:var(--ink);
    background:linear-gradient(135deg,#e9e6ff,#f8f7ff 55%,#e6f5f2);
    display:flex;
    justify-content:center;
    align-items:center;
  }

  .password-screen {
    position:fixed;
    inset:0;
    z-index:10;
    display:flex;
    align-items:center;
    justify-content:center;
    padding:24px;
    background:linear-gradient(135deg,#e9e6ff,#f8f7ff 55%,#e6f5f2);
  }

  .password-card {
    width:min(420px,100%);
    background:white;
    border-radius:22px;
    padding:clamp(24px,5vw,36px);
    box-shadow:0 16px 45px #30305a20;
    text-align:center;
  }

  .password-card input {
    width:100%;
    padding:13px 14px;
    margin:12px 0;
    border:1px solid #d7d4e8;
    border-radius:10px;
    font-size:1rem;
  }

  .password-error {
    min-height:22px;
    color:#c42e35;
    font-weight:700;
  }

  .game {
    width:min(760px,100%);
    background:white;
    border-radius:22px;
    padding:clamp(20px,4vw,36px);
    box-shadow:0 16px 45px #30305a20;
    text-align:center;
  }

  h1 {
    margin:0 0 8px;
    font-size:clamp(2rem,5vw,2.8rem);
  }

  .subtitle {
    color:var(--muted);
    margin:0 0 24px;
  }

  .screen { display:none; }
  .screen.active { display:block; }

  .topics {
    display:flex;
    flex-wrap:wrap;
    gap:12px;
    justify-content:center;
    margin:24px 0;
  }

  button {
    border:0;
    border-radius:12px;
    padding:12px 18px;
    font-size:1rem;
    font-weight:700;
    cursor:pointer;
    transition:transform .12s,background .12s;
  }

  button:hover { transform:translateY(-2px); }

  button:focus-visible {
    outline:3px solid #a99df5;
    outline-offset:3px;
  }

  .topic, .primary {
    background:var(--purple);
    color:white;
  }

  .secondary {
    background:#eeecfb;
    color:#41368c;
  }

  .topline {
    display:flex;
    justify-content:space-between;
    gap:12px;
    flex-wrap:wrap;
    color:var(--muted);
    font-weight:700;
  }

  .drawing {
    width:min(300px,100%);
    height:250px;
    margin:8px auto 4px;
  }

  .drawing line,
  .drawing circle,
  .drawing path {
    fill:none;
    stroke:#242424;
    stroke-width:5;
    stroke-linecap:round;
    stroke-linejoin:round;
  }

  .drawing .face {
    stroke:#d62828;
    stroke-width:4;
  }

  /* MOBILE WORD FORMATTING */

  .word {
    min-height:48px;
    margin:16px auto;
    width:100%;
    max-width:100%;
    display:flex;
    justify-content:center;
    align-items:flex-end;
    align-content:center;
    flex-wrap:wrap;
    column-gap:12px;
    row-gap:12px;
  }

  .word-group {
    display:inline-flex;
    flex-wrap:nowrap;
    gap:clamp(3px,1vw,6px);
    white-space:nowrap;
  }

  .letter-slot {
    width:clamp(17px,5.5vw,30px);
    min-width:0;
    flex:0 1 auto;
    border-bottom:3px solid #45465a;
    font-size:clamp(1rem,4.5vw,1.35rem);
    font-weight:700;
    text-transform:uppercase;
    padding-bottom:4px;
    text-align:center;
    line-height:1.2;
  }

  .word-space { display:none; }

  .keyboard {
    display:flex;
    justify-content:center;
    flex-wrap:wrap;
    gap:7px;
    max-width:520px;
    margin:18px auto;
  }

  .key {
    width:39px;
    height:42px;
    padding:0;
    background:#eeecfb;
    color:#342b78;
  }

  .key:disabled {
    opacity:.38;
    cursor:not-allowed;
    transform:none;
  }

  .message {
    min-height:28px;
    font-weight:700;
    margin:12px 0;
  }

  .win { color:#16834a; }
  .lose { color:#c42e35; }

  .result {
    font-size:1.25rem;
    font-weight:700;
    margin:12px 0;
  }

  @media(max-width:420px) {
    body { padding:12px; }

    .game { padding:20px 14px; }

    .key {
      width:34px;
      height:39px;
    }

    .word {
      column-gap:9px;
      row-gap:10px;
    }

    .word-group { gap:3px; }
  }
</style>
</head>

<body>

<section id="passwordScreen" class="password-screen">
  <div class="password-card">
    <h1>Private Hangman</h1>
    <p class="subtitle">Enter the password to play.</p>

    <form id="passwordForm">
      <input
        id="passwordInput"
        type="password"
        placeholder="Enter password"
        autocomplete="current-password"
        required
      >

      <button class="primary" type="submit">
        Unlock Game
      </button>
    </form>

    <p id="passwordError" class="password-error" aria-live="polite"></p>
  </div>
</section>

<main class="game">

  <h1>Hangman</h1>
  <p class="subtitle">Choose a topic and guess the hidden word!</p>

  <section id="menu" class="screen active">
    <h2>Choose a topic</h2>

    <div class="topics">
      <button class="topic" data-topic="people">
        People You Might Know
      </button>

      <button class="topic" data-topic="vape">
        Vape Flavorz
      </button>

      <button class="topic" data-topic="brainrot">
        Do You Know It? (Brain Rot)
      </button>
    </div>
  </section>

  <section id="gameScreen" class="screen">

    <div class="topline">
      <span id="topicLabel">Topic: Colors</span>
      <span id="remaining">Incorrect guesses: 0 / 9</span>
    </div>

    <svg class="drawing" viewBox="0 0 300 250" role="img" aria-label="Hangman drawing">

      <line x1="35" y1="230" x2="150" y2="230" />
      <line x1="65" y1="230" x2="65" y2="20" />
      <line x1="65" y1="20" x2="190" y2="20" />
      <line x1="190" y1="20" x2="190" y2="48" />

      <circle id="head" cx="190" cy="70" r="22" style="display:none" />

      <line id="body" x1="190" y1="92" x2="190" y2="155" style="display:none" />

      <line id="leftArm" x1="190" y1="110" x2="158" y2="137" style="display:none" />

      <line id="rightArm" x1="190" y1="110" x2="222" y2="137" style="display:none" />

      <line id="leftLeg" x1="190" y1="155" x2="160" y2="195" style="display:none" />

      <line id="rightLeg" x1="190" y1="155" x2="220" y2="195" style="display:none" />

      <line id="leftEye1" class="face" x1="180" y1="62" x2="187" y2="69" style="display:none" />
      <line id="leftEye2" class="face" x1="187" y1="62" x2="180" y2="69" style="display:none" />

      <line id="rightEye1" class="face" x1="193" y1="62" x2="200" y2="69" style="display:none" />
      <line id="rightEye2" class="face" x1="200" y1="62" x2="193" y2="69" style="display:none" />

      <path id="frown" class="face" d="M180 82 Q190 72 200 82" style="display:none" />

    </svg>

    <div id="word" class="word" aria-label="Hidden word"></div>

    <p id="message" class="message" aria-live="polite">
      Pick a letter to begin.
    </p>

    <div id="keyboard" class="keyboard" aria-label="Letter choices"></div>

    <button id="backToTopics" class="secondary">
      Change topic
    </button>

  </section>

  <section id="endScreen" class="screen">

    <h2 id="endTitle">Game over!</h2>

    <p id="endMessage" class="result"></p>

    <div class="topics">
      <button id="playAgain" class="primary">
        Play Again
      </button>

      <button id="chooseTopic" class="secondary">
        Choose Another Topic
      </button>
    </div>

  </section>

</main>

<script>

// PASSWORD
const GAME_PASSWORD = "0000";

const passwordScreen = document.getElementById("passwordScreen");

document.getElementById("passwordForm").addEventListener("submit", function(event) {
  event.preventDefault();

  const enteredPassword = document.getElementById("passwordInput").value;

  if (enteredPassword === GAME_PASSWORD) {
    passwordScreen.style.display = "none";
    document.getElementById("passwordInput").value = "";
  } else {
    document.getElementById("passwordError").textContent =
      "Incorrect password. Try again.";
  }
});

// WORD LISTS

const wordLists = {

  people: [
    "Joshua Diaz",
    "Angela Diaz",
    "Zurisadai Murillo",
    "Fabian Palacios",
    "Xavier Fennel"
  ],

  vape: [
    "Blue Rancher",
    "Blue Razz Ice",
    "Gummy Bear",
    "Miami Mint",
    "Strawberry Ice"
  ],

  brainrot: [
    "Nah they usually tell me I look like Shallisa",
    "What would you do if when you’re okay so he said yes would go",
    "Wouldn’t you like to know weather boy",
    "Is this fucking play about us",
    "The streets killed me"
  ]

};

const topicNames = {
  people: "People You Might Know",
  vape: "Vape Flavorz",
  brainrot: "Do You Know It? (Brain Rot)"
};

// GAME ELEMENTS

const menu = document.getElementById("menu");
const gameScreen = document.getElementById("gameScreen");
const endScreen = document.getElementById("endScreen");
const wordArea = document.getElementById("word");
const keyboard = document.getElementById("keyboard");
const message = document.getElementById("message");
const remaining = document.getElementById("remaining");

let currentTopic = "people";
let secretWord = "";
let guessedLetters = [];
let wrongGuesses = 0;

const maxWrong = 11;

const drawingParts = [
  "head", "body", "leftArm", "rightArm",
  "leftLeg", "rightLeg",
  "leftEye1", "leftEye2",
  "rightEye1", "rightEye2", "frown"
];

// SHOW SCREEN

function showScreen(screen) {
  [menu, gameScreen, endScreen].forEach(s =>
    s.classList.remove("active")
  );

  screen.classList.add("active");
}

// START GAME

function startGame(topic) {

  currentTopic = topic;

  const words = wordLists[topic];

  secretWord = words[Math.floor(Math.random() * words.length)];

  guessedLetters = [];
  wrongGuesses = 0;

  document.getElementById("topicLabel").textContent =
    "Topic: " + topicNames[topic];

  message.textContent = "Pick a letter to begin.";
  message.className = "message";

  drawingParts.forEach(id =>
    document.getElementById(id).style.display = "none"
  );

  buildKeyboard();
  updateWord();
  updateCount();

  showScreen(gameScreen);
}

// BUILD KEYBOARD

function buildKeyboard() {

  keyboard.innerHTML = "";

  "abcdefghijklmnopqrstuvwxyz".split("").forEach(letter => {

    const button = document.createElement("button");

    button.className = "key";
    button.textContent = letter.toUpperCase();

    button.addEventListener("click", () =>
      guessLetter(letter, button)
    );

    keyboard.appendChild(button);

  });

}

// UPDATE WORD
// Each word stays together and phrases wrap between words.

function updateWord() {

  wordArea.innerHTML = "";

  secretWord.split(" ").forEach(word => {

    const group = document.createElement("span");

    group.className = "word-group";

    [...word].forEach(letter => {

      const slot = document.createElement("span");

      if (!/[a-z]/i.test(letter)) {

        slot.className = "letter-slot";
        slot.textContent = letter;
        slot.style.borderBottom = "none";

      } else {

        slot.className = "letter-slot";

        slot.textContent =
          guessedLetters.includes(letter.toLowerCase())
          ? letter
          : "";

      }

      group.appendChild(slot);

    });

    wordArea.appendChild(group);

  });

}

// UPDATE COUNT

function updateCount() {

  remaining.textContent =
    `Incorrect guesses: ${wrongGuesses} / ${maxWrong}`;

}

// GUESS LETTER

function guessLetter(letter, button) {

  if (guessedLetters.includes(letter) ||
      wrongGuesses >= maxWrong) return;

  guessedLetters.push(letter);

  button.disabled = true;

  if (secretWord.toLowerCase().includes(letter)) {

    message.textContent = "Correct guess!";
    message.className = "message win";

  } else {

    wrongGuesses++;

    message.textContent = "ERR! Wrong!";
    message.className = "message lose";

    drawNextPart();

  }

  updateWord();
  updateCount();

  if ([...secretWord.toLowerCase()]
      .filter(char => /[a-z]/.test(char))
      .every(char => guessedLetters.includes(char))) {

    finishGame(true);

  } else if (wrongGuesses >= maxWrong) {

    finishGame(false);

  }

}

// DRAW NEXT PART

function drawNextPart() {

  const part = drawingParts[wrongGuesses - 1];

  if (part) {
    document.getElementById(part).style.display = "block";
  }

}

// FINISH GAME

function finishGame(won) {

  keyboard.querySelectorAll("button").forEach(button =>
    button.disabled = true
  );

  showScreen(endScreen);

  if (won) {

    document.getElementById("endTitle").textContent =
      "Congratulations!";

    document.getElementById("endMessage").textContent =
      `You guessed correctly! The word was "${secretWord}".`;

  } else {

    document.getElementById("endTitle").textContent =
      "Game over!";

    document.getElementById("endMessage").textContent =
      `The word was "${secretWord}". Better luck next time!`;

  }

}

// TOPIC BUTTONS

document.querySelectorAll("[data-topic]").forEach(button => {

  button.addEventListener("click", () =>
    startGame(button.dataset.topic)
  );

});

// PLAY AGAIN

document.getElementById("playAgain").addEventListener("click", () =>
  startGame(currentTopic)
);

// CHOOSE ANOTHER TOPIC

document.getElementById("chooseTopic").addEventListener("click", () =>
  showScreen(menu)
);

// BACK TO TOPICS

document.getElementById("backToTopics").addEventListener("click", () =>
  showScreen(menu)
);

</script>

</body>
</html>
