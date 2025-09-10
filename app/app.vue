<script setup>
import { onMounted, onUnmounted } from 'vue';

const starCount = 400;
const maxTime = 30;

const createStars = () => {
  const universe = document.getElementById("universe");
  if (!universe) return;
  universe.innerHTML = '';

  const width = window.innerWidth || document.documentElement.clientWidth;
  const height = window.innerHeight || document.documentElement.clientHeight;

  for (let i = 0; i < starCount; ++i) {
    const ypos = Math.round(Math.random() * height);
    const star = document.createElement("div");
    const speed = 1000 * (Math.random() * maxTime + 1);
    star.setAttribute("class", "star" + (3 - Math.floor(speed / 1000 / 8)));
    star.style.backgroundColor = "white";

    universe.appendChild(star);
    star.animate(
      [
        { transform: `translate3d(${width}px, ${ypos}px, 0)` },
        { transform: `translate3d(-${Math.random() * 256}px, ${ypos}px, 0)` }
      ],
      {
        delay: Math.random() * -speed,
        duration: speed,
        iterations: 1000
      }
    );
  }
};

onMounted(() => {
  createStars();
  window.addEventListener('resize', createStars);
});

onUnmounted(() => {
  window.removeEventListener('resize', createStars);
});
</script>

<template>
  <div id="universe-container">
    <div id="universe"></div>
    <div id="content-container">
      <Navbar @toggle-aside="showAside = !showAside" />
      <NuxtPage />
      <Aside :isVisible="showAside" @close="showAside = false" />
    </div>
  </div>
</template>

<style>
body {
  margin: 0;
  padding: 0;
  overflow: hidden;
  /* El body no necesita un fondo, ya que el contenedor de estrellas lo tendrá */
}

#universe-container {
  /* Contenedor principal que abarca toda la pantalla */
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: -1;
  /* Aquí le damos el fondo de gradiente al contenedor principal */
  /* background: linear-gradient(to right, #00223e, #491a09); */
    background: linear-gradient(to right, #000000, #ac9d97);

}

#universe {
  /* El contenedor donde se renderizan las estrellas */
  width: 100%;
  height: 100%;
  position: relative;
}

#content-container {
  /* Este es el contenedor para todo tu contenido */
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 1;
  overflow-y: auto;
  color: white;
  /* Para que el texto sea visible */
}

.star0 {
  height: 1px;
  width: 1px;
  opacity: 1;
  position: absolute;
}

.star1 {
  height: 2px;
  width: 2px;
  border-radius: 50%;
  opacity: 1;
  position: absolute;
}

.star2 {
  height: 3px;
  width: 3px;
  border-radius: 50%;
  opacity: 1;
  position: absolute;
}

.star3 {
  height: 4px;
  width: 4px;
  border-radius: 50%;
  opacity: 1;
  position: absolute;
}
</style>