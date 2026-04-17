<script setup>
import { ref, onMounted, onUnmounted, computed } from 'vue';

// --- 狀態管理 ---
const isDarkMode = ref(false);    // 深色模式開關
const showZhuyin = ref(true);     // 注音符號開關
const showCountdown = ref(false); // 倒數計時模式開關

const currentTime = ref(new Date());
const countdownSeconds = ref(3600); // 預設倒數 60 分鐘 (3600秒)
let timerInterval = null;

// --- 資料輸入狀態 ---
const examData = ref({
  timeRange: '10:00 - 12:00',
  subject: '互動程式設計',
  teacher: '王小明 老師'
});

// --- 計時邏輯 ---
const updateTime = () => {
  currentTime.value = new Date();
  if (showCountdown.value && countdownSeconds.value > 0) {
    countdownSeconds.value--;
  }
};

onMounted(() => {
  timerInterval = setInterval(updateTime, 1000);
});

onUnmounted(() => {
  clearInterval(timerInterval);
});

// --- 格式化顯示 ---
const displayTime = computed(() => {
  if (!showCountdown.value) {
    // 顯示現在時間 (HH:mm:ss)
    return currentTime.value.toLocaleTimeString('zh-TW', { hour12: false });
  } else {
    // 顯示倒數計時 (mm:ss)
    const mins = Math.floor(countdownSeconds.value / 60);
    const secs = countdownSeconds.value % 60;
    return `${mins.toString().padStart(2, '0')}:${secs.toString().padStart(2, '0')}`;
  }
});

// --- 功能切換 ---
const toggleTimeMode = () => (showCountdown.value = !showCountdown.value);
const toggleZhuyin = () => (showZhuyin.value = !showZhuyin.value);
const toggleTheme = () => (isDarkMode.value = !isDarkMode.value);

// 設定倒數時間 (當使用者在輸入框輸入純數字時)
const handleSetCountdown = () => {
  const val = parseInt(examData.value.timeRange);
  if (!isNaN(val)) {
    countdownSeconds.value = val * 60;
    alert(`倒數時間已設定為 ${val} 分鐘`);
  }
};
</script>

<template>
  <div :class="['app-wrapper', { 'dark-mode': isDarkMode, 'hide-zhuyin': !showZhuyin }]">
    <!-- 頁首標題區 -->
    <header class="header">
      <div class="header-left">
        <a href="https://www.et.tku.edu.tw/" target="_blank" class="manga-btn nav-btn">
          ✨ <ruby>淡江教科系<rt>ㄉㄢˋㄐㄧㄤㄐㄧㄠㄎㄜㄒㄧˋ</rt></ruby>
        </a>
      </div>
      <h1 class="title">
        🌸 <ruby>互動程式設計<rt>ㄏㄨˋㄉㄨㄥˋㄔㄥˊㄕˋㄕㄜˋㄐㄧˋ</rt></ruby>_413730077 🌸
      </h1>
      <div class="header-right"></div> <!-- 保持標題置中用的空區塊 -->
    </header>

    <!-- 工具按鈕區 -->
    <nav class="toolbar" style="position: relative; z-index: 10;">
      <button @click="toggleTimeMode" class="tool-btn" type="button">
        🎀 <ruby>{{ showCountdown ? '切換為現在時間' : '切換為倒數計時' }}<rt>{{ showCountdown ? 'ㄑㄧㄝㄏㄨㄢˋㄨㄟˋㄒㄧㄢˋㄗㄞˋㄕˊㄐㄧㄢ' : 'ㄑㄧㄝㄏㄨㄢˋㄨㄟˋㄉㄠˇㄕㄨˇㄐㄧˋㄕˊ' }}</rt></ruby>
      </button>
      <button @click="toggleZhuyin" class="tool-btn" type="button">
        🍭 <ruby>切換注音<rt>ㄑㄧㄝㄏㄨㄢˋㄓㄨˋㄧㄣ</rt></ruby>
      </button>
      <button @click="toggleTheme" class="tool-btn" type="button">
        🌟 <ruby>切換底色<rt>ㄑㄧㄝㄏㄨㄢˋㄉㄧˇㄙㄜˋ</rt></ruby>
      </button>
    </nav>

    <!-- 主要顯示區 -->
    <main class="content">
      <div class="time-container">
        <div class="time-text">{{ displayTime }}</div>
      </div>

      <!-- 資訊顯示板 -->
      <div class="display-board">
        <p><strong><ruby>考試時間<rt>ㄎㄠˇㄕˋㄕˊㄐㄧㄢ</rt></ruby>：</strong> {{ examData.timeRange }}</p>
        <p><strong><ruby>考試科目<rt>ㄎㄠˇㄕˋㄎㄜㄇㄨˋ</rt></ruby>：</strong> {{ examData.subject }}</p>
        <p><strong><ruby>監考老師<rt>ㄐㄧㄢㄎㄠˇㄌㄠˇㄕ</rt></ruby>：</strong> {{ examData.teacher }}</p>
      </div>

      <!-- 輸入表單區 -->
      <section class="form-section">
        <div class="input-item">
          <label><ruby>時間設定<rt>ㄕˊㄐㄧㄢㄕㄜˋㄉㄧㄥˋ</rt></ruby>：</label>
          <div class="input-with-btn">
            <input v-model="examData.timeRange" type="text" placeholder="例如: 10:00-12:00 或 分鐘數" />
            <button v-if="showCountdown" @click="handleSetCountdown" class="inline-btn">設定分鐘</button>
          </div>
        </div>
        <div class="input-item">
          <label><ruby>科目名稱<rt>ㄎㄜㄇㄨˋㄇㄧㄥˊㄔㄥ</rt></ruby>：</label>
          <input v-model="examData.subject" type="text" />
        </div>
        <div class="input-item">
          <label><ruby>監考老師<rt>ㄐㄧㄢㄎㄠˇㄌㄠˇㄕ</rt></ruby>：</label>
          <input v-model="examData.teacher" type="text" />
        </div>
      </section>
    </main>
  </div>
</template>

<style scoped>
/* 基礎樣式 */
:root {
  --manga-pink: #ffb7c5;
  --manga-purple: #e0b0ff;
  --manga-bg: #fff5f7;
}

.app-wrapper {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 40px 20px;
  transition: all 0.4s ease;
  font-family: "Comic Sans MS", "Chalkboard SE", "Microsoft JhengHei", sans-serif;
  background-color: #fff5f7;
  background-image: radial-gradient(#ffdae0 1px, transparent 1px);
  background-size: 20px 20px;
  color: #d63384;
}

/* 黑底白字樣式 */
.dark-mode {
  background-color: #2c1a32;
  background-image: radial-gradient(#4a2b56 1px, transparent 1px);
  color: #ffb7c5;
}

/* 頁首 */
.header { width: 100%; display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; }
.title { font-size: 2rem; text-align: center; flex: 2; text-shadow: 2px 2px #fff; }
.dark-mode .title { text-shadow: 2px 2px #4a2b56; }
.header-left, .header-right { flex: 1; }
.nav-btn { text-decoration: none; padding: 10px 15px; border: 2px dashed #ffb7c5; border-radius: 20px; color: inherit; background: white; transition: 0.3s; }
.nav-btn:hover { background: #ffdae0; transform: scale(1.05); }

/* 工具列 */
.toolbar { display: flex; gap: 10px; margin-bottom: 30px; flex-wrap: wrap; justify-content: center; }
.tool-btn { 
  cursor: pointer; padding: 12px 20px; border-radius: 25px; border: 2px solid #ffb7c5; 
  background: white; color: #d63384; font-weight: bold; box-shadow: 0 4px #ffdae0;
  transition: 0.2s;
}
.tool-btn:active { transform: translateY(4px); box-shadow: none; }
.dark-mode .tool-btn { background: #4a2b56; color: #ffb7c5; border-color: #ffb7c5; box-shadow: 0 4px #2c1a32; }

/* 主要內容區排版 */
.content {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 30px; /* 縮小間距，讓輸入框往上移動 */
}

/* 時間顯示 */
.time-container { margin: 0; text-align: center; }
.time-text { 
  font-size: clamp(3.5rem, 18vw, 7rem); font-weight: 900; 
  line-height: 1.1; /* 確保大文字不會溢出其容器範圍 */
  color: #d63384; /* 預設顏色防止消失 */
  background: linear-gradient(to bottom, #ffb7c5, #d63384);
  -webkit-text-fill-color: transparent;
  -webkit-text-stroke: 1px #fff; /* 改用描邊代替陰影，增加少女漫質感且更穩定 */
}

/* 資訊板與表單 */
.display-board { border: 3px double #ffb7c5; padding: 25px; border-radius: 30px; width: 100%; max-width: 500px; margin-bottom: 0; line-height: 2; background: rgba(255, 255, 255, 0.5); }
.dark-mode .display-board { background: rgba(0, 0, 0, 0.3); }

.form-section { width: 100%; max-width: 500px; display: flex; flex-direction: column; gap: 15px; }
.input-item { display: flex; flex-direction: column; align-items: flex-start; gap: 5px; }
.input-item input { width: 100%; padding: 12px; border-radius: 15px; border: 2px solid #ffdae0; font-size: 1rem; outline: none; }
.input-item input:focus { border-color: #ffb7c5; box-shadow: 0 0 8px #ffb7c5; }
.input-with-btn { display: flex; width: 100%; gap: 5px; }
.inline-btn { white-space: nowrap; padding: 0 15px; border-radius: 15px; background: #ffb7c5; color: white; border: none; cursor: pointer; }

/* 注音顯示控制 */
.hide-zhuyin rt { display: none; }
rt { font-size: 0.5em; color: #ff8da1; }

/* 響應式調整 */
@media (max-width: 600px) {
  .header { flex-direction: column; gap: 15px; }
  .title { order: -1; font-size: 1.4rem; }
  .toolbar { flex-direction: column; width: 100%; }
  .tool-btn { width: 100%; }
}
</style>
