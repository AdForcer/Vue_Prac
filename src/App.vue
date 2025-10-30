<script setup lang="ts">
import { ref } from 'vue';
import CB from './components/CustomButton.vue';

const display = ref<any>('');
const resultDisplay = ref<any>('');

const add = (chara: any) => {
  display.value += chara;
  resultDisplay.value = '';
  console.log(display.value);
};

const clear = () => {
  display.value = '';
  console.log(display.value);
};

const calc = () => {
  try {
    if (display.value.includes("\0")) {
      resultDisplay.value = "Nuh-uh!";
    }
    else {
      resultDisplay.value = eval(display.value).toString();
      display.value = "";
      console.log(resultDisplay.value);
    }
  }
  catch(e) {
    display.value = '';
  }
};

</script>

<template>
  <div class="display">
    <p>{{ display  }} {{ resultDisplay }}</p>
  </div>
  <div class="number_buttons">
    <CB @click="add('*')">*</CB><CB @click="add('1')">1</CB><CB @click="add('2')">2</CB><CB @click="add('3')">3</CB>
    <CB @click="add('/')">/</CB><CB @click="add('4')">4</CB><CB @click="add('5')">5</CB><CB @click="add('6')">6</CB>
    <CB @click="add('+')">+</CB><CB @click="add('7')">7</CB><CB @click="add('8')">8</CB><CB @click="add('9')">9</CB>
    <CB @click="add('-')">-</CB><CB @click="calc()">=</CB><CB @click="clear()">C</CB><CB @click="add('.')">.</CB>
  </div>
  
</template>

<style scoped>
:root {
  margin: 0px;
}
.number_buttons {
  max-width: 200px;
  align-self: left;
}
.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}
.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
</style>
