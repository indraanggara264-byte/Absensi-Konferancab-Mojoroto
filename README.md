<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>BARA - Sistem Absensi KONFERANCAB PAC IPNU IPPNU Mojoroto XXVII (2027)</title>
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Font Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>
  <!-- HTML5 QR Code Scanner -->
  <script src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>
  <!-- QRCodeJS Generator -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <!-- Tone.js untuk efek beep scan -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
          },
          colors: {
            bara: {
              50: '#fff7ed',
              100: '#ffedd5',
              500: '#f97316',
              600: '#ea580c',
              700: '#c2410c',
              900: '#7c2d12',
            },
            crimson: {
              600: '#dc2626',
              700: '#b91c1c',
              800: '#991b1b',
              900: '#7f1d1d',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Tema Bara Gradien & Utilitas Custom */
    .bara-gradient {
      background: linear-gradient(135deg, #7f1d1d 0%, #b91c1c 45%, #ea580c 85%, #f97316 100%);
    }
    .bara-gradient-dark {
      background: linear-gradient(145deg, #0f172a 0%, #1e1b18 55%, #431407 100%);
    }
    .bara-glow {
      box-shadow: 0 10px 30px -10px rgba(234, 88, 12, 0.35);
    }
    /* Custom scrollbar halus */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #f1f5f9;
    }
    ::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #94a3b8;
    }
    /* Area reader QR responsive */
    #qr-reader {
      border: none !important;
      width: 100% !important;
    }
    #qr-reader video {
      border-radius: 0.75rem;
      object-fit: cover;
    }
    #qr-reader__scan_region {
      border-radius: 0.75rem;
      overflow: hidden;
    }
    #qr-reader__dashboard_section_csr button {
      background: #ea580c !important;
      color: #fff !important;
      border: none !important;
      border-radius: 0.5rem !important;
      padding: 0.45rem 0.9rem !important;
      font-weight: 600 !important;
      cursor: pointer;
    }
    /* Print styling untuk Rekapitulasi */
    @media print {
      .no-print {
        display: none !important;
      }
      body {
        background: #ffffff !important;
      }
      #print-area {
        display: block !important;
      }
      main {
        margin-left: 0 !important;
        padding: 0 !important;
      }
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 antialiased min-h-screen flex flex-col lg:flex-row">

  <!-- Mobile Top Header -->
  <header class="no-print lg:hidden bara-gradient-dark text-white px-4 py-3 flex items-center justify-between sticky top-0 z-40 shadow-md">
    <div class="flex items-center gap-2.5">
      <div class="w-9 h-9 rounded-xl bara-gradient flex items-center justify-center shadow-lg">
        <i data-lucide="flame" class="w-5 h-5 text-white"></i>
      </div>
      <div>
        <div class="font-extrabold tracking-tight text-sm leading-tight">BARA ABSENSI</div>
        <div class="text-[11px] text-orange-200/90 leading-tight">KONFERANCAB Mojoroto XXVII</div>
      </div>
    </div>
    <div class="flex items-center gap-2">
      <span id="mobile-sync-badge" class="inline-flex items-center gap-1 px-2 py-1 rounded-full text-[10px] font-semibold bg-slate-800 text-slate-200 border border-slate-700">
        <span class="w-1.5 h-1.5 rounded-full bg-emerald-400"></span> Lokal
      </span>
      <button id="btn-mobile-menu" class="p-2 rounded-lg bg-white/10 hover:bg-white/20 transition" aria-label="Buka Menu">
        <i data-lucide="menu" class="w-5 h-5"></i>
      </button>
    </div>
  </header>

  <!-- Sidebar Overlay Mobile -->
  <div id="sidebar-overlay" class="no-print fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-40 hidden lg:hidden"></div>

  <!-- Sidebar Navigation -->
  <aside id="sidebar" class="no-print fixed lg:sticky top-0 left-0 z-50 h-screen w-72 bara-gradient-dark text-white flex flex-col transform -translate-x-full lg:translate-x-0 transition-transform duration-300 ease-in-out shadow-2xl shrink-0">
    <!-- Brand -->
    <div class="p-5 border-b border-white/10">
      <div class="flex items-center justify-between">
        <div class="flex items-center gap-3">
          <div class="w-11 h-11 rounded-2xl bara-gradient flex items-center justify-center bara-glow shrink-0">
            <i data-lucide="flame" class="w-6 h-6 text-white"></i>
          </div>
          <div>
            <h1 class="font-extrabold text-lg tracking-tight leading-none">BARA <span class="text-orange-400">XXVII</span></h1>
            <p class="text-[11px] text-slate-300 mt-1 leading-tight">PAC IPNU IPPNU Mojoroto</p>
          </div>
        </div>
        <button id="btn-close-sidebar" class="lg:hidden p-1.5 rounded-lg hover:bg-white/10">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>
      <div class="mt-3 px-2.5 py-1.5 rounded-lg bg-white/5 border border-white/10 text-[11px] text-orange-100/90 flex items-center gap-1.5">
        <i data-lucide="map-pin" class="w-3.5 h-3.5 text-orange-400 shrink-0"></i>
        <span class="truncate">UDINUS Kediri • 2027</span>
      </div>
    </div>

    <!-- Menu Links -->
    <nav class="flex-1 overflow-y-auto p-3 space-y-1">
      <button data-tab="scanner" class="nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium transition text-left bg-orange-600/20 text-orange-200 border border-orange-500/30">
        <i data-lucide="scan-line" class="w-4 h-4 shrink-0"></i>
        <span>Scanner Absensi</span>
      </button>
      <button data-tab="sidang" class="nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium transition text-left text-slate-300 hover:bg-white/10 hover:text-white border border-transparent">
        <i data-lucide="gavel" class="w-4 h-4 shrink-0"></i>
        <span>Manajemen Sidang</span>
      </button>
      <button data-tab="peserta" class="nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium transition text-left text-slate-300 hover:bg-white/10 hover:text-white border border-transparent">
        <i data-lucide="users" class="w-4 h-4 shrink-0"></i>
        <span>Data Peserta</span>
      </button>
      <button data-tab="idcard" class="nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium transition text-left text-slate-300 hover:bg-white/10 hover:text-white border border-transparent">
        <i data-lucide="id-card" class="w-4 h-4 shrink-0"></i>
        <span>Generator ID Card B4</span>
      </button>
      <button data-tab="rekap" class="nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium transition text-left text-slate-300 hover:bg-white/10 hover:text-white border border-transparent">
        <i data-lucide="bar-chart-3" class="w-4 h-4 shrink-0"></i>
        <span>Rekapitulasi</span>
      </button>
      <button data-tab="sync" class="nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium transition text-left text-slate-300 hover:bg-white/10 hover:text-white border border-transparent">
        <i data-lucide="database" class="w-4 h-4 shrink-0"></i>
        <span>Sinkronisasi DB</span>
      </button>
      <button data-tab="audit" class="nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium transition text-left text-slate-300 hover:bg-white/10 hover:text-white border border-transparent">
        <i data-lucide="history" class="w-4 h-4 shrink-0"></i>
        <span>Audit Log</span>
      </button>
    </nav>

    <!-- Footer Status -->
    <div class="p-4 border-t border-white/10 space-y-2.5">
      <div class="flex items-center justify-between text-xs">
        <span class="text-slate-400">Status Jaringan</span>
        <span id="sidebar-net-status" class="inline-flex items-center gap-1.5 font-semibold text-emerald-400">
          <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span> Online
        </span>
      </div>
      <div class="flex items-center justify-between text-xs">
        <span class="text-slate-400">Antrean Sync</span>
        <span id="sidebar-queue-count" class="px-2 py-0.5 rounded-full bg-white/10 text-orange-300 font-semibold">0 Pending</span>
      </div>
      <div id="pin-status-box" class="flex items-center justify-between text-xs pt-1 border-t border-white/10">
        <span class="text-slate-400">Kunci Admin PIN</span>
        <button id="btn-toggle-pin-modal" class="text-orange-300 hover:text-orange-200 font-semibold underline underline-offset-2">
          Atur PIN
        </button>
      </div>
    </div>
  </aside>

  <!-- Main Content -->
  <main class="flex-1 min-w-0 p-4 sm:p-6 lg:p-8 space-y-6">

    <!-- Top Context Bar -->
    <div class="no-print flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 bg-white rounded-2xl p-4 sm:p-5 border border-slate-200/80 shadow-sm">
      <div>
        <div class="flex items-center gap-2 text-xs font-semibold text-crimson-700 uppercase tracking-wider">
          <span>KONFERANCAB XXVII • 2027</span>
          <span>•</span>
          <span id="active-tab-subtitle">Scanner Kamera QR/Barcode</span>
        </div>
        <h2 id="active-tab-title" class="text-xl sm:text-2xl font-extrabold text-slate-900 mt-0.5">Dashboard Scanner Absensi</h2>
      </div>
      <div class="flex flex-wrap items-center gap-2.5">
        <div class="px-3.5 py-2 rounded-xl bg-slate-50 border border-slate-200 text-xs sm:text-sm flex items-center gap-2">
          <i data-lucide="clock" class="w-4 h-4 text-orange-600"></i>
          <span id="live-clock" class="font-semibold text-slate-700 tabular-nums">--:--:-- WIB</span>
        </div>
        <button id="btn-quick-sync" class="px-3.5 py-2 rounded-xl bara-gradient text-white text-xs sm:text-sm font-semibold shadow-sm hover:opacity-95 transition flex items-center gap-1.5">
          <i data-lucide="refresh-cw" class="w-4 h-4"></i>
          <span>Sinkronkan</span>
        </button>
      </div>
    </div>

    <!-- ==================== TAB 1: SCANNER ==================== -->
    <section id="tab-scanner" class="tab-content space-y-6">
      <div class="grid grid-cols-1 xl:grid-cols-12 gap-6">
        <!-- Left: Camera Scanner -->
        <div class="xl:col-span-7 space-y-4">
          <div class="bara-gradient-dark rounded-2xl p-4 sm:p-5 text-white shadow-lg border border-slate-800">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-4">
              <div>
                <h3 class="font-bold text-base flex items-center gap-2">
                  <i data-lucide="camera" class="w-4 h-4 text-orange-400"></i>
                  Area Pemindaian QR / Barcode
                </h3>
                <p class="text-xs text-slate-300 mt-0.5">Pilih sidang aktif terlebih dahulu sebelum mulai scan.</p>
              </div>
              <div class="flex items-center gap-2">
                <select id="scanner-camera-select" class="bg-slate-800 border border-slate-700 text-xs rounded-lg px-2.5 py-1.5 text-white focus:outline-none focus:ring-2 focus:ring-orange-500">
                  <option value="environment">Kamera Belakang</option>
                  <option value="user">Kamera Depan</option>
                </select>
              </div>
            </div>

            <!-- Pilih Sidang Aktif -->
            <div class="mb-4">
              <label for="scanner-sidang-select" class="block text-xs font-semibold text-orange-300 mb-1.5">Sidang Aktif</label>
              <select id="scanner-sidang-select" class="w-full bg-slate-900/90 border border-orange-500/40 rounded-xl px-3.5 py-2.5 text-sm font-medium text-white focus:outline-none focus:ring-2 focus:ring-orange-500">
              </select>
            </div>

            <!-- Reader Box -->
            <div class="relative rounded-2xl overflow-hidden bg-slate-950 border border-slate-800 min-h-[280px] flex flex-col items-center justify-center p-2">
              <div id="qr-reader" class="w-full"></div>
              <div id="scanner-placeholder" class="text-center p-6 space-y-3">
                <div class="w-16 h-16 rounded-2xl bg-orange-600/20 border border-orange-500/30 flex items-center justify-center mx-auto">
                  <i data-lucide="qr-code" class="w-8 h-8 text-orange-400"></i>
                </div>
                <p class="text-sm text-slate-300 max-w-xs mx-auto">Kamera belum aktif. Tekan tombol di bawah untuk mulai memindai ID Card peserta.</p>
              </div>
            </div>

            <!-- Tombol Kontrol Kamera -->
            <div class="flex flex-wrap gap-2.5 mt-4">
              <button id="btn-start-scan" class="flex-1 min-w-[140px] py-2.5 px-4 rounded-xl bara-gradient text-white font-semibold text-sm flex items-center justify-center gap-2 shadow-md hover:opacity-95 transition">
                <i data-lucide="play" class="w-4 h-4"></i> Aktifkan Kamera
              </button>
              <button id="btn-stop-scan" disabled class="flex-1 min-w-[140px] py-2.5 px-4 rounded-xl bg-slate-800 border border-slate-700 text-slate-300 font-semibold text-sm flex items-center justify-center gap-2 hover:bg-slate-700 transition disabled:opacity-40 disabled:cursor-not-allowed">
                <i data-lucide="square" class="w-4 h-4"></i> Hentikan
              </button>
            </div>
          </div>

          <!-- Fallback Input Manual -->
          <div class="bg-white rounded-2xl p-4 sm:p-5 border border-slate-200 shadow-sm">
            <h4 class="font-bold text-sm text-slate-900 flex items-center gap-2 mb-3">
              <i data-lucide="keyboard" class="w-4 h-4 text-crimson-700"></i>
              Input Manual Kode / Nomor ID (Uji Coba Tanpa Kamera)
            </h4>
            <form id="form-manual-scan" class="flex flex-col sm:flex-row gap-2.5">
              <input id="manual-scan-input" type="text" placeholder="Contoh: IPNU-001 atau IPPNU-002" class="flex-1 rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-orange-500 focus:border-orange-500" />
              <button type="submit" class="px-5 py-2.5 rounded-xl bg-crimson-700 hover:bg-crimson-800 text-white font-semibold text-sm transition flex items-center justify-center gap-1.5">
                <i data-lucide="check-circle-2" class="w-4 h-4"></i> Catat Hadir
              </button>
            </form>
            <p class="text-[11px] text-slate-500 mt-2">Tips: Anda dapat mengetik ID peserta dummy seperti <code>IPNU-001</code>, <code>IPPNU-002</code>, atau menggunakan alat barcode scanner USB.</p>
          </div>
        </div>

        <!-- Right: Hasil Scan Sukses & Ringkasan Cepat -->
        <div class="xl:col-span-5 space-y-4">
          <!-- Banner Alert Scan -->
          <div id="scan-alert-banner" class="hidden rounded-2xl p-4 border flex items-start gap-3 transition-all"></div>

          <!-- Kartu Hasil Scan -->
          <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
            <div class="bara-gradient px-5 py-3.5 text-white flex items-center justify-between">
              <span class="font-bold text-sm flex items-center gap-2">
                <i data-lucide="user-check" class="w-4 h-4"></i> Hasil Scan Terakhir
              </span>
              <span id="scan-card-badge" class="text-[11px] font-semibold px-2.5 py-0.5 rounded-full bg-white/20">Menunggu</span>
            </div>
            <div id="scan-result-card" class="p-6 text-center text-slate-400">
              <div class="w-20 h-20 rounded-full bg-slate-100 mx-auto flex items-center justify-center mb-3">
                <i data-lucide="user" class="w-9 h-9 text-slate-300"></i>
              </div>
              <p class="font-medium text-sm text-slate-600">Belum ada peserta dipindai</p>
              <p class="text-xs text-slate-400 mt-1">Data peserta akan muncul di sini setelah scan berhasil.</p>
            </div>
          </div>

          <!-- Statistik Mini Sidang Aktif -->
          <div class="grid grid-cols-3 gap-3">
            <div class="bg-white rounded-2xl p-3.5 border border-slate-200 shadow-sm text-center">
              <div class="text-[11px] font-medium text-slate-500">Hadir</div>
              <div id="mini-stat-hadir" class="text-2xl font-extrabold text-crimson-700 mt-0.5">0</div>
            </div>
            <div class="bg-white rounded-2xl p-3.5 border border-slate-200 shadow-sm text-center">
              <div class="text-[11px] font-medium text-slate-500">Belum</div>
              <div id="mini-stat-belum" class="text-2xl font-extrabold text-slate-700 mt-0.5">0</div>
            </div>
            <div class="bg-white rounded-2xl p-3.5 border border-slate-200 shadow-sm text-center">
              <div class="text-[11px] font-medium text-slate-500">Kuorum</div>
              <div id="mini-stat-kuorum" class="text-2xl font-extrabold text-orange-600 mt-0.5">0%</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== TAB 2: MANAJEMEN SIDANG ==================== -->
    <section id="tab-sidang" class="tab-content hidden space-y-6">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
        <div class="lg:col-span-4 bg-white rounded-2xl p-5 border border-slate-200 shadow-sm h-fit">
          <h3 id="sidang-form-title" class="font-bold text-base text-slate-900 mb-4 flex items-center gap-2">
            <i data-lucide="plus-circle" class="w-4 h-4 text-orange-600"></i> Tambah Sidang Baru
          </h3>
          <form id="form-sidang" class="space-y-3.5">
            <input type="hidden" id="sidang-edit-id" />
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1">Nama Sidang</label>
              <input id="sidang-nama" type="text" required placeholder="Misal: Sidang Pleno III" class="w-full rounded-xl border border-slate-300 px-3.5 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-orange-500" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1">Keterangan / Waktu</label>
              <input id="sidang-ket" type="text" placeholder="Misal: Aula UDINUS • 13.00 WIB" class="w-full rounded-xl border border-slate-300 px-3.5 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-orange-500" />
            </div>
            <label class="flex items-center gap-2 text-sm text-slate-700 cursor-pointer pt-1">
              <input id="sidang-aktif" type="checkbox" checked class="w-4 h-4 accent-orange-600 rounded" />
              <span>Aktifkan untuk absensi</span>
            </label>
            <div class="flex gap-2 pt-2">
              <button type="submit" class="flex-1 py-2.5 rounded-xl bara-gradient text-white font-semibold text-sm hover:opacity-95 transition">Simpan Sidang</button>
              <button type="button" id="btn-cancel-sidang" class="hidden px-4 py-2.5 rounded-xl bg-slate-100 text-slate-700 font-semibold text-sm hover:bg-slate-200 transition">Batal</button>
            </div>
          </form>
        </div>

        <div class="lg:col-span-8 bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="px-5 py-4 border-b border-slate-200 flex items-center justify-between">
            <h3 class="font-bold text-base text-slate-900">Daftar Persidangan</h3>
            <span id="sidang-count-badge" class="text-xs font-semibold px-2.5 py-1 rounded-full bg-orange-50 text-orange-700 border border-orange-200">0 Sidang</span>
          </div>
          <div class="overflow-x-auto">
            <table class="w-full text-sm text-left">
              <thead class="bg-slate-50 text-xs uppercase text-slate-500 border-b border-slate-200">
                <tr>
                  <th class="px-5 py-3">Nama Sidang</th>
                  <th class="px-5 py-3">Keterangan</th>
                  <th class="px-5 py-3 text-center">Status</th>
                  <th class="px-5 py-3 text-center">Hadir</th>
                  <th class="px-5 py-3 text-right">Aksi</th>
                </tr>
              </thead>
              <tbody id="sidang-table-body" class="divide-y divide-slate-100"></tbody>
            </table>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== TAB 3: DATA PESERTA ==================== -->
    <section id="tab-peserta" class="tab-content hidden space-y-6">
      <div class="grid grid-cols-1 xl:grid-cols-12 gap-6">
        <!-- Form Peserta -->
        <div class="xl:col-span-4 bg-white rounded-2xl p-5 border border-slate-200 shadow-sm h-fit space-y-4">
          <h3 id="peserta-form-title" class="font-bold text-base text-slate-900 flex items-center gap-2">
            <i data-lucide="user-plus" class="w-4 h-4 text-crimson-700"></i> Tambah Peserta
          </h3>
          <form id="form-peserta" class="space-y-3">
            <input type="hidden" id="peserta-edit-id" />
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1">Nomor ID / Delegasi *</label>
              <input id="peserta-id" type="text" required placeholder="Contoh: IPNU-007" class="w-full rounded-xl border border-slate-300 px-3.5 py-2 text-sm uppercase focus:outline-none focus:ring-2 focus:ring-orange-500" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1">Nama Lengkap *</label>
              <input id="peserta-nama" type="text" required placeholder="Nama peserta" class="w-full rounded-xl border border-slate-300 px-3.5 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-orange-500" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1">Asal PR / Ranting *</label>
              <input id="peserta-pr" type="text" required placeholder="Contoh: PR IPNU Mojoroto" class="w-full rounded-xl border border-slate-300 px-3.5 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-orange-500" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1">Status / Jabatan</label>
              <input id="peserta-jabatan" type="text" placeholder="Contoh: Delegasi / Ketua" class="w-full rounded-xl border border-slate-300 px-3.5 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-orange-500" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1">Foto (Otomatis Kompresi)</label>
              <div class="flex items-center gap-3">
                <img id="peserta-foto-preview" src="https://placehold.co/100x100/fee2e2/b91c1c?text=Foto" alt="Preview" class="w-14 h-14 rounded-xl object-cover border border-slate-200" />
                <div class="flex-1">
                  <input id="peserta-foto-input" type="file" accept="image/*" class="block w-full text-xs text-slate-500 file:mr-2 file:py-1.5 file:px-3 file:rounded-lg file:border-0 file:text-xs file:font-semibold file:bg-orange-50 file:text-orange-700 hover:file:bg-orange-100" />
                  <p class="text-[10px] text-slate-400 mt-1">Dikompresi otomatis maks. 240px (hemat storage).</p>
                </div>
              </div>
              <input type="hidden" id="peserta-foto-base64" />
            </div>
            <div class="flex gap-2 pt-2">
              <button type="submit" class="flex-1 py-2.5 rounded-xl bara-gradient text-white font-semibold text-sm hover:opacity-95 transition">Simpan Peserta</button>
              <button type="button" id="btn-cancel-peserta" class="hidden px-4 py-2.5 rounded-xl bg-slate-100 text-slate-700 font-semibold text-sm hover:bg-slate-200 transition">Batal</button>
            </div>
          </form>

          <!-- Import & Hapus Dummy -->
          <div class="pt-4 border-t border-slate-200 space-y-2.5">
            <h4 class="text-xs font-bold uppercase text-slate-500">Utilitas Data Massal</h4>
            <label class="w-full cursor-pointer py-2 px-3 rounded-xl border border-dashed border-slate-300 hover:border-orange-500 bg-slate-50 hover:bg-orange-50/40 text-xs font-semibold text-slate-700 flex items-center justify-center gap-2 transition">
              <i data-lucide="upload" class="w-4 h-4 text-orange-600"></i>
              <span>Import CSV / JSON</span>
              <input id="import-peserta-file" type="file" accept=".csv,.json" class="hidden" />
            </label>
            <button id="btn-delete-dummy" type="button" class="w-full py-2 px-3 rounded-xl bg-red-50 hover:bg-red-100 text-crimson-700 border border-red-200 text-xs font-semibold flex items-center justify-center gap-1.5 transition">
              <i data-lucide="trash-2" class="w-3.5 h-3.5"></i> Hapus Data Dummy Bawaan
            </button>
            <button id="btn-reset-all-data" type="button" class="w-full py-2 px-3 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-semibold flex items-center justify-center gap-1.5 transition">
              <i data-lucide="alert-triangle" class="w-3.5 h-3.5"></i> Reset Semua Data (PIN)
            </button>
          </div>
        </div>

        <!-- Tabel Peserta -->
        <div class="xl:col-span-8 bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="p-4 sm:px-5 border-b border-slate-200 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <h3 class="font-bold text-base text-slate-900">Daftar Peserta <span id="peserta-count-badge" class="ml-1.5 text-xs font-semibold px-2 py-0.5 rounded-full bg-red-50 text-crimson-700">0</span></h3>
            <div class="relative w-full sm:w-64">
              <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3 top-1/2 -translate-y-1/2"></i>
              <input id="peserta-search" type="text" placeholder="Cari nama, ID, PR..." class="w-full pl-9 pr-3 py-1.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-orange-500" />
            </div>
          </div>
          <div class="overflow-x-auto">
            <table class="w-full text-sm text-left">
              <thead class="bg-slate-50 text-xs uppercase text-slate-500 border-b border-slate-200">
                <tr>
                  <th class="px-4 py-3">Peserta</th>
                  <th class="px-4 py-3">ID</th>
                  <th class="px-4 py-3">Asal PR / Ranting</th>
                  <th class="px-4 py-3">Jabatan</th>
                  <th class="px-4 py-3 text-right">Aksi</th>
                </tr>
              </thead>
              <tbody id="peserta-table-body" class="divide-y divide-slate-100"></tbody>
            </table>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== TAB 4: GENERATOR ID CARD B4 ==================== -->
    <section id="tab-idcard" class="tab-content hidden space-y-6">
      <div class="grid grid-cols-1 xl:grid-cols-12 gap-6">
        <div class="xl:col-span-4 bg-white rounded-2xl p-5 border border-slate-200 shadow-sm h-fit space-y-4">
          <h3 class="font-bold text-base text-slate-900 flex items-center gap-2">
            <i data-lucide="settings-2" class="w-4 h-4 text-orange-600"></i> Pengaturan ID Card B4
          </h3>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1">Pilih Peserta</label>
            <select id="idcard-peserta-select" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-orange-500"></select>
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1">Resolusi Cetak (Rasio B4: 250 x 353 mm)</label>
            <select id="idcard-dpi-select" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-orange-500">
              <option value="150">150 DPI (1476 × 2085 px) — Aman HP</option>
              <option value="300">300 DPI (2953 × 4169 px) — Cetak Tajam</option>
            </select>
          </div>
          <button id="btn-render-idcard" class="w-full py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-semibold text-sm flex items-center justify-center gap-2 transition">
            <i data-lucide="refresh-cw" class="w-4 h-4"></i> Render Ulang Preview
          </button>
          <button id="btn-download-idcard" class="w-full py-2.5 rounded-xl bara-gradient text-white font-semibold text-sm flex items-center justify-center gap-2 shadow-md hover:opacity-95 transition">
            <i data-lucide="download" class="w-4 h-4"></i> Unduh ID Card (.PNG)
          </button>
          <button id="btn-download-batch-idcard" class="w-full py-2.5 rounded-xl bg-orange-50 hover:bg-orange-100 text-orange-800 border border-orange-200 font-semibold text-sm flex items-center justify-center gap-2 transition">
            <i data-lucide="layers" class="w-4 h-4"></i> Unduh Batch Semua Peserta
          </button>
          <p id="batch-progress" class="text-xs text-slate-500 text-center hidden"></p>
        </div>

        <div class="xl:col-span-8 bg-white rounded-2xl p-5 border border-slate-200 shadow-sm flex flex-col items-center">
          <div class="w-full flex items-center justify-between mb-3">
            <span class="text-sm font-bold text-slate-800">Preview Kanvas B4</span>
            <span id="idcard-dim-label" class="text-xs text-slate-500">1476 × 2085 px</span>
          </div>
          <div class="w-full max-w-md bg-slate-100 p-3 rounded-2xl border border-slate-200 shadow-inner">
            <canvas id="idcard-canvas" class="w-full h-auto rounded-xl shadow-lg bg-white"></canvas>
          </div>
          <!-- Hidden helper for QRCodeJS -->
          <div id="qr-hidden-container" class="hidden"></div>
        </div>
      </div>
    </section>

    <!-- ==================== TAB 5: REKAPITULASI ==================== -->
    <section id="tab-rekap" class="tab-content hidden space-y-6">
      <!-- KPI Cards -->
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-4">
        <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-sm">
          <div class="text-xs font-medium text-slate-500">Total Peserta</div>
          <div id="rekap-stat-total" class="text-2xl sm:text-3xl font-extrabold text-slate-900 mt-1">0</div>
        </div>
        <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-sm">
          <div class="text-xs font-medium text-slate-500">Hadir</div>
          <div id="rekap-stat-hadir" class="text-2xl sm:text-3xl font-extrabold text-emerald-600 mt-1">0</div>
        </div>
        <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-sm">
          <div class="text-xs font-medium text-slate-500">Belum Hadir</div>
          <div id="rekap-stat-belum" class="text-2xl sm:text-3xl font-extrabold text-crimson-700 mt-1">0</div>
        </div>
        <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-sm">
          <div class="text-xs font-medium text-slate-500">Persentase Kuorum</div>
          <div id="rekap-stat-kuorum" class="text-2xl sm:text-3xl font-extrabold text-orange-600 mt-1">0%</div>
        </div>
      </div>

      <!-- Filter & Actions -->
      <div class="no-print bg-white rounded-2xl p-4 border border-slate-200 shadow-sm flex flex-col lg:flex-row lg:items-center justify-between gap-3">
        <div class="flex flex-wrap items-center gap-2.5">
          <select id="rekap-sidang-filter" class="rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-orange-500">
            <option value="ALL">Semua Sidang (Gabungan)</option>
          </select>
          <div class="relative">
            <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3 top-1/2 -translate-y-1/2"></i>
            <input id="rekap-search" type="text" placeholder="Cari nama / ID / PR..." class="pl-9 pr-3 py-2 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-orange-500" />
          </div>
        </div>
        <div class="flex flex-wrap items-center gap-2">
          <button id="btn-rekap-pull" class="px-3.5 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs sm:text-sm font-semibold flex items-center gap-1.5 transition">
            <i data-lucide="cloud-download" class="w-4 h-4"></i> Tarik Data DB
          </button>
          <button id="btn-export-csv" class="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs sm:text-sm font-semibold flex items-center gap-1.5 transition">
            <i data-lucide="file-spreadsheet" class="w-4 h-4"></i> Ekspor CSV
          </button>
          <button id="btn-print-rekap" class="px-3.5 py-2 rounded-xl bara-gradient text-white text-xs sm:text-sm font-semibold flex items-center gap-1.5 transition">
            <i data-lucide="printer" class="w-4 h-4"></i> Cetak
          </button>
        </div>
      </div>

      <!-- Tabel Rekap -->
      <div id="print-area" class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
        <div class="hidden print:block p-5 border-b border-slate-300 text-center">
          <h2 class="text-lg font-bold">REKAPITULASI ABSENSI KONFERANCAB XXVII (2027)</h2>
          <p class="text-sm">PAC IPNU IPPNU Mojoroto • Universitas Dian Nuswantoro Kediri</p>
        </div>
        <div class="overflow-x-auto">
          <table class="w-full text-sm text-left">
            <thead class="bg-slate-50 text-xs uppercase text-slate-500 border-b border-slate-200">
              <tr>
                <th class="px-4 py-3">ID</th>
                <th class="px-4 py-3">Nama Peserta</th>
                <th class="px-4 py-3">Asal PR / Ranting</th>
                <th class="px-4 py-3">Status</th>
                <th class="px-4 py-3">Waktu Scan</th>
                <th class="px-4 py-3">Sync</th>
              </tr>
            </thead>
            <tbody id="rekap-table-body" class="divide-y divide-slate-100"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- ==================== TAB 6: SINKRONISASI DB ==================== -->
    <section id="tab-sync" class="tab-content hidden space-y-6">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
        <div class="lg:col-span-6 bg-white rounded-2xl p-5 border border-slate-200 shadow-sm space-y-4">
          <h3 class="font-bold text-base text-slate-900 flex items-center gap-2">
            <i data-lucide="link-2" class="w-4 h-4 text-orange-600"></i> Konfigurasi Endpoint Database
          </h3>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1">URL Web App / REST API Webhook</label>
            <input id="db-url-input" type="url" placeholder="https://script.google.com/macros/s/XXXX/exec" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-orange-500" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1">API Key / Token (Opsional)</label>
            <input id="db-token-input" type="password" placeholder="Kosongkan jika tidak diperlukan" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-orange-500" />
          </div>
          <div class="flex flex-wrap gap-2.5 pt-1">
            <button id="btn-save-db" class="px-4 py-2.5 rounded-xl bara-gradient text-white font-semibold text-sm hover:opacity-95 transition">Simpan Pengaturan</button>
            <button id="btn-test-db" class="px-4 py-2.5 rounded-xl bg-slate-900 text-white font-semibold text-sm hover:bg-slate-800 transition">Test Koneksi</button>
          </div>
          <div id="db-test-result" class="hidden rounded-xl p-3 text-xs font-medium border"></div>

          <div class="pt-4 border-t border-slate-200 space-y-2.5">
            <div class="flex items-center justify-between">
              <span class="text-sm font-semibold text-slate-800">Offline Queue (Antrean Belum Terkirim)</span>
              <span id="sync-queue-badge" class="px-2.5 py-0.5 rounded-full text-xs font-bold bg-orange-100 text-orange-800">0</span>
            </div>
            <div class="flex gap-2">
              <button id="btn-flush-queue" class="flex-1 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold transition">Kirim Ulang Antrean</button>
              <button id="btn-pull-master" class="flex-1 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-semibold transition">Tarik Master Data (GET)</button>
            </div>
          </div>
        </div>

        <div class="lg:col-span-6 bg-slate-900 text-slate-100 rounded-2xl p-5 shadow-sm space-y-3">
          <h3 class="font-bold text-base flex items-center gap-2 text-orange-400">
            <i data-lucide="book-open" class="w-4 h-4"></i> Panduan Payload JSON (GET / POST)
          </h3>
          <p class="text-xs text-slate-300 leading-relaxed">
            Kompatibel dengan <b>Google Apps Script Web App</b> (<code>doGet</code> / <code>doPost</code>) maupun REST API lain. Semua data sensitif tidak disimpan di kode sumber.
          </p>
          <div class="space-y-2">
            <div class="text-[11px] font-semibold text-orange-300">1. Request GET (Test & Pull Data):</div>
            <pre class="bg-slate-950 p-3 rounded-xl text-[11px] text-emerald-300 overflow-x-auto border border-slate-800">GET {URL}?action=pull&token={API_KEY}

Response JSON:
{
  "ok": true,
  "peserta": [ { "id": "IPNU-001", "nama": "...", "pr": "...", "jabatan": "..." } ],
  "sidang": [ { "id": "S1", "nama": "Sidang Pleno I", "aktif": true } ],
  "absensi": [ { "pesertaId": "IPNU-001", "sidangId": "S1", "timestamp": "..." } ]
}</pre>
          </div>
          <div class="space-y-2">
            <div class="text-[11px] font-semibold text-orange-300">2. Request POST (Push Absensi / Peserta):</div>
            <pre class="bg-slate-950 p-3 rounded-xl text-[11px] text-sky-300 overflow-x-auto border border-slate-800">{
  "action": "absen", // atau "upsert_peserta"
  "token": "{API_KEY}",
  "data": {
    "pesertaId": "IPNU-001",
    "sidangId": "S1",
    "timestamp": "2027-01-10T09:15:00.000Z"
  }
}</pre>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== TAB 7: AUDIT LOG ==================== -->
    <section id="tab-audit" class="tab-content hidden space-y-6">
      <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
        <div class="p-4 sm:px-5 border-b border-slate-200 flex items-center justify-between">
          <div>
            <h3 class="font-bold text-base text-slate-900">Audit Log Aktivitas Scan</h3>
            <p class="text-xs text-slate-500">Riwayat pemindaian, status sidang, dan status sinkronisasi database.</p>
          </div>
          <button id="btn-clear-audit" class="px-3 py-1.5 rounded-lg bg-slate-100 hover:bg-slate-200 text-xs font-semibold text-slate-700">Bersihkan Log</button>
        </div>
        <div class="overflow-x-auto">
          <table class="w-full text-sm text-left">
            <thead class="bg-slate-50 text-xs uppercase text-slate-500 border-b border-slate-200">
              <tr>
                <th class="px-4 py-3">Waktu</th>
                <th class="px-4 py-3">Aksi / Status</th>
                <th class="px-4 py-3">Kode / Peserta</th>
                <th class="px-4 py-3">Sidang</th>
                <th class="px-4 py-3">Sync</th>
              </tr>
            </thead>
            <tbody id="audit-table-body" class="divide-y divide-slate-100"></tbody>
          </table>
        </div>
      </div>
    </section>
  </main>

  <!-- Toast Notification Container -->
  <div id="toast-container" class="no-print fixed bottom-4 right-4 z-[100] flex flex-col gap-2 max-w-sm w-full pointer-events-none px-4 sm:px-0"></div>

  <!-- Modal PIN Admin -->
  <div id="pin-modal" class="no-print fixed inset-0 z-[90] hidden bg-slate-900/60 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-sm w-full p-5 shadow-2xl border border-slate-200 space-y-4">
      <div class="flex items-center justify-between">
        <h3 id="pin-modal-title" class="font-bold text-base text-slate-900">Keamanan PIN Admin</h3>
        <button id="btn-close-pin-modal" class="p-1 rounded-lg hover:bg-slate-100"><i data-lucide="x" class="w-4 h-4"></i></button>
      </div>
      <p id="pin-modal-desc" class="text-xs text-slate-600">Atur PIN opsional untuk melindungi perubahan URL database & reset data.</p>
      <input id="pin-modal-input" type="password" maxlength="8" placeholder="Masukkan PIN (4-8 digit)" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm text-center tracking-widest font-bold focus:outline-none focus:ring-2 focus:ring-orange-500" />
      <div class="flex gap-2">
        <button id="btn-confirm-pin" class="flex-1 py-2.5 rounded-xl bara-gradient text-white font-semibold text-sm">Simpan / Buka</button>
        <button id="btn-disable-pin" class="hidden px-3 py-2.5 rounded-xl bg-red-50 text-crimson-700 text-xs font-semibold border border-red-200">Hapus PIN</button>
      </div>
    </div>
  </div>

  <!-- Application Script -->
  <script>
    (function () {
      'use strict';

      // ============================================================
      // 1. STATE & KONSTANTA
      // ============================================================
      const STORAGE_KEY = 'BARA_MOJOROTO_XXVII_STATE_V1';

      const DEFAULT_SIDANG = [
        { id: 'S-PLENO1', nama: 'Sidang Pleno I', ket: 'Pembukaan & Tatib • Aula UDINUS', aktif: true },
        { id: 'S-PLENO2', nama: 'Sidang Pleno II', ket: 'LPJ & Pandangan Umum', aktif: true },
        { id: 'S-KOMISI', nama: 'Sidang Komisi', ket: 'Komisi Organisasi, Program & Rekomendasi', aktif: true },
      ];

      const DEFAULT_PESERTA = [
        { id: 'IPNU-001', nama: 'Ahmad Fauzi', pr: 'PR IPNU Mojoroto', jabatan: 'Ketua / Delegasi', foto: '', dummy: true },
        { id: 'IPPNU-002', nama: 'Siti Nur Aisyah', pr: 'PR IPPNU Sukorame', jabatan: 'Sekretaris / Delegasi', foto: '', dummy: true },
        { id: 'IPNU-003', nama: 'M. Rizki Pratama', pr: 'PR IPNU Campurejo', jabatan: 'Delegasi', foto: '', dummy: true },
        { id: 'IPPNU-004', nama: 'Dewi Rahmawati', pr: 'PR IPPNU Bandar Lor', jabatan: 'Delegasi', foto: '', dummy: true },
        { id: 'IPNU-005', nama: 'Bagus Setiawan', pr: 'PR IPNU Bujel', jabatan: 'Delegasi', foto: '', dummy: true },
        { id: 'IPPNU-006', nama: 'Nabila Putri', pr: 'PR IPPNU Lirboyo', jabatan: 'Delegasi', foto: '', dummy: true },
      ];

      let state = loadState();
      let html5QrCode = null;
      let isScanning = false;
      let lastScannedCode = '';
      let lastScannedTime = 0;
      let pinCallback = null;

      function getDefaultState() {
        return {
          sidang: [...DEFAULT_SIDANG],
          peserta: [...DEFAULT_PESERTA],
          absensi: [], // { pesertaId, sidangId, timestamp, synced }
          audit: [],   // { time, type, message, pesertaId, sidangNama, synced }
          queue: [],   // { id, action, data, createdAt }
          settings: { dbUrl: '', dbToken: '', adminPin: '' }
        };
      }

      function loadState() {
        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          if (!raw) return getDefaultState();
          const parsed = JSON.parse(raw);
          return Object.assign(getDefaultState(), parsed);
        } catch (err) {
          console.error('Gagal memuat state:', err);
          return getDefaultState();
        }
      }

      function saveState() {
        try {
          localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        } catch (err) {
          showToast('Penyimpanan lokal penuh! Kurangi ukuran foto peserta.', 'error');
        }
        updateBadges();
      }

      // ============================================================
      // 2. AUDIO & TOAST NOTIFICATION
      // ============================================================
      function playBeep(type = 'success') {
        try {
          if (typeof Tone === 'undefined') return;
          const synth = new Tone.Synth().toDestination();
          if (type === 'success') synth.triggerAttackRelease('C6', '0.12');
          else if (type === 'warning') synth.triggerAttackRelease('E4', '0.18');
          else synth.triggerAttackRelease('G3', '0.25');
        } catch (_) {}
      }

      function showToast(message, type = 'info') {
        const container = document.getElementById('toast-container');
        const el = document.createElement('div');
        const styles = {
          success: 'bg-emerald-600 text-white border-emerald-700',
          error: 'bg-crimson-700 text-white border-crimson-800',
          warning: 'bg-orange-600 text-white border-orange-700',
          info: 'bg-slate-900 text-white border-slate-800',
        };
        el.className = `pointer-events-auto px-4 py-3 rounded-xl shadow-lg border text-xs sm:text-sm font-medium flex items-center gap-2 transition-all duration-300 ${styles[type] || styles.info}`;
        el.textContent = message;
        container.appendChild(el);
        setTimeout(() => {
          el.classList.add('opacity-0', 'translate-y-2');
          setTimeout(() => el.remove(), 300);
        }, 3200);
      }

      function formatTime(iso) {
        try {
          return new Date(iso).toLocaleString('id-ID', {
            day: '2-digit', month: 'short', year: 'numeric',
            hour: '2-digit', minute: '2-digit', second: '2-digit'
          });
        } catch {
          return iso;
        }
      }

      function getPlaceholderAvatar(name = 'P') {
        const initials = encodeURIComponent((name || 'P').split(' ').slice(0, 2).map(w => w[0]).join('').toUpperCase());
        return `https://placehold.co/160x160/fee2e2/b91c1c?text=${initials}`;
      }

      // ============================================================
      // 3. NAVIGASI TAB & SIDEBAR
      // ============================================================
      const TAB_META = {
        scanner: { title: 'Dashboard Scanner Absensi', sub: 'Scanner Kamera QR/Barcode' },
        sidang: { title: 'Manajemen Persidangan', sub: 'Daftar & Status Sidang' },
        peserta: { title: 'Input & Kelola Peserta', sub: 'Master Data & Import CSV/JSON' },
        idcard: { title: 'Generator ID Card B4', sub: 'Render Kanvas 150 / 300 DPI' },
        rekap: { title: 'Rekapitulasi Absensi', sub: 'Kuorum, Filter, CSV & Cetak' },
        sync: { title: 'Sinkronisasi Database', sub: 'URL Realtime & Offline Queue' },
        audit: { title: 'Audit Log Aktivitas', sub: 'Riwayat Scan & Status Sync' },
      };

      function switchTab(tabId) {
        document.querySelectorAll('.tab-content').forEach(el => el.classList.add('hidden'));
        const target = document.getElementById(`tab-${tabId}`);
        if (target) target.classList.remove('hidden');

        document.querySelectorAll('.nav-btn').forEach(btn => {
          const active = btn.dataset.tab === tabId;
          btn.className = `nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium transition text-left border ${
            active
              ? 'bg-orange-600/20 text-orange-200 border-orange-500/30'
              : 'text-slate-300 hover:bg-white/10 hover:text-white border-transparent'
          }`;
        });

        const meta = TAB_META[tabId] || TAB_META.scanner;
        document.getElementById('active-tab-title').textContent = meta.title;
        document.getElementById('active-tab-subtitle').textContent = meta.sub;

        closeSidebar();

        if (tabId === 'idcard') renderIdCard();
        if (tabId === 'rekap') renderRekap();
        if (tabId === 'audit') renderAudit();
      }

      function openSidebar() {
        document.getElementById('sidebar').classList.remove('-translate-x-full');
        document.getElementById('sidebar-overlay').classList.remove('hidden');
      }

      function closeSidebar() {
        document.getElementById('sidebar').classList.add('-translate-x-full');
        document.getElementById('sidebar-overlay').classList.add('hidden');
      }

      // ============================================================
      // 4. PIN ADMIN (RINGAN)
      // ============================================================
      function requirePin(callback, title = 'Verifikasi PIN Admin', desc = 'Masukkan PIN untuk melanjutkan aksi ini.') {
        if (!state.settings.adminPin) {
          callback();
          return;
        }
        pinCallback = callback;
        document.getElementById('pin-modal-title').textContent = title;
        document.getElementById('pin-modal-desc').textContent = desc;
        document.getElementById('pin-modal-input').value = '';
        document.getElementById('btn-disable-pin').classList.add('hidden');
        document.getElementById('pin-modal').classList.remove('hidden');
      }

      function openPinSetupModal() {
        pinCallback = null;
        const hasPin = Boolean(state.settings.adminPin);
        document.getElementById('pin-modal-title').textContent = hasPin ? 'Ubah / Hapus PIN Admin' : 'Atur PIN Admin';
        document.getElementById('pin-modal-desc').textContent = 'PIN digunakan untuk mengunci perubahan URL Database dan Reset Data.';
        document.getElementById('pin-modal-input').value = '';
        document.getElementById('btn-disable-pin').classList.toggle('hidden', !hasPin);
        document.getElementById('pin-modal').classList.remove('hidden');
      }

      // ============================================================
      // 5. SCANNER KAMERA & LOGIKA ABSENSI
      // ============================================================
      function renderSidangSelects() {
        const scannerSel = document.getElementById('scanner-sidang-select');
        const rekapSel = document.getElementById('rekap-sidang-filter');
        const currentScan = scannerSel.value;
        const currentRekap = rekapSel.value;

        const aktifSidang = state.sidang.filter(s => s.aktif);
        scannerSel.innerHTML = aktifSidang.length
          ? aktifSidang.map(s => `<option value="${s.id}">${s.nama}</option>`).join('')
          : `<option value="">-- Tidak ada sidang aktif --</option>`;

        rekapSel.innerHTML = `<option value="ALL">Semua Sidang (Gabungan)</option>` +
          state.sidang.map(s => `<option value="${s.id}">${s.nama}</option>`).join('');

        if (currentScan && aktifSidang.some(s => s.id === currentScan)) scannerSel.value = currentScan;
        if (currentRekap) rekapSel.value = currentRekap;

        updateMiniStats();
      }

      function updateMiniStats() {
        const sidangId = document.getElementById('scanner-sidang-select').value;
        const total = state.peserta.length;
        const hadirSet = new Set(
          state.absensi.filter(a => a.sidangId === sidangId).map(a => a.pesertaId)
        );
        const hadir = hadirSet.size;
        const belum = Math.max(0, total - hadir);
        const pct = total > 0 ? Math.round((hadir / total) * 100) : 0;

        document.getElementById('mini-stat-hadir').textContent = hadir;
        document.getElementById('mini-stat-belum').textContent = belum;
        document.getElementById('mini-stat-kuorum').textContent = `${pct}%`;
      }

      function setScanBanner(type, title, desc) {
        const banner = document.getElementById('scan-alert-banner');
        const styles = {
          success: 'bg-emerald-50 border-emerald-200 text-emerald-800',
          warning: 'bg-orange-50 border-orange-200 text-orange-800',
          error: 'bg-red-50 border-red-200 text-crimson-800'
        };
        banner.className = `rounded-2xl p-4 border flex items-start gap-3 transition-all ${styles[type] || styles.success}`;
        banner.innerHTML = `
          <div>
            <div class="font-bold text-sm">${title}</div>
            <div class="text-xs opacity-90 mt-0.5">${desc}</div>
          </div>
        `;
        banner.classList.remove('hidden');
      }

      function renderScanResultCard(peserta, sidang, timestamp, statusText, isWarning = false) {
        const card = document.getElementById('scan-result-card');
        const badge = document.getElementById('scan-card-badge');
        badge.textContent = statusText;
        badge.className = `text-[11px] font-semibold px-2.5 py-0.5 rounded-full ${isWarning ? 'bg-orange-200 text-orange-900' : 'bg-white/25 text-white'}`;

        const foto = peserta.foto || getPlaceholderAvatar(peserta.nama);
        card.className = 'p-5 text-left';
        card.innerHTML = `
          <div class="flex items-center gap-4">
            <img src="${foto}" onerror="this.src='${getPlaceholderAvatar(peserta.nama)}'" alt="${peserta.nama}" class="w-20 h-20 rounded-2xl object-cover border-2 ${isWarning ? 'border-orange-400' : 'border-emerald-500'} shadow-sm shrink-0" />
            <div class="min-w-0 flex-1">
              <div class="text-xs font-bold text-crimson-700">${peserta.id}</div>
              <div class="text-lg font-extrabold text-slate-900 truncate">${peserta.nama}</div>
              <div class="text-xs text-slate-600 font-medium">${peserta.pr}</div>
              <div class="inline-block mt-1 px-2 py-0.5 rounded-md bg-slate-100 text-[11px] font-semibold text-slate-700">${peserta.jabatan || 'Delegasi'}</div>
            </div>
          </div>
          <div class="mt-4 pt-3.5 border-t border-slate-100 grid grid-cols-2 gap-3 text-xs">
            <div>
              <span class="text-slate-400 block">Sidang Aktif</span>
              <span class="font-bold text-slate-800">${sidang.nama}</span>
            </div>
            <div>
              <span class="text-slate-400 block">Waktu Scan</span>
              <span class="font-bold text-slate-800">${formatTime(timestamp)}</span>
            </div>
          </div>
        `;
      }

      async function handleScanCode(rawCode) {
        const code = (rawCode || '').trim().toUpperCase();
        if (!code) return;

        const now = Date.now();
        if (code === lastScannedCode && now - lastScannedTime < 2200) return;
        lastScannedCode = code;
        lastScannedTime = now;

        const sidangId = document.getElementById('scanner-sidang-select').value;
        const sidang = state.sidang.find(s => s.id === sidangId && s.aktif);
        if (!sidang) {
          playBeep('error');
          setScanBanner('error', 'Sidang Belum Dipilih', 'Aktifkan atau pilih sidang terlebih dahulu sebelum memindai.');
          return;
        }

        const peserta = state.peserta.find(p => p.id.toUpperCase() === code);
        if (!peserta) {
          playBeep('error');
          setScanBanner('error', 'Kode Tidak Terdaftar!', `Nomor/ID "${code}" tidak ditemukan di data peserta.`);
          addAudit('NOT_FOUND', `Kode tidak terdaftar: ${code}`, code, sidang.nama, false);
          showToast(`ID ${code} tidak terdaftar`, 'error');
          return;
        }

        const duplicate = state.absensi.find(a => a.pesertaId === peserta.id && a.sidangId === sidang.id);
        if (duplicate) {
          playBeep('warning');
          setScanBanner('warning', 'Sudah Absen (Double Scan Dicegah)', `${peserta.nama} sudah tercatat hadir di ${sidang.nama} pada ${formatTime(duplicate.timestamp)}.`);
          renderScanResultCard(peserta, sidang, duplicate.timestamp, 'Sudah Hadir', true);
          addAudit('DUPLICATE', `Double scan dicegah`, peserta.id, sidang.nama, duplicate.synced);
          showToast(`${peserta.nama} sudah absen!`, 'warning');
          return;
        }

        const timestamp = new Date().toISOString();
        const record = { pesertaId: peserta.id, sidangId: sidang.id, timestamp, synced: false };
        state.absensi.push(record);
        addAudit('HADIR', `${peserta.nama} hadir`, peserta.id, sidang.nama, false);
        saveState();

        playBeep('success');
        setScanBanner('success', 'Absensi Berhasil Tercatat!', `${peserta.nama} (${peserta.id}) hadir di ${sidang.nama}.`);
        renderScanResultCard(peserta, sidang, timestamp, 'Hadir ✓', false);
        showToast(`Sukses: ${peserta.nama} hadir`, 'success');
        updateMiniStats();

        // Kirim ke database (atau masuk offline queue)
        await pushOrQueue('absen', record);
      }

      async function startCamera() {
        if (isScanning) return;
        const facingMode = document.getElementById('scanner-camera-select').value;
        document.getElementById('scanner-placeholder').classList.add('hidden');
        try {
          html5QrCode = new Html5Qrcode('qr-reader');
          await html5QrCode.start(
            { facingMode },
            { fps: 10, qrbox: { width: 220, height: 220 } },
            (decodedText) => handleScanCode(decodedText),
            () => {}
          );
          isScanning = true;
          document.getElementById('btn-start-scan').disabled = true;
          document.getElementById('btn-stop-scan').disabled = false;
          showToast('Kamera scanner aktif', 'success');
        } catch (err) {
          document.getElementById('scanner-placeholder').classList.remove('hidden');
          showToast('Gagal membuka kamera. Pastikan izin kamera diberikan / gunakan Input Manual.', 'error');
        }
      }

      async function stopCamera() {
        if (!html5QrCode || !isScanning) return;
        try {
          await html5QrCode.stop();
          await html5QrCode.clear();
        } catch (_) {}
        isScanning = false;
        document.getElementById('btn-start-scan').disabled = false;
        document.getElementById('btn-stop-scan').disabled = true;
        document.getElementById('scanner-placeholder').classList.remove('hidden');
      }

      // ============================================================
      // 6. MANAJEMEN SIDANG
      // ============================================================
      function renderSidangTable() {
        const tbody = document.getElementById('sidang-table-body');
        document.getElementById('sidang-count-badge').textContent = `${state.sidang.length} Sidang`;
        if (!state.sidang.length) {
          tbody.innerHTML = `<tr><td colspan="5" class="px-5 py-8 text-center text-slate-400">Belum ada sidang. Tambahkan di formulir samping.</td></tr>`;
          return;
        }
        tbody.innerHTML = state.sidang.map(s => {
          const count = new Set(state.absensi.filter(a => a.sidangId === s.id).map(a => a.pesertaId)).size;
          return `
            <tr class="hover:bg-slate-50/80 transition">
              <td class="px-5 py-3 font-semibold text-slate-900">${s.nama}</td>
              <td class="px-5 py-3 text-slate-500 text-xs">${s.ket || '-'}</td>
              <td class="px-5 py-3 text-center">
                <button data-action="toggle-sidang" data-id="${s.id}" class="px-2.5 py-1 rounded-full text-xs font-semibold ${s.aktif ? 'bg-emerald-50 text-emerald-700 border border-emerald-200' : 'bg-slate-100 text-slate-500 border border-slate-200'}">
                  ${s.aktif ? 'Aktif' : 'Nonaktif'}
                </button>
              </td>
              <td class="px-5 py-3 text-center font-bold text-slate-800">${count}</td>
              <td class="px-5 py-3 text-right space-x-1">
                <button data-action="edit-sidang" data-id="${s.id}" class="p-1.5 rounded-lg hover:bg-orange-50 text-orange-700" title="Edit"><i data-lucide="pencil" class="w-4 h-4"></i></button>
                <button data-action="delete-sidang" data-id="${s.id}" class="p-1.5 rounded-lg hover:bg-red-50 text-crimson-700" title="Hapus"><i data-lucide="trash-2" class="w-4 h-4"></i></button>
              </td>
            </tr>
          `;
        }).join('');
        lucide.createIcons();
      }

      // ============================================================
      // 7. DATA PESERTA & KOMPRESI FOTO
      // ============================================================
      function compressImageFile(file, maxSize = 240, quality = 0.72) {
        return new Promise((resolve, reject) => {
          const reader = new FileReader();
          reader.onload = (e) => {
            const img = new Image();
            img.onload = () => {
              const canvas = document.createElement('canvas');
              let { width, height } = img;
              if (width > height && width > maxSize) {
                height = Math.round((height * maxSize) / width);
                width = maxSize;
              } else if (height > maxSize) {
                width = Math.round((width * maxSize) / height);
                height = maxSize;
              }
              canvas.width = width;
              canvas.height = height;
              const ctx = canvas.getContext('2d');
              ctx.drawImage(img, 0, 0, width, height);
              resolve(canvas.toDataURL('image/jpeg', quality));
            };
            img.onerror = reject;
            img.src = e.target.result;
          };
          reader.onerror = reject;
          reader.readAsDataURL(file);
        });
      }

      function renderPesertaTable() {
        const q = (document.getElementById('peserta-search').value || '').toLowerCase();
        const filtered = state.peserta.filter(p =>
          p.nama.toLowerCase().includes(q) ||
          p.id.toLowerCase().includes(q) ||
          p.pr.toLowerCase().includes(q)
        );
        document.getElementById('peserta-count-badge').textContent = state.peserta.length;
        const tbody = document.getElementById('peserta-table-body');
        if (!filtered.length) {
          tbody.innerHTML = `<tr><td colspan="5" class="px-5 py-8 text-center text-slate-400">Tidak ada peserta ditemukan.</td></tr>`;
          return;
        }
        tbody.innerHTML = filtered.map(p => {
          const foto = p.foto || getPlaceholderAvatar(p.nama);
          return `
            <tr class="hover:bg-slate-50/80 transition">
              <td class="px-4 py-2.5 flex items-center gap-3">
                <img src="${foto}" onerror="this.src='${getPlaceholderAvatar(p.nama)}'" class="w-9 h-9 rounded-lg object-cover border border-slate-200 shrink-0" />
                <div>
                  <div class="font-semibold text-slate-900">${p.nama}</div>
                  ${p.dummy ? '<span class="text-[10px] px-1.5 py-0.5 rounded bg-orange-50 text-orange-700 font-semibold">Dummy</span>' : ''}
                </div>
              </td>
              <td class="px-4 py-2.5 font-mono text-xs font-bold text-crimson-700">${p.id}</td>
              <td class="px-4 py-2.5 text-xs text-slate-600">${p.pr}</td>
              <td class="px-4 py-2.5 text-xs text-slate-600">${p.jabatan || 'Delegasi'}</td>
              <td class="px-4 py-2.5 text-right space-x-1 whitespace-nowrap">
                <button data-action="edit-peserta" data-id="${p.id}" class="p-1.5 rounded-lg hover:bg-orange-50 text-orange-700"><i data-lucide="pencil" class="w-4 h-4"></i></button>
                <button data-action="delete-peserta" data-id="${p.id}" class="p-1.5 rounded-lg hover:bg-red-50 text-crimson-700"><i data-lucide="trash-2" class="w-4 h-4"></i></button>
              </td>
            </tr>
          `;
        }).join('');
        lucide.createIcons();
        renderIdCardSelect();
      }

      // ============================================================
      // 8. GENERATOR ID CARD B4 (CANVAS PNG)
      // ============================================================
      function renderIdCardSelect() {
        const sel = document.getElementById('idcard-peserta-select');
        const current = sel.value;
        sel.innerHTML = state.peserta.map(p => `<option value="${p.id}">${p.id} — ${p.nama}</option>`).join('');
        if (current && state.peserta.some(p => p.id === current)) sel.value = current;
      }

      function generateQrDataUrl(text, size = 400) {
        return new Promise((resolve) => {
          const holder = document.getElementById('qr-hidden-container');
          holder.innerHTML = '';
          new QRCode(holder, {
            text,
            width: size,
            height: size,
            correctLevel: QRCode.CorrectLevel.H
          });
          setTimeout(() => {
            const canvas = holder.querySelector('canvas');
            if (canvas) resolve(canvas.toDataURL('image/png'));
            else {
              const img = holder.querySelector('img');
              resolve(img ? img.src : '');
            }
          }, 80);
        });
      }

      async function drawIdCardCanvas(peserta, dpi = 150) {
        const canvas = document.getElementById('idcard-canvas');
        const w = dpi === 300 ? 2953 : 1476;
        const h = dpi === 300 ? 4169 : 2085;
        canvas.width = w;
        canvas.height = h;
        document.getElementById('idcard-dim-label').textContent = `${w} × ${h} px (${dpi} DPI)`;

        const ctx = canvas.getContext('2d');
        const s = w / 1476; // skala referensi 150 DPI

        // Background putih bersih
        ctx.fillStyle = '#ffffff';
        ctx.fillRect(0, 0, w, h);

        // Header Bara Gradient
        const grad = ctx.createLinearGradient(0, 0, w, 520 * s);
        grad.addColorStop(0, '#7f1d1d');
        grad.addColorStop(0.5, '#b91c1c');
        grad.addColorStop(1, '#ea580c');
        ctx.fillStyle = grad;
        ctx.fillRect(0, 0, w, 490 * s);

        // Dekorasi bara lembut
        ctx.fillStyle = 'rgba(251, 146, 60, 0.22)';
        ctx.beginPath();
        ctx.arc(w * 0.9, 120 * s, 260 * s, 0, Math.PI * 2);
        ctx.fill();

        // Teks Header
        ctx.fillStyle = '#ffedd5';
        ctx.font = `700 ${34 * s}px Inter, sans-serif`;
        ctx.textAlign = 'center';
        ctx.fillText('KONFERANCAB XXVII • 2027', w / 2, 115 * s);

        ctx.fillStyle = '#ffffff';
        ctx.font = `800 ${54 * s}px Inter, sans-serif`;
        ctx.fillText('PAC IPNU IPPNU MOJOROTO', w / 2, 195 * s);

        ctx.fillStyle = '#fed7aa';
        ctx.font = `600 ${30 * s}px Inter, sans-serif`;
        ctx.fillText('Universitas Dian Nuswantoro Kediri', w / 2, 255 * s);

        // Garis aksen emas/bara
        ctx.fillStyle = '#fb923c';
        ctx.fillRect(w * 0.25, 295 * s, w * 0.5, 8 * s);

        // Badge Jabatan
        ctx.fillStyle = '#0f172a';
        ctx.beginPath();
        ctx.roundRect(w / 2 - 220 * s, 445 * s, 440 * s, 90 * s, 45 * s);
        ctx.fill();
        ctx.fillStyle = '#fb923c';
        ctx.font = `800 ${34 * s}px Inter, sans-serif`;
        ctx.fillText((peserta.jabatan || 'DELEGASI').toUpperCase(), w / 2, 502 * s);

        // Foto Peserta (Bundar/Rounded)
        const fotoUrl = peserta.foto || getPlaceholderAvatar(peserta.nama);
        await new Promise((resolve) => {
          const img = new Image();
          img.crossOrigin = 'anonymous';
          img.onload = () => {
            const box = 430 * s;
            const x = (w - box) / 2;
            const y = 600 * s;
            ctx.save();
            ctx.beginPath();
            ctx.roundRect(x, y, box, box, 48 * s);
            ctx.clip();
            ctx.drawImage(img, x, y, box, box);
            ctx.restore();
            ctx.lineWidth = 10 * s;
            ctx.strokeStyle = '#ea580c';
            ctx.strokeRect(x, y, box, box);
            resolve();
          };
          img.onerror = resolve;
          img.src = fotoUrl;
        });

        // Nama, PR, dan ID
        ctx.fillStyle = '#0f172a';
        ctx.font = `800 ${62 * s}px Inter, sans-serif`;
        ctx.fillText(peserta.nama, w / 2, 1140 * s);

        ctx.fillStyle = '#b91c1c';
        ctx.font = `700 ${40 * s}px Inter, sans-serif`;
        ctx.fillText(peserta.pr, w / 2, 1205 * s);

        ctx.fillStyle = '#334155';
        ctx.font = `700 ${44 * s}px monospace`;
        ctx.fillText(peserta.id, w / 2, 1275 * s);

        // QR Code
        const qrUrl = await generateQrDataUrl(peserta.id, 460 * s);
        if (qrUrl) {
          await new Promise((resolve) => {
            const qrImg = new Image();
            qrImg.onload = () => {
              const qSize = 460 * s;
              const qx = (w - qSize) / 2;
              const qy = 1335 * s;
              ctx.fillStyle = '#ffffff';
              ctx.strokeStyle = '#e2e8f0';
              ctx.lineWidth = 4 * s;
              ctx.beginPath();
              ctx.roundRect(qx - 24 * s, qy - 24 * s, qSize + 48 * s, qSize + 48 * s, 28 * s);
              ctx.fill();
              ctx.stroke();
              ctx.drawImage(qrImg, qx, qy, qSize, qSize);
              resolve();
            };
            qrImg.src = qrUrl;
          });
        }

        // Footer
        ctx.fillStyle = '#0f172a';
        ctx.fillRect(0, h - 160 * s, w, 160 * s);
        ctx.fillStyle = '#fdba74';
        ctx.font = `600 ${28 * s}px Inter, sans-serif`;
        ctx.fillText('SIMPAN ID CARD INI UNTUK SCAN ABSENSI SETIAP SIDANG', w / 2, h - 85 * s);
      }

      async function renderIdCard() {
        if (!state.peserta.length) return;
        const id = document.getElementById('idcard-peserta-select').value || state.peserta[0].id;
        const peserta = state.peserta.find(p => p.id === id) || state.peserta[0];
        const dpi = Number(document.getElementById('idcard-dpi-select').value) || 150;
        await drawIdCardCanvas(peserta, dpi);
      }

      function downloadCanvasPng(filename) {
        const canvas = document.getElementById('idcard-canvas');
        const link = document.createElement('a');
        link.download = filename;
        link.href = canvas.toDataURL('image/png');
        link.click();
      }

      // ============================================================
      // 9. REKAPITULASI & EKSPOR CSV
      // ============================================================
      function renderRekap() {
        const sidangFilter = document.getElementById('rekap-sidang-filter').value;
        const q = (document.getElementById('rekap-search').value || '').toLowerCase();

        const filteredPeserta = state.peserta.filter(p =>
          p.nama.toLowerCase().includes(q) ||
          p.id.toLowerCase().includes(q) ||
          p.pr.toLowerCase().includes(q)
        );

        let hadirCount = 0;
        const rows = filteredPeserta.map(p => {
          const matches = state.absensi.filter(a =>
            a.pesertaId === p.id && (sidangFilter === 'ALL' || a.sidangId === sidangFilter)
          );
          const isHadir = matches.length > 0;
          if (isHadir) hadirCount++;
          const latest = matches[matches.length - 1];
          return `
            <tr class="hover:bg-slate-50/80">
              <td class="px-4 py-3 font-mono text-xs font-bold text-crimson-700">${p.id}</td>
              <td class="px-4 py-3 font-semibold text-slate-900">${p.nama}</td>
              <td class="px-4 py-3 text-xs text-slate-600">${p.pr}</td>
              <td class="px-4 py-3">
                <span class="px-2.5 py-0.5 rounded-full text-xs font-semibold ${isHadir ? 'bg-emerald-50 text-emerald-700 border border-emerald-200' : 'bg-red-50 text-crimson-700 border border-red-200'}">
                  ${isHadir ? (sidangFilter === 'ALL' ? `Hadir (${matches.length} sidang)` : 'Hadir') : 'Belum Hadir'}
                </span>
              </td>
              <td class="px-4 py-3 text-xs text-slate-600">${latest ? formatTime(latest.timestamp) : '-'}</td>
              <td class="px-4 py-3">
                ${latest ? `<span class="text-xs font-semibold ${latest.synced ? 'text-emerald-600' : 'text-orange-600'}">${latest.synced ? 'Synced' : 'Pending'}</span>` : '-'}
              </td>
            </tr>
          `;
        });

        const total = state.peserta.length;
        const pct = total > 0 ? Math.round((hadirCount / total) * 100) : 0;
        document.getElementById('rekap-stat-total').textContent = total;
        document.getElementById('rekap-stat-hadir').textContent = hadirCount;
        document.getElementById('rekap-stat-belum').textContent = Math.max(0, total - hadirCount);
        document.getElementById('rekap-stat-kuorum').textContent = `${pct}%`;

        document.getElementById('rekap-table-body').innerHTML = rows.length
          ? rows.join('')
          : `<tr><td colspan="6" class="px-4 py-8 text-center text-slate-400">Tidak ada data rekap.</td></tr>`;
      }

      function exportCsv() {
        const sidangFilter = document.getElementById('rekap-sidang-filter').value;
        const header = ['ID', 'Nama', 'Asal PR', 'Jabatan', 'Status', 'Waktu Scan', 'Sync'];
        const lines = [header.join(',')];
        state.peserta.forEach(p => {
          const matches = state.absensi.filter(a => a.pesertaId === p.id && (sidangFilter === 'ALL' || a.sidangId === sidangFilter));
          const latest = matches[matches.length - 1];
          lines.push([
            `"${p.id}"`, `"${p.nama}"`, `"${p.pr}"`, `"${p.jabatan || ''}"`,
            `"${latest ? 'Hadir' : 'Belum Hadir'}"`,
            `"${latest ? latest.timestamp : ''}"`,
            `"${latest ? (latest.synced ? 'Synced' : 'Pending') : ''}"`
          ].join(','));
        });
        const blob = new Blob([lines.join('\n')], { type: 'text/csv;charset=utf-8;' });
        const link = document.createElement('a');
        link.href = URL.createObjectURL(blob);
        link.download = `rekap-absensi-konferancab-${sidangFilter}.csv`;
        link.click();
        showToast('CSV berhasil diunduh', 'success');
      }

      // ============================================================
      // 10. AUDIT LOG & BADGES
      // ============================================================
      function addAudit(type, message, pesertaId, sidangNama, synced) {
        state.audit.unshift({ time: new Date().toISOString(), type, message, pesertaId, sidangNama, synced });
        if (state.audit.length > 250) state.audit.pop();
        saveState();
      }

      function renderAudit() {
        const tbody = document.getElementById('audit-table-body');
        if (!state.audit.length) {
          tbody.innerHTML = `<tr><td colspan="5" class="px-4 py-8 text-center text-slate-400">Belum ada aktivitas scan.</td></tr>`;
          return;
        }
        tbody.innerHTML = state.audit.map(log => `
          <tr class="hover:bg-slate-50/80">
            <td class="px-4 py-2.5 text-xs text-slate-600 whitespace-nowrap">${formatTime(log.time)}</td>
            <td class="px-4 py-2.5">
              <span class="px-2 py-0.5 rounded text-[11px] font-bold ${log.type === 'HADIR' ? 'bg-emerald-50 text-emerald-700' : log.type === 'DUPLICATE' ? 'bg-orange-50 text-orange-700' : 'bg-red-50 text-crimson-700'}">${log.type}</span>
              <span class="ml-1.5 text-xs text-slate-700">${log.message}</span>
            </td>
            <td class="px-4 py-2.5 font-mono text-xs font-semibold">${log.pesertaId}</td>
            <td class="px-4 py-2.5 text-xs text-slate-600">${log.sidangNama}</td>
            <td class="px-4 py-2.5 text-xs font-semibold ${log.synced ? 'text-emerald-600' : 'text-orange-600'}">${log.synced ? 'Synced' : 'Pending'}</td>
          </tr>
        `).join('');
      }

      function updateBadges() {
        const qLen = state.queue.length;
        document.getElementById('sidebar-queue-count').textContent = `${qLen} Pending`;
        document.getElementById('sync-queue-badge').textContent = qLen;

        const online = navigator.onLine;
        const netEl = document.getElementById('sidebar-net-status');
        netEl.innerHTML = `<span class="w-2 h-2 rounded-full ${online ? 'bg-emerald-400 animate-pulse' : 'bg-red-400'}"></span> ${online ? 'Online' : 'Offline'}`;
        netEl.className = `inline-flex items-center gap-1.5 font-semibold ${online ? 'text-emerald-400' : 'text-red-400'}`;

        const mob = document.getElementById('mobile-sync-badge');
        mob.innerHTML = `<span class="w-1.5 h-1.5 rounded-full ${state.settings.dbUrl ? (qLen ? 'bg-orange-400' : 'bg-emerald-400') : 'bg-slate-400'}"></span> ${state.settings.dbUrl ? (qLen ? `${qLen} Pending` : 'Synced') : 'Lokal'}`;
      }

      // ============================================================
      // 11. SINKRONISASI DB & OFFLINE QUEUE
      // ============================================================
      async function pushOrQueue(action, data) {
        const url = state.settings.dbUrl;
        if (!url) return;
        const payload = { action, token: state.settings.dbToken || '', data };
        if (!navigator.onLine) {
          state.queue.push({ id: `Q-${Date.now()}`, ...payload, createdAt: new Date().toISOString() });
          saveState();
          return;
        }
        try {
          await fetch(url, {
            method: 'POST',
            headers: { 'Content-Type': 'text/plain;charset=utf-8' },
            body: JSON.stringify(payload)
          });
          if (action === 'absen') {
            const target = state.absensi.find(a => a.pesertaId === data.pesertaId && a.sidangId === data.sidangId);
            if (target) target.synced = true;
            saveState();
          }
        } catch (err) {
          state.queue.push({ id: `Q-${Date.now()}`, ...payload, createdAt: new Date().toISOString() });
          saveState();
        }
      }

      async function flushQueue() {
        if (!state.settings.dbUrl) {
          showToast('Isi URL database terlebih dahulu di menu Sinkronisasi DB.', 'warning');
          return;
        }
        if (!state.queue.length) {
          showToast('Tidak ada antrean offline.', 'info');
          return;
        }
        const remaining = [];
        let sent = 0;
        for (const item of state.queue) {
          try {
            await fetch(state.settings.dbUrl, {
              method: 'POST',
              headers: { 'Content-Type': 'text/plain;charset=utf-8' },
              body: JSON.stringify({ action: item.action, token: state.settings.dbToken || '', data: item.data })
            });
            sent++;
            if (item.action === 'absen') {
              const target = state.absensi.find(a => a.pesertaId === item.data.pesertaId && a.sidangId === item.data.sidangId);
              if (target) target.synced = true;
            }
          } catch (_) {
            remaining.push(item);
          }
        }
        state.queue = remaining;
        saveState();
        showToast(`${sent} antrean terkirim. Sisa: ${remaining.length}`, remaining.length ? 'warning' : 'success');
      }

      async function pullMasterData() {
        if (!state.settings.dbUrl) {
          showToast('URL database belum diatur.', 'warning');
          return;
        }
        try {
          const sep = state.settings.dbUrl.includes('?') ? '&' : '?';
          const res = await fetch(`${state.settings.dbUrl}${sep}action=pull&token=${encodeURIComponent(state.settings.dbToken || '')}`);
          const json = await res.json();
          if (Array.isArray(json.peserta)) state.peserta = json.peserta;
          if (Array.isArray(json.sidang)) state.sidang = json.sidang;
          if (Array.isArray(json.absensi)) state.absensi = json.absensi.map(a => ({ ...a, synced: true }));
          saveState();
          renderSidangSelects();
          renderSidangTable();
          renderPesertaTable();
          renderRekap();
          showToast('Data berhasil ditarik dari database!', 'success');
        } catch (err) {
          showToast('Gagal menarik data. Pastikan endpoint mendukung GET JSON & CORS.', 'error');
        }
      }

      // ============================================================
      // 12. EVENT LISTENERS & INISIALISASI
      // ============================================================
      function bindEvents() {
        // Sidebar & Tab
        document.getElementById('btn-mobile-menu').addEventListener('click', openSidebar);
        document.getElementById('btn-close-sidebar').addEventListener('click', closeSidebar);
        document.getElementById('sidebar-overlay').addEventListener('click', closeSidebar);
        document.querySelectorAll('.nav-btn').forEach(btn => btn.addEventListener('click', () => switchTab(btn.dataset.tab)));

        // Clock
        setInterval(() => {
          document.getElementById('live-clock').textContent = new Date().toLocaleTimeString('id-ID') + ' WIB';
        }, 1000);

        // Scanner
        document.getElementById('btn-start-scan').addEventListener('click', startCamera);
        document.getElementById('btn-stop-scan').addEventListener('click', stopCamera);
        document.getElementById('scanner-sidang-select').addEventListener('change', updateMiniStats);
        document.getElementById('form-manual-scan').addEventListener('submit', (e) => {
          e.preventDefault();
          const input = document.getElementById('manual-scan-input');
          handleScanCode(input.value);
          input.value = '';
        });

        // Sidang Form
        document.getElementById('form-sidang').addEventListener('submit', (e) => {
          e.preventDefault();
          const editId = document.getElementById('sidang-edit-id').value;
          const nama = document.getElementById('sidang-nama').value.trim();
          const ket = document.getElementById('sidang-ket').value.trim();
          const aktif = document.getElementById('sidang-aktif').checked;
          if (editId) {
            const target = state.sidang.find(s => s.id === editId);
            if (target) Object.assign(target, { nama, ket, aktif });
          } else {
            state.sidang.push({ id: `S-${Date.now()}`, nama, ket, aktif });
          }
          saveState();
          renderSidangTable();
          renderSidangSelects();
          e.target.reset();
          document.getElementById('sidang-edit-id').value = '';
          document.getElementById('sidang-form-title').innerHTML = `<i data-lucide="plus-circle" class="w-4 h-4 text-orange-600"></i> Tambah Sidang Baru`;
          document.getElementById('btn-cancel-sidang').classList.add('hidden');
          showToast('Sidang disimpan', 'success');
        });
        document.getElementById('btn-cancel-sidang').addEventListener('click', () => {
          document.getElementById('form-sidang').reset();
          document.getElementById('sidang-edit-id').value = '';
          document.getElementById('btn-cancel-sidang').classList.add('hidden');
        });
        document.getElementById('sidang-table-body').addEventListener('click', (e) => {
          const btn = e.target.closest('button[data-action]');
          if (!btn) return;
          const { action, id } = btn.dataset;
          const s = state.sidang.find(x => x.id === id);
          if (!s) return;
          if (action === 'toggle-sidang') {
            s.aktif = !s.aktif;
            saveState(); renderSidangTable(); renderSidangSelects();
          } else if (action === 'edit-sidang') {
            document.getElementById('sidang-edit-id').value = s.id;
            document.getElementById('sidang-nama').value = s.nama;
            document.getElementById('sidang-ket').value = s.ket || '';
            document.getElementById('sidang-aktif').checked = s.aktif;
            document.getElementById('sidang-form-title').textContent = 'Edit Sidang';
            document.getElementById('btn-cancel-sidang').classList.remove('hidden');
          } else if (action === 'delete-sidang') {
            state.sidang = state.sidang.filter(x => x.id !== id);
            saveState(); renderSidangTable(); renderSidangSelects();
            showToast('Sidang dihapus', 'info');
          }
        });

        // Peserta Foto Compress
        document.getElementById('peserta-foto-input').addEventListener('change', async (e) => {
          const file = e.target.files[0];
          if (!file) return;
          try {
            const compressed = await compressImageFile(file);
            document.getElementById('peserta-foto-base64').value = compressed;
            document.getElementById('peserta-foto-preview').src = compressed;
            showToast('Foto dikompresi otomatis', 'success');
          } catch (_) {
            showToast('Gagal memproses gambar', 'error');
          }
        });

        // Peserta Form
        document.getElementById('form-peserta').addEventListener('submit', async (e) => {
          e.preventDefault();
          const editId = document.getElementById('peserta-edit-id').value;
          const id = document.getElementById('peserta-id').value.trim().toUpperCase();
          const nama = document.getElementById('peserta-nama').value.trim();
          const pr = document.getElementById('peserta-pr').value.trim();
          const jabatan = document.getElementById('peserta-jabatan').value.trim() || 'Delegasi';
          const foto = document.getElementById('peserta-foto-base64').value;

          const data = { id, nama, pr, jabatan, foto, dummy: false };
          if (editId) {
            const idx = state.peserta.findIndex(p => p.id === editId);
            if (idx > -1) state.peserta[idx] = { ...state.peserta[idx], ...data };
          } else {
            if (state.peserta.some(p => p.id === id)) {
              showToast(`ID ${id} sudah digunakan!`, 'error');
              return;
            }
            state.peserta.push(data);
          }
          saveState();
          renderPesertaTable();
          updateMiniStats();
          e.target.reset();
          document.getElementById('peserta-edit-id').value = '';
          document.getElementById('peserta-foto-base64').value = '';
          document.getElementById('peserta-foto-preview').src = 'https://placehold.co/100x100/fee2e2/b91c1c?text=Foto';
          document.getElementById('btn-cancel-peserta').classList.add('hidden');
          showToast('Peserta disimpan', 'success');
          await pushOrQueue('upsert_peserta', data);
        });
        document.getElementById('peserta-search').addEventListener('input', renderPesertaTable);
        document.getElementById('peserta-table-body').addEventListener('click', (e) => {
          const btn = e.target.closest('button[data-action]');
          if (!btn) return;
          const { action, id } = btn.dataset;
          const p = state.peserta.find(x => x.id === id);
          if (!p) return;
          if (action === 'edit-peserta') {
            document.getElementById('peserta-edit-id').value = p.id;
            document.getElementById('peserta-id').value = p.id;
            document.getElementById('peserta-nama').value = p.nama;
            document.getElementById('peserta-pr').value = p.pr;
            document.getElementById('peserta-jabatan').value = p.jabatan || '';
            document.getElementById('peserta-foto-base64').value = p.foto || '';
            document.getElementById('peserta-foto-preview').src = p.foto || getPlaceholderAvatar(p.nama);
            document.getElementById('btn-cancel-peserta').classList.remove('hidden');
          } else if (action === 'delete-peserta') {
            state.peserta = state.peserta.filter(x => x.id !== id);
            saveState(); renderPesertaTable(); updateMiniStats();
            showToast('Peserta dihapus', 'info');
          }
        });
        document.getElementById('btn-cancel-peserta').addEventListener('click', () => {
          document.getElementById('form-peserta').reset();
          document.getElementById('peserta-edit-id').value = '';
          document.getElementById('btn-cancel-peserta').classList.add('hidden');
        });
        document.getElementById('btn-delete-dummy').addEventListener('click', () => {
          const before = state.peserta.length;
          state.peserta = state.peserta.filter(p => !p.dummy);
          saveState(); renderPesertaTable(); updateMiniStats();
          showToast(`${before - state.peserta.length} data dummy dihapus`, 'success');
        });
        document.getElementById('btn-reset-all-data').addEventListener('click', () => {
          requirePin(() => {
            state = getDefaultState();
            saveState();
            renderSidangSelects(); renderSidangTable(); renderPesertaTable(); renderRekap(); renderAudit();
            showToast('Semua data telah direset ke default', 'info');
          }, 'Verifikasi Reset Data', 'Masukkan PIN Admin untuk mereset seluruh data aplikasi.');
        });
        // Import CSV/JSON
        document.getElementById('import-peserta-file').addEventListener('change', (e) => {
          const file = e.target.files[0];
          if (!file) return;
          const reader = new FileReader();
          reader.onload = (ev) => {
            const text = ev.target.result;
            let added = 0;
            try {
              if (file.name.endsWith('.json')) {
                const arr = JSON.parse(text);
                arr.forEach(item => {
                  if (item.id && item.nama && !state.peserta.some(p => p.id === item.id.toUpperCase())) {
                    state.peserta.push({ id: item.id.toUpperCase(), nama: item.nama, pr: item.pr || '-', jabatan: item.jabatan || 'Delegasi', foto: item.foto || '', dummy: false });
                    added++;
                  }
                });
              } else {
                const lines = text.split(/\r?\n/).filter(Boolean);
                lines.slice(1).forEach(line => {
                  const [id, nama, pr, jabatan] = line.split(',').map(s => (s || '').replace(/^"|"$/g, '').trim());
                  if (id && nama && !state.peserta.some(p => p.id === id.toUpperCase())) {
                    state.peserta.push({ id: id.toUpperCase(), nama, pr: pr || '-', jabatan: jabatan || 'Delegasi', foto: '', dummy: false });
                    added++;
                  }
                });
              }
              saveState(); renderPesertaTable(); updateMiniStats();
              showToast(`${added} peserta berhasil diimpor!`, 'success');
            } catch (_) {
              showToast('Format file CSV/JSON tidak valid.', 'error');
            }
          };
          reader.readAsText(file);
        });

        // ID Card
        document.getElementById('idcard-peserta-select').addEventListener('change', renderIdCard);
        document.getElementById('idcard-dpi-select').addEventListener('change', renderIdCard);
        document.getElementById('btn-render-idcard').addEventListener('click', renderIdCard);
        document.getElementById('btn-download-idcard').addEventListener('click', () => {
          const id = document.getElementById('idcard-peserta-select').value || 'PESERTA';
          downloadCanvasPng(`IDCARD-${id}-B4.png`);
        });
        document.getElementById('btn-download-batch-idcard').addEventListener('click', async () => {
          const prog = document.getElementById('batch-progress');
          prog.classList.remove('hidden');
          const dpi = Number(document.getElementById('idcard-dpi-select').value) || 150;
          for (let i = 0; i < state.peserta.length; i++) {
            const p = state.peserta[i];
            prog.textContent = `Merender ${i + 1} / ${state.peserta.length}: ${p.id}...`;
            await drawIdCardCanvas(p, dpi);
            downloadCanvasPng(`IDCARD-${p.id}-B4.png`);
            await new Promise(r => setTimeout(r, 350));
          }
          prog.textContent = 'Batch selesai diunduh!';
          setTimeout(() => prog.classList.add('hidden'), 2500);
        });

        // Rekap
        document.getElementById('rekap-sidang-filter').addEventListener('change', renderRekap);
        document.getElementById('rekap-search').addEventListener('input', renderRekap);
        document.getElementById('btn-export-csv').addEventListener('click', exportCsv);
        document.getElementById('btn-print-rekap').addEventListener('click', () => window.print());
        document.getElementById('btn-rekap-pull').addEventListener('click', pullMasterData);

        // Sync DB
        document.getElementById('db-url-input').value = state.settings.dbUrl || '';
        document.getElementById('db-token-input').value = state.settings.dbToken || '';
        document.getElementById('btn-save-db').addEventListener('click', () => {
          requirePin(() => {
            state.settings.dbUrl = document.getElementById('db-url-input').value.trim();
            state.settings.dbToken = document.getElementById('db-token-input').value.trim();
            saveState();
            showToast('Pengaturan endpoint DB disimpan', 'success');
          }, 'Verifikasi Simpan URL DB', 'Masukkan PIN Admin untuk mengubah konfigurasi database.');
        });
        document.getElementById('btn-test-db').addEventListener('click', async () => {
          const url = document.getElementById('db-url-input').value.trim();
          const resBox = document.getElementById('db-test-result');
          if (!url) {
            showToast('Masukkan URL endpoint terlebih dahulu', 'warning');
            return;
          }
          resBox.className = 'rounded-xl p-3 text-xs font-medium border bg-slate-50 border-slate-200 text-slate-700';
          resBox.textContent = 'Menguji koneksi...';
          resBox.classList.remove('hidden');
          try {
            const sep = url.includes('?') ? '&' : '?';
            const res = await fetch(`${url}${sep}action=ping`);
            resBox.className = 'rounded-xl p-3 text-xs font-medium border bg-emerald-50 border-emerald-200 text-emerald-800';
            resBox.textContent = `Koneksi merespons dengan status HTTP ${res.status}.`;
          } catch (err) {
            resBox.className = 'rounded-xl p-3 text-xs font-medium border bg-red-50 border-red-200 text-crimson-800';
            resBox.textContent = 'Gagal terhubung (periksa URL, koneksi internet, atau izin CORS Web App).';
          }
        });
        document.getElementById('btn-flush-queue').addEventListener('click', flushQueue);
        document.getElementById('btn-pull-master').addEventListener('click', pullMasterData);
        document.getElementById('btn-quick-sync').addEventListener('click', async () => {
          await flushQueue();
          if (state.settings.dbUrl) await pullMasterData();
        });

        // Audit
        document.getElementById('btn-clear-audit').addEventListener('click', () => {
          state.audit = [];
          saveState();
          renderAudit();
        });

        // PIN Modal
        document.getElementById('btn-toggle-pin-modal').addEventListener('click', openPinSetupModal);
        document.getElementById('btn-close-pin-modal').addEventListener('click', () => {
          document.getElementById('pin-modal').classList.add('hidden');
        });
        document.getElementById('btn-confirm-pin').addEventListener('click', () => {
          const val = document.getElementById('pin-modal-input').value.trim();
          if (pinCallback) {
            if (val === state.settings.adminPin) {
              document.getElementById('pin-modal').classList.add('hidden');
              const fn = pinCallback; pinCallback = null; fn();
            } else {
              showToast('PIN salah!', 'error');
            }
          } else {
            state.settings.adminPin = val;
            saveState();
            document.getElementById('pin-modal').classList.add('hidden');
            showToast(val ? 'PIN Admin diaktifkan' : 'PIN Admin dinonaktifkan', 'success');
          }
        });
        document.getElementById('btn-disable-pin').addEventListener('click', () => {
          state.settings.adminPin = '';
          saveState();
          document.getElementById('pin-modal').classList.add('hidden');
          showToast('PIN Admin dihapus', 'info');
        });

        // Network status
        window.addEventListener('online', () => { updateBadges(); flushQueue(); });
        window.addEventListener('offline', updateBadges);
      }

      function init() {
        lucide.createIcons();
        bindEvents();
        renderSidangSelects();
        renderSidangTable();
        renderPesertaTable();
        renderIdCardSelect();
        renderRekap();
        renderAudit();
        updateBadges();
      }

      window.addEventListener('DOMContentLoaded', init);
    })();
  </script>
</body>
</html>
