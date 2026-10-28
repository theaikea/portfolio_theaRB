<template>
  <div class="flex flex-col min-h-screen">
    <header class="m-4">
      <nav class="text-[#000000]">
        <RouterLink
          class="poppins font-extralight text-2xl fixed z-10 ml-2 hover:rotate-180 transition-none hover:font-light"
          to="/"
        >
          thea ravnsbæk bode
        </RouterLink>
      </nav>
    </header>

    <main class="flex-grow">
      <RouterView />
    </main>

    <footer class="fixed bottom-1 right-4 w-full flex justify-end">
      <nav class="text-[#000000] flex gap-6 m-4">
        <RouterLink class="font-extralight italic text-2xl hover:rotate-6 hover:font-light" to="/mystuff">
          work
        </RouterLink>
        <RouterLink class="font-extralight italic text-2xl hover:-rotate-6 hover:font-light" to="/about">
          about
        </RouterLink>
        <RouterLink class="font-extralight italic text-2xl hover:rotate-6 hover:font-light" to="/contact">
          contact
        </RouterLink>
      </nav>
    </footer>
  </div>
</template>

<script setup>
import { RouterLink, RouterView } from 'vue-router';
</script>

