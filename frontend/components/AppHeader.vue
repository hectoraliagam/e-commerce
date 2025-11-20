<script setup lang='ts'>
const value = ref("")
const open = ref(false)
</script>

<template>
  <header class="h-fit">
    <nav>
      <ul class="bg-old-neutral-600 p-2.5 flex justify-end gap-5">
        <li class="item-store">Tienda 1</li>
        <li class="item-store">Tienda 2</li>
        <li class="item-store">Tienda 3</li>
        <li class="item-store">Tienda 4</li>
        <li class="item-store">Tienda 5</li>
        <li class="item-store">Tienda 6</li>
        <li class="item-store">Tienda 7</li>
        <li class="item-store">Tienda 8</li>
      </ul>
    </nav>
    <nav>
      <ul class="flex items-center gap-4">
        <div class="flex">
          <Icon 
            name="material-symbols:store-rounded" 
            class="w-16 h-16 bg-gradient-to-tl from-teal-600 via-teal-300 to-teal-600" 
          />
          <h1 class="before:content-['MyStore'] font-serif text-3xl self-center text-teal-900 dark:text-teal-100" />
        </div>
        <UInput 
          v-model="value" 
          placeholder="¡Hola! ¿Qué estás buscando hoy?" 
          color="neutral" 
          variant="subtle" 
          trailing-icon="material-symbols:search-rounded"
          size="md"
          class="min-w-1/4"
        />
        <UButton variant="solid" class="bg-teal-500 hover:bg-teal-400" @click="open = true">
          <p>Delivery Programado</p>
        </UButton>
        <UModal v-model:open="open" :ui="{ content: 'max-w-1/3', header: 'bg-teal-500 rounded-t-lg', body: '' }" >
          <template #header>
            <div class="text-white text-center w-full flex justify-between">
              <p class="font-semibold">Nos encanta poder atenderte en MyStore online</p>
              <UButton icon="material-symbols:cancel" size="xl" variant="link" class="h-5 w-5 justify-center self-center text-teal-100 hover:text-teal-50" @click="open = false" />
            </div>
          </template>
          <template #body>
            <div class="bg-white p-6 text-center">
              <p class="text-teal-500 font-bold">¡Personaliza tu entrega!</p>
              <p>Selecciona el método de envio que prefieras</p>
              <div class="bg-teal-50 w-9/16 shadow-2xl rounded-full inline-block text-center py-6 mt-4">
                <Icon name="material-symbols:delivery-truck-bolt-rounded" class="w-16 h-16" />
                <p class="text-sm font-bold pb-1">Delivery programado</p>
                <p class="text-xs px-6 pb-4">Envíos a partir de 2h productos ilimitados</p>
              </div>
            </div>
          </template>
        </UModal>
        <li>Entregas</li>
        <li>Pedidos</li>
        <ButtonColorMode />
        <li>Login</li>
        <li>Carrito</li>
      </ul>
    </nav>
  </header>
</template>

<style>
@reference "tailwindcss";

.item-store {
  @apply text-zinc-50 text-xs
}
</style>
