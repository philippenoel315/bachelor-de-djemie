<script setup>
import { ref, onMounted } from 'vue'

const form = ref({ nom: '', courriel: '', message: '' })
const error = ref('')

const emailValid = (v) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v)

const submit = (e) => {
  e.preventDefault()
  const { nom, courriel, message } = form.value
  if (!nom.trim() || !courriel.trim() || !message.trim()) {
    error.value = 'Veuillez remplir tous les champs.'
    return
  }
  if (!emailValid(courriel)) {
    error.value = 'Adresse courriel non valide.'
    return
  }
  error.value = ''
  const to = 'philippe.noel.49@hotmail.com'
  const subject = encodeURIComponent('Bachelor de Djemie - Question')
  const body = encodeURIComponent(
    `De : ${nom} (${courriel})\n\n${message}`
  )
  window.location.href = `mailto:${to}?subject=${subject}&body=${body}`
}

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
  <section id="contact" class="section section--surface">
    <div class="container">
      <span class="section__numeral" aria-hidden="true">05</span>
      <div class="section-heading">
        <p class="eyebrow">— 05 / Contact</p>
        <h2>Un mot,<br />une question.</h2>
      </div>

      <div class="contact__grid">
        <form ref="leftRef" class="form fade-in-up" @submit="submit" novalidate>
          <div class="form__field">
            <label class="form__label" for="nom">Nom</label>
            <input
              id="nom"
              v-model="form.nom"
              class="form__input"
              type="text"
              placeholder="Votre nom"
              required
              autocomplete="name"
            />
          </div>
          <div class="form__field">
            <label class="form__label" for="courriel">Courriel</label>
            <input
              id="courriel"
              v-model="form.courriel"
              class="form__input"
              type="email"
              placeholder="Votre courriel"
              required
              autocomplete="email"
            />
          </div>
          <div class="form__field">
            <label class="form__label" for="message">Message</label>
            <textarea
              id="message"
              v-model="form.message"
              class="form__textarea"
              placeholder="Votre message"
              required
            ></textarea>
          </div>

          <div v-if="error" class="form__error" role="alert">{{ error }}</div>

          <div class="form__actions">
            <button type="submit" class="btn btn--solid">Nous contacter</button>
          </div>
        </form>

        <aside ref="rightRef" class="note fade-in-up">
          <p class="note__lead">
            « Des questions sur la journée ? Écris-nous directement — on garde la
            ligne ouverte jusqu'à la dernière minute. »
          </p>
          <p class="note__body">
            Logistique, surprise, contribution à la cagnotte : tout passe par ici.
            On répond rapidement.
          </p>
          <a
            class="note__email"
            href="mailto:philippe.noel.49@hotmail.com?subject=Bachelor%20de%20Djemie%20-%20Question"
          >
            philippe.noel.49@hotmail.com
          </a>
          <p class="note__sig">— L'équipe d'organisation</p>
        </aside>
      </div>
    </div>
  </section>
</template>
