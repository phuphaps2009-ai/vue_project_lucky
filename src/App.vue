<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
<<<<<<< HEAD
  <v-app>
    <v-app-bar elevation="2" class="app-bar">
      <v-container fluid class="d-flex align-center">
        <v-app-bar-title class="flex-0-0 mr-8">
          My App
        </v-app-bar-title>

        <div class="d-flex align-center ga-5">
          <RouterLink to="/">หน้าแรก</RouterLink>
          <RouterLink to="/about">เกี่ยวกับ</RouterLink>
          <RouterLink to="/contact">ติดต่อเรา</RouterLink>
        </div>

        <div class="d-flex align-center ga-5 ml-auto">
          <v-btn to="/login" variant="text">เข้าสู่ระบบ</v-btn>
          <v-btn to="/register" color="primary">ลงทะเบียน</v-btn>
        </div>
      </v-container>
    </v-app-bar>

    <v-main>
      <RouterView />
    </v-main>
  </v-app>
=======
  <h1>kai!</h1>
  <p>
    Visit <a href="https://vuejs.org/" target="_blank" rel="noopener">vuejs.org</a> to read the
    documentation
  </p>
>>>>>>> 59c33f316bdfcba14c5711c8e1aec0ad620c5dfa
</template>

<style scoped>
a {
  text-decoration: none;
  color: #333;
}

a:hover {
  color: #ffffff;
}

.router-link-active {
  color: #ffffff;
  font-weight: bold;
  background-color: #aad0e7;
  border-radius: 5px;
}
.app-bar{
  background-color: #99bde2;
}

</style>