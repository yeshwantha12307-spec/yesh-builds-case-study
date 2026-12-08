# Core Algorithms & Runtime Pseudocode — YESH.BUILDS

Plain-language logic behind the key interactive UI mechanics, client-side image processing, procedural audio pipeline, and validation flows in **YESH.BUILDS**.

---

## 1. Scroll & Pointer-Drag 30-Frame Hero Turntable (`PortraitTurntable.tsx`)

```text
CONST TOTAL_FRAMES = 30
STATE imageCache = Map<frameIndex, HTMLImageElement>
STATE currentFrame = 0

FUNCTION preloadFrames():
  // Prioritize Frame 0 immediately so hero paints without delay
  img0 = await loadFrameImage(0)
  IF img0 loaded:
    drawFrameToCanvas(0)

  // Defer remaining 29 WebP frames until browser idle time in small batches
  SCHEDULE_ON_IDLE (timeout = 3000ms):
    FOR batchStart = 1 TO TOTAL_FRAMES - 1 STEP 4:
      await Promise.all(loadFrameImage(j) FOR j IN batchStart .. min(batchStart + 3, 29))
      YIELD 50ms to prevent main-thread long tasks

FUNCTION getNearestAvailableImage(targetIndex):
  IF imageCache.has(targetIndex): RETURN imageCache.get(targetIndex)
  // Scan outward symmetrically so fast scrubbing never flashes an empty canvas
  FOR offset = 1 TO TOTAL_FRAMES - 1:
    IF targetIndex - offset >= 0 AND imageCache.has(targetIndex - offset):
      RETURN imageCache.get(targetIndex - offset)
    IF targetIndex + offset < TOTAL_FRAMES AND imageCache.has(targetIndex + offset):
      RETURN imageCache.get(targetIndex + offset)
  RETURN imageCache.get(0) OR null

ON SCROLL (passive, throttled via requestAnimationFrame):
  IF isDragging OR prefersReducedMotion: RETURN
  pinDistance = max(300, (heroHeight - viewportHeight) * 0.88)
  progress = CLAMP((scrollY - heroTop) / pinDistance, 0.0, 1.0)
  targetIndex = min(TOTAL_FRAMES - 1, floor(progress * TOTAL_FRAMES))

  IF targetIndex != currentFrame:
    currentFrame = targetIndex
    SCHEDULE_RAF -> drawNearestFrame(targetIndex)

ON POINTER_DOWN / POINTER_MOVE:
  // 12px horizontal drag equals 1 turntable frame
  frameDelta = round((pointerX - dragStartX) / 12)
  targetIndex = CLAMP(dragStartIndex + frameDelta, 0, TOTAL_FRAMES - 1)
  IF targetIndex != currentFrame:
    currentFrame = targetIndex
    SCHEDULE_RAF -> drawNearestFrame(targetIndex)
```

---

## 2. 2-Pass Chamfer 3-4 Distance Transform & Halo Defringing (`ViceCitySignature.tsx`)

```text
CONST WIDTH = 640, HEIGHT = 360
STATE miniCanvasCache = Map<frameIndex, OffscreenCanvas>

FUNCTION getCutoutMiniCanvas(frameIndex):
  IF miniCanvasCache.has(frameIndex): RETURN miniCanvasCache.get(frameIndex)
  img = miniImageCache.get(frameIndex) OR getNearestMiniImage(frameIndex)
  IF img unavailable: RETURN null

  Draw img onto offscreen 640x360 canvas and extract RGBA pixel buffer
  Allocate bgMask[WIDTH * HEIGHT] = 0
  Allocate dist[WIDTH * HEIGHT] = 999.0

  // Step 1: Scan inward from left, right, and top edges to isolate bright studio background
  FOR each row y:
    Scan lx from 0 -> WIDTH - 1 while (avgRGB > 195 AND saturation < 18):
      bgMask[y, lx] = 1
    Scan rx from WIDTH - 1 -> lx while (avgRGB > 195 AND saturation < 18):
      bgMask[y, rx] = 1
  FOR each column x:
    Scan ty from 0 -> HEIGHT - 1 while (avgRGB > 195 AND saturation < 18):
      bgMask[ty, x] = 1

  // Step 2: 2-Pass Chamfer (1.0 orthogonal, 1.414 diagonal) Euclidean approximation
  // Forward pass (top-left -> bottom-right)
  FOR y = 0 TO HEIGHT - 1, x = 0 TO WIDTH - 1:
    IF bgMask[y, x] == 1: dist[y, x] = 0.0
    ELSE: dist[y, x] = min(dist[y, x], top+1, left+1, topLeft+1.414, topRight+1.414)

  // Backward pass (bottom-right -> top-left)
  FOR y = HEIGHT - 1 DOWNTO 0, x = WIDTH - 1 DOWNTO 0:
    dist[y, x] = min(dist[y, x], bottom+1, right+1, bottomLeft+1.414, bottomRight+1.414)

  // Step 3: Sub-pixel alpha feathering and dark-theme perimeter defringing
  FOR each pixel i:
    d = dist[i]
    IF d == 0.0:
      alpha = 0
    ELSE IF d < 2.5:
      alpha = round(min(1.0, d / 2.0) * 255)
      IF saturation < 16 AND avgRGB > 170:
        haloFactor = min(1.0, (avgRGB - 170) / 70) * ((2.5 - d) / 2.5)
        darken = 1.0 - haloFactor * 0.75
        Multiply R, G, B by darken to eliminate bright edge bleed

  Write updated RGBA buffer back to offscreen canvas, cache in miniCanvasCache, RETURN
```

---

## 3. Procedural Web Audio Master Signal Chain & Lifecycle (`src/utils/audio.ts`)

```text
CLASS SoundSystem:
  CONSTRUCTOR:
    Read PREF_KEY from localStorage ('muted' -> muted=true, else enabled at vol=0.7)
    IF not muted: attach one-time capture listeners (click, keydown, touchstart, pointerdown)
    Listen to document 'visibilitychange'

  FUNCTION initContext():
    IF ctx == null:
      ctx = new AudioContext()
      compressor = DynamicsCompressor(threshold=-6dB, knee=10, ratio=8, attack=3ms, release=250ms)
      masterFilter = BiquadFilter(type='lowpass', freq=15500Hz, Q=0.7)
      masterGain = Gain(value = isMuted ? 0 : volume)
      Connect: masterGain -> masterFilter -> compressor -> ctx.destination
    IF ctx.state == 'suspended': ctx.resume()

  ON VISIBILITY_CHANGE:
    IF document.hidden AND ctx.state == 'running':
      masterGain.gain.setTargetAtTime(0, now, 0.08)
      AFTER 120ms: IF still hidden -> ctx.suspend()
    ELSE IF visible AND NOT isMuted:
      ctx.resume() -> fade masterGain back to volume over 0.2s

  FUNCTION playCue(soundKey, cooldownMs = 80, synthCallback):
    IF isMuted OR (nowMs - lastSoundTimes[soundKey] < cooldownMs): RETURN
    lastSoundTimes[soundKey] = nowMs
    master = getMaster()
    IF master == null: RETURN
    synthCallback(ctx, master, ctx.currentTime)
```

---

## 4. Dual-SVG Bezier Highway Rider & Lean Angle Calculation (`CareerMap.tsx`)

```text
CONST MILESTONE_RATIOS = { "01": 0.0, "02": 0.28, "03": 0.55, "04": 0.84, "05": 1.0 }

FUNCTION updateRiderOnPath(svgPathElement, progress, maxLeanDeg):
  totalLen = svgPathElement.getTotalLength()
  currentDist = CLAMP(progress * totalLen, 0, totalLen)
  pt = svgPathElement.getPointAtLength(currentDist)
  nextPt = svgPathElement.getPointAtLength(min(totalLen, currentDist + 5))

  dx = nextPt.x - pt.x
  dy = nextPt.y - pt.y
  headingLeft = (dx < 0)
  rawAngleDeg = atan2(dy, dx) * (180 / PI)

  leanAngle = normalizeAngle180(headingLeft ? rawAngleDeg - 180 : rawAngleDeg)
  clampedLean = CLAMP(leanAngle * 0.35, -maxLeanDeg, maxLeanDeg)
  RETURN { x: pt.x, y: pt.y, angle: clampedLean, headingLeft }

ON SCROLL (when NOT auto-animating from checkpoint click):
  rawT = (viewportHeight * 0.7 - sectionTop) / (sectionHeight + viewportHeight * 0.4)
  clampedT = CLAMP(rawT, 0.0, 1.0)
  IF rawT IN [-0.1, 1.1]:
    Update desktop (maxLean=12) and mobile (maxLean=15) rider coordinates at clampedT
    Select checkpoint ID whose MILESTONE_RATIOS[id] has minimum |ratio - clampedT|

ON CHECKPOINT CLICK (targetLevel):
  IF prefersReducedMotion: jump immediately to MILESTONE_RATIOS[targetLevel]
  ELSE:
    Set isAutoScrolling = true
    Interpolate progress from currentProgress -> targetRatio over 650ms using easeInOutCubic
    Set isAutoScrolling = false on completion
```

---

## 5. Ref-Driven 8.2s Intro Timeline & Tire Smoke Particle Physics (`IntroSequence.tsx`)

```text
ON MOUNT:
  IF prefersReducedMotion OR sessionStorage.getItem('yesh_intro_seen') == 'true':
    onComplete(); RETURN

  Launch hard fallback timer at 8800ms -> handleFinish()
  Start 60fps tick loop (TOTAL_DURATION = 8200ms):
    pct = min(100, round((elapsed / 8200) * 100))
    // Update progress bar directly on DOM refs to avoid React re-render per frame
    progressBarRef.style.width = pct + '%'
    progressTextRef.textContent = pct + '%'

    Update phase state at 1600ms (Phase 1), 4500ms (Phase 2), 6000ms (Phase 3)
    Trigger one-shot audio cues at 50ms, 600ms, 1600ms, 3000ms, 4500ms, 6000ms, and 100%
    IF elapsed >= 8200ms: handleFinish()

SMOKE CANVAS LOOP (MAX_PARTICLES = 75):
  Emitter origins: 45% left rear wheel, 45% right rear wheel (higher red-glow chance), 10% center exhaust
  Each frame:
    Update x += vx, y += vy, apply drag vx *= 0.985, slight updraft vy -= 0.006
    Ease radius toward maxRadius; fade alpha in over first 20% of life, fade out over remaining 80%
    Draw radial gradient puff (amber/red taillight ember vs cool grey tire smoke) with screen blend mode
```

---

## 6. Adaptive Multi-Depth Particle Field (`LiveCinematicEnvironment.tsx`)

```text
ON INIT:
  PARTICLE_COUNT = isMobile ? 22 : (isTablet OR hardwareConcurrency <= 4) ? 38 : 65
  Spawn particles across 3 optical depth tiers:
    - 45% Far  (radius 0.8..1.6px, slow drift, subtle mouse*6  & scroll*0.03 parallax)
    - 40% Mid  (radius 1.4..2.8px, organic dust, mouse*14 & scroll*0.08 parallax)
    - 15% Near (radius 4.5..9.0px, radial bokeh glow, mouse*24 & scroll*0.16 parallax)

ON RENDER FRAME:
  IF document.hidden: cancelAnimationFrame and stop CPU/GPU work until visible
  IF prefersReducedMotion: draw static particles once and exit RAF loop
  Normalize delta time speedFactor = min(32, dt) / 16.66
  Smoothly lerp mouse and scroll parallax targets (factor 0.04 / 0.05)
  Update sinusoidal sway + alpha breathing, wrap off-screen particles seamlessly, and draw
```

---

## 7. Contact Validation & Safe Outbound Link Relay (`ContactMission.tsx` & `MissionSystem.tsx`)

```text
FUNCTION handleSendEnquiry(formData):
  Trim name, email, message
  Validate non-empty name, email matching /^[^\s@]+@[^\s@]+\.[^\s@]+$/, non-empty message
  IF any field invalid:
    soundManager.playFormError()
    Display inline field errors and abort

  digitsOnlyPhone = WHATSAPP_NUMBER.replace(/[^0-9]/g, '')
  IF digitsOnlyPhone is empty:
    Set status = 'error' and abort

  encoded = encodeURIComponent(formattedEnquiryBlock)
  whatsappUrl = "https://wa.me/" + digitsOnlyPhone + "?text=" + encoded
  soundManager.playFormSuccess()

  win = window.open(whatsappUrl, '_blank', 'noopener,noreferrer')
  IF popup blocked (win is null or closed):
    Redirect current window safely to whatsappUrl
  Set status = 'opened' and render manual retry link + reset button

PROJECT DOSSIER LINKS (MissionSystem.tsx):
  All liveUrl, repoUrl, and preview card anchors render with:
    target="_blank" AND rel="noopener noreferrer"
  Conditional repo CTA renders ONLY when selectedMission.repoUrl is defined
```
