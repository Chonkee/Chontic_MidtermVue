<template>
  <div>
    <h1>
      Sound Finder
    </h1>

    <form @submit.prevent="fetchSound">
      <input
      id="soundId"
      type="number"
      v-model="music"
      min="1"
      required
      placeholder="Enter sound Id..."
      />

      <input
      type="text"
      v-model="name"
      min="3"
      placeholder="Enter sound name...">
      <button type="submit">
        Search
      </button>
    </form>

    <div v-if="loading">Fetching sound....</div>
    <div v-if="error" style="color: red"> {{ error }}</div>

    <div v-if="sound && !loading">
      <h3>Sound Details</h3>
      <p><strong>Name:</strong> {{ sound.name }}</p>
      <p><strong>Type:</strong> {{ sound.type }}</p>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const soundId = ref('')
const sound = ref(null)
const loading = ref(false)
const error = ref('')

async function fetchSound() {
error.value = ''
sound.value = ''
loading.value = true

try {
  const response = await fetch(`https://freesound.org/apiv2/sounds/${soundId.value}`)

  if (!response.ok) {
    throw new Error('Sound not found')
  }

  sound.value = await response.json()
} catch(err) {
  error.value = err.messsage
} finally {
  loading.value = false
}
}
</script>
