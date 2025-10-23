
<template>
  <div>
   
    <h4>Welcome to the Home Page</h4>
    <p>Manage your favorite songs below!</p>

    <song-form @add-song="addSong" />
    <song-list
      :songs="songs"
      @delete-song="deleteSong"
      @edit-song="editSong"
    />

    <button class="btn btn-info mt-3" @click="fetchSong">
      Fetch Random Song
    </button>

    <div v-if="apiSong" class="alert alert-success mt-3">
      🎧 {{ apiSong.title }} by {{ apiSong.artist }}
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import SongForm from '../components/SongForm.vue'
import SongList from '../components/SongList.vue'

const songs = ref(JSON.parse(localStorage.getItem('songs')) || [])
const apiSong = ref(null)

const save = () => localStorage.setItem('songs', JSON.stringify(songs.value))

const addSong = (s) => {
  songs.value.push(s)
  save()
}

const deleteSong = (i) => {
  songs.value.splice(i, 1)
  save()
}

const editSong = (i, newData) => {
  songs.value[i] = newData
  save()
}

const fetchSong = async () => {
  const res = await fetch('https://jsonplaceholder.typicode.com/posts/1')
  const data = await res.json()
  apiSong.value = { title: data.title, artist: 'Unknown Artist' }
}
</script>

