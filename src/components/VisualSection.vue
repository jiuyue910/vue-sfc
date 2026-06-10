<template>
  <section class="visual-section">
    <div class="logo-box">
      <img src="../assets/ig.png" alt="Instagram Logo" class="ig-logo-img">
    </div>
    <div class="visual-content">
      <h1>查看<span>摯友</span>每天的精彩時刻。</h1>
      <div class="home-img-container">
        <img src="../assets/ig_home.png" alt="Instagram Home" class="home-img">
      </div>
    </div>
  </section>
</template>

<style scoped>
.visual-section {
  flex: 1.5;
  display: flex;
  flex-direction: column;
  align-items: center; 
  justify-content: center;
  padding: 40px;
  background-color: #ffffff;
}

.logo-box {
  align-self: flex-start;
  margin-bottom: 40px;
  margin-left: 15%;
}

.ig-logo-img {
  width: 60px;
  height: auto;
  display: block;
}

.visual-content {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.visual-section h1 {
  font-size: 32px;
  margin-bottom: 25px;
  font-weight: 600;
  color: #000;
}

.visual-section h1 span {
  color: #FF3040;
}

.home-img-container {
  width: 100%;
  max-width: 480px;
  display: flex;
  justify-content: center;
}

.home-img {
  width: 100%;
  height: auto;
}

@media (max-width: 850px) {
  .visual-section { 
    display: none; 
  }
}
</style>