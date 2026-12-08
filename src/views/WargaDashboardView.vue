<script setup>
import { ref, onMounted } from 'vue';
import api from '../api/axios';

const daftarTagihan = ref([]);
const pesanInfo = ref('');
const user = JSON.parse(localStorage.getItem('pam_user') || '{}');

const muatTagihan = async () => {
  try {
    const res = await api.get('/tagihan');
    // Menyesuaikan struktur data API Laravel (apakah dibungkus resource .data atau langsung array)
    daftarTagihan.value = res.data.data || res.data;
  } catch (err) {
    pesanInfo.value = 'Gagal memuat daftar tagihan.';
  }
};

const bayarTagihan = async (idTagihan) => {
  pesanInfo.value = '';
  try {
    const res = await api.patch(`/tagihan/${idTagihan}/bayar`);
    pesanInfo.value = res.data.message;
    await muatTagihan(); // Refresh tabel setelah lunas
  } catch (err) {
    pesanInfo.value = err.response?.data?.message || 'Gagal memproses pembayaran.';
  }
};

onMounted(() => muatTagihan());
</script>

<template>
  <div class="dashboard-container">
    <div class="dashboard-header">
      <h2>Dashboard Tagihan Air Warga</h2>
      <p>Selamat datang, <strong>{{ user.name }}</strong> <span class="role-badge">({{ user.role || 'Warga' }})</span> — Nomor Rumah: <strong>{{ user.nomor_rumah || '-' }}</strong></p>
    </div>

    <div v-if="pesanInfo" class="alert-success">
      {{ pesanInfo }}
    </div>

    <div class="table-responsive">
      <table class="styled-table">
        <thead>
          <tr>
            <th>No. Tagihan</th>
            <th>Pemakaian</th>
            <th>Total Tagihan</th>
            <th>Tenggat</th>
            <th>Status</th>
            <th>Aksi</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="item in daftarTagihan" :key="item.id">
            <td><strong>{{ item.nomor_tagihan }}</strong></td>
            <!-- Memperbaiki tampilan kubik agar angka dan satuannya tampil benar -->
            <td>{{ item.pemakaian_kubik ?? item.pemakaian ?? '0' }} m³</td>
            <!-- Menampilkan total tagihan dengan format Rupiah yang rapi -->
            <td><strong>{{ item.formatted_total || 'Rp ' + Number(item.total_tagihan || 0).toLocaleString('id-ID') }}</strong></td>
            <td>{{ item.tanggal_tenggat }}</td>
            <td>
              <span :class="['status-badge', item.status_pembayaran === 'lunas' ? 'status-lunas' : 'status-belum']">
                {{ item.status_pembayaran ? item.status_pembayaran.toUpperCase() : 'BELUM_BAYAR' }}
              </span>
            </td>
            <td>
              <button v-if="item.status_pembayaran === 'belum_bayar'" @click="bayarTagihan(item.id)" class="btn-pay">
                Bayar Sekarang
              </button>
              <span v-else class="text-paid">
                Lunas ({{ item.tanggal_bayar || 'Selesai' }})
              </span>
            </td>
          </tr>
          <tr v-if="daftarTagihan.length === 0">
            <td colspan="6" class="empty-row">Belum ada data tagihan yang tersedia.</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<style scoped>
.dashboard-container {
  max-width: 900px;
  margin: 30px auto;
  padding: 24px;
  background: white;
  border-radius: 12px;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05), 0 2px 4px -1px rgba(0, 0, 0, 0.03);
}

.dashboard-header h2 {
  margin-bottom: 6px;
  color: #0f172a;
}

.dashboard-header p {
  color: #64748b;
  margin-bottom: 20px;
}

.role-badge {
  text-transform: capitalize;
  color: #0284c7;
  font-weight: 600;
}

.alert-success {
  background: #f0fdf4;
  color: #166534;
  padding: 12px;
  border-radius: 8px;
  margin-bottom: 16px;
  border: 1px solid #bbf7d0;
}

.table-responsive {
  overflow-x: auto;
}

.styled-table {
  width: 100%;
  border-collapse: collapse;
  text-align: left;
  font-size: 14px;
}

.styled-table thead tr {
  background-color: #0f172a;
  color: white;
  text-align: left;
}

.styled-table th,
.styled-table td {
  padding: 12px 16px;
  border-bottom: 1px solid #e2e8f0;
}

.styled-table tbody tr:hover {
  background-color: #f8fafc;
}

.status-badge {
  padding: 4px 8px;
  border-radius: 6px;
  font-size: 12px;
  font-weight: bold;
}

.status-lunas {
  background-color: #dcfce7;
  color: #16a34a;
}

.status-belum {
  background-color: #fee2e2;
  color: #dc2626;
}

.btn-pay {
  background-color: #16a34a;
  color: white;
  border: none;
  padding: 6px 14px;
  border-radius: 6px;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.2s;
}

.btn-pay:hover {
  background-color: #15803d;
}

.text-paid {
  color: #64748b;
  font-size: 13px;
}

.empty-row {
  text-align: center;
  color: #94a3b8;
  padding: 20px;
}
</style>