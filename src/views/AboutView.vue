<template>
    <div>
        <h1>Matricula Cliente</h1>
        <AboutComponent />
    </div>
</template>
 
<script>
import AboutComponent from '@/components/AboutComponent.vue';
import { obtenerTokenFacade } from '@/client/oauth';
 
export default {
    components: {
        AboutComponent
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
 
<style scoped>
h1 {
    text-align: center;
    color: #333;
    margin-bottom: 30px;
}
</style>