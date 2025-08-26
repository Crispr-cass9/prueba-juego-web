<script setup lang="ts">
import { onMounted } from "vue";

onMounted(() => {
  const canvas = document.getElementById("godot-canvas") as HTMLCanvasElement;

  const script = document.createElement("script");
  script.src = "/Juego-cartas/memory-match.js";
  script.async = true;
  document.body.appendChild(script);

  script.onload = () => {
    (window as any).Godot({
      canvas: canvas,
      wasmUrl: "/Juego-cartas/memory-match.wasm",
      mainPackUrl: "/Juego-cartas/memory-match.pck",
      locale: "es",
      forceArrayBuffer: true
    })
      .then((engine: any) => engine.start())
      .catch((err: any) => console.error("Error inicializando Godot:", err));
  };
});
</script>

<template>
  <div class="game-wrapper">
    <canvas id="godot-canvas"></canvas>
  </div>
</template>

<style scoped>
.game-wrapper {
  width: 100%;
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: black;
}
#godot-canvas {
  width: 100%;
  height: 100%;
  display: block;
}
</style>
