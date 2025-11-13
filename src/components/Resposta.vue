<script setup>
    const pops = defineProps(['EstadoR'])
</script>
<template>
    <div class="container mt-4 bg-light rounded-3 col-4 text-center p-3">
        <p v-if="pops.EstadoR !== null"><strong>Resultado:</strong> {{ pops.EstadoR }}</p>
    </div>
</template>