<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tani Scan - Solusi Cerdas Deteksi Penyakit Tanaman</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- Google Fonts: Plus Jakarta Sans -->
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
            background-color: #EBF5EE;
        }
        /* Custom scrollbar */
        ::-webkit-scrollbar {
            width: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        ::-webkit-scrollbar-thumb {
            background: #10B981;
            border-radius: 10px;
        }
        .fade-in {
            animation: fadeIn 0.3s ease-in-out;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(8px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body class="text-slate-800 antialiased min-h-screen flex flex-col">

    <!-- ==================== NAVBAR ==================== -->
    <header class="bg-white/95 backdrop-blur-md border-b border-emerald-100 sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
            <!-- Logo -->
            <div onclick="navigateTo('auth')" class="flex items-center gap-2.5 cursor-pointer group">
                <div class="w-9 h-9 rounded-xl bg-emerald-600 flex items-center justify-center text-white shadow-md shadow-emerald-200 group-hover:bg-emerald-700 transition">
                    <i data-lucide="sprout" class="w-5 h-5"></i>
                </div>
                <span class="text-xl font-extrabold text-emerald-950 tracking-tight">Tani <span class="text-emerald-600">Scan</span></span>
            </div>

            <!-- Menu Navigasi Desktop (Muncul setelah login / bisa diklik untuk demo Sprint 3) -->
            <nav id="desktop-nav" class="hidden md:flex items-center gap-1 bg-emerald-50/80 p-1 rounded-xl border border-emerald-100">
                <button onclick="navigateTo('auth')" id="nav-auth" class="nav-btn px-4 py-1.5 rounded-lg text-sm font-semibold transition">Login / Daftar</button>
                <button onclick="navigateTo('dashboard')" id="nav-dashboard" class="nav-btn px-4 py-1.5 rounded-lg text-sm font-semibold transition">Beranda</button>
                <button onclick="navigateTo('scan')" id="nav-scan" class="nav-btn px-4 py-1.5 rounded-lg text-sm font-semibold transition">Mulai Scan</button>
                <button onclick="navigateTo('result')" id="nav-result" class="nav-btn px-4 py-1.5 rounded-lg text-sm font-semibold transition">Hasil Deteksi</button>
            </nav>

            <!-- Profil & Notifikasi -->
            <div class="flex items-center gap-3">
                <button class="p-2 text-slate-500 hover:text-emerald-600 hover:bg-emerald-50 rounded-full relative transition">
                    <i data-lucide="bell" class="w-5 h-5"></i>
                    <span class="w-2 h-2 bg-red-500 rounded-full absolute top-2 right-2"></span>
                </button>
                <div onclick="navigateTo('dashboard')" class="flex items-center gap-2 cursor-pointer pl-2 border-l border-slate-200">
                    <div class="w-8 h-8 rounded-full bg-emerald-700 text-white flex items-center justify-center font-bold text-xs">PT</div>
                    <span class="hidden sm:block text-sm font-semibold text-slate-700">Pak Tani</span>
                </div>
            </div>
        </div>
    </header>

    <!-- ==================== MAIN CONTENT ==================== -->
    <main class="flex-grow max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 pb-24 md:pb-10">

        <!-- 1. HALAMAN LOGIN & REGISTER -->
        <section id="page-auth" class="page-section fade-in">
            <div class="bg-white rounded-3xl shadow-xl shadow-emerald-900/5 overflow-hidden border border-emerald-100 grid grid-cols-1 lg:grid-cols-12 min-h-[600px]">
                
                <!-- Hero Banner Kiri -->
                <div class="lg:col-span-6 relative bg-emerald-900 text-white p-8 sm:p-12 flex flex-col justify-between overflow-hidden">
                    <img src="https://images.unsplash.com/photo-1592982537447-7440770cbfc9?auto=format&fit=crop&w=1000&q=80" 
                         alt="Petani memeriksa tanaman" 
                         class="absolute inset-0 w-full h-full object-cover opacity-35 mix-blend-luminosity">
                    <div class="absolute inset-0 bg-gradient-to-t from-emerald-950 via-emerald-900/60 to-transparent"></div>
                    
                    <div class="relative z-10">
                        <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-emerald-500/20 border border-emerald-400/30 text-emerald-200 text-xs font-semibold">
                            <i data-lucide="sparkles" class="w-3.5 h-3.5"></i> Teknologi AI Pertanian
                        </span>
                    </div>

                    <div class="relative z-10 mt-12 lg:mt-0">
                        <div class="flex gap-2.5 mb-5">
                            <div class="w-10 h-10 rounded-xl bg-emerald-500/30 backdrop-blur-sm border border-emerald-400/30 flex items-center justify-center"><i data-lucide="leaf" class="w-5 h-5 text-emerald-300"></i></div>
                            <div class="w-10 h-10 rounded-xl bg-emerald-500/30 backdrop-blur-sm border border-emerald-400/30 flex items-center justify-center"><i data-lucide="scan-line" class="w-5 h-5 text-emerald-300"></i></div>
                            <div class="w-10 h-10 rounded-xl bg-amber-500/30 backdrop-blur-sm border border-amber-400/30 flex items-center justify-center"><i data-lucide="sun" class="w-5 h-5 text-amber-300"></i></div>
                            <div class="w-10 h-10 rounded-xl bg-emerald-500/30 backdrop-blur-sm border border-emerald-400/30 flex items-center justify-center"><i data-lucide="shield-check" class="w-5 h-5 text-emerald-300"></i></div>
                        </div>
                        <h1 class="text-3xl sm:text-4xl font-extrabold leading-tight mb-3">
                            Solusi Cerdas Deteksi Penyakit Tanaman Anda
                        </h1>
                        <p class="text-emerald-100/90 text-sm sm:text-base leading-relaxed">
                            Pindai daun tanaman, dapatkan diagnosis akurat berbasis kecerdasan buatan, dan temukan solusi penanganan instan.
                        </p>
                    </div>
                </div>

                <!-- Form Masuk & Daftar Kanan -->
                <div class="lg:col-span-6 p-6 sm:p-12 flex flex-col justify-center bg-gradient-to-br from-white to-emerald-50/40">
                    <div class="max-w-md w-full mx-auto">
                        <h2 id="auth-title" class="text-2xl font-bold text-center text-slate-900 mb-6">Masuk & Daftar</h2>
                        
                        <!-- Tab Switcher -->
                        <div class="grid grid-cols-2 bg-emerald-100/70 p-1 rounded-xl mb-6">
                            <button onclick="switchAuthTab('login')" id="tab-login" class="py-2.5 text-sm font-bold rounded-lg bg-white text-emerald-700 shadow-sm transition">Masuk</button>
                            <button onclick="switchAuthTab('register')" id="tab-register" class="py-2.5 text-sm font-semibold rounded-lg text-slate-600 hover:text-emerald-700 transition">Daftar Akun</button>
                        </div>

                        <!-- FORM LOGIN -->
                        <form id="form-login" onsubmit="handleAuthSubmit(event)" class="space-y-4">
                            <div>
                                <label class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1.5">Email atau Nomor WhatsApp</label>
                                <div class="relative">
                                    <i data-lucide="mail" class="w-4 h-4 text-slate-400 absolute left-3.5 top-3.5"></i>
                                    <input type="text" required placeholder="contoh@petani.id" class="w-full pl-10 pr-4 py-2.5 rounded-xl border border-slate-200 focus:border-emerald-500 focus:ring-2 focus:ring-emerald-200 outline-none text-sm transition">
                                </div>
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1.5">Kata Sandi</label>
                                <div class="relative">
                                    <i data-lucide="lock" class="w-4 h-4 text-slate-400 absolute left-3.5 top-3.5"></i>
                                    <input type="password" required placeholder="••••••••" class="w-full pl-10 pr-4 py-2.5 rounded-xl border border-slate-200 focus:border-emerald-500 focus:ring-2 focus:ring-emerald-200 outline-none text-sm transition">
                                </div>
                            </div>
                            <div class="flex items-center justify-between text-xs">
                                <label class="flex items-center gap-2 text-slate-600 cursor-pointer">
                                    <input type="checkbox" class="rounded text-emerald-600 focus:ring-emerald-500"> Ingat Saya
                                </label>
                                <a href="#" class="text-emerald-600 font-semibold hover:underline">Lupa Kata Sandi?</a>
                            </div>
                            <button type="submit" class="w-full py-3 bg-emerald-600 hover:bg-emerald-700 text-white font-bold rounded-xl shadow-lg shadow-emerald-600/20 transition transform active:scale-[0.99]">
                                Masuk ke Akun
                            </button>
                        </form>

                        <!-- FORM REGISTER -->
                        <form id="form-register" onsubmit="handleAuthSubmit(event)" class="space-y-3.5 hidden">
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">Nama Lengkap</label>
                                <input type="text" required placeholder="Masukkan nama lengkap" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 focus:border-emerald-500 focus:ring-2 focus:ring-emerald-200 outline-none text-sm">
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">Nomor Telepon / WhatsApp</label>
                                <input type="tel" required placeholder="0812xxxxxxxx" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 focus:border-emerald-500 focus:ring-2 focus:ring-emerald-200 outline-none text-sm">
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1">Alamat / Lokasi Kebun</label>
                                <input type="text" required placeholder="Contoh: Desa Suka Makmur, Aceh" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 focus:border-emerald-500 focus:ring-2 focus:ring-emerald-200 outline-none text-sm">
                            </div>
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                <div>
                                    <label class="block text-xs font-bold text-slate-700 mb-1">Kata Sandi</label>
                                    <input type="password" required placeholder="••••••••" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 focus:border-emerald-500 focus:ring-2 focus:ring-emerald-200 outline-none text-sm">
                                </div>
                                <div>
                                    <label class="block text-xs font-bold text-slate-700 mb-1">Konfirmasi Sandi</label>
                                    <input type="password" required placeholder="••••••••" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 focus:border-emerald-500 focus:ring-2 focus:ring-emerald-200 outline-none text-sm">
                                </div>
                            </div>
                            <button type="submit" class="w-full py-3 bg-emerald-600 hover:bg-emerald-700 text-white font-bold rounded-xl shadow-lg shadow-emerald-600/20 transition mt-2">
                                Buat Akun Baru
                            </button>
                        </form>

                        <!-- Google Login -->
                        <div class="mt-6">
                            <div class="relative flex py-2 items-center">
                                <div class="flex-grow border-t border-slate-200"></div>
                                <span class="flex-shrink mx-3 text-xs text-slate-400">atau</span>
                                <div class="flex-grow border-t border-slate-200"></div>
                            </div>
                            <button onclick="navigateTo('dashboard')" type="button" class="w-full mt-2 py-2.5 px-4 bg-white border border-slate-200 hover:bg-slate-50 rounded-xl text-sm font-semibold text-slate-700 flex items-center justify-center gap-2.5 transition">
                                <svg class="w-4 h-4" viewBox="0 0 24 24"><path fill="#EA4335" d="M12 5c1.6 0 3 .6 4.1 1.7l3.1-3.1C17.3 1.8 14.8 1 12 1 7.4 1 3.5 3.6 1.6 7.4l3.7 2.8C6.2 7.2 8.9 5 12 5z"/><path fill="#4285F4" d="M23.5 12.3c0-.8-.1-1.7-.2-2.5H12v4.8h6.5c-.3 1.5-1.1 2.8-2.4 3.6l3.7 2.9c2.2-2 3.7-5 3.7-8.8z"/><path fill="#FBBC05" d="M5.3 14.8c-.2-.7-.4-1.5-.4-2.3s.2-1.6.4-2.3L1.6 7.4C.6 9.4 0 11.6 0 14s.6 4.6 1.6 6.6l3.7-2.8z"/><path fill="#34A853" d="M12 23c3.2 0 6-1.1 8-3l-3.7-2.9c-1.1.7-2.5 1.2-4.3 1.2-3.1 0-5.8-2.1-6.7-5l-3.7 2.8C3.5 20.4 7.4 23 12 23z"/></svg>
                                Masuk cepat dengan akun Google
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 2. HALAMAN DASHBOARD UTAMA -->
        <section id="page-dashboard" class="page-section hidden fade-in space-y-6">
            <!-- Welcome Banner Hijau -->
            <div class="bg-gradient-to-r from-emerald-800 via-emerald-700 to-teal-700 rounded-3xl p-6 sm:p-8 text-white shadow-lg shadow-emerald-900/10 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-6">
                <div>
                    <p class="text-emerald-200 text-sm font-medium mb-1">Selamat datang kembali,</p>
                    <h1 class="text-2xl sm:text-3xl font-extrabold mb-2">Halo, Pak Tani! 👋</h1>
                    <p class="text-emerald-100 text-sm max-w-md">Pantau kesehatan tanaman Anda hari ini. Pindai daun secara berkala untuk mencegah penyebaran penyakit.</p>
                </div>
                <button onclick="navigateTo('scan')" class="w-full sm:w-auto px-6 py-3.5 bg-white text-emerald-800 hover:bg-emerald-50 font-bold rounded-2xl shadow-md flex items-center justify-center gap-2.5 transition transform hover:scale-[1.02]">
                    <i data-lucide="camera" class="w-5 h-5 text-emerald-600"></i>
                    <span>Mulai Scan Tanaman</span>
                </button>
            </div>

            <!-- Grid Utama: Artikel & Cuaca -->
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                <!-- Kolom Kiri (2 Kolom): Artikel & Tips Bertani -->
                <div class="lg:col-span-2 space-y-4">
                    <div class="flex items-center justify-between">
                        <h2 class="text-lg font-bold text-slate-900">Artikel & Tips Bertani</h2>
                        <a href="#" class="text-xs font-bold text-emerald-600 hover:underline">Lihat Semua</a>
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div class="bg-white rounded-2xl overflow-hidden border border-emerald-100 shadow-sm hover:shadow-md transition group">
                            <div class="h-36 overflow-hidden">
                                <img src="https://images.unsplash.com/photo-1523348837708-15d4a09cfac2?auto=format&fit=crop&w=600&q=80" alt="Tips Bertani" class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                            </div>
                            <div class="p-4">
                                <span class="text-[11px] font-bold uppercase tracking-wider text-emerald-600 bg-emerald-50 px-2.5 py-0.5 rounded-md">Perawatan</span>
                                <h3 class="font-bold text-slate-800 mt-2 mb-1 line-clamp-1">Cara Mencegah Bercak Daun di Musim Hujan</h3>
                                <p class="text-xs text-slate-500 line-clamp-2">Kelembapan tinggi memicu jamur patogen. Simak langkah drainase dan penyemprotan fungisida nabati.</p>
                            </div>
                        </div>

                        <div class="bg-white rounded-2xl overflow-hidden border border-emerald-100 shadow-sm hover:shadow-md transition group">
                            <div class="h-36 overflow-hidden">
                                <img src="https://images.unsplash.com/photo-1464226184884-fa280b87c399?auto=format&fit=crop&w=600&q=80" alt="Pupuk Organik" class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                            </div>
                            <div class="p-4">
                                <span class="text-[11px] font-bold uppercase tracking-wider text-teal-600 bg-teal-50 px-2.5 py-0.5 rounded-md">Nutrisi</span>
                                <h3 class="font-bold text-slate-800 mt-2 mb-1 line-clamp-1">Racikan Pupuk Organik Cair untuk Daun Subur</h3>
                                <p class="text-xs text-slate-500 line-clamp-2">Manfaatkan limbah dapur dan dedaunan menjadi nutrisi kaya nitrogen untuk mempercepat pertumbuhan.</p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Kolom Kanan: Perkiraan Cuaca Lokal -->
                <div class="bg-white rounded-2xl p-5 border border-emerald-100 shadow-sm flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between mb-4">
                            <h2 class="text-base font-bold text-slate-900">Perkiraan Cuaca Lokal</h2>
                            <span class="text-xs text-emerald-700 bg-emerald-50 px-2.5 py-1 rounded-full font-semibold flex items-center gap-1">
                                <i data-lucide="map-pin" class="w-3 h-3"></i> Banda Aceh
                            </span>
                        </div>
                        <div class="flex items-center gap-4 bg-gradient-to-br from-emerald-50 to-teal-50 p-4 rounded-2xl border border-emerald-100">
                            <div class="w-14 h-14 rounded-2xl bg-amber-400/20 text-amber-500 flex items-center justify-center">
                                <i data-lucide="sun" class="w-8 h-8"></i>
                            </div>
                            <div>
                                <div class="text-3xl font-extrabold text-slate-900">29°C</div>
                                <div class="text-xs font-medium text-slate-600">Cerah Berawan • Kelembapan 74%</div>
                            </div>
                        </div>
                    </div>
                    <div class="mt-4 space-y-2.5 pt-3 border-t border-slate-100 text-xs">
                        <div class="flex justify-between text-slate-600">
                            <span>Besok (Senin)</span>
                            <span class="font-bold text-slate-800">28° / 24°C • Hujan Ringan</span>
                        </div>
                        <div class="flex justify-between text-slate-600">
                            <span>Selasa</span>
                            <span class="font-bold text-slate-800">30° / 25°C • Cerah</span>
                        </div>
                        <div class="flex justify-between text-slate-600">
                            <span>Rabu</span>
                            <span class="font-bold text-slate-800">29° / 24°C • Berawan</span>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Riwayat Pemindaian Terakhir -->
            <div class="bg-white rounded-2xl p-5 sm:p-6 border border-emerald-100 shadow-sm">
                <div class="flex items-center justify-between mb-4">
                    <h2 class="text-lg font-bold text-slate-900">Riwayat Pemindaian Terakhir</h2>
                    <button onclick="navigateTo('scan')" class="text-xs font-bold text-emerald-600 hover:underline">+ Scan Baru</button>
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
                    <!-- Item 1 -->
                    <div onclick="navigateTo('result')" class="flex items-center gap-3.5 p-3 rounded-2xl border border-slate-100 hover:border-emerald-300 hover:bg-emerald-50/30 cursor-pointer transition">
                        <img src="https://images.unsplash.com/photo-1591857177580-dc82b9ac4e1e?auto=format&fit=crop&w=200&q=80" alt="Daun Tomat" class="w-16 h-16 rounded-xl object-cover">
                        <div class="flex-grow">
                            <span class="inline-flex items-center gap-1 text-[11px] font-bold text-amber-700 bg-amber-100 px-2 py-0.5 rounded-full">
                                <span class="w-1.5 h-1.5 rounded-full bg-amber-500"></span> Terdeteksi Penyakit
                            </span>
                            <h3 class="font-bold text-sm text-slate-800 mt-1">Bercak Daun (Leaf Spot)</h3>
                            <p class="text-xs text-slate-500">Akurasi 89% • Hari ini</p>
                        </div>
                        <i data-lucide="chevron-right" class="w-4 h-4 text-slate-400"></i>
                    </div>

                    <!-- Item 2 -->
                    <div onclick="navigateTo('result')" class="flex items-center gap-3.5 p-3 rounded-2xl border border-slate-100 hover:border-emerald-300 hover:bg-emerald-50/30 cursor-pointer transition">
                        <img src="https://images.unsplash.com/photo-1518531933037-91b2f5f229cc?auto=format&fit=crop&w=200&q=80" alt="Daun Sehat" class="w-16 h-16 rounded-xl object-cover">
                        <div class="flex-grow">
                            <span class="inline-flex items-center gap-1 text-[11px] font-bold text-emerald-700 bg-emerald-100 px-2 py-0.5 rounded-full">
                                <span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span> Tanaman Sehat
                            </span>
                            <h3 class="font-bold text-sm text-slate-800 mt-1">Daun Cabai Rawit</h3>
                            <p class="text-xs text-slate-500">Kondisi Optimal • Kemarin</p>
                        </div>
                        <i data-lucide="chevron-right" class="w-4 h-4 text-slate-400"></i>
                    </div>
                </div>
            </div>
        </section>

        <!-- 3. HALAMAN SCAN / UPLOAD FOTO -->
        <section id="page-scan" class="page-section hidden fade-in">
            <div class="max-w-3xl mx-auto bg-white rounded-3xl p-6 sm:p-10 border border-emerald-100 shadow-lg shadow-emerald-900/5">
                <div class="text-center mb-6">
                    <h1 class="text-2xl font-extrabold text-slate-900">Pindai Penyakit Tanaman</h1>
                    <p class="text-sm text-slate-500 mt-1">Unggah atau ambil foto bagian daun tanaman yang menunjukkan gejala</p>
                </div>

                <!-- Dropzone Area -->
                <div id="dropzone" onclick="document.getElementById('file-input').click()" class="border-2 border-dashed border-emerald-300 bg-emerald-50/50 hover:bg-emerald-50 rounded-3xl p-8 sm:p-12 text-center cursor-pointer transition relative overflow-hidden">
                    <input type="file" id="file-input" accept="image/*" class="hidden" onchange="previewImage(event)">
                    
                    <div id="upload-placeholder" class="space-y-4">
                        <div class="w-20 h-20 rounded-2xl bg-emerald-600 text-white mx-auto flex items-center justify-center shadow-lg shadow-emerald-600/20">
                            <i data-lucide="camera" class="w-10 h-10"></i>
                        </div>
                        <div>
                            <p class="text-base font-bold text-slate-800">Seret-dan-lepas foto ke sini, atau klik untuk memilih</p>
                            <p class="text-xs text-slate-500 mt-1">Mendukung format JPG, PNG, WEBP (Maks. 10MB)</p>
                        </div>
                    </div>

                    <!-- Preview Gambar yang Diunggah -->
                    <div id="image-preview-container" class="hidden space-y-4">
                        <img id="preview-img" src="" alt="Preview Daun" class="max-h-64 mx-auto rounded-2xl shadow-md object-cover">
                        <p class="text-xs font-semibold text-emerald-700">Klik gambar untuk mengganti foto</p>
                    </div>
                </div>

                <!-- Tombol Aksi -->
                <div class="mt-6 flex flex-col sm:flex-row gap-3">
                    <button onclick="startAnalysis()" id="btn-analyze" class="flex-1 py-3.5 px-6 bg-emerald-600 hover:bg-emerald-700 text-white font-bold rounded-xl shadow-lg shadow-emerald-600/20 flex items-center justify-center gap-2 transition">
                        <i data-lucide="scan-search" class="w-5 h-5"></i>
                        <span>Analisis Tanaman Sekarang</span>
                    </button>
                </div>

                <!-- Panduan Foto yang Baik -->
                <div class="mt-8 bg-emerald-50/70 rounded-2xl p-5 border border-emerald-100">
                    <h3 class="text-sm font-bold text-emerald-950 mb-3 flex items-center gap-2">
                        <i data-lucide="info" class="w-4 h-4 text-emerald-600"></i> Cara mengambil foto yang baik:
                    </h3>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 text-xs text-slate-700">
                        <div class="flex items-center gap-2">
                            <i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-600 shrink-0"></i>
                            <span>Pastikan fokus kamera tajam pada daun</span>
                        </div>
                        <div class="flex items-center gap-2">
                            <i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-600 shrink-0"></i>
                            <span>Gunakan pencahayaan alami yang cukup</span>
                        </div>
                        <div class="flex items-center gap-2">
                            <i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-600 shrink-0"></i>
                            <span>Jarak pengambilan ideal 15 - 30 cm</span>
                        </div>
                        <div class="flex items-center gap-2">
                            <i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-600 shrink-0"></i>
                            <span>Hindari latar belakang yang terlalu ramai</span>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 4. HALAMAN HASIL DETEKSI & SOLUSI -->
        <section id="page-result" class="page-section hidden fade-in">
            <div class="bg-white rounded-3xl p-6 sm:p-8 border border-emerald-100 shadow-lg shadow-emerald-900/5">
                <div class="flex items-center justify-between pb-4 mb-6 border-b border-slate-100">
                    <div class="flex items-center gap-2.5">
                        <button onclick="navigateTo('scan')" class="p-2 hover:bg-slate-100 rounded-xl transition">
                            <i data-lucide="arrow-left" class="w-5 h-5 text-slate-600"></i>
                        </button>
                        <h1 class="text-xl font-extrabold text-slate-900">Halaman Hasil Deteksi & Solusi</h1>
                    </div>
                    <span class="text-xs font-bold px-3 py-1 rounded-full bg-emerald-100 text-emerald-800">Selesai Dipindai</span>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
                    <!-- Gambar Hasil Scan -->
                    <div class="lg:col-span-5">
                        <div class="rounded-2xl overflow-hidden border border-emerald-200 shadow-sm relative">
                            <img id="result-img" src="https://images.unsplash.com/photo-1591857177580-dc82b9ac4e1e?auto=format&fit=crop&w=800&q=80" alt="Hasil Scan Daun" class="w-full h-72 sm:h-80 object-cover">
                            <div class="absolute bottom-3 left-3 right-3 bg-black/65 backdrop-blur-md text-white px-4 py-2.5 rounded-xl flex items-center justify-between text-xs">
                                <span>Tingkat Akurasi AI</span>
                                <span class="font-extrabold text-emerald-400 text-sm">89% Akurat</span>
                            </div>
                        </div>
                    </div>

                    <!-- Detail Diagnosis & Solusi -->
                    <div class="lg:col-span-7 space-y-5">
                        <div>
                            <span class="text-xs font-bold uppercase tracking-wider text-amber-600 bg-amber-50 border border-amber-200 px-3 py-1 rounded-full">Terdeteksi Penyakit Jamur</span>
                            <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 mt-2">Bercak Daun / Leaf Spot</h2>
                            <p class="text-xs text-slate-500 mt-1">Patogen: <em>Cercospora capsici</em> / <em>Alternaria solani</em></p>
                        </div>

                        <div class="bg-slate-50 p-4 rounded-2xl border border-slate-100">
                            <h3 class="text-sm font-bold text-slate-800 mb-1.5 flex items-center gap-1.5">
                                <i data-lucide="alert-circle" class="w-4 h-4 text-amber-500"></i> Penyebab Utama
                            </h3>
                            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                                Disebabkan oleh infeksi jamur yang berkembang pesat pada kondisi kelembapan udara tinggi, percikan air hujan, serta sirkulasi udara antar tanaman yang terlalu rapat.
                            </p>
                        </div>

                        <div class="bg-emerald-50/70 p-4 rounded-2xl border border-emerald-100">
                            <h3 class="text-sm font-bold text-emerald-950 mb-2.5 flex items-center gap-1.5">
                                <i data-lucide="shield-check" class="w-4 h-4 text-emerald-600"></i> Solusi Penanganan Disarankan
                            </h3>
                            <ul class="space-y-2 text-xs sm:text-sm text-slate-700">
                                <li class="flex items-start gap-2">
                                    <span class="w-5 h-5 rounded-full bg-emerald-600 text-white text-xs flex items-center justify-center shrink-0 mt-0.5">1</span>
                                    <span>Pangkas dan musnahkan daun yang terinfeksi parah agar spora jamur tidak menyebar ke tanaman sehat.</span>
                                </li>
                                <li class="flex items-start gap-2">
                                    <span class="w-5 h-5 rounded-full bg-emerald-600 text-white text-xs flex items-center justify-center shrink-0 mt-0.5">2</span>
                                    <span>Semprotkan fungisida berbahan aktif Mankozeb atau fungisida nabati (ekstrak bawang putih/daun nimba) pada pagi hari.</span>
                                </li>
                                <li class="flex items-start gap-2">
                                    <span class="w-5 h-5 rounded-full bg-emerald-600 text-white text-xs flex items-center justify-center shrink-0 mt-0.5">3</span>
                                    <span>Hindari penyiraman langsung dari atas daun; siram langsung pada bagian pangkal akar.</span>
                                </li>
                            </ul>
                        </div>

                        <!-- Tombol Simpan & Tanya Ahli -->
                        <div class="flex flex-col sm:flex-row gap-3 pt-2">
                            <button onclick="saveResultAlert()" class="flex-1 py-3 px-5 bg-emerald-600 hover:bg-emerald-700 text-white font-bold rounded-xl shadow-md shadow-emerald-600/20 flex items-center justify-center gap-2 transition">
                                <i data-lucide="bookmark-check" class="w-4 h-4"></i>
                                <span>Simpan Hasil ke Riwayat</span>
                            </button>
                            <button onclick="alert('Menghubungkan ke Konsultan Penyuluh Pertanian Tani Scan...')" class="flex-1 py-3 px-5 bg-white hover:bg-emerald-50 text-emerald-800 border border-emerald-200 font-bold rounded-xl flex items-center justify-center gap-2 transition">
                                <i data-lucide="message-circle" class="w-4 h-4 text-emerald-600"></i>
                                <span>Tanya Ahli Pertanian</span>
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- ==================== BOTTOM NAVIGATION BAR (KHUSUS MOBILE) ==================== -->
    <nav class="md:hidden fixed bottom-0 inset-x-0 bg-white border-t border-emerald-100 shadow-[0_-4px_20px_rgba(0,0,0,0.05)] z-50">
        <div class="grid grid-cols-4 h-16">
            <button onclick="navigateTo('dashboard')" id="mob-dashboard" class="mob-btn flex flex-col items-center justify-center gap-1 text-slate-400">
                <i data-lucide="home" class="w-5 h-5"></i>
                <span class="text-[11px] font-semibold">Home</span>
            </button>
            <button onclick="navigateTo('scan')" id="mob-scan" class="mob-btn flex flex-col items-center justify-center gap-1 text-slate-400">
                <i data-lucide="scan-line" class="w-5 h-5"></i>
                <span class="text-[11px] font-semibold">Scan</span>
            </button>
            <button onclick="navigateTo('result')" id="mob-result" class="mob-btn flex flex-col items-center justify-center gap-1 text-slate-400">
                <i data-lucide="file-check-2" class="w-5 h-5"></i>
                <span class="text-[11px] font-semibold">Hasil</span>
            </button>
            <button onclick="navigateTo('auth')" id="mob-auth" class="mob-btn flex flex-col items-center justify-center gap-1 text-slate-400">
                <i data-lucide="user" class="w-5 h-5"></i>
                <span class="text-[11px] font-semibold">Akun</span>
            </button>
        </div>
    </nav>

    <!-- ==================== JAVASCRIPT INTERAKTIF ==================== -->
    <script>
        // Inisialisasi ikon Lucide
        lucide.createIcons();

        // Fungsi Navigasi Antar Halaman
        function navigateTo(pageId) {
            // Sembunyikan semua section
            document.querySelectorAll('.page-section').forEach(sec => sec.classList.add('hidden'));
            // Tampilkan halaman tujuan
            document.getElementById('page-' + pageId).classList.remove('hidden');

            // Update status aktif navigasi Desktop
            document.querySelectorAll('.nav-btn').forEach(btn => {
                btn.classList.remove('bg-emerald-600', 'text-white', 'shadow-sm');
                btn.classList.add('text-slate-600', 'hover:text-emerald-700');
            });
            const activeDesktop = document.getElementById('nav-' + pageId);
            if (activeDesktop) {
                activeDesktop.classList.remove('text-slate-600', 'hover:text-emerald-700');
                activeDesktop.classList.add('bg-emerald-600', 'text-white', 'shadow-sm');
            }

            // Update status aktif navigasi Mobile
            document.querySelectorAll('.mob-btn').forEach(btn => {
                btn.classList.remove('text-emerald-600');
                btn.classList.add('text-slate-400');
            });
            const activeMob = document.getElementById('mob-' + pageId);
            if (activeMob) {
                activeMob.classList.remove('text-slate-400');
                activeMob.classList.add('text-emerald-600');
            }

            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // Fungsi Switch Tab Login / Register
        function switchAuthTab(tab) {
            const formLogin = document.getElementById('form-login');
            const formRegister = document.getElementById('form-register');
            const tabLogin = document.getElementById('tab-login');
            const tabRegister = document.getElementById('tab-register');
            const authTitle = document.getElementById('auth-title');

            if (tab === 'login') {
                formLogin.classList.remove('hidden');
                formRegister.classList.add('hidden');
                tabLogin.className = 'py-2.5 text-sm font-bold rounded-lg bg-white text-emerald-700 shadow-sm transition';
                tabRegister.className = 'py-2.5 text-sm font-semibold rounded-lg text-slate-600 hover:text-emerald-700 transition';
                authTitle.innerText = 'Masuk & Daftar';
            } else {
                formLogin.classList.add('hidden');
                formRegister.classList.remove('hidden');
                tabRegister.className = 'py-2.5 text-sm font-bold rounded-lg bg-white text-emerald-700 shadow-sm transition';
                tabLogin.className = 'py-2.5 text-sm font-semibold rounded-lg text-slate-600 hover:text-emerald-700 transition';
                authTitle.innerText = 'Daftar Akun Baru';
            }
        }

        // Simulasi Submit Login/Register -> Langsung ke Dashboard
        function handleAuthSubmit(e) {
            e.preventDefault();
            navigateTo('dashboard');
        }

        // Preview Foto Saat Diunggah
        function previewImage(event) {
            const file = event.target.files[0];
            if (file) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    document.getElementById('upload-placeholder').classList.add('hidden');
                    document.getElementById('image-preview-container').classList.remove('hidden');
                    document.getElementById('preview-img').src = e.target.result;
                    document.getElementById('result-img').src = e.target.result;
                }
                reader.readAsDataURL(file);
            }
        }

        // Simulasi Loading Analisis AI
        function startAnalysis() {
            const btn = document.getElementById('btn-analyze');
            const originalHTML = btn.innerHTML;
            btn.innerHTML = `<svg class="animate-spin h-5 w-5 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24"><circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle><path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path></svg> <span>Menganalisis Daun dengan AI...</span>`;
            btn.disabled = true;

            setTimeout(() => {
                btn.innerHTML = originalHTML;
                btn.disabled = false;
                navigateTo('result');
            }, 1200);
        }

        function saveResultAlert() {
            alert('Hasil deteksi "Bercak Daun / Leaf Spot" berhasil disimpan ke Riwayat Pemindaian Anda!');
            navigateTo('dashboard');
        }

        // Set halaman awal saat dimuat (Login/Register)
        navigateTo('auth');
    </script>
</body>
</html>
