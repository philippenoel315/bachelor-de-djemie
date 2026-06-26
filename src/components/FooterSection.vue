<script setup>
import { computed } from 'vue'

const year = computed(() => new Date().getFullYear())
</script>

<template>
  <footer class="footer">
    <div class="footer__rule" aria-hidden="true"></div>
    <p class="footer__brand">Bachelor de Djemie</p>
    <p class="footer__location">Québec</p>
    <p class="footer__copyright">© {{ year }} — Une journée pour Jamie.</p>
  </footer>
</template>
