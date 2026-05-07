<template>
  <div class="app">
    <h1>🎧 Earphone Tap Counter</h1>

    <div class="counter">{{ count }}</div>

    <p class="hint">
      Tap anywhere once to activate. Then use your earphone buttons.
    </p>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";

const count = ref(0);
let audio = null;

function initAudio() {
  if (!audio) {
    audio = new Audio(
      "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3"
    );
    audio.loop = true;

    audio.addEventListener("pause", () => {
      audio.play(); // force keep alive
    });
  }

  audio.play().catch(() => {});
}

onMounted(() => {
  // Unlock audio on first user interaction
  const unlock = () => {
    initAudio();
    window.removeEventListener("pointerdown", unlock);
  };
  window.addEventListener("pointerdown", unlock);

  if (!("mediaSession" in navigator)) {
    console.warn("Media Session API not supported");
    return;
  }

  const hit = () => {
    count.value++;
    initAudio(); // keep session alive
  };

  navigator.mediaSession.setActionHandler("play", hit);
  navigator.mediaSession.setActionHandler("pause", hit);
  navigator.mediaSession.setActionHandler("nexttrack", hit);
  navigator.mediaSession.setActionHandler("previoustrack", hit);
});
</script>

<style>
.app {
  font-family: system-ui;
  text-align: center;
  margin-top: 60px;
}

.counter {
  font-size: 72px;
  font-weight: bold;
  margin: 20px 0;
}

.hint {
  margin-top: 20px;
  color: #666;
}
</style>
