<script setup>
import { ref } from 'vue';
import { useRouter } from 'vue-router';
import api from '../api/axios';

const router = useRouter();
const email = ref('');
const password = ref('');
const errorMsg = ref('');
const isLoading = ref(false);

const handleLogin = async () => {
  errorMsg.value = '';
  isLoading.value = true;
  try {
    const response = await api.post('/login', {
      email: email.value,
      password: password.value
    });
    const { access_token, user } = response.data;
    localStorage.setItem('pam_token', access_token);
    localStorage.setItem('pam_user', JSON.stringify(user));

    if (user.role === 'petugas') {
      router.push('/petugas/meter');
    } else {
      router.push('/warga/tagihan');
    }
  } catch (err) {
    errorMsg.value = err.response?.data?.message || 'Gagal terhubung ke server API.';
  } finally {
    isLoading.value = false;
  }
};
</script>

<template>
  <div class="login-container">
    <div class="login-card">
      <div class="login-header">
        <div class="icon-wrapper">💧</div>
        <h2>Login PAM Swadaya</h2>
        <p>Tirta Mandiri Perumahan — Sistem Terdistribusi</p>
      </div>

      <div v-if="errorMsg" class="alert-error">
        {{ errorMsg }}
      </div>

      <form @submit.prevent="handleLogin" class="form-body">
        <div class="input-group">
          <label>Email Akun</label>
          <input 
            v-model="email" 
            type="email" 
            required 
            placeholder="petugas@pam.test / budi@warga.test" 
          />
        </div>

        <div class="input-group">
          <label>Kata Sandi</label>
          <input 
            v-model="password" 
            type="password" 
            required 
            placeholder="••••••••" 
          />
        </div>

        <button type="submit" :disabled="isLoading" class="btn-submit">
          {{ isLoading ? 'Memverifikasi Kredensial...' : 'Masuk Aplikasi' }}
        </button>
      </form>
    </div>
  </div>
</template>

<style scoped>
/* Membuat kartu login berada tepat di tengah layar secara vertikal & horizontal */
.login-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 80vh;
  padding: 20px;
}

/* Desain kartu modern dengan bayangan lembut dan sudut melengkung */
.login-card {
  width: 100%;
  max-width: 440px;
  background: #ffffff;
  padding: 40px 36px;
  border-radius: 16px;
  box-shadow: 0 10px 25px -5px rgba(15, 23, 42, 0.1), 0 8px 10px -6px rgba(15, 23, 42, 0.1);
  border: 1px solid #f1f5f9;
}

.login-header {
  text-align: center;
  margin-bottom: 28px;
}

.icon-wrapper {
  width: 50px;
  height: 50px;
  background: #e0f2fe;
  color: #0284c7;
  font-size: 24px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 14px auto;
}

.login-header h2 {
  margin: 0 0 6px 0;
  color: #0f172a;
  font-size: 22px;
  font-weight: 700;
}

.login-header p {
  margin: 0;
  color: #64748b;
  font-size: 13px;
}

.alert-error {
  background: #fef2f2;
  color: #991b1b;
  padding: 12px;
  border-radius: 8px;
  font-size: 13px;
  margin-bottom: 20px;
  border: 1px solid #fecaca;
}

.form-body {
  display: flex;
  flex-direction: column;
  gap: 18px;
}

.input-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.input-group label {
  font-size: 13px;
  font-weight: 600;
  color: #334155;
}

.input-group input {
  padding: 11px 14px;
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  font-size: 14px;
  color: #0f172a;
  outline: none;
  transition: all 0.2s ease;
}

.input-group input:focus {
  border-color: #0284c7;
  box-shadow: 0 0 0 3px rgba(2, 132, 199, 0.15);
}

.btn-submit {
  margin-top: 6px;
  padding: 12px;
  background: linear-gradient(135deg, #0284c7 0%, #0369a1 100%);
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 15px;
  font-weight: 600;
  cursor: pointer;
  box-shadow: 0 4px 12px rgba(2, 132, 199, 0.25);
  transition: transform 0.15s ease, box-shadow 0.15s ease;
}

.btn-submit:hover:not(:disabled) {
  transform: translateY(-1px);
  box-shadow: 0 6px 16px rgba(2, 132, 199, 0.35);
}

.btn-submit:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}
</style>