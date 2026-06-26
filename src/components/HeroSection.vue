<script setup>
import { inject } from 'vue'

const scrollToSection = inject('scrollToSection')
</script>

<template>
  <section id="hero" class="hero">
    <span class="hero__watermark" aria-hidden="true">01</span>

    <div class="hero__inner">
      <div>
        <p class="hero__eyebrow">— 01 / Une journée. Une légende.</p>
        <h1 class="hero__title">
          Bachelor<br />
          de <em>Djemie</em>
        </h1>
        <p class="hero__subtitle">
          Une journée mémorable pour Jamie — du tee de Stoneham jusqu'aux petites heures du Vieux-Québec.
        </p>

        <div class="hero__cta-row">
          <button class="btn" @click="scrollToSection('contact')">
            Nous contacter
          </button>
          <span class="hero__cta-hint">Six chapitres · une seule nuit</span>
        </div>
      </div>

      <div class="hero__meta">
        <div class="hero__meta-row">
          <span class="hero__meta-label">Date</span>
          <span class="hero__meta-value">[À confirmer]</span>
        </div>
        <div class="hero__meta-row">
          <span class="hero__meta-label">Lieu</span>
          <span class="hero__meta-value">Québec, QC</span>
        </div>
        <div class="hero__meta-row">
          <span class="hero__meta-label">Pour</span>
          <span class="hero__meta-value">Jamie & ses amis</span>
        </div>
      </div>
    </div>
  </section>
</template>
