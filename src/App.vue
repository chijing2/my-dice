<template>
  <div class="app">
    <!-- 装饰元素 -->
    <div class="decorations">
      <div class="decoration"></div>
      <div class="decoration"></div>
      <div class="decoration"></div>
      <div class="decoration"></div>
    </div>

    <!-- 标题 -->
    <h1>🎲 掷骰子 🎲</h1>

    <!-- 骰子容器 -->
    <div class="dice-container">
      <!-- 第一个骰子 -->
      <div class="dice" :class="{ rolling: isRolling }">
        <div class="dice-inner" :style="getDiceTransform(dice1)">
          <div class="dice-face front">
            <div class="dice-dots dots-1">
              <div v-for="i in 9" :key="i" class="dot"></div>
            </div>
          </div>
          <div class="dice-face back">
            <div class="dice-dots dots-6">
              <div v-for="i in 9" :key="i" class="dot"></div>
            </div>
          </div>
          <div class="dice-face left">
            <div class="dice-dots dots-3">
              <div v-for="i in 9" :key="i" class="dot"></div>
            </div>
          </div>
          <div class="dice-face right">
            <div class="dice-dots dots-4">
              <div v-for="i in 9" :key="i" class="dot"></div>
            </div>
          </div>
          <div class="dice-face top">
            <div class="dice-dots dots-5">
              <div v-for="i in 9" :key="i" class="dot"></div>
            </div>
          </div>
          <div class="dice-face bottom">
            <div class="dice-dots dots-2">
              <div v-for="i in 9" :key="i" class="dot"></div>
            </div>
          </div>
        </div>
      </div>

      <!-- 第二个骰子 -->
      <div class="dice" :class="{ rolling: isRolling }">
        <div class="dice-inner" :style="getDiceTransform(dice2)">
          <div class="dice-face front">
            <div class="dice-dots dots-1">
              <div v-for="i in 9" :key="i" class="dot"></div>
            </div>
          </div>
          <div class="dice-face back">
            <div class="dice-dots dots-6">
              <div v-for="i in 9" :key="i" class="dot"></div>
            </div>
          </div>
          <div class="dice-face left">
            <div class="dice-dots dots-3">
              <div v-for="i in 9" :key="i" class="dot"></div>
            </div>
          </div>
          <div class="dice-face right">
            <div class="dice-dots dots-4">
              <div v-for="i in 9" :key="i" class="dot"></div>
            </div>
          </div>
          <div class="dice-face top">
            <div class="dice-dots dots-5">
              <div v-for="i in 9" :key="i" class="dot"></div>
            </div>
          </div>
          <div class="dice-face bottom">
            <div class="dice-dots dots-2">
              <div v-for="i in 9" :key="i" class="dot"></div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 掷骰子按钮 -->
    <button 
      class="roll-button" 
      @click="rollDice" 
      :disabled="isRolling"
    >
      {{ isRolling ? '🎲 摇骰子中...' : '🎲 开始掷骰子！' }}
    </button>

    <!-- 结果显示 -->
    <div v-if="showResult" class="result">
      <h2>🎉 掷骰子结果 🎉</h2>
      <p>第一个骰子：{{ dice1 }}</p>
      <p>第二个骰子：{{ dice2 }}</p>
      <h3>两者的和：<span class="score">{{ total }}</span></h3>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

// 定义响应式数据
const dice1 = ref(1)
const dice2 = ref(1)
const isRolling = ref(false)
const showResult = ref(false)

// 计算两者的和
const total = computed(() => dice1.value + dice2.value)

// 根据点数获取骰子的3D变换样式
const getDiceTransform = (value) => {
  const transforms = {
    1: 'rotateY(0deg) rotateX(0deg)',      // 前面 - 1点
    2: 'rotateX(90deg) rotateY(0deg)',      // 底面 - 2点
    3: 'rotateY(-90deg) rotateX(0deg)',     // 左面 - 3点
    4: 'rotateY(90deg) rotateX(0deg)',      // 右面 - 4点
    5: 'rotateX(-90deg) rotateY(0deg)',     // 顶面 - 5点
    6: 'rotateY(180deg) rotateX(0deg)'      // 背面 - 6点
  }
  return { transform: transforms[value] }
}

// 掷骰子函数
const rollDice = () => {
  // 开始动画
  isRolling.value = true
  showResult.value = false

  // 随机生成骰子点数
  const random1 = Math.floor(Math.random() * 6) + 1
  const random2 = Math.floor(Math.random() * 6) + 1

  // 等待动画结束后更新结果
  setTimeout(() => {
    dice1.value = random1
    dice2.value = random2
    isRolling.value = false
    showResult.value = true
  }, 1000)
}
</script>

<style scoped>
.app {
  position: relative;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.dot {
  display: none;
}
</style>