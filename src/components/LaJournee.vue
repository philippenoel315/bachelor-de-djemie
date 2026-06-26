<script setup>
import { onMounted, ref } from 'vue'

const rows = [
  {
    time: '9h',
    label: 'Chapitre I',
    title: 'Golf',
    desc: 'Départ matinal à Stoneham ou Mont Tourbillon. Paul, Chris et Thier nous attendent déjà sur le parcours — surprise pour Jamie.'
  },
  {
    time: '14h',
    label: 'Chapitre II',
    title: 'Pool party chez Sam',
    desc: 'Cigares, whisky, steaks sur le BBQ. Vous apportez ce qui vous fait plaisir, on divise les frais en gang.'
  },
  {
    time: '17h45',
    label: 'Chapitre III',
    title: 'Départ vers le port',
    desc: 'Convoi d\'Uber direction le bassin Louise. On part d\'avance — pas question de manquer le bateau.'
  },
  {
    time: '19h',
    label: 'Chapitre IV',
    title: 'Croisière Louis Joliette',
    desc: 'Deux heures sur le Saint-Laurent. Les billets sont déjà achetés. La brosse commence officiellement en gang.'
  },
  {
    time: '21h',
    label: 'Chapitre V',
    title: 'Bars & clubs',
    desc: 'Le Vieux-Québec et la Grande Allée. Sélection des spots à confirmer — restez à l\'affût.'
  },
  {
    time: '1h',
    label: 'Chapitre VI',
    title: 'Dernier verre',
    desc: 'Fin de soirée, retour à la maison ou prolongation pour les plus vaillants. À vos risques.'
  }
]

const itemsRef = ref([])

onMounted(() => {
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry, i) => {
        if (entry.isIntersecting) {
          const idx = Number(entry.target.dataset.idx || 0)
          setTimeout(() => entry.target.classList.add('is-visible'), idx * 90)
          observer.unobserve(entry.target)
        }
      })
    },
    { threshold: 0.2 }
  )

  itemsRef.value.forEach((el) => el && observer.observe(el))
})
</script>

<template>
  <section id="journee" class="section journee">
    <div class="journee__header">
      <p class="eyebrow">— 02 / Le déroulement</p>
      <h2>La Journée</h2>
      <p class="journee__intro">
        Six rendez-vous, du tee de départ au dernier toast. Chacun à son rythme,
        mais personne ne manque le bateau.
      </p>
    </div>

    <div class="timeline">
      <div
        v-for="(row, i) in rows"
        :key="row.time"
        ref="itemsRef"
        :data-idx="i"
        class="timeline__row fade-in-up"
      >
        <div>
          <span class="timeline__time">{{ row.time }}</span>
        </div>
        <div class="timeline__body">
          <span class="timeline__label">{{ row.label }}</span>
          <h3 class="timeline__title">{{ row.title }}</h3>
          <p class="timeline__desc">{{ row.desc }}</p>
        </div>
        <div class="timeline__index">— 0{{ i + 1 }}</div>
      </div>
    </div>
  </section>
</template>
