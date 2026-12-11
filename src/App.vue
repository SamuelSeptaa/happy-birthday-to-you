<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'

// Target waktu buka: 19 Desember 2026, pukul 00:00 WIB (UTC+07:00)
const UNLOCK_AT = '2026-12-11T00:00:00+07:00'
const unlockTimestamp = Date.parse(UNLOCK_AT)
const nowMs = ref(Date.now())
let countdownInterval = null

const isUnlocked = computed(() => nowMs.value >= unlockTimestamp)

// Musik instrumen ulang tahun (Web Audio API kotak musik lembut)
const isSoundEnabled = ref(true)
const isMusicPlaying = ref(false)
let audioCtx = null
let masterGain = null
let melodyTimer = null
let melodyStepIndex = 0

// Melodi "Happy Birthday" dalam tangga nada F mayor [frekuensi Hz, durasi ms]
const birthdayMelody = [
  [261.63, 300], [261.63, 180], [293.66, 460], [261.63, 460], [349.23, 460], [329.63, 820],
  [261.63, 300], [261.63, 180], [293.66, 460], [261.63, 460], [392.0, 460], [349.23, 820],
  [261.63, 300], [261.63, 180], [523.25, 460], [440.0, 460], [349.23, 440], [329.63, 440], [293.66, 760],
  [466.16, 300], [466.16, 180], [440.0, 460], [349.23, 460], [392.0, 460], [349.23, 920],
  [0, 700],
]

const countdownUnits = computed(() => {
  const remaining = Math.max(0, unlockTimestamp - nowMs.value)
  const totalSeconds = Math.floor(remaining / 1000)
  const days = Math.floor(totalSeconds / 86400)
  const hours = Math.floor((totalSeconds % 86400) / 3600)
  const minutes = Math.floor((totalSeconds % 3600) / 60)
  const seconds = totalSeconds % 60
  const pad = (n) => String(n).padStart(2, '0')
  return [
    { label: 'Hari', value: pad(days) },
    { label: 'Jam', value: pad(hours) },
    { label: 'Menit', value: pad(minutes) },
    { label: 'Detik', value: pad(seconds) },
  ]
})

// 'calendar' | 'envelope' | 'letter'
const stage = ref('calendar')
// 'closed' | 'flap-open' | 'peeking' | 'pulling'
const envelopeState = ref('closed')
// 0: Surat | 1: Tiga Hal yang Kusuka | 2: Keepsakes & Memories | 3: Tiup Lilin & Penutup
const letterStep = ref(0)

const wishMade = ref(false)
const revealedNotes = ref([0])
const activeMemory = ref(null)
const selectedHint = ref('')

// Status lilin ulang tahun (26 lilin kecil + tombol tahan untuk meniup)
const totalCandles = 26
const blowOrder = [
  12, 5, 19, 2, 23, 8, 15, 0, 25, 10, 17, 4, 21,
  14, 7, 24, 1, 18, 11, 22, 6, 16, 3, 20, 9, 13,
]
const blowProgress = ref(0)
const isHoldingBlow = ref(false)
const holdHint = ref('')
const showConfetti = ref(false)
const confettiRunId = ref(0)
let blowFrameId = null
let lastBlowTime = 0

const confettiColors = [
  '#facc15',
  '#f59e0b',
  '#fb7185',
  '#fde047',
  '#fb923c',
  '#a78bfa',
  '#34d399',
]

const confettiRainPieces = Array.from({ length: 40 }, (_, i) => {
  const left = ((i * 29 + 7) % 96) + 2
  const drift = ((i % 2 === 0 ? 1 : -1) * (16 + ((i * 13) % 42)))
  const spin = (i % 2 === 0 ? 1 : -1) * (360 + ((i * 47) % 360))
  const isRibbon = i % 3 !== 0
  return {
    id: `rain-${i}`,
    color: confettiColors[i % confettiColors.length],
    style: {
      left: `${left}%`,
      width: isRibbon ? '8px' : '9px',
      height: isRibbon ? '14px' : '9px',
      borderRadius: isRibbon ? '2px' : '9999px',
      '--drift-x': `${drift}px`,
      '--spin-end': `${spin}deg`,
      '--fall-duration': `${2.6 + (i % 6) * 0.3}s`,
      '--fall-delay': `${(i % 8) * 0.09}s`,
    },
  }
})

const confettiBurstPieces = Array.from({ length: 18 }, (_, i) => {
  const angle = (i / 18) * Math.PI * 2
  const distance = 90 + (i % 3) * 45
  const x = Math.round(Math.cos(angle) * distance)
  const y = Math.round(Math.sin(angle) * distance - 50)
  return {
    id: `burst-${i}`,
    color: confettiColors[i % confettiColors.length],
    style: {
      width: i % 2 === 0 ? '9px' : '7px',
      height: i % 2 === 0 ? '9px' : '13px',
      borderRadius: i % 2 === 0 ? '9999px' : '2px',
      '--burst-x': `${x}px`,
      '--burst-y': `${y}px`,
      '--burst-duration': `${1.15 + (i % 3) * 0.2}s`,
    },
  }
})

// Status animasi menulis surat huruf demi huruf
const typedChars = ref(0)
const isWriting = ref(false)
let typingTimer = null

// Status geser / tarik untuk mengeluarkan surat dari amplop
const isDragging = ref(false)
const dragOffsetY = ref(0)
let dragStartY = 0
let dragStartTime = 0
let activeTimers = []

const currentYear = new Date().getFullYear()
const specialDay = 19
const weekdays = ['Min', 'Sen', 'Sel', 'Rab', 'Kam', 'Jum', 'Sab']

const sectionMeta = [
  { label: 'Surat Untukmu', icon: '💌' },
  { label: 'Tentang Kamu', icon: '🌼' },
  { label: 'Keepsakes & Memories', icon: '📸' },
  { label: 'Doa & Lilin', icon: '🕯️' },
]

// Desember adalah indeks bulan 11 (berbasis 0)
const leadingEmptyDays = computed(() => new Date(currentYear, 11, 1).getDay())
const decemberDays = Array.from({ length: 31 }, (_, i) => i + 1)

const letter = {
  eyebrow: 'Tandai Tanggalnya · 19 Desember',
  recipientTitle: 'Untuk My Apple',
  salutation: 'My Cute Apple,',
  dateLabel: '19 Desember · Selamat Ulang Tahun',
  paragraphs: [
    'Happy birthday to the flower that bloom in my garden 🌻',
    'Terima kasih sudah membuat setiap hari biasa terasa lebih hangat, lembut, dan jauh lebih indah hanya dengan kamu hadir di dalamnya.',
    'Dari momen-momen yang kita lewati bersama sampai cara senyummu menghangatkanku. Bersama di sampingmu membuatku mengerti betapa sederhananya rasa bahagia itu.',
    'Di hari ulang tahunmu ini, aku berharap dunia membalasmu dengan kebaikan, kehangatan, dan kebahagiaan. Semoga babak baru ini membawamu hari-harimu dengan tenang, mimpi-mimpi yang terwujud, dan tawa yang tak ada habisnya.',
    'Thank you for being my favorite person and the apple of my eyes. Wherever time may take us, I will always support you and love you with all my heart.',
  ],
  notes: [
    {
      title: 'Cuteness Overload 💖',
      detail: 'Tingkah lakumu bersamaku membuat aku gemes, bikin aku jadi mau sun sun gemes',
    },
    {
      title: 'Energy ⚡',
      detail: 'Kamu pancarkan energy yang aku butuhkan setiap kali aku lihat kamu',
    },
    {
      title: 'Perhatianmu 🍎',
      detail: 'Begitu lembut, penuh perhatian.',
    },
  ],
  memories: [
    {
      image: './images/lapangan-banteng-fountain-night-show.jpg',
      title: 'Lapangan Banteng - Our First Encounter',
      description: 'Momen pertama kita interaksi berdua, saling bercerita, bercanda-canda tawa.',
    },
    {
      image: './images/perpustakaan-jakarta.jpg',
      title: 'Perpustakaan Jakarta - An Evening to Remember',
      description: 'Satu malam yang sangat memorable bagiku. Kita bergenggam tangan untuk pertama kalinya.',
    },
    {
      image: './images/a-day-with-you.jpeg',
      title: '18 Oktober 2026 - A Day With You',
      description: 'Seharian penuh bersamamu, memulai semuanya dengan ibadah bersama. A day to remember.',
    },
  ],
  wishMessage: 'Semoga setiap doa diam-diam di hatimu memberikan jalannya kepadamu. Selamat ulang tahun, apple ayu aku.',
  closing: 'Your greatest support,',
  signature: 'Samuel',
}

const isFlapOpen = computed(() => envelopeState.value !== 'closed')

const paperStyle = computed(() => {
  if (envelopeState.value === 'closed' || envelopeState.value === 'flap-open') {
    return {
      transform: 'translateY(18px)',
      opacity: '0',
      pointerEvents: 'none',
    }
  }
  if (envelopeState.value === 'pulling') {
    return {
      transform: 'translateY(-240px) scale(1.03)',
      opacity: '0',
      pointerEvents: 'none',
    }
  }
  const basePeekY = -104
  return {
    transform: `translateY(${basePeekY + dragOffsetY.value}px)`,
    opacity: '1',
  }
})

const swipeProgress = computed(() => {
  const progress = Math.min(1, Math.max(0, -dragOffsetY.value / 70))
  return Math.round(progress * 100)
})

const letterProgressWidth = computed(() => `${((letterStep.value + 1) / sectionMeta.length) * 100}%`)

const letterSegments = computed(() => [
  Array.from(letter.salutation),
  ...letter.paragraphs.map((p) => Array.from(p)),
  Array.from(letter.closing),
  Array.from(`${letter.signature} 💛`),
])

const totalLetterChars = computed(() =>
  letterSegments.value.reduce((sum, seg) => sum + seg.length, 0),
)

const segmentViews = computed(() => {
  let remaining = typedChars.value
  let activeAssigned = false

  return letterSegments.value.map((chars) => {
    const shownCount = Math.min(chars.length, Math.max(0, remaining))
    remaining -= chars.length
    const isComplete = shownCount >= chars.length
    const isActive = isWriting.value && !isComplete && !activeAssigned
    if (!isComplete && !activeAssigned) {
      activeAssigned = true
    }

    return {
      confirmed: shownCount > 1 ? chars.slice(0, shownCount - 1).join('') : '',
      latest: shownCount > 0 ? chars[shownCount - 1] : '',
      latestKey: shownCount,
      isStarted: shownCount > 0,
      isActive,
    }
  })
})

const isLetterComplete = computed(() => typedChars.value >= totalLetterChars.value)

const blownCandlesCount = computed(() =>
  wishMade.value ? totalCandles : Math.floor(blowProgress.value * totalCandles),
)

const extinguishedSet = computed(() => {
  const count = blownCandlesCount.value
  return new Set(blowOrder.slice(0, count))
})

const candleRows = computed(() => {
  const colors = ['bg-rose-400', 'bg-amber-400', 'bg-yellow-300', 'bg-pink-300']
  const buildRow = (startIndex, count) =>
    Array.from({ length: count }, (_, idx) => {
      const id = startIndex + idx
      return {
        id,
        colorClass: colors[id % colors.length],
        delay: `${((id * 17) % 10) * 0.12}s`,
        isOut: extinguishedSet.value.has(id),
      }
    })
  return {
    back: buildRow(0, 13),
    front: buildRow(13, 13),
  }
})

function stopTyping() {
  if (typingTimer) {
    clearTimeout(typingTimer)
    typingTimer = null
  }
  isWriting.value = false
}

function getCharDelay(prevCount) {
  let offset = prevCount
  for (const chars of letterSegments.value) {
    if (offset < chars.length) {
      const ch = chars[offset]
      const isEndOfSegment = offset === chars.length - 1
      if (isEndOfSegment) return 240
      if (ch === '.' || ch === '!' || ch === '?') return 180
      if (ch === ',') return 90
      if (ch === ' ') return 18
      return 26
    }
    offset -= chars.length
  }
  return 26
}

function scheduleNextChar() {
  if (!isWriting.value) return
  if (typedChars.value >= totalLetterChars.value) {
    isWriting.value = false
    typingTimer = null
    return
  }

  const delay = getCharDelay(typedChars.value)
  typingTimer = setTimeout(() => {
    typedChars.value += 1
    scheduleNextChar()
  }, delay)
}

function startHandwriting() {
  stopTyping()
  typedChars.value = 0
  isWriting.value = true
  typingTimer = setTimeout(() => {
    scheduleNextChar()
  }, 240)
}

function skipHandwriting() {
  stopTyping()
  typedChars.value = totalLetterChars.value
}

function clearTimers() {
  activeTimers.forEach((id) => clearTimeout(id))
  activeTimers = []
  stopTyping()
  stopBlowLoop()
}

function playBellNote(freq, durationMs) {
  if (!audioCtx || !masterGain || freq <= 0) return
  const now = audioCtx.currentTime
  const releaseSec = Math.max(0.55, (durationMs / 1000) * 1.45)

  const oscMain = audioCtx.createOscillator()
  const oscHarmonic = audioCtx.createOscillator()
  const noteGain = audioCtx.createGain()

  oscMain.type = 'sine'
  oscMain.frequency.setValueAtTime(freq, now)

  oscHarmonic.type = 'triangle'
  oscHarmonic.frequency.setValueAtTime(freq * 2, now)

  const harmonicGain = audioCtx.createGain()
  harmonicGain.gain.setValueAtTime(0.18, now)

  noteGain.gain.setValueAtTime(0.0001, now)
  noteGain.gain.linearRampToValueAtTime(0.15, now + 0.02)
  noteGain.gain.exponentialRampToValueAtTime(0.0001, now + releaseSec)

  oscMain.connect(noteGain)
  oscHarmonic.connect(harmonicGain)
  harmonicGain.connect(noteGain)
  noteGain.connect(masterGain)

  oscMain.start(now)
  oscHarmonic.start(now)
  oscMain.stop(now + releaseSec + 0.05)
  oscHarmonic.stop(now + releaseSec + 0.05)
}

function scheduleNextMelodyNote() {
  if (!isSoundEnabled.value || !audioCtx || audioCtx.state !== 'running') {
    melodyTimer = null
    isMusicPlaying.value = false
    return
  }

  const [freq, durationMs] = birthdayMelody[melodyStepIndex]
  playBellNote(freq, durationMs)
  melodyStepIndex = (melodyStepIndex + 1) % birthdayMelody.length

  melodyTimer = setTimeout(() => {
    scheduleNextMelodyNote()
  }, durationMs)
}

async function startBirthdayMusic() {
  if (!isSoundEnabled.value) return
  const AudioContextClass = window.AudioContext || window.webkitAudioContext
  if (!AudioContextClass) return

  if (!audioCtx) {
    audioCtx = new AudioContextClass()
    masterGain = audioCtx.createGain()
    masterGain.gain.setValueAtTime(0.85, audioCtx.currentTime)
    masterGain.connect(audioCtx.destination)
  }

  if (audioCtx.state === 'suspended') {
    await audioCtx.resume()
  }

  if (!isSoundEnabled.value) return

  if (masterGain) {
    masterGain.gain.setValueAtTime(0.85, audioCtx.currentTime)
  }

  isMusicPlaying.value = true
  if (!melodyTimer) {
    scheduleNextMelodyNote()
  }
}

function stopBirthdayMusic() {
  if (melodyTimer) {
    clearTimeout(melodyTimer)
    melodyTimer = null
  }
  isMusicPlaying.value = false
  if (audioCtx && audioCtx.state === 'running') {
    audioCtx.suspend?.()
  }
}

function toggleSound() {
  isSoundEnabled.value = !isSoundEnabled.value
  if (isSoundEnabled.value) {
    startBirthdayMusic()
  } else {
    stopBirthdayMusic()
  }
}

function handleFirstInteraction() {
  if (isSoundEnabled.value && !isMusicPlaying.value) {
    startBirthdayMusic()
  }
}

onMounted(() => {
  window.addEventListener('pointerdown', handleFirstInteraction, { once: true })
  window.addEventListener('keydown', handleFirstInteraction, { once: true })

  if (!isUnlocked.value) {
    countdownInterval = setInterval(() => {
      nowMs.value = Date.now()
      if (nowMs.value >= unlockTimestamp && countdownInterval) {
        clearInterval(countdownInterval)
        countdownInterval = null
      }
    }, 1000)
  }
})

onBeforeUnmount(() => {
  window.removeEventListener('pointerdown', handleFirstInteraction)
  window.removeEventListener('keydown', handleFirstInteraction)
  clearTimers()
  stopBirthdayMusic()
  if (audioCtx) {
    audioCtx.close?.()
    audioCtx = null
    masterGain = null
  }
  if (countdownInterval) {
    clearInterval(countdownInterval)
    countdownInterval = null
  }
})

function scrollToTop() {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

function handleDayClick(day) {
  if (!isUnlocked.value) return
  if (day === specialDay) {
    selectedHint.value = ''
    openEnvelope()
    return
  }
  selectedHint.value = `Tanggal ${day} Desember juga manis, tapi 19 Desember adalah hari spesialnya 💛`
}

function openEnvelope() {
  if (!isUnlocked.value) return
  clearTimers()
  selectedHint.value = ''
  showConfetti.value = false
  dragOffsetY.value = 0
  isDragging.value = false
  envelopeState.value = 'closed'
  stage.value = 'envelope'
  scrollToTop()
}

function breakWaxSeal() {
  if (envelopeState.value !== 'closed') return
  clearTimers()
  envelopeState.value = 'flap-open'

  activeTimers.push(
    setTimeout(() => {
      envelopeState.value = 'peeking'
    }, 460),
  )
}

function completePullOut() {
  if (envelopeState.value !== 'peeking') return
  clearTimers()
  isDragging.value = false
  dragOffsetY.value = 0
  envelopeState.value = 'pulling'

  activeTimers.push(
    setTimeout(() => {
      letterStep.value = 0
      stage.value = 'letter'
      scrollToTop()
      startHandwriting()
    }, 360),
  )
}

function backToCalendar() {
  clearTimers()
  stage.value = 'calendar'
  envelopeState.value = 'closed'
  letterStep.value = 0
  typedChars.value = 0
  wishMade.value = false
  showConfetti.value = false
  blowProgress.value = 0
  isHoldingBlow.value = false
  holdHint.value = ''
  activeMemory.value = null
  dragOffsetY.value = 0
  isDragging.value = false
  selectedHint.value = ''
  scrollToTop()
}

function goToStep(step) {
  if (step < 0 || step >= sectionMeta.length) return
  if (step !== 0 && isWriting.value) {
    skipHandwriting()
  }
  letterStep.value = step
  scrollToTop()
}

function prevLetterSection() {
  if (letterStep.value > 0) {
    letterStep.value -= 1
    scrollToTop()
  }
}

function nextLetterSection() {
  if (letterStep.value < sectionMeta.length - 1) {
    if (letterStep.value === 0 && isWriting.value) {
      skipHandwriting()
    }
    letterStep.value += 1
    scrollToTop()
  }
}

function onPaperPointerDown(event) {
  if (envelopeState.value !== 'peeking') return
  isDragging.value = true
  dragStartY = event.clientY
  dragStartTime = performance.now()
  event.currentTarget?.setPointerCapture?.(event.pointerId)
}

function onPaperPointerMove(event) {
  if (!isDragging.value || envelopeState.value !== 'peeking') return
  const deltaY = event.clientY - dragStartY
  dragOffsetY.value = Math.max(-160, Math.min(14, deltaY))
}

function onPaperPointerUp(event) {
  if (!isDragging.value) return
  isDragging.value = false
  if (event.currentTarget?.hasPointerCapture?.(event.pointerId)) {
    event.currentTarget.releasePointerCapture(event.pointerId)
  }

  const elapsed = Math.max(1, performance.now() - dragStartTime)
  const velocityY = dragOffsetY.value / elapsed

  if (dragOffsetY.value <= -58 || (dragOffsetY.value <= -24 && velocityY < -0.35)) {
    completePullOut()
  } else {
    dragOffsetY.value = 0
  }
}

function toggleNote(index) {
  if (revealedNotes.value.includes(index)) {
    revealedNotes.value = revealedNotes.value.filter((i) => i !== index)
  } else {
    revealedNotes.value = [...revealedNotes.value, index]
  }
}

function selectMemory(index) {
  activeMemory.value = activeMemory.value === index ? null : index
}

function stopBlowLoop() {
  if (blowFrameId) {
    cancelAnimationFrame(blowFrameId)
    blowFrameId = null
  }
  isHoldingBlow.value = false
}

function triggerConfetti() {
  confettiRunId.value += 1
  showConfetti.value = true
  activeTimers.push(
    setTimeout(() => {
      showConfetti.value = false
    }, 4800),
  )
}

function stepBlowLoop(now) {
  const dt = Math.min(80, Math.max(0, now - lastBlowTime))
  lastBlowTime = now

  if (wishMade.value) {
    stopBlowLoop()
    return
  }

  if (isHoldingBlow.value) {
    // Tahan ~2.7 detik untuk memadamkan semua 26 lilin
    blowProgress.value = Math.min(1, blowProgress.value + dt / 2700)
    if (blowProgress.value >= 1) {
      blowProgress.value = 1
      wishMade.value = true
      holdHint.value = ''
      stopBlowLoop()
      triggerConfetti()
      return
    }
    blowFrameId = requestAnimationFrame(stepBlowLoop)
  } else {
    // Jika dilepas sebelum semua mati, nyala lilin perlahan kembali
    blowProgress.value = Math.max(0, blowProgress.value - dt / 550)
    if (blowProgress.value <= 0) {
      blowProgress.value = 0
      blowFrameId = null
      return
    }
    blowFrameId = requestAnimationFrame(stepBlowLoop)
  }
}

function startHoldBlow(event) {
  if (wishMade.value) return
  event.currentTarget?.setPointerCapture?.(event.pointerId)
  holdHint.value = ''
  isHoldingBlow.value = true
  lastBlowTime = performance.now()
  if (!blowFrameId) {
    blowFrameId = requestAnimationFrame(stepBlowLoop)
  }
}

function stopHoldBlow(event) {
  if (!isHoldingBlow.value) return
  isHoldingBlow.value = false
  if (event?.currentTarget?.hasPointerCapture?.(event.pointerId)) {
    event.currentTarget.releasePointerCapture(event.pointerId)
  }
  if (!wishMade.value && blowProgress.value > 0 && blowProgress.value < 1) {
    holdHint.value = 'Tahan terus tombolnya sampai semua 26 lilin padam ya 🌬️'
    lastBlowTime = performance.now()
    if (!blowFrameId) {
      blowFrameId = requestAnimationFrame(stepBlowLoop)
    }
  }
}
</script>

<template>
  <div
    class="relative min-h-dvh overflow-x-hidden bg-gradient-to-br from-[#fffdf0] via-[#fef5c7] to-[#fff0b3] px-4 pt-[max(1.5rem,env(safe-area-inset-top))] pb-[max(1.75rem,env(safe-area-inset-bottom))] sm:px-6 sm:py-12"
  >
    <!-- Tombol Toggle Suara / Musik Instrumen -->
    <button
      type="button"
      @click="toggleSound"
      :aria-pressed="isSoundEnabled"
      :aria-label="isSoundEnabled ? 'Nonaktifkan suara musik' : 'Aktifkan suara musik'"
      class="fixed top-[max(0.85rem,env(safe-area-inset-top))] right-4 z-40 inline-flex min-h-10 cursor-pointer items-center gap-1.5 rounded-full border border-amber-300/90 bg-[#fffef7]/90 px-3.5 py-1.5 text-xs font-bold text-[#473109] shadow-sm backdrop-blur-md transition duration-150 hover:bg-yellow-50 active:scale-95 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-amber-500"
    >
      <span
        :class="[
          'text-sm',
          isSoundEnabled && isMusicPlaying ? 'animate-pulse' : '',
        ]"
        aria-hidden="true"
      >
        {{ isSoundEnabled ? '🎵' : '🔇' }}
      </span>
    </button>
    <!-- Cahaya latar lembut -->
    <!-- Animasi Confetti Saat Semua Lilin Padam -->
    <div
      v-if="showConfetti"
      :key="`confetti-${confettiRunId}`"
      aria-hidden="true"
      class="pointer-events-none fixed inset-0 z-50 overflow-hidden"
    >
      <!-- Ledakan confetti dari tengah -->
      <span
        v-for="piece in confettiBurstPieces"
        :key="piece.id"
        class="confetti-burst absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2"
        :style="{ ...piece.style, backgroundColor: piece.color }"
      />

      <!-- Hujan confetti dari atas -->
      <span
        v-for="piece in confettiRainPieces"
        :key="piece.id"
        class="confetti-fall absolute -top-6"
        :style="{ ...piece.style, backgroundColor: piece.color }"
      />
    </div>
    <div
      aria-hidden="true"
      class="pointer-events-none fixed -top-24 -left-24 h-72 w-72 rounded-full bg-yellow-300/45 blur-3xl sm:h-96 sm:w-96"
    />
    <div
      aria-hidden="true"
      class="pointer-events-none fixed -right-24 -bottom-24 h-80 w-80 rounded-full bg-amber-300/40 blur-3xl sm:h-96 sm:w-96"
    />
    <div
      aria-hidden="true"
      class="pointer-events-none fixed top-1/3 left-1/2 h-64 w-64 -translate-x-1/2 rounded-full bg-yellow-100/70 blur-3xl"
    />

    <!-- Dekorasi mengambang -->
    <div aria-hidden="true" class="pointer-events-none fixed inset-0 overflow-hidden">
      <span class="animate-float-slow absolute top-7 left-5 text-xl opacity-80 sm:top-12 sm:left-12 sm:text-2xl">🌻</span>
      <span class="animate-twinkle absolute top-14 right-6 text-lg text-amber-500 sm:top-16 sm:right-14 sm:text-2xl">✦</span>
      <span class="animate-sway absolute top-28 right-5 text-base opacity-75 sm:top-32 sm:right-20 sm:text-xl" style="animation-delay: 0.4s">🎈</span>
      <span class="animate-sway absolute bottom-10 left-5 text-lg opacity-80 sm:bottom-14 sm:left-16 sm:text-2xl">🌼</span>
      <span class="animate-twinkle absolute right-6 bottom-12 text-xl opacity-85 sm:right-16 sm:bottom-14 sm:text-2xl" style="animation-delay: 1s">✨</span>
      <span class="animate-float-slow absolute top-1/2 left-3 hidden text-lg opacity-75 sm:block" style="animation-delay: 1.5s">💛</span>
      <span class="animate-sway absolute top-1/3 right-4 hidden text-lg opacity-75 sm:block" style="animation-delay: 0.8s">⭐</span>
      <span class="animate-float-slow absolute bottom-28 left-10 hidden text-lg opacity-75 md:block" style="animation-delay: 2.1s">🎀</span>
      <span class="animate-twinkle absolute top-1/4 left-10 hidden text-base opacity-70 md:block" style="animation-delay: 1.2s">🌟</span>

      <!-- Titik konfeti lembut -->
      <span class="absolute top-24 left-1/4 h-2.5 w-2.5 rounded-full bg-yellow-400/60" />
      <span class="absolute top-1/4 right-1/4 h-2 w-2 rounded-full bg-amber-400/55" />
      <span class="absolute bottom-1/4 left-1/3 h-2 w-2 rounded-full bg-rose-300/65" />
      <span class="absolute right-1/3 bottom-20 h-3 w-3 rounded-full bg-yellow-300/70" />
      <span class="absolute top-2/3 right-12 h-2 w-2 rounded-full bg-amber-300/70" />
    </div>

    <main class="relative z-10 mx-auto flex min-h-[calc(100dvh-3.25rem)] w-full max-w-2xl flex-col items-center justify-center sm:min-h-[calc(100dvh-6rem)]">
      <Transition name="letter-fade" mode="out-in">
        <!-- TAHAP 0: Halaman Countdown Menuju 19 Desember 2026, 00:00 WIB -->
        <section
          v-if="!isUnlocked"
          key="countdown"
          class="paper-dots relative w-full max-w-md rounded-3xl border-2 border-amber-200/90 bg-[#fffef7]/95 px-5 pt-9 pb-7 text-center shadow-[0_24px_65px_-16px_rgba(180,120,10,0.24)] backdrop-blur-md sm:px-8 sm:pt-11 sm:pb-9"
        >
          <!-- Hiasan Selotip di Tengah Atas -->
          <div
            aria-hidden="true"
            class="absolute -top-3.5 left-1/2 flex h-7 w-32 -translate-x-1/2 -rotate-1 items-center justify-center rounded-sm border border-amber-300/60 bg-yellow-200/85 text-[10px] font-bold tracking-[0.2em] text-amber-800/85 shadow-xs backdrop-blur-xs"
          >
            ✦ 19 DES 2026 ✦
          </div>

          <span aria-hidden="true" class="animate-sway absolute top-4 left-4 text-base opacity-80 sm:top-5 sm:left-6">🌼</span>
          <span aria-hidden="true" class="animate-twinkle absolute top-4 right-4 text-base text-amber-500 sm:top-5 sm:right-6">✨</span>

          <!-- Ikon Kunci & Apel -->
          <div class="relative mx-auto mb-4 flex h-16 w-16 items-center justify-center rounded-2xl border-2 border-amber-300/80 bg-gradient-to-br from-yellow-100 to-amber-100 shadow-xs animate-float-slow">
            <span class="text-3xl" role="img" aria-label="Apel">🍎</span>
            <span
              aria-hidden="true"
              class="absolute -right-2 -bottom-2 flex h-7 w-7 items-center justify-center rounded-full border border-amber-200 bg-white text-xs shadow-xs"
            >
              🔒
            </span>
          </div>

          <p class="text-[11px] font-bold tracking-[0.2em] text-amber-700 uppercase">
            ✦ Menuju Hari Spesial ✦
          </p>
          <h1 class="mt-1.5 font-serif text-3xl font-bold text-[#473109] sm:text-4xl">
            Tunggu Sebentar Ya, My Apple 🌻
          </h1>
          <p class="mx-auto mt-2.5 max-w-sm text-xs leading-relaxed text-[#705320] sm:text-sm">
            Kalender dan kejutan ulang tahunmu baru dapat dibuka tepat pada
            <strong class="font-bold text-amber-800">19 Desember 2026, pukul 00:00 WIB</strong> 💛
          </p>

          <!-- Kotak Hitung Mundur -->
          <div class="mt-6 grid grid-cols-4 gap-2 sm:gap-3">
            <div
              v-for="unit in countdownUnits"
              :key="unit.label"
              class="flex flex-col items-center justify-center rounded-2xl border border-amber-200/90 bg-gradient-to-b from-white to-yellow-50/90 px-2 py-3 shadow-xs sm:py-4"
            >
              <span class="font-serif text-2xl font-bold tabular-nums text-[#473109] sm:text-3xl">
                {{ unit.value }}
              </span>
              <span class="mt-1 text-[10px] font-bold tracking-wider text-amber-700/80 uppercase">
                {{ unit.label }}
              </span>
            </div>
          </div>

          <!-- Info Otomatis Terbuka -->
          <div class="mt-6 flex items-center justify-center gap-2 rounded-2xl border border-dashed border-amber-300/80 bg-yellow-50/75 px-4 py-3 text-[11px] font-semibold text-amber-800/85">
            <span aria-hidden="true">⏳</span>
            <span>Halaman akan terbuka otomatis tepat saat waktu tiba ✨</span>
          </div>
        </section>

        <!-- TAHAP 1: Kalender Pembuka (19 Desember Ditandai Spesial) -->
        <section
          v-else-if="stage === 'calendar'"
          key="calendar"
          class="relative w-full max-w-md pt-3"
        >
          <!-- Hiasan Ring Spiral Kalender -->
          <div
            aria-hidden="true"
            class="relative z-20 mx-auto -mb-3 flex w-4/5 items-center justify-around px-4"
          >
            <span
              v-for="ring in 6"
              :key="ring"
              class="h-6 w-2.5 rounded-full border-2 border-amber-500/80 bg-gradient-to-b from-amber-100 to-yellow-300 shadow-xs"
            />
          </div>

          <div class="paper-dots overflow-hidden rounded-3xl border-2 border-amber-200/90 bg-[#fffef7]/95 shadow-[0_24px_65px_-16px_rgba(180,120,10,0.22)] backdrop-blur-md">
            <!-- Dekorasi Umbul-umbul Pesta -->
            <div aria-hidden="true" class="bg-gradient-to-r from-yellow-200/80 via-amber-100/90 to-yellow-200/80">
              <svg viewBox="0 0 360 30" class="h-6 w-full sm:h-7" preserveAspectRatio="none">
                <path d="M0,2 Q180,14 360,2" fill="none" stroke="#d97706" stroke-width="1.4" stroke-opacity="0.45" />
                <polygon points="18,4 42,5 30,24" fill="#facc15" />
                <polygon points="56,6 80,7 68,25" fill="#fbbf24" />
                <polygon points="94,7 118,8 106,26" fill="#fda4af" />
                <polygon points="132,8 156,9 144,27" fill="#fde047" />
                <polygon points="170,8 194,8 182,27" fill="#f59e0b" />
                <polygon points="208,8 232,7 220,26" fill="#fde047" />
                <polygon points="246,7 270,6 258,25" fill="#fda4af" />
                <polygon points="284,6 308,5 296,24" fill="#fbbf24" />
                <polygon points="322,5 346,4 334,23" fill="#facc15" />
              </svg>
            </div>

            <!-- Header Kalender -->
            <div class="border-b border-amber-200/70 bg-gradient-to-r from-yellow-50/90 via-[#fffbe6] to-amber-50/90 px-5 pt-4 pb-4 sm:px-7 sm:pt-5 sm:pb-5">
              <div class="flex items-center justify-between gap-3">
                <div>
                  <div class="flex flex-wrap items-center gap-2">
                    <p class="text-[11px] font-bold tracking-[0.2em] text-amber-700 uppercase">
                      ✦ {{ letter.eyebrow }}
                    </p>
                    <span class="rounded-full border border-amber-300/70 bg-yellow-100/90 px-2 py-0.5 text-[9px] font-bold tracking-wider text-amber-800 uppercase">
                      🎀 Spesial
                    </span>
                  </div>
                  <h1 class="mt-1 font-serif text-3xl font-bold text-[#473109] sm:text-4xl">
                    Desember {{ currentYear }} <span class="inline-block text-2xl align-middle">🌻</span>
                  </h1>
                </div>

                <div class="relative flex h-13 w-13 shrink-0 items-center justify-center rounded-2xl border-2 border-amber-300/80 bg-gradient-to-br from-yellow-100 to-amber-100 shadow-xs animate-float-slow">
                  <span class="text-2xl" role="img" aria-label="Apel merah">🍎</span>
                  <span aria-hidden="true" class="absolute -top-1.5 -right-1.5 text-xs">✨</span>
                  <span aria-hidden="true" class="absolute -bottom-1.5 -left-1.5 text-[11px]">💛</span>
                </div>
              </div>

              <p class="mt-2 text-xs leading-relaxed text-[#705320] sm:text-[13px]">
                Ada satu hari keemasan yang kutandai di kalender khusus
                <strong class="font-bold text-amber-700">{{ letter.recipientTitle }}</strong> 🌻
              </p>
            </div>

            <!-- Grid Kalender -->
            <div class="px-4 pt-4 pb-6 sm:px-7 sm:pt-5 sm:pb-7">
              <!-- Nama Hari -->
              <div class="grid grid-cols-7 gap-1 text-center sm:gap-1.5">
                <span
                  v-for="dayName in weekdays"
                  :key="dayName"
                  class="py-1 text-[10px] font-bold tracking-wider text-amber-600/80 uppercase sm:text-[11px]"
                >
                  {{ dayName }}
                </span>
              </div>

              <!-- Tanggal Bulan Desember -->
              <div class="mt-1.5 grid grid-cols-7 gap-1 sm:gap-1.5">
                <div
                  v-for="blank in leadingEmptyDays"
                  :key="`blank-${blank}`"
                  aria-hidden="true"
                  class="aspect-square"
                />

                <button
                  v-for="day in decemberDays"
                  :key="day"
                  type="button"
                  @click="handleDayClick(day)"
                  :aria-label="day === specialDay ? '19 Desember, Ulang Tahun Spesial — Buka surat' : `${day} Desember`"
                  :class="[
                    'relative flex aspect-square w-full cursor-pointer items-center justify-center rounded-xl text-xs font-semibold transition duration-150 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-amber-500 sm:text-sm',
                    day === specialDay
                      ? 'bg-gradient-to-br from-yellow-300 via-amber-400 to-amber-500 font-extrabold text-[#3d2805] shadow-md shadow-amber-300/70 ring-2 ring-yellow-300 ring-offset-2 hover:brightness-105 active:scale-95'
                      : 'text-[#6a5020] hover:bg-yellow-100/80 active:scale-95',
                  ]"
                >
                  <span
                    v-if="day === specialDay"
                    aria-hidden="true"
                    class="pointer-events-none absolute inset-0 rounded-xl bg-yellow-300/55 animate-ping"
                    style="animation-duration: 2.3s"
                  />
                  <span class="relative z-10">{{ day }}</span>
                  <span
                    v-if="day === specialDay"
                    aria-hidden="true"
                    class="absolute -top-1.5 -right-1.5 z-10 flex h-4.5 w-4.5 items-center justify-center rounded-full bg-rose-500 text-[9px] text-white shadow-xs ring-2 ring-white"
                  >
                    ♥
                  </span>
                </button>
              </div>

              <!-- Kotak Info Hari Spesial -->
              <div class="mt-5 flex items-center gap-3 rounded-2xl border border-amber-200 bg-gradient-to-r from-yellow-50 via-amber-50/80 to-yellow-50 px-4 py-3 text-left">
                <div class="flex h-9 w-9 shrink-0 items-center justify-center rounded-xl border border-amber-200/80 bg-white text-base shadow-xs">
                  <span role="img" aria-label="Kue ulang tahun">🎂</span>
                </div>
                <div class="min-w-0">
                  <p class="text-xs font-bold text-[#473109]">
                    19 Desember · Hari Spesial ✨
                  </p>
                  <p class="mt-0.5 text-[11px] leading-snug text-[#705320]">
                    {{ selectedHint || 'Selamat ulang tahun untuk kesayanganku. Ketuk tanggal 19 atau tombol di bawah!' }}
                  </p>
                </div>
              </div>

              <button
                type="button"
                @click="openEnvelope"
                class="mt-4 inline-flex min-h-12 w-full cursor-pointer items-center justify-center gap-2.5 rounded-2xl border border-amber-400/80 bg-gradient-to-r from-yellow-300 via-amber-300 to-yellow-400 px-6 py-3.5 text-sm font-bold text-[#3f2906] shadow-[0_10px_24px_-6px_rgba(217,119,6,0.45)] transition duration-150 hover:brightness-103 active:scale-[0.98] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-amber-600"
              >
                <span>Buka Surat 19 Des</span>
                <span aria-hidden="true">💌</span>
              </button>
            </div>
          </div>
        </section>

        <!-- TAHAP 2: Amplop Terbuka + Surat Mengintip (Geser ke Atas untuk Membaca) -->
        <section
          v-else-if="stage === 'envelope'"
          key="envelope"
          class="relative flex w-full max-w-md flex-col items-center text-center"
        >
          <span aria-hidden="true" class="animate-sway absolute -top-2 left-3 text-lg opacity-80 sm:left-6">🌼</span>
          <span aria-hidden="true" class="animate-twinkle absolute top-1 right-3 text-lg text-amber-500 sm:right-6">✨</span>

          <div class="inline-flex items-center gap-1.5 rounded-full border border-amber-300/80 bg-yellow-100/85 px-3 py-1 text-[10px] font-bold tracking-[0.2em] text-amber-800 uppercase shadow-2xs">
            <span>💌</span>
            <span>Kiriman Spesial · 19 Desember</span>
            <span>✦</span>
          </div>
          <h2 class="mt-2 font-serif text-3xl font-bold text-[#473109] sm:text-4xl">
            Untuk My Apple 🍎
          </h2>

          <!-- Area Amplop Interaktif -->
          <div
            :class="[
              'envelope-perspective relative h-[215px] w-full max-w-[350px] transition-[margin] duration-500 ease-out sm:h-[235px] sm:max-w-[390px]',
              isFlapOpen ? 'mt-36 sm:mt-40' : 'mt-14 sm:mt-16',
            ]"
          >
            <!-- Bagian Dalam Belakang Amplop -->
            <div
              aria-hidden="true"
              class="absolute inset-0 z-0 rounded-2xl border-2 border-amber-300/80 bg-gradient-to-b from-amber-200 to-yellow-200 shadow-[0_24px_55px_-16px_rgba(180,120,10,0.3)]"
            />

            <!-- Tutup Atas Amplop -->
            <div
              :class="[
                'envelope-flap absolute top-0 right-0 left-0 h-[134px] sm:h-[146px]',
                isFlapOpen ? 'pointer-events-none is-open z-10' : 'z-30',
              ]"
            >
              <svg aria-hidden="true" viewBox="0 0 400 140" class="pointer-events-none h-full w-full drop-shadow-sm" preserveAspectRatio="none">
                <path
                  d="M0,0 L400,0 L200,138 Z"
                  fill="#fde047"
                  stroke="#f59e0b"
                  stroke-opacity="0.45"
                  stroke-width="2"
                  stroke-linejoin="round"
                />
              </svg>
              <button
                v-if="!isFlapOpen"
                type="button"
                @click="breakWaxSeal"
                aria-label="Ketuk segel wax untuk membuka amplop"
                class="group absolute -bottom-2 left-1/2 flex h-14 w-14 -translate-x-1/2 cursor-pointer items-center justify-center rounded-full border-2 border-amber-200 bg-gradient-to-br from-rose-500 via-rose-500 to-rose-600 text-xl text-white shadow-lg shadow-rose-400/40 transition duration-150 hover:scale-105 active:scale-95 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-amber-600"
              >
                <span
                  aria-hidden="true"
                  class="pointer-events-none absolute inset-0 rounded-full bg-rose-400/50 animate-ping"
                  style="animation-duration: 2.2s"
                />
                <span class="relative z-10 drop-shadow-xs">💛</span>
              </button>
            </div>

            <!-- Kertas Surat Mengintip -->
            <div
              role="button"
              tabindex="0"
              aria-label="Surat ulang tahun mengintip dari amplop. Geser ke atas untuk menarik dan membaca seluruh surat."
              @pointerdown="onPaperPointerDown"
              @pointermove="onPaperPointerMove"
              @pointerup="onPaperPointerUp"
              @pointercancel="onPaperPointerUp"
              @keydown.enter="completePullOut"
              @keydown.space.prevent="completePullOut"
              :style="paperStyle"
              :class="[
                'absolute right-3.5 bottom-2.5 left-3.5 z-[15] h-[215px] touch-none select-none rounded-2xl border-2 border-amber-200/95 bg-[#fffef8] px-5 pt-3 pb-4 text-left shadow-[0_-8px_28px_-10px_rgba(180,120,10,0.22)] sm:right-4 sm:left-4 sm:h-[232px] sm:px-6',
                isDragging ? 'cursor-grabbing transition-none' : 'cursor-grab transition-all duration-500 ease-out',
              ]"
            >
              <div
                aria-hidden="true"
                class="mx-auto mb-2 flex h-5 w-24 items-center justify-center rounded-xs border border-amber-300/70 bg-yellow-200/90 text-[9px] font-bold tracking-[0.18em] text-amber-800 shadow-xs"
              >
                ✦ 19 DES ✦
              </div>

              <div class="flex items-center justify-center gap-1.5 text-[11px] font-bold text-amber-600">
                <span class="inline-block animate-bounce">↑</span>
                <span>Geser ke atas untuk tarik keluar</span>
              </div>

              <div class="mt-2.5 border-t border-amber-100 pt-2.5">
                <p class="text-[10px] font-bold tracking-[0.18em] text-amber-600 uppercase">
                  🌻 {{ letter.dateLabel }}
                </p>
                <h3 class="mt-0.5 font-serif text-2xl font-bold text-[#473109] sm:text-[1.7rem]">
                  Selamat Ulang Tahun, My Apple
                </h3>
                <p class="mt-1.5 font-serif text-base italic text-amber-700">
                  {{ letter.salutation }}
                </p>
                <p class="mt-1 line-clamp-2 font-serif text-sm leading-relaxed text-[#5c4318]/80">
                  {{ letter.paragraphs[0] }}
                </p>
              </div>
            </div>

            <!-- Saku Depan Amplop -->
            <div aria-hidden="true" class="pointer-events-none absolute inset-0 z-20 overflow-hidden rounded-2xl">
              <svg viewBox="0 0 400 220" class="h-full w-full" preserveAspectRatio="none">
                <polygon points="0,0 206,120 0,220" fill="#fef08a" stroke="#f59e0b" stroke-opacity="0.35" stroke-width="1.5" />
                <polygon points="400,0 194,120 400,220" fill="#fde68a" stroke="#f59e0b" stroke-opacity="0.35" stroke-width="1.5" />
                <polygon points="0,220 200,98 400,220" fill="#fcd34d" stroke="#f59e0b" stroke-opacity="0.45" stroke-width="1.5" />
              </svg>

              <!-- Strip Pos Udara di Bagian Bawah Amplop -->
              <div
                class="absolute inset-x-0 bottom-0 h-2 opacity-65"
                style="background: repeating-linear-gradient(135deg, #f59e0b 0 10px, transparent 10px 16px, #fb7185 16px 26px, transparent 26px 32px)"
              />

              <!-- Cap Pos Bundar Dekoratif -->
              <div class="absolute right-3.5 bottom-9 flex h-12 w-12 rotate-12 flex-col items-center justify-center rounded-full border border-dashed border-amber-700/45 bg-yellow-50/60 text-[7px] leading-tight font-extrabold tracking-wider text-amber-800/70 uppercase sm:right-5 sm:bottom-11">
                <span>19 DES</span>
                <span>♥</span>
                <span>2026</span>
              </div>

              <div class="absolute right-0 bottom-4 left-0 flex flex-col items-center">
                <span class="rounded-full border border-amber-500/30 bg-[#fffdf2]/90 px-3.5 py-1 text-[11px] font-bold tracking-wide text-[#5c4010] shadow-xs">
                  Untuk: My Apple 🍎 · 19 Des
                </span>
              </div>
            </div>
          </div>

          <!-- Petunjuk & Indikator Progres Tarik -->
          <div class="mt-6 w-full max-w-[350px] space-y-3 sm:max-w-[390px]">
            <div class="rounded-2xl border border-amber-200/90 bg-white/85 px-4 py-3 shadow-xs backdrop-blur-xs">
              <p class="text-xs font-semibold text-[#5c4010]">
                <template v-if="envelopeState === 'closed'">
                  Ketuk segel 💛 pada amplop untuk membukanya ✨
                </template>
                <template v-else-if="envelopeState === 'peeking'">
                  Tarik atau geser kertas ke atas untuk membaca seluruh surat ✨
                </template>
                <template v-else-if="envelopeState === 'pulling'">
                  Membuka surat ulang tahunmu... 💛
                </template>
                <template v-else>
                  Membuka segel amplopmu... 💌
                </template>
              </p>

              <div v-if="envelopeState === 'peeking' || envelopeState === 'pulling'" class="mt-2 h-1.5 w-full overflow-hidden rounded-full bg-amber-100">
                <div
                  class="h-full rounded-full bg-gradient-to-r from-yellow-400 to-amber-500 transition-all duration-100"
                  :style="{ width: `${envelopeState === 'pulling' ? 100 : swipeProgress}%` }"
                />
              </div>
            </div>

            <div class="flex items-center justify-between gap-3">
              <button
                type="button"
                @click="backToCalendar"
                class="min-h-11 flex-1 cursor-pointer rounded-xl border border-amber-300/80 bg-white/80 px-4 py-2 text-xs font-semibold text-amber-800 transition hover:bg-yellow-50 active:scale-[0.98]"
              >
                ← Kembali ke Kalender
              </button>
              <button
                v-if="envelopeState === 'peeking'"
                type="button"
                @click="completePullOut"
                class="min-h-11 flex-1 cursor-pointer rounded-xl border border-amber-400/80 bg-gradient-to-r from-yellow-300 to-amber-300 px-4 py-2 text-xs font-bold text-[#3f2906] shadow-xs transition hover:brightness-103 active:scale-[0.98]"
              >
                Tarik Keluar ↑
              </button>
            </div>
          </div>
        </section>

        <!-- TAHAP 3: Surat & Bagian Lainnya (Dipisah dengan Tombol Next / Previous) -->
        <article
          v-else
          key="letter"
          class="paper-dots relative w-full rounded-3xl border-2 border-amber-200/90 bg-[#fffef9]/96 px-5 pt-8 pb-6 shadow-[0_24px_70px_-18px_rgba(180,120,10,0.22)] backdrop-blur-md sm:px-10 sm:pt-11 sm:pb-9 md:px-12"
        >
          <!-- Hiasan Selotip di Tengah Atas -->
          <div
            aria-hidden="true"
            class="absolute -top-3.5 left-1/2 flex h-7 w-28 -translate-x-1/2 -rotate-1 items-center justify-center rounded-sm border border-amber-300/60 bg-yellow-200/85 text-[10px] font-bold tracking-[0.2em] text-amber-800/80 shadow-xs backdrop-blur-xs"
          >
            ✦ 19 DES ✦
          </div>

          <!-- Hiasan Sudut -->
          <span aria-hidden="true" class="animate-sway absolute top-4 left-4 text-sm opacity-75 sm:top-5 sm:left-6">🌼</span>
          <span aria-hidden="true" class="animate-twinkle absolute top-4 right-4 text-sm text-amber-500 sm:top-5 sm:right-6">✨</span>

          <!-- Indikator Bagian & Progres -->
          <div class="mb-5 space-y-2.5 border-b border-amber-200/60 pb-4">
            <div class="flex items-center justify-between gap-2 text-[11px] font-bold text-amber-700">
              <span>{{ sectionMeta[letterStep].icon }} {{ sectionMeta[letterStep].label }}</span>
              <span class="rounded-full bg-yellow-100 px-2.5 py-0.5 text-[10px] text-amber-800">
                {{ letterStep + 1 }} / {{ sectionMeta.length }}
              </span>
            </div>

            <div class="h-1.5 w-full overflow-hidden rounded-full bg-amber-100">
              <div
                class="h-full rounded-full bg-gradient-to-r from-yellow-400 to-amber-500 transition-all duration-300"
                :style="{ width: letterProgressWidth }"
              />
            </div>

            <div class="flex items-center justify-center gap-2 pt-0.5">
              <button
                v-for="(item, index) in sectionMeta"
                :key="item.label"
                type="button"
                @click="goToStep(index)"
                :aria-label="`Buka bagian ${index + 1}: ${item.label}`"
                :class="[
                  'h-2.5 cursor-pointer rounded-full transition-all duration-200',
                  letterStep === index ? 'w-7 bg-amber-500' : 'w-2.5 bg-amber-200 hover:bg-amber-300',
                ]"
              />
            </div>
          </div>

          <!-- Konten Tiap Bagian -->
          <Transition name="letter-fade" mode="out-in">
            <!-- BAGIAN 1: SURAT UTAMA -->
            <section v-if="letterStep === 0" key="section-letter">
              <header class="flex items-center justify-between gap-3 border-b border-amber-200/70 pb-5 sm:pb-6">
                <div class="min-w-0">
                  <p class="text-[11px] font-bold tracking-[0.18em] text-amber-600 uppercase sm:text-xs">
                    🌻 {{ letter.dateLabel }}
                  </p>
                  <h1 class="mt-1 font-serif text-3xl leading-tight font-bold text-[#473109] sm:text-4xl">
                    Selamat Ulang Tahun, My Apple
                  </h1>
                </div>
                <div class="relative flex h-12 w-12 shrink-0 items-center justify-center rounded-2xl border-2 border-amber-200 bg-gradient-to-br from-yellow-100 to-amber-100 text-xl shadow-xs sm:h-13 sm:w-13 sm:text-2xl">
                  <span role="img" aria-label="Apel">🍎</span>
                  <span aria-hidden="true" class="absolute -bottom-1 -right-1 text-xs">💛</span>
                </div>
              </header>

              <div class="relative mt-6 min-h-[250px] space-y-4 border-l-2 border-amber-200/75 pl-4 font-serif text-[1.18rem] leading-[1.75] text-[#4c3712] sm:mt-7 sm:min-h-[280px] sm:space-y-5 sm:pl-5 sm:text-[1.32rem] sm:leading-relaxed">
                <p
                  v-if="segmentViews[0].isStarted || segmentViews[0].isActive"
                  class="font-semibold italic text-amber-700"
                >
                  <span>{{ segmentViews[0].confirmed }}</span>
                  <span
                    v-if="segmentViews[0].latest"
                    :key="`sal-${segmentViews[0].latestKey}`"
                    class="char-ink-in"
                  >{{ segmentViews[0].latest }}</span>
                  <span
                    v-if="segmentViews[0].isActive"
                    aria-hidden="true"
                    class="pen-writing ml-1 text-base not-italic"
                  >✒️</span>
                </p>

                <template v-for="(paragraph, index) in letter.paragraphs" :key="index">
                  <p v-if="segmentViews[index + 1].isStarted || segmentViews[index + 1].isActive">
                    <span>{{ segmentViews[index + 1].confirmed }}</span>
                    <span
                      v-if="segmentViews[index + 1].latest"
                      :key="`p-${index}-${segmentViews[index + 1].latestKey}`"
                      class="char-ink-in"
                    >{{ segmentViews[index + 1].latest }}</span>
                    <span
                      v-if="segmentViews[index + 1].isActive"
                      aria-hidden="true"
                      class="pen-writing ml-1 text-base"
                    >✒️</span>
                  </p>
                </template>
              </div>

              <div class="mt-7 flex items-end justify-between gap-4 border-t border-amber-100 pt-5">
                <div class="min-h-[60px]">
                  <p
                    v-if="segmentViews[letter.paragraphs.length + 1].isStarted || segmentViews[letter.paragraphs.length + 1].isActive"
                    class="font-serif text-lg italic text-[#705320]"
                  >
                    <span>{{ segmentViews[letter.paragraphs.length + 1].confirmed }}</span>
                    <span
                      v-if="segmentViews[letter.paragraphs.length + 1].latest"
                      :key="`close-${segmentViews[letter.paragraphs.length + 1].latestKey}`"
                      class="char-ink-in"
                    >{{ segmentViews[letter.paragraphs.length + 1].latest }}</span>
                    <span
                      v-if="segmentViews[letter.paragraphs.length + 1].isActive"
                      aria-hidden="true"
                      class="pen-writing ml-1 text-sm not-italic"
                    >✒️</span>
                  </p>
                  <p
                    v-if="segmentViews[letter.paragraphs.length + 2].isStarted || segmentViews[letter.paragraphs.length + 2].isActive"
                    class="mt-0.5 font-serif text-2xl font-bold text-amber-700"
                  >
                    <span>{{ segmentViews[letter.paragraphs.length + 2].confirmed }}</span>
                    <span
                      v-if="segmentViews[letter.paragraphs.length + 2].latest"
                      :key="`sig-${segmentViews[letter.paragraphs.length + 2].latestKey}`"
                      class="char-ink-in"
                    >{{ segmentViews[letter.paragraphs.length + 2].latest }}</span>
                    <span
                      v-if="segmentViews[letter.paragraphs.length + 2].isActive"
                      aria-hidden="true"
                      class="pen-writing ml-1 text-base"
                    >✒️</span>
                  </p>
                </div>

                <div class="relative flex min-h-[46px] shrink-0 items-center justify-end">
                  <div
                    v-if="isLetterComplete"
                    aria-hidden="true"
                    class="relative inline-flex"
                  >
                    <span class="stamp-ring pointer-events-none absolute inset-0 rounded-lg border-2 border-amber-500/50" />
                    <div
                      class="stamp-slam inline-flex flex-col items-center rounded-lg border-2 border-dashed border-amber-500/80 bg-yellow-50/90 px-2.5 py-1 text-[9px] font-extrabold tracking-widest text-amber-800/85 uppercase shadow-xs"
                    >
                      <span>KIRIMAN SPESIAL</span>
                      <span>19 DESEMBER ♥</span>
                    </div>
                  </div>
                </div>
              </div>
            </section>

            <!-- BAGIAN 2: TIGA HAL YANG KUSUKA DARIMU -->
            <section
              v-else-if="letterStep === 1"
              key="section-notes"
              class="relative py-1"
            >
              <div class="relative text-center">
                <span aria-hidden="true" class="animate-twinkle absolute top-2 left-4 text-sm text-amber-400 sm:left-12">✦</span>
                <span aria-hidden="true" class="animate-float-slow absolute top-1 right-4 text-base opacity-80 sm:right-12">💛</span>
                <span class="inline-flex h-12 w-12 items-center justify-center rounded-2xl border-2 border-amber-200 bg-gradient-to-br from-yellow-50 to-amber-100 text-2xl shadow-xs">
                  🌼
                </span>
                <p class="mt-3 text-[11px] font-bold tracking-[0.18em] text-amber-600 uppercase">
                  ✦ Catatan Kecil Untukmu ✦
                </p>
                <h2 class="mt-1 font-serif text-3xl font-bold text-[#473109] sm:text-4xl">
                  Tiga Hal yang Kusuka Darimu
                </h2>
                <p class="mx-auto mt-2 max-w-md text-xs leading-relaxed text-[#705320] sm:text-sm">
                  Ketuk setiap kartu di bawah ini untuk membuka catatan kecil dariku.
                </p>
              </div>

              <div class="relative mt-6 rounded-2xl border-2 border-dashed border-amber-300/80 bg-gradient-to-br from-yellow-50/90 via-[#fffbe6] to-amber-50/75 p-4 shadow-inner sm:p-6">
                <div class="grid grid-cols-1 gap-3 sm:grid-cols-3">
                  <button
                    v-for="(note, index) in letter.notes"
                    :key="note.title"
                    type="button"
                    @click="toggleNote(index)"
                    class="group min-h-14 w-full cursor-pointer rounded-xl border border-amber-200/90 bg-white/95 px-4 py-4 text-left shadow-xs transition duration-200 hover:-translate-y-0.5 hover:border-amber-400 hover:shadow-md active:scale-[0.99] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-amber-500"
                  >
                    <div class="mb-1.5 flex items-center justify-between gap-2">
                      <span class="rounded-full bg-yellow-100 px-2 py-0.5 text-[10px] font-extrabold tracking-wider text-amber-700">
                        0{{ index + 1 }}
                      </span>
                      <span class="text-sm text-amber-500 transition-transform duration-200 group-hover:scale-125">
                        {{ revealedNotes.includes(index) ? '💛' : '♡' }}
                      </span>
                    </div>
                    <span class="block font-serif text-xl font-bold text-[#473109]">
                      {{ note.title }}
                    </span>
                    <p
                      v-if="revealedNotes.includes(index)"
                      class="mt-2 text-xs leading-relaxed text-[#6b501e]"
                    >
                      {{ note.detail }}
                    </p>
                    <p v-else class="mt-2 text-xs font-medium text-amber-600/80">
                      Ketuk untuk baca ✨
                    </p>
                  </button>
                </div>
              </div>
            </section>

            <!-- BAGIAN 3: PLACES AND MEMORABLE MOMENTS / KEEPSAKES & MEMORIES -->
            <section
              v-else-if="letterStep === 2"
              key="section-memories"
              class="relative py-1"
            >
              <div class="relative text-center">
                <span aria-hidden="true" class="animate-sway absolute top-2 left-3 text-base opacity-80 sm:left-10">🌷</span>
                <span aria-hidden="true" class="animate-twinkle absolute top-2 right-3 text-base opacity-85 sm:right-10">🎞️</span>
                <span class="inline-flex h-12 w-12 items-center justify-center rounded-2xl border-2 border-amber-200 bg-gradient-to-br from-yellow-50 to-amber-100 text-2xl shadow-xs">
                  📸
                </span>
                <p class="mt-3 text-[11px] font-bold tracking-[0.18em] text-amber-600 uppercase">
                  ✦ Places and memorable moments this year ✦
                </p>
                <h2 class="mt-1 font-serif text-3xl font-bold text-[#473109] sm:text-4xl">
                  Keepsakes &amp; Memories
                </h2>
                <p class="mx-auto mt-2 max-w-md text-xs leading-relaxed text-[#705320] sm:text-sm">
                  Tiga kenangan pertama yang manis bersama Lala 💛
                </p>
              </div>

              <!-- 3 Kartu Tersusun Horizontal (Swipe horizontal di HP, 3 kolom sejajar di layar lebar) -->
              <div class="no-scrollbar mt-6 flex snap-x snap-mandatory flex-row gap-3.5 overflow-x-auto px-1 pt-4 pb-4 sm:grid sm:grid-cols-3 sm:gap-4 sm:overflow-visible sm:px-0 sm:pt-4 sm:pb-2">
                <button
                  v-for="(memory, index) in letter.memories"
                  :key="memory.title"
                  type="button"
                  @click="selectMemory(index)"
                  :class="[
                    'group relative w-[225px] shrink-0 snap-center cursor-pointer rounded-2xl border-2 bg-white p-3 text-left transition-all duration-300 ease-out focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-amber-500 sm:w-auto sm:shrink',
                    'hover:-translate-y-1.5 hover:rotate-0 hover:border-amber-400 hover:shadow-[0_14px_28px_-10px_rgba(217,119,6,0.3)] active:scale-95',
                    index % 2 === 0 ? '-rotate-1' : 'rotate-1',
                    activeMemory === index
                      ? 'memory-card-active z-10 rotate-0 border-amber-400 ring-2 ring-yellow-300 shadow-[0_16px_32px_-10px_rgba(217,119,6,0.35)]'
                      : 'border-amber-200/90 shadow-xs',
                  ]"
                >
                  <!-- Mini Washi Tape di Atas Polaroid -->
                  <span
                    aria-hidden="true"
                    :class="[
                      'pointer-events-none absolute -top-2.5 left-1/2 z-20 h-4 w-14 -translate-x-1/2 rounded-xs border border-amber-300/70 bg-yellow-200/85 shadow-2xs',
                      index % 2 === 0 ? '-rotate-2' : 'rotate-2',
                    ]"
                  />

                  <!-- Badge animasi saat kartu diklik -->
                  <span
                    v-if="activeMemory === index"
                    aria-hidden="true"
                    class="animate-bounce absolute -top-2.5 -right-2 z-20 flex h-7 w-7 items-center justify-center rounded-full border border-amber-200 bg-yellow-100 text-xs shadow-sm"
                  >
                    💛
                  </span>

                  <!-- Frame Gambar (Polaroid style) -->
                  <div class="relative aspect-[4/3] w-full overflow-hidden rounded-xl border border-amber-100 bg-gradient-to-br from-yellow-100 via-amber-50 to-yellow-200/80">
                    <img
                      v-if="memory.image"
                      :src="memory.image"
                      :alt="memory.title"
                      :class="[
                        'h-full w-full object-cover object-center transition-transform duration-500 ease-out group-hover:scale-110',
                        activeMemory === index ? 'scale-105' : '',
                      ]"
                    />
                    <div
                      v-else
                      class="flex h-full w-full flex-col items-center justify-center gap-1.5 px-3 text-center transition-transform duration-500 ease-out group-hover:scale-105"
                    >
                      <span class="text-2xl transition-transform duration-300 group-hover:rotate-6 group-hover:scale-110">
                        📷
                      </span>
                      <span class="text-[10px] font-bold tracking-wider text-amber-700/75 uppercase">
                        Foto Kenangan {{ index + 1 }}
                      </span>
                    </div>

                    <!-- Kilau lembut saat hover -->
                    <span
                      aria-hidden="true"
                      class="pointer-events-none absolute inset-0 bg-gradient-to-tr from-transparent via-white/0 to-white/40 opacity-0 transition-opacity duration-300 group-hover:opacity-100"
                    />
                  </div>

                  <!-- Judul & Deskripsi Singkat -->
                  <div class="mt-3 px-0.5 pb-1">
                    <div class="flex items-center justify-between gap-1.5">
                      <h3 class="font-serif text-lg leading-snug font-bold text-[#473109]">
                        {{ memory.title }}
                      </h3>
                      <span
                        aria-hidden="true"
                        class="text-xs text-amber-500 transition-transform duration-300 group-hover:scale-125"
                      >
                        {{ activeMemory === index ? '✨' : '♡' }}
                      </span>
                    </div>
                    <p class="mt-1 text-xs leading-relaxed text-[#6b501e]">
                      {{ memory.description }}
                    </p>
                  </div>
                </button>
              </div>

              <p class="mt-1 text-center text-[11px] font-medium text-amber-700/75 sm:hidden">
                ← Geser ke samping untuk melihat 3 kartu →
              </p>
            </section>

            <!-- BAGIAN 4: TIUP LILIN & PENUTUP -->
            <section
              v-else
              key="section-wish"
              class="py-1"
            >
              <div class="text-center">
                <p class="text-[11px] font-bold tracking-[0.18em] text-amber-600 uppercase">
                  ✦ Momen Spesial 19 Desember ✦
                </p>
                <h2 class="mt-1 font-serif text-3xl font-bold text-[#473109] sm:text-4xl">
                  Waktunya Membuat Harapan
                </h2>
              </div>

              <div class="relative mt-6 overflow-hidden rounded-2xl border-2 border-amber-200/90 bg-gradient-to-b from-yellow-50/90 via-amber-50/85 to-yellow-100/80 px-4 pt-9 pb-6 text-center sm:px-8 sm:pt-10 sm:pb-8">
                <!-- Untaian Lampu Pesta (Fairy Lights) -->
                <svg aria-hidden="true" viewBox="0 0 360 32" class="pointer-events-none absolute top-0 left-0 h-7 w-full" preserveAspectRatio="none">
                  <path d="M0,4 Q90,22 180,8 T360,6" fill="none" stroke="#b45309" stroke-opacity="0.35" stroke-width="1.5" />
                  <circle cx="32" cy="12" r="3.8" fill="#fde047" />
                  <circle cx="76" cy="16" r="3.8" fill="#fb7185" />
                  <circle cx="122" cy="14" r="3.8" fill="#fbbf24" />
                  <circle cx="176" cy="10" r="3.8" fill="#fde047" />
                  <circle cx="228" cy="12" r="3.8" fill="#fb7185" />
                  <circle cx="278" cy="14" r="3.8" fill="#facc15" />
                  <circle cx="326" cy="10" r="3.8" fill="#fbbf24" />
                </svg>

                <span aria-hidden="true" class="animate-twinkle absolute top-8 left-4 text-sm sm:left-6">✨</span>
                <span aria-hidden="true" class="animate-sway absolute top-8 right-4 text-sm sm:right-6">🎈</span>
                <span aria-hidden="true" class="animate-float-slow absolute bottom-16 left-4 hidden text-base opacity-75 sm:block">🌟</span>
                <span aria-hidden="true" class="animate-sway absolute right-5 bottom-16 hidden text-base opacity-75 sm:block" style="animation-delay: 0.7s">🎉</span>

                <!-- Dekorasi Kue Ulang Tahun Sederhana dengan 26 Lilin Kecil -->
                <div class="mx-auto mt-2 flex w-full max-w-[270px] flex-col items-center select-none sm:max-w-[300px]">
                  <!-- Baris Lilin (2 baris x 13 lilin = 26 lilin) -->
                  <div class="relative z-10 -mb-1.5 flex w-[86%] flex-col items-center">
                    <div
                      v-for="(row, rowIndex) in [candleRows.back, candleRows.front]"
                      :key="rowIndex"
                      :class="[
                        'flex w-full items-end justify-between',
                        rowIndex === 0 ? 'px-2' : '-mt-2 px-0.5',
                      ]"
                    >
                      <div
                        v-for="candle in row"
                        :key="candle.id"
                        class="relative flex flex-col items-center"
                      >
                        <span
                          v-if="candle.isOut"
                          aria-hidden="true"
                          class="smoke-puff pointer-events-none absolute -top-3.5 h-2 w-2 rounded-full bg-amber-900/20 blur-[1px]"
                        />
                        <span
                          aria-hidden="true"
                          :class="[
                            'mb-0.5 block h-2.5 w-1.5 rounded-full bg-gradient-to-t from-orange-500 via-amber-300 to-yellow-100 shadow-[0_0_6px_rgba(245,158,11,0.85)] transition-all duration-200',
                            candle.isOut ? 'scale-0 opacity-0' : 'animate-flicker opacity-100',
                          ]"
                          :style="{ animationDelay: candle.delay }"
                        />
                        <span
                          :class="[
                            'block w-1.5 rounded-t-xs border-b border-amber-900/10',
                            rowIndex === 0 ? 'h-4 sm:h-4.5' : 'h-4.5 sm:h-5',
                            candle.colorClass,
                          ]"
                        />
                      </div>
                    </div>
                  </div>

                  <!-- Badan Kue Sederhana -->
                  <div class="relative flex w-full flex-col items-center">
                    <!-- Lapisan Krim Atas -->
                    <div class="relative z-10 h-6 w-full rounded-t-2xl border-2 border-amber-200 bg-[#fffef7] shadow-xs">
                      <div aria-hidden="true" class="flex justify-around px-3 pt-1">
                        <span class="h-1.5 w-1.5 rounded-full bg-rose-400" />
                        <span class="h-1.5 w-1.5 rounded-full bg-amber-400" />
                        <span class="h-1.5 w-1.5 rounded-full bg-yellow-400" />
                        <span class="h-1.5 w-1.5 rounded-full bg-rose-300" />
                        <span class="h-1.5 w-1.5 rounded-full bg-amber-400" />
                      </div>
                    </div>
                    <!-- Badan Kue -->
                    <div class="relative -mt-1 flex h-16 w-full flex-col items-center justify-center rounded-b-2xl border-x-2 border-b-2 border-amber-300/80 bg-gradient-to-b from-yellow-200 via-amber-200 to-amber-300/90 shadow-sm sm:h-18">
                      <div class="h-1 w-full bg-rose-300/60" />
                      <span class="mt-1.5 rounded-full bg-white/80 px-3 py-0.5 font-serif text-sm font-bold text-amber-800 shadow-2xs">
                        26 💛
                      </span>
                    </div>
                    <!-- Piring Kue -->
                    <div class="mt-1 h-2.5 w-[108%] shrink-0 rounded-full border border-amber-300/80 bg-gradient-to-r from-amber-100 via-white to-amber-100 shadow-xs" />
                  </div>
                </div>

                <!-- Status & Tombol Tahan untuk Tiup Lilin -->
                <template v-if="!wishMade">
                  <p class="mt-5 font-serif text-xl font-semibold text-[#473109] sm:text-2xl">
                    Make your wish!
                  </p>
                  <p class="mt-1 text-xs font-semibold text-amber-700/85">
                    {{ totalCandles - blownCandlesCount }} / {{ totalCandles }} lilin masih menyala
                  </p>

                  <button
                    type="button"
                    @pointerdown="startHoldBlow"
                    @pointerup="stopHoldBlow"
                    @pointercancel="stopHoldBlow"
                    @lostpointercapture="stopHoldBlow"
                    @contextmenu.prevent
                    :class="[
                      'relative mt-4 inline-flex min-h-13 w-full touch-none select-none cursor-pointer items-center justify-center overflow-hidden rounded-2xl border border-amber-400/90 bg-yellow-100 px-6 py-3.5 text-sm font-bold tracking-wide text-[#3f2906] shadow-sm transition duration-150 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-amber-600 sm:w-auto sm:min-w-[260px]',
                      isHoldingBlow ? 'scale-[0.98] shadow-inner' : 'hover:brightness-102',
                    ]"
                  >
                    <!-- Progres Fill Saat Tombol Ditahan -->
                    <span
                      aria-hidden="true"
                      class="pointer-events-none absolute inset-y-0 left-0 bg-gradient-to-r from-yellow-300 via-amber-400 to-amber-400 transition-[width] duration-75"
                      :style="{ width: `${Math.round(blowProgress * 100)}%` }"
                    />
                    <span class="relative z-10 flex items-center gap-2">
                      <span v-if="!isHoldingBlow">Tahan Tombol untuk Tiup Lilin</span>
                      <span v-else>Terus tahan... ({{ totalCandles - blownCandlesCount }} lagi)</span>
                      <span aria-hidden="true">🌬️</span>
                    </span>
                  </button>

                  <p class="mt-2 min-h-[16px] text-[11px] font-medium text-amber-700/85">
                    {{ holdHint || 'Tekan dan tahan tombol sampai semua 26 lilin padam' }}
                  </p>
                </template>

                <template v-else>
                  <div class="mt-4 inline-flex items-center gap-1.5 rounded-full border border-amber-300 bg-gradient-to-r from-yellow-200 via-amber-200 to-yellow-200 px-3.5 py-1 text-[11px] font-extrabold tracking-wide text-amber-900 shadow-2xs">
                    <span>🎂</span>
                    <span>Happy 26th Birthday, My Apple!</span>
                    <span>💛</span>
                  </div>
                  <p class="mt-3 font-serif text-2xl font-bold text-amber-800">
                    Semua 26 Lilin Padam! Doamu Terkirim 🌻✨
                  </p>
                  <p class="mx-auto mt-2 max-w-md text-sm leading-relaxed text-[#6b501e]">
                    {{ letter.wishMessage }}
                  </p>
                  <div aria-hidden="true" class="mt-4 flex justify-center gap-3 text-lg">
                    <span class="animate-float-slow">💛</span>
                    <span class="animate-twinkle">⭐</span>
                    <span class="animate-sway">🌻</span>
                    <span class="animate-twinkle" style="animation-delay: 0.6s">✨</span>
                    <span class="animate-float-slow" style="animation-delay: 0.9s">🍎</span>
                  </div>
                </template>
              </div>
            </section>
          </Transition>

          <!-- Tombol Navigasi Next / Previous & Aksi -->
          <footer class="mt-8 space-y-3 border-t border-amber-200/70 pt-6">
            <div class="grid grid-cols-2 gap-3">
              <button
                type="button"
                @click="prevLetterSection"
                :disabled="letterStep === 0"
                :class="[
                  'inline-flex min-h-12 items-center justify-center gap-1.5 rounded-2xl border px-4 py-3 text-xs font-bold transition sm:text-sm',
                  letterStep === 0
                    ? 'cursor-not-allowed border-amber-200/60 bg-amber-50/40 text-amber-400'
                    : 'cursor-pointer border-amber-300 bg-white text-amber-800 shadow-xs hover:bg-yellow-50 active:scale-[0.98]',
                ]"
              >
                <span aria-hidden="true">←</span>
                <span>Previous</span>
              </button>

              <button
                v-if="letterStep < sectionMeta.length - 1"
                type="button"
                @click="nextLetterSection"
                class="inline-flex min-h-12 cursor-pointer items-center justify-center gap-1.5 rounded-2xl border border-amber-400/80 bg-gradient-to-r from-yellow-300 via-amber-300 to-yellow-400 px-4 py-3 text-xs font-bold text-[#3f2906] shadow-sm transition hover:brightness-103 active:scale-[0.98] sm:text-sm"
              >
                <span>Next</span>
                <span aria-hidden="true">→</span>
              </button>

              <button
                v-else
                type="button"
                @click="backToCalendar"
                class="inline-flex min-h-12 cursor-pointer items-center justify-center gap-1.5 rounded-2xl border border-amber-400/80 bg-gradient-to-r from-yellow-300 via-amber-300 to-yellow-400 px-4 py-3 text-xs font-bold text-[#3f2906] shadow-sm transition hover:brightness-103 active:scale-[0.98] sm:text-sm"
              >
                <span>Ke Kalender</span>
                <span aria-hidden="true">🗓️</span>
              </button>
            </div>

            <div class="flex items-center justify-center gap-4 pt-1 text-xs">
              <button
                type="button"
                @click="openEnvelope"
                class="cursor-pointer font-semibold text-amber-700/85 underline decoration-amber-300 underline-offset-4 transition hover:text-amber-900"
              >
                Masukkan ke Amplop
              </button>
              <span aria-hidden="true" class="text-amber-300">•</span>
              <button
                type="button"
                @click="backToCalendar"
                class="cursor-pointer font-semibold text-amber-700/85 underline decoration-amber-300 underline-offset-4 transition hover:text-amber-900"
              >
                Kembali ke Kalender
              </button>
            </div>
          </footer>
        </article>
      </Transition>
    </main>
  </div>
</template>
