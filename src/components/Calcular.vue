<script setup>
    const pops = defineProps(['EstadoA', 'AtuaA', 'EstadoB', 'AtuaB', 'EstadoP', 'AtuaP'])
</script>
<template>
    <div class="row align-items-center mt-4 justify-content-center">
        <div class="col-3">
            <input :value="pops.EstadoA" @keyup="pops.AtuaA" type="number" class="form-control text-center" />
        </div>
        <div class="col-2">
            <select :value="pops.EstadoP" @change="pops.AtuaP" class="form-control text-center">
                <option value="mai+s">+</option>
                <option value="meno-s">-</option>
                <option value="mult*i">*</option>
                <option value="div/i">/</option>
            </select>
        </div>
        <div class="col-3">
            <input :value="pops.EstadoB" @keyup="pops.AtuaB" type="number" class="form-control text-center" />
        </div>
    </div>
</template>