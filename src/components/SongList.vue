<template>
  <ul class="list-group">
    <li
      v-for="(s, i) in songs"
      :key="i"
      class="list-group-item d-flex justify-content-between align-items-center"
      :class="{ 'list-group-item-success': s.title.length > 5 }"
    >
      {{ s.title }} - {{ s.artist }}
      <div>
        <button class="btn btn-warning btn-sm me-1" @click="startEdit(i, s)">Edit</button>
        <button class="btn btn-danger btn-sm" @click="$emit('delete-song', i)">Delete</button>
      </div>
    </li>

    <div v-if="editing !== null" class="mt-3">
      <input v-model="editTitle" class="form-control mb-1" placeholder="New Title" />
      <input v-model="editArtist" class="form-control mb-1" placeholder="New Artist" />
      <button class="btn btn-success btn-sm" @click="saveEdit">Save</button>
    </div>
  </ul>
</template>

<script setup>
import { ref } from 'vue'
const props = defineProps(['songs'])
const emit = defineEmits(['delete-song', 'edit-song'])
const editing = ref(null)
const editTitle = ref('')
const editArtist = ref('')

const startEdit = (i, song) => {
  editing.value = i
  editTitle.value = song.title
  editArtist.value = song.artist
}

const saveEdit = () => {
  emit('edit-song', editing.value, { title: editTitle.value, artist: editArtist.value })
  editing.value = null
}
</script>
<style scoped>

</style>