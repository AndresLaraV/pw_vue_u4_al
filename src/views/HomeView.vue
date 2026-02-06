<template>
  <div class="home">
    <img alt="Vue logo" src="../assets/logo.png">
    <HelloWorld msg="Welcome to Your Vue.js App"/>
  </div>
</template>

<script>
// @ is an alias to /src
import HelloWorld from '@/components/HelloWorld.vue'
import { obtenerTokenFacade } from '@/client/oauth'

export default {
  name: 'HomeView',
  components: {
    HelloWorld
  },
  async mounted() {
    try {
      const token = await obtenerTokenFacade()
      localStorage.setItem('token', token)
    } catch (error) {
      console.error('Error al obtener el token:', error)
    }
  }
}
</script>
