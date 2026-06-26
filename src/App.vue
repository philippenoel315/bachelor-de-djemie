<script setup>
import { ref, provide } from 'vue'
import TheNavigation from './components/TheNavigation.vue'
import HeroSection from './components/HeroSection.vue'
import LaJournee from './components/LaJournee.vue'
import Programmation from './components/Programmation.vue'
import InfosPratiques from './components/InfosPratiques.vue'
import ContactSection from './components/ContactSection.vue'
import FooterSection from './components/FooterSection.vue'

const mobileMenuOpen = ref(false)

const scrollToSection = (id) => {
  const el = document.getElementById(id)
  if (!el) return
  const offset = 72
  const top = el.getBoundingClientRect().top + window.pageYOffset - offset
  window.scrollTo({ top, behavior: 'smooth' })
  mobileMenuOpen.value = false
}

provide('scrollToSection', scrollToSection)
</script>

<template>
  <TheNavigation
    :menu-open="mobileMenuOpen"
    @toggle-menu="mobileMenuOpen = !mobileMenuOpen"
    @navigate="scrollToSection"
  />
  <main>
    <HeroSection />
    <LaJournee />
    <Programmation />
    <InfosPratiques />
    <ContactSection />
  </main>
  <FooterSection />
</template>
