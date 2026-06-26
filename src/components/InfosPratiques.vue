<script setup>
import { onMounted, ref } from 'vue'

const infos = [
  {
    num: '01',
    title: 'Apportez vos essentiels.',
    body: 'Cigares, whisky, steaks — ce qui vous fait plaisir pour la pool party.'
  },
  {
    num: '02',
    title: 'On splitte également.',
    body: 'Les frais de la journée se divisent en gang. Aucune complication.'
  },
  {
    num: '03',
    title: 'Arrivez d\'avance pour le bateau.',
    body: 'Embarquement Louis Joliette à 18h45. Pas de retardataires.'
  },
  {
    num: '04',
    title: 'Code vestimentaire.',
    body: 'Décontracté le jour, un peu plus soigné pour la soirée.'
  }
]

const lieux = [
  { num: '①', name: 'Stoneham ou Mont Tourbillon', detail: 'Parcours du matin — à confirmer.' },
  { num: '②', name: 'Chez Sam', detail: 'Pool party, cigares et BBQ.' },
  { num: '③', name: 'Louis Joliette', detail: 'Croisière du Saint-Laurent · 19h.' },
  { num: '④', name: 'Vieux-Québec & Grande Allée', detail: 'Bars et clubs en soirée.' }
]

const leftRef = ref(null)
const rightRef = ref(null)

onMounted(() => {
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add('is-visible')
          observer.unobserve(entry.target)
        }
      })
    },
    { threshold: 0.15 }
  )
  if (leftRef.value) observer.observe(leftRef.value)
  if (rightRef.value) observer.observe(rightRef.value)
})
</script>

<template>
  <section id="infos" class="section infos">
    <div class="container">
      <span class="section__numeral" aria-hidden="true">04</span>
      <div class="infos__grid">
        <div ref="leftRef" class="infos__left fade-in-up">
          <p class="eyebrow">— 04 / À savoir</p>
          <h2>Ce qu'il<br />faut savoir.</h2>
          <ul class="infos__list">
            <li v-for="info in infos" :key="info.num" class="infos__item">
              <span class="infos__num">{{ info.num }}</span>
              <span>
                <strong>{{ info.title }}</strong>
                {{ info.body }}
              </span>
            </li>
          </ul>
        </div>

        <div ref="rightRef" class="infos__right fade-in-up">
          <p class="eyebrow">— Itinéraire</p>
          <h3>Les lieux<br />de la journée.</h3>
          <div class="lieux">
            <div v-for="lieu in lieux" :key="lieu.name" class="lieu">
              <span class="lieu__num">{{ lieu.num }}</span>
              <div>
                <div class="lieu__name">{{ lieu.name }}</div>
                <div class="lieu__detail">{{ lieu.detail }}</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
