<template>
  <div class="main-wrapper">
    <VisualSection />
    <AuthSection />
  </div>
  
  <footer class="bottom-nav">
    <div class="footer-links">
      <span v-for="link in footerLinks" :key="link">{{ link }}</span>
    </div>
  </footer>
</template>

<script setup>
import { ref } from 'vue'
import VisualSection from './components/VisualSection.vue'
import AuthSection from './components/AuthSection.vue'

// 頁尾連結資料
const footerLinks = ref([
  'Meta', '關於', '部落格', '工作機會', '使用說明', 'API', '隱私', '使用條款', '地點'
])
</script>

<style>
/* 確保 Vue 根節點完全撐滿視窗 */
#app {
  width: 100vw;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

/* 讓左右兩側平分螢幕寬度 */
.main-wrapper {
  display: flex;
  width: 100%;
  flex: 1; /* 吞噬掉除了頁尾以外的所有畫面上方空間 */
}

/* 修正頁尾排版：強制待在最底端並橫跨 100% 寬度 */
.bottom-nav {
  width: 100%;
  height: 60px;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 12px;
  color: #8e8e8e;
  background-color: #ffffff;
  border-top: 1px solid #dbdbdb;
  padding: 10px 0;
  z-index: 10;
}

.footer-links span {
  margin: 0 10px;
  cursor: pointer;
}

/* 手機版 RWD 斷點適應 */
@media (max-width: 850px) {
  .main-wrapper {
    flex-direction: column;
  }
}
</style>