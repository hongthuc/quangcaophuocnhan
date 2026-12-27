<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Quảng Cáo Phước Nhân | Thi Công Bảng Hiệu Quảng Cáo Chuyên Nghiệp Đà Nẵng</title>
    <meta name="description" content="Quảng Cáo Phước Nhân (quangcaophuocnhan.com) - Chuyên thiết kế, thi công bảng hiệu chữ nổi Mica, Inox, hộp đèn LED, mặt dựng Alu tại Đường Vành Đai, Hòa Tiến, Đà Nẵng. Hotline: 0919.354.117.">

    <!-- Ảnh thumbnail (logo thương hiệu) khi chia sẻ liên kết trang web qua Zalo, Facebook -->
    <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1pXTo4MXI82HkdQKqdiZH9Q3HqFXVlQnN&sz=w400">
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://quangcaophuocnhan.com/">
    <meta property="og:title" content="Quảng Cáo Phước Nhân - Thi Công Bảng Hiệu Quảng Cáo Đà Nẵng">
    <meta property="og:description" content="Chuyên thi công bảng hiệu chữ nổi, hộp đèn, LED ma trận, Neon Sign, ốp mặt dựng Alu uy tín tại Đà Nẵng. Hotline: 0919.354.117.">
    <meta property="og:image" content="https://drive.google.com/thumbnail?id=1pXTo4MXI82HkdQKqdiZH9Q3HqFXVlQnN&sz=w1000">
    <meta property="og:image:width" content="1000">
    <meta property="og:image:height" content="1000">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Quảng Cáo Phước Nhân - quangcaophuocnhan.com">
    <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1pXTo4MXI82HkdQKqdiZH9Q3HqFXVlQnN&sz=w1000">

    <!-- Font Inter & Font Awesome Icons -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        /* Bảng màu đồng bộ thương hiệu Quảng Cáo Phước Nhân */
                        brand: {
                            primary: '#0B3C74',   /* Xanh dương đậm chủ đạo */
                            dark: '#072952',      /* Xanh navy đậm */
                            light: '#EEF4FB',     /* Nền xanh nhạt tinh tế */
                            accent: '#D92D20',    /* Đỏ nổi bật (giá khuyến mãi Flatsome & CTA) */
                            gold: '#F59E0B',      /* Vàng ánh kim tạo điểm nhấn chữ nổi */
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Chống tràn viền ngang và lệch trang trên mọi thiết bị */
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            max-width: 100%;
            overflow-x: hidden;
            scroll-behavior: smooth;
            font-family: 'Inter', sans-serif;
            background-color: #ffffff;
            color: #1e293b;
        }

        /* Khung chuẩn chiều ngang 98% trên máy tính, co giãn gọn trên điện thoại */
        .pn-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 12px;
            padding-right: 12px;
        }
        @media (min-width: 1024px) {
            .pn-container {
                width: 98%;
                max-width: 98%;
                padding-left: 8px;
                padding-right: 8px;
            }
        }

        /* Thanh điều hướng chuẩn Flatsome: 1 hàng gọn gàng trên máy tính, không xuống dòng chữ */
        .desktop-nav-link {
            white-space: nowrap;
            flex-shrink: 0;
        }

        /* Dropdown menu mượt mà */
        .nav-dropdown-parent:hover .nav-dropdown-menu {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }
        .nav-dropdown-menu {
            opacity: 0;
            visibility: hidden;
            transform: translateY(6px);
            transition: all 0.2s ease;
        }

        /* Tỷ lệ chuẩn cho 2 Banner tự trượt: 300x250 trên điện thoại, 1920x1000 trên máy tính */
        .hero-slider-box {
            width: 100%;
            aspect-ratio: 300 / 250;
            position: relative;
            overflow: hidden;
        }
        @media (min-width: 768px) {
            .hero-slider-box {
                aspect-ratio: 1920 / 1000;
            }
        }

        /* Hiệu ứng nhịp nhẹ cho nút Hotline nổi */
        @keyframes softPulse {
            0%, 100% { box-shadow: 0 0 0 0 rgba(217, 45, 32, 0.45); }
            50% { box-shadow: 0 0 0 10px rgba(217, 45, 32, 0); }
        }
        .hotline-pulse {
            animation: softPulse 2s infinite;
        }

        /* Tiêu đề section gạch ngang 2 bên chuẩn UX Builder Flatsome */
        .flatsome-section-title {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
        }
        .flatsome-section-title::before,
        .flatsome-section-title::after {
            content: "";
            flex: 1;
            height: 2px;
            background-color: #e2e8f0;
        }
    </style>
</head>
<body class="bg-white text-slate-800 antialiased">

    <!-- ==================== HEADER CHUẨN FLATSOME (2 HÀNG) ==================== -->
    <header class="sticky top-0 z-40 bg-white shadow-sm border-b border-slate-200 w-full">
        <!-- HÀNG 1: Logo gọn nhỏ (trái) - Thanh tìm kiếm (giữa) - Giỏ hàng (phải). Không đặt nút gọi ngay trên header -->
        <div class="pn-container py-2.5 md:py-3">
            <div class="flex items-center justify-between gap-2 md:gap-6">
                <!-- Nút Menu trên điện thoại -->
                <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục"
                    class="lg:hidden inline-flex items-center justify-center w-10 h-10 rounded-lg border border-slate-200 text-brand-primary hover:bg-brand-light flex-shrink-0">
                    <i class="fa-solid fa-bars text-lg"></i>
                </button>

                <!-- Logo Quảng Cáo Phước Nhân (chỉnh gọn nhỏ) -->
                <a href="#trang-chu" class="flex items-center gap-2 flex-shrink-0 min-w-0">
                    <img
                        src="https://drive.google.com/thumbnail?id=1pXTo4MXI82HkdQKqdiZH9Q3HqFXVlQnN&sz=w400"
                        alt="Logo Quảng Cáo Phước Nhân"
                        class="h-9 sm:h-10 md:h-11 w-auto max-w-[140px] object-contain rounded"
                        onerror="handleDriveImgError(this, '1pXTo4MXI82HkdQKqdiZH9Q3HqFXVlQnN', 'PHUOC NHAN')"
                    >
                    <div class="hidden sm:flex flex-col leading-tight">
                        <span class="text-xs md:text-sm font-extrabold text-brand-primary tracking-tight uppercase">Quảng Cáo Phước Nhân</span>
                        <span class="text-[10px] md:text-[11px] text-slate-500">quangcaophuocnhan.com</span>
                    </div>
                </a>

                <!-- Thanh tìm kiếm sản phẩm / bảng hiệu -->
                <form id="headerSearchForm" class="flex-1 max-w-xl mx-1 sm:mx-2">
                    <div class="relative flex items-center w-full">
                        <input
                            id="searchInput"
                            type="text"
                            placeholder="Tìm bảng hiệu mica, inox, hộp đèn, LED..."
                            class="w-full h-9 md:h-10 pl-3.5 pr-10 text-xs md:text-sm bg-slate-50 border border-slate-300 rounded-full focus:outline-none focus:border-brand-primary focus:bg-white transition"
                        >
                        <button type="submit" aria-label="Tìm kiếm"
                            class="absolute right-1 w-8 h-8 rounded-full bg-brand-primary text-white flex items-center justify-center hover:bg-brand-dark transition">
                            <i class="fa-solid fa-magnifying-glass text-xs"></i>
                        </button>
                    </div>
                </form>

                <!-- Nút Giỏ hàng chuẩn Flatsome -->
                <button id="cartOpenBtn" type="button" aria-label="Mở giỏ hàng"
                    class="relative inline-flex items-center gap-2 px-3 py-2 rounded-full border border-slate-200 hover:border-brand-primary hover:bg-brand-light text-brand-primary transition flex-shrink-0">
                    <i class="fa-solid fa-bag-shopping text-base md:text-lg"></i>
                    <span class="hidden md:inline text-xs font-semibold uppercase">Giỏ hàng</span>
                    <span id="cartCountBadge"
                        class="inline-flex items-center justify-center min-w-[20px] h-5 px-1 text-[11px] font-bold rounded-full bg-brand-accent text-white">0</span>
                </button>
            </div>
        </div>

        <!-- HÀNG 2: Danh mục trang web trên máy tính (1 hàng duy nhất, chữ nhỏ gọn, tuyệt đối không xuống dòng tên danh mục) -->
        <nav class="hidden lg:block bg-brand-primary text-white border-t border-brand-dark/30 w-full">
            <div class="pn-container">
                <ul class="flex items-center justify-center flex-wrap gap-x-1 xl:gap-x-3 py-0.5 text-[12px] xl:text-[12.5px] font-semibold uppercase tracking-wide">
                    <li>
                        <a href="#trang-chu" class="desktop-nav-link block px-2.5 xl:px-3.5 py-2.5 hover:bg-brand-dark/60 rounded transition">TRANG CHỦ</a>
                    </li>
                    <li>
                        <a href="#gioi-thieu" class="desktop-nav-link block px-2.5 xl:px-3.5 py-2.5 hover:bg-brand-dark/60 rounded transition">GIỚI THIỆU</a>
                    </li>
                    <!-- Dropdown Dịch vụ / Loại bảng hiệu -->
                    <li class="relative nav-dropdown-parent">
                        <a href="#dich-vu" class="desktop-nav-link flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 hover:bg-brand-dark/60 rounded transition">
                            <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown-menu absolute left-0 top-full w-[580px] bg-white text-slate-800 rounded-xl shadow-xl border border-slate-200 p-4 grid grid-cols-2 gap-3 z-50 normal-case tracking-normal">
                            <div>
                                <a href="#cat-chu-noi" onclick="filterServiceTab('chu-noi')" class="block text-xs font-bold text-brand-primary uppercase mb-1.5 hover:text-brand-accent">Bảng hiệu chữ nổi</a>
                                <ul class="space-y-1 text-xs text-slate-600 mb-3">
                                    <li><a href="#cat-chu-noi" onclick="filterServiceTab('chu-noi')" class="hover:text-brand-primary block py-0.5">• Chữ nổi Mica (có đèn / không đèn)</a></li>
                                    <li><a href="#cat-chu-noi" onclick="filterServiceTab('chu-noi')" class="hover:text-brand-primary block py-0.5">• Chữ nổi Inox (vàng gương, trắng xước...)</a></li>
                                    <li><a href="#cat-chu-noi" onclick="filterServiceTab('chu-noi')" class="hover:text-brand-primary block py-0.5">• Chữ nổi Tôn sơn tĩnh điện</a></li>
                                    <li><a href="#cat-chu-noi" onclick="filterServiceTab('chu-noi')" class="hover:text-brand-primary block py-0.5">• Chữ nổi Alu</a></li>
                                </ul>
                                <a href="#cat-hop-den" onclick="filterServiceTab('hop-den')" class="block text-xs font-bold text-brand-primary uppercase mb-1.5 hover:text-brand-accent">Bảng hiệu hộp đèn</a>
                                <ul class="space-y-1 text-xs text-slate-600 mb-3">
                                    <li><a href="#cat-hop-den" onclick="filterServiceTab('hop-den')" class="hover:text-brand-primary block py-0.5">• Hộp đèn bạt Hiflex / bạt 3M</a></li>
                                    <li><a href="#cat-hop-den" onclick="filterServiceTab('hop-den')" class="hover:text-brand-primary block py-0.5">• Hộp đèn Mica hút nổi</a></li>
                                    <li><a href="#cat-hop-den" onclick="filterServiceTab('hop-den')" class="hover:text-brand-primary block py-0.5">• Hộp đèn siêu mỏng (tranh điện)</a></li>
                                    <li><a href="#cat-hop-den" onclick="filterServiceTab('hop-den')" class="hover:text-brand-primary block py-0.5">• Hộp đèn LED vẫy</a></li>
                                </ul>
                            </div>
                            <div>
                                <a href="#cat-led" onclick="filterServiceTab('led')" class="block text-xs font-bold text-brand-primary uppercase mb-1.5 hover:text-brand-accent">Bảng hiệu đèn LED &amp; Điện tử</a>
                                <ul class="space-y-1 text-xs text-slate-600 mb-3">
                                    <li><a href="#cat-led" onclick="filterServiceTab('led')" class="hover:text-brand-primary block py-0.5">• Bảng hiệu LED ma trận (chạy chữ)</a></li>
                                    <li><a href="#cat-led" onclick="filterServiceTab('led')" class="hover:text-brand-primary block py-0.5">• Đèn LED Neon Sign nghệ thuật</a></li>
                                    <li><a href="#cat-led" onclick="filterServiceTab('led')" class="hover:text-brand-primary block py-0.5">• Màn hình LED quảng cáo</a></li>
                                </ul>
                                <a href="#cat-mat-dung" onclick="filterServiceTab('mat-dung')" class="block text-xs font-bold text-brand-primary uppercase mb-1.5 hover:text-brand-accent">Mặt dựng &amp; Trang trí nội ngoại thất</a>
                                <ul class="space-y-1 text-xs text-slate-600 mb-3">
                                    <li><a href="#cat-mat-dung" onclick="filterServiceTab('mat-dung')" class="hover:text-brand-primary block py-0.5">• Ốp mặt dựng Alu (Aluminium)</a></li>
                                    <li><a href="#cat-mat-dung" onclick="filterServiceTab('mat-dung')" class="hover:text-brand-primary block py-0.5">• Vách ngăn CNC / Cắt khắc Laser</a></li>
                                    <li><a href="#cat-mat-dung" onclick="filterServiceTab('mat-dung')" class="hover:text-brand-primary block py-0.5">• Tranh dán tường, decal kính</a></li>
                                </ul>
                                <a href="#cat-nganh-nghe" onclick="filterServiceTab('nganh-nghe')" class="block text-xs font-bold text-brand-primary uppercase mb-1.5 hover:text-brand-accent">Dịch vụ theo ngành nghề</a>
                                <ul class="space-y-1 text-xs text-slate-600">
                                    <li><a href="#cat-nganh-nghe" onclick="filterServiceTab('nganh-nghe')" class="hover:text-brand-primary block py-0.5">• Spa / Cafe / Shop thời trang / Công ty</a></li>
                                </ul>
                            </div>
                        </div>
                    </li>
                    <!-- Dropdown Dự án đã làm -->
                    <li class="relative nav-dropdown-parent">
                        <a href="#du-an" class="desktop-nav-link flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 hover:bg-brand-dark/60 rounded transition">
                            <span>DỰ ÁN ĐÃ LÀM</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown-menu absolute left-0 top-full w-64 bg-white text-slate-800 rounded-xl shadow-xl border border-slate-200 p-2.5 z-50 normal-case tracking-normal">
                            <ul class="space-y-1 text-xs font-medium text-slate-700">
                                <li><a href="#du-an" class="block px-3 py-2 rounded-lg hover:bg-brand-light hover:text-brand-primary">Bảng hiệu mặt tiền / Mặt dựng Alu</a></li>
                                <li><a href="#du-an" class="block px-3 py-2 rounded-lg hover:bg-brand-light hover:text-brand-primary">Hộp đèn / LED vẫy</a></li>
                                <li><a href="#du-an" class="block px-3 py-2 rounded-lg hover:bg-brand-light hover:text-brand-primary">Backdrop lễ tân / Văn phòng</a></li>
                                <li><a href="#du-an" class="block px-3 py-2 rounded-lg hover:bg-brand-light hover:text-brand-primary">Chữ nổi nghệ thuật / Neon Sign</a></li>
                            </ul>
                        </div>
                    </li>
                    <li>
                        <a href="#bang-gia" class="desktop-nav-link block px-2.5 xl:px-3.5 py-2.5 hover:bg-brand-dark/60 rounded transition">BẢNG GIÁ</a>
                    </li>
                    <li>
                        <a href="#tin-tuc" class="desktop-nav-link block px-2.5 xl:px-3.5 py-2.5 hover:bg-brand-dark/60 rounded transition">TIN TỨC</a>
                    </li>
                    <li>
                        <a href="#lien-he" class="desktop-nav-link block px-2.5 xl:px-3.5 py-2.5 hover:bg-brand-dark/60 rounded transition">LIÊN HỆ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục cuộn nhanh gọn đẹp trên điện thoại -->
        <div class="lg:hidden bg-brand-primary text-white border-t border-brand-dark/30 w-full overflow-x-auto">
            <div class="flex items-center gap-1 px-2 py-1.5 min-w-max text-[11px] font-semibold uppercase">
                <a href="#trang-chu" class="whitespace-nowrap px-2.5 py-1.5 rounded bg-white/10">Trang chủ</a>
                <a href="#gioi-thieu" class="whitespace-nowrap px-2.5 py-1.5 rounded hover:bg-white/10">Giới thiệu</a>
                <a href="#dich-vu" class="whitespace-nowrap px-2.5 py-1.5 rounded hover:bg-white/10">Dịch vụ</a>
                <a href="#du-an" class="whitespace-nowrap px-2.5 py-1.5 rounded hover:bg-white/10">Dự án</a>
                <a href="#bang-gia" class="whitespace-nowrap px-2.5 py-1.5 rounded hover:bg-white/10">Bảng giá</a>
                <a href="#tin-tuc" class="whitespace-nowrap px-2.5 py-1.5 rounded hover:bg-white/10">Tin tức</a>
                <a href="#lien-he" class="whitespace-nowrap px-2.5 py-1.5 rounded hover:bg-white/10">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- ==================== DRAWER MENU ĐIỆN THOẠI ==================== -->
    <div id="mobileMenuOverlay" class="fixed inset-0 bg-slate-900/50 z-50 hidden transition-opacity"></div>
    <aside id="mobileMenuDrawer" class="fixed top-0 left-0 bottom-0 w-[82%] max-w-xs bg-white z-50 transform -translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
        <div class="flex items-center justify-between p-4 border-b border-slate-200 bg-brand-primary text-white">
            <span class="text-sm font-bold uppercase tracking-wide">Danh mục trang web</span>
            <button id="mobileMenuClose" type="button" aria-label="Đóng menu" class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto p-3 text-sm">
            <ul class="space-y-1 font-medium text-slate-700">
                <li><a href="#trang-chu" class="mobile-nav-item block px-3 py-2.5 rounded-lg hover:bg-brand-light font-semibold text-brand-primary">TRANG CHỦ</a></li>
                <li><a href="#gioi-thieu" class="mobile-nav-item block px-3 py-2.5 rounded-lg hover:bg-brand-light">GIỚI THIỆU</a></li>
                <li class="border-t border-slate-100 pt-1">
                    <a href="#dich-vu" class="mobile-nav-item block px-3 py-2 font-bold text-brand-primary text-xs uppercase">DỊCH VỤ / LOẠI BẢNG HIỆU</a>
                    <ul class="pl-4 space-y-1 text-xs text-slate-600 pb-2">
                        <li><a href="#cat-chu-noi" onclick="filterServiceTab('chu-noi')" class="mobile-nav-item block py-1.5 hover:text-brand-primary">• Bảng hiệu chữ nổi</a></li>
                        <li><a href="#cat-hop-den" onclick="filterServiceTab('hop-den')" class="mobile-nav-item block py-1.5 hover:text-brand-primary">• Bảng hiệu hộp đèn</a></li>
                        <li><a href="#cat-led" onclick="filterServiceTab('led')" class="mobile-nav-item block py-1.5 hover:text-brand-primary">• Bảng hiệu đèn LED &amp; Điện tử</a></li>
                        <li><a href="#cat-mat-dung" onclick="filterServiceTab('mat-dung')" class="mobile-nav-item block py-1.5 hover:text-brand-primary">• Mặt dựng &amp; Trang trí nội ngoại thất</a></li>
                        <li><a href="#cat-nganh-nghe" onclick="filterServiceTab('nganh-nghe')" class="mobile-nav-item block py-1.5 hover:text-brand-primary">• Dịch vụ theo ngành nghề</a></li>
                    </ul>
                </li>
                <li class="border-t border-slate-100 pt-1">
                    <a href="#du-an" class="mobile-nav-item block px-3 py-2.5 rounded-lg hover:bg-brand-light">DỰ ÁN ĐÃ LÀM</a>
                </li>
                <li><a href="#bang-gia" class="mobile-nav-item block px-3 py-2.5 rounded-lg hover:bg-brand-light">BẢNG GIÁ</a></li>
                <li><a href="#tin-tuc" class="mobile-nav-item block px-3 py-2.5 rounded-lg hover:bg-brand-light">TIN TỨC</a></li>
                <li><a href="#lien-he" class="mobile-nav-item block px-3 py-2.5 rounded-lg hover:bg-brand-light">LIÊN HỆ</a></li>
            </ul>
        </div>
        <div class="p-4 border-t border-slate-200 bg-slate-50 text-xs text-slate-600 space-y-1">
            <p class="font-bold text-brand-primary">QUẢNG CÁO PHƯỚC NHÂN</p>
            <p><i class="fa-solid fa-location-dot text-brand-accent mr-1.5"></i>Đường Vành Đai, Hòa Tiến, Đà Nẵng</p>
            <p><i class="fa-solid fa-phone text-brand-primary mr-1.5"></i>0919.354.117</p>
        </div>
    </aside>

    <!-- ==================== NỘI DUNG CHÍNH ==================== -->
    <main id="trang-chu" class="w-full">

        <!-- ==================== 2 BANNER TỰ TRƯỢT 3 GIÂY (1920x1000 PC / 300x250 MOBILE) ==================== -->
        <section class="pn-container pt-3 pb-4 md:pt-4 md:pb-6">
            <div id="heroSlider" class="hero-slider-box rounded-xl md:rounded-2xl shadow-md border border-slate-200 bg-brand-dark select-none">
                <!-- Track chứa 2 banner có kích thước bằng nhau tuyệt đối -->
                <div id="heroSliderTrack" class="flex w-full h-full transition-transform duration-700 ease-in-out">

                    <!-- BANNER 1: Thiết kế & Thi công Bảng hiệu Chữ nổi, Mặt dựng Alu -->
                    <div class="w-full h-full flex-shrink-0 relative overflow-hidden bg-gradient-to-br from-[#062244] via-[#0B3C74] to-[#13549E]">
                        <!-- Họa tiết hình học nền tạo chiều sâu chuyên nghiệp -->
                        <div class="absolute inset-0 opacity-15 pointer-events-none"
                             style="background-image: radial-gradient(circle at 80% 25%, #F59E0B 0%, transparent 45%), radial-gradient(circle at 15% 85%, #38BDF8 0%, transparent 40%);"></div>

                        <!-- Vùng an toàn chữ cách xa viền banner ở cả 300x250 Mobile và 1920x1000 Desktop -->
                        <div class="relative z-10 w-full h-full flex items-center justify-between px-9 py-6 sm:px-14 sm:py-8 md:px-20 md:py-12 lg:px-28 lg:py-16 gap-6">
                            <div class="w-full md:w-[58%] text-white flex flex-col justify-center">
                                <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-[0.16em] text-amber-300 mb-1.5 md:mb-3">
                                    QUẢNG CÁO PHƯỚC NHÂN • ĐÀ NẴNG
                                </p>
                                <h1 class="text-[17px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-snug md:leading-tight drop-shadow-md mb-2 md:mb-4">
                                    THIẾT KẾ &amp; THI CÔNG BẢNG HIỆU CHUYÊN NGHIỆP
                                </h1>
                                <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-blue-100 leading-relaxed mb-3.5 md:mb-6 max-w-2xl">
                                    Chữ nổi Mica, Inox 304, Ốp mặt dựng Alu bền đẹp chuẩn thẩm mỹ. Khảo sát tận nơi &amp; thiết kế nhanh chóng.
                                </p>
                                <div class="flex items-center gap-2.5 sm:gap-3 flex-wrap">
                                    <a href="#bao-gia-form"
                                       class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-brand-accent hover:bg-red-700 text-white text-[11px] sm:text-xs md:text-sm font-bold shadow-lg transition">
                                        NHẬN BÁO GIÁ NGAY
                                    </a>
                                    <a href="#dich-vu"
                                       class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-xs md:text-sm font-semibold transition">
                                        XEM MẪU BẢNG HIỆU
                                    </a>
                                </div>
                            </div>

                            <!-- Khung ảnh minh họa thực tế chỉ hiển thị từ tablet/PC để mobile 300x250 thoáng chữ hoàn toàn -->
                            <div class="hidden md:grid grid-cols-2 gap-3 lg:gap-4 w-[38%] max-w-lg flex-shrink-0">
                                <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-xl aspect-square bg-slate-900">
                                    <img src="https://drive.google.com/thumbnail?id=1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut&sz=w600"
                                         alt="Chữ nổi mica vàng viền inox"
                                         class="w-full h-full object-cover"
                                         onerror="handleDriveImgError(this, '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut', 'Chu Noi Mica')">
                                </div>
                                <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-xl aspect-square bg-slate-900 translate-y-4">
                                    <img src="https://drive.google.com/thumbnail?id=1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN&sz=w600"
                                         alt="Thi công mặt dựng Alu"
                                         class="w-full h-full object-cover"
                                         onerror="handleDriveImgError(this, '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN', 'Mat Dung Alu')">
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- BANNER 2: Hộp đèn LED, Neon Sign & Màn hình LED Quảng cáo -->
                    <div class="w-full h-full flex-shrink-0 relative overflow-hidden bg-gradient-to-br from-[#0A1F3C] via-[#10386B] to-[#082447]">
                        <div class="absolute inset-0 opacity-20 pointer-events-none"
                             style="background-image: radial-gradient(circle at 20% 25%, #D92D20 0%, transparent 45%), radial-gradient(circle at 85% 80%, #F59E0B 0%, transparent 45%);"></div>

                        <!-- Vùng an toàn chữ cách xa viền banner ở cả 300x250 Mobile và 1920x1000 Desktop -->
                        <div class="relative z-10 w-full h-full flex items-center justify-between px-9 py-6 sm:px-14 sm:py-8 md:px-20 md:py-12 lg:px-28 lg:py-16 gap-6">
                            <div class="w-full md:w-[58%] text-white flex flex-col justify-center">
                                <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-[0.16em] text-amber-300 mb-1.5 md:mb-3">
                                    GIẢI PHÁP ÁNH SÁNG NỔI BẬT THƯƠNG HIỆU
                                </p>
                                <h2 class="text-[17px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-snug md:leading-tight drop-shadow-md mb-2 md:mb-4">
                                    HỘP ĐÈN HÚT NỔI, NEON SIGN &amp; MÀN HÌNH LED
                                </h2>
                                <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-blue-100 leading-relaxed mb-3.5 md:mb-6 max-w-2xl">
                                    Thu hút khách hàng ngày và đêm cho Spa, Quán Cafe, Shop thời trang, Showroom với chi phí trực tiếp tại xưởng.
                                </p>
                                <div class="flex items-center gap-2.5 sm:gap-3 flex-wrap">
                                    <a href="tel:0919354117"
                                       class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-brand-gold hover:bg-amber-600 text-slate-950 text-[11px] sm:text-xs md:text-sm font-extrabold shadow-lg transition">
                                        HOTLINE: 0919.354.117
                                    </a>
                                    <a href="#du-an"
                                       class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-xs md:text-sm font-semibold transition">
                                        XEM DỰ ÁN ĐÃ LÀM
                                    </a>
                                </div>
                            </div>

                            <div class="hidden md:grid grid-cols-2 gap-3 lg:gap-4 w-[38%] max-w-lg flex-shrink-0">
                                <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-xl aspect-square bg-slate-900">
                                    <img src="https://drive.google.com/thumbnail?id=1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z&sz=w600"
                                         alt="Thi công đèn Neon Sign LED"
                                         class="w-full h-full object-cover"
                                         onerror="handleDriveImgError(this, '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z', 'Neon Sign LED')">
                                </div>
                                <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-xl aspect-square bg-slate-900 translate-y-4">
                                    <img src="https://drive.google.com/thumbnail?id=1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk&sz=w600"
                                         alt="Hộp đèn hút nổi mica"
                                         class="w-full h-full object-cover"
                                         onerror="handleDriveImgError(this, '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk', 'Hop Den Mica')">
                                </div>
                            </div>
                        </div>
                    </div>

                </div>

                <!-- Nút điều hướng slider trái/phải gọn gàng sát mép ngoài vùng chữ -->
                <button id="sliderPrev" type="button" aria-label="Banner trước"
                    class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/30 hover:bg-black/55 text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
                </button>
                <button id="sliderNext" type="button" aria-label="Banner tiếp theo"
                    class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/30 hover:bg-black/55 text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
                </button>

                <!-- Dấu chấm chỉ báo slide -->
                <div class="absolute bottom-2 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button type="button" data-slide="0" aria-label="Chuyển banner 1"
                        class="slider-dot w-5 sm:w-7 h-1.5 sm:h-2 rounded-full bg-white transition-all"></button>
                    <button type="button" data-slide="1" aria-label="Chuyển banner 2"
                        class="slider-dot w-2 sm:w-2.5 h-1.5 sm:h-2 rounded-full bg-white/45 transition-all"></button>
                </div>
            </div>
        </section>

        <!-- ==================== GIỚI THIỆU ==================== -->
        <section id="gioi-thieu" class="pn-container py-6 md:py-10">
            <div class="bg-slate-50 border border-slate-200 rounded-2xl p-5 md:p-8">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
                    <div class="lg:col-span-7 space-y-3">
                        <h2 class="text-lg md:text-2xl font-extrabold text-brand-primary uppercase">
                            Về Quảng Cáo Phước Nhân – Đà Nẵng
                        </h2>
                        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                            <strong>Công ty TNHH Thương Mại Dịch Vụ Quảng Cáo Phước Nhân</strong> là xưởng sản xuất và thi công bảng hiệu quảng cáo trực tiếp tại <strong>Đường Vành Đai, Hòa Tiến, Đà Nẵng</strong>. Chúng tôi chuyên gia công chữ nổi Mica, Inox 304, chữ Tôn sơn tĩnh điện, hộp đèn hút nổi, đèn Neon Sign, LED ma trận, màn hình LED và ốp mặt dựng Alu trọn gói cho cửa hàng, showroom, spa, quán cafe và doanh nghiệp.
                        </p>
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 pt-2">
                            <div class="bg-white border border-slate-200 rounded-xl p-3 text-center">
                                <p class="text-base md:text-lg font-extrabold text-brand-primary">100%</p>
                                <p class="text-[11px] text-slate-500">Gia công tại xưởng</p>
                            </div>
                            <div class="bg-white border border-slate-200 rounded-xl p-3 text-center">
                                <p class="text-base md:text-lg font-extrabold text-brand-primary">Miễn phí</p>
                                <p class="text-[11px] text-slate-500">Khảo sát &amp; tư vấn</p>
                            </div>
                            <div class="bg-white border border-slate-200 rounded-xl p-3 text-center">
                                <p class="text-base md:text-lg font-extrabold text-brand-primary">Đúng tiến độ</p>
                                <p class="text-[11px] text-slate-500">Thi công nhanh gọn</p>
                            </div>
                            <div class="bg-white border border-slate-200 rounded-xl p-3 text-center">
                                <p class="text-base md:text-lg font-extrabold text-brand-primary">Bảo hành</p>
                                <p class="text-[11px] text-slate-500">12 – 24 tháng</p>
                            </div>
                        </div>
                    </div>
                    <div class="lg:col-span-5 grid grid-cols-2 gap-3">
                        <div class="rounded-xl overflow-hidden border border-slate-200 aspect-[4/3] bg-white">
                            <img src="https://drive.google.com/thumbnail?id=1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy&sz=w600"
                                 alt="Chữ nổi inox vàng đồng 304 Phước Nhân"
                                 class="w-full h-full object-cover"
                                 onerror="handleDriveImgError(this, '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy', 'Inox 304')">
                        </div>
                        <div class="rounded-xl overflow-hidden border border-slate-200 aspect-[4/3] bg-white">
                            <img src="https://drive.google.com/thumbnail?id=1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc&sz=w600"
                                 alt="Thi công bảng hiệu mặt tiền Phước Nhân"
                                 class="w-full h-full object-cover"
                                 onerror="handleDriveImgError(this, '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc', 'Cong Trinh Thuc Te')">
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== DỊCH VỤ / LOẠI BẢNG HIỆU (CHUẨN FLATSOME) ==================== -->
        <section id="dich-vu" class="pn-container py-6 md:py-8">
            <div class="flatsome-section-title mb-5">
                <h2 class="text-base sm:text-lg md:text-xl font-extrabold text-brand-primary uppercase text-center px-2">
                    Dịch Vụ / Loại Bảng Hiệu
                </h2>
            </div>

            <!-- Thanh lọc danh mục nhỏ gọn, 1 hàng trên PC, cuộn mượt trên mobile -->
            <div class="flex items-center justify-start md:justify-center gap-2 overflow-x-auto pb-3 mb-5">
                <button type="button" data-cat="all"
                    class="service-tab-btn whitespace-nowrap px-3.5 py-2 rounded-lg text-xs font-semibold border transition bg-brand-primary text-white border-brand-primary">
                    Tất cả sản phẩm
                </button>
                <button type="button" data-cat="chu-noi"
                    class="service-tab-btn whitespace-nowrap px-3.5 py-2 rounded-lg text-xs font-semibold border transition bg-white text-slate-700 border-slate-300 hover:border-brand-primary">
                    Bảng hiệu chữ nổi
                </button>
                <button type="button" data-cat="hop-den"
                    class="service-tab-btn whitespace-nowrap px-3.5 py-2 rounded-lg text-xs font-semibold border transition bg-white text-slate-700 border-slate-300 hover:border-brand-primary">
                    Bảng hiệu hộp đèn
                </button>
                <button type="button" data-cat="led"
                    class="service-tab-btn whitespace-nowrap px-3.5 py-2 rounded-lg text-xs font-semibold border transition bg-white text-slate-700 border-slate-300 hover:border-brand-primary">
                    Đèn LED &amp; Điện tử
                </button>
                <button type="button" data-cat="mat-dung"
                    class="service-tab-btn whitespace-nowrap px-3.5 py-2 rounded-lg text-xs font-semibold border transition bg-white text-slate-700 border-slate-300 hover:border-brand-primary">
                    Mặt dựng &amp; Nội ngoại thất
                </button>
                <button type="button" data-cat="nganh-nghe"
                    class="service-tab-btn whitespace-nowrap px-3.5 py-2 rounded-lg text-xs font-semibold border transition bg-white text-slate-700 border-slate-300 hover:border-brand-primary">
                    Dịch vụ theo ngành nghề
                </button>
            </div>

            <!-- Kết quả tìm kiếm (chỉ hiển thị khi người dùng nhập từ khóa tìm kiếm) -->
            <div id="searchStatusBanner" class="hidden mb-5 p-3 rounded-xl bg-brand-light border border-brand-primary/20 flex items-center justify-between text-xs sm:text-sm">
                <span id="searchStatusText" class="text-brand-primary font-medium"></span>
                <button id="clearSearchBtn" type="button" class="text-brand-accent font-semibold hover:underline">Xóa bộ lọc</button>
            </div>

            <!-- Khối hiển thị sản phẩm phân nhóm rõ ràng (2 cột trên điện thoại, 4 cột trên máy tính) -->
            <div id="serviceSectionsContainer" class="space-y-9"></div>
        </section>

        <!-- ==================== DỰ ÁN ĐÃ LÀM ==================== -->
        <section id="du-an" class="pn-container py-6 md:py-10">
            <div class="flatsome-section-title mb-6">
                <h2 class="text-base sm:text-lg md:text-xl font-extrabold text-brand-primary uppercase text-center px-2">
                    Dự Án Đã Làm
                </h2>
            </div>

            <div id="projectsGrid" class="grid grid-cols-2 lg:grid-cols-4 gap-3 md:gap-5"></div>
        </section>

        <!-- ==================== BẢNG GIÁ THAM KHẢO ==================== -->
        <section id="bang-gia" class="pn-container py-6 md:py-10">
            <div class="flatsome-section-title mb-6">
                <h2 class="text-base sm:text-lg md:text-xl font-extrabold text-brand-primary uppercase text-center px-2">
                    Bảng Giá Tham Khảo
                </h2>
            </div>

            <div class="bg-white border border-slate-200 rounded-2xl overflow-hidden shadow-sm">
                <div class="overflow-x-auto">
                    <table class="w-full text-left border-collapse min-w-[560px]">
                        <thead>
                            <tr class="bg-brand-primary text-white text-xs md:text-sm">
                                <th class="py-3.5 px-4 font-semibold">Hạng mục thi công</th>
                                <th class="py-3.5 px-4 font-semibold">Quy cách / Vật liệu tiêu chuẩn</th>
                                <th class="py-3.5 px-4 font-semibold text-right">Đơn giá tham khảo</th>
                                <th class="py-3.5 px-4 font-semibold text-center">Tư vấn</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-slate-200 text-xs md:text-sm text-slate-700">
                            <tr class="hover:bg-slate-50">
                                <td class="py-3 px-4 font-semibold text-slate-900">Bảng hiệu chữ nổi Mica / Inox 304</td>
                                <td class="py-3 px-4">Mica Đài Loan 2-3mm, viền Inox 304 chống gỉ, tùy chọn LED âm</td>
                                <td class="py-3 px-4 text-right font-bold text-brand-accent whitespace-nowrap">850.000₫ – 2.800.000₫/m²</td>
                                <td class="py-3 px-4 text-center"><a href="#bao-gia-form" class="text-brand-primary font-semibold hover:underline">Báo giá</a></td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-3 px-4 font-semibold text-slate-900">Hộp đèn Hiflex / Hộp đèn Mica hút nổi</td>
                                <td class="py-3 px-4">Khung sắt mạ kẽm, mặt bạt Hiflex xuyên sáng hoặc Mica hút nổi 2 mặt</td>
                                <td class="py-3 px-4 text-right font-bold text-brand-accent whitespace-nowrap">550.000₫ – 1.450.000₫</td>
                                <td class="py-3 px-4 text-center"><a href="#bao-gia-form" class="text-brand-primary font-semibold hover:underline">Báo giá</a></td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-3 px-4 font-semibold text-slate-900">Ốp mặt dựng Alu (Aluminium)</td>
                                <td class="py-3 px-4">Tấm Alu Alcorest / Triều Chen ngoài trời 3mm, khung xương sắt hộp</td>
                                <td class="py-3 px-4 text-right font-bold text-brand-accent whitespace-nowrap">580.000₫ – 850.000₫/m²</td>
                                <td class="py-3 px-4 text-center"><a href="#bao-gia-form" class="text-brand-primary font-semibold hover:underline">Báo giá</a></td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-3 px-4 font-semibold text-slate-900">Biển LED ma trận / Đèn LED Neon Sign</td>
                                <td class="py-3 px-4">Module LED P10/P5 ngoài trời hoặc dây Silicon Neon Flex uốn chữ nghệ thuật</td>
                                <td class="py-3 px-4 text-right font-bold text-brand-accent whitespace-nowrap">1.200.000₫ – 6.500.000₫/m²</td>
                                <td class="py-3 px-4 text-center"><a href="#bao-gia-form" class="text-brand-primary font-semibold hover:underline">Báo giá</a></td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-3 px-4 font-semibold text-slate-900">Vách ngăn CNC / Tranh dán tường 3D</td>
                                <td class="py-3 px-4">Cắt CNC nhựa PVC/Gỗ MDF phủ sơn, tranh in UV sắc nét bền màu</td>
                                <td class="py-3 px-4 text-right font-bold text-brand-accent whitespace-nowrap">320.000₫ – 1.100.000₫/m²</td>
                                <td class="py-3 px-4 text-center"><a href="#bao-gia-form" class="text-brand-primary font-semibold hover:underline">Báo giá</a></td>
                            </tr>
                        </tbody>
                    </table>
                </div>
                <div class="bg-slate-50 px-4 py-3 text-[11px] md:text-xs text-slate-500 border-t border-slate-200">
                    * Lưu ý: Đơn giá thực tế phụ thuộc vào kích thước, độ cao lắp đặt và quy cách vật liệu. Liên hệ <strong>0919.354.117</strong> để được khảo sát và báo giá chính xác miễn phí.
                </div>
            </div>
        </section>

        <!-- ==================== DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ ==================== -->
        <section id="tin-tuc" class="pn-container py-6 md:py-10">
            <div class="flatsome-section-title mb-5">
                <h2 class="text-base sm:text-lg md:text-xl font-extrabold text-brand-primary uppercase text-center px-2">
                    Tin Tức &amp; Kinh Nghiệm Làm Bảng Hiệu
                </h2>
            </div>

            <!-- Danh mục bài viết nhỏ gọn -->
            <div class="flex items-center justify-start md:justify-center gap-2 overflow-x-auto pb-3 mb-5">
                <button type="button" data-post-cat="all"
                    class="post-tab-btn whitespace-nowrap px-3.5 py-1.5 rounded-lg text-xs font-semibold border bg-brand-primary text-white border-brand-primary transition">
                    Tất cả bài viết
                </button>
                <button type="button" data-post-cat="kinh-nghiem"
                    class="post-tab-btn whitespace-nowrap px-3.5 py-1.5 rounded-lg text-xs font-semibold border bg-white text-slate-700 border-slate-300 hover:border-brand-primary transition">
                    Kinh nghiệm chọn bảng hiệu
                </button>
                <button type="button" data-post-cat="vat-lieu"
                    class="post-tab-btn whitespace-nowrap px-3.5 py-1.5 rounded-lg text-xs font-semibold border bg-white text-slate-700 border-slate-300 hover:border-brand-primary transition">
                    Tư vấn vật liệu
                </button>
                <button type="button" data-post-cat="xu-huong"
                    class="post-tab-btn whitespace-nowrap px-3.5 py-1.5 rounded-lg text-xs font-semibold border bg-white text-slate-700 border-slate-300 hover:border-brand-primary transition">
                    Xu hướng thiết kế
                </button>
            </div>

            <div id="postsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 md:gap-5"></div>
        </section>

        <!-- ==================== FORM YÊU CẦU VÀ BÁO GIÁ TRANG CHỦ ==================== -->
        <section id="bao-gia-form" class="pn-container py-6 md:py-10">
            <div class="bg-brand-light border border-brand-primary/15 rounded-2xl p-5 md:p-8">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
                    <div class="lg:col-span-5 space-y-3">
                        <h2 class="text-lg md:text-2xl font-extrabold text-brand-primary uppercase">
                            Gửi Yêu Cầu &amp; Nhận Báo Giá Nhanh
                        </h2>
                        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                            Quý khách cần tư vấn thiết kế, khảo sát mặt bằng hoặc báo giá chi tiết các hạng mục bảng hiệu quảng cáo tại Đà Nẵng và khu vực lân cận? Vui lòng để lại thông tin, kỹ thuật viên <strong>Quảng Cáo Phước Nhân</strong> sẽ liên hệ lại ngay.
                        </p>
                        <div class="space-y-2.5 pt-2 text-xs sm:text-sm text-slate-700">
                            <p class="flex items-start gap-2.5">
                                <i class="fa-solid fa-location-dot text-brand-accent mt-1"></i>
                                <span><strong>Địa chỉ xưởng:</strong> Đường Vành Đai, Hòa Tiến, Đà Nẵng</span>
                            </p>
                            <p class="flex items-center gap-2.5">
                                <i class="fa-solid fa-phone text-brand-primary"></i>
                                <span><strong>Hotline / Zalo:</strong> <a href="tel:0919354117" class="font-bold text-brand-primary hover:underline">0919.354.117</a></span>
                            </p>
                            <p class="flex items-center gap-2.5">
                                <i class="fa-solid fa-globe text-brand-primary"></i>
                                <span><strong>Website:</strong> quangcaophuocnhan.com</span>
                            </p>
                        </div>
                    </div>

                    <form id="quoteRequestForm" class="lg:col-span-7 bg-white rounded-xl border border-slate-200 p-4 md:p-6 shadow-sm space-y-3.5">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                            <div>
                                <label for="qName" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                                <input id="qName" type="text" required placeholder="Nhập họ tên của bạn"
                                    class="w-full h-10 px-3 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                            </div>
                            <div>
                                <label for="qPhone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                                <input id="qPhone" type="tel" required placeholder="Ví dụ: 0919.xxx.xxx"
                                    class="w-full h-10 px-3 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                            <div>
                                <label for="qService" class="block text-xs font-semibold text-slate-700 mb-1">Loại bảng hiệu quan tâm</label>
                                <select id="qService"
                                    class="w-full h-10 px-3 text-xs sm:text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                                    <option value="Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)">Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)</option>
                                    <option value="Bảng hiệu hộp đèn (Hiflex / Mica hút nổi / Siêu mỏng / LED vẫy)">Bảng hiệu hộp đèn (Hiflex / Mica hút nổi / LED vẫy)</option>
                                    <option value="Bảng hiệu đèn LED & Điện tử (LED ma trận / Neon Sign / Màn hình LED)">Bảng hiệu đèn LED &amp; Điện tử</option>
                                    <option value="Ốp mặt dựng Alu / Vách ngăn CNC / Tranh 3D">Ốp mặt dựng Alu / Vách ngăn CNC / Tranh 3D</option>
                                    <option value="Trọn gói bảng hiệu Spa / Cafe / Shop / Công ty">Trọn gói bảng hiệu Spa / Cafe / Shop / Công ty</option>
                                </select>
                            </div>
                            <div>
                                <label for="qSize" class="block text-xs font-semibold text-slate-700 mb-1">Kích thước dự kiến (nếu có)</label>
                                <input id="qSize" type="text" placeholder="Ví dụ: Ngang 4m x Cao 1.2m"
                                    class="w-full h-10 px-3 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                            </div>
                        </div>

                        <div>
                            <label for="qNote" class="block text-xs font-semibold text-slate-700 mb-1">Yêu cầu chi tiết</label>
                            <textarea id="qNote" rows="3" placeholder="Mô tả địa chỉ thi công, ý tưởng thiết kế hoặc yêu cầu khác..."
                                class="w-full p-3 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary"></textarea>
                        </div>

                        <button type="submit"
                            class="w-full sm:w-auto px-6 py-2.5 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs sm:text-sm font-bold uppercase tracking-wide transition shadow-sm">
                            Gửi yêu cầu báo giá
                        </button>
                    </form>
                </div>
            </div>
        </section>

        <!-- ==================== BẢN ĐỒ GOOGLE MAPS & FANPAGE NGAY TRÊN TRANG CHỦ ==================== -->
        <section id="lien-he" class="pn-container py-6 md:py-10">
            <div class="flatsome-section-title mb-6">
                <h2 class="text-base sm:text-lg md:text-xl font-extrabold text-brand-primary uppercase text-center px-2">
                    Bản Đồ Chỉ Đường &amp; Fanpage Facebook
                </h2>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 md:gap-6">
                <!-- Google Maps thực tế: Đường Vành Đai, Hòa Tiến, Đà Nẵng -->
                <div class="lg:col-span-7 bg-white border border-slate-200 rounded-2xl overflow-hidden shadow-sm flex flex-col">
                    <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 flex items-center justify-between gap-2">
                        <div class="min-w-0">
                            <h3 class="text-xs sm:text-sm font-bold text-brand-primary truncate">Vị trí Quảng Cáo Phước Nhân</h3>
                            <p class="text-[11px] text-slate-500 truncate">Đường Vành Đai, Hòa Tiến, Đà Nẵng</p>
                        </div>
                        <a href="https://www.google.com/maps/search/?api=1&query=%C4%90%C6%B0%E1%BB%9Dng+V%C3%A0nh+%C4%90ai,+H%C3%B2a+Ti%E1%BA%BFn,+%C4%90%C3%A0+N%E1%BA%B5ng"
                           target="_blank" rel="noopener noreferrer"
                           class="whitespace-nowrap text-[11px] sm:text-xs font-semibold text-brand-primary hover:underline">
                            Mở Google Maps <i class="fa-solid fa-arrow-up-right-from-square ml-1"></i>
                        </a>
                    </div>
                    <div class="w-full h-[300px] sm:h-[340px] bg-slate-100">
                        <iframe
                            title="Bản đồ Quảng Cáo Phước Nhân - Đường Vành Đai, Hòa Tiến, Đà Nẵng"
                            src="https://maps.google.com/maps?q=%C4%90%C6%B0%E1%BB%9Dng%20V%C3%A0nh%20%C4%90ai,%20H%C3%B2a%20Ti%E1%BA%BFn,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=15&ie=UTF8&iwloc=&output=embed"
                            class="w-full h-full border-0"
                            loading="lazy"
                            referrerpolicy="no-referrer-when-downgrade">
                        </iframe>
                    </div>
                </div>

                <!-- Fanpage Facebook hiển thị ngay ngoài trang chủ -->
                <div class="lg:col-span-5 bg-white border border-slate-200 rounded-2xl overflow-hidden shadow-sm flex flex-col justify-between">
                    <div>
                        <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 flex items-center justify-between">
                            <h3 class="text-xs sm:text-sm font-bold text-brand-primary flex items-center gap-2">
                                <i class="fa-brands fa-facebook text-[#1877F2] text-base"></i>
                                Fanpage Quảng Cáo Phước Nhân
                            </h3>
                            <a href="https://www.facebook.com/" target="_blank" rel="noopener noreferrer"
                               class="text-[11px] font-semibold text-[#1877F2] hover:underline">Theo dõi trang</a>
                        </div>

                        <!-- Khung giao diện Fanpage Facebook chuẩn đẹp, tương thích mọi trình duyệt -->
                        <div class="p-4">
                            <div class="rounded-xl border border-slate-200 overflow-hidden bg-white">
                                <!-- Ảnh bìa Fanpage -->
                                <div class="relative h-28 bg-gradient-to-r from-brand-dark to-brand-primary p-3 flex items-end">
                                    <div class="flex items-center gap-3">
                                        <div class="w-14 h-14 rounded-lg bg-white p-1 border-2 border-white shadow-md flex-shrink-0 flex items-center justify-center">
                                            <img src="https://drive.google.com/thumbnail?id=1pXTo4MXI82HkdQKqdiZH9Q3HqFXVlQnN&sz=w400"
                                                 alt="Fanpage Quảng Cáo Phước Nhân"
                                                 class="w-full h-full object-contain"
                                                 onerror="handleDriveImgError(this, '1pXTo4MXI82HkdQKqdiZH9Q3HqFXVlQnN', 'PN')">
                                        </div>
                                        <div class="text-white min-w-0">
                                            <p class="text-sm font-bold leading-tight truncate">Quảng Cáo Phước Nhân</p>
                                            <p class="text-[11px] text-blue-100">Thi công bảng hiệu Đà Nẵng • 0919.354.117</p>
                                        </div>
                                    </div>
                                </div>

                                <!-- Nút tương tác Fanpage -->
                                <div class="p-3 bg-slate-50 border-b border-slate-200 flex items-center justify-between gap-2">
                                    <a href="https://www.facebook.com/" target="_blank" rel="noopener noreferrer"
                                       class="flex-1 inline-flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-semibold transition">
                                        <i class="fa-solid fa-thumbs-up"></i> Thích Trang
                                    </a>
                                    <a href="https://zalo.me/0919354117" target="_blank" rel="noopener noreferrer"
                                       class="flex-1 inline-flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-white border border-slate-300 hover:bg-slate-100 text-slate-700 text-xs font-semibold transition">
                                        <i class="fa-brands fa-facebook-messenger text-[#1877F2]"></i> Nhắn Tin
                                    </a>
                                </div>

                                <!-- Bài đăng công trình mới nhất trên Fanpage -->
                                <div class="p-3 space-y-2.5">
                                    <p class="text-xs text-slate-600 leading-relaxed">
                                        Cập nhật liên tục các công trình chữ nổi Mica, Inox, mặt dựng Alu, hộp đèn hút nổi mới hoàn thiện tại Hòa Tiến, Cẩm Lệ, Hải Châu, Đà Nẵng.
                                    </p>
                                    <div class="grid grid-cols-3 gap-1.5">
                                        <img src="https://drive.google.com/thumbnail?id=1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc&sz=w400"
                                             alt="Công trình Quán sữa chua cô Tây"
                                             class="w-full aspect-square object-cover rounded-md"
                                             onerror="handleDriveImgError(this, '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc', 'Du An 1')">
                                        <img src="https://drive.google.com/thumbnail?id=1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6&sz=w400"
                                             alt="Backdrop quầy lễ tân"
                                             class="w-full aspect-square object-cover rounded-md"
                                             onerror="handleDriveImgError(this, '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6', 'Du An 2')">
                                        <img src="https://drive.google.com/thumbnail?id=1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e&sz=w400"
                                             alt="Chữ nổi nghệ thuật"
                                             class="w-full aspect-square object-cover rounded-md"
                                             onerror="handleDriveImgError(this, '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e', 'Du An 3')">
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
    <footer class="bg-brand-dark text-blue-100 mt-8 w-full">
        <div class="pn-container py-10">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-7">
                <!-- Cột 1: Thông tin doanh nghiệp -->
                <div class="space-y-3">
                    <div class="inline-flex items-center gap-2.5 bg-white px-3 py-1.5 rounded-lg">
                        <img src="https://drive.google.com/thumbnail?id=1pXTo4MXI82HkdQKqdiZH9Q3HqFXVlQnN&sz=w400"
                             alt="Logo Quảng Cáo Phước Nhân"
                             class="h-8 w-auto object-contain"
                             onerror="handleDriveImgError(this, '1pXTo4MXI82HkdQKqdiZH9Q3HqFXVlQnN', 'PHUOC NHAN')">
                        <span class="text-xs font-extrabold text-brand-primary uppercase">Phước Nhân</span>
                    </div>
                    <p class="text-xs leading-relaxed text-blue-100/90">
                        Công Ty TNHH Thương Mại Dịch Vụ Quảng Cáo Phước Nhân – Chuyên thiết kế, gia công và thi công trọn gói bảng hiệu quảng cáo uy tín tại Đà Nẵng.
                    </p>
                    <ul class="space-y-1.5 text-xs">
                        <li><i class="fa-solid fa-location-dot text-brand-gold w-4"></i> Đường Vành Đai, Hòa Tiến, Đà Nẵng</li>
                        <li><i class="fa-solid fa-phone text-brand-gold w-4"></i> <a href="tel:0919354117" class="hover:text-white font-semibold">0919.354.117</a></li>
                        <li><i class="fa-solid fa-globe text-brand-gold w-4"></i> quangcaophuocnhan.com</li>
                    </ul>
                </div>

                <!-- Cột 2: Dịch vụ chính -->
                <div>
                    <h4 class="text-xs font-bold uppercase tracking-wider text-white pb-2 mb-3 border-b border-white/15">
                        Dịch vụ bảng hiệu
                    </h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#cat-chu-noi" onclick="filterServiceTab('chu-noi')" class="hover:text-white transition">Bảng hiệu chữ nổi Mica, Inox, Alu</a></li>
                        <li><a href="#cat-hop-den" onclick="filterServiceTab('hop-den')" class="hover:text-white transition">Bảng hiệu hộp đèn Hiflex, Mica hút nổi</a></li>
                        <li><a href="#cat-led" onclick="filterServiceTab('led')" class="hover:text-white transition">Biển LED ma trận, Neon Sign, Màn hình LED</a></li>
                        <li><a href="#cat-mat-dung" onclick="filterServiceTab('mat-dung')" class="hover:text-white transition">Ốp mặt dựng Alu, Vách ngăn CNC</a></li>
                        <li><a href="#cat-nganh-nghe" onclick="filterServiceTab('nganh-nghe')" class="hover:text-white transition">Bảng hiệu Spa, Cafe, Shop, Công ty</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Danh mục nhanh -->
                <div>
                    <h4 class="text-xs font-bold uppercase tracking-wider text-white pb-2 mb-3 border-b border-white/15">
                        Liên kết nhanh
                    </h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#trang-chu" class="hover:text-white transition">Trang chủ</a></li>
                        <li><a href="#gioi-thieu" class="hover:text-white transition">Giới thiệu Quảng Cáo Phước Nhân</a></li>
                        <li><a href="#du-an" class="hover:text-white transition">Dự án đã thi công</a></li>
                        <li><a href="#bang-gia" class="hover:text-white transition">Bảng giá tham khảo</a></li>
                        <li><a href="#tin-tuc" class="hover:text-white transition">Tin tức &amp; Tư vấn</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Cam kết dịch vụ -->
                <div>
                    <h4 class="text-xs font-bold uppercase tracking-wider text-white pb-2 mb-3 border-b border-white/15">
                        Hỗ trợ khách hàng
                    </h4>
                    <ul class="space-y-2 text-xs text-blue-100/90">
                        <li>• Thời gian làm việc: 07:30 – 18:00 (Thứ 2 – Thứ 7)</li>
                        <li>• Hỗ trợ khảo sát &amp; đo đạc tận nơi tại Đà Nẵng</li>
                        <li>• Lên bản vẽ 2D/3D duyệt mẫu trước khi sản xuất</li>
                        <li>• Bảo hành điện LED &amp; kết cấu rõ ràng</li>
                    </ul>
                </div>
            </div>
        </div>
        <div class="border-t border-white/10 py-3.5 text-center text-[11px] sm:text-xs text-blue-200/80 px-3">
            © 2026 Quảng Cáo Phước Nhân (quangcaophuocnhan.com). Thiết kế chuẩn giao diện Flatsome.
        </div>
    </footer>

    <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE) ==================== -->
    <div class="fixed right-3 bottom-4 sm:right-4 sm:bottom-5 z-40 flex flex-col items-end gap-2.5">
        <!-- Nút Zalo -->
        <a href="https://zalo.me/0919354117" target="_blank" rel="noopener noreferrer" aria-label="Chat Zalo 0919.354.117"
           class="group flex items-center gap-2 bg-[#0068FF] hover:bg-blue-700 text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition">
            <span class="w-6 h-6 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] flex items-center justify-center flex-shrink-0">Zalo</span>
            <span class="hidden sm:inline text-xs font-bold pr-1">Chat Zalo</span>
        </a>

        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/" target="_blank" rel="noopener noreferrer" aria-label="Facebook Quảng Cáo Phước Nhân"
           class="group flex items-center gap-2 bg-[#1877F2] hover:bg-blue-800 text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition">
            <span class="w-6 h-6 rounded-full bg-white text-[#1877F2] flex items-center justify-center flex-shrink-0">
                <i class="fa-brands fa-facebook-f text-xs"></i>
            </span>
            <span class="hidden sm:inline text-xs font-bold pr-1">Facebook</span>
        </a>

        <!-- Nút Hotline -->
        <a href="tel:0919354117" aria-label="Gọi Hotline 0919.354.117"
           class="hotline-pulse flex items-center gap-2 bg-brand-accent hover:bg-red-700 text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition">
            <span class="w-6 h-6 rounded-full bg-white text-brand-accent flex items-center justify-center flex-shrink-0">
                <i class="fa-solid fa-phone-volume text-xs"></i>
            </span>
            <span class="hidden sm:inline text-xs font-bold pr-1">0919.354.117</span>
        </a>
    </div>

    <!-- ==================== DRAWER GIỎ HÀNG FLATSOME ==================== -->
    <div id="cartOverlay" class="fixed inset-0 bg-slate-900/50 z-50 hidden"></div>
    <aside id="cartDrawer" class="fixed top-0 right-0 bottom-0 w-[90%] max-w-sm bg-white z-50 transform translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
        <div class="flex items-center justify-between p-4 border-b border-slate-200">
            <h3 class="text-sm font-bold uppercase text-brand-primary">Giỏ hàng báo giá</h3>
            <button id="cartCloseBtn" type="button" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-full hover:bg-slate-100 flex items-center justify-center text-slate-600">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <div id="cartItemsList" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
        <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="text-slate-600 font-medium">Tạm tính:</span>
                <span id="cartTotalPrice" class="font-extrabold text-brand-accent">0₫</span>
            </div>
            <button id="cartCheckoutBtn" type="button"
                class="w-full py-2.5 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs font-bold uppercase transition">
                Gửi danh sách yêu cầu báo giá
            </button>
        </div>
    </aside>

    <!-- ==================== MODAL XEM CHI TIẾT SẢN PHẨM / BÀI VIẾT ==================== -->
    <div id="detailModal" class="fixed inset-0 bg-slate-900/60 z-50 hidden items-center justify-center p-3 sm:p-4">
        <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button id="detailModalClose" type="button" aria-label="Đóng cửa sổ"
                class="absolute top-3 right-3 z-10 w-9 h-9 rounded-full bg-white/90 hover:bg-slate-100 border border-slate-200 flex items-center justify-center text-slate-700">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="detailModalBody" class="p-5 sm:p-6"></div>
        </div>
    </div>

    <!-- ==================== HỘP THÔNG BÁO (THAY THẾ ALERT) ==================== -->
    <div id="toastBox" class="fixed top-20 left-1/2 -translate-x-1/2 z-50 hidden bg-slate-900 text-white text-xs sm:text-sm font-medium px-4 py-2.5 rounded-xl shadow-xl max-w-[92%] text-center"></div>

    <!-- ==================== JAVASCRIPT LOGIC ==================== -->
    <script>
        /**
         * Hàm hỗ trợ tải ảnh từ Google Drive với chuỗi dự phòng tự động:
         * 1) drive.google.com/thumbnail?id=...&sz=w1000
         * 2) lh3.googleusercontent.com/d/...
         * 3) placehold.co nếu liên kết bị chặn quyền truy cập
         */
        function getDriveImgUrl(id, size = 800) {
            return `https://drive.google.com/thumbnail?id=${id}&sz=w${size}`;
        }

        function handleDriveImgError(imgEl, fileId, fallbackLabel) {
            try {
                const attempt = parseInt(imgEl.dataset.retry || '0', 10);
                if (attempt === 0) {
                    imgEl.dataset.retry = '1';
                    imgEl.src = `https://lh3.googleusercontent.com/d/${fileId}`;
                } else if (attempt === 1) {
                    imgEl.dataset.retry = '2';
                    imgEl.src = `https://placehold.co/600x600/0B3C74/FFFFFF?text=${encodeURIComponent(fallbackLabel || 'Quang Cao Phuoc Nhan')}`;
                }
            } catch (e) {
                console.error('Lỗi tải ảnh dự phòng:', e);
            }
        }

        /* Định dạng tiền tệ chuẩn Flatsome Việt Nam */
        function formatVND(amount) {
            return new Intl.NumberFormat('vi-VN').format(amount) + '₫';
        }

        /* Hiển thị thông báo nhanh thân thiện thay cho alert() */
        let toastTimer = null;
        function showToast(message) {
            const box = document.getElementById('toastBox');
            if (!box) return;
            box.textContent = message;
            box.classList.remove('hidden');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                box.classList.add('hidden');
            }, 3200);
        }

        /* ==================== DỮ LIỆU DANH MỤC & SẢN PHẨM CHÍNH XÁC TỪ YÊU CẦU ==================== */
        const serviceCategories = [
            {
                id: 'chu-noi',
                anchor: 'cat-chu-noi',
                title: 'Bảng hiệu chữ nổi',
                products: [
                    {
                        id: 'cn-1',
                        subCategory: 'Chữ nổi Mica (có đèn / không đèn)',
                        name: 'Chữ nổi mica vàng, viền inox vàng gương',
                        driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                        originalPrice: 1850000,
                        salePrice: 1590000,
                        unit: '/m²',
                        desc: 'Mặt chữ Mica vàng Đài Loan xuyên sáng đẹp, hông uốn viền Inox vàng gương 304 sang trọng, tùy chọn gắn LED module hắt sáng mặt hoặc không đèn.'
                    },
                    {
                        id: 'cn-2',
                        subCategory: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
                        name: 'Chữ nổi inox vàng đồng 304',
                        driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
                        originalPrice: 2800000,
                        salePrice: 2450000,
                        unit: '/m²',
                        desc: 'Gia công từ tấm Inox 304 vàng đồng cao cấp chống gỉ sét ngoài trời, cắt laser sắc nét, hàn chân nổi tạo khối đẳng cấp cho mặt tiền công ty, showroom.'
                    },
                    {
                        id: 'cn-3',
                        subCategory: 'Chữ nổi Tôn sơn tĩnh điện',
                        name: 'Chữ Tôn Sơn Tĩnh Điện',
                        driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
                        originalPrice: 1500000,
                        salePrice: 1290000,
                        unit: '/m²',
                        desc: 'Chữ nổi làm bằng tôn kẽm dày uốn nổi chắc chắn, sơn tĩnh điện bền màu theo mã màu thương hiệu, thích hợp cho bộ chữ kích thước lớn lắp trên nóc tòa nhà, nhà xưởng.'
                    },
                    {
                        id: 'cn-4',
                        subCategory: 'Chữ nổi Alu',
                        name: 'Chữ nổi Alu',
                        driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
                        originalPrice: 1200000,
                        salePrice: 980000,
                        unit: '/m²',
                        desc: 'Chữ nổi Aluminium nhẹ, chịu nắng mưa tốt, đa dạng màu sắc (gương vàng, đen bóng, đỏ, xanh dương), tối ưu chi phí cho bảng hiệu cửa hàng.'
                    }
                ]
            },
            {
                id: 'hop-den',
                anchor: 'cat-hop-den',
                title: 'Bảng hiệu hộp đèn',
                products: [
                    {
                        id: 'hd-1',
                        subCategory: 'Hộp đèn bạt Hiflex / bạt 3M',
                        name: 'Hộp đèn in bạt Hiflex',
                        driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
                        originalPrice: 750000,
                        salePrice: 620000,
                        unit: '/m²',
                        desc: 'Khung sắt hộp mạ kẽm chắc chắn, căng bạt Hiflex xuyên sáng in kỹ thuật số sắc nét (hoặc nâng cấp bạt 3M), chiếu sáng bằng hệ đèn LED tiết kiệm điện.'
                    },
                    {
                        id: 'hd-2',
                        subCategory: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
                        name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
                        driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                        originalPrice: 1150000,
                        salePrice: 950000,
                        unit: '/bộ',
                        desc: 'Hộp đèn Mica hút nổi 2 mặt kích thước 40cm x 60cm, khung nhôm định hình sơn tĩnh điện, in UV hoặc dán decal xuyên sáng đẹp mắt cho mặt tiền kinh doanh.'
                    },
                    {
                        id: 'hd-3',
                        subCategory: 'Hộp đèn siêu mỏng (tranh điện)',
                        name: 'Hộp đèn siêu mỏng',
                        driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
                        originalPrice: 1450000,
                        salePrice: 1250000,
                        unit: '/bộ',
                        desc: 'Tranh điện khung nhôm nắp bật hoặc nắp hít nam châm siêu mỏng, tấm dẫn sáng đều đẹp, dễ dàng thay đổi nội dung menu quán cafe, trà sữa, spa.'
                    },
                    {
                        id: 'hd-4',
                        subCategory: 'Hộp đèn LED vẫy',
                        name: 'Hộp Đèn LED Vẫy',
                        driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
                        originalPrice: 1650000,
                        salePrice: 1390000,
                        unit: '/bộ',
                        desc: 'Biển LED vẫy 2 mặt lập trình hiệu ứng nhấp nháy nổi bật, thu hút người đi đường từ hai chiều, chống nước tốt khi lắp ngoài trời.'
                    }
                ]
            },
            {
                id: 'led',
                anchor: 'cat-led',
                title: 'Bảng hiệu đèn LED & Điện tử',
                products: [
                    {
                        id: 'led-1',
                        subCategory: 'Bảng hiệu LED ma trận (chạy chữ)',
                        name: 'Biển LED ma trận',
                        driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
                        originalPrice: 3200000,
                        salePrice: 2790000,
                        unit: '/m²',
                        desc: 'Bảng LED ma trận chạy chữ đổi nội dung dễ dàng qua điện thoại/Wi-Fi, độ sáng cao hiển thị rõ cả ban ngày lẫn ban đêm.'
                    },
                    {
                        id: 'led-2',
                        subCategory: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
                        name: 'Thi công đèn Neon Sign LED',
                        driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
                        originalPrice: 1800000,
                        salePrice: 1490000,
                        unit: '/bộ',
                        desc: 'Uốn chữ và biểu tượng nghệ thuật bằng dây LED Neon Flex 12V an toàn, không nóng, gắn trên nền Mica trong suốt tạo góc check-in ấn tượng.'
                    },
                    {
                        id: 'led-3',
                        subCategory: 'Màn hình LED quảng cáo',
                        name: 'Màn hình LED quảng cáo',
                        driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
                        originalPrice: 14500000,
                        salePrice: 12900000,
                        unit: '/m²',
                        desc: 'Thi công màn hình LED Full Color trong nhà và ngoài trời (P3, P4, P5...) trình chiếu video, hình ảnh quảng cáo sống động độ phân giải cao.'
                    }
                ]
            },
            {
                id: 'mat-dung',
                anchor: 'cat-mat-dung',
                title: 'Mặt dựng & Trang trí nội ngoại thất',
                products: [
                    {
                        id: 'md-1',
                        subCategory: 'Ốp mặt dựng Alu (Aluminium)',
                        name: 'Thi công tấm Alu',
                        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                        originalPrice: 780000,
                        salePrice: 650000,
                        unit: '/m²',
                        desc: 'Thi công ốp mặt dựng tấm Alu ngoài trời phẳng đẹp, kết cấu khung xương sắt hộp mạ kẽm chắc chắn, chống thấm và tạo diện mạo hiện đại.'
                    },
                    {
                        id: 'md-2',
                        subCategory: 'Vách ngăn CNC / Cắt khắc Laser',
                        name: 'Vách ngăn CNC',
                        driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
                        originalPrice: 1100000,
                        salePrice: 920000,
                        unit: '/m²',
                        desc: 'Cắt CNC hoa văn sắc nét trên gỗ MDF, nhựa PVC Foam hoặc Alu giúp ngăn không gian tinh tế cho văn phòng, nhà ở, spa và showroom.'
                    },
                    {
                        id: 'md-3',
                        subCategory: 'Tranh dán tường, decal kính văn phòng',
                        name: 'Tranh Dán Tường 3D',
                        driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
                        originalPrice: 450000,
                        salePrice: 360000,
                        unit: '/m²',
                        desc: 'In tranh dán tường 3D chất liệu vải lụa kim sa, decal mờ dán kính văn phòng sắc nét, bền màu và thi công hoàn thiện sạch đẹp.'
                    }
                ]
            },
            {
                id: 'nganh-nghe',
                anchor: 'cat-nganh-nghe',
                title: 'Dịch vụ theo ngành nghề',
                products: [
                    {
                        id: 'nn-1',
                        subCategory: 'Bảng hiệu Spa / Thẩm mỹ viện',
                        name: 'Bảng Quảng Cáo Spa',
                        driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
                        originalPrice: 5500000,
                        salePrice: 4850000,
                        unit: '/trọn gói',
                        desc: 'Thiết kế sang trọng theo phong cách thẩm mỹ viện với nền Alu/lam sóng kết hợp chữ nổi Inox vàng gương, đèn LED hắt chân tinh tế.'
                    },
                    {
                        id: 'nn-2',
                        subCategory: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
                        name: 'Bảng hiệu Quán Cafe',
                        driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
                        originalPrice: 4800000,
                        salePrice: 4200000,
                        unit: '/trọn gói',
                        desc: 'Thi công bảng hiệu quán cafe, trà sữa, nhà hàng mang cá tính riêng với chữ nổi có đèn, hộp đèn hút nổi và biển vẫy thu hút khách.'
                    },
                    {
                        id: 'nn-3',
                        subCategory: 'Bảng hiệu Shop thời trang / Showroom',
                        name: 'Bảng hiệu Shop thời trang',
                        driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
                        originalPrice: 5200000,
                        salePrice: 4550000,
                        unit: '/trọn gói',
                        desc: 'Bảng hiệu shop thời trang, showroom bố cục hiện đại, tôn bật logo thương hiệu với mặt dựng phẳng và ánh sáng đèn pha/LED chuẩn.'
                    },
                    {
                        id: 'nn-4',
                        subCategory: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
                        name: 'Bảng hiệu Công ty',
                        driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
                        originalPrice: 3900000,
                        salePrice: 3350000,
                        unit: '/trọn gói',
                        desc: 'Thi công bảng hiệu mặt tiền công ty, biển tên doanh nghiệp Inox ăn mòn, backdrop quầy lễ tân và hệ thống bảng chỉ dẫn nhà xưởng.'
                    }
                ]
            }
        ];

        /* ==================== DỮ LIỆU DỰ ÁN ĐÃ LÀM ==================== */
        const projectsData = [
            {
                category: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
                name: 'Quán sữa chua cô Tây',
                driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
                location: 'Đà Nẵng',
                desc: 'Thi công trọn gói mặt dựng Alu kết hợp bộ chữ nổi Mica sáng đèn nổi bật cho Quán sữa chua cô Tây.'
            },
            {
                category: 'Hộp đèn / LED vẫy',
                name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
                driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
                location: 'Đà Nẵng',
                desc: 'Gia công lắp đặt hệ thống hộp đèn quảng cáo và bảng hiệu nhận diện thương hiệu sắc nét cho văn phòng bảo hiểm nhân thọ Hàn Quốc.'
            },
            {
                category: 'Backdrop lễ tân / Văn phòng',
                name: 'Backdrop Quầy Lễ Tân',
                driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
                location: 'Đà Nẵng',
                desc: 'Thiết kế và lắp đặt backdrop quầy lễ tân văn phòng kết hợp logo chữ nổi sang trọng, chuyên nghiệp.'
            },
            {
                category: 'Chữ nổi nghệ thuật / Neon Sign',
                name: 'Chữ nổi nghệ thuật',
                driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
                location: 'Đà Nẵng',
                desc: 'Gia công bộ chữ nổi nghệ thuật và đèn Neon Sign tạo điểm nhấn không gian thu hút khách hàng.'
            }
        ];

        /* ==================== DỮ LIỆU BÀI VIẾT TIN TỨC TRANG CHỦ ==================== */
        const postsData = [
            {
                id: 'post-1',
                category: 'kinh-nghiem',
                categoryLabel: 'Kinh nghiệm chọn bảng hiệu',
                date: '15/12/2026',
                title: 'Kinh nghiệm chọn bảng hiệu chữ nổi Mica hay Inox 304 cho cửa hàng mới mở',
                driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                excerpt: 'So sánh độ bền, độ sáng ban đêm và chi phí giữa chữ nổi Mica hắt sáng và chữ nổi Inox vàng gương 304 để tối ưu ngân sách.',
                content: 'Khi mở cửa hàng hoặc văn phòng tại Đà Nẵng, việc chọn chất liệu chữ nổi phù hợp giúp bảng hiệu bền đẹp trước thời tiết nắng gió miền Trung. Chữ nổi Mica có ưu thế màu sắc tươi sáng, xuyên sáng tốt vào ban đêm; trong khi chữ nổi Inox 304 vàng gương hoặc trắng xước mang lại cảm giác sang trọng, không gỉ sét. Giải pháp kết hợp mặt Mica viền Inox 304 hiện được rất nhiều khách hàng của Quảng Cáo Phước Nhân lựa chọn.'
            },
            {
                id: 'post-2',
                category: 'vat-lieu',
                categoryLabel: 'Tư vấn vật liệu',
                date: '10/12/2026',
                title: 'Báo giá và lưu ý quan trọng khi ốp mặt dựng Alu ngoài trời tại Đà Nẵng',
                driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                excerpt: 'Tìm hiểu độ dày tấm Alu ngoài trời, quy cách khung sắt mạ kẽm và kỹ thuật đi keo silicon chống thấm giúp mặt dựng bền trên 7 năm.',
                content: 'Mặt dựng Alu ngoài trời cần sử dụng tấm Alu chuyên dụng PVDF có độ dày nhôm tiêu chuẩn, kết hợp hệ khung sắt hộp mạ kẽm hàn chắc chắn. Việc phay rãnh gập góc sắc sảo và đi keo chống thấm kỹ giúp bảng hiệu chịu được mưa bão tại Đà Nẵng mà không bị bong tróc hay phai màu.'
            },
            {
                id: 'post-3',
                category: 'xu-huong',
                categoryLabel: 'Xu hướng thiết kế',
                date: '04/12/2026',
                title: 'Xu hướng dùng hộp đèn Mica hút nổi và Neon Sign cho quán Cafe, Spa',
                driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
                excerpt: 'Sự kết hợp giữa hộp đèn hút nổi hai mặt ngoài trời và đèn LED Neon Sign trong không gian giúp tăng nhận diện thương hiệu hiệu quả.',
                content: 'Với các quán cafe, trà sữa và spa, ánh sáng chính là điểm thu hút khách hàng mạnh mẽ nhất vào buổi tối. Hộp đèn Mica hút nổi kích thước 40x60cm hoặc tròn 60cm treo vuông góc vỉa hè giúp khách đi đường dễ dàng nhận diện từ xa, còn đèn LED Neon Sign bên trong tạo góc chụp ảnh check-in cực kỳ ấn tượng.'
            },
            {
                id: 'post-4',
                category: 'kinh-nghiem',
                categoryLabel: 'Kinh nghiệm chọn bảng hiệu',
                date: '28/11/2026',
                title: 'Quy trình khảo sát, thiết kế và thi công bảng hiệu trọn gói tại Phước Nhân',
                driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
                excerpt: '4 bước làm việc minh bạch từ tiếp nhận yêu cầu, đo đạc thực tế, duyệt bản vẽ phối cảnh đến lắp đặt hoàn thiện và bảo hành.',
                content: 'Tại Quảng Cáo Phước Nhân (Đường Vành Đai, Hòa Tiến, Đà Nẵng), mọi công trình đều thực hiện theo 4 bước chuẩn: (1) Tiếp nhận nhu cầu & khảo sát đo đạc tận nơi miễn phí; (2) Lên thiết kế 2D/3D trực quan và báo giá chi tiết không phát sinh; (3) Gia công trực tiếp tại xưởng bằng máy CNC/Laser hiện đại; (4) Lắp đặt an toàn, nghiệm thu và bảo hành dài hạn.'
            }
        ];

        /* ==================== QUẢN LÝ TRẠNG THÁI ỨNG DỤNG ==================== */
        let activeServiceCat = 'all';
        let activeSearchQuery = '';
        let activePostCat = 'all';
        let cartItems = [];

        /* Tính % giảm giá chuẩn Flatsome */
        function calcDiscountPercent(original, sale) {
            if (!original || original <= sale) return 0;
            return Math.round(((original - sale) / original) * 100);
        }

        /* Render toàn bộ sản phẩm Dịch vụ / Loại bảng hiệu chuẩn Flatsome */
        function renderServiceSections() {
            const container = document.getElementById('serviceSectionsContainer');
            const statusBanner = document.getElementById('searchStatusBanner');
            const statusText = document.getElementById('searchStatusText');
            if (!container) return;

            const query = activeSearchQuery.trim().toLowerCase();
            let totalFound = 0;
            let html = '';

            serviceCategories.forEach(cat => {
                if (activeServiceCat !== 'all' && activeServiceCat !== cat.id) return;

                const filteredProducts = cat.products.filter(p => {
                    if (!query) return true;
                    return (
                        p.name.toLowerCase().includes(query) ||
                        p.subCategory.toLowerCase().includes(query) ||
                        cat.title.toLowerCase().includes(query)
                    );
                });

                if (filteredProducts.length === 0) return;
                totalFound += filteredProducts.length;

                html += `
                    <div id="${cat.anchor}" class="scroll-mt-32">
                        <div class="flex items-center justify-between border-b-2 border-slate-200 pb-2 mb-4">
                            <h3 class="text-sm sm:text-base font-extrabold text-brand-primary uppercase">
                                ${cat.title}
                            </h3>
                            <span class="text-[11px] sm:text-xs text-slate-500 font-medium">${filteredProducts.length} sản phẩm</span>
                        </div>

                        <!-- Lưới 2 cột trên điện thoại, 3 cột tablet, 4 cột máy tính -->
                        <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3 md:gap-5">
                            ${filteredProducts.map(p => {
                                const discount = calcDiscountPercent(p.originalPrice, p.salePrice);
                                return `
                                <article class="group bg-white border border-slate-200 rounded-xl overflow-hidden hover:shadow-md transition flex flex-col">
                                    <!-- Khung ảnh vuông chuẩn Flatsome + % giảm giá góc trái bên trên -->
                                    <div class="relative aspect-square bg-slate-100 overflow-hidden cursor-pointer" onclick="openProductModal('${p.id}')">
                                        ${discount > 0 ? `
                                            <span class="absolute top-2 left-2 z-10 w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-brand-accent text-white text-[10px] sm:text-[11px] font-bold flex items-center justify-center shadow">
                                                -${discount}%
                                            </span>
                                        ` : ''}
                                        <img
                                            src="${getDriveImgUrl(p.driveId, 700)}"
                                            alt="${p.name}"
                                            loading="lazy"
                                            class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
                                            onerror="handleDriveImgError(this, '${p.driveId}', '${p.name.replace(/'/g, '')}')"
                                        >
                                    </div>

                                    <!-- Thông tin sản phẩm chuẩn Flatsome: chữ nhỏ gọn, hiển thị đủ tên, không tràn viền -->
                                    <div class="p-2.5 sm:p-3.5 flex flex-col flex-1 justify-between">
                                        <div>
                                            <p class="text-[10px] sm:text-[11px] text-slate-400 leading-snug mb-1 break-words">
                                                ${p.subCategory}
                                            </p>
                                            <h4 onclick="openProductModal('${p.id}')"
                                                class="text-[12.5px] sm:text-[13.5px] font-medium text-slate-800 hover:text-brand-primary cursor-pointer leading-snug break-words mb-2">
                                                ${p.name}
                                            </h4>
                                        </div>

                                        <div class="pt-1">
                                            <!-- Giá gốc gạch ngang + Giá khuyến mãi chuẩn Flatsome -->
                                            <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 mb-2.5">
                                                <span class="text-[11px] text-slate-400 line-through">${formatVND(p.originalPrice)}</span>
                                                <span class="text-[12.5px] sm:text-[13.5px] font-bold text-slate-900">
                                                    ${formatVND(p.salePrice)}<span class="text-[10px] font-normal text-slate-500">${p.unit}</span>
                                                </span>
                                            </div>

                                            <div class="flex items-center gap-1.5">
                                                <button type="button" onclick="addToCart('${p.id}')"
                                                    class="flex-1 py-1.5 px-2 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-[11px] font-semibold transition text-center">
                                                    Thêm vào giỏ
                                                </button>
                                                <button type="button" onclick="openProductModal('${p.id}')" aria-label="Xem chi tiết ${p.name}"
                                                    class="py-1.5 px-2.5 rounded-lg border border-slate-300 hover:border-brand-primary text-slate-700 hover:text-brand-primary text-[11px] font-semibold transition">
                                                    Xem
                                                </button>
                                            </div>
                                        </div>
                                    </div>
                                </article>
                                `;
                            }).join('')}
                        </div>
                    </div>
                `;
            });

            if (query) {
                statusBanner.classList.remove('hidden');
                statusText.textContent = `Tìm thấy ${totalFound} sản phẩm phù hợp với từ khóa "${activeSearchQuery}"`;
            } else {
                statusBanner.classList.add('hidden');
            }

            if (!html) {
                html = `
                    <div class="text-center py-10 bg-slate-50 rounded-xl border border-slate-200">
                        <p class="text-sm text-slate-600 mb-3">Không tìm thấy mẫu bảng hiệu phù hợp với từ khóa bạn nhập.</p>
                        <button type="button" onclick="resetFilters()" class="px-4 py-2 rounded-lg bg-brand-primary text-white text-xs font-semibold">
                            Xem lại tất cả bảng hiệu
                        </button>
                    </div>
                `;
            }

            container.innerHTML = html;
        }

        /* Chuyển tab danh mục dịch vụ */
        function filterServiceTab(catId) {
            activeServiceCat = catId;
            document.querySelectorAll('.service-tab-btn').forEach(btn => {
                const isMatch = btn.dataset.cat === catId;
                btn.classList.toggle('bg-brand-primary', isMatch);
                btn.classList.toggle('text-white', isMatch);
                btn.classList.toggle('border-brand-primary', isMatch);
                btn.classList.toggle('bg-white', !isMatch);
                btn.classList.toggle('text-slate-700', !isMatch);
                btn.classList.toggle('border-slate-300', !isMatch);
            });
            renderServiceSections();
        }

        function resetFilters() {
            activeSearchQuery = '';
            const searchInput = document.getElementById('searchInput');
            if (searchInput) searchInput.value = '';
            filterServiceTab('all');
        }

        /* Render Dự án đã làm */
        function renderProjects() {
            const grid = document.getElementById('projectsGrid');
            if (!grid) return;

            grid.innerHTML = projectsData.map((item, idx) => `
                <article onclick="openProjectModal(${idx})"
                    class="group bg-white border border-slate-200 rounded-xl overflow-hidden hover:shadow-md transition cursor-pointer flex flex-col">
                    <div class="aspect-[4/3] bg-slate-100 overflow-hidden">
                        <img
                            src="${getDriveImgUrl(item.driveId, 700)}"
                            alt="${item.name}"
                            loading="lazy"
                            class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
                            onerror="handleDriveImgError(this, '${item.driveId}', '${item.name.replace(/'/g, '')}')"
                        >
                    </div>
                    <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between">
                        <div>
                            <p class="text-[10px] sm:text-[11px] font-medium text-brand-primary mb-1 break-words">${item.category}</p>
                            <h3 class="text-[12.5px] sm:text-[13.5px] font-semibold text-slate-800 group-hover:text-brand-primary leading-snug break-words">
                                ${item.name}
                            </h3>
                        </div>
                        <p class="text-[11px] text-slate-500 mt-2">
                            <i class="fa-solid fa-location-dot text-brand-accent mr-1"></i>${item.location}
                        </p>
                    </div>
                </article>
            `).join('');
        }

        /* Render Danh mục bài viết / Tin tức */
        function renderPosts() {
            const grid = document.getElementById('postsGrid');
            if (!grid) return;

            const list = activePostCat === 'all'
                ? postsData
                : postsData.filter(p => p.category === activePostCat);

            grid.innerHTML = list.map(post => `
                <article onclick="openPostModal('${post.id}')"
                    class="group bg-white border border-slate-200 rounded-xl overflow-hidden hover:shadow-md transition cursor-pointer flex flex-col">
                    <div class="aspect-[16/10] bg-slate-100 overflow-hidden">
                        <img
                            src="${getDriveImgUrl(post.driveId, 600)}"
                            alt="${post.title}"
                            loading="lazy"
                            class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
                            onerror="handleDriveImgError(this, '${post.driveId}', 'Tin Tuc Phuoc Nhan')"
                        >
                    </div>
                    <div class="p-3.5 flex-1 flex flex-col justify-between">
                        <div>
                            <div class="flex items-center justify-between text-[10.5px] text-slate-400 mb-1.5">
                                <span class="font-semibold text-brand-primary">${post.categoryLabel}</span>
                                <span>${post.date}</span>
                            </div>
                            <h3 class="text-[13px] font-bold text-slate-800 group-hover:text-brand-primary leading-snug mb-1.5">
                                ${post.title}
                            </h3>
                            <p class="text-xs text-slate-500 leading-relaxed line-clamp-3">
                                ${post.excerpt}
                            </p>
                        </div>
                        <span class="inline-block mt-3 text-[11px] font-semibold text-brand-primary group-hover:underline">
                            Đọc tiếp →
                        </span>
                    </div>
                </article>
            `).join('');
        }

        /* Tìm sản phẩm theo ID */
        function findProductById(productId) {
            for (const cat of serviceCategories) {
                const found = cat.products.find(p => p.id === productId);
                if (found) return { ...found, categoryTitle: cat.title };
            }
            return null;
        }

        /* ==================== MODAL CHI TIẾT SẢN PHẨM / DỰ ÁN / BÀI VIẾT ==================== */
        function showModal(contentHtml) {
            const modal = document.getElementById('detailModal');
            const body = document.getElementById('detailModalBody');
            if (!modal || !body) return;
            body.innerHTML = contentHtml;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeModal() {
            const modal = document.getElementById('detailModal');
            if (!modal) return;
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function openProductModal(productId) {
            const p = findProductById(productId);
            if (!p) return;
            const discount = calcDiscountPercent(p.originalPrice, p.salePrice);

            showModal(`
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
                    <div class="relative rounded-xl overflow-hidden border border-slate-200 aspect-square bg-slate-100">
                        ${discount > 0 ? `<span class="absolute top-2.5 left-2.5 w-10 h-10 rounded-full bg-brand-accent text-white text-xs font-bold flex items-center justify-center shadow">-${discount}%</span>` : ''}
                        <img src="${getDriveImgUrl(p.driveId, 900)}" alt="${p.name}" class="w-full h-full object-cover"
                             onerror="handleDriveImgError(this, '${p.driveId}', '${p.name.replace(/'/g, '')}')">
                    </div>
                    <div class="space-y-3">
                        <p class="text-xs font-semibold text-brand-primary uppercase">${p.categoryTitle} • ${p.subCategory}</p>
                        <h3 class="text-lg font-bold text-slate-900 leading-snug">${p.name}</h3>
                        <div class="flex items-baseline gap-2.5">
                            <span class="text-sm text-slate-400 line-through">${formatVND(p.originalPrice)}</span>
                            <span class="text-xl font-extrabold text-brand-accent">${formatVND(p.salePrice)}<span class="text-xs font-normal text-slate-500">${p.unit}</span></span>
                        </div>
                        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">${p.desc}</p>
                        <ul class="text-xs text-slate-600 space-y-1 bg-slate-50 p-3 rounded-lg border border-slate-200">
                            <li>• Khảo sát đo đạc &amp; tư vấn mẫu miễn phí tại Đà Nẵng</li>
                            <li>• Gia công trực tiếp tại xưởng Đường Vành Đai, Hòa Tiến</li>
                            <li>• Hotline tư vấn nhanh: <strong>0919.354.117</strong></li>
                        </ul>
                        <div class="flex flex-wrap gap-2 pt-1">
                            <button type="button" onclick="addToCart('${p.id}'); closeModal();"
                                class="flex-1 py-2.5 px-4 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs font-bold uppercase transition">
                                Thêm vào giỏ báo giá
                            </button>
                            <a href="tel:0919354117"
                                class="py-2.5 px-4 rounded-lg bg-brand-accent hover:bg-red-700 text-white text-xs font-bold uppercase transition">
                                Gọi 0919.354.117
                            </a>
                        </div>
                    </div>
                </div>
            `);
        }

        function openProjectModal(index) {
            const item = projectsData[index];
            if (!item) return;
            showModal(`
                <div class="space-y-4">
                    <div class="rounded-xl overflow-hidden border border-slate-200 max-h-[380px] bg-slate-100">
                        <img src="${getDriveImgUrl(item.driveId, 1000)}" alt="${item.name}" class="w-full h-full object-cover"
                             onerror="handleDriveImgError(this, '${item.driveId}', '${item.name.replace(/'/g, '')}')">
                    </div>
                    <div>
                        <p class="text-xs font-bold text-brand-primary uppercase mb-1">${item.category}</p>
                        <h3 class="text-lg font-extrabold text-slate-900 mb-2">${item.name}</h3>
                        <p class="text-sm text-slate-600 leading-relaxed mb-4">${item.desc}</p>
                        <div class="flex flex-wrap items-center justify-between gap-3 pt-3 border-t border-slate-200">
                            <span class="text-xs text-slate-500"><i class="fa-solid fa-location-dot text-brand-accent mr-1"></i>Thi công bởi Quảng Cáo Phước Nhân (${item.location})</span>
                            <a href="#bao-gia-form" onclick="closeModal()"
                               class="px-4 py-2 rounded-lg bg-brand-primary text-white text-xs font-bold uppercase">
                                Yêu cầu mẫu tương tự
                            </a>
                        </div>
                    </div>
                </div>
            `);
        }

        function openPostModal(postId) {
            const post = postsData.find(p => p.id === postId);
            if (!post) return;
            showModal(`
                <article class="space-y-4">
                    <div class="rounded-xl overflow-hidden max-h-72 bg-slate-100">
                        <img src="${getDriveImgUrl(post.driveId, 900)}" alt="${post.title}" class="w-full h-full object-cover"
                             onerror="handleDriveImgError(this, '${post.driveId}', 'Bai Viet Phuoc Nhan')">
                    </div>
                    <div class="flex items-center gap-3 text-xs text-slate-500">
                        <span class="font-bold text-brand-primary">${post.categoryLabel}</span>
                        <span>•</span>
                        <span>${post.date}</span>
                    </div>
                    <h3 class="text-lg sm:text-xl font-extrabold text-slate-900 leading-snug">${post.title}</h3>
                    <p class="text-sm text-slate-700 leading-relaxed">${post.content}</p>
                    <div class="p-3.5 rounded-xl bg-brand-light text-xs text-slate-700">
                        Cần tư vấn cụ thể cho mặt bằng của bạn? Liên hệ ngay <strong>Quảng Cáo Phước Nhân</strong> – Hotline/Zalo: <a href="tel:0919354117" class="font-bold text-brand-primary">0919.354.117</a>.
                    </div>
                </article>
            `);
        }

        /* ==================== GIỎ HÀNG BÁO GIÁ CHUẨN FLATSOME ==================== */
        function addToCart(productId) {
            const p = findProductById(productId);
            if (!p) return;
            const existing = cartItems.find(i => i.id === p.id);
            if (existing) {
                existing.qty += 1;
            } else {
                cartItems.push({ ...p, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${p.name}" vào giỏ hàng`);
        }

        function updateCartQty(productId, delta) {
            const item = cartItems.find(i => i.id === productId);
            if (!item) return;
            item.qty += delta;
            if (item.qty <= 0) {
                cartItems = cartItems.filter(i => i.id !== productId);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const badge = document.getElementById('cartCountBadge');
            const list = document.getElementById('cartItemsList');
            const totalEl = document.getElementById('cartTotalPrice');
            if (!badge || !list || !totalEl) return;

            const totalQty = cartItems.reduce((sum, i) => sum + i.qty, 0);
            const totalPrice = cartItems.reduce((sum, i) => sum + (i.salePrice * i.qty), 0);
            badge.textContent = totalQty;
            totalEl.textContent = formatVND(totalPrice);

            if (cartItems.length === 0) {
                list.innerHTML = `<p class="text-center text-xs text-slate-500 py-10">Chưa có mẫu bảng hiệu nào trong giỏ hàng.</p>`;
                return;
            }

            list.innerHTML = cartItems.map(item => `
                <div class="flex items-center gap-3 p-2.5 rounded-xl border border-slate-200 bg-white">
                    <img src="${getDriveImgUrl(item.driveId, 200)}" alt="${item.name}"
                         class="w-14 h-14 rounded-lg object-cover flex-shrink-0 bg-slate-100"
                         onerror="handleDriveImgError(this, '${item.driveId}', 'SP')">
                    <div class="flex-1 min-w-0">
                        <p class="text-xs font-semibold text-slate-800 leading-snug break-words">${item.name}</p>
                        <p class="text-xs font-bold text-brand-accent mt-0.5">${formatVND(item.salePrice)} <span class="font-normal text-slate-400">${item.unit}</span></p>
                        <div class="flex items-center gap-2 mt-1.5">
                            <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
                            <span class="text-xs font-semibold">${item.qty}</span>
                            <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        /* ==================== SLIDER 2 BANNER TỰ TRƯỢT 3 GIÂY + VUỐT CẢM ỨNG ==================== */
        let currentSlide = 0;
        const totalSlides = 2;
        let sliderInterval = null;

        function goToSlide(index) {
            currentSlide = (index + totalSlides) % totalSlides;
            const track = document.getElementById('heroSliderTrack');
            if (track) {
                track.style.transform = `translateX(-${currentSlide * 100}%)`;
            }
            document.querySelectorAll('.slider-dot').forEach((dot, idx) => {
                if (idx === currentSlide) {
                    dot.classList.add('w-5', 'sm:w-7', 'bg-white');
                    dot.classList.remove('w-2', 'sm:w-2.5', 'bg-white/45');
                } else {
                    dot.classList.remove('w-5', 'sm:w-7', 'bg-white');
                    dot.classList.add('w-2', 'sm:w-2.5', 'bg-white/45');
                }
            });
        }

        function startAutoSlide() {
            clearInterval(sliderInterval);
            sliderInterval = setInterval(() => {
                goToSlide(currentSlide + 1);
            }, 3000);
        }

        /* ==================== KHỞI TẠO SỰ KIỆN KHI TRANG TẢI XONG ==================== */
        document.addEventListener('DOMContentLoaded', () => {
            renderServiceSections();
            renderProjects();
            renderPosts();
            updateCartUI();
            startAutoSlide();

            /* Nút chuyển banner */
            document.getElementById('sliderPrev')?.addEventListener('click', () => {
                goToSlide(currentSlide - 1);
                startAutoSlide();
            });
            document.getElementById('sliderNext')?.addEventListener('click', () => {
                goToSlide(currentSlide + 1);
                startAutoSlide();
            });
            document.querySelectorAll('.slider-dot').forEach(dot => {
                dot.addEventListener('click', () => {
                    goToSlide(parseInt(dot.dataset.slide, 10));
                    startAutoSlide();
                });
            });

            /* Hỗ trợ vuốt cảm ứng trên điện thoại cho banner */
            const heroSlider = document.getElementById('heroSlider');
            let touchStartX = 0;
            if (heroSlider) {
                heroSlider.addEventListener('mouseenter', () => clearInterval(sliderInterval));
                heroSlider.addEventListener('mouseleave', () => startAutoSlide());
                heroSlider.addEventListener('touchstart', e => {
                    touchStartX = e.changedTouches[0].screenX;
                }, { passive: true });
                heroSlider.addEventListener('touchend', e => {
                    const diff = e.changedTouches[0].screenX - touchStartX;
                    if (Math.abs(diff) > 40) {
                        goToSlide(diff < 0 ? currentSlide + 1 : currentSlide - 1);
                        startAutoSlide();
                    }
                }, { passive: true });
            }

            /* Tab lọc dịch vụ */
            document.querySelectorAll('.service-tab-btn').forEach(btn => {
                btn.addEventListener('click', () => filterServiceTab(btn.dataset.cat));
            });

            /* Tab lọc tin tức */
            document.querySelectorAll('.post-tab-btn').forEach(btn => {
                btn.addEventListener('click', () => {
                    activePostCat = btn.dataset.postCat;
                    document.querySelectorAll('.post-tab-btn').forEach(b => {
                        const isMatch = b.dataset.postCat === activePostCat;
                        b.classList.toggle('bg-brand-primary', isMatch);
                        b.classList.toggle('text-white', isMatch);
                        b.classList.toggle('border-brand-primary', isMatch);
                        b.classList.toggle('bg-white', !isMatch);
                        b.classList.toggle('text-slate-700', !isMatch);
                        b.classList.toggle('border-slate-300', !isMatch);
                    });
                    renderPosts();
                });
            });

            /* Tìm kiếm từ header */
            document.getElementById('headerSearchForm')?.addEventListener('submit', e => {
                e.preventDefault();
                activeSearchQuery = document.getElementById('searchInput')?.value || '';
                activeServiceCat = 'all';
                filterServiceTab('all');
                document.getElementById('dich-vu')?.scrollIntoView({ behavior: 'smooth' });
            });

            document.getElementById('clearSearchBtn')?.addEventListener('click', resetFilters);

            /* Drawer Menu điện thoại */
            const mobileDrawer = document.getElementById('mobileMenuDrawer');
            const mobileOverlay = document.getElementById('mobileMenuOverlay');
            const openMobileMenu = () => {
                mobileDrawer.classList.remove('-translate-x-full');
                mobileOverlay.classList.remove('hidden');
            };
            const closeMobileMenu = () => {
                mobileDrawer.classList.add('-translate-x-full');
                mobileOverlay.classList.add('hidden');
            };
            document.getElementById('mobileMenuBtn')?.addEventListener('click', openMobileMenu);
            document.getElementById('mobileMenuClose')?.addEventListener('click', closeMobileMenu);
            mobileOverlay?.addEventListener('click', closeMobileMenu);
            document.querySelectorAll('.mobile-nav-item').forEach(el => {
                el.addEventListener('click', closeMobileMenu);
            });

            /* Drawer Giỏ hàng */
            const cartDrawer = document.getElementById('cartDrawer');
            const cartOverlay = document.getElementById('cartOverlay');
            const openCart = () => {
                cartDrawer.classList.remove('translate-x-full');
                cartOverlay.classList.remove('hidden');
            };
            const closeCart = () => {
                cartDrawer.classList.add('translate-x-full');
                cartOverlay.classList.add('hidden');
            };
            document.getElementById('cartOpenBtn')?.addEventListener('click', openCart);
            document.getElementById('cartCloseBtn')?.addEventListener('click', closeCart);
            cartOverlay?.addEventListener('click', closeCart);

            document.getElementById('cartCheckoutBtn')?.addEventListener('click', () => {
                if (cartItems.length === 0) {
                    showToast('Vui lòng chọn ít nhất 1 mẫu bảng hiệu trước khi gửi báo giá.');
                    return;
                }
                const summary = cartItems.map(i => `${i.name} (x${i.qty})`).join(', ');
                const noteField = document.getElementById('qNote');
                if (noteField) {
                    noteField.value = `Tôi cần báo giá các hạng mục: ${summary}`;
                }
                closeCart();
                document.getElementById('bao-gia-form')?.scrollIntoView({ behavior: 'smooth' });
                showToast('Đã điền danh sách giỏ hàng vào biểu mẫu báo giá bên dưới!');
            });

            /* Đóng Modal */
            document.getElementById('detailModalClose')?.addEventListener('click', closeModal);
            document.getElementById('detailModal')?.addEventListener('click', e => {
                if (e.target.id === 'detailModal') closeModal();
            });

            /* Xử lý Form Yêu cầu & Báo giá */
            document.getElementById('quoteRequestForm')?.addEventListener('submit', e => {
                e.preventDefault();
                const name = document.getElementById('qName')?.value.trim();
                const phone = document.getElementById('qPhone')?.value.trim();
                if (!name || !phone) {
                    showToast('Vui lòng nhập đầy đủ họ tên và số điện thoại.');
                    return;
                }
                e.target.reset();
                showToast(`Cảm ơn ${name}! Quảng Cáo Phước Nhân sẽ liên hệ số ${phone} ngay.`);
            });
        });
    </script>
</body>
</html>
