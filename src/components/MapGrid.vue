<template>
  <div class="game-container">
    <div class="header-container">
      <div class="stats">
        <div class="row level-row">
          <span>Level</span>
          <span class="level-display">{{ level }}</span>
        </div>
        <div class="row score-time-row">
          <p>Score: {{ score }}</p>
          <div class="time-display">
            <p>Time Left: {{ timeLeft }}s</p>
            <progress :value="timeLeft" :max="levelTime" class="time-bar"></progress>
          </div>
        </div>
        <div class="row hp-row">
          <span>Hp:</span>
          <div class="heart-container">
            <span v-for="n in 10" :key="n" class="heart-icon" :class="{ 'filled': hp >= n * 10, 'half': hp === n * 10 - 5 }"></span>
          </div>
        </div>
        <div class="row other-stats-row">
          <p>Hits: {{ hits }} | Misses: {{ misses }} | Accuracy: {{ accuracy }}%</p>
          <p>Combo: x{{ combo }}</p>
        </div>
      </div>
      <button @click="togglePause" :disabled="gameOver" class="pause-icon-btn">⏸</button>
    </div>
    

    <div class="map">
      <div
        v-for="(cell, index) in cells"
        :key="index"
        class="cell"
        :class="{
          target: targets.includes(index),
          wrong: wrongClicks.includes(index)
        }"
        @click="handleClick(index)"
      ></div>
    </div>
    
    <div v-if="isPaused" class="game-overlay pause-overlay">
      <h2>Game Paused</h2>
      <button @click="togglePause">Continue</button>
      <button @click="restartGameAndClosePause">Restart</button>

      <div class="pause-leaderboard">
        <h3>Leaderboard</h3>
        <ol>
          <li v-for="(item, idx) in leaderboard" :key="idx">
            {{ item.name }} - {{ item.score }}
          </li>
        </ol>
      </div>
    </div>

    <div v-if="gameOver" class="game-over game-overlay">
      <h2>Game Over!</h2>
      <p>Your Score: {{ score }}</p>
      <input v-model="playerName" placeholder="Enter your name" />
      <button @click="saveScore">Save Score</button>

      <div class="pause-leaderboard">
        <h3>Leaderboard</h3>
          <ol>
            <li v-for="(item, idx) in leaderboard" :key="idx">
              {{ item.name }} - {{ item.score }}
            </li>
          </ol>
      </div>
      
      <button @click="restartGame">Play Again</button>
    </div>

    <div v-if="isInterLevel" class="game-overlay inter-level-overlay">
      <p>Ready...</p>
      <h2 class="level-indicator">Level {{ level }}</h2>
      <p>Targets：{{ targetCount }}</p>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue';

const gridSize = 10;
let baseNumTargets = 5;
let targetCount = ref(baseNumTargets);
const cells = ref(Array(gridSize * gridSize).fill(0));

const score = ref(0);
const hits = ref(0);
const misses = ref(0);
const combo = ref(0);
const hp = ref(100);
const targets = ref([]);
const wrongClicks = ref([]);
const level = ref(1);
const timeLeft = ref(10);
const gameOver = ref(false);
const playerName = ref('');
const leaderboard = ref([]);
const isPaused = ref(false);
const isCritical = ref(false);
const isInterLevel = ref(false);

let targetMoveInterval = 3000;
let moveTimer = null;
let levelTimer = null;
let interLevelTimer = null;
const interLevelDuration = 3;
const levelTime = 10;

function spawnTargets() {
  const newTargets = [];
  const numTargets = Math.max(1, targetCount.value);
  while (newTargets.length < numTargets) {
    const idx = Math.floor(Math.random() * cells.value.length);
    if (!newTargets.includes(idx)) newTargets.push(idx);
  }
  targets.value = newTargets;
  checkLastTarget();
}

function handleClick(index) {
  if (gameOver.value || isPaused.value) return;

  if (targets.value.includes(index)) {
    hits.value++;
    combo.value++;
    score.value += 10 * combo.value;

    if (combo.value % 10 === 0) {
      hp.value = Math.min(100, hp.value + 5);
    }
    targets.value = targets.value.filter(t => t !== index);

    spawnTargets();
    startTargetMovement();
  } else {
    misses.value++;
    combo.value = 0;
    score.value = Math.max(0, score.value - 5);
    hp.value -= 10;
    wrongClicks.value.push(index);
    setTimeout(() => {
      wrongClicks.value = wrongClicks.value.filter(i => i !== index);
    }, 300);
    if (hp.value <= 0) endGame();
  }
  checkLastTarget();
}

const accuracy = computed(() => {
  const total = hits.value + misses.value;
  return total ? Math.round((hits.value / total) * 100) : 0;
});

function restartTargetMovementTimer() {
  clearInterval(moveTimer);
  if (!gameOver.value && !isPaused.value && !isInterLevel.value) {
    moveTimer = setInterval(targetMovementLogic, targetMoveInterval);
  }
}

function targetMovementLogic() {
  if (isPaused.value || gameOver.value || isInterLevel.value) return;

  const wasCritical = targets.value.length === 1;

  if (wasCritical) {
      hp.value -= 10;
      misses.value++;
      
      if (hp.value <= 0) {
          hp.value = 0;
          endGame();
          return;
      }
  }

  spawnTargets();
}

function startTargetMovement() {
  clearInterval(moveTimer);
  restartTargetMovementTimer();
}

function startLevelTimer() {
  clearInterval(levelTimer);
  timeLeft.value = levelTime;

  levelTimer = setInterval(() => {
    timeLeft.value--;
    if (timeLeft.value <= 0) {
      nextLevel();
    }
  }, 1000);
}

function resumeLevelTimer() {
  clearInterval(levelTimer);

  levelTimer = setInterval(() => {
    timeLeft.value--;

    if (timeLeft.value <= 0) {
      nextLevel();
    }
  }, 1000);
}

function nextLevel() {
  clearInterval(levelTimer);
  clearInterval(moveTimer);
  clearInterval(interLevelTimer);

  targets.value = [];

  level.value++;
  targetCount.value = Math.max(1, targetCount.value - 1);
  targetMoveInterval = Math.max(300, targetMoveInterval - 100);

  isInterLevel.value = true;
  let countdown = interLevelDuration;

  interLevelTimer = setInterval(() => {
    countdown--;

    if (countdown <= 0) {
      clearInterval(interLevelTimer);
      isInterLevel.value = false;
      spawnTargets();
      restartTargetMovementTimer();
      startLevelTimer();
    }
  }, 1000);
}

function endGame() {
  gameOver.value = true;
  clearInterval(moveTimer);
  clearInterval(levelTimer);
  loadLeaderboard();
}

function saveScore() {
  const scores = JSON.parse(localStorage.getItem('leaderboard') || '[]');
  scores.push({ name: playerName.value || 'Anonymous', score: score.value });
  scores.sort((a, b) => b.score - a.score);
  if (scores.length > 5) scores.length = 5;
  localStorage.setItem('leaderboard', JSON.stringify(scores));
  loadLeaderboard();
}

function loadLeaderboard() {
  leaderboard.value = JSON.parse(localStorage.getItem('leaderboard') || '[]');
}

function togglePause() {
  isPaused.value = !isPaused.value;
  if (isPaused.value) {
    clearInterval(moveTimer);
    clearInterval(levelTimer);

    loadLeaderboard();
  } else {
    startTargetMovement();
    resumeLevelTimer();
  }
}

function checkLastTarget() {
  isCritical.value = targets.value.length === 1;
}

function restartGame() {
  clearInterval(moveTimer);
  clearInterval(levelTimer);
  clearInterval(interLevelTimer);

  score.value = 0;
  hits.value = 0;
  misses.value = 0;
  combo.value = 0;
  hp.value = 100;
  level.value = 0;
  gameOver.value = false;
  playerName.value = '';
  isPaused.value = false;
  isInterLevel.value = false;
  targetMoveInterval = 3000;
  targetCount.value = baseNumTargets + 1;
  nextLevel();
}

function restartGameAndClosePause() {
  isPaused.value = false;
  restartGame();
}

onMounted(() => {
  restartGame();
})

onBeforeUnmount(() => {
  clearInterval(moveTimer);
  clearInterval(levelTimer);
  clearInterval(interLevelTimer);
})
</script>

<style scoped>
.game-container {
  padding: 20px;
  position: relative;
  z-index: 1;
}

.header-container {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 20px;
}

.stats {
  flex-grow: 1;
  margin-right: 15px;
  padding: 15px;
  border: 1px solid #ccc;
  border-radius: 8px;
  background: #f9f9f9;
}

.row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 10px;
  padding-bottom: 5px;
  border-bottom: 1px dashed #eee;
}

.level-row {
  justify-content: center;
  margin-bottom: 15px;
  border-bottom: none;
}

.level-row span {
  font-size: 1.2em;
  font-weight: bold;
  color: #555;
}

.level-display {
  font-size: 3em;
  color: #ff5757;
  margin-left: 10px;
}

.score-time-row > p {
  font-size: 1.1em;
  font-weight: bold;
  color: #444;
}

.time-display {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
}

.time-bar {
  width: 120px;
  height: 8px;
  -webkit-appearance: none;
  appearance: none;
  border: none;
}

.time-bar::-webkit-progress-bar {
  background-color: #eee;
  border-radius: 5px;
}
.time-bar::-webkit-progress-value {
  background-color: #5d9cec;
  border-radius: 5px;
  transition: width 1s linear;
}
.time-bar::-moz-progress-bar {
  background-color: #5d9cec;
  border-radius: 5px;
}

.hp-row {
  margin-top: 10px;
  border-bottom: 1px dashed #eee;
  padding-bottom: 10px;
}

.heart-container {
  display: flex;
  gap: 5px;
}

.heart-icon {
  display: inline-block;
  width: 20px;
  height: 20px;
  background-size: cover;
  background-repeat: no-repeat;
  background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path fill="%23ccc" d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/></svg>');
}
.heart-icon.filled {
  background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path fill="%23ff0000" d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/></svg>');
}
.heart-icon.half {
  background: linear-gradient(to right, #ff0000 50%, #ccc 50%);
  -webkit-mask: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/></svg>') no-repeat center;
  mask: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/></svg>') no-repeat center;
  mask-size: cover;
  -webkit-mask-size: cover;
}

.game-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 10;
  background-color: rgba(0, 0, 0, 0.9);
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  color: white;
  padding: 20px;
  box-sizing: border-box;
}

.pause-overlay {
  background-color: rgba(0, 0, 0, 0.75);
}

.pause-overlay h2 {
  font-size: 2em;
  margin-bottom: 20px;
}

.pause-overlay button {
  margin: 10px 0;
  padding: 10px 20px;
  font-size: 1.2em;
  cursor: pointer;
  border: none;
  border-radius: 5px;
  background-color: #4caf50;
  color: white;
}

.pause-icon-btn {
  position: absolute;
  top: 20px;
  right: 20px;
  z-index: 5;
  background: #ffdb58;
  color: #333;
  border: 2px solid #333;
  border-radius: 50%;
  width: 40px;
  height: 40px;
  line-height: 40px;
  text-align: center;
  font-size: 1.2em;
  cursor: pointer;
  padding: 0;
  transition: transform 0.1s;
}

.pause-icon-btn:hover:not(:disabled) {
    background: #fcf8c4;
    transform: scale(1.05);
}

.pause-icon-btn:disabled {
    cursor: not-allowed;
    opacity: 0.6;
}

.game-over {
  background-color: #333;
  padding: 30px;
  border-radius: 10px;
  width: 90%;
  max-width: 400px;
}

.game-over h2, .game-over h3, .game-over p, .game-over li {
    color: white;
}

.pause-leaderboard {
  margin-top: 20px;
  padding: 15px;
  border: 1px solid #777;
  border-radius: 8px;
  background-color: rgba(255, 255, 255, 0.1);
  width: 80%;
  max-width: 300px;
  text-align: center;
}

.pause-leaderboard h3 {
    margin-top: 0;
    color: #ffdb58;
    border-bottom: 1px solid #ffdb58;
    padding-bottom: 5px;
}

.pause-leaderboard ol {
    padding-left: 0;
    list-style-position: inside;
}

.pause-leaderboard li {
    font-size: 1em;
    padding: 3px 0;
    color: white;
}

.stats p {
  margin: 5px 0;
}

.map {
  display: grid;
  grid-template-columns: repeat(10, 40px);
  grid-template-rows: repeat(10, 40px);
  gap: 4px;
  margin-top: 20px;
}

.cell {
  width: 40px;
  height: 40px;
  background-color: #ddd;
  border-radius: 4px;
  cursor: pointer;
  transition: 0.15s;
}

.cell:hover {
  background-color: #6445ff;
}

.target {
  background-color: #ff5757;
  transform: scale(1.1);
  transition: transform 0.2s;
}

.wrong {
  background-color: #ffeb3b;
  animation: flash 0.3s;
}

.inter-level-overlay {
    background-color: rgba(60, 179, 113, 0.95);
}

.inter-level-overlay .level-indicator {
    font-size: 5em;
    color: white;
    margin: 20px 0;
    animation: pulse 1.5s infinite; 
}

@keyframes pulse {
    0% { transform: scale(1); }
    50% { transform: scale(1.1); }
    100% { transform: scale(1); }
}

.inter-level-overlay p {
    font-size: 1.5em;
}

@keyframes flash {
  0% { transform: scale(1); }
  50% { transform: scale(1.3); }
  100% { transform: scale(1); }
}
</style>
