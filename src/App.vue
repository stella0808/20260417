<template>
  <div :class="['app-wrapper', isDarkMode ? 'theme-dark' : 'theme-light']">
    <!-- 頂部標題區塊 -->
    <header class="header">
      <a 
        href="https://www.et.tku.edu.tw/" 
        target="_blank" 
        class="tku-btn"
      >
        <ruby v-if="showZhuyin">淡<rt>ㄉㄢˋ</rt>江<rt>ㄐㄧㄤ</rt>教<rt>ㄐㄧㄠˋ</rt>科<rt>ㄎㄜ</rt>系<rt>ㄒㄧˋ</rt></ruby>
        <span v-else>淡江教科系</span>
      </a>
      
      <h1 class="title">
        <ruby v-if="showZhuyin">
          互<rt>ㄏㄨˋ</rt>動<rt>ㄉㄨㄥˋ</rt>程<rt>ㄔㄥˊ</rt>式<rt>ㄕˋ</rt>設<rt>ㄕㄜˋ</rt>計<rt>ㄐㄧˋ</rt>
        </ruby>
        <span v-else>互動程式設計</span>
        -413730127
      </h1>
    </header>

    <main class="main-content">
      <!-- 三個控制按鈕 -->
      <div class="control-panel">
        <button @click="toggleTimerMode" class="btn">
          <ruby v-if="showZhuyin">切<rt>ㄑㄧㄝ</rt>換<rt>ㄏㄨㄢˋ</rt>時<rt>ㄕˊ</rt>間<rt>ㄐㄧㄢ</rt>模<rt>ㄇㄛˊ</rt>式<rt>ㄕˋ</rt></ruby>
          <span v-else>切換時間模式</span>
        </button>
        <button @click="toggleZhuyin" class="btn">
          <ruby v-if="showZhuyin">切<rt>ㄑㄧㄝ</rt>換<rt>ㄏㄨㄢˋ</rt>注<rt>ㄓㄨˋ</rt>音<rt>ㄧㄣ</rt></ruby>
          <span v-else>切換注音</span>
        </button>
        <button @click="toggleTheme" class="btn">
          <ruby v-if="showZhuyin">黑<rt>ㄏㄟ</rt>白<rt>ㄅㄞˊ</rt>背<rt>ㄅㄟˋ</rt>景<rt>ㄐㄧㄥˇ</rt>切<rt>ㄑㄧㄝ</rt>換<rt>ㄏㄨㄢˋ</rt></ruby>
          <span v-else>黑白背景切換</span>
        </button>
      </div>

      <!-- 時間顯示區塊 -->
      <div class="time-display">
        <h2 v-if="!isCountdownMode">
          <ruby v-if="showZhuyin">現<rt>ㄒㄧㄢˋ</rt>在<rt>ㄗㄞˋ</rt>時<rt>ㄕˊ</rt>間<rt>ㄐㄧㄢ</rt></ruby>
          <span v-else>現在時間</span>
          ：{{ currentTime }}
        </h2>
        <h2 v-else>
          <ruby v-if="showZhuyin">倒<rt>ㄉㄠˋ</rt>數<rt>ㄕㄨˇ</rt>計<rt>ㄐㄧˋ</rt>時<rt>ㄕˊ</rt></ruby>
          <span v-else>倒數計時</span>
          ：{{ formattedCountdown }}
        </h2>
      </div>

      <!-- 資料輸入區塊 -->
      <div class="input-section card">
        <div class="form-group">
          <label>
            <ruby v-if="showZhuyin">時<rt>ㄕˊ</rt>間<rt>ㄐㄧㄢ</rt>(分<rt>ㄈㄣ</rt>鐘<rt>ㄓㄨㄥ</rt>)</ruby>
            <span v-else>時間(分鐘)</span>
          </label>
          <input type="number" v-model="form.duration" min="1" placeholder="請輸入分鐘數">
        </div>
        <div class="form-group">
          <label>
            <ruby v-if="showZhuyin">科<rt>ㄎㄜ</rt>目<rt>ㄇㄨˋ</rt></ruby>
            <span v-else>科目</span>
          </label>
          <input type="text" v-model="form.subject" placeholder="請輸入科目">
        </div>
        <div class="form-group">
          <label>
            <ruby v-if="showZhuyin">監<rt>ㄐㄧㄢ</rt>考<rt>ㄎㄠˇ</rt>老<rt>ㄌㄠˇ</rt>師<rt>ㄕ</rt></ruby>
            <span v-else>監考老師</span>
          </label>
          <input type="text" v-model="form.proctor" placeholder="請輸入監考老師">
        </div>
        <button @click="submitData" class="btn btn-primary">
          <ruby v-if="showZhuyin">確<rt>ㄑㄩㄝˋ</rt>認<rt>ㄖㄣˋ</rt>送<rt>ㄙㄨㄥˋ</rt>出<rt>ㄔㄨ</rt></ruby>
          <span v-else>確認送出</span>
        </button>
      </div>

      <!-- 資料顯示區塊 -->
      <div v-if="displayData" class="display-section card">
        <h3>
          <ruby v-if="showZhuyin">考<rt>ㄎㄠˇ</rt>試<rt>ㄕˋ</rt>資<rt>ㄗ</rt>訊<rt>ㄒㄩㄣˋ</rt></ruby>
          <span v-else>考試資訊</span>
        </h3>
        <p><strong>時間：</strong> {{ displayData.duration }} 分鐘</p>
        <p><strong>科目：</strong> {{ displayData.subject }}</p>
        <p><strong>監考老師：</strong> {{ displayData.proctor }}</p>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, watch } from 'vue'

// 狀態管理
const isDarkMode = ref(false)
const showZhuyin = ref(false)
const isCountdownMode = ref(false)

// 時間相關
const currentTime = ref('')
const countdownSeconds = ref(0)
let timerInterval = null

// 表單相關
const form = ref({
  duration: 60,
  subject: '',
  proctor: ''
})
const displayData = ref(null)

// 按鈕功能：切換深淺色
const toggleTheme = () => {
  isDarkMode.value = !isDarkMode.value
}

// 按鈕功能：切換注音
const toggleZhuyin = () => {
  showZhuyin.value = !showZhuyin.value
}

// 按鈕功能：切換時間模式
const toggleTimerMode = () => {
  isCountdownMode.value = !isCountdownMode.value
}

// 提交資料並重置倒數計時
const submitData = () => {
  displayData.value = { ...form.value }
  countdownSeconds.value = form.value.duration * 60
}

// 更新時間的邏輯
const updateTime = () => {
  // 現在時間
  const now = new Date()
  currentTime.value = now.toLocaleTimeString('zh-TW', { hour12: false })

  // 倒數計時
  if (isCountdownMode.value && countdownSeconds.value > 0) {
    countdownSeconds.value--
  }
}

// 格式化倒數計時顯示為 MM:SS
const formattedCountdown = computed(() => {
  const m = Math.floor(countdownSeconds.value / 60).toString().padStart(2, '0')
  const s = (countdownSeconds.value % 60).toString().padStart(2, '0')
  return `${m}:${s}`
})

// 生命週期 hook
onMounted(() => {
  updateTime() // 初始化立即顯示一次
  countdownSeconds.value = form.value.duration * 60
  timerInterval = setInterval(updateTime, 1000)
})

onUnmounted(() => {
  if (timerInterval) clearInterval(timerInterval)
})
</script>

<style scoped>
/* 全域基本設置 */
.app-wrapper {
  min-height: 100vh;
  transition: background-color 0.3s, color 0.3s;
  font-family: 'Helvetica Neue', Arial, sans-serif;
  padding: 20px;
  box-sizing: border-box;
}

/* 主題配色 - 淺色 */
.theme-light {
  background-color: #ffffff;
  color: #000000;
}

/* 主題配色 - 深色 */
.theme-dark {
  background-color: #000000;
  color: #ffffff;
}
.theme-dark .card {
  background-color: #1a1a1a;
  border-color: #333;
}
.theme-dark input {
  background-color: #333;
  color: #fff;
  border-color: #555;
}
.theme-dark .btn {
  background-color: #333;
  color: #fff;
  border: 1px solid #555;
}

/* 標題區塊 (使用 Flexbox 達成響應式與對齊) */
.header {
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  margin-bottom: 2rem;
  padding: 10px 0;
}

.tku-btn {
  position: absolute;
  left: 0;
  background-color: #0066cc;
  color: white;
  text-decoration: none;
  padding: 10px 20px;
  border-radius: 8px;
  font-weight: bold;
  transition: opacity 0.2s;
}

.tku-btn:hover {
  opacity: 0.8;
}

.title {
  margin: 0;
  font-size: 1.8rem;
  text-align: center;
}

/* 內容主體 */
.main-content {
  max-width: 800px;
  margin: 0 auto;
}

/* 控制按鈕區塊 */
.control-panel {
  display: flex;
  justify-content: center;
  gap: 15px;
  margin-bottom: 2rem;
  flex-wrap: wrap;
}

.btn {
  padding: 12px 20px;
  border-radius: 8px;
  border: 1px solid #ccc;
  cursor: pointer;
  background-color: #f8f9fa;
  font-size: 1rem;
  transition: all 0.2s;
}
.btn:hover {
  filter: brightness(0.9);
}
.btn-primary {
  background-color: #28a745;
  color: white;
  border: none;
  width: 100%;
  margin-top: 10px;
}
.theme-dark .btn-primary {
  background-color: #218838;
}

/* 時間顯示區塊 */
.time-display {
  text-align: center;
  font-size: 2rem;
  font-weight: bold;
  margin-bottom: 2rem;
  letter-spacing: 2px;
}

/* 卡片設計(表單與資料顯示) */
.card {
  background-color: #fff;
  border: 1px solid #e0e0e0;
  border-radius: 12px;
  padding: 20px;
  margin-bottom: 20px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
}

.form-group {
  margin-bottom: 15px;
  display: flex;
  flex-direction: column;
}

.form-group label {
  margin-bottom: 8px;
  font-weight: bold;
}

.form-group input {
  padding: 12px;
  border: 1px solid #ccc;
  border-radius: 6px;
  font-size: 1rem;
}

/* 確保注音排版整齊 */
rt {
  font-size: 0.6em;
}

/* 響應式設計 (RWD) 針對手機裝置調整 */
@media (max-width: 768px) {
  .header {
    flex-direction: column;
    gap: 20px;
  }
  .tku-btn {
    position: static;
  }
  .title {
    font-size: 1.5rem;
  }
  .time-display {
    font-size: 1.5rem;
  }
  .control-panel {
    flex-direction: column;
  }
  .btn {
    width: 100%;
  }
}
</style>
