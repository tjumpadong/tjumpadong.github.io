<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue'

type Mode = 'attract' | 'run' | 'caught'
type Point = { x: number; y: number }
type Spark = Point & { vx: number; vy: number; life: number; max: number }

interface ChaseState {
  w: number
  h: number
  mode: Mode
  time: number
  runTime: number
  best: number
  trail: Point[]
  runner: { x: number; y: number; angle: number }
  chaser: { x: number; y: number; angle: number; speed: number }
  chaserTrail: Point[]
  sparks: Spark[]
  pointer: Point | null
  keys: Set<string>
  touchActive: boolean
  caughtTimer: number
  labelTimer: number
  emitTimer: number
  initialized: boolean
}

const stageEl = ref<HTMLDivElement | null>(null)
const canvasEl = ref<HTMLCanvasElement | null>(null)
const timeEl = ref<HTMLSpanElement | null>(null)
const bestEl = ref<HTMLSpanElement | null>(null)
const statusEl = ref<HTMLParagraphElement | null>(null)

const TAU = Math.PI * 2
const ATTRACT_SPEED = 168
const RUN_SPEED = 208
const CHASER_START_SPEED = 120
const CHASER_MAX_SPEED = 320
const RUN_TURN_RATE = 2.75
const CHASER_TURN_RATE = 2.95
const CATCH_DISTANCE = 16
const TRAIL_STEP = 2.6

const state: ChaseState = {
  w: 0,
  h: 0,
  mode: 'attract',
  time: 0,
  runTime: 0,
  best: 0,
  trail: [],
  runner: { x: 0, y: 0, angle: -0.3 },
  chaser: { x: 0, y: 0, angle: 0, speed: CHASER_START_SPEED },
  chaserTrail: [],
  sparks: [],
  pointer: null,
  keys: new Set(),
  touchActive: false,
  caughtTimer: 0,
  labelTimer: 0,
  emitTimer: 0,
  initialized: false,
}

let ctx: CanvasRenderingContext2D | null = null
let raf = 0
let last = 0
let reduced = false
let inView = true
let motionQuery: MediaQueryList | null = null
let inputHint = 'Move to run. Pointer or arrow keys.'
const cleanups: Array<() => void> = []

const clamp = (value: number, min: number, max: number) => Math.min(max, Math.max(min, value))

const wrapAngle = (angle: number) => {
  const turned = (angle + Math.PI) % TAU
  return (turned < 0 ? turned + TAU : turned) - Math.PI
}

const turnToward = (current: number, target: number, maxDelta: number) => {
  const diff = wrapAngle(target - current)
  return current + Math.sign(diff) * Math.min(Math.abs(diff), maxDelta)
}

const setStatus = (text: string) => {
  if (statusEl.value) statusEl.value.textContent = text
}

const setTime = (seconds: number) => {
  if (timeEl.value) timeEl.value.textContent = `${seconds.toFixed(1)}s`
}

const setBest = () => {
  if (bestEl.value) bestEl.value.textContent = `Best ${state.best.toFixed(1)}s`
}

const addTrailPoint = () => {
  const points = state.trail
  const head = points[points.length - 1]
  const { x, y } = state.runner
  if (!head || Math.hypot(x - head.x, y - head.y) >= TRAIL_STEP) {
    points.push({ x, y })
    if (points.length > 2600) points.splice(0, points.length - 2600)
  }
}

const resetAttract = () => {
  state.mode = 'attract'
  state.runTime = 0
  state.caughtTimer = 0
  state.trail = []
  state.chaserTrail = []
  state.sparks = []
  state.runner.x = state.w * 0.5
  state.runner.y = state.h * 0.52
  state.runner.angle = -0.34
  state.chaser.x = state.runner.x - 190
  state.chaser.y = state.runner.y + 28
  state.chaser.angle = 0
  state.chaser.speed = CHASER_START_SPEED * 0.72

  const back = Math.min(320, state.w * 0.3)
  for (let i = 0; i < 70; i += 1) {
    const t = i / 69
    const distance = back * (1 - t)
    const sway = Math.sin(t * Math.PI) * 34
    state.trail.push({
      x: state.runner.x - Math.cos(state.runner.angle) * distance + Math.cos(state.runner.angle + Math.PI / 2) * sway,
      y: state.runner.y - Math.sin(state.runner.angle) * distance + Math.sin(state.runner.angle + Math.PI / 2) * sway,
    })
  }

  setTime(0)
  setStatus(inputHint)
}

const beginRun = () => {
  if (reduced || state.mode === 'run' || state.mode === 'caught') return
  state.mode = 'run'
  state.runTime = 0
  state.caughtTimer = 0
  state.chaser.speed = 0
  const gap = Math.hypot(state.runner.x - state.chaser.x, state.runner.y - state.chaser.y)
  if (gap < 250 || gap > 340) {
    state.chaser.x = clamp(state.runner.x - Math.cos(state.runner.angle) * 280, 28, state.w - 28)
    state.chaser.y = clamp(state.runner.y - Math.sin(state.runner.angle) * 280, 28, state.h - 28)
    state.chaser.angle = state.runner.angle
    state.chaserTrail = []
  }
  setTime(0)
  setStatus('Stay ahead of the ember.')
}

const catchRunner = () => {
  state.mode = 'caught'
  state.caughtTimer = 1.7
  state.best = Math.max(state.best, state.runTime)
  setBest()
  setStatus(`Caught at ${state.runTime.toFixed(1)}s. Move to run again.`)
  for (let i = 0; i < 34; i += 1) {
    const angle = Math.random() * TAU
    const speed = 30 + Math.random() * 150
    const life = 0.45 + Math.random() * 0.85
    state.sparks.push({
      x: state.chaser.x,
      y: state.chaser.y,
      vx: Math.cos(angle) * speed,
      vy: Math.sin(angle) * speed,
      life,
      max: life,
    })
  }
}

const avoidWalls = (desired: number) => {
  const margin = 70
  const { x, y } = state.runner
  let ax = 0
  let ay = 0
  if (x < margin) ax += 1 - x / margin
  if (x > state.w - margin) ax -= 1 - (state.w - x) / margin
  if (y < margin) ay += 1 - y / margin
  if (y > state.h - margin) ay -= 1 - (state.h - y) / margin
  if (ax === 0 && ay === 0) return desired
  const inward = Math.atan2(ay, ax)
  const strength = Math.min(1, Math.hypot(ax, ay))
  return desired + wrapAngle(inward - desired) * (0.3 + strength * 0.55)
}

const updateSparks = (dt: number) => {
  for (let i = state.sparks.length - 1; i >= 0; i -= 1) {
    const spark = state.sparks[i]
    spark.x += spark.vx * dt
    spark.y += spark.vy * dt
    spark.vx *= 0.98
    spark.vy *= 0.98
    spark.life -= dt
    if (spark.life <= 0) state.sparks.splice(i, 1)
  }
}

const emitSpark = (dt: number) => {
  state.emitTimer += dt
  if (state.emitTimer < 0.055) return
  state.emitTimer = 0
  if (state.sparks.length > 42) return
  const back = state.chaser.angle + Math.PI + (Math.random() - 0.5) * 1.4
  const speed = 12 + Math.random() * 34
  const life = 0.28 + Math.random() * 0.4
  state.sparks.push({
    x: state.chaser.x + (Math.random() - 0.5) * 6,
    y: state.chaser.y + (Math.random() - 0.5) * 6,
    vx: Math.cos(back) * speed,
    vy: Math.sin(back) * speed,
    life,
    max: life,
  })
}

const update = (dt: number) => {
  state.time += dt

  if (state.mode === 'caught') {
    state.caughtTimer -= dt
    updateSparks(dt)
    if (state.caughtTimer <= 0) {
      resetAttract()
      setStatus('Move to run again.')
    }
    return
  }

  if (state.mode === 'run') {
    state.runTime += dt
    const wake = Math.min(1, state.runTime / 1.2)
    state.chaser.speed = Math.min(CHASER_MAX_SPEED, (112 + state.runTime * 5.2) * wake)
  }

  let desired = state.runner.angle
  if (state.mode === 'attract') {
    desired = Math.atan2(Math.sin(state.time * 0.37) * 1.25, Math.cos(state.time * 0.23) * 1.55)
  } else if (state.keys.size > 0) {
    let dx = 0
    let dy = 0
    if (state.keys.has('arrowleft') || state.keys.has('a')) dx -= 1
    if (state.keys.has('arrowright') || state.keys.has('d')) dx += 1
    if (state.keys.has('arrowup') || state.keys.has('w')) dy -= 1
    if (state.keys.has('arrowdown') || state.keys.has('s')) dy += 1
    if (dx !== 0 || dy !== 0) desired = Math.atan2(dy, dx)
  } else if (state.pointer) {
    const dx = state.pointer.x - state.runner.x
    const dy = state.pointer.y - state.runner.y
    if (Math.hypot(dx, dy) > 8) desired = Math.atan2(dy, dx)
  }

  desired = avoidWalls(desired)
  const turnRate = state.mode === 'attract' ? 1.15 : RUN_TURN_RATE
  state.runner.angle = turnToward(state.runner.angle, desired, turnRate * dt)

  const runnerSpeed = state.mode === 'attract' ? ATTRACT_SPEED : RUN_SPEED
  state.runner.x = clamp(
    state.runner.x + Math.cos(state.runner.angle) * runnerSpeed * dt,
    26,
    state.w - 26,
  )
  state.runner.y = clamp(
    state.runner.y + Math.sin(state.runner.angle) * runnerSpeed * dt,
    26,
    state.h - 26,
  )
  addTrailPoint()

  const lead = state.mode === 'run' ? Math.min(0.16, Math.max(0, state.runTime - 4) * 0.016) : 0
  const aimX = state.runner.x + Math.cos(state.runner.angle) * RUN_SPEED * lead
  const aimY = state.runner.y + Math.sin(state.runner.angle) * RUN_SPEED * lead
  const chaseAngle = Math.atan2(aimY - state.chaser.y, aimX - state.chaser.x)
  state.chaser.angle = turnToward(state.chaser.angle, chaseAngle, CHASER_TURN_RATE * dt)
  state.chaser.x = clamp(
    state.chaser.x + Math.cos(state.chaser.angle) * state.chaser.speed * dt,
    4,
    state.w - 4,
  )
  state.chaser.y = clamp(
    state.chaser.y + Math.sin(state.chaser.angle) * state.chaser.speed * dt,
    4,
    state.h - 4,
  )

  state.chaserTrail.push({ x: state.chaser.x, y: state.chaser.y })
  if (state.chaserTrail.length > 22) state.chaserTrail.shift()
  emitSpark(dt)
  updateSparks(dt)

  if (state.mode === 'run') {
    const distance = Math.hypot(state.runner.x - state.chaser.x, state.runner.y - state.chaser.y)
    if (distance < CATCH_DISTANCE) {
      catchRunner()
      return
    }
    state.labelTimer += dt
    if (state.labelTimer > 0.1) {
      state.labelTimer = 0
      setTime(state.runTime)
    }
  }
}

const pathOf = (points: Point[]) => {
  const path = new Path2D()
  if (points.length === 0) return path
  path.moveTo(points[0].x, points[0].y)
  for (let i = 1; i < points.length; i += 1) path.lineTo(points[i].x, points[i].y)
  return path
}

const drawTrail = () => {
  if (!ctx || state.trail.length < 2) return
  const points = state.trail
  const tail = points[0]
  const head = points[points.length - 1]
  const path = pathOf(points)

  const halo = ctx.createLinearGradient(tail.x, tail.y, head.x, head.y)
  halo.addColorStop(0, 'rgba(116, 138, 255, 0)')
  halo.addColorStop(0.35, 'rgba(116, 138, 255, 0.06)')
  halo.addColorStop(1, 'rgba(150, 170, 255, 0.34)')

  const core = ctx.createLinearGradient(tail.x, tail.y, head.x, head.y)
  core.addColorStop(0, 'rgba(228, 234, 255, 0)')
  core.addColorStop(0.22, 'rgba(228, 234, 255, 0.16)')
  core.addColorStop(0.72, 'rgba(240, 244, 255, 0.72)')
  core.addColorStop(1, 'rgba(255, 255, 255, 0.98)')

  ctx.save()
  ctx.lineCap = 'round'
  ctx.lineJoin = 'round'
  ctx.strokeStyle = halo
  ctx.lineWidth = 30
  ctx.stroke(path)
  ctx.strokeStyle = core
  ctx.lineWidth = 12
  ctx.stroke(path)
  ctx.strokeStyle = 'rgba(255, 255, 255, 0.96)'
  ctx.lineWidth = 5
  ctx.stroke(path)
  ctx.restore()
}

const drawChaserTrail = () => {
  if (!ctx || state.chaserTrail.length < 2) return
  const path = pathOf(state.chaserTrail)
  ctx.save()
  ctx.lineCap = 'round'
  ctx.lineJoin = 'round'
  ctx.strokeStyle = 'rgba(255, 118, 74, 0.22)'
  ctx.lineWidth = 3
  ctx.stroke(path)
  ctx.restore()
}

const drawSparks = () => {
  if (!ctx) return
  ctx.save()
  for (const spark of state.sparks) {
    const alpha = Math.max(0, Math.min(1, spark.life / spark.max))
    ctx.globalAlpha = alpha
    ctx.fillStyle = alpha > 0.55 ? '#ffd2bd' : '#ff8a5c'
    ctx.beginPath()
    ctx.arc(spark.x, spark.y, 1 + alpha * 1.7, 0, TAU)
    ctx.fill()
  }
  ctx.restore()
}

const drawChaser = () => {
  if (!ctx) return
  const pulse = 1 + Math.sin(state.time * 9) * 0.055
  const radius = 6.8 * pulse
  const { x, y } = state.chaser
  const glow = ctx.createRadialGradient(x, y, 0, x, y, 52)
  glow.addColorStop(0, 'rgba(255, 135, 90, 0.52)')
  glow.addColorStop(0.38, 'rgba(255, 95, 55, 0.18)')
  glow.addColorStop(1, 'rgba(255, 95, 55, 0)')
  ctx.save()
  ctx.fillStyle = glow
  ctx.fillRect(x - 52, y - 52, 104, 104)
  ctx.beginPath()
  ctx.arc(x, y, radius, 0, TAU)
  ctx.fillStyle = '#ff7a4d'
  ctx.fill()
  ctx.beginPath()
  ctx.arc(x - 1.6, y - 1.6, 2.3, 0, TAU)
  ctx.fillStyle = '#ffe5d8'
  ctx.fill()
  ctx.restore()
}

const drawRunner = () => {
  if (!ctx) return
  const { x, y } = state.runner
  const glow = ctx.createRadialGradient(x, y, 0, x, y, 30)
  glow.addColorStop(0, 'rgba(238, 244, 255, 0.3)')
  glow.addColorStop(1, 'rgba(200, 216, 255, 0)')
  ctx.save()
  ctx.fillStyle = glow
  ctx.fillRect(x - 30, y - 30, 60, 60)
  ctx.beginPath()
  ctx.arc(x, y, 9.5, 0, TAU)
  ctx.fillStyle = 'rgba(8, 10, 16, 0.68)'
  ctx.fill()
  ctx.shadowColor = 'rgba(220, 232, 255, 0.9)'
  ctx.shadowBlur = 14
  ctx.beginPath()
  ctx.arc(x, y, 6.2, 0, TAU)
  ctx.fillStyle = '#ffffff'
  ctx.fill()
  ctx.restore()
}

const drawDanger = () => {
  if (!ctx || state.mode !== 'run') return
  const distance = Math.hypot(state.runner.x - state.chaser.x, state.runner.y - state.chaser.y)
  const danger = clamp(1 - distance / 220, 0, 1)
  if (danger < 0.02) return
  const glow = ctx.createRadialGradient(
    state.w / 2,
    state.h / 2,
    Math.min(state.w, state.h) * 0.18,
    state.w / 2,
    state.h / 2,
    Math.max(state.w, state.h) * 0.72,
  )
  glow.addColorStop(0, 'rgba(255, 90, 50, 0)')
  glow.addColorStop(1, `rgba(255, 80, 45, ${0.22 * danger})`)
  ctx.save()
  ctx.fillStyle = glow
  ctx.fillRect(0, 0, state.w, state.h)
  ctx.restore()
}

const drawCatchFlash = () => {
  if (!ctx || state.mode !== 'caught') return
  const alpha = Math.max(0, state.caughtTimer / 1.7)
  const glow = ctx.createRadialGradient(
    state.chaser.x,
    state.chaser.y,
    0,
    state.chaser.x,
    state.chaser.y,
    Math.max(state.w, state.h) * 0.6,
  )
  glow.addColorStop(0, `rgba(255, 128, 82, ${0.2 * alpha})`)
  glow.addColorStop(0.45, `rgba(255, 90, 50, ${0.07 * alpha})`)
  glow.addColorStop(1, 'rgba(255, 90, 50, 0)')
  ctx.save()
  ctx.fillStyle = glow
  ctx.fillRect(0, 0, state.w, state.h)
  ctx.restore()
}

const draw = () => {
  if (!ctx) return
  ctx.clearRect(0, 0, state.w, state.h)
  drawTrail()
  drawChaserTrail()
  drawSparks()
  drawChaser()
  drawRunner()
  drawDanger()
  drawCatchFlash()
}

const drawStatic = () => {
  if (!ctx || state.w === 0 || state.h === 0) return
  const points: Point[] = []
  const count = 190
  for (let i = 0; i < count; i += 1) {
    const t = i / (count - 1)
    points.push({
      x: state.w * (0.06 + t * 0.88),
      y:
        state.h * 0.52 +
        Math.sin(t * TAU * 1.18 + 0.55) * state.h * 0.17 +
        Math.sin(t * TAU * 2.7 + 0.2) * state.h * 0.035,
    })
  }
  state.trail = points
  state.runner = { ...points[points.length - 1], angle: 0 }
  state.chaser = { ...points[Math.floor(count * 0.62)], angle: 0, speed: 0 }
  state.chaserTrail = points.slice(Math.floor(count * 0.5), Math.floor(count * 0.62))
  state.sparks = []
  state.mode = 'attract'
  ctx.clearRect(0, 0, state.w, state.h)
  draw()
}

const loop = (now: number) => {
  raf = requestAnimationFrame(loop)
  const dt = Math.min(0.05, Math.max(0, (now - last) / 1000))
  last = now
  if (dt > 0) {
    update(dt)
    draw()
  }
}

const syncLoop = () => {
  const shouldRun = !reduced && !document.hidden && inView
  if (shouldRun && raf === 0) {
    last = performance.now()
    raf = requestAnimationFrame(loop)
  } else if (!shouldRun && raf !== 0) {
    cancelAnimationFrame(raf)
    raf = 0
  }
}

const measure = () => {
  const stage = stageEl.value
  const canvas = canvasEl.value
  if (!stage || !canvas) return
  const rect = stage.getBoundingClientRect()
  if (rect.width < 2 || rect.height < 2) return
  const dpr = Math.min(window.devicePixelRatio || 1, 2)
  state.w = rect.width
  state.h = rect.height
  canvas.width = Math.round(rect.width * dpr)
  canvas.height = Math.round(rect.height * dpr)
  canvas.style.width = '100%'
  canvas.style.height = '100%'
  ctx = canvas.getContext('2d')
  ctx?.setTransform(dpr, 0, 0, dpr, 0, 0)

  if (!state.initialized) {
    state.initialized = true
    resetAttract()
  } else {
    state.runner.x = clamp(state.runner.x, 10, state.w - 10)
    state.runner.y = clamp(state.runner.y, 10, state.h - 10)
    state.chaser.x = clamp(state.chaser.x, 4, state.w - 4)
    state.chaser.y = clamp(state.chaser.y, 4, state.h - 4)
  }

  if (reduced) {
    drawStatic()
    setStatus('Reduced motion is on. The chase holds still.')
  } else {
    draw()
  }
}

const pointerPosition = (event: PointerEvent): Point => {
  const rect = stageEl.value?.getBoundingClientRect()
  if (!rect) return { x: 0, y: 0 }
  return { x: event.clientX - rect.left, y: event.clientY - rect.top }
}

onMounted(() => {
  const stage = stageEl.value
  const canvas = canvasEl.value
  if (!stage || !canvas) return

  motionQuery = window.matchMedia('(prefers-reduced-motion: reduce)')
  reduced = motionQuery.matches
  const hoverQuery = window.matchMedia('(hover: hover)')
  inputHint = hoverQuery.matches ? 'Move to run. Pointer or arrow keys.' : 'Drag to steer.'
  setStatus(inputHint)

  const onPointerMove = (event: PointerEvent) => {
    if (event.pointerType === 'touch' && !state.touchActive) return
    state.pointer = pointerPosition(event)
    if (state.mode !== 'run' && state.mode !== 'caught') beginRun()
  }

  const onPointerDown = (event: PointerEvent) => {
    if (event.pointerType === 'touch') state.touchActive = true
    state.pointer = pointerPosition(event)
    beginRun()
    canvas.focus({ preventScroll: true })
    stage.setPointerCapture(event.pointerId)
    event.preventDefault()
  }

  const onPointerUp = (event: PointerEvent) => {
    if (event.pointerType === 'touch') {
      state.touchActive = false
      state.pointer = null
    }
    if (stage.hasPointerCapture(event.pointerId)) stage.releasePointerCapture(event.pointerId)
  }

  const onPointerLeave = () => {
    if (!state.touchActive) state.pointer = null
  }

  const onKeyDown = (event: KeyboardEvent) => {
    const key = event.key.toLowerCase()
    if (!['arrowleft', 'arrowright', 'arrowup', 'arrowdown', 'a', 'd', 'w', 's'].includes(key)) return
    event.preventDefault()
    state.keys.add(key)
    beginRun()
  }

  const onKeyUp = (event: KeyboardEvent) => {
    state.keys.delete(event.key.toLowerCase())
  }

  const onBlur = () => state.keys.clear()

  const onMotionChange = () => {
    reduced = motionQuery?.matches ?? false
    if (reduced) {
      cancelAnimationFrame(raf)
      raf = 0
      drawStatic()
      setStatus('Reduced motion is on. The chase holds still.')
    } else {
      setStatus(state.mode === 'run' ? 'Stay ahead of the ember.' : inputHint)
      syncLoop()
    }
  }

  const onVisibility = () => syncLoop()

  const observer = new IntersectionObserver(
    (entries) => {
      inView = entries.some((entry) => entry.isIntersecting)
      syncLoop()
    },
    { threshold: 0.12 },
  )
  observer.observe(stage)

  const resizeObserver = new ResizeObserver(() => measure())
  resizeObserver.observe(stage)

  stage.addEventListener('pointermove', onPointerMove, { passive: true })
  addEventListener('pointerup', onPointerUp, { passive: true })
  addEventListener('pointercancel', onPointerUp, { passive: true })
  stage.addEventListener('pointerdown', onPointerDown)
  stage.addEventListener('pointerleave', onPointerLeave)
  canvas.addEventListener('keydown', onKeyDown)
  canvas.addEventListener('keyup', onKeyUp)
  canvas.addEventListener('blur', onBlur)
  document.addEventListener('visibilitychange', onVisibility)
  motionQuery.addEventListener('change', onMotionChange)

  measure()
  syncLoop()

  cleanups.push(() => {
    stage.removeEventListener('pointermove', onPointerMove)
    removeEventListener('pointerup', onPointerUp)
    removeEventListener('pointercancel', onPointerUp)
    stage.removeEventListener('pointerdown', onPointerDown)
    stage.removeEventListener('pointerleave', onPointerLeave)
    canvas.removeEventListener('keydown', onKeyDown)
    canvas.removeEventListener('keyup', onKeyUp)
    canvas.removeEventListener('blur', onBlur)
    document.removeEventListener('visibilitychange', onVisibility)
    motionQuery?.removeEventListener('change', onMotionChange)
    observer.disconnect()
    resizeObserver.disconnect()
    if (raf !== 0) cancelAnimationFrame(raf)
    raf = 0
  })
})

onBeforeUnmount(() => {
  for (const cleanup of cleanups) cleanup()
  cleanups.length = 0
})
</script>

<template>
  <section class="section chase" id="chase" style="--h: 1" aria-labelledby="chase-h">
    <div class="wrap">
      <div class="section-head chase__head">
        <p class="t-label">An interactive study</p>
        <h2 id="chase-h">Outrun the ember.</h2>
        <p>
          A white line, a warm ember, and the gap between them. Steer the line; the ember follows,
          and gets faster the longer you stay ahead.
        </p>
      </div>

      <div ref="stageEl" class="chase__stage">
        <canvas
          ref="canvasEl"
          tabindex="0"
          role="img"
          aria-label="An interactive chase: a white trail snakes across a dark field while a glowing ember follows it. Use the pointer or arrow keys to steer."
        ></canvas>

        <div class="chase__readout" aria-hidden="true">
          <span ref="timeEl" class="chase__time">0.0s</span>
          <span ref="bestEl" class="chase__best">Best 0.0s</span>
        </div>

        <p ref="statusEl" class="chase__status" aria-live="polite">
          Move to run. Pointer or arrow keys.
        </p>
      </div>
    </div>
  </section>
</template>

<style scoped>
.chase__head {
  max-width: 660px;
}

.chase__stage {
  position: relative;
  flex: 1 1 0;
  min-height: 320px;
  border-radius: clamp(18px, 2.2vw, 30px);
  overflow: hidden;
  isolation: isolate;
  cursor: crosshair;
  touch-action: none;
  background:
    linear-gradient(180deg, rgba(255, 255, 255, 0.045), transparent 26%),
    radial-gradient(92% 120% at 18% 0%, #1e2433 0%, #12151e 48%, #08090d 100%);
  border: 1px solid rgba(255, 255, 255, 0.12);
  box-shadow:
    0 40px 90px -48px rgba(9, 14, 36, 0.7),
    inset 0 1px 0 rgba(255, 255, 255, 0.07);
}

.chase__stage::before {
  content: '';
  position: absolute;
  inset: 0;
  z-index: 0;
  pointer-events: none;
  background-image: radial-gradient(rgba(255, 255, 255, 0.16) 1px, transparent 1.4px);
  background-size: 28px 28px;
  opacity: 0.16;
  mask-image: radial-gradient(120% 100% at 50% 42%, #000 30%, transparent 86%);
}

.chase__stage::after {
  content: '';
  position: absolute;
  inset: 0;
  z-index: 0;
  pointer-events: none;
  opacity: 0.045;
  mix-blend-mode: soft-light;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='160' height='160'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.9' numOctaves='2' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='.7'/%3E%3C/svg%3E");
}

.chase__stage canvas {
  position: absolute;
  inset: 0;
  z-index: 1;
  display: block;
  width: 100%;
  height: 100%;
}

.chase__stage:focus-visible {
  outline: 2px solid var(--action);
  outline-offset: 4px;
}

.chase__readout {
  position: absolute;
  top: 16px;
  right: 18px;
  z-index: 2;
  pointer-events: none;
  padding: 9px 11px;
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 10px;
  background: rgba(8, 10, 16, 0.44);
  backdrop-filter: blur(8px);
  text-align: right;
  font-family: var(--font-mono);
  font-variant-numeric: tabular-nums;
  color: rgba(238, 243, 255, 0.92);
}

.chase__time {
  font-size: 21px;
  line-height: 1;
  letter-spacing: -0.02em;
}

.chase__best {
  display: block;
  margin-top: 7px;
  font-size: 10px;
  line-height: 1.2;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: rgba(238, 243, 255, 0.42);
}

.chase__status {
  position: absolute;
  left: 18px;
  bottom: 16px;
  margin: 0;
  z-index: 2;
  pointer-events: none;
  max-width: calc(100% - 36px);
  padding: 7px 10px;
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 8px;
  background: rgba(8, 10, 16, 0.44);
  backdrop-filter: blur(8px);
  font-size: 11px;
  font-weight: 500;
  line-height: 1.5;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: rgba(238, 243, 255, 0.6);
}

.chase__status::before {
  content: '';
  display: inline-block;
  width: 6px;
  height: 6px;
  margin-right: 9px;
  border-radius: 50%;
  background: #ff7a4d;
  box-shadow: 0 0 10px rgba(255, 122, 77, 0.9);
  vertical-align: 1px;
}

@media (max-width: 639px) {
  .chase__stage {
    min-height: 300px;
    border-radius: 18px;
  }

  .chase__readout {
    top: 12px;
    right: 12px;
    padding: 7px 9px;
  }

  .chase__time {
    font-size: 18px;
  }

  .chase__status {
    left: 12px;
    bottom: 12px;
    max-width: calc(100% - 24px);
    padding: 6px 8px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .chase__stage {
    cursor: default;
    touch-action: pan-y;
  }
}

@media print {
  .chase {
    display: none !important;
  }
}
</style>
