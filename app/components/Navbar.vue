<template>
  <nav class="navbar" :class="{ 'scrolled': isScrolled }">
    <div class="navbar-left">
      <NuxtLink to="/" class="logo" @click="closeMobileMenu">
        <img src="#" alt="Logo de la Empresa" />
      </NuxtLink>
    </div>

    <ul class="navbar-center" :class="{ 'show-mobile-menu': isMobileMenuOpen }">
      <li>
        <a href="#menu" class="nav-link" @click="closeMobileMenu">Menú</a>
      </li>
      <li>
        <a href="#ubicacion" class="nav-link" @click="closeMobileMenu">Ubícanos</a>
      </li>
    </ul>

    <div class="navbar-right">
      <button class="order-icon" @click="emit('toggle-aside')">
        <Icon name="material-symbols:delivery-truck-speed" color="white" size="32px" />
        <span class="cart-count"></span>

      </button>
    </div>

    <button :class="{ 'hamburger-menu': true, 'active': isMobileMenuOpen }" @click="toggleMobileMenu"
      aria-label="Toggle navigation">
      <span class="bar"></span>
      <span class="bar"></span>
      <span class="bar"></span>
    </button>
  </nav>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
// import { useCart } from '~/components/useCart.vue';

// const { totalItems } = useCart();
const isMobileMenuOpen = ref(false);
const isScrolled = ref(false);

const emit = defineEmits(['toggle-aside']);

const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value;
};

const closeMobileMenu = () => {
  isMobileMenuOpen.value = false;
};

const handleScroll = () => {
  const scrollTop = window.scrollY;
  isScrolled.value = scrollTop > 10;
};

onMounted(() => {
  window.addEventListener('scroll', handleScroll);
  handleScroll();
});

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll);
});
</script>

<style scoped>
/* Estilos generales */
* {
  box-sizing: border-box;
}

.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 2rem;
  color: white;
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  background-color: transparent;
  box-shadow: none;
  z-index: 1000;
  /* transition: background-color 0.3s ease, box-shadow 0.3s ease; */
  margin-bottom: 1rem;
}

/* Estilo cuando se hace scroll */
.navbar.scrolled {
  background-color: rgba(51, 51, 51, 50%);
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.navbar-left,
.navbar-right {
  flex: 1;
}

.navbar-center {
  flex: 2;
  display: flex;
  justify-content: center;
  list-style: none;
  margin: 0;
  padding: 0;
  gap: 2rem;
  transition: all 0.3s ease;
}

.navbar-right {
  display: flex;
  justify-content: flex-end;
}

.logo img {
  height: 40px;
}

.nav-link {
  color: white;
  text-decoration: none;
  font-weight: bold;
  transition: color 0.3s ease;
}

.nav-link:hover {
  color: #ff9900;
}

.order-icon {
  position: relative;
  background: none;
  border: none;
  color: white;
  cursor: pointer;
  padding: 0;
}

.order-icon svg {
  width: 28px;
  height: 28px;
  transition: transform 0.3s ease;
}

.order-icon:hover svg {
  transform: scale(1.1);
  color: #ff9900;
}

/* --- Estilos del menú de hamburguesa --- */
.hamburger-menu {
  display: none;
  background: transparent;
  border: none;
  cursor: pointer;
  padding: 0;
  width: 30px;
  height: 17px;
  flex-direction: column;
  justify-content: space-between;
  z-index: 101;
}

.hamburger-menu .bar {
  display: block;
  width: 100%;
  height: 3px;
  background-color: white;
  transition: all 0.3s ease-in-out;
}

.hamburger-menu.active .bar:nth-child(1) {
  transform: translateY(7px) rotate(45deg);
}

.hamburger-menu.active .bar:nth-child(2) {
  opacity: 0;
}

.hamburger-menu.active .bar:nth-child(3) {
  transform: translateY(-7px) rotate(-45deg);
}

/* --- Media query para móviles --- */
@media (max-width: 768px) {
  .navbar {
    background-color: transparent;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
    flex-wrap: wrap;
    justify-content: space-between;
    padding: 1rem 2rem;
  }

  .navbar-left {
    flex-grow: 1;
  }

  .navbar-center {
    position: fixed;
    top: 0;
    right: -100%;
    /* Oculto por defecto */
    width: 70%;
    max-width: 300px;
    height: 100vh;
    background-color: #333;
    flex-direction: column;
    justify-content: flex-start;
    align-items: center;
    padding-top: 80px;
    transition: right 0.3s ease-in-out;
    z-index: 99;
    box-shadow: -2px 0 5px rgba(0, 0, 0, 0.2);
  }

  .navbar-center.show-mobile-menu {
    right: 0;
    /* Se hace visible */
  }

  .navbar-right {
    display: flex;
    /* Se muestra siempre en la barra superior */
    justify-content: flex-end;
  }

  .hamburger-menu {
    display: flex;
    position: static;
    margin-left: 1rem;
    /* Espacio entre el botón y el icono de pedido */
  }

  /* Ajustes de los enlaces en el menú móvil */
  .navbar-center li {
    margin: 15px 0;
  }
}

.cart-count {
  position: absolute;
  top: -8px;
  right: -8px;
  background-color: #ff4500;
  color: white;
  border-radius: 50%;
  width: 20px;
  height: 20px;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 0.8rem;
  font-weight: bold;
}
</style>