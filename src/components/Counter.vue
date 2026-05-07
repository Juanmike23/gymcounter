<script setup>
import { ref, onMounted } from "vue";

const count = ref(0);
let audio = null;

function add(n) {
  count.value += n;
}

function initAudio() {
  if (!audio) {
    audio = new Audio(
      "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3"
    );
    audio.loop = true;
    audio.muted = true; // silent

    audio.addEventListener("pause", () => {
      audio.play().catch(() => {});
    });
  }
  audio.play().catch(() => {});
}

onMounted(() => {
  // unlock audio with first user interaction
  const unlock = () => {
    initAudio();
    window.removeEventListener("pointerdown", unlock);
  };
  window.addEventListener("pointerdown", unlock);

  if (!("mediaSession" in navigator)) return;

  navigator.mediaSession.setActionHandler("play", () => add(1));
  navigator.mediaSession.setActionHandler("pause", () => add(1));
  navigator.mediaSession.setActionHandler("nexttrack", () => add(5));
  navigator.mediaSession.setActionHandler("previoustrack", () => add(-1));
});
</script>


<template>
  <h1>Earphone Gesture Counter</h1>
  <h2>{{ count }}</h2>
  <p>Press earphone button or volume key</p>
</template>
