<script setup>
  import { reactive } from 'vue';
  import Cabecalho from './components/Cabecalho.vue';
  import Calcular from './components/Calcular.vue';
  import Resposta from './components/Resposta.vue';

  const estado = reactive({
    numeroA: 0,
    numeroB: 0,
    produto: 'mai+s',
    resposta: 0
  })

  function atualizarNumeroA(evento) {
    estado.numeroA = Number(evento.target.value)
    calcular()
  }
  function atualizarNumeroB(evento) {
    estado.numeroB = Number(evento.target.value)
    calcular()
  }
  function atualizarProduto(evento) {
    estado.produto = evento.target.value
    calcular()
  }

  function calcular() {
    const { numeroA, numeroB, produto } = estado

    switch (produto) {
      case 'div/i':
        return estado.resposta = numeroB !== 0 ? numeroA / numeroB : 'Erro (divisão por 0)'
      case 'mult*i':
        return estado.resposta = numeroA * numeroB
      case 'meno-s':
        return estado.resposta = numeroA - numeroB
      default:
        return estado.resposta = numeroA + numeroB
    }
  }
</script>

<template>
  <Cabecalho />

  <Calcular :EstadoA="estado.numeroA" :AtuaA="atualizarNumeroA" :EstadoB="estado.numeroB" :AtuaB="atualizarNumeroB" :EstadoP="estado.produto" :AtuaP="atualizarProduto" />

  <Resposta :EstadoR="estado.resposta" />
</template>

<style scoped>

</style>
