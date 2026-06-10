<template>
  <section class="auth-section">
    <div class="form-container">
      <div class="back-nav">＜ 登入 Instagram</div>
      
      <form @submit.prevent="handleSubmit">
        <input 
          v-model="username" 
          type="text" 
          placeholder="手機號碼、用戶名稱或電子郵件地址" 
          required
        >
        <input 
          v-model="password" 
          type="password" 
          placeholder="密碼" 
          required
        >
        <button 
          type="submit" 
          class="login-btn" 
          :disabled="!isFormValid"
        >
          登入
        </button>
      </form>

      <a href="#" class="link-text">忘記密碼？</a>
      <div class="divider">或</div>
      <button class="round-btn">使用 Facebook 帳號登入</button>
      <button class="create-acc-btn">建立新帳號</button>
      <div class="meta-footer">∞ Meta</div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue'

const username = ref('')
const password = ref('')

const isFormValid = computed(() => {
  return username.value.trim().length > 0 && password.value.trim().length > 0
})

const handleSubmit = () => {
  alert(`登入表單提交測試成功！\n輸入的帳號：${username.value}\n輸入的密碼：${password.value}`)
}
</script>

<style scoped>
.auth-section {
  flex: 1;
  background-color: #ffffff;
  display: flex;
  align-items: center;
  justify-content: center;
  border-left: 1px solid #dbdbdb;
}

.form-container {
  width: 100%;
  max-width: 350px;
  padding: 20px;
  display: flex;
  flex-direction: column;
}

.back-nav {
  font-size: 14px;
  margin-bottom: 30px;
  color: #000;
  cursor: pointer;
}

input {
  width: 100%;
  height: 42px;
  background: #fafafa;
  border: 1px solid #dbdbdb;
  border-radius: 4px;
  color: #000;
  padding: 0 12px;
  margin-bottom: 8px;
}

input:focus {
  outline: none;
  border-color: #a8a8a8;
}

.login-btn {
  width: 100%;
  height: 38px;
  background-color: #b2dffc; 
  color: #fff;
  border: none;
  border-radius: 8px;
  font-weight: 600;
  margin: 15px 0;
  cursor: not-allowed;
  transition: background-color 0.2s ease;
}

.login-btn:not(:disabled) {
  background-color: #0095f6;
  cursor: pointer;
}

.link-text {
  display: block;
  color: #00376b;
  text-decoration: none;
  font-size: 13px;
  text-align: center;
  margin: 10px 0 40px 0;
}

.divider {
  display: flex;
  align-items: center;
  text-align: center;
  margin-bottom: 30px;
  font-size: 14px;
  color: #8e8e8e;
}
.divider::before, .divider::after {
  content: '';
  flex: 1;
  border-bottom: 1px solid #dbdbdb;
}
.divider::before { margin-right: 10px; }
.divider::after { margin-left: 10px; }

.round-btn, .create-acc-btn {
  width: 100%;
  height: 44px;
  background: none;
  border: 1px solid #dbdbdb;
  color: #000;
  border-radius: 22px;
  margin-bottom: 12px;
  font-weight: 600;
  cursor: pointer;
}

.create-acc-btn {
  border: 1px solid #0095f6;
  color: #0095f6;
}

.meta-footer {
  text-align: center;
  margin-top: 30px;
  font-size: 14px;
  color: #000;
}

@media (max-width: 850px) {
  .auth-section { 
    flex: 1;
    border-left: none; 
  }
}
</style>