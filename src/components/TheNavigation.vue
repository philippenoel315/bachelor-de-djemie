<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

defineProps({
  menuOpen: Boolean
})

const emit = defineEmits(['toggle-menu', 'navigate'])

const scrolled = ref(false)

const onScroll = () => {
  scrolled.value = window.scrollY > 24
}

onMounted(() => {
  window.addEventListener('scroll', onScroll, { passive: true })
  onScroll()
})

onUnmounted(() => {
  window.removeEventListener('scroll', onScroll)
})

const links = [
  { id: 'journee', num: '02', label: 'La Journée' },
  { id: 'programme', num: '03', label: 'Programme' },
  { id: 'infos', num: '04', label: 'À Savoir' },
  { id: 'contact', num: '05', label: 'Contact' }
]

const go = (id) => emit('navigate', id)
</script>

<template>
  <header class="nav" :class="{ 'is-scrolled': scrolled }">
    <div class="nav__inner">
      <a class="nav__logo" href="#" @click.prevent="go('hero')">
        Bachelor de <strong>Djemie</strong>
      </a>

      <nav class="nav__links" aria-label="Navigation principale">
        <a
          v-for="link in links"
          :key="link.id"
          class="nav__link"
          href="#"
          @click.prevent="go(link.id)"
        >
          {{ link.label }}
        </a>
      </nav>

      <button
        class="nav__burger"
        :class="{ 'is-open': menuOpen }"
        :aria-expanded="menuOpen"
        aria-label="Ouvrir le menu"
        @click="emit('toggle-menu')"
      >
        <span></span>
        <span></span>
        <span></span>
      </button>
    </div>

    <div
      class="nav__overlay"
      :class="{ 'is-open': menuOpen }"
      @click="emit('toggle-menu')"
    ></div>

    <aside class="nav__drawer" :class="{ 'is-open': menuOpen }">
      <a
        v-for="link in links"
        :key="link.id"
        href="#"
        @click.prevent="go(link.id)"
      >
        <span>— {{ link.num }}</span>
        {{ link.label }}
      </a>
    </aside>
  </header>
</template>
