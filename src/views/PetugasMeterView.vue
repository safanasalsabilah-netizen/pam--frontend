<script setup>
import { ref, onMounted } from 'vue';
import api from '../api/axios';

const daftarWarga = ref([]);
const form = ref({
  warga_id: '',
  bulan_tahun: '2026-11',
  meter_awal: 0,
  meter_akhir: 0,
  tanggal_catat: new Date().toISOString().slice(0, 10)
});
const hasilTagihan = ref(null);
const pesanError = ref('');

onMounted(async () => {
  try {
    const res = await api.get('/warga');
    // Menyesuaikan struktur data API (apakah dibungkus resource .data atau langsung array)
    daftarWarga.value = res.data.data || res.data;
  } catch (err) {
    pesanError.value = 'Gagal mengambil daftar warga. Pastikan Anda login sebagai Petugas dan database warga tidak kosong[cite: 7].';
  }
});

const submitMeteran = async () => {
  pesanError.value = '';
  hasilTagihan.value = null;
  
  // Validasi sederhana sisi klien
  if (Number(form.value.meter_akhir) < Number(form.value.meter_awal)) {
    pesanError.value = 'Meter akhir tidak boleh lebih kecil dari meter awal!';
    return;
  }

  try {
    const res = await api.post('/pencatatan-meter', form.value);
    hasilTagihan.value = res.data.tagihan || res.data;
  } catch (err) {
    const errors = err.response?.data?.errors;
    if (errors) {
      pesanError.value = Object.values(errors).flat().join(' ');
    } else {
      pesanError.value = err.response?.data?.message || 'Terjadi kesalahan saat menyimpan meteran.';
    }
  }
};
</script>

<template>
  <div class="form-container">
    <h2>Form Pencatatan Meteran Air</h2>
    <p class="subtitle">Sistem Terdistribusi — PAM Swadaya "Tirta Mandiri Perumahan"</p>

    <div v-if="pesanError" class="alert-error">
      {{ pesanError }}
    </div>

    <div v-if="hasilTagihan" class="alert-success">
      <strong>Berhasil! Tagihan Otomatis Terbit:</strong><br />
      No. Invoice: {{ hasilTagihan.nomor_tagihan }} | Total: Rp {{ Number(hasilTagihan.total_tagihan || 0).toLocaleString('id-ID') }}
    </div>

    <form @submit.prevent="submitMeteran" class="meter-form">
      <div class="form-group">
        <label>Pilih Warga / Nomor Rumah:</label>
        <select v-model="form.warga_id" required class="form-control">
          <option value="" disabled>-- Pilih Rumah Warga --</option>
          <option v-for="w in daftarWarga" :key="w.id" :value="w.id">
            Rumah {{ w.nomor_rumah }} — {{ w.nama_warga }}
          </option>
        </select>
        <small v-if="daftarWarga.length === 0" class="warning-text">⚠️ Belum ada data warga di database. Tambahkan data warga terlebih dahulu.</small>
      </div>

      <div class="form-group">
        <label>Periode Bulan (YYYY-MM):</label>
        <input v-model="form.bulan_tahun" type="text" required placeholder="2026-11" class="form-control" />
      </div>

      <div class="form-row">
        <div class="form-group">
          <label>Meter Awal (m³):</label>
          <input v-model.number="form.meter_awal" type="number" min="0" required class="form-control" />
        </div>
        <div class="form-group">
          <label>Meter Akhir (m³):</label>
          <input v-model.number="form.meter_akhir" type="number" :min="form.meter_awal" required class="form-control" />
        </div>
      </div>

      <div class="form-group">
        <label>Tanggal Catat:</label>
        <input v-model="form.tanggal_catat" type="date" required class="form-control" />
      </div>

      <button type="submit" class="btn-submit">
        Simpan Meteran & Terbitkan Tagihan
      </button>
    </form>
  </div>
</template>

<style scoped>
.form-container {
  max-width: 600px;
  margin: 30px auto;
  padding: 28px;
  background: white;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05);
}

.form-container h2 {
  margin-bottom: 4px;
  color: #0f172a;
}

.subtitle {
  color: #64748b;
  font-size: 14px;
  margin-bottom: 20px;
}

.alert-error {
  background: #fef2f2;
  color: #991b1b;
  padding: 12px;
  border-radius: 8px;
  margin-bottom: 16px;
  border: 1px solid #fecaca;
  font-size: 14px;
}

.alert-success {
  background: #f0fdf4;
  color: #166534;
  padding: 12px;
  border-radius: 8px;
  margin-bottom: 16px;
  border: 1px solid #bbf7d0;
  font-size: 14px;
}

.meter-form {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.form-group label {
  font-weight: 600;
  font-size: 14px;
  color: #334155;
}

.form-control {
  padding: 10px 12px;
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  font-size: 14px;
  outline: none;
  transition: border-color 0.2s;
}

.form-control:focus {
  border-color: #0284c7;
  box-shadow: 0 0 0 3px rgba(2, 132, 199, 0.1);
}

.form-row {
  display: flex;
  gap: 16px;
}

.form-row .form-group {
  flex: 1;
}

.warning-text {
  color: #d97706;
  font-size: 12px;
  margin-top: 2px;
}

.btn-submit {
  background: #0284c7;
  color: white;
  border: none;
  padding: 12px;
  border-radius: 8px;
  font-weight: 600;
  font-size: 15px;
  cursor: pointer;
  transition: background-color 0.2s;
  margin-top: 6px;
}

.btn-submit:hover {
  background: #0369a1;
}
</style>