<script setup>
import { onMounted, ref } from 'vue'

const columns = [
  {
    glyph: '☼',
    period: 'Matin',
    title: 'Tee de départ',
    items: [
      { lead: 'Golf à Stoneham ou Mont Tourbillon.', detail: 'Le choix final dépend de la météo et des dispos.' },
      { lead: 'Paul T., Chris et Thier sur place.', detail: 'Une surprise pour Jamie — ils nous attendent au club.' },
      { lead: 'Option pour Vo, Cumz et Geof.', detail: 'À confirmer selon l\'horaire de chacun.' }
    ]
  },
  {
    glyph: '☆',
    period: 'Après-midi',
    title: 'Pool party chez Sam',
    items: [
      { lead: 'Cigares, whisky, BBQ.', detail: 'Apportez vos cigares préférés, votre bouteille, ou vos steaks.' },
      { lead: 'On splitte également.', detail: 'Tout le monde contribue — addition équitable en fin de journée.' },
      { lead: 'Détente avant le bateau.', detail: 'Piscine, transats, soleil. Le calme avant la tempête.' }
    ]
  },
  {
    glyph: '☾',
    period: 'Soirée',
    title: 'Bateau & Vieux-Québec',
    items: [
      { lead: 'Croisière Louis Joliette · 2h.', detail: 'Billets déjà payés. Embarquement 18h45 — soyez d\'avance.' },
      { lead: 'Bars & clubs du centre-ville.', detail: 'La sélection est en cours — les meilleurs spots du Vieux.' },
      { lead: 'Dernier verre vers 1h.', detail: 'Pour ceux qui tiennent encore debout.' }
    ]
  }
]

const colsRef = ref([])

onMounted(() => {
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          const idx = Number(entry.target.dataset.idx || 0)
          setTimeout(() => entry.target.classList.add('is-visible'), idx * 120)
          observer.unobserve(entry.target)
        }
      })
    },
    { threshold: 0.15 }
  )
  colsRef.value.forEach((el) => el && observer.observe(el))
})
</script>

<template>
  <section id="programme" class="section section--surface programme">
    <div class="container">
      <span class="section__numeral" aria-hidden="true">03</span>
      <div class="section-heading">
        <p class="eyebrow">— 03 / Programme détaillé</p>
        <h2>Trois moments,<br />une seule trajectoire.</h2>
      </div>

      <div class="programme__grid">
        <div
          v-for="(col, i) in columns"
          :key="col.period"
          ref="colsRef"
          :data-idx="i"
          class="programme__col fade-in-up"
        >
          <span class="programme__glyph" aria-hidden="true">{{ col.glyph }}</span>
          <span class="programme__period">{{ col.period }}</span>
          <h3 class="programme__title">{{ col.title }}</h3>
          <ul class="programme__list">
            <li v-for="item in col.items" :key="item.lead" class="programme__item">
              <span class="programme__bullet">—</span>
              <span>
                <strong>{{ item.lead }}</strong>
                <br />
                {{ item.detail }}
              </span>
            </li>
          </ul>
        </div>
      </div>
    </div>
  </section>
</template>
