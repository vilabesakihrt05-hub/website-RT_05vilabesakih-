<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <!-- Meta Anti-Cache -->
    <meta http-equiv="Cache-Control" content="no-cache, no-store, must-revalidate">
    <meta http-equiv="Pragma" content="no-cache">
    <meta http-equiv="Expires" content="0">
    <title>Portal Resmi RT 05 / RW 013 Purigading Villa Besakih</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        rtgreen: {
                            50: '#f0fdf4', 100: '#dcfce7', 200: '#bbf7d0', 300: '#86efac',
                            400: '#4ade80', 500: '#22c55e', 600: '#16a34a', 700: '#15803d',
                            800: '#166534', 900: '#14532d', 950: '#052e16',
                        },
                        rtgold: { 400: '#fbbf24', 500: '#f59e0b', 600: '#d97706' },
                        rtcream: { 50: '#fdfbf7', 100: '#f7f2e7', 200: '#eee3cb', 300: '#e1cd9d' }
                    },
                    fontFamily: { sans: ['Inter', 'sans-serif'] }
                }
            }
        }
    </script>
    
    <!-- Font Awesome Icons & Chart.js -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap');
        
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f7f2e7;
            color: #1e293b;
        }

        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f1f1;
        }
        ::-webkit-scrollbar-thumb {
            background: #15803d;
            border-radius: 4px;
        }

        @media print {
            body * {
                visibility: hidden !important;
            }
            .print-active-container, .print-active-container * {
                visibility: visible !important;
            }
            .print-active-container {
                position: absolute !important;
                left: 0 !important;
                top: 0 !important;
                width: 100% !important;
                background: white !important;
                color: black !important;
                padding: 10px !important;
                display: block !important;
            }
            .no-print {
                display: none !important;
            }
        }
    </style>
</head>
<body class="bg-rtcream-100 text-slate-800 antialiased min-h-screen flex flex-col justify-between">

    <!-- Toast Notification Container -->
    <div id="toast-container" class="fixed top-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- HEADER & NAVIGATION -->
    <header class="sticky top-0 z-40 bg-rtgreen-900 text-white shadow-md border-b border-rtgreen-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-20">
                <a href="#beranda" class="flex items-center gap-3 group">
                    <div class="w-12 h-12 bg-rtcream-100 rounded-2xl flex items-center justify-center text-rtgreen-900 font-black text-xl shadow border-2 border-rtgold-500 group-hover:scale-105 transition">
                        <i class="fa-solid fa-city text-rtgreen-800"></i>
                    </div>
                    <div>
                        <div class="flex items-center gap-2">
                            <h1 class="font-black text-lg sm:text-xl tracking-tight text-white">RT 05 / RW 013</h1>
                            <span class="bg-rtgold-500 text-rtgreen-950 font-extrabold text-[10px] px-2 py-0.5 rounded-full uppercase tracking-wider shadow-sm">Resmi</span>
                        </div>
                        <p class="text-xs text-rtgreen-200 font-medium hidden sm:block">Purigading Villa Besakih, Kel. Jatimelati, Kec. Pondok Melati</p>
                    </div>
                </a>

                <nav class="hidden lg:flex items-center gap-1 xl:gap-2 text-xs font-semibold">
                    <a href="#beranda" class="px-2.5 py-1.5 rounded-lg hover:bg-rtgreen-800 transition text-rtcream-100 hover:text-white">1. Beranda</a>
                    <a href="#profil-rt" class="px-2.5 py-1.5 rounded-lg hover:bg-rtgreen-800 transition text-rtcream-100 hover:text-white">2. Profil & Program</a>
                    <a href="#pengurus" class="px-2.5 py-1.5 rounded-lg hover:bg-rtgreen-800 transition text-rtcream-100 hover:text-white">3. Susunan Pengurus</a>
                    <a href="#pengumuman" class="px-2.5 py-1.5 rounded-lg hover:bg-rtgreen-800 transition text-rtcream-100 hover:text-white">4. Pengumuman</a>
                    <a href="#aktivitas" class="px-2.5 py-1.5 rounded-lg hover:bg-rtgreen-800 transition text-rtcream-100 hover:text-white">5. Aktivitas</a>
                    <a href="#keuangan" class="px-2.5 py-1.5 rounded-lg hover:bg-rtgreen-800 transition text-rtcream-100 hover:text-white">6. Keuangan RT</a>
                    <a href="#qris-iuran" class="px-2.5 py-1.5 rounded-lg hover:bg-rtgreen-800 transition text-rtgold-400 font-bold hover:text-rtgold-300">7. Iuran Warga</a>
                    <a href="#layanan" class="px-2.5 py-1.5 rounded-lg hover:bg-rtgreen-800 transition text-rtcream-100 hover:text-white">8. Layanan Surat</a>
                    <a href="#pendataan" class="px-2.5 py-1.5 rounded-lg hover:bg-rtgreen-800 transition text-rtcream-100 hover:text-white">9. Pendataan Warga</a>
                    <a href="#lapor" class="px-2.5 py-1.5 rounded-lg hover:bg-rtgreen-800 transition text-rtcream-100 hover:text-white">10. Lapor RT</a>
                </nav>

                <div class="hidden sm:flex items-center gap-3">
                    <button type="button" onclick="handleAdminAuthClick()" class="bg-rtgold-500 hover:bg-rtgold-600 text-rtgreen-950 font-extrabold px-4 py-2 rounded-xl text-xs flex items-center gap-2 shadow-md hover:shadow-lg transition cursor-pointer">
                        <i class="fa-solid fa-user-shield text-sm"></i>
                        <span id="btn-admin-text">Login Pengurus</span>
                    </button>
                </div>

                <button type="button" onclick="toggleMobileMenu()" class="lg:hidden text-rtcream-100 p-2 rounded-xl hover:bg-rtgreen-800 focus:outline-none">
                    <i class="fa-solid fa-bars text-xl"></i>
                </button>
            </div>
        </div>

        <div id="mobile-menu" class="hidden lg:hidden bg-rtgreen-950 border-t border-rtgreen-800 px-4 pt-3 pb-6 space-y-2 text-sm font-medium">
            <a href="#beranda" onclick="toggleMobileMenu()" class="block py-2 px-3 rounded-lg hover:bg-rtgreen-800 text-rtcream-100">1. Beranda</a>
            <a href="#profil-rt" onclick="toggleMobileMenu()" class="block py-2 px-3 rounded-lg hover:bg-rtgreen-800 text-rtcream-100">2. Profil & Program</a>
            <a href="#pengurus" onclick="toggleMobileMenu()" class="block py-2 px-3 rounded-lg hover:bg-rtgreen-800 text-rtcream-100">3. Susunan Pengurus</a>
            <a href="#pengumuman" onclick="toggleMobileMenu()" class="block py-2 px-3 rounded-lg hover:bg-rtgreen-800 text-rtcream-100">4. Pengumuman</a>
            <a href="#aktivitas" onclick="toggleMobileMenu()" class="block py-2 px-3 rounded-lg hover:bg-rtgreen-800 text-rtcream-100">5. Aktivitas</a>
            <a href="#keuangan" onclick="toggleMobileMenu()" class="block py-2 px-3 rounded-lg hover:bg-rtgreen-800 text-rtcream-100">6. Keuangan RT</a>
            <a href="#qris-iuran" onclick="toggleMobileMenu()" class="block py-2 px-3 rounded-lg hover:bg-rtgreen-800 text-rtgold-400 font-bold">7. Iuran Warga & Kartu Digital</a>
            <a href="#layanan" onclick="toggleMobileMenu()" class="block py-2 px-3 rounded-lg hover:bg-rtgreen-800 text-rtcream-100">8. Layanan Surat</a>
            <a href="#pendataan" onclick="toggleMobileMenu()" class="block py-2 px-3 rounded-lg hover:bg-rtgreen-800 text-rtcream-100">9. Pendataan Warga</a>
            <a href="#lapor" onclick="toggleMobileMenu()" class="block py-2 px-3 rounded-lg hover:bg-rtgreen-800 text-rtcream-100">10. Lapor RT</a>
            <div class="pt-3 border-t border-rtgreen-800">
                <button type="button" onclick="toggleMobileMenu(); handleAdminAuthClick();" class="w-full bg-rtgold-500 text-rtgreen-950 font-bold py-2.5 rounded-xl text-xs flex items-center justify-center gap-2 cursor-pointer">
                    <i class="fa-solid fa-user-shield"></i>
                    <span>Login Pengurus / Admin</span>
                </button>
            </div>
        </div>
    </header>

    <main class="flex-grow">
        <!-- SEKSI 1: BERANDA -->
        <section id="beranda" class="relative bg-rtgreen-900 text-white pt-12 pb-20 overflow-hidden">
            <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#ffffff_1px,transparent_1px)] [background-size:16px_16px]"></div>
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                    <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
                        <div class="inline-flex items-center gap-2 bg-rtgreen-800/80 border border-rtgreen-700/80 px-3.5 py-1.5 rounded-full text-xs text-rtgold-400 font-bold tracking-wide">
                            <i class="fa-solid fa-house-flag"></i>
                            <span>SELAMAT DATANG WARGA RT 05</span>
                        </div>
                        <h1 class="text-3xl sm:text-4xl lg:text-5xl font-black leading-tight tracking-tight text-white">
                            Portal Layanan & Transparansi <span class="text-rtgold-400">RT 05 RW 013</span> Purigading Villa Besakih
                        </h1>
                        <p class="text-slate-200 text-sm sm:text-base max-w-2xl font-normal leading-relaxed">
                            Sistem informasi resmi untuk kemudahan pelayanan administrasi surat, transparansi kas keuangan, pendataan warga, dan laporan aduan Warga.
                        </p>
                        <div class="flex flex-wrap items-center justify-center lg:justify-start gap-3 pt-2">
                            <a href="#layanan" class="bg-rtgold-500 hover:bg-rtgold-600 text-rtgreen-950 font-extrabold px-5 py-3 rounded-xl text-xs sm:text-sm flex items-center gap-2 shadow-lg transition">
                                <i class="fa-solid fa-file-signature"></i>
                                <span>Ajukan Surat Pengantar</span>
                            </a>
                            <a href="#pendataan" class="bg-rtgreen-800 hover:bg-rtgreen-700 border border-rtgreen-600 text-white font-bold px-5 py-3 rounded-xl text-xs sm:text-sm flex items-center gap-2 shadow transition">
                                <i class="fa-solid fa-address-card"></i>
                                <span>Pendataan Warga</span>
                            </a>
                            <a href="#lapor" class="bg-rtgreen-950/60 hover:bg-rtgreen-950 text-rtgold-400 border border-rtgold-500/30 font-bold px-5 py-3 rounded-xl text-xs sm:text-sm flex items-center gap-2 transition">
                                <i class="fa-solid fa-bullhorn"></i>
                                <span>Lapor RT</span>
                            </a>
                        </div>
                    </div>

                    <div class="lg:col-span-5 space-y-4">
                        <div class="grid grid-cols-2 gap-3">
                            <div class="bg-rtgreen-800/60 border border-rtgreen-700/60 p-4 rounded-2xl text-center backdrop-blur shadow">
                                <i class="fa-solid fa-house-user text-rtgold-400 text-xl mb-1"></i>
                                <h3 id="stat-kk-count" class="text-2xl font-black text-white">0</h3>
                                <p class="text-[11px] text-slate-300 font-medium">Kepala Keluarga (KK)</p>
                            </div>
                            <div class="bg-rtgreen-800/60 border border-rtgreen-700/60 p-4 rounded-2xl text-center backdrop-blur shadow">
                                <i class="fa-solid fa-users text-rtgold-400 text-xl mb-1"></i>
                                <h3 id="stat-jiwa-count" class="text-2xl font-black text-white">0</h3>
                                <p class="text-[11px] text-slate-300 font-medium">Total Jiwa / Warga</p>
                            </div>
                            <div class="bg-rtgreen-800/60 border border-rtgreen-700/60 p-4 rounded-2xl text-center backdrop-blur shadow">
                                <i class="fa-solid fa-user-check text-rtgold-400 text-xl mb-1"></i>
                                <h3 id="stat-tetap-count" class="text-2xl font-black text-white">0 KK</h3>
                                <p class="text-[11px] text-slate-300 font-medium">Warga Tetap</p>
                            </div>
                            <div class="bg-rtgreen-800/60 border border-rtgreen-700/60 p-4 rounded-2xl text-center backdrop-blur shadow">
                                <i class="fa-solid fa-wallet text-rtgold-400 text-xl mb-1"></i>
                                <h3 id="stat-saldo-kas" class="text-xl font-black text-rtgold-400">Rp 21.300.000</h3>
                                <p class="text-[11px] text-slate-300 font-medium">Saldo Kas Keuangan</p>
                            </div>
                        </div>

                        <div class="grid grid-cols-2 gap-3">
                            <div class="bg-white p-3 rounded-2xl border border-rtcream-300 shadow">
                                <div class="flex items-center justify-between mb-1">
                                    <span class="text-[10px] font-bold text-rtgreen-900 uppercase"><i class="fa-solid fa-venus-mars text-blue-500"></i> Gender Jiwa</span>
                                    <span id="chart-total-jiwa-badge" class="text-[9px] bg-rtcream-200 px-1.5 py-0.5 rounded font-bold">0 Jiwa</span>
                                </div>
                                <div class="h-28 flex items-center justify-center">
                                    <canvas id="heroGenderChart"></canvas>
                                </div>
                            </div>
                            <div class="bg-white p-3 rounded-2xl border border-rtcream-300 shadow">
                                <div class="flex items-center justify-between mb-1">
                                    <span class="text-[10px] font-bold text-rtgreen-900 uppercase"><i class="fa-solid fa-house text-emerald-500"></i> Status Warga</span>
                                    <span id="chart-total-kk-badge" class="text-[9px] bg-rtcream-200 px-1.5 py-0.5 rounded font-bold">0 KK</span>
                                </div>
                                <div class="h-28 flex items-center justify-center">
                                    <canvas id="heroStatusChart"></canvas>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- SEKSI 2: PROFIL DAN PROGRAM -->
        <section id="profil-rt" class="py-16 bg-rtcream-50 border-b border-rtcream-200">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
                <div class="text-center max-w-3xl mx-auto space-y-3">
                    <span class="bg-rtcream-200 text-rtgreen-900 font-extrabold text-xs px-3.5 py-1 rounded-full uppercase tracking-wider">PROFIL & VISI PENGURUS</span>
                    <h2 class="text-2xl sm:text-3xl font-black text-rtgreen-950">Profil RT 05 RW 013 Villa Besakih</h2>
                    <p id="display-profile-text" class="text-slate-600 text-sm leading-relaxed"></p>
                </div>

                <div class="bg-white rounded-3xl p-6 sm:p-8 border border-rtcream-300 shadow-md">
                    <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                        <div class="lg:col-span-7 space-y-6">
                            <div class="space-y-2">
                                <div class="inline-flex items-center gap-2 bg-rtgold-500/10 text-rtgold-600 font-black text-xs px-3 py-1 rounded-lg">
                                    <i class="fa-solid fa-quote-left"></i> MOTTO / SLOGAN RESMI RT 05
                                </div>
                                <blockquote id="display-motto-text" class="text-xl sm:text-2xl font-black text-rtgreen-900 italic leading-snug"></blockquote>
                            </div>

                            <div class="bg-rtgreen-900 text-white p-5 rounded-2xl space-y-2 shadow">
                                <h3 class="text-xs font-bold uppercase text-rtgold-400 tracking-wider"><i class="fa-solid fa-eye mr-1"></i> Visi Pengurus (2026 – 2031)</h3>
                                <p id="display-visi-text" class="text-sm font-semibold text-slate-100 leading-relaxed"></p>
                            </div>

                            <div class="space-y-2">
                                <h3 class="text-xs font-bold uppercase text-rtgreen-900 tracking-wider"><i class="fa-solid fa-bullseye text-rtgold-500 mr-1"></i> Misi Pengurus:</h3>
                                <ul id="display-misi-list" class="grid grid-cols-1 sm:grid-cols-2 gap-2 text-xs text-slate-700 font-medium"></ul>
                            </div>
                        </div>

                        <div class="lg:col-span-5">
                            <div id="display-motto-img-container" class="rounded-2xl overflow-hidden border-2 border-rtgold-400/50 shadow-md h-56 sm:h-72 bg-rtcream-200 flex items-center justify-center">
                                <img id="display-motto-img" src="https://placehold.co/1200x400/14532d/ffffff?text=Smart+RT+05+Purigading+Villa+Besakih" alt="Banner Ilustrasi Profil RT" class="w-full h-full object-cover">
                            </div>
                        </div>
                    </div>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-2 gap-8 pt-4">
                    <div class="bg-white rounded-3xl p-6 border border-rtcream-300 shadow-sm space-y-4">
                        <div class="flex items-center justify-between border-b border-rtcream-200 pb-3">
                            <h3 class="font-extrabold text-rtgreen-900 text-base flex items-center gap-2">
                                <i class="fa-solid fa-map-location-dot text-rtgold-500"></i> Roadmap Kepengurusan (2026 – 2031)
                            </h3>
                            <span class="text-[10px] bg-rtcream-200 text-rtgreen-800 font-bold px-2.5 py-0.5 rounded-full">5 Tahun</span>
                        </div>
                        <div id="display-roadmap-container" class="grid grid-cols-1 sm:grid-cols-2 gap-3"></div>
                    </div>

                    <div class="bg-white rounded-3xl p-6 border border-rtcream-300 shadow-sm space-y-4">
                        <div class="flex items-center justify-between border-b border-rtcream-200 pb-3">
                            <h3 class="font-extrabold text-rtgreen-900 text-base flex items-center gap-2">
                                <i class="fa-solid fa-list-check text-rtgreen-600"></i> Program Kerja & Prioritas Lingkungan
                            </h3>
                            <span class="text-[10px] bg-rtgreen-100 text-rtgreen-800 font-bold px-2.5 py-0.5 rounded-full">Program Utama</span>
                        </div>
                        <div id="display-program-container" class="grid grid-cols-1 sm:grid-cols-2 gap-3"></div>
                    </div>
                </div>
            </div>
        </section>

        <!-- SEKSI 3: SUSUNAN PENGURUS -->
        <section id="pengurus" class="py-16 bg-white border-b border-rtcream-200">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-10">
                <div class="text-center max-w-2xl mx-auto space-y-2">
                    <span class="bg-rtcream-200 text-rtgreen-900 font-extrabold text-xs px-3.5 py-1 rounded-full uppercase tracking-wider">ORGANISASI RT</span>
                    <h2 class="text-2xl sm:text-3xl font-black text-rtgreen-950">Susunan Pengurus RT 05 RW 013</h2>
                    <p class="text-slate-600 text-xs sm:text-sm">
                        Tim pengurus yang siap melayani kebutuhan administrasi dan menjaga kerukunan serta ketertiban lingkungan.
                    </p>
                </div>

                <div id="display-pengurus-inti-grid" class="grid grid-cols-1 md:grid-cols-3 gap-6"></div>

                <div class="border-t border-rtcream-200 pt-8">
                    <h3 class="text-sm font-black text-rtgreen-900 uppercase tracking-wider text-center mb-6">Ketua Seksi Operasional RT 05</h3>
                    <div id="display-seksi-grid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-7 gap-3"></div>
                </div>
            </div>
        </section>

        <!-- SEKSI 4: PENGUMUMAN -->
        <section id="pengumuman" class="py-16 bg-rtcream-50 border-b border-rtcream-200">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
                <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4">
                    <div>
                        <span class="bg-rtcream-200 text-rtgreen-900 font-extrabold text-xs px-3.5 py-1 rounded-full uppercase tracking-wider">INFORMASI TERKINI</span>
                        <h2 class="text-2xl sm:text-3xl font-black text-rtgreen-950 mt-1">Pengumuman & Pemberitahuan Warga</h2>
                    </div>
                </div>

                <div id="pengumuman-grid-container" class="grid grid-cols-1 md:grid-cols-3 gap-6"></div>
            </div>
        </section>

        <!-- SEKSI 5: AKTIVITAS -->
        <section id="aktivitas" class="py-16 bg-white border-b border-rtcream-200">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
                <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4">
                    <div>
                        <span class="bg-rtcream-200 text-rtgreen-900 font-extrabold text-xs px-3.5 py-1 rounded-full uppercase tracking-wider">GALERI LINGKUNGAN</span>
                        <h2 class="text-2xl sm:text-3xl font-black text-rtgreen-950 mt-1">Aktivitas & Kerja Bakti Warga</h2>
                    </div>
                    <div class="flex items-center gap-2 overflow-x-auto pb-1">
                        <button type="button" onclick="filterAktivitas('semua')" class="btn-filter-aktivitas bg-rtgreen-800 text-white font-bold px-3.5 py-1.5 rounded-xl text-xs whitespace-nowrap">Semua</button>
                        <button type="button" onclick="filterAktivitas('Kerja Bakti')" class="btn-filter-aktivitas bg-rtcream-200 text-rtgreen-900 font-bold px-3.5 py-1.5 rounded-xl text-xs whitespace-nowrap">Kerja Bakti</button>
                        <button type="button" onclick="filterAktivitas('Olahraga')" class="btn-filter-aktivitas bg-rtcream-200 text-rtgreen-900 font-bold px-3.5 py-1.5 rounded-xl text-xs whitespace-nowrap">Olahraga</button>
                        <button type="button" onclick="filterAktivitas('Sosial')" class="btn-filter-aktivitas bg-rtcream-200 text-rtgreen-900 font-bold px-3.5 py-1.5 rounded-xl text-xs whitespace-nowrap">Sosial</button>
                        <button type="button" onclick="openUploadAktivitasModal()" class="bg-rtgold-500 hover:bg-rtgold-600 text-rtgreen-950 font-extrabold px-3.5 py-1.5 rounded-xl text-xs flex items-center gap-1.5 shadow transition ml-auto cursor-pointer">
                            <i class="fa-solid fa-cloud-arrow-up"></i> Upload Foto
                        </button>
                    </div>
                </div>

                <div id="aktivitas-grid" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6"></div>
            </div>
        </section>

        <!-- SEKSI 6: KEUANGAN RT -->
        <section id="keuangan" class="py-16 bg-rtcream-50 border-b border-rtcream-200">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-10">
                <div class="text-center max-w-2xl mx-auto space-y-2">
                    <span class="bg-rtcream-200 text-rtgreen-900 font-extrabold text-xs px-3.5 py-1 rounded-full uppercase tracking-wider">TRANSPARANSI KAS</span>
                    <h2 class="text-2xl sm:text-3xl font-black text-rtgreen-950">Laporan Keuangan Kas RT 05</h2>
                    <p class="text-slate-600 text-xs sm:text-sm">Laporan kas terbuka untuk menjamin akuntabilitas pengeluaran dan penerimaan iuran bulanan warga.</p>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                    <div class="bg-white p-6 rounded-3xl border border-rtcream-300 shadow-sm space-y-2">
                        <div class="flex items-center justify-between text-xs font-bold text-slate-500">
                            <span>TOTAL PEMASUKAN</span>
                            <i class="fa-solid fa-arrow-down-left text-emerald-600 text-base"></i>
                        </div>
                        <h3 id="display-total-pemasukan" class="text-2xl font-black text-emerald-600">Rp 0</h3>
                        <p class="text-[11px] text-slate-400">Akumulasi iuran & donasi warga</p>
                    </div>
                    <div class="bg-white p-6 rounded-3xl border border-rtcream-300 shadow-sm space-y-2">
                        <div class="flex items-center justify-between text-xs font-bold text-slate-500">
                            <span>TOTAL PENGELUARAN</span>
                            <i class="fa-solid fa-arrow-up-right text-rose-600 text-base"></i>
                        </div>
                        <h3 id="display-total-pengeluaran" class="text-2xl font-black text-rose-600">Rp 0</h3>
                        <p class="text-[11px] text-slate-400">Biaya keamanan, sampah & operasional</p>
                    </div>
                    <div class="bg-rtgreen-900 text-white p-6 rounded-3xl shadow-md space-y-2 relative overflow-hidden">
                        <div class="flex items-center justify-between text-xs font-bold text-rtgold-400">
                            <span>SALDO KAS SAAT INI</span>
                            <i class="fa-solid fa-vault text-base"></i>
                        </div>
                        <h3 id="display-saldo-sekarang" class="text-2xl sm:text-3xl font-black text-rtgold-400">Rp 0</h3>
                        <p class="text-[11px] text-rtcream-200">Diperbarui secara real-time</p>
                    </div>
                </div>

                <div class="bg-white rounded-3xl p-6 border border-rtcream-300 shadow-sm space-y-4">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 border-b border-rtcream-200 pb-3">
                        <h3 class="font-extrabold text-rtgreen-900 text-sm sm:text-base flex items-center gap-2">
                            <i class="fa-solid fa-chart-column text-rtgreen-700"></i> Grafik Pemasukan Iuran Bulanan Warga (2026)
                        </h3>
                        <span class="text-xs text-slate-500 font-medium">Satuan: Rupiah (Rp)</span>
                    </div>
                    <div class="h-64">
                        <canvas id="keuanganBarChart"></canvas>
                    </div>
                </div>
            </div>
        </section>

        <!-- SEKSI 7: IURAN WARGA & KARTU DIGITAL -->
        <section id="qris-iuran" class="py-16 bg-white border-b border-rtcream-200">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-10">
                <div class="text-center max-w-2xl mx-auto space-y-2">
                    <span class="bg-rtgold-500 text-rtgreen-950 font-black text-xs px-3.5 py-1 rounded-full uppercase tracking-wider">PEMBAYARAN & KARTU DIGITAL</span>
                    <h2 class="text-2xl sm:text-3xl font-black text-rtgreen-950">Iuran Warga & Kartu Digital Lingkungan</h2>
                    <p class="text-slate-600 text-xs sm:text-sm">Scan QRIS untuk pembayaran iuran bulanan dan cek status kartu iuran digital warga berbasis NIK Kepala Keluarga.</p>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
                    <div class="lg:col-span-5 bg-rtcream-50 rounded-3xl p-6 border-2 border-rtgold-500/80 shadow-md space-y-6 text-center">
                        <span class="bg-rtgold-500 text-rtgreen-950 font-black text-[10px] px-3 py-1 rounded-full uppercase tracking-wider">REKENING RESMI RT 05</span>
                        <div class="space-y-2">
                            <h3 class="font-extrabold text-rtgreen-950 text-base">Pembayaran Iuran Warga Bulanan</h3>
                            <p class="text-slate-600 text-xs">Scan QRIS atau transfer bank resmi di bawah ini untuk pembayaran iuran bulanan / kebersihan.</p>
                        </div>

                        <div class="w-64 h-64 mx-auto bg-white p-3 rounded-2xl border-2 border-rtcream-300 shadow-inner flex items-center justify-center">
                            <img id="display-qris-img" src="" alt="QRIS RT 05" class="w-full h-full object-contain">
                        </div>

                        <div class="bg-white p-4 rounded-2xl border border-rtcream-300 text-xs space-y-1">
                            <p class="text-slate-500 font-medium">Bank Penerima / E-Wallet:</p>
                            <p id="display-bank-name" class="font-black text-rtgreen-900 text-sm"></p>
                            <p class="text-slate-500 font-medium pt-1">Nomor Rekening Kas RT:</p>
                            <div class="flex items-center justify-center gap-2">
                                <span id="display-bank-no" class="font-black text-rtgold-600 text-base tracking-wider"></span>
                                <button type="button" onclick="copyRekeningText()" class="text-slate-400 hover:text-rtgreen-800 p-1 rounded" title="Salin Rekening">
                                    <i class="fa-regular fa-copy"></i>
                                </button>
                            </div>
                            <p id="display-bank-an" class="text-[11px] text-slate-500 italic pt-1"></p>
                        </div>

                        <button type="button" onclick="openModalLaporIuran()" class="w-full bg-rtgreen-800 hover:bg-rtgreen-900 text-white font-extrabold py-3 rounded-xl text-xs flex items-center justify-center gap-2 shadow transition cursor-pointer">
                            <i class="fa-solid fa-cloud-arrow-up"></i>
                            <span>Lapor & Upload Bukti Transfer Iuran</span>
                        </button>
                    </div>

                    <div class="lg:col-span-7 bg-white rounded-3xl p-6 border border-rtcream-300 shadow-md space-y-6">
                        <div class="border-b border-rtcream-200 pb-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                            <div>
                                <h3 class="font-extrabold text-rtgreen-950 text-base flex items-center gap-2">
                                    <i class="fa-solid fa-id-card text-rtgold-500"></i> Kartu Iuran Lingkungan Digital Warga
                                </h3>
                                <p class="text-xs text-slate-500">Cek rekap pembayaran iuran bulanan keluarga berbasis NIK Kepala Keluarga.</p>
                            </div>
                            <button type="button" onclick="printKartuIuranPDF()" class="bg-rtgold-500 hover:bg-rtgold-600 text-rtgreen-950 font-bold px-3.5 py-2 rounded-xl text-xs flex items-center gap-1.5 shadow transition cursor-pointer">
                                <i class="fa-solid fa-print"></i> Cetak / Download Kartu
                            </button>
                        </div>

                        <div class="space-y-2">
                            <label class="block text-xs font-extrabold text-rtgreen-900 uppercase">Cari Berdasarkan NIK Kepala Keluarga (16 Digit)</label>
                            <div class="flex gap-2">
                                <input type="text" id="kartu-nik-input" placeholder="Masukkan 16 digit NIK..." class="w-full bg-rtcream-50 border border-rtcream-300 rounded-xl px-4 py-2.5 text-xs font-semibold focus:outline-none focus:border-rtgreen-700">
                                <button type="button" onclick="searchKartuIuranByNik()" class="bg-rtgreen-800 hover:bg-rtgreen-900 text-white font-extrabold px-5 py-2.5 rounded-xl text-xs shrink-0 transition cursor-pointer">
                                    <i class="fa-solid fa-magnifying-glass"></i> Cari
                                </button>
                            </div>
                            <div class="flex flex-wrap items-center gap-2 pt-1 text-[11px] text-slate-500">
                                <span>Atau klik contoh NIK:</span>
                                <button type="button" onclick="quickSelectNik('3275011203750001')" class="bg-rtcream-200 hover:bg-rtcream-300 text-rtgreen-900 px-2 py-0.5 rounded font-bold cursor-pointer">Bpk. Hery (H8/01)</button>
                                <button type="button" onclick="quickSelectNik('3275011508800002')" class="bg-rtcream-200 hover:bg-rtcream-300 text-rtgreen-900 px-2 py-0.5 rounded font-bold cursor-pointer">Bpk. Hari (H8/05)</button>
                            </div>
                        </div>

                        <div id="kartu-digital-printable-area" class="bg-rtgreen-900 text-white rounded-3xl p-6 shadow-xl border-2 border-rtgold-400 space-y-6 relative overflow-hidden">
                            <div class="absolute -top-10 -right-10 w-32 h-32 bg-rtgold-500/10 rounded-full blur-xl"></div>
                            
                            <div class="flex items-center justify-between border-b border-rtgreen-700/80 pb-4">
                                <div class="flex items-center gap-3">
                                    <div class="w-10 h-10 bg-rtcream-100 text-rtgreen-900 rounded-xl flex items-center justify-center font-black text-lg">
                                        <i class="fa-solid fa-city"></i>
                                    </div>
                                    <div>
                                        <h4 class="font-black text-sm text-white tracking-wide">KARTU IURAN LINGKUNGAN DIGITAL</h4>
                                        <p class="text-[10px] text-rtgold-400 font-bold">RT 05 / RW 013 PURIGADING VILLA BESAKIH</p>
                                    </div>
                                </div>
                                <span class="bg-rtgold-500 text-rtgreen-950 font-black text-[9px] px-2.5 py-1 rounded-full uppercase">Resmi 2026</span>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3 bg-rtgreen-950/70 p-4 rounded-2xl border border-rtgreen-800 text-xs">
                                <div>
                                    <p class="text-[10px] text-slate-400 font-semibold">Nama Kepala Keluarga</p>
                                    <p id="card-nama-kk" class="font-bold text-white mt-0.5 truncate">-</p>
                                </div>
                                <div class="overflow-hidden">
                                    <p class="text-[10px] text-slate-400 font-semibold">NIK KK</p>
                                    <div class="flex items-center gap-1.5 mt-0.5">
                                        <p id="card-nik-kk" class="font-bold text-rtgold-400 tracking-wider truncate">-</p>
                                        <button type="button" onclick="toggleNikCardVisibility()" class="text-rtgold-400 hover:text-white p-0.5 shrink-0" title="Tampilkan / Sembunyikan NIK">
                                            <i id="card-nik-eye-icon" class="fa-solid fa-eye-slash text-xs"></i>
                                        </button>
                                    </div>
                                </div>
                                <div>
                                    <p class="text-[10px] text-slate-400 font-semibold">Alamat Rumah</p>
                                    <p id="card-alamat-rumah" class="font-bold text-white mt-0.5 truncate">-</p>
                                </div>
                                <div>
                                    <p class="text-[10px] text-slate-400 font-semibold">Status Warga</p>
                                    <p id="card-status-warga" class="font-bold text-emerald-400 mt-0.5">-</p>
                                </div>
                            </div>

                            <div class="space-y-2">
                                <p class="text-[11px] font-bold text-rtgold-400 uppercase tracking-wider">
                                    <i class="fa-solid fa-calendar-days mr-1"></i> Status Pembayaran Iuran Tahun 2026 <span id="card-nominal-display">(Rp 100.000 / Bulan)</span>
                                </p>
                                <div id="card-bulan-grid" class="grid grid-cols-3 sm:grid-cols-4 gap-2 text-center text-xs"></div>
                            </div>

                            <div class="pt-3 border-t border-rtgreen-800 flex items-center justify-between text-[11px]">
                                <div class="text-slate-300">
                                    <p class="font-medium">Diverifikasi oleh Kas RT 05:</p>
                                    <p class="font-bold text-rtgold-400">Bendahara (Bpk. Rusdi)</p>
                                </div>
                                <div class="bg-emerald-600/30 border border-emerald-500/50 text-emerald-300 font-bold px-3 py-1 rounded-xl flex items-center gap-1.5 text-[10px]">
                                    <i class="fa-solid fa-shield-check"></i> Terverifikasi Digital
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- SEKSI 8: LAYANAN SURAT PENGANTAR -->
        <section id="layanan" class="py-16 bg-rtcream-50 border-b border-rtcream-200">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-10">
                <div class="text-center max-w-2xl mx-auto space-y-2">
                    <span class="bg-rtcream-200 text-rtgreen-900 font-extrabold text-xs px-3.5 py-1 rounded-full uppercase tracking-wider">PELAYANAN MANDIRI</span>
                    <h2 class="text-2xl sm:text-3xl font-black text-rtgreen-950">Layanan Surat Pengantar Online</h2>
                    <p class="text-slate-600 text-xs sm:text-sm">Permohonan surat pengantar RT/RW untuk pembuatan KTP, KK, Domisili, atau keperluan administrasi lainnya secara digital.</p>
                </div>

                <div class="max-w-3xl mx-auto bg-white rounded-3xl p-6 sm:p-8 border border-rtcream-300 shadow-md">
                    <form onsubmit="handleFormSurat(event)" class="space-y-4">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label class="block text-xs font-bold text-rtgreen-900 mb-1">Nama Pemohon *</label>
                                <input type="text" id="surat-nama" required placeholder="Nama lengkap sesuai KTP" class="w-full bg-rtcream-50 border border-rtcream-300 rounded-xl px-3.5 py-2.5 text-xs font-semibold focus:outline-none focus:border-rtgreen-700">
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-rtgreen-900 mb-1">NIK Pemohon *</label>
                                <input type="text" id="surat-nik" required placeholder="16 Digit NIK" class="w-full bg-rtcream-50 border border-rtcream-300 rounded-xl px-3.5 py-2.5 text-xs font-semibold focus:outline-none focus:border-rtgreen-700">
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label class="block text-xs font-bold text-rtgreen-900 mb-1">Nomor WhatsApp *</label>
                                <input type="tel" id="surat-wa" required placeholder="Contoh: 08123456789" class="w-full bg-rtcream-50 border border-rtcream-300 rounded-xl px-3.5 py-2.5 text-xs font-semibold focus:outline-none focus:border-rtgreen-700">
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-rtgreen-900 mb-1">Alamat Rumah (Blok / No) *</label>
                                <input type="text" id="surat-rumah" required placeholder="Contoh: Blok H8 No. 01" class="w-full bg-rtcream-50 border border-rtcream-300 rounded-xl px-3.5 py-2.5 text-xs font-semibold focus:outline-none focus:border-rtgreen-700">
                            </div>
                        </div>

                        <div>
                            <label class="block text-xs font-bold text-rtgreen-900 mb-1">Jenis Surat Pengantar *</label>
                            <select id="surat-jenis" required class="w-full bg-rtcream-50 border border-rtcream-300 rounded-xl px-3.5 py-2.5 text-xs font-semibold focus:outline-none focus:border-rtgreen-700">
                                <option value="Surat Pengantar KTP / KK">Surat Pengantar Pembuatan KTP / KK</option>
                                <option value="Surat Keterangan Domisili">Surat Keterangan Domisili Tempat Tinggal</option>
                                <option value="Surat Pengantar SKCK">Surat Pengantar SKCK Kepolisian</option>
                                <option value="Surat Keterangan Belum Menikah">Surat Keterangan Belum Menikah / Nikah</option>
                                <option value="Lainnya">Pengantar / Keterangan Lainnya</option>
                            </select>
                        </div>

                        <div>
                            <label class="block text-xs font-bold text-rtgreen-900 mb-1">Keterangan Tambahan / Keperluan Detail *</label>
                            <textarea id="surat-ket" rows="3" required placeholder="Jelaskan keperluan pembuatan surat secara singkat..." class="w-full bg-rtcream-50 border border-rtcream-300 rounded-xl px-3.5 py-2.5 text-xs font-semibold focus:outline-none focus:border-rtgreen-700"></textarea>
                        </div>

                        <button type="submit" class="w-full bg-rtgreen-800 hover:bg-rtgreen-900 text-white font-extrabold py-3 rounded-xl text-xs shadow transition flex items-center justify-center gap-2 cursor-pointer">
                            <i class="fa-solid fa-paper-plane"></i>
                            <span>Kirim Pengajuan Surat Pengantar</span>
                        </button>
                    </form>
                </div>
            </div>
        </section>

        <!-- SEKSI 9: PENDATAAN WARGA -->
        <section id="pendataan" class="py-16 bg-white border-b border-rtcream-200">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-10">
                <div class="text-center max-w-2xl mx-auto space-y-2">
                    <span class="bg-rtcream-200 text-rtgreen-900 font-extrabold text-xs px-3.5 py-1 rounded-full uppercase tracking-wider">SENSUS KEPENDUDUKAN</span>
                    <h2 class="text-2xl sm:text-3xl font-black text-rtgreen-950">Pendataan Warga Baru / Keluarga</h2>
                    <p class="text-slate-600 text-xs sm:text-sm">Lengkapi data kependudukan keluarga Anda untuk pembaruan basis data kependudukan RT 05 RW 013.</p>
                </div>

                <div class="max-w-4xl mx-auto bg-rtcream-50 rounded-3xl p-6 sm:p-8 border border-rtcream-300 shadow-md">
                    <form onsubmit="handleFormPendataan(event)" class="space-y-6">
                        <div class="border-b border-rtcream-200 pb-3">
                            <h3 class="font-extrabold text-rtgreen-900 text-sm flex items-center gap-2">
                                <i class="fa-solid fa-user-gear text-rtgold-500"></i> Data Kepala Keluarga
                            </h3>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label class="block text-xs font-bold text-rtgreen-900 mb-1">Nama Kepala Keluarga *</label>
                                <input type="text" id="pendataan-nama" required placeholder="Nama lengkap Kepala Keluarga" class="w-full bg-white border border-rtcream-300 rounded-xl px-3.5 py-2.5 text-xs font-semibold focus:outline-none focus:border-rtgreen-700">
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-rtgreen-900 mb-1">NIK Kepala Keluarga *</label>
                                <input type="text" id="pendataan-nik" required placeholder="16 Digit NIK KK" class="w-full bg-white border border-rtcream-300 rounded-xl px-3.5 py-2.5 text-xs font-semibold focus:outline-none focus:border-rtgreen-700">
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                            <div>
                                <label class="block text-xs font-bold text-rtgreen-900 mb-1">Nomor Kartu Keluarga (KK) *</label>
                                <input type="text" id="pendataan-kk" required placeholder="16 Digit Nomor KK" class="w-full bg-white border border-rtcream-300 rounded-xl px-3.5 py-2.5 text-xs font-semibold focus:outline-none focus:border-rtgreen-700">
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-rtgreen-900 mb-1">No. HP / WhatsApp *</label>
                                <input type="tel" id="pendataan-hp" required placeholder="08123456789" class="w-full bg-white border border-rtcream-300 rounded-xl px-3.5 py-2.5 text-xs font-semibold focus:outline-none focus:border-rtgreen-700">
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-rtgreen-900 mb-1">Alamat Rumah (Blok/No) *</label>
                                <input type="text" id="pendataan-rumah" required placeholder="Contoh: Blok H8 No. 01" class="w-full bg-white border border-rtcream-300 rounded-xl px-3.5 py-2.5 text-xs font-semibold focus:outline-none focus:border-rtgreen-700">
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                            <div>
                                <label class="block text-xs font-bold text-rtgreen-900 mb-1">Status Keberadaan *</label>
                                <select id="pendataan-status" required class="w-full bg-white border border-rtcream-300 rounded-xl px-3.5 py-2.5 text-xs font-semibold focus:outline-none focus:border-rtgreen-700">
                                    <option value="Tetap">Warga Tetap</option>
                                    <option value="Kontrak">Warga Kontrak / Sewa</option>
                                </select>
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-rtgreen-900 mb-1">Jenis Kelamin KK *</label>
                                <select id="pendataan-gender" required class="w-full bg-white border border-rtcream-300 rounded-xl px-3.5 py-2.5 text-xs font-semibold focus:outline-none focus:border-rtgreen-700">
                                    <option value="Laki-Laki">Laki-Laki</option>
                                    <option value="Perempuan">Perempuan</option>
                                </select>
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-rtgreen-900 mb-1">Pekerjaan Utama</label>
                                <input type="text" id="pendataan-pekerjaan" placeholder="Contoh: Karyawan Swasta" class="w-full bg-white border border-rtcream-300 rounded-xl px-3.5 py-2.5 text-xs font-semibold focus:outline-none focus:border-rtgreen-700">
                            </div>
                        </div>

                        <div class="border-t border-rtcream-200 pt-4 space-y-3">
                            <div class="flex items-center justify-between">
                                <h3 class="font-extrabold text-rtgreen-900 text-xs uppercase"><i class="fa-solid fa-users text-rtgreen-700 mr-1"></i> Rincian Anggota Keluarga Dalam Rumah</h3>
                                <button type="button" onclick="addFamilyMemberRow()" class="bg-rtgold-500 hover:bg-rtgold-600 text-rtgreen-950 font-extrabold px-3 py-1 rounded-lg text-xs flex items-center gap-1 transition cursor-pointer">
                                    <i class="fa-solid fa-plus"></i> Tambah Anggota
                                </button>
                            </div>
                            <div id="family-members-container" class="space-y-2"></div>
                        </div>

                        <button type="submit" class="w-full bg-rtgreen-800 hover:bg-rtgreen-900 text-white font-extrabold py-3 rounded-xl text-xs shadow transition flex items-center justify-center gap-2 cursor-pointer">
                            <i class="fa-solid fa-floppy-disk"></i>
                            <span>Simpan Pendataan Kependudukan</span>
                        </button>
                    </form>
                </div>
            </div>
        </section>

        <!-- SEKSI 10: LAPOR RT -->
        <section id="lapor" class="py-16 bg-rtcream-50 border-b border-rtcream-200">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-10">
                <div class="text-center max-w-2xl mx-auto space-y-2">
                    <span class="bg-rose-100 text-rose-800 font-extrabold text-xs px-3.5 py-1 rounded-full uppercase tracking-wider">LAYANAN ADUAN</span>
                    <h2 class="text-2xl sm:text-3xl font-black text-rtgreen-950">Lapor RT & Pengaduan Warga</h2>
                    <p class="text-slate-600 text-xs sm:text-sm">Sampaikan laporan keamanan, fasilitas umum rusak, atau keluhan lingkungan secara langsung kepada Pengurus RT.</p>
                </div>

                <div class="max-w-3xl mx-auto bg-white rounded-3xl p-6 sm:p-8 border border-rtcream-300 shadow-md">
                    <form onsubmit="handleFormLapor(event)" class="space-y-4">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label class="block text-xs font-bold text-rtgreen-900 mb-1">Nama Pelapor *</label>
                                <input type="text" id="lapor-nama" required placeholder="Nama lengkap Anda" class="w-full bg-rtcream-50 border border-rtcream-300 rounded-xl px-3.5 py-2.5 text-xs font-semibold focus:outline-none focus:border-rtgreen-700">
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-rtgreen-900 mb-1">Alamat Rumah (Blok / No) *</label>
                                <input type="text" id="lapor-rumah" required placeholder="Contoh: Blok H8 No. 01" class="w-full bg-rtcream-50 border border-rtcream-300 rounded-xl px-3.5 py-2.5 text-xs font-semibold focus:outline-none focus:border-rtgreen-700">
                            </div>
                        </div>

                        <div>
                            <label class="block text-xs font-bold text-rtgreen-900 mb-1">Kategori Laporan *</label>
                            <select id="lapor-kategori" required class="w-full bg-rtcream-50 border border-rtcream-300 rounded-xl px-3.5 py-2.5 text-xs font-semibold focus:outline-none focus:border-rtgreen-700">
                                <option value="Keamanan & Ketertiban">Keamanan & Gangguan Ketertiban</option>
                                <option value="Kebersihan & Sampah">Kebersihan, Sampah & Saluran Air</option>
                                <option value="Fasilitas Umum & PJU">Fasilitas Umum, Penerangan Jalan / PJU</option>
                                <option value="Sosial & Keheningan">Gangguan Kebisingan / Sosial</option>
                                <option value="Lainnya">Pengaduan Lainnya</option>
                            </select>
                        </div>

                        <div>
                            <label class="block text-xs font-bold text-rtgreen-900 mb-1">Pesan Laporan / Aduan Detail *</label>
                            <textarea id="lapor-pesan" rows="4" required placeholder="Jelaskan detail laporan atau keluhan lingkungan secara jelas..." class="w-full bg-rtcream-50 border border-rtcream-300 rounded-xl px-3.5 py-2.5 text-xs font-semibold focus:outline-none focus:border-rtgreen-700"></textarea>
                        </div>

                        <button type="submit" class="w-full bg-rose-700 hover:bg-rose-800 text-white font-extrabold py-3 rounded-xl text-xs shadow transition flex items-center justify-center gap-2 cursor-pointer">
                            <i class="fa-solid fa-bullhorn"></i>
                            <span>Kirim Laporan Pengaduan</span>
                        </button>
                    </form>
                </div>
            </div>
        </section>
    </main>

    <!-- FOOTER RESMI -->
    <footer class="bg-rtgreen-950 text-rtcream-100 border-t border-rtgreen-800 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div class="space-y-3">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 bg-rtcream-100 rounded-xl flex items-center justify-center text-rtgreen-900 font-black">
                            <i class="fa-solid fa-city"></i>
                        </div>
                        <h3 class="font-black text-white text-lg">RT 05 / RW 013</h3>
                    </div>
                    <p class="text-xs text-slate-300 leading-relaxed">
                        Purigading Villa Besakih, Kelurahan Jatimelati, Kecamatan Pondok Melati, Kota Bekasi.
                    </p>
                </div>

                <div class="space-y-2">
                    <h4 class="font-bold text-rtgold-400 text-xs uppercase tracking-wider">Navigasi Halaman</h4>
                    <div class="grid grid-cols-2 gap-x-4 gap-y-1 text-xs text-slate-300">
                        <a href="#beranda" class="hover:text-white">1. Beranda</a>
                        <a href="#profil-rt" class="hover:text-white">2. Profil & Program</a>
                        <a href="#pengurus" class="hover:text-white">3. Susunan Pengurus</a>
                        <a href="#pengumuman" class="hover:text-white">4. Pengumuman</a>
                        <a href="#aktivitas" class="hover:text-white">5. Aktivitas</a>
                        <a href="#keuangan" class="hover:text-white">6. Keuangan RT</a>
                        <a href="#qris-iuran" class="hover:text-white text-rtgold-400 font-bold">7. Iuran Warga</a>
                        <a href="#layanan" class="hover:text-white">8. Layanan Surat</a>
                        <a href="#pendataan" class="hover:text-white">9. Pendataan Warga</a>
                        <a href="#lapor" class="hover:text-white">10. Lapor RT</a>
                    </div>
                </div>

                <div class="space-y-2 text-xs">
                    <h4 class="font-bold text-rtgold-400 text-xs uppercase tracking-wider">Kontak Pengurus RT 05</h4>
                    <p class="text-slate-300"><i class="fa-solid fa-user-tie mr-1 text-rtgold-400"></i> <strong>Ketua RT:</strong> Bpk. Hery Jauhari (081311530954)</p>
                    <p class="text-slate-300"><i class="fa-solid fa-pen-nib mr-1 text-rtgold-400"></i> <strong>Sekretaris:</strong> Bpk. Hari Fitriana (087868504849)</p>
                    <p class="text-slate-300"><i class="fa-solid fa-wallet mr-1 text-rtgold-400"></i> <strong>Bendahara:</strong> Bpk. Rusdi</p>
                </div>
            </div>

            <div class="border-t border-rtgreen-900 pt-6 text-center text-xs text-slate-400">
                <p>&copy; 2026 Portal Resmi RT 05 RW 013 Purigading Villa Besakih. Seluruh Hak Cipta Dilindungi.</p>
            </div>
        </div>
    </footer>

    <!-- MODAL: LOGIN ADMIN -->
    <div id="admin-login-modal" class="fixed inset-0 bg-black/60 backdrop-blur-sm z-50 hidden flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-sm w-full p-6 space-y-4 shadow-2xl border border-rtcream-300">
            <div class="flex items-center justify-between border-b border-rtcream-200 pb-3">
                <h3 class="font-black text-rtgreen-950 text-base flex items-center gap-2">
                    <i class="fa-solid fa-user-shield text-rtgold-500"></i> Login Pengurus RT
                </h3>
                <button type="button" onclick="closeAdminLoginModal()" class="text-slate-400 hover:text-slate-600"><i class="fa-solid fa-xmark text-lg"></i></button>
            </div>

            <form onsubmit="handleAdminLoginSubmit(event)" class="space-y-3">
                <div>
                    <label class="block text-xs font-bold text-rtgreen-900 mb-1">Password Pengurus *</label>
                    <div class="relative">
                        <input type="password" id="admin-login-pass" required placeholder="Masukkan password admin..." class="w-full bg-rtcream-50 border border-rtcream-300 rounded-xl pl-3.5 pr-10 py-2.5 text-xs font-semibold focus:outline-none focus:border-rtgreen-700">
                        <button type="button" onclick="toggleLoginPassVisibility()" class="absolute right-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-rtgreen-800" title="Tampilkan/Sembunyikan Password">
                            <i id="admin-login-pass-eye" class="fa-solid fa-eye-slash text-xs"></i>
                        </button>
                    </div>
                    <p class="text-[10px] text-slate-400 mt-1">Password default: <code class="bg-rtcream-200 px-1 py-0.5 rounded font-bold">admin123</code></p>
                </div>
                <button type="submit" class="w-full bg-rtgreen-800 hover:bg-rtgreen-900 text-white font-extrabold py-2.5 rounded-xl text-xs shadow transition cursor-pointer">
                    Masuk Mode Pengurus
                </button>
            </form>
        </div>
    </div>

    <!-- MODAL: PANEL PENGATURAN PENGURUS RT 05 -->
    <div id="admin-panel-modal" class="fixed inset-0 bg-black/70 backdrop-blur-sm z-50 hidden flex items-center justify-center p-2 sm:p-4">
        <div class="bg-white rounded-3xl max-w-5xl w-full max-h-[92vh] flex flex-col shadow-2xl border border-rtcream-300 overflow-hidden">
            <div class="bg-rtgreen-900 text-white p-4 sm:p-5 flex items-center justify-between shrink-0">
                <div class="flex items-center gap-3">
                    <div class="w-10 h-10 bg-rtgold-500 text-rtgreen-950 rounded-xl flex items-center justify-center font-black text-lg">
                        <i class="fa-solid fa-sliders"></i>
                    </div>
                    <div>
                        <h3 class="font-black text-white text-base">Panel Pengaturan Pengurus RT 05</h3>
                        <p class="text-xs text-rtgreen-200">Kelola Data Warga, Administrasi Digital, Keuangan, Profil & Content Media</p>
                    </div>
                </div>
                <button type="button" onclick="closeAdminPanelModal()" class="text-rtcream-100 hover:text-white p-1 rounded-lg">
                    <i class="fa-solid fa-xmark text-xl"></i>
                </button>
            </div>

            <div class="bg-rtcream-100 border-b border-rtcream-300 px-4 pt-2 flex items-center gap-1 overflow-x-auto text-xs font-bold shrink-0">
                <button type="button" onclick="switchAdminTab('warga')" id="tab-btn-warga" class="admin-tab-btn py-2.5 px-3.5 rounded-t-xl bg-white text-rtgreen-900 border-t-2 border-rtgreen-700">
                    <i class="fa-solid fa-users text-rtgold-500 mr-1"></i> Data Warga
                </button>
                <button type="button" onclick="switchAdminTab('administrasi')" id="tab-btn-administrasi" class="admin-tab-btn py-2.5 px-3.5 rounded-t-xl text-slate-600 hover:text-rtgreen-900">
                    <i class="fa-solid fa-folder-open text-amber-500 mr-1"></i> Rekap Administrasi Digital
                </button>
                <button type="button" onclick="switchAdminTab('iuran')" id="tab-btn-iuran" class="admin-tab-btn py-2.5 px-3.5 rounded-t-xl text-slate-600 hover:text-rtgreen-900">
                    <i class="fa-solid fa-receipt text-emerald-600 mr-1"></i> Rekap Transfer Iuran
                </button>
                <button type="button" onclick="switchAdminTab('kas')" id="tab-btn-kas" class="admin-tab-btn py-2.5 px-3.5 rounded-t-xl text-slate-600 hover:text-rtgreen-900">
                    <i class="fa-solid fa-money-bill-transfer text-blue-600 mr-1"></i> Input Keuangan Kas
                </button>
                <button type="button" onclick="switchAdminTab('content')" id="tab-btn-content" class="admin-tab-btn py-2.5 px-3.5 rounded-t-xl text-slate-600 hover:text-rtgreen-900">
                    <i class="fa-solid fa-photo-film text-purple-600 mr-1"></i> Kelola Konten, Profil & Media
                </button>
                <button type="button" onclick="switchAdminTab('settings')" id="tab-btn-settings" class="admin-tab-btn py-2.5 px-3.5 rounded-t-xl text-slate-600 hover:text-rtgreen-900">
                    <i class="fa-solid fa-gear text-slate-600 mr-1"></i> Password & Rekening
                </button>
            </div>

            <div class="p-4 sm:p-6 overflow-y-auto space-y-6 flex-grow">
                <!-- TAB 1: DATA WARGA -->
                <div id="admin-tab-content-warga" class="admin-tab-panel space-y-4">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                        <div class="flex items-center gap-2 flex-grow max-w-md">
                            <input type="text" id="admin-search-warga" oninput="renderDataWargaAdmin()" placeholder="Cari nama, NIK, atau rumah..." class="w-full bg-rtcream-50 border border-rtcream-300 rounded-xl px-3.5 py-2 text-xs font-semibold focus:outline-none">
                        </div>
                        <button type="button" onclick="printDataWargaPDF(event)" class="bg-rtgreen-800 hover:bg-rtgreen-900 text-white font-extrabold px-4 py-2 rounded-xl text-xs flex items-center justify-center gap-2 shadow">
                            <i class="fa-solid fa-print"></i> Cetak PDF Data Warga
                        </button>
                    </div>

                    <div class="overflow-x-auto rounded-2xl border border-rtcream-300">
                        <table class="w-full text-left text-xs">
                            <thead class="bg-rtcream-200 text-rtgreen-950 font-black uppercase text-[10px]">
                                <tr>
                                    <th class="p-3">No</th>
                                    <th class="p-3">Kepala Keluarga</th>
                                    <th class="p-3">
                                        <div class="flex items-center justify-between gap-2">
                                            <span>NIK / KK</span>
                                            <button type="button" onclick="toggleAdminNikVisibility()" title="Tampilkan / Sembunyikan NIK & KK" class="text-rtgreen-900 hover:text-rtgold-600 p-0.5">
                                                <i id="admin-nik-eye-icon" class="fa-solid fa-eye-slash text-xs"></i>
                                            </button>
                                        </div>
                                    </th>
                                    <th class="p-3">Alamat Rumah</th>
                                    <th class="p-3">Status</th>
                                    <th class="p-3">Anggota Keluarga</th>
                                    <th class="p-3 text-center">Aksi (Edit / Hapus)</th>
                                </tr>
                            </thead>
                            <tbody id="admin-warga-tbody" class="divide-y divide-rtcream-200 bg-white font-medium"></tbody>
                        </table>
                    </div>
                </div>

                <!-- TAB 2: REKAP ADMINISTRASI DIGITAL -->
                <div id="admin-tab-content-administrasi" class="admin-tab-panel space-y-6 hidden">
                    <div class="space-y-3">
                        <h4 class="font-extrabold text-rtgreen-950 text-sm flex items-center gap-2 border-b border-rtcream-200 pb-2">
                            <i class="fa-solid fa-file-invoice text-rtgold-500"></i> Rekap Pengajuan Surat Pengantar Online
                        </h4>
                        <div class="overflow-x-auto rounded-2xl border border-rtcream-300">
                            <table class="w-full text-left text-xs">
                                <thead class="bg-rtcream-200 text-rtgreen-950 font-black uppercase text-[10px]">
                                    <tr>
                                        <th class="p-3">Waktu</th>
                                        <th class="p-3">Pemohon</th>
                                        <th class="p-3">Alamat</th>
                                        <th class="p-3">Jenis Surat</th>
                                        <th class="p-3">Keterangan</th>
                                        <th class="p-3 text-center">Notifikasi WA</th>
                                    </tr>
                                </thead>
                                <tbody id="admin-surat-tbody" class="divide-y divide-rtcream-200 bg-white font-medium"></tbody>
                            </table>
                        </div>
                    </div>

                    <div class="space-y-3">
                        <h4 class="font-extrabold text-rtgreen-950 text-sm flex items-center gap-2 border-b border-rtcream-200 pb-2">
                            <i class="fa-solid fa-bullhorn text-rose-600"></i> Rekap Lapor RT / Pengaduan Warga
                        </h4>
                        <div class="overflow-x-auto rounded-2xl border border-rtcream-300">
                            <table class="w-full text-left text-xs">
                                <thead class="bg-rtcream-200 text-rtgreen-950 font-black uppercase text-[10px]">
                                    <tr>
                                        <th class="p-3">Pelapor</th>
                                        <th class="p-3">Alamat</th>
                                        <th class="p-3">Kategori</th>
                                        <th class="p-3">Isi Laporan</th>
                                        <th class="p-3 text-center">Teruskan Notifikasi</th>
                                    </tr>
                                </thead>
                                <tbody id="admin-lapor-tbody" class="divide-y divide-rtcream-200 bg-white font-medium"></tbody>
                            </table>
                        </div>
                    </div>
                </div>

                <!-- TAB 3: REKAP TRANSFER IURAN -->
                <div id="admin-tab-content-iuran" class="admin-tab-panel space-y-4 hidden">
                    <div class="flex items-center justify-between border-b border-rtcream-200 pb-2">
                        <h4 class="font-extrabold text-rtgreen-950 text-sm">Bukti Lapor Transfer Iuran Warga</h4>
                        <span class="text-xs text-slate-500 font-medium">Verifikasi oleh Bendahara Kas RT 05</span>
                    </div>

                    <div class="overflow-x-auto rounded-2xl border border-rtcream-300">
                        <table class="w-full text-left text-xs">
                            <thead class="bg-rtcream-200 text-rtgreen-950 font-black uppercase text-[10px]">
                                <tr>
                                    <th class="p-3">Nama Pengirim</th>
                                    <th class="p-3">Alamat Rumah</th>
                                    <th class="p-3">Bulan Iuran</th>
                                    <th class="p-3">Nominal</th>
                                    <th class="p-3">Status Verifikasi</th>
                                    <th class="p-3 text-center">Aksi Verifikasi</th>
                                </tr>
                            </thead>
                            <tbody id="admin-iuran-tbody" class="divide-y divide-rtcream-200 bg-white font-medium"></tbody>
                        </table>
                    </div>
                </div>

                <!-- TAB 4: INPUT KEUANGAN KAS -->
                <div id="admin-tab-content-kas" class="admin-tab-panel space-y-6 hidden">
                    <form onsubmit="handleAdminAddTransaksi(event)" class="bg-rtcream-50 p-4 rounded-2xl border border-rtcream-300 space-y-4">
                        <h4 class="font-extrabold text-rtgreen-950 text-xs uppercase"><i class="fa-solid fa-plus-circle mr-1 text-rtgreen-700"></i> Input Transaksi Kas Baru</h4>
                        <div class="grid grid-cols-1 sm:grid-cols-4 gap-3">
                            <div>
                                <label class="block text-[11px] font-bold text-rtgreen-900 mb-1">Tanggal *</label>
                                <input type="date" id="trx-tgl" required class="w-full bg-white border border-rtcream-300 rounded-xl px-3 py-2 text-xs font-semibold">
                            </div>
                            <div>
                                <label class="block text-[11px] font-bold text-rtgreen-900 mb-1">Jenis *</label>
                                <select id="trx-jenis" required class="w-full bg-white border border-rtcream-300 rounded-xl px-3 py-2 text-xs font-semibold">
                                    <option value="pemasukan">Pemasukan (+)</option>
                                    <option value="pengeluaran">Pengeluaran (-)</option>
                                </select>
                            </div>
                            <div>
                                <label class="block text-[11px] font-bold text-rtgreen-900 mb-1">Nominal (Rp) *</label>
                                <input type="number" id="trx-nominal" required placeholder="50000" class="w-full bg-white border border-rtcream-300 rounded-xl px-3 py-2 text-xs font-semibold">
                            </div>
                            <div>
                                <label class="block text-[11px] font-bold text-rtgreen-900 mb-1">Uraian / Keterangan *</label>
                                <input type="text" id="trx-uraian" required placeholder="Keterangan transaksi..." class="w-full bg-white border border-rtcream-300 rounded-xl px-3 py-2 text-xs font-semibold">
                            </div>
                        </div>
                        <button type="submit" class="bg-rtgreen-800 hover:bg-rtgreen-900 text-white font-extrabold px-5 py-2 rounded-xl text-xs shadow transition cursor-pointer">
                            Simpan Transaksi Kas
                        </button>
                    </form>

                    <div class="flex items-center justify-between">
                        <h4 class="font-extrabold text-rtgreen-950 text-sm">Riwayat Transaksi Kas Keuangan</h4>
                        <button type="button" onclick="printLaporanKeuanganPDF(event)" class="bg-rtgreen-800 hover:bg-rtgreen-900 text-white font-bold px-3.5 py-1.5 rounded-xl text-xs flex items-center gap-1.5 shadow">
                            <i class="fa-solid fa-print"></i> Cetak PDF Keuangan
                        </button>
                    </div>

                    <div class="overflow-x-auto rounded-2xl border border-rtcream-300">
                        <table class="w-full text-left text-xs">
                            <thead class="bg-rtcream-200 text-rtgreen-950 font-black uppercase text-[10px]">
                                <tr>
                                    <th class="p-3">Tanggal</th>
                                    <th class="p-3">Uraian Transaksi</th>
                                    <th class="p-3">Jenis</th>
                                    <th class="p-3 text-right">Nominal (Rp)</th>
                                    <th class="p-3 text-center">Aksi (Edit / Hapus)</th>
                                </tr>
                            </thead>
                            <tbody id="admin-trx-tbody" class="divide-y divide-rtcream-200 bg-white font-medium"></tbody>
                        </table>
                    </div>
                </div>

                <!-- TAB 5: KELOLA KONTEN, PROFIL & MEDIA -->
                <div id="admin-tab-content-content" class="admin-tab-panel space-y-6 hidden">
                    <div class="bg-rtcream-50 p-5 rounded-2xl border border-rtcream-300 space-y-4">
                        <div class="flex items-center justify-between border-b border-rtcream-200 pb-2">
                            <h4 class="font-extrabold text-rtgreen-950 text-xs uppercase"><i class="fa-solid fa-pen-to-square text-rtgold-500 mr-1"></i> Kelola Profil, Visi, Misi & Motto RT 05</h4>
                            <button type="button" onclick="resetProfileVisiDefaults()" class="text-rose-600 hover:text-rose-800 font-bold text-xs"><i class="fa-solid fa-rotate-left mr-1"></i> Reset ke Bawaan</button>
                        </div>

                        <div>
                            <div class="flex items-center justify-between mb-1">
                                <label class="block text-xs font-bold text-rtgreen-900">Deskripsi Singkat Profil RT 05</label>
                                <button type="button" onclick="clearProfileText()" class="text-[10px] text-rose-600 font-bold hover:underline">Kosongkan Deskripsi</button>
                            </div>
                            <textarea id="edit-profile-desc" rows="2" class="w-full bg-white border border-rtcream-300 rounded-xl p-3 text-xs font-semibold focus:outline-none"></textarea>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <div class="flex items-center justify-between mb-1">
                                    <label class="block text-xs font-bold text-rtgreen-900">Teks Visi Pengurus (2026 – 2031)</label>
                                    <button type="button" onclick="clearVisiText()" class="text-[10px] text-rose-600 font-bold hover:underline">Kosongkan Visi</button>
                                </div>
                                <input type="text" id="edit-visi-text" class="w-full bg-white border border-rtcream-300 rounded-xl px-3.5 py-2 text-xs font-semibold focus:outline-none">
                            </div>
                            <div>
                                <div class="flex items-center justify-between mb-1">
                                    <label class="block text-xs font-bold text-rtgreen-900">Motto / Slogan RT 05 *</label>
                                    <button type="button" onclick="clearMottoText()" class="text-[10px] text-rose-600 font-bold hover:underline">Kosongkan Motto</button>
                                </div>
                                <input type="text" id="edit-motto-text" class="w-full bg-white border border-rtcream-300 rounded-xl px-3.5 py-2 text-xs font-semibold focus:outline-none">
                            </div>
                        </div>

                        <div class="space-y-2 pt-2 border-t border-rtcream-200">
                            <div class="flex items-center justify-between">
                                <label class="block text-xs font-bold text-rtgreen-900">Daftar Poin Misi Pengurus (CRUD)</label>
                                <button type="button" onclick="openMisiModal()" class="bg-rtgold-500 hover:bg-rtgold-600 text-rtgreen-950 font-bold px-3 py-1 rounded-lg text-xs shadow flex items-center gap-1">
                                    <i class="fa-solid fa-plus"></i> Tambah Misi
                                </button>
                            </div>
                            <div id="admin-misi-crud-list" class="space-y-2 text-xs font-semibold"></div>
                        </div>

                        <div class="space-y-2 pt-2 border-t border-rtcream-200">
                            <label class="block text-xs font-bold text-rtgreen-900">Upload Banner / Gambar Ilustrasi Profil & Motto RT</label>
                            <p class="text-[10px] text-slate-500 italic">Ukuran yang direkomendasikan: <strong>1200 x 400 piksel (Rasio 3:1, Format JPG/PNG, Max 2MB)</strong></p>
                            <div class="flex items-center gap-3">
                                <input type="file" id="edit-motto-foto-file" onchange="previewMottoFoto(event)" accept="image/*" class="w-full bg-white border border-rtcream-300 rounded-xl px-3 py-1.5 text-xs">
                                <button type="button" onclick="deleteMottoFoto()" class="bg-rose-100 text-rose-800 hover:bg-rose-200 font-bold px-3 py-2 rounded-xl text-xs shrink-0">Hapus Foto</button>
                            </div>
                        </div>

                        <button type="button" onclick="saveProfileVisiMgr()" class="bg-rtgreen-800 hover:bg-rtgreen-900 text-white font-extrabold px-5 py-2.5 rounded-xl text-xs shadow transition cursor-pointer">
                            Simpan Seluruh Perubahan Profil, Visi & Motto
                        </button>
                    </div>

                    <div class="bg-rtcream-50 p-4 rounded-2xl border border-rtcream-300 space-y-3">
                        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                            <div>
                                <h4 class="font-extrabold text-rtgreen-950 text-xs uppercase"><i class="fa-solid fa-users-gear text-rtgold-500 mr-1"></i> Kelola Susunan Pengurus RT 05 (Inti & Seksi Operasional)</h4>
                                <p class="text-[10px] text-slate-500 italic mt-0.5">Dimensi Foto Direkomendasikan: <strong>300 x 300 piksel (Rasio 1:1 Persegi, Max 2MB)</strong></p>
                            </div>
                            <button type="button" onclick="openPengurusModal()" class="bg-rtgold-500 hover:bg-rtgold-600 text-rtgreen-950 font-bold px-3 py-1.5 rounded-lg text-xs shadow flex items-center gap-1 self-start sm:self-auto cursor-pointer">
                                <i class="fa-solid fa-user-plus"></i> Tambah Pengurus
                            </button>
                        </div>
                        <div id="admin-pengurus-crud-list" class="space-y-2 text-xs"></div>
                        <div class="pt-2 border-t border-rtcream-200">
                            <button type="button" onclick="savePengurusDataCloud()" class="w-full sm:w-auto bg-rtgreen-800 hover:bg-rtgreen-900 text-white font-extrabold px-5 py-2.5 rounded-xl text-xs shadow transition flex items-center justify-center gap-2 cursor-pointer">
                                <i class="fa-solid fa-floppy-disk"></i>
                                <span>Simpan Seluruh Data Susunan Pengurus</span>
                            </button>
                        </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div class="bg-rtcream-50 p-4 rounded-2xl border border-rtcream-300 space-y-3 flex flex-col justify-between">
                            <div class="space-y-3">
                                <div class="flex items-center justify-between">
                                    <h4 class="font-extrabold text-rtgreen-950 text-xs uppercase"><i class="fa-solid fa-map-location-dot text-rtgold-500 mr-1"></i> Kelola Roadmap Kepengurusan</h4>
                                    <button type="button" onclick="openRoadmapModal()" class="bg-rtgold-500 hover:bg-rtgold-600 text-rtgreen-950 font-bold px-2.5 py-1 rounded-lg text-xs shadow flex items-center gap-1 cursor-pointer">
                                        <i class="fa-solid fa-plus"></i> Tambah
                                    </button>
                                </div>
                                <div id="admin-roadmap-crud-list" class="space-y-2 text-xs"></div>
                            </div>
                            <div class="pt-2 border-t border-rtcream-200">
                                <button type="button" onclick="saveRoadmapDataCloud()" class="w-full bg-rtgreen-800 hover:bg-rtgreen-900 text-white font-extrabold px-4 py-2 rounded-xl text-xs shadow transition flex items-center justify-center gap-2 cursor-pointer">
                                    <i class="fa-solid fa-floppy-disk"></i>
                                    <span>Simpan Roadmap Kepengurusan</span>
                                </button>
                            </div>
                        </div>

                        <div class="bg-rtcream-50 p-4 rounded-2xl border border-rtcream-300 space-y-3 flex flex-col justify-between">
                            <div class="space-y-3">
                                <div class="flex items-center justify-between">
                                    <h4 class="font-extrabold text-rtgreen-950 text-xs uppercase"><i class="fa-solid fa-list-check text-rtgold-500 mr-1"></i> Kelola Program Kerja Unggulan</h4>
                                    <button type="button" onclick="openProgramModal()" class="bg-rtgold-500 hover:bg-rtgold-600 text-rtgreen-950 font-bold px-2.5 py-1 rounded-lg text-xs shadow flex items-center gap-1 cursor-pointer">
                                        <i class="fa-solid fa-plus"></i> Tambah
                                    </button>
                                </div>
                                <div id="admin-program-crud-list" class="space-y-2 text-xs"></div>
                            </div>
                            <div class="pt-2 border-t border-rtcream-200">
                                <button type="button" onclick="saveProgramDataCloud()" class="w-full bg-rtgreen-800 hover:bg-rtgreen-900 text-white font-extrabold px-4 py-2 rounded-xl text-xs shadow transition flex items-center justify-center gap-2 cursor-pointer">
                                    <i class="fa-solid fa-floppy-disk"></i>
                                    <span>Simpan Program Kerja</span>
                                </button>
                            </div>
                        </div>
                    </div>

                    <div class="bg-rtcream-50 p-4 rounded-2xl border border-rtcream-300 space-y-3">
                        <div class="flex items-center justify-between">
                            <h4 class="font-extrabold text-rtgreen-950 text-xs uppercase"><i class="fa-solid fa-bullhorn text-rtgold-500 mr-1"></i> Kelola Pengumuman & Pemberitahuan Warga</h4>
                            <button type="button" onclick="openPengumumanModal()" class="bg-rtgold-500 hover:bg-rtgold-600 text-rtgreen-950 font-bold px-3 py-1 rounded-lg text-xs shadow flex items-center gap-1 cursor-pointer">
                                <i class="fa-solid fa-plus"></i> Buat Pengumuman
                            </button>
                        </div>
                        <div id="admin-pengumuman-crud-list" class="space-y-2 text-xs"></div>
                    </div>
                </div>

                <!-- TAB 6: PASSWORD & CONFIG REKENING & BESARAN IURAN -->
                <div id="admin-tab-content-settings" class="admin-tab-panel space-y-6 hidden">
                    <form onsubmit="handleSaveSettings(event)" class="bg-rtcream-50 p-5 rounded-2xl border border-rtcream-300 space-y-4">
                        <h4 class="font-extrabold text-rtgreen-950 text-xs uppercase"><i class="fa-solid fa-building-columns mr-1 text-rtgold-500"></i> Pengaturan Bank, QRIS, Besaran Iuran & Password Admin</h4>
                        
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                            <div>
                                <label class="block text-xs font-bold text-rtgreen-900 mb-1">Nama Bank / QRIS</label>
                                <input type="text" id="set-bank-name" class="w-full bg-white border border-rtcream-300 rounded-xl px-3.5 py-2 text-xs font-semibold">
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-rtgreen-900 mb-1">Nomor Rekening Kas RT</label>
                                <input type="text" id="set-bank-no" class="w-full bg-white border border-rtcream-300 rounded-xl px-3.5 py-2 text-xs font-semibold">
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-rtgreen-900 mb-1">Besaran Iuran Bulanan (Rp) *</label>
                                <input type="number" id="set-nominal-iuran" placeholder="100000" class="w-full bg-white border border-rtcream-300 rounded-xl px-3.5 py-2 text-xs font-semibold">
                                <p class="text-[10px] text-slate-500 italic mt-0.5">Ditetapkan oleh Bendahara / Musyawarah</p>
                            </div>
                        </div>

                        <div>
                            <label class="block text-xs font-bold text-rtgreen-900 mb-1">Atas Nama Rekening</label>
                            <input type="text" id="set-bank-an" class="w-full bg-white border border-rtcream-300 rounded-xl px-3.5 py-2 text-xs font-semibold">
                        </div>

                        <div>
                            <label class="block text-xs font-bold text-rtgreen-900 mb-1">Upload Gambar QR Code / QRIS Rekening Kas RT</label>
                            <input type="file" id="set-qris-file" onchange="previewSettingQris(event)" accept="image/*" class="w-full bg-white border border-rtcream-300 rounded-xl px-3 py-1.5 text-xs">
                        </div>

                        <div>
                            <label class="block text-xs font-bold text-rtgreen-900 mb-1">URL Endpoint Google Apps Script (Cloud Sync)</label>
                            <input type="url" id="set-gs-endpoint" placeholder="https://script.google.com/macros/s/.../exec" class="w-full bg-white border border-rtcream-300 rounded-xl px-3.5 py-2 text-xs font-semibold">
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2 border-t border-rtcream-200">
                            <div>
                                <label class="block text-xs font-bold text-rtgreen-900 mb-1">Password Baru Admin</label>
                                <div class="relative">
                                    <input type="password" id="set-pass-new" placeholder="Password baru..." class="w-full bg-white border border-rtcream-300 rounded-xl pl-3.5 pr-10 py-2 text-xs font-semibold">
                                    <button type="button" onclick="toggleSetPassNewVisibility()" class="absolute right-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-rtgreen-800" title="Tampilkan/Sembunyikan Password">
                                        <i id="set-pass-new-eye" class="fa-solid fa-eye-slash text-xs"></i>
                                    </button>
                                </div>
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-rtgreen-900 mb-1">Konfirmasi Password Baru</label>
                                <div class="relative">
                                    <input type="password" id="set-pass-confirm" placeholder="Ulangi password baru..." class="w-full bg-white border border-rtcream-300 rounded-xl pl-3.5 pr-10 py-2 text-xs font-semibold">
                                    <button type="button" onclick="toggleSetPassConfirmVisibility()" class="absolute right-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-rtgreen-800" title="Tampilkan/Sembunyikan Password">
                                        <i id="set-pass-confirm-eye" class="fa-solid fa-eye-slash text-xs"></i>
                                    </button>
                                </div>
                            </div>
                        </div>

                        <button type="submit" class="bg-rtgreen-800 hover:bg-rtgreen-900 text-white font-extrabold px-5 py-2.5 rounded-xl text-xs shadow transition cursor-pointer">
                            Simpan Seluruh Pengaturan Rekening, Endpoint & Password
                        </button>
                    </form>
                </div>
            </div>
        </div>
    </div>

    <!-- CONTAINER PRINT PDF ISOLATED WRAPPERS -->
    <div id="printable-pdf-container" class="hidden no-print"></div>
    <div id="printable-pdf-keuangan-container" class="hidden no-print"></div>

    <!-- JAVASCRIPT LOGIC -->
    <script>
        const DEFAULT_GS_ENDPOINT_URL = 'https://script.google.com/macros/s/AKfycby1w1inone2vXavCfaJGdTM4g4YYk7IQN2lknxkDqutORHi3C0QVJuo_5ACvXGcfKoY/exec';
        let GS_ENDPOINT_URL = localStorage.getItem('rt05_gs_endpoint') || DEFAULT_GS_ENDPOINT_URL;
        let ADMIN_PASSWORD = localStorage.getItem('rt05_admin_pass') || 'admin123';
        let isAdminLoggedIn = localStorage.getItem('rt05_is_admin') === 'true';

        let isNikCardVisible = false;
        let isAdminNikVisible = false;
        let currentActiveCardWarga = null;

        let globalDatabase = {
            transaksi: [
                { id: 1, tgl: '2026-01-20', uraian: 'Iuran Warga Bulan Januari (62 KK)', jenis: 'pemasukan', nominal: 3100000 },
                { id: 2, tgl: '2026-02-22', uraian: 'Iuran Warga Bulan Februari (65 KK)', jenis: 'pemasukan', nominal: 3250000 },
                { id: 3, tgl: '2026-03-20', uraian: 'Iuran Warga Bulan Maret (66 KK)', jenis: 'pemasukan', nominal: 3300000 },
                { id: 4, tgl: '2026-04-21', uraian: 'Iuran Warga Bulan April (63 KK)', jenis: 'pemasukan', nominal: 3150000 },
                { id: 5, tgl: '2026-05-25', uraian: 'Iuran Warga Bulan Mei (68 KK)', jenis: 'pemasukan', nominal: 3400000 },
                { id: 6, tgl: '2026-06-20', uraian: 'Iuran Warga Bulan Juni (64 KK)', jenis: 'pemasukan', nominal: 3200000 },
                { id: 7, tgl: '2026-07-28', uraian: 'Iuran Kas Warga Bulan Juli (68 KK)', jenis: 'pemasukan', nominal: 3400000 },
                { id: 8, tgl: '2026-07-25', uraian: 'Honorarium Kebersihan & Keamanan Bulanan', jenis: 'pengeluaran', nominal: 1500000 }
            ],
            warga: [
                {
                    id: 1, nama: "Hery Jauhari S.Sos.MM.", nik: "3275011203750001", kk: "3275011203750010",
                    hp: "081311530954", rumah: "Blok H 8 No. 01", status: "Tetap", gender: "Laki-Laki", pekerjaan: "Ketua RT / PNS",
                    anggota: [{ nama: "Istri Hery Jauhari", hubungan: "Istri", nik: "3275015203770002" }],
                    iuranHistory: { "Januari": "Lunas", "Februari": "Lunas", "Maret": "Lunas", "April": "Lunas", "Mei": "Lunas", "Juni": "Lunas", "Juli": "Lunas" }
                },
                {
                    id: 2, nama: "Hari Fitriana", nik: "3275011508800002", kk: "3275011508800020",
                    hp: "087868504849", rumah: "Blok H 8 No. 05", status: "Tetap", gender: "Laki-Laki", pekerjaan: "Sekretaris RT / Swasta",
                    anggota: [{ nama: "Istri Hari Fitriana", hubungan: "Istri", nik: "3275015508820004" }],
                    iuranHistory: { "Januari": "Lunas", "Februari": "Lunas", "Maret": "Lunas", "April": "Lunas", "Mei": "Lunas", "Juni": "Lunas" }
                }
            ],
            pengurus: [
                { id: 1, tipe: 'inti', seksi: 'Ketua', nama: 'Hery Jauhari S.Sos.MM.', jabatan: 'Ketua RT 05', alamat: 'Vila Besakih Bloh H 8 No 1', wa: '081311530954', img: 'https://placehold.co/200x200/14532d/ffffff?text=Hery+Jauhari' },
                { id: 2, tipe: 'inti', seksi: 'Sekretaris', nama: 'Hari Fitriana', jabatan: 'Sekretaris RT', alamat: 'Blok H 8 No 15', wa: '087868504849', img: 'https://placehold.co/200x200/15803d/ffffff?text=Hari+Fitriana' },
                { id: 3, tipe: 'inti', seksi: 'Bendahara', nama: 'Rusdi', jabatan: 'Bendahara RT', alamat: 'Blok H 8 No 25', wa: '081599887766', img: 'https://placehold.co/200x200/166534/ffffff?text=Rusdi' },
                { id: 4, tipe: 'seksi', seksi: 'Keamanan & Ketertiban', nama: 'Pudiarto', jabatan: 'Seksi Keamanan & Ketertiban / Perwakilan RW', alamat: '-', wa: '08123333333', img: '' },
                { id: 5, tipe: 'seksi', seksi: 'Kreativitas & Inovasi', nama: 'Ivan Dinata', jabatan: 'Seksi Kreativitas & Inovasi', alamat: '-', wa: '0812000009998', img: '' }
            ],
            pengumuman: [
                { id: 1, tag: 'Penting', tgl: '30 Jul 2026', judul: 'Lomba Futsal RW 013', isi: 'Bagi Warga yang berminat untuk mengikuti Futsal Bapak Bapak se RW 013 diharapkan dapat segera mendaftarakan kepada Bapak Fajar untuk dilist pesertanya.', agenda: 'SABtu 8 Agustus 2026' },
                { id: 2, tag: 'Penting', tgl: '30 Jul 2026', judul: 'Administrasi RT', isi: 'Terhitung tanggal 1 Agustus 2026, Bagi warga yang akan mengajukan permohonan surat ( Administrasi) sudah dapat diajukan dan ditanda tangani oleh Ketua RT 05.', agenda: 'Selamanya' }
            ],
            roadmap: [
                { id: 1, tahun: '2026', judul: 'Digitalisasi & Sensus', ket: 'Peluncuran portal web RT & transparansi kas' }
            ],
            program: [
                { id: 1, kat: 'Database & Keuangan', judul: 'Transparansi Kas Digital & Update Data Warga', ket: 'Pencatatan terbuka' }
            ],
            aktivitas: [
                { id: 1, judul: 'Jalan Sehat', kat: 'Olahraga', tgl: 'Baru Saja', img: 'https://placehold.co/600x400/14532d/ffffff?text=Jalan+Sehat' }
            ],
            settings: {
                profile: "RT 05 / RW 013 Purigading Villa Besakih bertekad membangun lingkungan perumahan yang aman, bersih, tertib, dan transparan.",
                visi: "Terwujudnya lingkungan RT 05 Purigading Villa Besakih yang Rukun, Aman, Sejahtera, dan Transparan.",
                motto: "Rukun Bersama, Maju Bersama, Transparan untuk Semua",
                misi: ["Meningkatkan sistem keamanan 24 jam.", "Transparansi kas keuangan berkala."],
                bankName: "BANK MANDIRI / QRIS RT 05", bankNo: "156-00-1234567-8", bankAn: "a.n Kas RT 05 Villa Besakih", nominalIuran: 100000,
                qrisImg: "https://api.qrserver.com/v1/create-qr-code/?size=300x300&data=00020101021226670016COM.MANDIRI.WWW01189360000800000156000215156001234567803030005204581253033605405500005802ID5922KAS%20RT%2005%20VILLA%20BESAKIH6006BEKASI6105174156304"
            }
        };

        function showToast(msg, type = 'success') {
            const container = document.getElementById('toast-container');
            if (!container) return;
            const toast = document.createElement('div');
            toast.className = `p-4 rounded-2xl text-xs font-extrabold text-white shadow-xl transition transform duration-300 flex items-center gap-2 ${type === 'success' ? 'bg-rtgreen-800 border border-rtgreen-600' : 'bg-rose-700 border border-rose-500'}`;
            toast.innerHTML = `<i class="fa-solid ${type === 'success' ? 'fa-circle-check text-rtgold-400' : 'fa-circle-exclamation'} text-base"></i> <span>${msg}</span>`;
            container.appendChild(toast);
            setTimeout(() => toast.remove(), 3500);
        }

        function toggleMobileMenu() {
            const menu = document.getElementById('mobile-menu');
            if (menu) menu.classList.toggle('hidden');
        }

        // FUNGSI AUTHENTIKASI UTAMA PENGURUS
        function handleAdminAuthClick() {
            if (isAdminLoggedIn) {
                openAdminPanelModal();
            } else {
                openAdminLoginModal();
            }
        }

        function openAdminLoginModal() {
            const m = document.getElementById('admin-login-modal');
            if (m) {
                m.classList.remove('hidden');
                const passInput = document.getElementById('admin-login-pass');
                if (passInput) {
                    passInput.value = '';
                    setTimeout(() => passInput.focus(), 100);
                }
            }
        }

        function closeAdminLoginModal() {
            const m = document.getElementById('admin-login-modal');
            if (m) m.classList.add('hidden');
        }

        function handleAdminLoginSubmit(e) {
            if (e) e.preventDefault();
            const passInput = document.getElementById('admin-login-pass');
            const pass = passInput ? passInput.value.trim() : '';

            if (pass === ADMIN_PASSWORD) {
                isAdminLoggedIn = true;
                localStorage.setItem('rt05_is_admin', 'true');
                closeAdminLoginModal();
                updateAdminUIState();
                openAdminPanelModal();
                showToast('Login Mode Pengurus Berhasil!');
            } else {
                showToast('Password Admin Salah!', 'error');
            }
        }

        function updateAdminUIState() {
            const btnText = document.getElementById('btn-admin-text');
            if (btnText) {
                btnText.innerText = isAdminLoggedIn ? 'Panel Pengurus' : 'Login Pengurus';
            }
        }

        function openAdminPanelModal() {
            const m = document.getElementById('admin-panel-modal');
            if (m) {
                m.classList.remove('hidden');
                renderDataWargaAdmin();
                renderAdministrasiDigitalAdmin();
                renderIuranAdmin();
                renderKasAdmin();
                renderContentManagerLists();
            }
        }

        function closeAdminPanelModal() {
            const m = document.getElementById('admin-panel-modal');
            if (m) m.classList.add('hidden');
        }

        function switchAdminTab(tabName) {
            document.querySelectorAll('.admin-tab-btn').forEach(btn => {
                btn.classList.remove('bg-white', 'text-rtgreen-900', 'border-t-2', 'border-rtgreen-700');
                btn.classList.add('text-slate-600');
            });
            document.querySelectorAll('.admin-tab-panel').forEach(panel => panel.classList.add('hidden'));

            const btn = document.getElementById(`tab-btn-${tabName}`);
            const panel = document.getElementById(`admin-tab-content-${tabName}`);
            if (btn && panel) {
                btn.classList.add('bg-white', 'text-rtgreen-900', 'border-t-2', 'border-rtgreen-700');
                btn.classList.remove('text-slate-600');
                panel.classList.remove('hidden');
            }
        }

        // BINDING SEMUA FUNGSI GLOBAL
        window.handleAdminAuthClick = handleAdminAuthClick;
        window.openAdminLoginModal = openAdminLoginModal;
        window.closeAdminLoginModal = closeAdminLoginModal;
        window.handleAdminLoginSubmit = handleAdminLoginSubmit;
        window.toggleLoginPassVisibility = toggleLoginPassVisibility;
        window.toggleSetPassNewVisibility = toggleSetPassNewVisibility;
        window.toggleSetPassConfirmVisibility = toggleSetPassConfirmVisibility;
        window.openAdminPanelModal = openAdminPanelModal;
        window.closeAdminPanelModal = closeAdminPanelModal;
        window.switchAdminTab = switchAdminTab;

        window.onload = function() {
            updateAdminUIState();
            if (typeof fetchCloudSettingsAndData === 'function') {
                fetchCloudSettingsAndData();
            }
        };
    </script>
</body>
</html>
