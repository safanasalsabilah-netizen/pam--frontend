<script setup>
import { computed } from 'vue';
import { useRoute, useRouter } from 'vue-router';
import api from './api/axios';

const router = useRouter();
const route = useRoute();

const isLoginPage = computed(() => route.path === '/login');
const isAuthenticated = computed(() => !!localStorage.getItem('pam_token'));

const handleLogout = async () => {
  try {
    await api.post('/logout');
  } catch (err) {
    // Abaikan error jaringan saat logout
  } finally {
    localStorage.removeItem('pam_token');
    localStorage.removeItem('pam_user');
    router.push('/login');
  }
};
</script>

<template>
  <div class="app-layout">
    <!-- Navbar dengan Gradasi Biru Modern -->
    <nav class="navbar">
      <div class="brand">
        <div class="logo-circle">💧</div>
        <div class="brand-text">
          <span class="brand-main">PAM Swadaya</span>
          <span class="brand-sub">Tirta Mandiri Perumahan</span>
        </div>
      </div>

      <!-- Menu Navigasi (Tetap Lengkap) -->
      <div v-if="!isLoginPage && isAuthenticated" class="nav-actions">
        <router-link to="/warga/tagihan" class="nav-item" active-class="active">
          Dashboard Warga
        </router-link>
        <router-link to="/petugas/meter" class="nav-item" active-class="active">
          Catat Meter (Petugas)
        </router-link>
        <button @click="handleLogout" class="btn-logout">
          Logout
        </button>
      </div>
    </nav>

    <!-- Area Konten Utama -->
    <main class="content-area">
      <router-view />
    </main>
  </div>
</template>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: 'Segoe UI', Inter, system-ui, -apple-system, sans-serif;
  background: linear-gradient(135deg, #f0f9ff 0%, #e0f2fe 100%);
  color: #0f172a;
  min-height: 100vh;
}

.app-layout {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

/* Styling Navbar */
.navbar {
  background: linear-gradient(90deg, #0f172a 0%, #1e293b 100%);
  color: white;
  padding: 14px 36px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 4px 12px rgba(15, 23, 42, 0.15);
  position: sticky;
  top: 0;
  z-index: 50;
}

.brand {
  display: flex;
  align-items: center;
  gap: 12px;
}

.logo-circle {
  background: rgba(56, 189, 248, 0.15);
  border: 1px solid rgba(56, 189, 248, 0.4);
  width: 40px;
  height: 40px;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 20px;
}

.brand-text {
  display: flex;
  flex-direction: column;
}

.brand-main {
  font-weight: 700;
  font-size: 16px;
  letter-spacing: 0.3px;
  color: #f8fafc;
}

.brand-sub {
  font-size: 12px;
  color: #38bdf8;
  font-weight: 500;
}

/* Menu Navigasi */
.nav-actions {
  display: flex;
  align-items: center;
  gap: 24px;
}

.nav-item {
  color: #cbd5e1;
  text-decoration: none;
  font-size: 14px;
  font-weight: 500;
  padding: 8px 14px;
  border-radius: 8px;
  transition: all 0.2s ease;
}

.nav-item:hover {
  color: #ffffff;
  background: rgba(255, 255, 255, 0.08);
}

.nav-item.active {
  color: #38bdf8;
  background: rgba(56, 189, 248, 0.12);
  font-weight: 600;
}

.btn-logout {
  background: linear-gradient(135deg, #ef4444 0%, #dc2626 100%);
  color: white;
  border: none;
  padding: 8px 18px;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  box-shadow: 0 2px 6px rgba(239, 68, 68, 0.3);
  transition: transform 0.15s ease, box-shadow 0.15s ease;
}

.btn-logout:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 10px rgba(239, 68, 68, 0.4);
}

.content-area {
  flex: 1;
  padding: 32px 20px;
}
</style>