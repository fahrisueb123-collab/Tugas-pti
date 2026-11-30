<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BakatPNJ - PNJ TalentHub | Temukan & Kelompokkan Partner Bakat Kampus</title>
    
    <!-- Google Fonts: Plus Jakarta Sans & Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet">
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>

    <!-- Konfigurasi Tailwind Custom Colors & Fonts -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Plus Jakarta Sans', 'sans-serif'],
                    },
                    colors: {
                        pnj: {
                            teal: '#0D9488',
                            dark: '#0F766E',
                            light: '#CCFBF1',
                            amber: '#F59E0B',
                            amberLight: '#FEF3C7',
                            bg: '#F8FAFC'
                        }
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #F8FAFC;
            color: #0F172A;
            overflow-x: hidden;
        }
        h1, h2, h3, h4, .font-heading {
            font-family: 'Plus Jakarta Sans', sans-serif;
        }
        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #F1F5F9;
        }
        ::-webkit-scrollbar-thumb {
            background: #CBD5E1;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #94A3B8;
        }
        /* Animasi Halus */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(8px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .animate-fade-in {
            animation: fadeIn 0.3s ease-out forwards;
        }
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="antialiased min-h-screen flex flex-col">

    <!-- NAVBAR STICKY -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-xs">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
            <!-- Brand Logo -->
            <div class="flex items-center gap-3 cursor-pointer" onclick="switchTab('klaster')">
                <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-pnj-teal to-pnj-dark flex items-center justify-center text-white shadow-md shadow-teal-600/20">
                    <i data-lucide="layers" class="w-6 h-6"></i>
                </div>
                <div>
                    <div class="flex items-center gap-1.5">
                        <span class="font-heading font-extrabold text-xl tracking-tight text-slate-900">Bakat<span class="text-pnj-teal">PNJ</span></span>
                        <span class="text-[10px] font-bold uppercase tracking-wider px-2 py-0.5 rounded-full bg-pnj-amberLight text-amber-800 border border-amber-300">TalentHub</span>
                    </div>
                    <p class="text-[11px] text-slate-500 hidden sm:block">Politeknik Negeri Jakarta</p>
                </div>
            </div>

            <!-- Action Buttons Header -->
            <div class="flex items-center gap-2 sm:gap-3">
                <button onclick="openModal('modal-buat-grup')" class="inline-flex items-center gap-1.5 px-3 sm:px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold text-pnj-dark bg-teal-50 hover:bg-teal-100 border border-teal-200 transition-all cursor-pointer">
                    <i data-lucide="users" class="w-4 h-4"></i>
                    <span class="hidden sm:inline">+ Buat Grup / Cari Tim</span>
                    <span class="sm:hidden">+ Grup</span>
                </button>
                <button onclick="openModal('modal-daftar-bakat')" class="inline-flex items-center gap-1.5 px-3.5 sm:px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold text-white bg-pnj-teal hover:bg-pnj-dark shadow-sm shadow-teal-600/25 transition-all cursor-pointer">
                    <i data-lucide="sparkles" class="w-4 h-4 text-amber-300"></i>
                    <span>+ Daftarkan Bakatku</span>
                </button>
            </div>
        </div>
    </header>

    <!-- HERO SECTION RINGKAS -->
    <section class="relative bg-gradient-to-br from-teal-900 via-pnj-dark to-pnj-teal text-white overflow-hidden">
        <!-- Dekorasi Latar -->
        <div class="absolute inset-0 opacity-10 pointer-events-none">
            <div class="absolute -top-24 -right-24 w-96 h-96 rounded-full bg-amber-400 blur-3xl"></div>
            <div class="absolute -bottom-24 -left-24 w-80 h-80 rounded-full bg-teal-300 blur-3xl"></div>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 sm:py-11 relative z-10">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                <!-- Teks Utama -->
                <div class="lg:col-span-7 space-y-4">
                    <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/10 backdrop-blur-sm border border-white/20 text-xs font-medium text-amber-300">
                        <span class="w-2 h-2 rounded-full bg-amber-400 animate-pulse"></span>
                        Khusus Mahasiswa Aktif Politeknik Negeri Jakarta (Semua Jurusan)
                    </div>
                    <h1 class="text-2xl sm:text-3xl lg:text-4xl font-extrabold leading-tight tracking-tight">
                        Temukan Partner Bakatmu di <span class="text-amber-400">PNJ</span>
                    </h1>
                    <p class="text-teal-50 text-sm sm:text-base max-w-2xl leading-relaxed">
                        Punya skill gitar tapi belum nemu pemain <strong>keyboard</strong> & <strong>bass</strong>? Atau butuh partner proyek & kreatif lintas jurusan? Kelompokkan keahlian dan bentuk tim impianmu di sini.
                    </p>
                    <div class="pt-1 flex flex-wrap gap-3">
                        <button onclick="openModal('modal-daftar-bakat')" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-pnj-amber hover:bg-amber-400 text-slate-950 font-bold text-sm shadow-lg shadow-amber-500/20 transition-all cursor-pointer">
                            <i data-lucide="user-plus" class="w-4 h-4"></i>
                            Daftarkan Bakatku Sekarang
                        </button>
                        <button onclick="switchTab('grup')" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-white/15 hover:bg-white/25 text-white border border-white/25 font-semibold text-sm backdrop-blur-xs transition-all cursor-pointer">
                            <i data-lucide="search" class="w-4 h-4"></i>
                            Lihat Grup Butuh Anggota
                        </button>
                    </div>
                </div>

                <!-- Statistik Ringkas Real-time -->
                <div class="lg:col-span-5 grid grid-cols-3 gap-3 sm:gap-4">
                    <div class="bg-white/10 backdrop-blur-md border border-white/15 rounded-2xl p-4 text-center">
                        <div class="w-9 h-9 mx-auto mb-2 rounded-xl bg-amber-400/20 text-amber-300 flex items-center justify-center">
                            <i data-lucide="users" class="w-5 h-5"></i>
                        </div>
                        <div id="stat-total-talenta" class="text-2xl sm:text-3xl font-extrabold font-heading text-white">16</div>
                        <div class="text-[11px] sm:text-xs text-teal-100 mt-0.5 font-medium">Talenta Terdaftar</div>
                    </div>
                    <div class="bg-white/10 backdrop-blur-md border border-white/15 rounded-2xl p-4 text-center">
                        <div class="w-9 h-9 mx-auto mb-2 rounded-xl bg-teal-300/20 text-teal-200 flex items-center justify-center">
                            <i data-lucide="grid" class="w-5 h-5"></i>
                        </div>
                        <div id="stat-total-klaster" class="text-2xl sm:text-3xl font-extrabold font-heading text-white">12</div>
                        <div class="text-[11px] sm:text-xs text-teal-100 mt-0.5 font-medium">Klaster Keahlian</div>
                    </div>
                    <div class="bg-white/10 backdrop-blur-md border border-white/15 rounded-2xl p-4 text-center">
                        <div class="w-9 h-9 mx-auto mb-2 rounded-xl bg-emerald-400/20 text-emerald-300 flex items-center justify-center">
                            <i data-lucide="flame" class="w-5 h-5"></i>
                        </div>
                        <div id="stat-total-grup" class="text-2xl sm:text-3xl font-extrabold font-heading text-white">4</div>
                        <div class="text-[11px] sm:text-xs text-teal-100 mt-0.5 font-medium">Grup Cari Anggota</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- NAVIGASI TAB UTAMA -->
    <div class="bg-white border-b border-slate-200 sticky top-16 z-30">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <nav class="flex space-x-2 sm:space-x-6 overflow-x-auto no-scrollbar py-2" aria-label="Tabs">
                <button id="tab-btn-klaster" onclick="switchTab('klaster')" class="tab-btn active flex items-center gap-2 px-4 py-2.5 rounded-xl text-sm font-bold whitespace-nowrap transition-all cursor-pointer bg-teal-50 text-pnj-dark border border-teal-200">
                    <i data-lucide="boxes" class="w-4 h-4"></i>
                    <span>Klaster Pengelompokan Bakat</span>
                </button>
                <button id="tab-btn-grup" onclick="switchTab('grup')" class="tab-btn flex items-center gap-2 px-4 py-2.5 rounded-xl text-sm font-semibold whitespace-nowrap transition-all cursor-pointer text-slate-600 hover:bg-slate-100">
                    <i data-lucide="puzzle" class="w-4 h-4"></i>
                    <span>Grup & Slot Tim</span>
                    <span id="badge-open-slots" class="ml-1 px-2 py-0.5 text-xs font-bold rounded-full bg-amber-100 text-amber-800">8 Slot Kosong</span>
                </button>
                <button id="tab-btn-direktori" onclick="switchTab('direktori')" class="tab-btn flex items-center gap-2 px-4 py-2.5 rounded-xl text-sm font-semibold whitespace-nowrap transition-all cursor-pointer text-slate-600 hover:bg-slate-100">
                    <i data-lucide="contact" class="w-4 h-4"></i>
                    <span>Semua Direktori Mahasiswa</span>
                </button>
            </nav>
        </div>
    </div>

    <!-- KONTEN UTAMA -->
    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8">

        <!-- ========================================================= -->
        <!-- TAB 1: KLASTER PENGELOMPOKAN BAKAT (GROUPING VIEW)         -->
        <!-- ========================================================= -->
        <section id="view-klaster" class="space-y-6 animate-fade-in">
            <!-- Bar Filter Kategori & Jurusan -->
            <div class="bg-white p-4 sm:p-5 rounded-2xl border border-slate-200 shadow-xs space-y-4">
                <div class="flex flex-col md:flex-row md:items-center justify-between gap-4">
                    <div>
                        <h2 class="text-lg font-bold text-slate-900 flex items-center gap-2">
                            <i data-lucide="network" class="w-5 h-5 text-pnj-teal"></i>
                            Pengelompokan Otomatis Berdasarkan Keahlian
                        </h2>
                        <p class="text-xs sm:text-sm text-slate-500">Pilih kategori atau jurusan untuk menemukan kumpulan mahasiswa dengan bakat spesifik (misal: Keyboard, Bass, Gitar).</p>
                    </div>
                    <!-- Filter Jurusan -->
                    <div class="w-full md:w-72">
                        <label for="filter-jurusan-klaster" class="sr-only">Filter Jurusan PNJ</label>
                        <div class="relative">
                            <select id="filter-jurusan-klaster" onchange="renderKlasterView()" class="w-full pl-3 pr-9 py-2.5 text-sm bg-slate-50 border border-slate-200 rounded-xl font-medium text-slate-700 focus:outline-none focus:ring-2 focus:ring-pnj-teal">
                                <option value="Semua">Semua Jurusan PNJ (7 Jurusan)</option>
                                <option value="Teknik Informatika & Komputer">Teknik Informatika & Komputer (TIK)</option>
                                <option value="Teknik Elektro">Teknik Elektro</option>
                                <option value="Teknik Mesin">Teknik Mesin</option>
                                <option value="Teknik Sipil">Teknik Sipil</option>
                                <option value="Akuntansi">Akuntansi</option>
                                <option value="Administrasi Niaga">Administrasi Niaga</option>
                                <option value="Teknik Grafika & Penerbitan">Teknik Grafika & Penerbitan (TGP)</option>
                            </select>
                        </div>
                    </div>
                </div>

                <!-- Pills Kategori Utama -->
                <div id="category-pills" class="flex items-center gap-2 overflow-x-auto pb-1 no-scrollbar">
                    <!-- Di-render dinamis oleh JS -->
                </div>
            </div>

            <!-- Grid Kartu Klaster Keahlian -->
            <div id="klaster-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
                <!-- Kartu klaster keahlian (misal: Pemain Keyboard, Pemain Bass, Gitaris, dll) di-render di sini -->
            </div>
        </section>

        <!-- ========================================================= -->
        <!-- TAB 2: GRUP & SLOT TIM (BAND / TEAM MATCHMAKING)          -->
        <!-- ========================================================= -->
        <section id="view-grup" class="hidden space-y-6 animate-fade-in">
            <div class="bg-white p-4 sm:p-5 rounded-2xl border border-slate-200 shadow-xs flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                <div>
                    <h2 class="text-lg font-bold text-slate-900 flex items-center gap-2">
                        <i data-lucide="music" class="w-5 h-5 text-pnj-amber"></i>
                        Grup Band & Tim Proyek PNJ yang Mencari Anggota
                    </h2>
                    <p class="text-xs sm:text-sm text-slate-500">Klik <strong>"Cari Kandidat"</strong> pada slot kosong (misal: Butuh Keyboardist) untuk melihat rekomendasi otomatis mahasiswa PNJ yang cocok!</p>
                </div>
                <button onclick="openModal('modal-buat-grup')" class="inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-pnj-teal hover:bg-pnj-dark text-white font-semibold text-sm transition-all shrink-0 cursor-pointer">
                    <i data-lucide="plus-circle" class="w-4 h-4"></i>
                    Buat Grup Baru
                </button>
            </div>

            <!-- Grid Kartu Grup -->
            <div id="grup-grid" class="grid grid-cols-1 lg:grid-cols-2 gap-6">
                <!-- Kartu Grup di-render di sini -->
            </div>
        </section>

        <!-- ========================================================= -->
        <!-- TAB 3: SEMUA DIREKTORI MAHASISWA                          -->
        <!-- ========================================================= -->
        <section id="view-direktori" class="hidden space-y-6 animate-fade-in">
            <div class="bg-white p-4 sm:p-5 rounded-2xl border border-slate-200 shadow-xs space-y-4">
                <div class="grid grid-cols-1 md:grid-cols-12 gap-3">
                    <!-- Pencarian Teks -->
                    <div class="md:col-span-6 relative">
                        <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
                        <input type="text" id="search-direktori" oninput="renderDirektoriView()" placeholder="Cari nama, skill (cth: keyboard, bass, gitar), atau genre..." class="w-full pl-10 pr-4 py-2.5 text-sm bg-slate-50 border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-pnj-teal">
                    </div>
                    <!-- Filter Kategori -->
                    <div class="md:col-span-3">
                        <select id="filter-kat-direktori" onchange="renderDirektoriView()" class="w-full px-3 py-2.5 text-sm bg-slate-50 border border-slate-200 rounded-xl font-medium text-slate-700 focus:outline-none focus:ring-2 focus:ring-pnj-teal">
                            <option value="Semua">Semua Kategori</option>
                            <option value="Musik & Band">Musik & Band</option>
                            <option value="Film & Multimedia">Film & Multimedia</option>
                            <option value="Teknologi & Coding">Teknologi & Coding</option>
                            <option value="Desain & Visual">Desain & Visual</option>
                            <option value="Olahraga & Esports">Olahraga & Esports</option>
                        </select>
                    </div>
                    <!-- Filter Status -->
                    <div class="md:col-span-3">
                        <select id="filter-status-direktori" onchange="renderDirektoriView()" class="w-full px-3 py-2.5 text-sm bg-slate-50 border border-slate-200 rounded-xl font-medium text-slate-700 focus:outline-none focus:ring-2 focus:ring-pnj-teal">
                            <option value="Semua">Semua Status</option>
                            <option value="Tersedia">Tersedia / Cari Tim</option>
                            <option value="Sudah punya grup">Sudah Punya Grup</option>
                        </select>
                    </div>
                </div>
            </div>

            <!-- Grid Profil Mahasiswa -->
            <div id="direktori-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5">
                <!-- Kartu profil mahasiswa di-render di sini -->
            </div>
        </section>

    </main>

    <!-- FOOTER -->
    <footer class="bg-white border-t border-slate-200 mt-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500">
            <div class="flex items-center gap-2">
                <span class="font-heading font-bold text-slate-800">Bakat<span class="text-pnj-teal">PNJ</span></span>
                <span>•</span>
                <span>Platform Kolaborasi Bakat & Minat Mahasiswa Politeknik Negeri Jakarta</span>
            </div>
            <div class="flex items-center gap-4">
                <button onclick="resetDemoData()" class="text-slate-400 hover:text-rose-600 underline cursor-pointer transition-colors">
                    Reset Data Demo Awal
                </button>
            </div>
        </div>
    </footer>

    <!-- ========================================================= -->
    <!-- MODAL 1: DAFTARKAN BAKAT MAHASISWA PNJ                    -->
    <!-- ========================================================= -->
    <div id="modal-daftar-bakat" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-xs p-4 overflow-y-auto">
        <div class="bg-white rounded-2xl max-w-lg w-full shadow-2xl border border-slate-200 overflow-hidden my-8 animate-fade-in">
            <div class="px-6 py-4 bg-gradient-to-r from-pnj-dark to-pnj-teal text-white flex items-center justify-between">
                <div class="flex items-center gap-2">
                    <i data-lucide="sparkles" class="w-5 h-5 text-amber-300"></i>
                    <h3 class="font-bold text-lg">Daftarkan Bakat Mahasiswa PNJ</h3>
                </div>
                <button onclick="closeModal('modal-daftar-bakat')" class="p-1 rounded-lg hover:bg-white/20 transition-colors cursor-pointer">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <form id="form-daftar-bakat" onsubmit="handleDaftarBakat(event)" class="p-6 space-y-4 max-h-[80vh] overflow-y-auto">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Nama Lengkap *</label>
                        <input type="text" id="input-nama" required placeholder="cth: Bima Sakti" class="w-full px-3.5 py-2 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-pnj-teal focus:outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Angkatan *</label>
                        <select id="input-angkatan" required class="w-full px-3.5 py-2 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-pnj-teal focus:outline-none">
                            <option value="2026">2026</option>
                            <option value="2025" selected>2025</option>
                            <option value="2024">2024</option>
                            <option value="2023">2023</option>
                        </select>
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">Jurusan di PNJ *</label>
                    <select id="input-jurusan" required class="w-full px-3.5 py-2 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-pnj-teal focus:outline-none">
                        <option value="Teknik Informatika & Komputer">Teknik Informatika & Komputer (TIK)</option>
                        <option value="Teknik Elektro">Teknik Elektro</option>
                        <option value="Teknik Mesin">Teknik Mesin</option>
                        <option value="Teknik Sipil">Teknik Sipil</option>
                        <option value="Akuntansi">Akuntansi</option>
                        <option value="Administrasi Niaga">Administrasi Niaga</option>
                        <option value="Teknik Grafika & Penerbitan">Teknik Grafika & Penerbitan (TGP)</option>
                    </select>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Kategori Bakat *</label>
                        <select id="input-kategori" onchange="updateSkillSuggestions()" required class="w-full px-3.5 py-2 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-pnj-teal focus:outline-none">
                            <option value="Musik & Band">Musik & Band</option>
                            <option value="Film & Multimedia">Film & Multimedia</option>
                            <option value="Teknologi & Coding">Teknologi & Coding</option>
                            <option value="Desain & Visual">Desain & Visual</option>
                            <option value="Olahraga & Esports">Olahraga & Esports</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Skill / Instrumen Utama *</label>
                        <input type="text" id="input-skill" list="skill-suggestions" required placeholder="cth: Keyboard, Bass, Gitar" class="w-full px-3.5 py-2 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-pnj-teal focus:outline-none">
                        <datalist id="skill-suggestions">
                            <option value="Keyboard">
                            <option value="Bass">
                            <option value="Gitar">
                            <option value="Drum">
                            <option value="Vokal">
                            <option value="Kameramen">
                            <option value="Video Editor">
                            <option value="Frontend Dev">
                            <option value="Backend Dev">
                            <option value="UI/UX Designer">
                        </datalist>
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Tingkat Kemahiran *</label>
                        <select id="input-level" required class="w-full px-3.5 py-2 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-pnj-teal focus:outline-none">
                            <option value="Pemula">Pemula (Baru belajar & eksplor)</option>
                            <option value="Menengah" selected>Menengah (Siap latihan & tampil)</option>
                            <option value="Mahir">Mahir (Berpengalaman / Panggung)</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Genre / Spesialisasi *</label>
                        <input type="text" id="input-genre" required placeholder="cth: Pop, Jazz, Indie, Web App" class="w-full px-3.5 py-2 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-pnj-teal focus:outline-none">
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">Bio Singkat / Pengalaman</label>
                    <textarea id="input-bio" rows="2" placeholder="Ceritakan sedikit gaya bermain, alat yang dimiliki, atau tujuan mencari partner..." class="w-full px-3.5 py-2 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-pnj-teal focus:outline-none"></textarea>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Username Instagram *</label>
                        <input type="text" id="input-ig" required placeholder="@username_pnj" class="w-full px-3.5 py-2 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-pnj-teal focus:outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">No. WhatsApp *</label>
                        <input type="text" id="input-wa" required placeholder="0812xxxxxxxx" class="w-full px-3.5 py-2 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-pnj-teal focus:outline-none">
                    </div>
                </div>

                <div class="pt-3 flex items-center justify-end gap-2 border-t border-slate-100">
                    <button type="button" onclick="closeModal('modal-daftar-bakat')" class="px-4 py-2 rounded-xl text-sm font-semibold text-slate-600 hover:bg-slate-100 cursor-pointer">Batal</button>
                    <button type="submit" class="px-5 py-2 rounded-xl text-sm font-bold text-white bg-pnj-teal hover:bg-pnj-dark shadow-sm cursor-pointer">Simpan & Masuk Klaster</button>
                </div>
            </form>
        </div>
    </div>

    <!-- ========================================================= -->
    <!-- MODAL 2: BUAT GRUP / CARI PARTNER                         -->
    <!-- ========================================================= -->
    <div id="modal-buat-grup" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-xs p-4 overflow-y-auto">
        <div class="bg-white rounded-2xl max-w-lg w-full shadow-2xl border border-slate-200 overflow-hidden my-8 animate-fade-in">
            <div class="px-6 py-4 bg-gradient-to-r from-slate-900 to-slate-800 text-white flex items-center justify-between">
                <div class="flex items-center gap-2">
                    <i data-lucide="users" class="w-5 h-5 text-amber-400"></i>
                    <h3 class="font-bold text-lg">Buat Grup / Cari Partner Tim</h3>
                </div>
                <button onclick="closeModal('modal-buat-grup')" class="p-1 rounded-lg hover:bg-white/20 transition-colors cursor-pointer">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <form id="form-buat-grup" onsubmit="handleBuatGrup(event)" class="p-6 space-y-4 max-h-[80vh] overflow-y-auto">
                <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">Nama Grup / Proyek *</label>
                    <input type="text" id="grup-nama" required placeholder="cth: Band Akustik Wisuda PNJ" class="w-full px-3.5 py-2 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-pnj-teal focus:outline-none">
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Kategori Grup *</label>
                        <select id="grup-kategori" required class="w-full px-3.5 py-2 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-pnj-teal focus:outline-none">
                            <option value="Musik & Band">Musik & Band</option>
                            <option value="Film & Multimedia">Film & Multimedia</option>
                            <option value="Teknologi & Coding">Teknologi & Coding</option>
                            <option value="Desain & Visual">Desain & Visual</option>
                            <option value="Olahraga & Esports">Olahraga & Esports</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Nama Inisiator & Role Kamu *</label>
                        <input type="text" id="grup-inisiator" required placeholder="cth: Rizky (Gitar)" class="w-full px-3.5 py-2 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-pnj-teal focus:outline-none">
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">Deskripsi Singkat & Target Kegiatan *</label>
                    <textarea id="grup-deskripsi" rows="2" required placeholder="cth: Latihan seminggu sekali dekat kampus Depok untuk persiapan acara Dies Natalis PNJ." class="w-full px-3.5 py-2 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-pnj-teal focus:outline-none"></textarea>
                </div>

                <!-- Input Dinamis Slot Role yang Dibutuhkan -->
                <div>
                    <div class="flex items-center justify-between mb-1.5">
                        <label class="block text-xs font-bold text-slate-700">Slot Keahlian / Instrumen yang Dicari *</label>
                        <button type="button" onclick="addRoleInput()" class="text-xs font-bold text-pnj-teal hover:text-pnj-dark flex items-center gap-1 cursor-pointer">
                            <i data-lucide="plus" class="w-3.5 h-3.5"></i> Tambah Slot
                        </button>
                    </div>
                    <div id="dynamic-roles-container" class="space-y-2">
                        <div class="flex items-center gap-2">
                            <input type="text" name="role-needed" required placeholder="cth: Keyboard" class="flex-1 px-3.5 py-2 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-pnj-teal focus:outline-none">
                        </div>
                        <div class="flex items-center gap-2">
                            <input type="text" name="role-needed" required placeholder="cth: Bass" class="flex-1 px-3.5 py-2 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-pnj-teal focus:outline-none">
                            <button type="button" onclick="this.parentElement.remove()" class="p-2 text-slate-400 hover:text-rose-500 cursor-pointer"><i data-lucide="trash-2" class="w-4 h-4"></i></button>
                        </div>
                    </div>
                </div>

                <div class="pt-3 flex items-center justify-end gap-2 border-t border-slate-100">
                    <button type="button" onclick="closeModal('modal-buat-grup')" class="px-4 py-2 rounded-xl text-sm font-semibold text-slate-600 hover:bg-slate-100 cursor-pointer">Batal</button>
                    <button type="submit" class="px-5 py-2 rounded-xl text-sm font-bold text-white bg-pnj-teal hover:bg-pnj-dark shadow-sm cursor-pointer">Publikasikan Grup</button>
                </div>
            </form>
        </div>
    </div>

    <!-- ========================================================= -->
    <!-- MODAL 3: AUTO-MATCH REKOMENDASI KANDIDAT SLOT             -->
    <!-- ========================================================= -->
    <div id="modal-automatch" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-xs p-4 overflow-y-auto">
        <div class="bg-white rounded-2xl max-w-xl w-full shadow-2xl border border-slate-200 overflow-hidden my-8 animate-fade-in">
            <div class="px-6 py-4 bg-gradient-to-r from-amber-500 to-amber-600 text-slate-950 flex items-center justify-between">
                <div>
                    <span class="text-[10px] font-extrabold uppercase tracking-wider bg-white/40 px-2 py-0.5 rounded-full">Auto-Match Rekomendasi</span>
                    <h3 id="automatch-title" class="font-extrabold text-lg mt-0.5">Kandidat untuk Slot: Keyboard</h3>
                </div>
                <button onclick="closeModal('modal-automatch')" class="p-1.5 rounded-lg bg-black/10 hover:bg-black/20 transition-colors cursor-pointer">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <div class="p-6 space-y-4 max-h-[75vh] overflow-y-auto">
                <p id="automatch-subtitle" class="text-xs sm:text-sm text-slate-600">
                    Berikut mahasiswa PNJ yang dikelompokkan dalam klaster keahlian ini dan siap diajak bergabung ke grup:
                </p>
                <div id="automatch-list" class="space-y-3">
                    <!-- Daftar kandidat hasil auto-match di-render di sini -->
                </div>
            </div>
        </div>
    </div>

    <!-- ========================================================= -->
    <!-- MODAL 4: AJAK KE GRUP / KONTAK DETAIL MAHASISWA           -->
    <!-- ========================================================= -->
    <div id="modal-detail-mahasiswa" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-xs p-4 overflow-y-auto">
        <div class="bg-white rounded-2xl max-w-md w-full shadow-2xl border border-slate-200 overflow-hidden my-8 animate-fade-in">
            <div id="detail-mhs-content">
                <!-- Di-render dinamis -->
            </div>
        </div>
    </div>

    <!-- TOAST NOTIFICATION -->
    <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- ========================================================= -->
    <!-- JAVASCRIPT LOGIC & INITIAL PNJ DATA                       -->
    <!-- ========================================================= -->
    <script>
        // -------------------------------------------------------------
        // 1. DATA AWAL REALISTIS MAHASISWA PNJ (16 Profil Lintas Jurusan)
        // -------------------------------------------------------------
        const INITIAL_STUDENTS = [
            // --- KATEGORI: MUSIK & BAND (Menonjol & Lengkap) ---
            {
                id: 'mhs-1',
                nama: 'Rizky Pratama',
                jurusan: 'Teknik Informatika & Komputer',
                angkatan: '2024',
                kategori: 'Musik & Band',
                skill: 'Gitar',
                level: 'Mahir',
                genre: 'Pop, Indie, Rock Alternatif',
                status: 'Sudah punya grup',
                bio: 'Main gitar elektrik & akustik. Punya efek multi & siap nge-jamming sekitaran Kukusan/Depok.',
                ig: '@rizkypratama.tik',
                wa: '0812-8890-1122'
            },
            {
                id: 'mhs-2',
                nama: 'Nadia Safitri',
                jurusan: 'Akuntansi',
                angkatan: '2024',
                kategori: 'Musik & Band',
                skill: 'Keyboard',
                level: 'Mahir',
                genre: 'Pop, Jazz, R&B, Ballad',
                status: 'Tersedia',
                bio: 'Bisa baca partitur & improvisasi chord jazz/pop. Punya synthesizer portable, lagi cari band kampus!',
                ig: '@nadiasafitri_keys',
                wa: '0857-1123-4455'
            },
            {
                id: 'mhs-3',
                nama: 'Fajar Ramadhan',
                jurusan: 'Teknik Mesin',
                angkatan: '2023',
                kategori: 'Musik & Band',
                skill: 'Bass',
                level: 'Mahir',
                genre: 'Funk, Jazz Fusion, Pop',
                status: 'Sudah punya grup',
                bio: 'Bassist 5-string, suka groove & slap bass. Terbuka untuk project side-band acara jurusan.',
                ig: '@fajar.bassline',
                wa: '0813-7765-9900'
            },
            {
                id: 'mhs-4',
                nama: 'Dimas Aditya',
                jurusan: 'Teknik Elektro',
                angkatan: '2025',
                kategori: 'Musik & Band',
                skill: 'Keyboard',
                level: 'Menengah',
                genre: 'Pop Indo, City Pop, Lo-Fi',
                status: 'Tersedia',
                bio: 'Anak Elektro yang hobi ngulik sound synth & piano elektrik. Siap bantu ngisi keyboard buat pensi.',
                ig: '@dimasaditya.el',
                wa: '0821-4432-8871'
            },
            {
                id: 'mhs-5',
                nama: 'Salsa Bila',
                jurusan: 'Administrasi Niaga',
                angkatan: '2025',
                kategori: 'Musik & Band',
                skill: 'Vokal',
                level: 'Mahir',
                genre: 'Pop, Soul, Akustik',
                status: 'Sudah punya grup',
                bio: 'Vokalis utama di acara kampus, jangkauan suara mezzo-sopran. Suka bawain lagu Raisa, Tulus, & Laufey.',
                ig: '@salsabila.vocals',
                wa: '0878-5543-2109'
            },
            {
                id: 'mhs-6',
                nama: 'Bagas Kara',
                jurusan: 'Teknik Sipil',
                angkatan: '2024',
                kategori: 'Musik & Band',
                skill: 'Bass',
                level: 'Menengah',
                genre: 'Pop Rock, Britpop, Indie',
                status: 'Tersedia',
                bio: 'Main bass sejak SMA. Lagi nyari temen anak PNJ yang butuh bassist buat latihan rutin di studio Margonda.',
                ig: '@bagaskara.sipil',
                wa: '0812-3344-5566'
            },
            {
                id: 'mhs-7',
                nama: 'Kevin Wijaya',
                jurusan: 'Teknik Grafika & Penerbitan',
                angkatan: '2023',
                kategori: 'Musik & Band',
                skill: 'Drum',
                level: 'Mahir',
                genre: 'Jazz, Pop, Funk, Rock',
                status: 'Sudah punya grup',
                bio: 'Drummer aktif di UKM Seni. Terbiasa main pakai click track / metronome saat live performance.',
                ig: '@kevinwijaya_drum',
                wa: '0856-9988-7766'
            },
            {
                id: 'mhs-8',
                nama: 'Aulia Rahman',
                jurusan: 'Teknik Informatika & Komputer',
                angkatan: '2026',
                kategori: 'Musik & Band',
                skill: 'Keyboard',
                level: 'Pemula',
                genre: 'Pop, Akustik',
                status: 'Tersedia',
                bio: 'Maba TIK 2026! Bisa iringan piano dasar, pengen gabung komunitas musik PNJ biar makin berkembang.',
                ig: '@auliarahman26',
                wa: '0819-2233-4455'
            },
            {
                id: 'mhs-9',
                nama: 'Hendra Gunawan',
                jurusan: 'Teknik Mesin',
                angkatan: '2024',
                kategori: 'Musik & Band',
                skill: 'Gitar',
                level: 'Menengah',
                genre: 'Blues, Rock, Fingerstyle',
                status: 'Tersedia',
                bio: 'Fokus di gitar melodi / lead guitar. Siap diajak kolaborasi band festival atau akustikan.',
                ig: '@hendragunawan.gtr',
                wa: '0813-6655-4433'
            },
            {
                id: 'mhs-10',
                nama: 'Tari Lestari',
                jurusan: 'Akuntansi',
                angkatan: '2025',
                kategori: 'Musik & Band',
                skill: 'Bass',
                level: 'Pemula',
                genre: 'Indie Pop, R&B',
                status: 'Tersedia',
                bio: 'Baru 1 tahun mendalami bass, lagi cari band santai buat latihan bareng sepulang kuliah.',
                ig: '@tarilestari.ak',
                wa: '0858-7788-9900'
            },

            // --- KATEGORI: FILM & MULTIMEDIA ---
            {
                id: 'mhs-11',
                nama: 'Reza Pahlevi',
                jurusan: 'Teknik Grafika & Penerbitan',
                angkatan: '2023',
                kategori: 'Film & Multimedia',
                skill: 'Kameramen',
                level: 'Mahir',
                genre: 'Sinematografi, Dokumenter',
                status: 'Tersedia',
                bio: 'Punya gear Sony A7III & gimbal. Sering handle video profil himpunan & film pendek lomba.',
                ig: '@rezapahlevi.cine',
                wa: '0812-7001-2003'
            },
            {
                id: 'mhs-12',
                nama: 'Clarissa Putri',
                jurusan: 'Administrasi Niaga',
                angkatan: '2024',
                kategori: 'Film & Multimedia',
                skill: 'Video Editor',
                level: 'Menengah',
                genre: 'Premiere Pro, After Effects, Reels',
                status: 'Tersedia',
                bio: 'Bisa color grading & motion graphic dasar. Siap bantu editing konten event kampus atau film pendek.',
                ig: '@clarissaputri.edit',
                wa: '0877-6543-2198'
            },

            // --- KATEGORI: TEKNOLOGI & CODING ---
            {
                id: 'mhs-13',
                nama: 'Farhan Kamil',
                jurusan: 'Teknik Informatika & Komputer',
                angkatan: '2023',
                kategori: 'Teknologi & Coding',
                skill: 'Frontend Dev',
                level: 'Mahir',
                genre: 'React, Next.js, Tailwind CSS',
                status: 'Tersedia',
                bio: 'Finalis Gemastik & aktif ikut hackathon. Lagi nyari tim PKM-KC atau lomba web development.',
                ig: '@farhankamil.dev',
                wa: '0813-1111-2222'
            },
            {
                id: 'mhs-14',
                nama: 'Gilang Ramadhan',
                jurusan: 'Teknik Elektro',
                angkatan: '2024',
                kategori: 'Teknologi & Coding',
                skill: 'Backend Dev',
                level: 'Menengah',
                genre: 'Node.js, Python, IoT Integration',
                status: 'Tersedia',
                bio: 'Fokus di REST API, database, & integrasi mikrokontroler ESP32 untuk proyek smart campus.',
                ig: '@gilang.iot',
                wa: '0822-3344-5566'
            },

            // --- KATEGORI: DESAIN & VISUAL ---
            {
                id: 'mhs-15',
                nama: 'Anisa Zahra',
                jurusan: 'Teknik Grafika & Penerbitan',
                angkatan: '2024',
                kategori: 'Desain & Visual',
                skill: 'UI/UX Designer',
                level: 'Mahir',
                genre: 'Figma, Design System, Prototyping',
                status: 'Sudah punya grup',
                bio: 'Desainer produk digital & ilustrator. Siap kolaborasi dengan anak TIK untuk kompetisi aplikasi.',
                ig: '@anisazahra.uiux',
                wa: '0857-9900-1122'
            },

            // --- KATEGORI: OLAHRAGA & ESPORTS ---
            {
                id: 'mhs-16',
                nama: 'Daffa Alfarizi',
                jurusan: 'Teknik Sipil',
                angkatan: '2025',
                kategori: 'Olahraga & Esports',
                skill: 'Valorant & Futsal',
                level: 'Mahir',
                genre: 'Duelist/Controller, Pivot Futsal',
                status: 'Tersedia',
                bio: 'Siap sparing futsal antar jurusan atau bentuk tim Valorant untuk turnamen Olimpus PNJ.',
                ig: '@daffa.alfarizi',
                wa: '0812-4567-8910'
            }
        ];

        // -------------------------------------------------------------
        // 2. DATA AWAL GRUP / TIM AKTIF DENGAN SISTEM SLOT ROLE
        // -------------------------------------------------------------
        const INITIAL_GROUPS = [
            {
                id: 'grp-1',
                nama: 'Band Pensi Teknik - Proyek Akustik & Pop',
                kategori: 'Musik & Band',
                deskripsi: 'Membentuk band lengkap untuk tampil di panggung Pensi Teknik & acara kampus PNJ bulan depan. Latihan rutin tiap Kamis sore.',
                slots: [
                    { role: 'Gitar', filledBy: 'Rizky Pratama (TIK 2024)' },
                    { role: 'Vokal', filledBy: 'Salsa Bila (AN 2025)' },
                    { role: 'Keyboard', filledBy: null },
                    { role: 'Bass', filledBy: null },
                    { role: 'Drum', filledBy: null }
                ]
            },
            {
                id: 'grp-2',
                nama: 'PNJ Jazz & Fusion Collective',
                kategori: 'Musik & Band',
                deskripsi: 'Eksplorasi musik jazz fusion, city pop, dan funk untuk showcase seni kampus & festival musik mahasiswa se-Jabodetabek.',
                slots: [
                    { role: 'Drum', filledBy: 'Kevin Wijaya (TGP 2023)' },
                    { role: 'Bass', filledBy: 'Fajar Ramadhan (TM 2023)' },
                    { role: 'Keyboard', filledBy: null },
                    { role: 'Gitar', filledBy: null }
                ]
            },
            {
                id: 'grp-3',
                nama: 'Tim Produksi Film Pendek Kampus',
                kategori: 'Film & Multimedia',
                deskripsi: 'Produksi film pendek bertema kehidupan mahasiswa vokasi untuk diikutsertakan dalam Festival Film Mahasiswa Indonesia.',
                slots: [
                    { role: 'Sutradara', filledBy: 'Ilham Saputra (TGP 2023)' },
                    { role: 'Penulis Naskah', filledBy: 'Dina Mariana (AN 2024)' },
                    { role: 'Kameramen', filledBy: null },
                    { role: 'Video Editor', filledBy: null }
                ]
            },
            {
                id: 'grp-4',
                nama: 'Squad Hackathon & PKM-KC PNJ',
                kategori: 'Teknologi & Coding',
                deskripsi: 'Membangun purwarupa aplikasi Smart Campus & efisiensi energi berbasis web untuk pendanaan PKM-KC & lomba hackathon.',
                slots: [
                    { role: 'UI/UX Designer', filledBy: 'Anisa Zahra (TGP 2024)' },
                    { role: 'Hustler / PM', filledBy: 'Rafi Akbar (Akuntansi 2024)' },
                    { role: 'Frontend Dev', filledBy: null },
                    { role: 'Backend Dev', filledBy: null }
                ]
            }
        ];

        const CATEGORIES = [
            { name: 'Semua', icon: 'layers' },
            { name: 'Musik & Band', icon: 'music' },
            { name: 'Film & Multimedia', icon: 'video' },
            { name: 'Teknologi & Coding', icon: 'code-2' },
            { name: 'Desain & Visual', icon: 'palette' },
            { name: 'Olahraga & Esports', icon: 'trophy' }
        ];

        // -------------------------------------------------------------
        // 3. STATE MANAGEMENT & LOCALSTORAGE
        // -------------------------------------------------------------
        let students = [];
        let groups = [];
        let selectedCategory = 'Semua';

        function loadData() {
            const savedStudents = localStorage.getItem('bakatpnj_students_v1');
            const savedGroups = localStorage.getItem('bakatpnj_groups_v1');

            if (savedStudents && savedGroups) {
                students = JSON.parse(savedStudents);
                groups = JSON.parse(savedGroups);
            } else {
                students = [...INITIAL_STUDENTS];
                groups = JSON.parse(JSON.stringify(INITIAL_GROUPS));
                saveData();
            }
        }

        function saveData() {
            localStorage.setItem('bakatpnj_students_v1', JSON.stringify(students));
            localStorage.setItem('bakatpnj_groups_v1', JSON.stringify(groups));
            updateStats();
        }

        function resetDemoData() {
            localStorage.removeItem('bakatpnj_students_v1');
            localStorage.removeItem('bakatpnj_groups_v1');
            loadData();
            renderAll();
            showToast('Data demo berhasil dikembalikan ke pengaturan awal.', 'info');
        }

        // -------------------------------------------------------------
        // 4. UPDATE STATISTIK & NAVIGASI TAB
        // -------------------------------------------------------------
        function updateStats() {
            document.getElementById('stat-total-talenta').textContent = students.length;

            // Hitung klaster skill unik
            const uniqueSkills = new Set(students.map(s => s.skill.trim().toLowerCase()));
            document.getElementById('stat-total-klaster').textContent = uniqueSkills.size;

            // Hitung grup yang masih punya slot kosong
            let openSlotsCount = 0;
            let activeGroupsCount = 0;
            groups.forEach(g => {
                const empty = g.slots.filter(sl => !sl.filledBy).length;
                if (empty > 0) activeGroupsCount++;
                openSlotsCount += empty;
            });

            document.getElementById('stat-total-grup').textContent = activeGroupsCount;
            document.getElementById('badge-open-slots').textContent = `${openSlotsCount} Slot Kosong`;
        }

        function switchTab(tabName) {
            // Sembunyikan semua view
            ['klaster', 'grup', 'direktori'].forEach(t => {
                document.getElementById(`view-${t}`).classList.add('hidden');
                const btn = document.getElementById(`tab-btn-${t}`);
                btn.classList.remove('bg-teal-50', 'text-pnj-dark', 'border', 'border-teal-200', 'font-bold');
                btn.classList.add('text-slate-600', 'hover:bg-slate-100', 'font-semibold');
            });

            // Tampilkan view aktif
            document.getElementById(`view-${tabName}`).classList.remove('hidden');
            const activeBtn = document.getElementById(`tab-btn-${tabName}`);
            activeBtn.classList.remove('text-slate-600', 'hover:bg-slate-100', 'font-semibold');
            activeBtn.classList.add('bg-teal-50', 'text-pnj-dark', 'border', 'border-teal-200', 'font-bold');

            renderAll();
        }

        // -------------------------------------------------------------
        // 5. RENDER TAB 1: KLASTER PENGELOMPOKAN BAKAT
        // -------------------------------------------------------------
        function renderCategoryPills() {
            const container = document.getElementById('category-pills');
            container.innerHTML = CATEGORIES.map(cat => {
                const isActive = selectedCategory === cat.name;
                return `
                    <button onclick="selectCategory('${cat.name}')" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-bold whitespace-nowrap transition-all cursor-pointer ${
                        isActive 
                        ? 'bg-pnj-teal text-white shadow-sm shadow-teal-600/20' 
                        : 'bg-slate-100 text-slate-600 hover:bg-slate-200'
                    }">
                        <i data-lucide="${cat.icon}" class="w-3.5 h-3.5"></i>
                        <span>${cat.name}</span>
                    </button>
                `;
            }).join('');
        }

        function selectCategory(catName) {
            selectedCategory = catName;
            renderCategoryPills();
            renderKlasterView();
            lucide.createIcons();
        }

        function getSkillDisplayTitle(skill) {
            const s = skill.toLowerCase();
            if (s === 'keyboard') return 'Pemain Keyboard (Keyboardist)';
            if (s === 'bass') return 'Pemain Bass (Bassist)';
            if (s === 'gitar') return 'Pemain Gitar (Guitarist)';
            if (s === 'drum') return 'Pemain Drum (Drummer)';
            if (s === 'vokal') return 'Vokalis / Penyanyi';
            return `Klaster ${skill}`;
        }

        function getSkillIcon(skill, kategori) {
            const s = skill.toLowerCase();
            if (s.includes('keyboard') || s.includes('piano')) return 'piano';
            if (s.includes('gitar') || s.includes('bass')) return 'music-2';
            if (s.includes('drum')) return 'disc';
            if (s.includes('vokal')) return 'mic-2';
            if (kategori === 'Film & Multimedia') return 'clapperboard';
            if (kategori === 'Teknologi & Coding') return 'terminal';
            if (kategori === 'Desain & Visual') return 'pen-tool';
            if (kategori === 'Olahraga & Esports') return 'gamepad-2';
            return 'sparkles';
        }

        function renderKlasterView() {
            const jurusanFilter = document.getElementById('filter-jurusan-klaster').value;
            const grid = document.getElementById('klaster-grid');

            // Filter mahasiswa sesuai kategori & jurusan
            const filtered = students.filter(mhs => {
                const matchCat = selectedCategory === 'Semua' || mhs.kategori === selectedCategory;
                const matchJur = jurusanFilter === 'Semua' || mhs.jurusan === jurusanFilter;
                return matchCat && matchJur;
            });

            if (filtered.length === 0) {
                grid.innerHTML = `
                    <div class="col-span-full bg-white rounded-2xl border border-slate-200 p-10 text-center space-y-3">
                        <div class="w-12 h-12 rounded-2xl bg-slate-100 text-slate-400 mx-auto flex items-center justify-center">
                            <i data-lucide="search-x" class="w-6 h-6"></i>
                        </div>
                        <h3 class="font-bold text-slate-800">Belum ada mahasiswa di filter ini</h3>
                        <p class="text-sm text-slate-500 max-w-md mx-auto">Jadilah mahasiswa pertama dari jurusan ini yang mendaftarkan bakatmu!</p>
                        <button onclick="openModal('modal-daftar-bakat')" class="inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-pnj-teal text-white text-xs font-bold cursor-pointer">
                            + Daftarkan Bakatku
                        </button>
                    </div>
                `;
                lucide.createIcons();
                return;
            }

            // Kelompokkan mahasiswa berdasarkan skill (case-insensitive)
            const clustersMap = {};
            filtered.forEach(mhs => {
                const key = mhs.skill.trim().toLowerCase();
                if (!clustersMap[key]) {
                    clustersMap[key] = {
                        skillName: mhs.skill.trim(),
                        kategori: mhs.kategori,
                        members: []
                    };
                }
                clustersMap[key].members.push(mhs);
            });

            // Urutkan klaster berdasarkan jumlah anggota terbanyak
            const clusters = Object.values(clustersMap).sort((a, b) => b.members.length - a.members.length);

            grid.innerHTML = clusters.map(cluster => {
                const availableCount = cluster.members.filter(m => m.status === 'Tersedia').length;
                const iconName = getSkillIcon(cluster.skillName, cluster.kategori);
                const displayTitle = getSkillDisplayTitle(cluster.skillName);

                const membersHtml = cluster.members.map(m => {
                    const isAvailable = m.status === 'Tersedia';
                    const levelColor = m.level === 'Mahir' 
                        ? 'bg-purple-50 text-purple-700 border-purple-200' 
                        : m.level === 'Menengah' 
                        ? 'bg-sky-50 text-sky-700 border-sky-200' 
                        : 'bg-slate-100 text-slate-600 border-slate-200';

                    return `
                        <div class="p-3 rounded-xl bg-slate-50/80 hover:bg-teal-50/40 border border-slate-200/80 transition-all flex items-start justify-between gap-2.5">
                            <div class="min-w-0 flex-1">
                                <div class="flex items-center gap-1.5 flex-wrap">
                                    <span class="font-bold text-sm text-slate-900 truncate">${m.nama}</span>
                                    <span class="text-[10px] font-semibold px-1.5 py-0.5 rounded-md border ${levelColor}">${m.level}</span>
                                </div>
                                <p class="text-[11px] text-slate-500 truncate mt-0.5">${m.jurusan} • '${m.angkatan.slice(-2)}</p>
                                <div class="mt-1.5 flex items-center gap-1.5">
                                    <span class="inline-flex items-center gap-1 text-[10px] font-bold px-2 py-0.5 rounded-full ${
                                        isAvailable 
                                        ? 'bg-emerald-100 text-emerald-800' 
                                        : 'bg-slate-200 text-slate-600'
                                    }">
                                        <span class="w-1.5 h-1.5 rounded-full ${isAvailable ? 'bg-emerald-500' : 'bg-slate-500'}"></span>
                                        ${m.status}
                                    </span>
                                </div>
                            </div>
                            <div class="flex flex-col gap-1.5 shrink-0">
                                <button onclick="openDetailMahasiswa('${m.id}')" class="px-2.5 py-1.5 rounded-lg text-[11px] font-bold bg-white hover:bg-pnj-teal text-slate-700 hover:text-white border border-slate-200 hover:border-pnj-teal transition-all cursor-pointer shadow-2xs">
                                    Ajak / Kontak
                                </button>
                            </div>
                        </div>
                    `;
                }).join('');

                return `
                    <div class="bg-white rounded-2xl border border-slate-200 shadow-xs hover:shadow-md transition-all flex flex-col overflow-hidden">
                        <!-- Header Kartu Klaster -->
                        <div class="p-4 sm:p-5 border-b border-slate-100 bg-gradient-to-r from-white to-slate-50 flex items-start justify-between gap-3">
                            <div class="flex items-center gap-3">
                                <div class="w-11 h-11 rounded-xl bg-teal-50 text-pnj-teal border border-teal-200 flex items-center justify-center shrink-0">
                                    <i data-lucide="${iconName}" class="w-5 h-5"></i>
                                </div>
                                <div>
                                    <span class="text-[10px] font-bold uppercase tracking-wider text-pnj-teal">${cluster.kategori}</span>
                                    <h3 class="font-bold text-base text-slate-900 leading-snug">${displayTitle}</h3>
                                </div>
                            </div>
                            <span class="px-2.5 py-1 rounded-full text-xs font-extrabold bg-pnj-amberLight text-amber-900 border border-amber-300 shrink-0">
                                ${cluster.members.length} orang
                            </span>
                        </div>

                        <!-- Info Ketersediaan -->
                        <div class="px-4 sm:px-5 py-2 bg-slate-50 border-b border-slate-100 flex items-center justify-between text-[11px]">
                            <span class="text-slate-500 font-medium">Siap diajak kolaborasi:</span>
                            <span class="font-bold text-emerald-700">${availableCount} dari ${cluster.members.length} Tersedia</span>
                        </div>

                        <!-- Daftar Anggota Klaster -->
                        <div class="p-4 sm:p-5 space-y-2.5 flex-1">
                            ${membersHtml}
                        </div>
                    </div>
                `;
            }).join('');

            lucide.createIcons();
        }

        // -------------------------------------------------------------
        // 6. RENDER TAB 2: GRUP & SLOT TIM + AUTO-MATCH REKOMENDASI
        // -------------------------------------------------------------
        function renderGrupView() {
            const grid = document.getElementById('grup-grid');

            grid.innerHTML = groups.map(grp => {
                const filledCount = grp.slots.filter(s => s.filledBy).length;
                const totalSlots = grp.slots.length;
                const emptySlots = totalSlots - filledCount;

                const slotsHtml = grp.slots.map((slot, idx) => {
                    if (slot.filledBy) {
                        return `
                            <div class="p-3 rounded-xl bg-emerald-50/70 border border-emerald-200 flex items-center justify-between gap-2">
                                <div class="flex items-center gap-2.5 min-w-0">
                                    <span class="w-6 h-6 rounded-lg bg-emerald-600 text-white flex items-center justify-center shrink-0">
                                        <i data-lucide="check" class="w-3.5 h-3.5"></i>
                                    </span>
                                    <div class="min-w-0">
                                        <div class="text-xs font-extrabold text-emerald-950">${slot.role}</div>
                                        <div class="text-[11px] text-emerald-800 truncate">${slot.filledBy}</div>
                                    </div>
                                </div>
                                <span class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-emerald-200/70 text-emerald-900 shrink-0">Terisi</span>
                            </div>
                        `;
                    } else {
                        return `
                            <div class="p-3 rounded-xl bg-amber-50/60 border-2 border-dashed border-amber-300 flex flex-col sm:flex-row sm:items-center justify-between gap-2.5">
                                <div class="flex items-center gap-2.5">
                                    <span class="w-6 h-6 rounded-lg bg-amber-400 text-slate-950 flex items-center justify-center shrink-0">
                                        <i data-lucide="user-plus" class="w-3.5 h-3.5"></i>
                                    </span>
                                    <div>
                                        <div class="text-xs font-extrabold text-amber-950">Butuh ${slot.role}</div>
                                        <div class="text-[11px] text-amber-800">Slot kosong siap diisi</div>
                                    </div>
                                </div>
                                <div class="flex items-center gap-1.5 self-end sm:self-auto">
                                    <button onclick="openAutoMatch('${grp.id}', ${idx})" class="inline-flex items-center gap-1 px-2.5 py-1.5 rounded-lg text-[11px] font-bold bg-amber-400 hover:bg-amber-500 text-slate-950 transition-all cursor-pointer shadow-2xs">
                                        <i data-lucide="sparkles" class="w-3 h-3"></i>
                                        Cari Kandidat
                                    </button>
                                    <button onclick="quickJoinSlot('${grp.id}', ${idx})" class="inline-flex items-center gap-1 px-2.5 py-1.5 rounded-lg text-[11px] font-bold bg-white hover:bg-pnj-teal text-slate-700 hover:text-white border border-slate-300 hover:border-pnj-teal transition-all cursor-pointer">
                                        Isi Slot Ini
                                    </button>
                                </div>
                            </div>
                        `;
                    }
                }).join('');

                return `
                    <div class="bg-white rounded-2xl border border-slate-200 shadow-xs hover:shadow-md transition-all flex flex-col overflow-hidden">
                        <div class="p-5 border-b border-slate-100">
                            <div class="flex items-center justify-between gap-2 mb-2">
                                <span class="text-[11px] font-bold px-2.5 py-0.5 rounded-full bg-teal-50 text-pnj-dark border border-teal-200">
                                    ${grp.kategori}
                                </span>
                                <span class="text-xs font-bold ${emptySlots > 0 ? 'text-amber-700' : 'text-emerald-700'}">
                                    ${emptySlots > 0 ? `${emptySlots} Slot Kosong` : 'Formasi Lengkap!'} (${filledCount}/${totalSlots})
                                </span>
                            </div>
                            <h3 class="font-bold text-lg text-slate-900">${grp.nama}</h3>
                            <p class="text-xs sm:text-sm text-slate-600 mt-1 leading-relaxed">${grp.deskripsi}</p>
                        </div>

                        <div class="p-5 bg-slate-50/50 space-y-2.5 flex-1">
                            <div class="text-[11px] font-bold uppercase tracking-wider text-slate-400 mb-1">Komposisi Formasi Tim</div>
                            ${slotsHtml}
                        </div>
                    </div>
                `;
            }).join('');

            lucide.createIcons();
        }

        // Fitur Auto-Match: Menampilkan mahasiswa PNJ yang cocok dengan role slot kosong
        function openAutoMatch(groupId, slotIndex) {
            const grp = groups.find(g => g.id === groupId);
            if (!grp) return;
            const slot = grp.slots[slotIndex];
            const targetRole = slot.role.trim().toLowerCase();

            document.getElementById('automatch-title').textContent = `Kandidat untuk Slot: ${slot.role}`;
            document.getElementById('automatch-subtitle').innerHTML = `Grup <strong>${grp.nama}</strong> membutuhkan keahlian <strong>${slot.role}</strong>. Berikut mahasiswa PNJ dari klaster yang sesuai:`;

            // Cari mahasiswa dengan skill yang cocok (partial match case-insensitive)
            const matches = students.filter(m => {
                const s = m.skill.toLowerCase();
                return s.includes(targetRole) || targetRole.includes(s);
            });

            const listEl = document.getElementById('automatch-list');

            if (matches.length === 0) {
                listEl.innerHTML = `
                    <div class="p-6 rounded-xl bg-slate-50 border border-slate-200 text-center space-y-2">
                        <p class="text-sm font-bold text-slate-700">Belum ada mahasiswa di klaster "${slot.role}"</p>
                        <p class="text-xs text-slate-500">Kamu bisa mengisi slot ini sendiri atau bagikan link ke teman jurusanmu.</p>
                        <button onclick="closeModal('modal-automatch'); quickJoinSlot('${groupId}', ${slotIndex})" class="mt-2 px-4 py-2 rounded-xl bg-pnj-teal text-white text-xs font-bold cursor-pointer">
                            Saya yang Isi Slot Ini
                        </button>
                    </div>
                `;
            } else {
                listEl.innerHTML = matches.map(m => `
                    <div class="p-4 rounded-xl border border-slate-200 hover:border-pnj-teal bg-white flex flex-col sm:flex-row sm:items-center justify-between gap-3 transition-all">
                        <div>
                            <div class="flex items-center gap-2">
                                <span class="font-bold text-sm text-slate-900">${m.nama}</span>
                                <span class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-teal-50 text-pnj-dark border border-teal-200">${m.skill} • ${m.level}</span>
                            </div>
                            <p class="text-xs text-slate-500 mt-0.5">${m.jurusan} (Angkatan ${m.angkatan})</p>
                            <p class="text-xs text-slate-600 mt-1 italic">"${m.bio}"</p>
                            <div class="mt-1.5 flex items-center gap-3 text-[11px] font-medium text-slate-500">
                                <span>IG: <strong class="text-slate-700">${m.ig}</strong></span>
                                <span>WA: <strong class="text-slate-700">${m.wa}</strong></span>
                            </div>
                        </div>
                        <button onclick="assignCandidateToSlot('${groupId}', ${slotIndex}, '${m.id}')" class="px-3.5 py-2 rounded-xl bg-pnj-teal hover:bg-pnj-dark text-white text-xs font-bold shrink-0 cursor-pointer shadow-xs">
                            Masukkan ke Slot
                        </button>
                    </div>
                `).join('');
            }

            openModal('modal-automatch');
            lucide.createIcons();
        }

        function assignCandidateToSlot(groupId, slotIndex, studentId) {
            const grp = groups.find(g => g.id === groupId);
            const mhs = students.find(s => s.id === studentId);
            if (!grp || !mhs) return;

            const shortJur = mhs.jurusan.split(' ').map(w => w[0]).join('');
            grp.slots[slotIndex].filledBy = `${mhs.nama} (${shortJur} ${mhs.angkatan})`;
            mhs.status = 'Sudah punya grup';

            saveData();
            closeModal('modal-automatch');
            renderAll();
            showToast(`Berhasil! ${mhs.nama} kini mengisi slot ${grp.slots[slotIndex].role} di ${grp.nama}.`, 'success');
        }

        function quickJoinSlot(groupId, slotIndex) {
            const grp = groups.find(g => g.id === groupId);
            if (!grp) return;

            // Gunakan profil mahasiswa pertama yang tersedia atau nama default mahasiswa PNJ
            const availableMhs = students.find(s => s.status === 'Tersedia');
            if (availableMhs) {
                assignCandidateToSlot(groupId, slotIndex, availableMhs.id);
            } else {
                grp.slots[slotIndex].filledBy = 'Mahasiswa PNJ (Bergabung)';
                saveData();
                renderAll();
                showToast(`Slot ${grp.slots[slotIndex].role} berhasil diisi!`, 'success');
            }
        }

        // -------------------------------------------------------------
        // 7. RENDER TAB 3: SEMUA DIREKTORI MAHASISWA
        // -------------------------------------------------------------
        function renderDirektoriView() {
            const query = document.getElementById('search-direktori').value.trim().toLowerCase();
            const catFilter = document.getElementById('filter-kat-direktori').value;
            const statusFilter = document.getElementById('filter-status-direktori').value;
            const grid = document.getElementById('direktori-grid');

            const filtered = students.filter(m => {
                const matchQuery = !query || 
                    m.nama.toLowerCase().includes(query) ||
                    m.skill.toLowerCase().includes(query) ||
                    m.jurusan.toLowerCase().includes(query) ||
                    m.genre.toLowerCase().includes(query);
                const matchCat = catFilter === 'Semua' || m.kategori === catFilter;
                const matchStatus = statusFilter === 'Semua' || m.status === statusFilter;
                return matchQuery && matchCat && matchStatus;
            });

            if (filtered.length === 0) {
                grid.innerHTML = `
                    <div class="col-span-full bg-white rounded-2xl border border-slate-200 p-10 text-center">
                        <p class="font-bold text-slate-800">Tidak ditemukan mahasiswa dengan kata kunci "${query}"</p>
                        <p class="text-xs text-slate-500 mt-1">Coba kata kunci lain seperti "Keyboard", "Bass", "Gitar", atau nama jurusan.</p>
                    </div>
                `;
                return;
            }

            grid.innerHTML = filtered.map(m => {
                const isAvailable = m.status === 'Tersedia';
                const initials = m.nama.split(' ').map(n => n[0]).slice(0, 2).join('').toUpperCase();

                return `
                    <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-xs hover:shadow-md transition-all flex flex-col justify-between gap-4">
                        <div>
                            <!-- Header Kartu -->
                            <div class="flex items-start justify-between gap-3">
                                <div class="flex items-center gap-3">
                                    <div class="w-11 h-11 rounded-xl bg-gradient-to-br from-pnj-teal to-pnj-dark text-white font-heading font-bold text-sm flex items-center justify-center shrink-0">
                                        ${initials}
                                    </div>
                                    <div>
                                        <h3 class="font-bold text-base text-slate-900 leading-tight">${m.nama}</h3>
                                        <p class="text-xs text-slate-500 mt-0.5">${m.jurusan} • ${m.angkatan}</p>
                                    </div>
                                </div>
                                <span class="text-[10px] font-bold px-2 py-0.5 rounded-full ${
                                    isAvailable ? 'bg-emerald-100 text-emerald-800' : 'bg-slate-100 text-slate-600'
                                }">
                                    ${m.status}
                                </span>
                            </div>

                            <!-- Badge Keahlian -->
                            <div class="mt-4 flex flex-wrap items-center gap-1.5">
                                <span class="px-2.5 py-1 rounded-lg text-xs font-extrabold bg-amber-100 text-amber-900 border border-amber-300">
                                    ${m.skill}
                                </span>
                                <span class="px-2.5 py-1 rounded-lg text-xs font-semibold bg-teal-50 text-pnj-dark border border-teal-200">
                                    ${m.level}
                                </span>
                                <span class="px-2.5 py-1 rounded-lg text-xs font-medium bg-slate-100 text-slate-600">
                                    ${m.kategori}
                                </span>
                            </div>

                            <!-- Genre & Bio -->
                            <div class="mt-3 space-y-1.5">
                                <p class="text-xs font-semibold text-slate-700">Spesialisasi: <span class="font-normal text-slate-600">${m.genre}</span></p>
                                <p class="text-xs text-slate-600 line-clamp-2 leading-relaxed">${m.bio}</p>
                            </div>
                        </div>

                        <!-- Footer Kontak & Aksi -->
                        <div class="pt-3 border-t border-slate-100 flex items-center justify-between gap-2">
                            <div class="text-[11px] text-slate-500 truncate">
                                <span class="font-semibold text-slate-700">${m.ig}</span>
                            </div>
                            <button onclick="openDetailMahasiswa('${m.id}')" class="px-3 py-1.5 rounded-xl text-xs font-bold bg-pnj-teal hover:bg-pnj-dark text-white transition-all cursor-pointer shrink-0">
                                Lihat Kontak & Ajak
                            </button>
                        </div>
                    </div>
                `;
            }).join('');

            lucide.createIcons();
        }

        // -------------------------------------------------------------
        // 8. MODAL DETAIL MAHASISWA & AJAK KE GRUP
        // -------------------------------------------------------------
        function openDetailMahasiswa(studentId) {
            const m = students.find(s => s.id === studentId);
            if (!m) return;

            // Cari grup yang masih memiliki slot kosong
            const openGroups = groups.filter(g => g.slots.some(s => !s.filledBy));

            const inviteOptionsHtml = openGroups.length > 0 ? `
                <div class="mt-4 pt-4 border-t border-slate-200 space-y-2.5">
                    <label class="block text-xs font-bold text-slate-800">Undang Langsung ke Grup yang Masih Butuh Anggota:</label>
                    <div class="flex gap-2">
                        <select id="select-invite-group" class="flex-1 px-3 py-2 text-xs bg-slate-50 border border-slate-300 rounded-xl font-medium">
                            ${openGroups.map(g => {
                                const emptyRoles = g.slots.filter(s => !s.filledBy).map(s => s.role).join(', ');
                                return `<option value="${g.id}">${g.nama} (Butuh: ${emptyRoles})</option>`;
                            }).join('')}
                        </select>
                        <button onclick="inviteStudentToSelectedGroup('${m.id}')" class="px-3.5 py-2 rounded-xl bg-pnj-amber hover:bg-amber-400 text-slate-950 font-bold text-xs shrink-0 cursor-pointer">
                            Undang
                        </button>
                    </div>
                </div>
            ` : '';

            document.getElementById('detail-mhs-content').innerHTML = `
                <div class="px-6 py-4 bg-gradient-to-r from-pnj-dark to-pnj-teal text-white flex items-center justify-between">
                    <div>
                        <span class="text-[10px] font-bold uppercase tracking-wider text-amber-300">${m.kategori}</span>
                        <h3 class="font-bold text-lg">${m.nama}</h3>
                    </div>
                    <button onclick="closeModal('modal-detail-mahasiswa')" class="p-1 rounded-lg hover:bg-white/20 cursor-pointer">
                        <i data-lucide="x" class="w-5 h-5"></i>
                    </button>
                </div>
                <div class="p-6 space-y-4">
                    <div class="flex flex-wrap gap-2">
                        <span class="px-3 py-1 rounded-lg text-xs font-extrabold bg-amber-100 text-amber-900 border border-amber-300">Keahlian: ${m.skill}</span>
                        <span class="px-3 py-1 rounded-lg text-xs font-bold bg-teal-50 text-pnj-dark border border-teal-200">Level: ${m.level}</span>
                        <span class="px-3 py-1 rounded-lg text-xs font-semibold bg-slate-100 text-slate-700">${m.jurusan} '${m.angkatan.slice(-2)}</span>
                    </div>

                    <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200 text-xs text-slate-700 space-y-1.5">
                        <p><strong>Genre / Fokus:</strong> ${m.genre}</p>
                        <p><strong>Bio:</strong> ${m.bio}</p>
                    </div>

                    <div class="grid grid-cols-2 gap-3">
                        <div class="p-3 rounded-xl border border-slate-200 bg-white">
                            <div class="text-[10px] font-bold text-slate-400 uppercase">Instagram</div>
                            <div class="text-xs font-bold text-slate-800 mt-0.5 truncate">${m.ig}</div>
                        </div>
                        <div class="p-3 rounded-xl border border-slate-200 bg-white">
                            <div class="text-[10px] font-bold text-slate-400 uppercase">WhatsApp</div>
                            <div class="text-xs font-bold text-emerald-700 mt-0.5 truncate">${m.wa}</div>
                        </div>
                    </div>

                    <button onclick="copyContact('${m.nama} - ${m.skill} (${m.jurusan}) | WA: ${m.wa} | IG: ${m.ig}')" class="w-full py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs font-bold flex items-center justify-center gap-2 cursor-pointer transition-all">
                        <i data-lucide="copy" class="w-4 h-4"></i>
                        Salin Info Kontak Mahasiswa
                    </button>

                    ${inviteOptionsHtml}
                </div>
            `;

            openModal('modal-detail-mahasiswa');
            lucide.createIcons();
        }

        function inviteStudentToSelectedGroup(studentId) {
            const groupId = document.getElementById('select-invite-group').value;
            const grp = groups.find(g => g.id === groupId);
            const mhs = students.find(s => s.id === studentId);
            if (!grp || !mhs) return;

            // Cari slot kosong yang paling cocok dengan skill mahasiswa, atau slot kosong pertama
            let targetSlotIdx = grp.slots.findIndex(sl => !sl.filledBy && sl.role.toLowerCase().includes(mhs.skill.toLowerCase()));
            if (targetSlotIdx === -1) {
                targetSlotIdx = grp.slots.findIndex(sl => !sl.filledBy);
            }

            if (targetSlotIdx !== -1) {
                assignCandidateToSlot(groupId, targetSlotIdx, studentId);
                closeModal('modal-detail-mahasiswa');
            }
        }

        function copyContact(text) {
            const tempInput = document.createElement('input');
            tempInput.value = text;
            document.body.appendChild(tempInput);
            tempInput.select();
            document.execCommand('copy');
            document.body.removeChild(tempInput);
            showToast('Kontak berhasil disalin ke clipboard!', 'success');
        }

        // -------------------------------------------------------------
        // 9. HANDLER FORM DAFTAR BAKAT & BUAT GRUP
        // -------------------------------------------------------------
        function handleDaftarBakat(e) {
            e.preventDefault();
            const newStudent = {
                id: 'mhs-' + Date.now(),
                nama: document.getElementById('input-nama').value.trim(),
                angkatan: document.getElementById('input-angkatan').value,
                jurusan: document.getElementById('input-jurusan').value,
                kategori: document.getElementById('input-kategori').value,
                skill: document.getElementById('input-skill').value.trim(),
                level: document.getElementById('input-level').value,
                genre: document.getElementById('input-genre').value.trim(),
                status: 'Tersedia',
                bio: document.getElementById('input-bio').value.trim() || 'Siap berkolaborasi dan membentuk tim bersama mahasiswa PNJ!',
                ig: document.getElementById('input-ig').value.trim(),
                wa: document.getElementById('input-wa').value.trim()
            };

            students.unshift(newStudent);
            saveData();
            closeModal('modal-daftar-bakat');
            document.getElementById('form-daftar-bakat').reset();

            // Pindah ke tab klaster agar user langsung melihat dirinya terkelompokkan
            switchTab('klaster');
            showToast(`Selamat bergabung, ${newStudent.nama}! Kamu telah masuk ke klaster ${newStudent.skill}.`, 'success');
        }

        function addRoleInput() {
            const container = document.getElementById('dynamic-roles-container');
            const div = document.createElement('div');
            div.className = 'flex items-center gap-2';
            div.innerHTML = `
                <input type="text" name="role-needed" required placeholder="cth: Drum / Vokal / Editor" class="flex-1 px-3.5 py-2 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-pnj-teal focus:outline-none">
                <button type="button" onclick="this.parentElement.remove()" class="p-2 text-slate-400 hover:text-rose-500 cursor-pointer"><i data-lucide="trash-2" class="w-4 h-4"></i></button>
            `;
            container.appendChild(div);
            lucide.createIcons();
        }

        function handleBuatGrup(e) {
            e.preventDefault();
            const nama = document.getElementById('grup-nama').value.trim();
            const kategori = document.getElementById('grup-kategori').value;
            const inisiator = document.getElementById('grup-inisiator').value.trim();
            const deskripsi = document.getElementById('grup-deskripsi').value.trim();

            const roleInputs = document.querySelectorAll('input[name="role-needed"]');
            const slots = [
                { role: 'Inisiator / Leader', filledBy: inisiator }
            ];

            roleInputs.forEach(inp => {
                if (inp.value.trim()) {
                    slots.push({ role: inp.value.trim(), filledBy: null });
                }
            });

            const newGroup = {
                id: 'grp-' + Date.now(),
                nama,
                kategori,
                deskripsi,
                slots
            };

            groups.unshift(newGroup);
            saveData();
            closeModal('modal-buat-grup');
            document.getElementById('form-buat-grup').reset();

            switchTab('grup');
            showToast(`Grup "${nama}" berhasil dibuat! Klik "Cari Kandidat" pada slot kosong untuk mencari anggota.`, 'success');
        }

        // -------------------------------------------------------------
        // 10. MODAL & TOAST HELPERS
        // -------------------------------------------------------------
        function openModal(id) {
            const el = document.getElementById(id);
            el.classList.remove('hidden');
            el.classList.add('flex');
        }

        function closeModal(id) {
            const el = document.getElementById(id);
            el.classList.add('hidden');
            el.classList.remove('flex');
        }

        function showToast(message, type = 'success') {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            const bgColor = type === 'success' ? 'bg-slate-900 border-teal-500' : 'bg-slate-800 border-amber-400';
            const iconColor = type === 'success' ? 'text-teal-400' : 'text-amber-400';

            toast.className = `pointer-events-auto flex items-center gap-3 px-4 py-3 rounded-xl text-white text-xs sm:text-sm font-medium shadow-xl border-l-4 ${bgColor} animate-fade-in max-w-sm`;
            toast.innerHTML = `
                <i data-lucide="check-circle-2" class="w-5 h-5 ${iconColor} shrink-0"></i>
                <span>${message}</span>
            `;

            container.appendChild(toast);
            lucide.createIcons();

            setTimeout(() => {
                toast.style.opacity = '0';
                toast.style.transform = 'translateY(10px)';
                toast.style.transition = 'all 0.3s ease';
                setTimeout(() => toast.remove(), 300);
            }, 3800);
        }

        function renderAll() {
            updateStats();
            renderCategoryPills();
            renderKlasterView();
            renderGrupView();
            renderDirektoriView();
            lucide.createIcons();
        }

        // Inisialisasi saat halaman dimuat
        window.onload = function() {
            loadData();
            renderAll();
        };
    </script>
</body>
</html>