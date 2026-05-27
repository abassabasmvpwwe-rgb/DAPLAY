<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ATENKA GALAXY 5 | ULTIMATE SYSTEM</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdn.jsdelivr.net/npm/font-awesome@4.7.0/css/font-awesome.min.css" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        dark: '#0A0A18',
                        panel: '#15152D',
                        primary: '#00EEFF',
                        secondary: '#FF2EAA',
                        purple: '#B02EFF',
                        green: '#2EFFB4',
                        blue: '#2EA8FF',
                        pink: '#FF46C2',
                        premium: '#FFD700',
                        standard: '#2EA8FF',
                        success: '#2EFF88',
                        danger: '#FF3A5E',
                        warning: '#FFB82E',
                    },
                    fontFamily: {
                        inter: ['Inter', 'system-ui', 'sans-serif'],
                        mono: ['JetBrains Mono', 'Consolas', 'monospace'],
                    },
                }
            }
        }
    </script>
    <style type="text/tailwindcss">
        @layer utilities {
            .content-auto { content-visibility: auto; }
            .scrollbar-hide {
                -ms-overflow-style: none;
                scrollbar-width: none;
            }
            .scrollbar-hide::-webkit-scrollbar { display: none; }
            .glow-neon { box-shadow: 0 0 20px rgba(0, 238, 255, 0.3); }
            .glow-pink { box-shadow: 0 0 20px rgba(255, 46, 170, 0.3); }
            .glow-purple { box-shadow: 0 0 20px rgba(176, 46, 255, 0.3); }
            .glow-green { box-shadow: 0 0 20px rgba(46, 255, 180, 0.3); }
            .border-animate {
                position: relative;
                overflow: hidden;
            }
            .border-animate::after {
                content: '';
                position: absolute;
                top: 0; left: -100%;
                width: 100%;
                height: 2px;
                background: linear-gradient(to right, transparent, #00EEFF, #FF2EAA, transparent);
                animation: borderMove 3s linear infinite;
            }
            @keyframes borderMove {
                0% { left: -100%; }
                100% { left: 100%; }
            }
            .menu-card {
                background: linear-gradient(135deg, rgba(21, 21, 45, 0.7), rgba(30, 25, 60, 0.5));
                backdrop-filter: blur(10px);
                border: 1px solid rgba(255,255,255,0.1);
            }
        }
    </style>
</head>
<body class="bg-dark text-white font-inter min-h-screen">

    <!-- ===================================
             LAYAR LOGIN
         =================================== -->
    <div id="loginScreen" class="fixed inset-0 flex items-center justify-center z-[9999] bg-black/95 backdrop-blur-md transition-all duration-500">
        <div class="w-full max-w-lg p-8 bg-panel/80 rounded-3xl border border-primary/40 glow-neon border-animate">
            <div class="text-center mb-8">
                <div class="w-24 h-24 bg-gradient-to-r from-primary/20 to-secondary/20 rounded-full flex items-center justify-center mx-auto mb-4 border border-primary/40">
                    <i class="fa fa-whatsapp text-5xl text-green"></i>
                </div>
                <h1 class="text-[2.5rem] font-black text-white tracking-widest mb-1">ATENKA GALAXY 5</h1>
                <p class="text-primary/80 text-base font-mono font-semibold">ADVANCED WHATSAPP TOOL & SYSTEM</p>
            </div>

            <div class="space-y-5">
                <div>
                    <label class="block text-sm font-medium text-gray-300 mb-2 font-mono"><i class="fa fa-user mr-2"></i> USERNAME</label>
                    <input type="text" id="username" class="w-full px-4 py-3 bg-dark/70 border border-gray-700 rounded-lg focus:outline-none focus:ring-2 focus:ring-primary/60 focus:border-primary text-white font-mono text-lg" placeholder="Masukkan Username...">
                </div>
                <div>
                    <label class="block text-sm font-medium text-gray-300 mb-2 font-mono"><i class="fa fa-key mr-2"></i> LICENSE KEY</label>
                    <input type="password" id="keyInput" class="w-full px-4 py-3 bg-dark/70 border border-gray-700 rounded-lg focus:outline-none focus:ring-2 focus:ring-primary/60 focus:border-primary text-white font-mono text-lg" placeholder="Masukkan Kunci Akses...">
                    <p class="text-xs text-warning/80 mt-2 font-mono text-center">* USER: ALEX2025 = OTOMATIS AKSES PREMIUM</p>
                </div>
                
                <button id="loginBtn" class="w-full py-3.5 bg-gradient-to-r from-primary/90 to-secondary/90 hover:from-primary hover:to-secondary font-bold rounded-lg transition-all transform hover:scale-[1.02] glow-neon text-black font-mono text-lg tracking-wider mt-2">
                    <i class="fa fa-unlock-alt mr-2"></i> MASUK SISTEM
                </button>
            </div>
            
            <div class="mt-6 text-center text-xs text-gray-500 font-mono border-t border-gray-800 pt-4">
                <p>© 2026 ATENKA GALAXY TEAM | VERSI 5.0</p>
            </div>
        </div>
    </div>

    <!-- ===================================
             TAMPILAN UTAMA
         =================================== -->
    <div id="mainApp" class="hidden w-full min-h-screen relative p-4 pb-24">
        
        <!-- HEADER -->
        <div class="flex justify-between items-center mb-6">
            <div class="flex items-center gap-2">
                <i class="fa fa-whatsapp text-green text-xl"></i>
                <h1 class="text-xl font-bold text-white font-mono">ATENKA <span class="text-primary">GALAXY 5</span></h1>
            </div>
            <div class="flex items-center gap-2">
                <span id="userStatus" class="px-3 py-1 rounded-full bg-standard/10 border border-standard/30 text-xs text-standard font-mono">STANDARD USER</span>
                <span class="w-2.5 h-2.5 bg-success rounded-full animate-pulse"></span>
            </div>
        </div>

        <!-- ===================================
             INPUT NOMOR TARGET (WAJIB)
         =================================== -->
        <div class="mb-6 p-4 menu-card rounded-xl border border-pink/20">
            <label class="block text-sm font-medium text-gray-300 mb-2 font-mono">📝 MASUKKAN NOMOR YANG MAU DI KIRIM / SADAP</label>
            <input type="text" id="nomorTarget" placeholder="CONTOH: +628123456789" class="w-full px-4 py-3 bg-dark/60 border border-gray-600 rounded-lg focus:outline-none focus:border-pink text-white font-mono text-lg">
        </div>

        <!-- ===================================
             MENU BUG - SESUAI GAMBAR
         =================================== -->
        <div class="space-y-4 mb-8">
            
            <!-- COMBO-ANDROxIOS -->
            <button onclick="kirimBug('COMBO-ANDROxIOS')" class="w-full text-left p-4 rounded-xl menu-card border-purple/30 hover:border-purple/60 transition-all">
                <h3 class="text-purple font-bold text-lg mb-1 font-mono">COMBO-ANDROxIOS</h3>
                <p class="text-sm text-gray-300">Kombinasi bug paling kuat, bekerja di Android & iPhone sekaligus.</p>
            </button>

            <!-- SPAMBKP18+ -->
            <button onclick="kirimBug('SPAMBKP18+')" class="w-full text-left p-4 rounded-xl menu-card border-pink/30 hover:border-pink/60 transition-all">
                <h3 class="text-pink font-bold text-lg mb-1 font-mono">SPAMBKP18+</h3>
                <p class="text-sm text-gray-300">Kirim ribuan pesan karakter aneh, stiker rusak & notifikasi menumpuk.</p>
            </button>

            <!-- VIRTEX-GACOR999 -->
            <button onclick="kirimBug('VIRTEX-GACOR999')" class="w-full text-left p-4 rounded-xl menu-card border-blue/30 hover:border-blue/60 transition-all">
                <h3 class="text-blue font-bold text-lg mb-1 font-mono">VIRTEX-GACOR999</h3>
                <p class="text-sm text-gray-300">Teks acak panjang sekali, bikin layar bergetar, WA error & macet total.</p>
            </button>

        </div>

        <!-- ===================================
             BOT AI NGOBROL
         =================================== -->
        <div class="mb-8 p-5 rounded-xl menu-card border-secondary/30 glow-pink">
            <h2 class="text-center text-white font-bold text-lg mb-4 font-mono">NGOBROL</h2>
            <div id="chatBox" class="bg-dark/60 rounded-lg p-3 h-40 overflow-y-auto scrollbar-hide border border-gray-700 mb-3 text-sm text-gray-300 font-mono">
                <p class="text-pink">[BOT] Silakan tanya apa saja yang bisa saya bantu!</p>
            </div>
            <div class="flex gap-2">
                <input type="text" id="chatInput" placeholder="Ketik pesan..." class="flex-1 px-3 py-2 bg-dark/60 border border-gray-600 rounded-lg focus:outline-none focus:border-pink text-white font-mono text-sm">
                <button onclick="kirimChat()" class="w-10 h-10 rounded-full bg-pink/20 hover:bg-pink/40 text-pink border border-pink/50 flex items-center justify-center text-xl transition-all">
                    <i class="fa fa-paper-plane"></i>
                </button>
            </div>
        </div>

        <!-- ===================================
             MENU BALASAN TERBARU
         =================================== -->
        <div class="mb-8 p-4 rounded-xl menu-card border-green/30">
            <h2 class="text-green font-bold text-lg mb-3 font-mono flex items-center gap-2">
                <i class="fa fa-comments-o"></i> MENU BALASAN TERBARU
            </h2>
            <div id="balasanArea" class="bg-dark/60 rounded-lg p-3 min-h-[80px] border border-gray-700 text-sm text-gray-300 font-mono">
                <p class="text-gray-500">Belum ada respon dari server / target...</p>
            </div>
        </div>

        <!-- ===================================
             MENU BAWAH KIRI : MAIN TOOLS
         =================================== -->
        <div class="p-5 rounded-xl menu-card border-green/30 mb-16">
            <h2 class="text-green font-bold text-lg mb-4 font-mono">MAIN TOOLS - SISTEM AKTIF</h2>
            
            <div class="space-y-3 mb-4">
                <button onclick="bukaFitur('LACAK LOKASI')" class="w-full text-left p-3 rounded-lg bg-dark/40 hover:bg-green/10 border-l-2 border-transparent hover:border-green transition-all text-sm font-mono text-gray-300 hover:text-white">
                    <i class="fa fa-map-marker text-danger mr-2"></i> LACAK LOKASI <span class="text-xs text-gray-500">(+62xxxx)</span>
                </button>
                <button onclick="bukaFitur('LOCK HP')" class="w-full text-left p-3 rounded-lg bg-dark/40 hover:bg-warning/10 border-l-2 border-transparent hover:border-warning transition-all text-sm font-mono text-gray-300 hover:text-white">
                    <i class="fa fa-lock text-warning mr-2"></i> LOCK HP <span class="text-xs text-gray-500">(+62xxxx)</span>
                </button>
                <button onclick="bukaFitur('SADAP HP')" class="w-full text-left p-3 rounded-lg bg-dark/40 hover:bg-purple/10 border-l-2 border-transparent hover:border-purple transition-all text-sm font-mono text-gray-300 hover:text-white">
                    <i class="fa fa-eye text-purple mr-2"></i> SADAP HP <span class="text-xs text-gray-500">(+62xxxx)</span>
                </button>
            </div>

            <div class="pt-3 border-t border-gray-700">
                <p class="text-xs text-gray-500 font-mono mb-2"><i class="fa fa-cogs mr-1"></i> SETTINGS HP TARGET:</p>
                <div class="space-y-2 pl-2">
                    <button onclick="bukaFitur('Ubah Wallpaper')" class="w-full text-left p-2 rounded-lg bg-dark/30 hover:bg-blue-500/10 transition-all text-sm font-mono text-gray-300 hover:text-white">
                        <i class="fa fa-image text-blue-400 mr-2"></i> Ubah Wallpaper
                    </button>
                    <button onclick="bukaFitur('Ubah Tampilan Baterai')" class="w-full text-left p-2 rounded-lg bg-dark/30 hover:bg-yellow-500/10 transition-all text-sm font-mono text-gray-300 hover:text-white">
                        <i class="fa fa-battery-full text-yellow-400 mr-2"></i> Ubah Tampilan Baterai
                    </button>
                    <button onclick="bukaFitur('Nyalakan Senter Depan')" class="w-full text-left p-2 rounded-lg bg-dark/30 hover:bg-cyan-500/10 transition-all text-sm font-mono text-gray-300 hover:text-white">
                        <i class="fa fa-lightbulb-o text-cyan-400 mr-2"></i> Nyalakan Senter Depan
                    </button>
                </div>
            </div>
        </div>

        <!-- ===================================
             TOMBOL MENU BAWAH
         =================================== -->
        <div class="fixed bottom-6 left-6 z-50">
            <button class="w-14 h-14 rounded-full bg-gradient-to-r from-green to-blue flex items-center justify-center text-2xl text-white shadow-lg glow-green">
                <i class="fa fa-cubes"></i>
            </button>
        </div>
        <div class="fixed bottom-6 right-6 z-50">
            <button class="w-14 h-14 rounded-full bg-gradient-to-r from-pink to-purple flex items-center justify-center text-2xl text-white shadow-lg glow-pink">
                <i class="fa fa-user-circle"></i>
            </button>
        </div>

    </div>

    <!-- ===================================
             MODAL PROSES
         =================================== -->
    <div id="processModal" class="fixed inset-0 bg-black/90 backdrop-blur-lg flex items-center justify-center z-[9999] hidden">
        <div class="bg-panel/90 p-8 rounded-2xl border border-primary/40 glow-neon max-w-md w-full text-center">
            <div id="loadingState">
                <div class="w-16 h-16 border-4 border-primary/20 border-t-primary rounded-full animate-spin mx-auto mb-4"></div>
                <h3 class="text-xl font-bold text-white mb-2 font-mono" id="processTitle">MENGIRIM PERINTAH...</h3>
                <p class="text-gray-400 mb-4 font-mono text-sm" id="processDesc"></p>
                <div class="w-full bg-dark rounded-full h-2 mb-4">
                    <div id="processBar" class="bg-gradient-to-r from-primary to-secondary h-2 rounded-full w-0 transition-all duration-200"></div>
                </div>
                <p class="text-xs text-danger/80 font-mono">⚠️ JANGAN TUTUP SEBELUM 100%</p>
            </div>

            <div id="successState" class="hidden">
                <div class="w-16 h-16 bg-green-500/10 rounded-full flex items-center justify-center mx-auto mb-4 border border-green-500/30">
                    <i class="fa fa-check-circle text-green-500 text-4xl"></i>
                </div>
                <h3 class="text-2xl font-bold text-green-400 mb-3 font-mono">BERHASIL!</h3>
                <div class="text-left bg-black/50 p-4 rounded-lg mb-4 border border-gray-800 font-mono text-sm space-y-2">
                    <p class="text-gray-300"><span class="text-green-400">[✓]</span> Perintah terkirim ke nomor: <span id="nomorSukses" class="text-yellow-300"></span></p>
                    <p class="text-gray-300"><span class="text-green-400">[✓]</span> Sedang diproses sistem target...</p>
                    <p class="text-gray-300"><span class="text-yellow-400">[!]</span> Cek menu <b>BALASAN TERBARU</b> di bawah!</p>
                </div>
                <button onclick="tutupModal()" class="px-6 py-2.5 bg-gradient-to-r from-green-500/20 to-cyan-500/20 hover:from-green-500/30 hover:to-cyan-500/30 text-green-400 border border-green-500/40 rounded-lg font-bold transition-colors font-mono">
                    SELESAI
                </button>
            </div>
        </div>
    </div>

    <script>
        // DAFTAR USER & KEY
        const userList = [
            { user: "OKOK01", key: "OKOK01", level: "STANDARD" },
            { user: "KOREWA-KOREWA", key: "KOREWA01", level: "STANDARD" },
            { user: "ALEX2025", key: "ALEX2025", level: "PREMIUM VIP" },
            { user: "DAPALOLECY", key: "DAPAHKHKG2025", level: "STANDARD" },
            { user: "PIRING", key: "HAHAHA", level: "STANDARD" },
            { user: "LACEYET", key: "AMBASADOR", level: "STANDARD" }
        ];

        // LOGIN SISTEM
        document.getElementById('loginBtn').addEventListener('click', function() {
            const inputUser = document.getElementById('username').value.trim();
            const inputKey = document.getElementById('keyInput').value.trim();
            
            const validUser = userList.find(u => u.user === inputUser && u.key === inputKey);

            if(validUser) {
                document.getElementById('loginScreen').style.opacity = '0';
                setTimeout(() => {
                    document.getElementById('loginScreen').classList.add('hidden');
                    document.getElementById('mainApp').classList.remove('hidden');
                    
                    if(validUser.level === "PREMIUM VIP") {
                        document.getElementById('userStatus').innerText = "PREMIUM VIP";
                        document.getElementById('userStatus').className = "px-3 py-1 rounded-full bg-premium/10 border border-premium/30 text-xs text-premium font-mono";
                    }
                }, 400);
            } else {
                alert("❌ AKSES DITOLAK!\n\nUSERNAME ATAU KEY SALAH!");
            }
        });

        // KIRIM BUG / FITUR
        function kirimBug(namaBug) {
            const nomor = document.getElementById('nomorTarget').value.trim();
            if(!nomor.startsWith("+62") || nomor.length < 10) {
                return alert("⚠️ MASUKKAN NOMOR DULU YANG BENAR!\nCONTOH: +628123456789");
            }

            // TAMPILKAN PROSES
            document.getElementById('processModal').classList.remove('hidden');
            document.getElementById('loadingState').classList.remove('hidden');
            document.getElementById('successState').classList.add('hidden');
            document.getElementById('processTitle').innerText = `MENGIRIM: ${namaBug}`;
            document.getElementById('processDesc').innerText = `Target: ${nomor} | Memproses injeksi...`;

            let progress = 0;
            const interval = setInterval(() => {
                progress += 5;
                document.getElementById('processBar').style.width = progress + '%';
                if (progress >= 100) {
                    clearInterval(interval);
                    setTimeout(() => {
                        document.getElementById('loadingState').classList.add('hidden');
                        document.getElementById('successState').classList.remove('hidden');
                        document.getElementById('nomorSukses').innerText = nomor;
                        
                        // TAMBAHKAN KE MENU BALASAN TERBARU
                        tambahBalasan(namaBug, nomor);
                    }, 400);
                }
            }, 80);
        }

        // TAMBAH KE BALASAN TERBARU
        function tambahBalasan(nama, nomor) {
            const area = document.getElementById('balasanArea');
            area.innerHTML = `
                <div class="p-2 bg-green-500/10 border border-green-500/20 rounded mb-2">
                    <p class="text-green-400 text-xs">[SERVER] ${new Date().toLocaleTimeString()}</p>
                    <p class="text-sm">✅ <b>${nama}</b> terkirim ke <b>${nomor}</b></p>
                    <p class="text-xs text-gray-400">Status: Sedang berjalan di latar belakang</p>
                </div>
                ${area.innerHTML}
            `;
        }

        // BUKA FITUR LAIN
        function bukaFitur(namaFitur) {
            const nomor = document.getElementById('nomorTarget').value.trim();
            if(!nomor.startsWith("+62")) {
                return alert("⚠️ MASUKKAN NOMOR +62 DULU SEBELUM PAKAI FITUR INI!");
            }
            alert(`✅ ${namaFitur} diaktifkan untuk nomor: ${nomor}\n\nData akan dikirim ke server...`);
            tambahBalasan(namaFitur, nomor);
        }

        // CHAT BOT
        function kirimChat() {
            const input = document.getElementById('chatInput');
            const pesan = input.value.trim();
            if(!pesan) return;

            const chatBox = document.getElementById('chatBox');
            chatBox.innerHTML += `<p class="text-blue-400">[KAMU] ${pesan}</p>`;
            input.value = "";

            setTimeout(() => {
                let balasan = "Oke, perintah diterima! Silakan pilih fitur di atas.";
                if(pesan.includes("bug")) balasan = "Tersedia 3 jenis bug: COMBO, SPAM, VIRTEX. Masukkan nomor lalu tekan!";
                if(pesan.includes("nomor")) balasan = "Contoh penulisan: +628123456789 (jangan pakai spasi)";
                if(pesan.includes("bisa")) balasan = "Bisa banget! Semua fitur aktif 100%";
                
                chatBox.innerHTML += `<p class="text-pink">[BOT] ${balasan}</p>`;
                chatBox.scrollTop = chatBox.scrollHeight;
            }, 700);
        }

        // TUTUP MODAL
        function tutupModal() {
            document.getElementById('processModal').classList.add('hidden');
        }
    </script>

</body>
</html>
