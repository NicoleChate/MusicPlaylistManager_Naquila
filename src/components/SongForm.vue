<template>
  <form @submit.prevent="submitForm" class="mb-3">
    <div class="row">
      <div class="col-md-5">
        <input v-model="title" class="form-control" placeholder="Song Title" />
      </div>
      <div class="col-md-5">
        <input v-model="artist" class="form-control" placeholder="Artist" />
      </div>
      <div class="col-md-2">
        <button class="btn btn-primary w-100">Add</button>
      </div>
    </div>
  </form>
</template>

<script>
export default {
  emits: ['add-song'],
  data() {
    return { title: '', artist: '' }
  },
  methods: {
    submitForm() {
      if (this.title && this.artist) {
        this.$emit('add-song', { title: this.title, artist: this.artist })
        this.title = ''
        this.artist = ''
      }
    },
  },
}
</script>
