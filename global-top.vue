<template>
  <img
    v-if="$slidev.nav.currentLayout !== 'section' && $slidev.nav.currentLayout !== 'image' && $slidev.nav.currentPage > 1"
    src="/nitro-logo.svg"
    class="absolute bottom-4 right-4 h-12 opacity-30 z-50"
    alt="Nitro"
  />
</template>
