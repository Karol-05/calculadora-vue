<script setup>
import { ref, computed } from 'vue'

const numero1 = ref(0)
const numero2 = ref(0)
const operacao = ref('+')

const resultado = computed(() => {
  switch (operacao.value) {
    case '+':
      return Number(numero1.value) + Number(numero2.value)

    case '-':
      return Number(numero1.value) - Number(numero2.value)

    case '*':
      return Number(numero1.value) * Number(numero2.value)

    case '/':
      return Number(numero1.value) / Number(numero2.value)

    default:
      return 0
  }
})
</script>

<template>
  <div class="container">
    <h1>Calculadora Aritmética</h1>

    <input
      type="number"
      v-model="numero1"
      placeholder="Primeiro número"
    />

    <select v-model="operacao">
      <option value="+">Soma</option>
      <option value="-">Subtração</option>
      <option value="*">Multiplicação</option>
      <option value="/">Divisão</option>
    </select>

    <input
      type="number"
      v-model="numero2"
      placeholder="Segundo número"
    />

    <h2>Resultado: {{ resultado }}</h2>
  </div>
</template>

<style scoped>
.container {
  max-width: 400px;
  margin: 50px auto;
  text-align: center;
  font-family: Arial, Helvetica, sans-serif;
}

input,
select {
  width: 100%;
  padding: 10px;
  margin-bottom: 16px;
  font-size: 18px;
}

h1 {
  margin-bottom: 24px;
}

h2 {
  margin-top: 24px;
}
</style>