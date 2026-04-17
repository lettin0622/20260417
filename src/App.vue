<script setup>
import { ref, onMounted, onUnmounted, computed } from 'vue'

// 狀態管理
const isDark = ref(false)
const showPhonetic = ref(false)
const displayMode = ref('clock') // 'clock' or 'countdown'

// 時間相關
const currentTime = ref(new Date())
const timerValue = ref(0)
const countdownInput = ref(60) // 預設 60 分鐘
const isRunning = ref(false)
let timerInterval = null
let clockInterval = null

// 資料輸入
const proctorData = ref({
  time: '',
  subject: '',
  teacher: ''
})
const submittedData = ref(null)

// 格式化時間
const formatTime = (date) => {
  return date.toLocaleTimeString('zh-TW', { hour12: false })
}

const formatCountdown = (seconds) => {
  const hrs = Math.floor(seconds / 3600)
  const mins = Math.floor((seconds % 3600) / 60)
  const secs = seconds % 60
  return `${hrs.toString().padStart(2, '0')}:${mins.toString().padStart(2, '0')}:${secs.toString().padStart(2, '0')}`
}

// 計時器邏輯
const startCountdown = () => {
  if (isRunning.value) return
  if (timerValue.value === 0) timerValue.value = countdownInput.value * 60
  isRunning.value = true
  timerInterval = setInterval(() => {
    if (timerValue.value > 0) {
      timerValue.value--
    } else {
      stopCountdown()
      alert('計時結束！')
    }
  }, 1000)
}

const stopCountdown = () => {
  isRunning.value = false
  clearInterval(timerInterval)
}

const resetCountdown = () => {
  stopCountdown()
  timerValue.value = countdownInput.value * 60
}

const handleSubmit = () => {
  submittedData.value = { ...proctorData.value }
}

onMounted(() => {
  clockInterval = setInterval(() => {
    currentTime.value = new Date()
  }, 1000)
})

onUnmounted(() => {
  clearInterval(clockInterval)
  clearInterval(timerInterval)
})
</script>

<template>
  <div :class="['container', { 'dark-mode': isDark }]">
    <!-- 標題欄 -->
    <header class="header">
      <a href="https://www.et.tku.edu.tw/" target="_blank" class="nav-btn">淡江教科系</a>
      <h1>
        <template v-if="showPhonetic">
          <ruby>互<rt>ㄏㄨˋ</rt></ruby><ruby>動<rt>ㄉㄨㄥˋ</rt></ruby><ruby>式<rt>ㄕˋ</rt></ruby><ruby>程<rt>ㄔㄥˊ</rt></ruby><ruby>式<rt>ㄕˋ</rt></ruby><ruby>設<rt>ㄕㄜˋ</rt></ruby><ruby>計<rt>ㄐㄧˋ</rt></ruby>_12345
        </template>
        <template v-else>
          互動式程式設計_12345
        </template>
      </h1>
      <div style="width: 80px;"></div> <!-- 保持平衡 -->
    </header>

    <!-- 控制按鈕區 -->
    <nav class="toolbar">
      <button @click="displayMode = displayMode === 'clock' ? 'countdown' : 'clock'">
        {{ displayMode === 'clock' ? '切換倒數計時' : '切換現在時間' }}
      </button>
      <button @click="showPhonetic = !showPhonetic">
        {{ showPhonetic ? '隱藏注音' : '顯示注音' }}
      </button>
      <button @click="isDark = !isDark">
        {{ isDark ? '淺色模式' : '深色模式' }}
      </button>
    </nav>

    <!-- 時間顯示區 -->
    <main class="display-area">
      <div v-if="displayMode === 'clock'" class="time-display">
        <h2>現在時間</h2>
        <p class="big-text">{{ formatTime(currentTime) }}</p>
      </div>
      <div v-else class="time-display">
        <h2>倒數計時</h2>
        <p class="big-text">{{ formatCountdown(timerValue) }}</p>
        <div class="timer-controls">
          <input type="number" v-model="countdownInput" placeholder="分鐘" />
          <button @click="startCountdown">開始</button>
          <button @click="stopCountdown">暫停</button>
          <button @click="resetCountdown">重設</button>
        </div>
      </div>
    </main>

    <!-- 資料輸入區 -->
    <section class="input-section">
      <div class="card">
        <h3>監考資料輸入</h3>
        <div class="form-group">
          <label>監考時間：</label>
          <input v-model="proctorData.time" type="text" placeholder="例如: 10:00 - 12:00" />
        </div>
        <div class="form-group">
          <label>考試科目：</label>
          <input v-model="proctorData.subject" type="text" placeholder="請輸入科目" />
        </div>
        <div class="form-group">
          <label>監考老師：</label>
          <input v-model="proctorData.teacher" type="text" placeholder="請輸入姓名" />
        </div>
        <button @click="handleSubmit" class="submit-btn">更新顯示資料</button>
      </div>

      <!-- 顯示輸入結果 -->
      <div v-if="submittedData" class="info-display">
        <h3>當前考試資訊</h3>
        <p><strong>時間：</strong>{{ submittedData.time }}</p>
        <p><strong>科目：</strong>{{ submittedData.subject }}</p>
        <p><strong>老師：</strong>{{ submittedData.teacher }}</p>
      </div>
    </section>
  </div>
</template>

<style scoped>
.container {
  min-height: 100vh;
  padding: 20px;
  font-family: sans-serif;
  transition: background-color 0.3s, color 0.3s;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.dark-mode {
  background-color: #000;
  color: #fff;
}

.header {
  width: 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  max-width: 800px;
  margin-bottom: 20px;
}

.nav-btn {
  padding: 8px 12px;
  background-color: #42b883;
  color: white;
  text-decoration: none;
  border-radius: 4px;
}

.toolbar {
  margin-bottom: 30px;
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
  justify-content: center;
}

.big-text {
  font-size: 4rem;
  font-weight: bold;
  margin: 10px 0;
}

.display-area {
  text-align: center;
  margin-bottom: 40px;
}

.card {
  border: 1px solid #ccc;
  padding: 20px;
  border-radius: 8px;
  width: 100%;
  max-width: 400px;
}

.form-group {
  margin-bottom: 15px;
  text-align: left;
}

.form-group label {
  display: block;
  margin-bottom: 5px;
}

.form-group input {
  width: 100%;
  padding: 8px;
  box-sizing: border-box;
}

.submit-btn {
  width: 100%;
  padding: 10px;
  background-color: #35495e;
  color: white;
  border: none;
  cursor: pointer;
}

.info-display {
  margin-top: 20px;
  padding: 15px;
  background-color: rgba(128, 128, 128, 0.1);
  border-radius: 8px;
  width: 100%;
  max-width: 400px;
}

@media (max-width: 600px) {
  .big-text {
    font-size: 2.5rem;
  }
  h1 {
    font-size: 1.2rem;
  }
}
</style>
