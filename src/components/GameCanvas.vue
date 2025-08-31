```vue
<script setup>
import { onMounted, onBeforeUnmount, ref, reactive, computed } from 'vue'
import ScoreBoard from './ScoreBoard.vue'
import StartOverlay from './StartOverlay.vue'
import GameOverModal from './GameOverModal.vue'

// --- Constants (spec-based) ---
const WIDTH = 400
const HEIGHT = 600
const BIRD_SIZE = 30
const GRAVITY = 2           // base gravity per tick
const JUMP = 40             // base jump height
const PIPE_WIDTH = 60
const GAP = 150
const TICK_MS = 15          // game loop
const SPAWN_MS = 1600       // fixed pipe spawn interval
const BASE_SPEED = 2
const JUMP_WINDOW = 200     // ms for tandem jump detection
const GRAVITY_INCREASE = 0.1 // gravity increment when falling
const MAX_GRAVITY_MULTIPLIER = 2 // cap gravity increase
const FALLING_THRESHOLD = 500 // ms to start increasing gravity

// --- State ---
const canvasRef = ref(null)
const ctx = ref(null)

const state = reactive({
  running: false,
  gameOver: false,
  score: 0,
  best: Number(localStorage.getItem('flappyBestScore') || 0),
  speed: BASE_SPEED,
  bird: {
    x: 80,
    y: HEIGHT / 2 - BIRD_SIZE / 2
  },
  pipes: [],
  lastSpeedIncreaseScore: 0, // track last score for speed increase
  lastJumpTime: 0,          // timestamp of last jump
  jumpMultiplier: 1,        // multiplier for tandem jumps
  isFalling: false,         // is bird falling?
  gravityMultiplier: 1      // multiplier for gravity when falling
})

let loopId = null
let spawnId = null
let resetJumpTimer = null // timer to reset jump multiplier

const canJump = computed(() => state.running && !state.gameOver)

let lastHue = null;

function randomPipeColor() {
  const hues = [210, 140, 260, 120, 0, 30, 180, 300];
  let h;
  do {
    h = hues[Math.floor(Math.random() * hues.length)];
  } while (h === lastHue);
  lastHue = h;
  return `hsl(${h} 80% 50%)`;
}

function spawnPipePair() {
  const minTop = 50
  const maxTop = HEIGHT - GAP - 50
  const topH = Math.floor(Math.random() * (maxTop - minTop + 1)) + minTop
  state.pipes.push({
    x: WIDTH,
    topH,
    color: randomPipeColor(),
    passed: false
  })
  //  Log distance to previous pipe
  if (state.pipes.length > 1) {
    const prevPipeX = state.pipes[state.pipes.length - 2].x
    const currentPipeX = state.pipes[state.pipes.length - 1].x
    console.log(`Pipe spawned. Distance to previous: ${currentPipeX - prevPipeX}px, Speed: ${state.speed}`)
  }
}

function resetGame() {
  state.running = false
  state.gameOver = false
  state.score = 0
  state.speed = BASE_SPEED
  state.bird.x = 80
  state.bird.y = HEIGHT / 2 - BIRD_SIZE / 2
  state.pipes = []
  state.lastSpeedIncreaseScore = 0
  state.lastJumpTime = 0
  state.jumpMultiplier = 1
  state.isFalling = false
  state.gravityMultiplier = 1
  clearTimers()
  draw()
}

function startGame() {
  if (state.running) return
  state.running = true
  state.gameOver = false
  spawnPipePair()
  spawnId = setInterval(spawnPipePair, SPAWN_MS) // fixed interval
  loopId = setInterval(tick, TICK_MS)
}

function gameOver() {
  state.running = false
  state.gameOver = true
  clearTimers()
  if (state.score > state.best) {
    state.best = state.score
    localStorage.setItem('flappyBestScore', String(state.best))
  }
}

function clearTimers() {
  if (loopId) { clearInterval(loopId); loopId = null }
  if (spawnId) { clearInterval(spawnId); spawnId = null }
  if (resetJumpTimer) { clearTimeout(resetJumpTimer); resetJumpTimer = null }
}

function jump() {
  const now = Date.now()
  const timeSinceLastJump = now - state.lastJumpTime

  // Tandem jump: increase multiplier if within window
  if (timeSinceLastJump < JUMP_WINDOW && state.jumpMultiplier < 1.5) {
    state.jumpMultiplier += 0.2 // increase up to 1.5x
  } else if (timeSinceLastJump >= JUMP_WINDOW) {
    state.jumpMultiplier = 1 // reset if too slow
  }

  // Apply jump with multiplier
  state.bird.y -= JUMP * state.jumpMultiplier
  if (state.bird.y < 0) state.bird.y = 0
  state.lastJumpTime = now
  state.isFalling = false
  state.gravityMultiplier = 1 // reset gravity on jump

  // Reset multiplier after 300ms of no jumps
  if (resetJumpTimer) clearTimeout(resetJumpTimer)
  resetJumpTimer = setTimeout(() => {
    state.jumpMultiplier = 1
  }, 300)

  if (!state.running) {
    if (state.gameOver) {
      resetGame()
    }
    startGame()
  }
}

function tick() {
  update()
  draw()
}

function update() {
  const now = Date.now()
  // Gravity with multiplier
  state.isFalling = (now - state.lastJumpTime > FALLING_THRESHOLD)
  if (state.isFalling) {
    state.gravityMultiplier = Math.min(state.gravityMultiplier + GRAVITY_INCREASE, MAX_GRAVITY_MULTIPLIER)
  }
  state.bird.y += GRAVITY * state.gravityMultiplier

  // Floor / Ceiling collision
  if (state.bird.y + BIRD_SIZE >= HEIGHT) {
    state.bird.y = HEIGHT - BIRD_SIZE
    return gameOver()
  }
  if (state.bird.y <= 0) {
    state.bird.y = 0
  }

  // Move pipes
  for (const p of state.pipes) {
    p.x -= state.speed
  }

  // Remove off-screen pipes
  while (state.pipes.length && state.pipes[0].x + PIPE_WIDTH < 0) {
    state.pipes.shift()
  }

  // Scoring and collision
  for (const p of state.pipes) {
    const birdRect = { x: state.bird.x, y: state.bird.y, w: BIRD_SIZE, h: BIRD_SIZE }
    const topRect = { x: p.x, y: 0, w: PIPE_WIDTH, h: p.topH }
    const bottomRect = { x: p.x, y: p.topH + GAP, w: PIPE_WIDTH, h: HEIGHT - (p.topH + GAP) }

    // Score: when bird passes pipe
    if (!p.passed && p.x + PIPE_WIDTH < state.bird.x) {
      p.passed = true
      state.score++
      // Difficulty ramp: increase speed every 10 points
      if (state.score % 10 === 0 && state.score > state.lastSpeedIncreaseScore) {
        state.speed += 0.5
        state.lastSpeedIncreaseScore = state.score
        console.log(`Speed increased to ${state.speed} at score ${state.score}`)
      }
    }

    if (intersects(birdRect, topRect) || intersects(birdRect, bottomRect)) {
      return gameOver()
    }
  }
}

function intersects(a, b) {
  return a.x < b.x + b.w &&
         a.x + a.w > b.x &&
         a.y < b.y + b.h &&
         a.y + a.h > b.y
}

// --- Drawing ---
function drawBackground() {
  const c = ctx.value
  const g = c.createLinearGradient(0, 0, 0, HEIGHT)
  g.addColorStop(0, '#e0f2fe')
  g.addColorStop(1, '#e0e7ff')
  c.fillStyle = g
  c.fillRect(0, 0, WIDTH, HEIGHT)
}

function drawBird() {
  const c = ctx.value
  c.font = `${BIRD_SIZE}px serif`
  c.textAlign = 'center'
  c.textBaseline = 'middle'
  c.fillText('🐥', state.bird.x + BIRD_SIZE / 2, state.bird.y + BIRD_SIZE / 2)
}

function drawPipes() {
  const c = ctx.value
  for (const p of state.pipes) {
    c.fillStyle = p.color
    c.fillRect(p.x, 0, PIPE_WIDTH, p.topH)
    c.fillRect(p.x, p.topH + GAP, PIPE_WIDTH, HEIGHT - (p.topH + GAP))
  }
}

function draw() {
  const c = ctx.value
  if (!c) return
  drawBackground()
  drawPipes()
  drawBird()
  if (!state.running && !state.gameOver) {
    c.fillStyle = 'rgba(0,0,0,0.2)'
    c.fillRect(0,0,WIDTH,HEIGHT)
    c.fillStyle = 'white'
    c.font = 'bold 20px system-ui'
    c.textAlign = 'center'
    c.fillText('شروع: کلیک یا Space', WIDTH/2, HEIGHT/2)
  }
}

// --- Events ---
function onKey(e) {
  if (e.code === 'Space') {
    e.preventDefault()
    if (state.gameOver) {
      resetGame()
      startGame()
    } else {
      jump()
    }
  }
}

function onClick() {
  if (state.gameOver) {
    resetGame()
    startGame()
  } else {
    jump()
  }
}

onMounted(() => {
  const canvas = canvasRef.value
  ctx.value = canvas.getContext('2d')
  draw()
  window.addEventListener('keydown', onKey)
  canvas.addEventListener('pointerdown', onClick, { passive: true })
})

onBeforeUnmount(() => {
  clearTimers()
  window.removeEventListener('keydown', onKey)
  const canvas = canvasRef.value
  if (canvas) canvas.removeEventListener('pointerdown', onClick)
})
</script>

<template>
  <div class="flex flex-col items-center gap-3">
    <ScoreBoard :score="state.score" :best="state.best" />
    <div class="relative rounded-2xl overflow-hidden ring-1 ring-black/5 shadow-xl">
      <canvas
        ref="canvasRef"
        :width="WIDTH"
        :height="HEIGHT"
        class="bg-white block"
        :style="{ width: WIDTH + 'px', height: HEIGHT + 'px' }"
      >
    </canvas>

      <StartOverlay v-if="!state.running && !state.gameOver" @start="() => { resetGame(); startGame() }" />
      <GameOverModal v-if="state.gameOver" :score="state.score" :best="state.best" @restart="() => { resetGame(); startGame() }" />
    </div>
    <p class="text-xs text-gray-600">
       Space یا کلیک = پرش ◾ با عبور از هر لوله امتیاز می‌گیری ◾  سرعت به‌تدریج زیاد می‌شه
    </p>
  </div>
</template>

<style scoped>
</style>