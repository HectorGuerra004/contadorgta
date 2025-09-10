<template>
  <aside class="aside" :class="{ 'aside--visible': isVisible }">
    <div class="aside-header">
      <h3>Tu Pedido</h3>
      <button class="close-btn" @click="$emit('close')">X</button>
    </div>
    <div class="aside-body">
      <!-- <p v-if="cartItems.length === 0">Aún no has añadido nada a tu pedido.</p> -->

      <div >
        <div v-for="item in cartItems" :key="item.id">
          <div class="cart-item">
            <!-- <div class="item-details">
              <p><b>{{ item.name }}</b></p>
              <p>Cantidad: {{ item.quantity }}</p>
            </div>
            <div class="item-actions">
              <button class="remove-item-btn" @click="remove(item.id)">Remover</button>
              <p class="item-price">Costo: {{ item.price * item.quantity }}$</p>
            </div> -->
          </div>
          <hr class="item-separator">
        </div>

        <!-- <div class="cart-total">
          <h4>Total: {{ totalPrice.toFixed(2) }}$</h4>
          <div v-if="price"> ({{ (totalPrice * price).toFixed(2) }} Bs)</div>
        </div> -->
      </div>
      <label for="">Nota:</label>
      <textarea v-model="NotaAdional" class="nota-adicional" type="text"
        placeholder="Escribe tu nota adicional aquí. Si no necesitas una, ¡disfruta de tu Cappaso!"></textarea>
      <a class="boton-enviar-pedido" :href="whatsappLink" target="_blank">
        Enviar Pedido
        <Icon name="cib:whatsapp" color="white" size="24px" />
      </a>

    </div>
  </aside>
  <div class="aside-backdrop" :class="{ 'aside-backdrop--visible': isVisible }" @click="$emit('close')"></div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';
// import { useCart } from '~/components/useCart';
// import { useDolarPrice } from '~/components/PrecioBCV.vue';

const NotaAdional = ref('');

// const { price } = useDolarPrice();
// console.log(price);

// Obtén los datos del carrito desde el composable
// const { cartItems, totalPrice, removeItem, clearCart } = useCart();

defineProps({
  isVisible: {
    type: Boolean,
    default: false
  }
});
defineEmits(['close']);

// const remove = (itemId) => {
//   removeItem(itemId);
// };

// const vaciarCarrito = () => {
//   clearCart();
//   NotaAdional.value = '';
// }

// const whatsappLink = computed(() => {
//   if (cartItems.value.length === 0) {
//     return '#'; // Devuelve un enlace vacío si no hay ítems
//   }

//   // Encabezado del mensaje
//   let message = "¡Hola! Quisiera hacer el siguiente pedido:\n\n";

//   // Desglose de cada ítem del carrito
//   cartItems.value.forEach((item, index) => {
//     message += `${index + 1}. ${item.name}\n`;
//     message += `   Cantidad: ${item.quantity}\n`;
//     message += `   Costo individual: ${item.price}$ c/u\n`;
//     message += `   Costo total: ${(item.price * item.quantity).toFixed(2)}$\n\n`;
//   });

//   // Totales
//   message += `------------------------------\n`;
//   message += `*TOTAL:* ${totalPrice.value.toFixed(2)}$\n`;
//   if (price.value) {
//     message += `*TOTAL en Bs:* ${(totalPrice.value * price.value).toFixed(2)} Bs\n\n`;
//   }
//   message += "¡Gracias!, espere la confimarcion de su pedido para realizar el pago.\n";

//   if (NotaAdional.value.trim() !== '') {
//     message += `\n*Nota adicional:* ${NotaAdional.value.trim()}\n`;
//   }

//   // Codifica el mensaje para que sea una URL válida
//   const encodedMessage = encodeURIComponent(message);
//   vaciarCarrito()
//   // Crea el enlace de WhatsApp
//   return `https://wa.me/584127548399/?text=${encodedMessage}`;
// });
</script>


<style scoped>
.aside {
  position: fixed;
  top: 0;
  right: 0;
  width: 320px;
  height: 100%;
  background-color: rgb(68, 66, 66);
  color: white;
  box-shadow: -2px 0 10px rgba(0, 0, 0, 0.2);
  transform: translateX(100%);
  /* Oculto por defecto */
  transition: transform 0.3s ease-in-out;
  z-index: 1000;
  display: flex;
  flex-direction: column;
}

.aside--visible {
  transform: translateX(0);
  /* Se hace visible */
}

.aside-backdrop {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  z-index: 150;
  opacity: 0;
  /* Oculto por defecto */
  visibility: hidden;
  transition: opacity 0.3s ease, visibility 0.3s ease;
}

.aside-backdrop--visible {
  opacity: 1;
  visibility: visible;
}

.aside-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem;
  border-bottom: 1px solid #eee;
}

.aside-body {
  padding: 1rem;
  overflow-y: auto;
}

.close-btn {
  background: none;
  border: none;
  font-size: 1.5rem;
  cursor: pointer;
  color: #666;
}

.cart-item {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  /* Alinea los elementos en la parte superior */
  margin-bottom: 20px;
}

.item-actions {
  display: flex;
  flex-direction: column;
  /* Coloca los elementos uno debajo del otro */
  align-items: flex-end;
  /* Alinea los elementos a la derecha */
}

.cart-total {
  margin-top: 20px;
  text-align: right;
  font-weight: bold;
}

.remove-item-btn {
  background: none;
  border: none;
  color: #f7a048;
  /* Un color que combine con tu diseño, por ejemplo, un naranja */
  font-size: 0.8rem;
  cursor: pointer;
  padding: 0;
  margin-top: 1.2rem;
}

.item-price {
  font-size: 1rem;
  color: #ffffff;
}

.nota-adicional {
  width: 100%;
  padding: 10px;
  margin-top: 10px;
  border: 1px solid #ccc;
  border-radius: 5px;
  box-sizing: border-box;
}

.boton-enviar-pedido {

  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  background-color: #25D366;
  /* Color verde de WhatsApp */
  color: white;
  padding: 10px 15px;
  text-decoration: none;
  border-radius: 5px;
  font-weight: bold;
  margin-top: 20px;
}
</style>