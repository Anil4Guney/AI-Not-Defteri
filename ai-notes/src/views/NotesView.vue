<template>
  <div class="p-6">
    <h1 class="text-3xl font-bold mb-4">📝 AI Not Defteri</h1>

    <div class="flex gap-2 mb-3">
      <InputText v-model="newNote" placeholder="Yeni not ekle..." class="w-full" />
      <Button label="Ekle" icon="pi pi-plus" @click="addNote" />
    </div>

    <div v-if="notes.length === 0">Henüz not yok 🙃</div>
    <ul>
      <li v-for="(note, index) in notes" :key="index" class="mb-2 flex justify-between items-center">
        <span>{{ note }}</span>
        <Button icon="pi pi-trash" severity="danger" text @click="deleteNote(index)" />
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import InputText from 'primevue/inputtext'
import Button from 'primevue/button'

const newNote = ref('')
const notes = ref([])

function addNote() {
  if (newNote.value.trim()) {
    notes.value.push(newNote.value.trim())
    newNote.value = ''
  }
}

function deleteNote(index) {
  notes.value.splice(index, 1)
}
</script>

<style>
ul {
  list-style: none;
  padding: 0;
}
</style>
