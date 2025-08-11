<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Proyek Vila Pulau Padar NTT Disorot - Tantangan Keseimbangan Habitat Komodo | NTT Travel News</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        .news-card {
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }
        .news-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
        }
        #hero-section {
            background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), url('https://placehold.co/1600x900') no-repeat center center;
            background-size: cover;
        }
    </style>
</head>
<body class="font-sans bg-gray-50">
    <!-- Header -->
    <header class="bg-white shadow-sm sticky top-0 z-50">
        <div class="container mx-auto px-4 py-3 flex justify-between items-center">
            <div class="flex items-center space-x-3">
                <img src="https://placehold.co/40x40" alt="Logo NTT Travel News dengan ikon pulau dan komodo" class="rounded-md">
                <h1 class="text-xl font-bold text-gray-800 hidden sm:block">NTT Travel News</h1>
            </div>
            
            <nav class="hidden md:flex space-x-6">
                <a href="#" class="text-blue-600 font-medium">Beranda</a>
                <a href="#" class="text-gray-600 hover:text-blue-600">Wisata</a>
                <a href="#" class="text-gray-600 hover:text-blue-600">Budaya</a>
                <a href="#" class="text-gray-600 hover:text-blue-600">Konservasi</a>
            </nav>
            
            <div class="flex items-center space-x-4">
                <button class="p-2 text-gray-600 hover:text-blue-600">
                    <i class="fas fa-search"></i>
                </button>
                <button class="md:hidden" id="mobileMenuBtn">
                    <i class="fas fa-bars text-xl"></i>
                </button>
            </div>
        </div>
    </header>

    <!-- Mobile Menu -->
    <div id="mobileMenu" class="hidden bg-white border-t shadow-md">
        <div class="container mx-auto px-4 py-2 flex flex-col space-y-3">
            <a href="#" class="py-2 text-blue-600 font-medium">Beranda</a>
            <a href="#" class="py-2 text-gray-600 hover:text-blue-600">Wisata</a>
            <a href="#" class="py-2 text-gray-600 hover:text-blue-600">Budaya</a>
            <a href="#" class="py-2 text-gray-600 hover:text-blue-600">Konservasi</a>
        </div>
    </div>

    <!-- Hero Section - Main News -->
    <section id="hero-section" class="text-white py-16 md:py-24">
        <div class="container mx-auto px-4">
            <div class="max-w-3xl">
                <span class="inline-block px-3 py-1 bg-yellow-500 text-white rounded-full text-sm font-semibold mb-4">Laporan Utama</span>
                <h1 class="text-3xl md:text-4xl font-bold leading-tight mb-4">Proyek Vila di Pulau Padar NTT Jadi Sorotan, Legislator Partai Perindo Ingatkan Keseimbangan Habitat Komodo</h1>
                <p class="text-lg md:text-xl mb-6">Pembangunan resort mewah di lokasi strategis Taman Nasional Komodo memicu kekhawatiran para aktivis lingkungan dan legislator.</p>
                <div class="flex items-center space-x-4">
                    <span class="text-sm">Oleh: Tim Okezone</span>
                    <span class="text-sm">07 Agustus 2025 | 18:35 WIB</span>
                </div>
            </div>
        </div>
    </section>

    <!-- News Content -->
    <section class="py-12 bg-white">
        <div class="container mx-auto px-4">
            <div class="flex flex-col lg:flex-row gap-12">
                <!-- Main Content -->
                <div class="lg:w-2/3">
                    <!-- Article Content -->
                    <article class="prose max-w-none">
                        <p class="lead">Pembangunan proyek vila mewah di Pulau Padar, Nusa Tenggara Timur (NTT) mendapat sorotan tajam dari berbagai kalangan setelah beredarnya dokumen izin pembangunan di kawasan Taman Nasional Komodo.</p>
                        
                        <h2>Legislator Suarakan Kekhawatiran</h2>
                        <p>Hasanudin, anggota Komisi IV DPR RI dari Partai Perindo, secara tegas menyatakan keprihatinannya terhadap dampak lingkungan dari proyek ini. "Kami tidak anti-pembangunan, tapi harus ada keseimbangan antara kepentingan ekonomi dan pelestarian habitat komodo," ujarnya dalam konferensi pers di Jakarta.</p>
                        
                        <img src="ntt05.webp" alt="Pulau Padar dengan pemandangan bukit dan pantai dari ketinggian" class="w-full rounded-lg my-6">
                        <p class="text-sm text-gray-500 text-center">Pulau Padar yang memiliki pemandangan spektakuler menjadi salah satu daya tarik utama Labuan Bajo (Foto: Dok. Kemenparekraf)</p>
                        
                        <h2>Detail Proyek Yang Kontroversial</h2>
                        <p>Berdasarkan dokumen perizinan yang berhasil diakses media:</p>
                        <ul>
                            <li>Pembangunan 50 unit vila mewah dengan fasilitas mewah</li>
                            <li>Pembangunan dermaga khusus untuk kapal pesiar</li>
                            <li>Restoran, pusat kebugaran, dan kolam renang infinity</li>
                            <li>Rencana pembukaan pada triwulan kedua 2026</li>
                        </ul>
                        
                        <div class="bg-blue-50 p-4 rounded-lg my-6 border-l-4 border-blue-500">
                            <h3 class="font-bold text-blue-800 mb-2">Tahukah Anda?</h3>
                            <p>Pulau Padar merupakan bagian dari Taman Nasional Komodo yang ditetapkan UNESCO sebagai Situs Warisan Dunia pada 1991. Pulau ini memiliki keanekaragaman hayati tinggi selain komodo, termasuk 7 jenis reptil dan 128 jenis burung.</p>
                        </div>
                        
                        <h2>Respon Pemerintah Daerah</h2>
                        <p>Pemerintah Provinsi NTT melalui Kepala Dinas Pariwisata, Maria Geong, menegaskan bahwa proyek ini telah melalui proses amdal yang ketat. "Kami sangat memperhatikan aspek konservasi dalam setiap pengembangan wisata di kawasan ini," tegas Maria dalam keterangan tertulis.</p>
                        
                        <img src="NTT.jpg" alt="Komodo di habitat alaminya dengan latar belakang pemandangan Pulau Padar" class="w-full rounded-lg my-6">
                        <p class="text-sm text-gray-500 text-center">Komodo (Varanus komodoensis) merupakan spesies endemik yang dilindungi (Foto: Dok. KLHK)</p>
                    </article>
                    
                    <!-- Reporter Info -->
                    <div class="mt-8 pt-6 border-t border-gray-200">
                        <div class="flex items-center space-x-4">
                            <img src="ntt 02.jpeg" alt="Foto wartawan Tim Okezone" class="rounded-full">
                            <div>
                                <h3 class="font-semibold">Tim Okezone</h3>
                                <p class="text-sm text-gray-600">Reporter khusus lingkungan dan pariwisata</p>
                            </div>
                        </div>
                    </div>
                    
                    <!-- Tags -->
                    <div class="mt-6">
                        <div class="flex flex-wrap gap-2">
                            <a href="#" class="px-3 py-1 bg-gray-100 text-gray-800 rounded-full text-sm hover:bg-gray-200">Pulau Padar</a>
                            <a href="#" class="px-3 py-1 bg-gray-100 text-gray-800 rounded-full text-sm hover:bg-gray-200">Taman Nasional Komodo</a>
                            <a href="#" class="px-3 py-1 bg-gray-100 text-gray-800 rounded-full text-sm hover:bg-gray-200">Pariwisata NTT</a>
                            <a href="#" class="px-3 py-1 bg-gray-100 text-gray-800 rounded-full text-sm hover:bg-gray-200">Konservasi Komodo</a>
                        </div>
                    </div>
                    
                    <!-- Social Share -->
                    <div class="mt-6 flex space-x-4">
                        <span class="font-medium text-gray-700">Bagikan:</span>
                        <a href="#" class="text-blue-600 hover:text-blue-800"><i class="fab fa-facebook-f"></i></a>
                        <a href="#" class="text-blue-400 hover:text-blue-600"><i class="fab fa-twitter"></i></a>
                        <a href="#" class="text-red-500 hover:text-red-700"><i class="fab fa-instagram"></i></a>
                        <a href="#" class="text-gray-700 hover:text-gray-900"><i class="fab fa-whatsapp"></i></a>
                    </div>
                    
                    <!-- Comments Section -->
                    <div class="mt-12">
                        <h3 class="text-xl font-semibold mb-6">Komentar Pembaca</h3>
                        <div class="space-y-6">
                            <!-- Comment 1 -->
                            <div class="bg-gray-50 p-4 rounded-lg">
                                <div class="flex items-center justify-between mb-2">
                                    <div class="flex items-center space-x-2">
                                        <img src="ntt 03.webp" alt="Profil pengguna Andi Wijaya" class="rounded-full">
                                        <span class="font-medium">Andi Wijaya</span>
                                    </div>
                                    <span class="text-sm text-gray-500">2 jam lalu</span>
                                </div>
                                <p class="text-gray-700">Menurut saya pembangunan harus tetap memperhatikan ekosistem komodo. Jangan sampai karena ingin dapat keuntungan besar, kita mengorbankan kekayaan alam kita.</p>
                            </div>
                            
                            <!-- Comment 2 -->
                            <div class="bg-gray-50 p-4 rounded-lg">
                                <div class="flex items-center justify-between mb-2">
                                    <div class="flex items-center space-x-2">
                                        <img src="ntt04.jpg" alt="Profil pengguna Yohana Sari" class="rounded-full">
                                        <span class="font-medium">Yohana Sari</span>
                                    </div>
                                    <span class="text-sm text-gray-500">4 jam lalu</span>
                                </div>
                                <p class="text-gray-700">Saya setuju adanya pembangunan yang memperhatikan pelestarian. Desa wisata mungkin lebih sesuai daripada resort mewah di lokasi sensitif seperti ini.</p>
                            </div>
                            
                            <!-- Comment Form -->
                            <div class="mt-8">
                                <h4 class="font-medium mb-3">Tambahkan Komentar</h4>
                                <form>
                                    <textarea class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500" rows="4" placeholder="Tulis komentar Anda..."></textarea>
                                    <div class="mt-3 flex justify-end">
                                        <button type="submit" class="px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700">Kirim Komentar</button>
                                    </div>
                                </form>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- Sidebar -->
                <div class="lg:w-1/3">
                    <!-- Related News -->
                    <div class="bg-white border rounded-lg shadow-sm p-6 mb-6">
                        <h3 class="text-xl font-semibold mb-4 pb-2 border-b">Berita Terkait</h3>
                        <div class="space-y-4">
                            <!-- Related 1 -->
                            <a href="#" class="block group">
                                <div class="flex gap-4">
                                    <div class="w-1/3">
                                        <img src="ntt05.webp" alt="Suasana pelabuhan Labuan Bajo dengan berbagai kapal" class="w-full h-24 object-cover rounded">
                                    </div>
                                    <div class="w-2/3">
                                        <h4 class="font-medium text-gray-800 group-hover:text-blue-600">Aturan Baru Kapal Wisata di Labuan Bajo Mulai Berlaku</h4>
                                        <p class="text-xs text-gray-500 mt-1">05 Agustus 2025</p>
                                    </div>
                                </div>
                            </a>
                            
                            <!-- Related 2 -->
                            <a href="#" class="block group">
                                <div class="flex gap-4">
                                    <div class="w-1/3">
                                        <img src="ntt06.jpeg" alt="Pengunjung sedang mengamati komodo dari jarak aman" class="w-full h-24 object-cover rounded">
                                    </div>
                                    <div class="w-2/3">
                                        <h4 class="font-medium text-gray-800 group-hover:text-blue-600">Kunjungan Wisatawan ke Pulau Komodo Naik 40% di 2025</h4>
                                        <p class="text-xs text-gray-500 mt-1">01 Agustus 2025</p>
                                    </div>
                                </div>
                            </a>
                            
                            <!-- Related 3 -->
                            <a href="#" class="block group">
                                <div class="flex gap-4">
                                    <div class="w-1/3">
                                        <img src="ntt.08.htm" alt="Ilustrasi dokumen rencana tata ruang" class="w-full h-24 object-cover rounded">
                                    </div>
                                    <div class="w-2/3">
                                        <h4 class="font-medium text-gray-800 group-hover:text-blue-600">Rekomendasi UNESCO untuk Pengelolaan TN Komodo</h4>
                                        <p class="text-xs text-gray-500 mt-1">28 Juli 2025</p>
                                    </div>
                                </div>
                            </a>
                        </div>
                    </div>
                    
                    <!-- Multimedia -->
                    <div class="bg-white border rounded-lg shadow-sm p-6 mb-6">
                        <h3 class="text-xl font-semibold mb-4 pb-2 border-b">Galeri & Video</h3>
                        <div class="grid grid-cols-2 gap-3">
                            <a href="#" class="block">
                                <img src="https://placehold.co/300x200" alt="Pemandangan matahari terbenam di Pulau Padar" class="w-full h-24 object-cover rounded">
                            </a>
                            <a href="#" class="block">
                                <img src="https://placehold.co/300x200" alt="Komodo sedang berjalan di padang rumput kering" class="w-full h-24 object-cover rounded">
                            </a>
                            <a href="#" class="block">
                                <img src="https://placehold.co/300x200" alt="Proses pembangunan tahap awal di lokasi proyek vila" class="w-full h-24 object-cover rounded">
                            </a>
                            <a href="#" class="block">
                                <img src="https://placehold.co/300x200" alt="Pertemuan antara pengembang dengan pihak konservasi" class="w-full h-24 object-cover rounded">
                            </a>
                        </div>
                        
                        <div class="mt-4">
                            <div class="aspect-w-16 aspect-h-9 bg-gray-200 rounded-lg overflow-hidden">
                                <img src="https://placehold.co/800x450" alt="Video dokumenter tentang kehidupan komodo di Pulau Padar" class="w-full h-48 object-cover">
                                <div class="absolute inset-0 flex items-center justify-center">
                                    <i class="fas fa-play-circle text-white text-4xl"></i>
                                </div>
                            </div>
                            <p class="text-sm mt-2 text-gray-600">Dokumenter Komodo: Raja Purba NTT</p>
                        </div>
                    </div>
                    
                    <!-- Map -->
                    <div class="bg-white border rounded-lg shadow-sm p-6">
                        <h3 class="text-xl font-semibold mb-4 pb-2 border-b">Lokasi Proyek</h3>
                        <img src="https://placehold.co/800x450" alt="Peta interaktif menunjukkan lokasi proyek vila di Pulau Padar" class="w-full h-48 object-cover rounded-lg">
                        <div class="mt-3 flex items-center space-x-2">
                            <i class="fas fa-map-marker-alt text-red-500"></i>
                            <span class="text-sm text-gray-600">Pulau Padar, Taman Nasional Komodo, NTT</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- More News Section -->
    <section class="py-12 bg-gray-50">
        <div class="container mx-auto px-4">
            <h2 class="text-2xl font-bold mb-6">Berita Lainnya</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                <!-- News 1 -->
                <div class="bg-white rounded-lg overflow-hidden shadow-md news-card">
                    <img src="https://placehold.co/600x400" alt="Pantai Pink di Pulau Komodo dengan pasir berwarna kemerahan" class="w-full h-48 object-cover">
                    <div class="p-4">
                        <span class="inline-block px-2 py-1 bg-green-100 text-green-800 rounded-full text-xs mb-2">Wisata Alam</span>
                        <h3 class="text-xl font-semibold mb-2">Festival Pantai Pink 2025 Akan Digelar Bulan Depan</h3>
                        <p class="text-gray-600 text-sm mb-4">Pemerintah Kabupaten Manggarai Barat akan menggelar festival tahunan di pantai eksotis Pulau Komodo.</p>
                        <div class="flex justify-between items-center text-sm">
                            <span class="text-gray-500">05 Agustus 2025</span>
                            <a href="#" class="text-blue-600 font-medium">Baca →</a>
                        </div>
                    </div>
                </div>
                
                <!-- News 2 -->
                <div class="bg-white rounded-lg overflow-hidden shadow-md news-card">
                    <img src="https://placehold.co/600x400" alt="Jejak kaki komodo di pasir dengan latar pohon" class="w-full h-48 object-cover">
                    <div class="p-4">
                        <span class="inline-block px-2 py-1 bg-red-100 text-red-800 rounded-full text-xs mb-2">Konservasi</span>
                        <h3 class="text-xl font-semibold mb-2">Penemuan Sarang Komodo Baru di Pulau Rinca</h3>
                        <p class="text-gray-600 text-sm mb-4">Tim peneliti menemukan 3 sarang aktif komodo di area yang sebelumnya tidak terpetakan.</p>
                        <div class="flex justify-between items-center text-sm">
                            <span class="text-gray-500">03 Agustus 2025</span>
                            <a href="#" class="text-blue-600 font-medium">Baca →</a>
                        </div>
                    </div>
                </div>
                
                <!-- News 3 -->
                <div class="bg-white rounded-lg overflow-hidden shadow-md news-card">
                    <img src="ntt 02.jpeg" alt="Suasana pasar tradisional Labuan Bajo dengan berbagai hasil laut" class="w-full h-48 object-cover">
                    <div class="p-4">
                        <span class="inline-block px-2 py-1 bg-yellow-100 text-yellow-800 rounded-full text-xs mb-2">Kuliner</span>
                        <h3 class="text-xl font-semibold mb-2">Kuliner Khas Labuan Bajo yang Wajib Dicoba</h3>
                        <p class="text-gray-600 text-sm mb-4">Dari ikan bakar bumbu rica hingga jagung titi, berikut 5 kuliner autentik yang menggoda selera.</p>
                        <div class="flex justify-between items-center text-sm">
                            <span class="text-gray-500">30 Juli 2025</span>
                            <a href="#" class="text-blue-600 font-medium">Baca →</a>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-800 text-white py-12">
        <div class="container mx-auto px-4">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
                <div>
                    <h3 class="text-lg font-semibold mb-4">Tentang Kami</h3>
                    <p class="text-gray-400 text-sm">NTT Travel News menyajikan informasi terkini seputar pariwisata, budaya, dan lingkungan di Nusa Tenggara Timur.</p>
                </div>
                
                <div>
                    <h3 class="text-lg font-semibold mb-4">Kategori</h3>
                    <ul class="space-y-2">
                        <li><a href="#" class="text-gray-400 hover:text-white text-sm">Wisata Alam</a></li>
                        <li><a href="#" class="text-gray-400 hover:text-white text-sm">Budaya</a></li>
                        <li><a href="#" class="text-gray-400 hover:text-white text-sm">Konservasi</a></li>
                        <li><a href="#" class="text-gray-400 hover:text-white text-sm">Kuliner</a></li>
                    </ul>
                </div>
                
                <div>
                    <h3 class="text-lg font-semibold mb-4">Kontak</h3>
                    <ul class="space-y-2 text-gray-400 text-sm">
                        <li><i class="fas fa-envelope mr-2"></i> aprioeagung@gmail.com</li>
                        <li><i class="fas fa-phone mr-2"></i> (081337318090</li>
                        <li><i class="fas fa-map-marker-alt mr-2"></i> manggarai timur  nusa tenggara</li>
                    </ul>
                </div>
                
                <div>
                    <h3 class="text-lg font-semibold mb-4">Ikuti Kami</h3>
                    <div class="flex space-x-4">
                        <a href="#" class="text-gray-400 hover:text-white"><i class="fab fa-facebook-f"></i></a>
                        <a href="#" class="text-gray-400 hover:text-white"><i class="fab fa-twitter"></i></a>
                        <a href="#" class="text-gray-400 hover:text-white"><i class="fab fa-instagram"></i></a>
                        <a href="#" class="text-gray-400 hover:text-white"><i class="fab fa-youtube"></i></a>
                    </div>
                    <p class="text-gray-400 text-xs mt-6">© 2025 NTT Travel News. All rights reserved.</p>
                </div>
            </div>
        </div>
    </footer>

    <script>
        // Mobile menu toggle
        const mobileMenuBtn = document.getElementById('mobileMenuBtn');
        const mobileMenu = document.getElementById('mobileMenu');
        
        mobileMenuBtn.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });
        
        // Set current year for copyright
        document.querySelector('footer').querySelector('p').textContent = `© ${new Date().getFullYear()} NTT Travel News. All rights reserved.`;
    </script>
</body>
</html>
