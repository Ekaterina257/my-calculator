<template>
  <div class="calc">
    <h2 class="calculator">Калькулятор</h2>
    <div class="display">{{ display }}</div>
    <div class="btn">
      <button class="btn7" @click="addNumber('7')">7</button>
      <button class="btn8" @click="addNumber('8')">8</button>
      <button class="btn9" @click="addNumber('9')">9</button>
      <button class="btnpl" @click="operate('+')">+</button>

      <button class="btn4" @click="addNumber('4')">4</button>
      <button class="btn5" @click="addNumber('5')">5</button>
      <button class="btn6" @click="addNumber('6')">6</button>
      <button class="btnmin" @click="operate('-')">-</button>

      <button class="btn1" @click="addNumber('1')">1</button>
      <button class="btn2" @click="addNumber('2')">2</button>
      <button class="btn3" @click="addNumber('3')">3</button>
      <button class="btnumn" @click="operate('*')">*</button>

      <button class="btnC" @click="clear">C</button>
      <button class="btn0" @click="addNumber('0')">0</button>
      <button class="btnravn" @click="calculate">=</button>
      <button class="btndel" @click="operate('/')">/</button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const display = ref('0')
let current = '0'
let previous = ''
let operator = ''
let resetOnNextInput = false

const addNumber = (digit: string) => {
  if (resetOnNextInput) {
    current = digit 
    resetOnNextInput = false
  } else {
    if (current === '0' && digit === '0') return
    current = current === '0' ? digit : current + digit
  }
  display.value = operator ? `${previous} ${operator} ${current}` : current
}

const operate = (op: string) => {
  if (operator && !resetOnNextInput) {
    calculate()
  } else if (!operator && resetOnNextInput) {
    previous = current
  }
  previous = current
  operator = op
  resetOnNextInput = true
  display.value = `${previous} ${operator}`
}

const calculate = () => {
  if (!operator || !previous) {
    return
  }

  const a = parseInt(previous, 10)
  const b = parseInt(current, 10)

  if (operator === '/' && b === 0) {
    display.value = 'Error'
    current = '0'
    previous = ''
    operator = ''
    resetOnNextInput = false
    return
  }

  let result: number
  switch (operator) {
    case '+': result = a + b; break
    case '-': result = a - b; break
    case '*': result = a * b; break
    case '/': result = Math.floor(a / b); break
    default: return
  }

  const resultStr = result.toString()
  display.value = resultStr
  current = resultStr
  operator = ''
  previous = ''
  resetOnNextInput = true 
}

const clear = () => {
  current = '0'
  previous = ''
  operator = ''
  resetOnNextInput = false
  display.value = '0'
}
</script>

<style scoped>
.calc {
  width: 360px;
  padding: 20px;
  border: 1px solid #ccc;
  border-radius: 12px;
  background: #f9f9f9;
  text-align: center;
}

.calculator {
  margin: 0 0 10px 0;
  font-size: 22px;
  color: #333;
}

.display {
  width: 100%;
  height: 72px;
  background: #fff;
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 10px;
  text-align: right;
  font-size: 28px;
  margin-bottom: 15px;
}
.btn {
  display: flex;
  flex-wrap: wrap;
  gap: 10px; 
}
.btn7,
.btn8,
.btn9,
.btnpl,
.btn4,
.btn5,
.btn6,
.btnmin,
.btn1,
.btn2,
.btn3,
.btnumn,
.btnC,
.btn0,
.btnravn,
.btndel {
  width: 68px; 
  height: 72px; 
  font-size: 24px; 
  border: 1px solid #ccc;
  border-radius: 10px;
  background: #f0f0f0;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  color: #333;
}
.btnpl,
.btnmin,
.btnumn,
.btndel {
  background: #ffcc00;
}
.btnC,
.btnravn {
  background: #f0f0f0;
}
</style>