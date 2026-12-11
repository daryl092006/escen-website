<script setup>
const { $axios } = useNuxtApp()
const popup = ref(null)
const dialog = ref(null)
const controller = new AbortController()
let dismissalKey = ''
onMounted(async () => {
  try {
    const { data } = await $axios.get('/public/popup', { signal: controller.signal })
    if (!data?.id || controller.signal.aborted) return
    dismissalKey = 'escen-popup-' + data.id + '-' + data.version
    try { if (sessionStorage.getItem(dismissalKey)) return } catch { /* Stockage facultatif. */ }
    popup.value = data
    await nextTick()
    dialog.value?.showModal()
  } catch { /* Le site reste consultable lorsque le service éditorial est indisponible. */ }
})
onBeforeUnmount(() => controller.abort())
function dismiss() {
  try { sessionStorage.setItem(dismissalKey, '1') } catch { /* Stockage facultatif. */ }
  dialog.value?.close()
}
</script>

<template>
  <dialog v-if="popup" ref="dialog" class="website-popup" aria-labelledby="website-popup-title" @cancel.prevent="dismiss">
    <button type="button" autofocus class="website-popup-close" @click="dismiss">Fermer</button>
    <h2 id="website-popup-title">{{ popup.title }}</h2>
    <img v-if="popup.poster" :src="popup.poster" alt="">
    <p>{{ popup.message }}</p>
    <a v-if="popup.button_label && /^https:\/\//.test(popup.button_url)" :href="popup.button_url" @click="dismiss">{{ popup.button_label }}</a>
  </dialog>
</template>

<style scoped>
.website-popup { margin: auto; width: min(32rem, 92vw); max-height: 88dvh; overflow: auto; padding: 1.5rem; background: white; color: #17263a; }
.website-popup::backdrop { background: rgb(15 23 42 / 60%); }
.website-popup-close { display: block; margin-inline-start: auto; cursor: pointer; }
.website-popup h2 { font-size: 1.5rem; font-weight: 700; }
.website-popup img { display: block; max-width: 100%; max-height: 50dvh; margin: 1rem auto; object-fit: contain; }
.website-popup p { white-space: pre-line; overflow-wrap: anywhere; margin-block: 1rem; }
.website-popup a { text-decoration: underline; }
</style>
