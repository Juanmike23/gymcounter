<template>
<div class="app">
  <!-- START SCREEN -->
  <div v-if="!started" class="start-screen">
    <h1>Gym Counter</h1>

    <button class="start-btn" @click="toggleMusic">
      ▶️ Start Workout
    </button>
  </div>

  <!-- MAIN APP -->
  <template v-else>
  <h1
  :class="{ playing: isPlaying }"
  @click="resetCount"
>
  Gym Counter
</h1>


    <div class="card">
      <Transition name="count" mode="out-in">
        <div class="counter" :key="count">
          {{ count }}
        </div>
      </Transition>

      <div class="controls">
        <div class="row">
          <span>Play / Pause</span>
          <input type="number" v-model.number="playValue" />
        </div>

        <div class="row">
          <span>Next Track</span>
          <input type="number" v-model.number="nextValue" />
        </div>

        <div class="row">
          <span>Previous Track</span>
          <input type="number" v-model.number="prevValue" />
        </div>
      </div>
    </div>

    <!-- <div class="music-indicator" :class="{ on: isPlaying }">
      <span class="dot"></span>
      <span class="label">
        {{ isPlaying ? "Music On" : "Music Off" }}
      </span>
    </div> -->

    <!-- <button class="play-btn" @click="toggleMusic">
      {{ isPlaying ? "⏸ Stop Music" : "▶️ Play Music" }}
    </button> -->

    <div class="theme-switcher">
      <button
        v-for="theme in ['bulk', 'anime']"
        :key="theme"
        :class="['theme-btn', { active: voiceTheme === theme }]"
        @click="voiceTheme = theme"
      >
        {{ theme }}
      </button>
    </div>
  </template>
</div>

</template>

<script setup>
import { ref, onMounted } from "vue";
import silentmp3 from "./test.wav";

const count = ref(0);
const isPlaying = ref(false);
const started = ref(false);


// default values
const playValue = ref(1);
const nextValue = ref(8);
const prevValue = ref(-1);

let audio = null;

function initAudio() {
  if (!audio) {
    audio = new Audio(silentmp3);
    audio.loop = true;
     audio.volume = 0.00001; // 🔊 MAX VOLUME
  }
}

function resetCount() {
  count.value = 0;
  speakCount(0); // optional: say "0" after reset
}

function toggleMusic() {
  initAudio();

  // FIRST TIME START
  if (!started.value) {
    started.value = true;
  }

  if (!isPlaying.value) {
    audio.play().then(() => {
      isPlaying.value = true;
    }).catch(() => {});
  } else {
    audio.pause();
    isPlaying.value = false;
  }
}

function add(n) {
  count.value += n;

  speakCount(count.value); // 🔊 VOICE COUNTER

  if (!isPlaying.value) {
    toggleMusic();
  }
}


onMounted(() => {
  if (!("mediaSession" in navigator)) return;

  navigator.mediaSession.setActionHandler("play", () => add(playValue.value));
  navigator.mediaSession.setActionHandler("pause", () => add(playValue.value));
  navigator.mediaSession.setActionHandler("nexttrack", () => add(nextValue.value));
  navigator.mediaSession.setActionHandler("previoustrack", () =>
    add(prevValue.value)
  );
});

const voiceTheme = ref("anime"); 
// "normal" | "female" | "male" | "anime"

const VOICE_PRESETS = {
  bulk: { lang: "en-US", pitch: 1, rate: 1 },
  
  anime:  { lang: "ja-JP", pitch: 1.3, rate: 1.1 } // best possible fake anime
};


function speakCount(value) {
  if (!("speechSynthesis" in window)) return;

  speechSynthesis.cancel();

  const preset = VOICE_PRESETS[voiceTheme.value];

  const utterance = new SpeechSynthesisUtterance(value.toString());
  utterance.lang = preset.lang;
  utterance.pitch = preset.pitch;
  utterance.rate = preset.rate;
  utterance.volume = 1;

  speechSynthesis.speak(utterance);
}


</script>

<style>
.app::before {
  content: "";
  position: absolute;
  inset: -60%;

  background-image: url("/src/assets/dot.png");

  /* ⬇️ THIS CONTROLS THE GAP */
  background-size: 700px 540px;
  background-repeat: repeat;

  opacity: 0.06;

  transform: rotate(330deg);
  animation: patternMove 30s linear infinite;

  pointer-events: none;
  z-index: 0;
}


.app {
  font-family: system-ui, -apple-system, sans-serif;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;

  background:
    radial-gradient(circle at center, rgba(246,48,73,0.12), transparent 60%),
    linear-gradient(180deg, #8A244B 0%, #111F35 70%);

  color: #fff;
  position: relative;
  overflow: hidden;
}

@keyframes patternMove {
  0% {
    background-position: 0 0;
  }
  100% {
    background-position: 600px 0;
  }
}

  


h1 {
  margin-bottom: 18px;
  font-weight: 700;
  letter-spacing: 0.5px;
}

/* MAIN CARD */
.card {
  /* background: #8A244B; */
  background: hsla(0, 0%, 0%, 0.505);
  padding: 24px 28px;
  border-radius: 18px;
  width: 320px;

  box-shadow:
    0 20px 40px rgba(17, 31, 53, 0.6),
    inset 0 0 0 1px rgba(255,255,255,0.04);
}

/* COUNTER */
.counter {
  font-size: 64px;
  font-weight: 800;
  text-align: center;
  margin-bottom: 22px;

  color: #F63049;
  text-shadow: 0 4px 16px rgba(246, 48, 73, 0.45);
}

/* CONTROL LIST */
.controls {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

/* ROW */
.row {
  display: flex;
  justify-content: space-between;
  align-items: center;

  background: #6F1F42;
  padding: 10px 14px;
  border-radius: 12px;

  box-shadow: inset 0 0 0 1px rgba(255,255,255,0.04);
}

.row span {
  font-size: 14px;
  opacity: 0.95;
}

/* INPUT */
.row input {
  width: 70px;
  padding: 6px 8px;
  border-radius: 8px;
  border: none;

  background: #111F35;
  color: #fff;
  text-align: center;
  font-size: 14px;
}

.row input:focus {
  outline: 2px solid #F63049;
}

/* PLAY BUTTON */
.play-btn {
  margin-top: 18px;
  padding: 12px 18px;
  border-radius: 14px;
  border: none;

  background: linear-gradient(
    135deg,
    #F63049,
    #D02752
  );

  color: white;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;

  box-shadow: 0 10px 24px rgba(246, 48, 73, 0.4);
}

.play-btn:hover {
  transform: translateY(-1px);
  box-shadow: 0 14px 30px rgba(246, 48, 73, 0.55);
}

/* HINT */
.hint {
  margin-top: 18px;
  font-size: 13px;
  opacity: 0.75;
}

/* COUNTER ANIMATION */
.count-enter-active {
  animation: punch 220ms ease-out;
}

@keyframes punch {
  0% {
    transform: scale(0.85);
    opacity: 0;
  }
  60% {
    transform: scale(1.15);
    opacity: 1;
  }
  100% {
    transform: scale(1);
  }
}


.theme-switcher {
  display: flex;
  gap: 8px;
  margin-bottom: 18px;
  justify-content: center;
}

.theme-btn {
  padding: 6px 10px;
  border-radius: 10px;
  border: none;
  cursor: pointer;

  background: #111F35;
  color: #fff;
  font-size: 12px;
  opacity: 0.7;

  transition: all 0.15s ease;
}

.theme-btn.active {
  background: #F63049;
  opacity: 1;
  box-shadow: 0 4px 12px rgba(246, 48, 73, 0.4);
}

.theme-btn:hover {
  opacity: 1;
}


.start-screen {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
}

.start-btn {
  padding: 16px 28px;
  border-radius: 18px;
  border: none;

  background: linear-gradient(
    135deg,
    #F63049,
    #D02752
  );

  color: white;
  font-size: 16px;
  font-weight: 700;
  cursor: pointer;

  box-shadow: 0 16px 36px rgba(246, 48, 73, 0.5);
}

.start-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 22px 48px rgba(246, 48, 73, 0.65);
}

h1 {
  margin-bottom: 18px;
  font-weight: 700;
  letter-spacing: 0.5px;
  color: #fff;
  transition: color 0.25s ease, text-shadow 0.25s ease;
}

h1.playing {
  color: #FFD84D; /* 🔥 gym yellow */
  text-shadow:
    0 0 12px rgba(255, 216, 77, 0.6),
    0 0 28px rgba(255, 216, 77, 0.35);
}


</style>
