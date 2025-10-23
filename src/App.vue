<template>
  <div class="text-center mt-5">
    <h3 class="text-primary fw-bold">
      🎵 Music Playlist Manager
    </h3>

    <div class="mt-3">
      <router-link to="/" class="btn btn-outline-primary me-2">Home</router-link>
      <router-link to="/about" class="btn btn-outline-success">About</router-link>
    </div>

    <router-view class="mt-4"></router-view>
  </div>
</template>
