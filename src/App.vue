<script setup lang="ts">
import { ref, computed, watch, onMounted, onUnmounted } from 'vue'

const textSamples = [
  "前端开发是一门充满挑战与乐趣的技术领域，它要求开发者不仅掌握HTML、CSS、JavaScript等基础技能，还需要了解各种框架和工具的使用，不断学习新技术以适应快速发展的技术生态。",
  "学习编程需要耐心和毅力，每个人的学习路径都有所不同，但保持好奇心和探索精神是成功的关键。在遇到困难时，不要轻易放弃，尝试从不同角度思考问题，寻找解决方案。",
  "科技的发展日新月异，人工智能、机器学习、区块链等新技术正在改变我们的生活方式和工作模式。作为技术从业者，我们需要保持敏锐的洞察力，积极拥抱变化，不断提升自己的技能水平。",
  "阅读是一种很好的学习方式，通过阅读技术书籍、博客文章和文档，我们可以获取新的知识和见解。同时，实践也是不可或缺的，将所学知识应用到实际项目中，才能真正掌握和理解。",
  "团队协作在软件开发中非常重要，良好的沟通能力和团队精神能够提高工作效率，减少误解和冲突。在团队中，每个人都有自己的专长和贡献，相互尊重和支持是成功的基础。"
]

const targetText = ref('')
const userInput = ref('')
const startTime = ref<number | null>(null)
const endTime = ref<number | null>(null)
const isFinished = ref(false)
const isStarted = ref(false)
const currentTextIndex = ref(0)
let timerInterval: number | null = null

const elapsedTime = ref(0)

const startTimer = () => {
  timerInterval = window.setInterval(() => {
    if (startTime.value) {
      elapsedTime.value = Math.floor((Date.now() - startTime.value) / 1000)
    }
  }, 1000)
}

const stopTimer = () => {
  if (timerInterval) {
    clearInterval(timerInterval)
    timerInterval = null
  }
}

const formatTime = (seconds: number): string => {
  const mins = Math.floor(seconds / 60)
  const secs = seconds % 60
  return `${mins}:${secs.toString().padStart(2, '0')}`
}

const selectRandomText = () => {
  let newIndex: number
  do {
    newIndex = Math.floor(Math.random() * textSamples.length)
  } while (newIndex === currentTextIndex.value && textSamples.length > 1)
  currentTextIndex.value = newIndex
  targetText.value = textSamples[newIndex]
}

const characterStats = computed(() => {
  const chars: Array<{ char: string; status: 'correct' | 'incorrect' | 'remaining' | 'current' }> = []
  const targetChars = targetText.value.split('')
  const inputChars = userInput.value.split('')

  targetChars.forEach((char, index) => {
    if (index < inputChars.length) {
      if (inputChars[index] === char) {
        chars.push({ char, status: 'correct' })
      } else {
        chars.push({ char, status: 'incorrect' })
      }
    } else if (index === inputChars.length) {
      chars.push({ char, status: 'current' })
    } else {
      chars.push({ char, status: 'remaining' })
    }
  })

  return chars
})

const correctCount = computed(() => {
  let count = 0
  const inputChars = userInput.value.split('')
  const targetChars = targetText.value.split('')

  inputChars.forEach((char, index) => {
    if (index < targetChars.length && char === targetChars[index]) {
      count++
    }
  })

  return count
})

const accuracy = computed(() => {
  if (userInput.value.length === 0) return 100
  return Math.round((correctCount.value / userInput.value.length) * 100)
})

const wordsPerMinute = computed(() => {
  if (!startTime.value || elapsedTime.value === 0) return 0
  const minutes = elapsedTime.value / 60
  const words = correctCount.value / 5
  return Math.round(words / minutes)
})

const handleInput = () => {
  if (!isStarted.value && userInput.value.length === 1) {
    isStarted.value = true
    startTime.value = Date.now()
    startTimer()
  }

  if (userInput.value.length === targetText.value.length) {
    isFinished.value = true
    endTime.value = Date.now()
    stopTimer()
  }
}

const restart = () => {
  userInput.value = ''
  startTime.value = null
  endTime.value = null
  isFinished.value = false
  isStarted.value = false
  elapsedTime.value = 0
  stopTimer()
  selectRandomText()
}

watch(isFinished, (newVal) => {
  if (newVal) {
    stopTimer()
  }
})

onMounted(() => {
  selectRandomText()
})

onUnmounted(() => {
  stopTimer()
})
</script>

<template>
  <div class="typing-test">
    <h1 class="title">打字测试</h1>
    
    <div class="stats-container" v-if="isStarted">
      <div class="stat-item">
        <span class="stat-label">速度</span>
        <span class="stat-value">{{ wordsPerMinute }} 字/分</span>
      </div>
      <div class="stat-item">
        <span class="stat-label">准确率</span>
        <span class="stat-value">{{ accuracy }}%</span>
      </div>
      <div class="stat-item">
        <span class="stat-label">用时</span>
        <span class="stat-value">{{ formatTime(elapsedTime) }}</span>
      </div>
    </div>

    <div class="text-display">
      <p>
        <span
          v-for="(charInfo, index) in characterStats"
          :key="index"
          :class="[
            'char',
            `char--${charInfo.status}`
          ]"
        >
          {{ charInfo.char }}
        </span>
      </p>
    </div>

    <div class="input-container">
      <textarea
        v-model="userInput"
        @input="handleInput"
        :disabled="isFinished"
        placeholder="请在此处开始输入..."
        class="input-area"
        autofocus
      ></textarea>
    </div>

    <div class="progress" v-if="isStarted && !isFinished">
      <div class="progress-bar" :style="{ width: `${(userInput.length / targetText.length) * 100}%` }"></div>
    </div>

    <div class="result-modal" v-if="isFinished">
      <div class="modal-content">
        <h2 class="result-title">测试完成！</h2>
        <div class="result-stats">
          <div class="result-stat">
            <span class="result-stat-label">打字速度</span>
            <span class="result-stat-value">{{ wordsPerMinute }} 字/分</span>
          </div>
          <div class="result-stat">
            <span class="result-stat-label">准确率</span>
            <span class="result-stat-value">{{ accuracy }}%</span>
          </div>
          <div class="result-stat">
            <span class="result-stat-label">总用时</span>
            <span class="result-stat-value">{{ formatTime(elapsedTime) }}</span>
          </div>
          <div class="result-stat">
            <span class="result-stat-label">正确字符</span>
            <span class="result-stat-value">{{ correctCount }}/{{ targetText.length }}</span>
          </div>
        </div>
        <button class="restart-btn" @click="restart">重新开始</button>
      </div>
    </div>

    <div class="restart-section" v-if="!isFinished && isStarted">
      <button class="restart-btn secondary" @click="restart">换一段文本重测</button>
    </div>

    <div class="restart-section" v-if="!isStarted && !isFinished">
      <button class="restart-btn" @click="restart">换一段文本</button>
    </div>
  </div>
</template>

<style scoped>
.typing-test {
  background-color: white;
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
  padding: 40px;
}

.title {
  font-size: 2rem;
  font-weight: 600;
  color: #333;
  text-align: center;
  margin-bottom: 30px;
}

.stats-container {
  display: flex;
  justify-content: center;
  gap: 40px;
  margin-bottom: 30px;
  padding: 20px;
  background-color: #f8f9fa;
  border-radius: 8px;
}

.stat-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 5px;
}

.stat-label {
  font-size: 0.9rem;
  color: #666;
}

.stat-value {
  font-size: 1.5rem;
  font-weight: 600;
  color: #333;
}

.text-display {
  background-color: #fafafa;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  padding: 25px;
  margin-bottom: 20px;
  min-height: 120px;
  line-height: 1.8;
  font-size: 1.1rem;
}

.char {
  position: relative;
  transition: color 0.1s ease;
}

.char--correct {
  color: #4CAF50;
}

.char--incorrect {
  color: #f44336;
  background-color: rgba(244, 67, 54, 0.1);
  border-radius: 2px;
}

.char--current {
  background-color: #2196F3;
  color: white;
  border-radius: 2px;
  animation: pulse 1s infinite;
}

.char--remaining {
  color: #666;
}

@keyframes pulse {
  0%, 100% {
    opacity: 1;
  }
  50% {
    opacity: 0.7;
  }
}

.input-container {
  margin-bottom: 20px;
}

.input-area {
  width: 100%;
  min-height: 100px;
  padding: 15px;
  font-size: 1.1rem;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  resize: vertical;
  font-family: inherit;
  line-height: 1.6;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.input-area:focus {
  outline: none;
  border-color: #2196F3;
  box-shadow: 0 0 0 3px rgba(33, 150, 243, 0.1);
}

.input-area:disabled {
  background-color: #f5f5f5;
  cursor: not-allowed;
}

.input-area::placeholder {
  color: #999;
}

.progress {
  height: 6px;
  background-color: #e0e0e0;
  border-radius: 3px;
  margin-bottom: 20px;
  overflow: hidden;
}

.progress-bar {
  height: 100%;
  background-color: #4CAF50;
  transition: width 0.1s ease;
}

.result-modal {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal-content {
  background-color: white;
  border-radius: 12px;
  padding: 40px;
  text-align: center;
  max-width: 500px;
  width: 90%;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
}

.result-title {
  font-size: 1.8rem;
  font-weight: 600;
  color: #333;
  margin-bottom: 30px;
}

.result-stats {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
  margin-bottom: 30px;
}

.result-stat {
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.result-stat-label {
  font-size: 0.9rem;
  color: #666;
}

.result-stat-value {
  font-size: 1.4rem;
  font-weight: 600;
  color: #333;
}

.restart-section {
  text-align: center;
  margin-top: 10px;
}

.restart-btn {
  padding: 12px 30px;
  font-size: 1rem;
  font-weight: 500;
  color: white;
  background-color: #2196F3;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  transition: background-color 0.2s ease, transform 0.1s ease;
}

.restart-btn:hover {
  background-color: #1976D2;
}

.restart-btn:active {
  transform: scale(0.98);
}

.restart-btn.secondary {
  background-color: #757575;
}

.restart-btn.secondary:hover {
  background-color: #616161;
}

@media (max-width: 768px) {
  .typing-test {
    padding: 20px;
  }

  .stats-container {
    flex-direction: column;
    gap: 20px;
  }

  .result-stats {
    grid-template-columns: 1fr;
  }

  .modal-content {
    padding: 20px;
  }
}
</style>
