<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Garage Phương Nam | Sửa Chữa, Bảo Dưỡng &amp; Cứu Hộ Ô Tô 24/7 Đà Nẵng</title>
  <meta name="description" content="Garage Phương Nam - Phan Thanh Giản, Điện Ngọc, Điện Bàn, Đà Nẵng. Chuyên bảo dưỡng định kỳ, sửa chữa động cơ - hộp số, gầm - lái - phanh, điện - điện lạnh ô tô và cứu hộ 24/7. Hotline: 0985.156.223." />
  <meta name="keywords" content="Garage Phương Nam, garagephuongnam.com, sửa chữa ô tô Điện Ngọc, gara ô tô Điện Bàn Đà Nẵng, bảo dưỡng ô tô, cứu hộ ô tô 24/7" />

  <!-- Thẻ Meta Open Graph & Twitter Card sử dụng Logo làm ảnh Thumbnail khi chia sẻ link -->
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="Garage Phương Nam" />
  <meta property="og:url" content="https://garagephuongnam.com/" />
  <meta property="og:title" content="Garage Phương Nam | Sửa Chữa, Bảo Dưỡng &amp; Cứu Hộ Ô Tô 24/7" />
  <meta property="og:description" content="Phan Thanh Giản, Điện Ngọc, Điện Bàn, Đà Nẵng. Hotline/Zalo: 0985.156.223. Chuyên bảo dưỡng định kỳ, động cơ - hộp số, gầm - lái - phanh, điện lạnh &amp; cứu hộ 24/7." />
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/1Op6jQA9UG3ksYcSbB6JzeRhjQzwuyXWH=w1200" />
  <meta property="og:image:secure_url" content="https://drive.google.com/thumbnail?id=1Op6jQA9UG3ksYcSbB6JzeRhjQzwuyXWH&amp;sz=w1200" />
  <meta property="og:image:alt" content="Logo Garage Phương Nam" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Garage Phương Nam - garagephuongnam.com" />
  <meta name="twitter:description" content="Sửa chữa, bảo dưỡng ô tô chuyên nghiệp &amp; cứu hộ 24/7 tại Điện Ngọc, Điện Bàn, Đà Nẵng." />
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1Op6jQA9UG3ksYcSbB6JzeRhjQzwuyXWH=w1200" />

  <!-- Favicon Logo -->
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1Op6jQA9UG3ksYcSbB6JzeRhjQzwuyXWH=w256" />
  <link rel="apple-touch-icon" href="https://lh3.googleusercontent.com/d/1Op6jQA9UG3ksYcSbB6JzeRhjQzwuyXWH=w256" />

  <!-- Font Inter chuẩn hiện đại & dễ đọc -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            brand: {
              navy: '#0f2342',
              navyDark: '#09162b',
              red: '#c81e1e',
              redDark: '#9f1616',
              gold: '#d97706',
              light: '#f5f7fa',
            }
          }
        }
      }
    }
  </script>

  <!-- Custom CSS tối ưu chuẩn Flatsome, 98% màn hình máy tính, chống tràn viền & lệch phải -->
  <style>
    :root {
      --pn-navy: #0f2342;
      --pn-navy-dark: #09162b;
      --pn-red: #c81e1e;
      --pn-red-dark: #9f1616;
      --pn-bg-soft: #f5f7fa;
      --pn-border: #e2e8f0;
    }

    *, *::before, *::after {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
    }

    body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      color: #1e293b;
      background-color: #ffffff;
      -webkit-font-smoothing: antialiased;
    }

    /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình, căn giữa tuyệt đối */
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
        padding-left: 16px;
        padding-right: 16px;
      }
    }

    /* Banner tự trượt: chuẩn tỷ lệ 300x250 trên điện thoại và 1920x1000 trên máy tính */
    .hero-slider-viewport {
      position: relative;
      width: 100%;
      aspect-ratio: 300 / 250;
      overflow: hidden;
      background-color: var(--pn-navy-dark);
    }

    @media (min-width: 768px) {
      .hero-slider-viewport {
        aspect-ratio: 1920 / 1000;
      }
    }

    .hero-slides-track {
      display: flex;
      width: 100%;
      height: 100%;
      transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
    }

    .hero-slide {
      position: relative;
      flex: 0 0 100%;
      width: 100%;
      height: 100%;
      overflow: hidden;
    }

    /* Đảm bảo chữ trong banner luôn nằm trọn bên trong, cách xa viền trên cả điện thoại và máy tính */
    .hero-content-safe {
      position: relative;
      z-index: 10;
      width: 100%;
      height: 100%;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: flex-start;
      padding: 20px 38px 28px 38px;
    }

    @media (min-width: 640px) {
      .hero-content-safe {
        padding: 32px 56px 38px 56px;
      }
    }

    @media (min-width: 1024px) {
      .hero-content-safe {
        padding: 64px 96px 72px 96px;
      }
    }

    /* Menu danh mục trên máy tính: gọn, 1 hàng liền mạch, không xuống dòng */
    .desktop-nav-link {
      white-space: nowrap;
      font-size: 13.5px;
      font-weight: 600;
      letter-spacing: 0.01em;
      transition: color 0.2s ease, background-color 0.2s ease;
    }

    /* Dropdown dịch vụ mượt chuẩn Flatsome */
    .nav-dropdown-parent {
      position: relative;
    }

    .nav-dropdown-menu {
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: opacity 0.2s ease, transform 0.2s ease, visibility 0.2s ease;
    }

    .nav-dropdown-parent:hover .nav-dropdown-menu,
    .nav-dropdown-parent:focus-within .nav-dropdown-menu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    /* Thanh danh mục sản phẩm/dịch vụ nhỏ gọn, không tràn viền */
    .cat-pill-btn {
      white-space: nowrap;
      transition: all 0.2s ease;
    }

    /* Tiêu đề sản phẩm hiển thị đầy đủ, không bị cắt hay tràn ra ngoài */
    .product-title-safe {
      word-break: break-word;
      overflow-wrap: break-word;
      hyphens: auto;
      line-height: 1.38;
    }

    /* Hiệu ứng nút liên hệ nổi */
    @keyframes pnPulse {
      0% { box-shadow: 0 0 0 0 rgba(200, 30, 30, 0.45); }
      70% { box-shadow: 0 0 0 12px rgba(200, 30, 30, 0); }
      100% { box-shadow: 0 0 0 0 rgba(200, 30, 30, 0); }
    }

    .hotline-pulse {
      animation: pnPulse 2s infinite;
    }

    /* Ẩn thanh cuộn xấu ở các thanh trượt ngang danh mục mobile */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* Khoảng trống dưới cùng trên điện thoại cho thanh liên hệ cố định */
    @media (max-width: 767px) {
      body {
        padding-bottom: 66px;
      }
    }
  </style>
</head>
<body class="bg-white text-slate-800">

  <!-- ===================================================================== -->
  <!-- HEADER: HÀNG 1 (LOGO GỌN NHỎ + TÌM KIẾM, KHÔNG ĐỂ NÚT GỌI NGAY)        -->
  <!--         HÀNG 2 (THANH DANH MỤC 1 HÀNG CHUẨN FLATSOME)                  -->
  <!-- ===================================================================== -->
  <header id="site-header" class="sticky top-0 z-40 w-full bg-white shadow-sm border-b border-slate-200">
    <!-- Hàng trên: Logo gọn nhỏ + Ô tìm kiếm + Nút menu mobile -->
    <div class="w-full bg-white">
      <div class="pn-container py-2 md:py-2.5 flex items-center justify-between gap-2 sm:gap-4">
        <!-- Logo gọn nhỏ -->
        <a href="#trang-chu" class="flex items-center gap-2 sm:gap-2.5 shrink-0 group focus:outline-none">
          <div class="h-10 sm:h-11 md:h-12 w-auto flex items-center justify-center rounded-lg overflow-hidden bg-white border border-slate-100 p-0.5">
            <img
              src="https://lh3.googleusercontent.com/d/1Op6jQA9UG3ksYcSbB6JzeRhjQzwuyXWH=w400"
              alt="Logo Garage Phương Nam"
              class="h-full w-auto max-w-[115px] sm:max-w-[140px] object-contain"
              onerror="handleDriveImgError(this, '1Op6jQA9UG3ksYcSbB6JzeRhjQzwuyXWH', 'GARAGE PHUONG NAM')"
            />
          </div>
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="text-sm md:text-base font-extrabold tracking-tight text-brand-navy group-hover:text-brand-red transition-colors whitespace-nowrap">
              GARAGE PHƯƠNG NAM
            </span>
            <span class="text-[11px] font-medium text-slate-500 whitespace-nowrap">
              garagephuongnam.com
            </span>
          </div>
        </a>

        <!-- Thanh tìm kiếm ở hàng trên -->
        <form id="headerSearchForm" class="flex-1 max-w-md md:max-w-lg flex items-center" role="search">
          <div class="relative w-full flex items-center">
            <input
              id="headerSearchInput"
              type="text"
              placeholder="Tìm dịch vụ, bảo dưỡng, sửa chữa..."
              aria-label="Tìm kiếm dịch vụ và bài viết"
              class="w-full h-9 md:h-10 pl-3.5 pr-11 text-xs sm:text-sm bg-slate-50 border border-slate-300 rounded-lg focus:outline-none focus:bg-white focus:border-brand-navy focus:ring-2 focus:ring-brand-navy/15 transition-all"
            />
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="absolute right-1 top-1 bottom-1 px-2.5 sm:px-3 bg-brand-red hover:bg-brand-redDark text-white rounded-md flex items-center justify-center transition-colors cursor-pointer"
            >
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m1.85-5.15a7 7 0 11-14 0 7 7 0 0114 0z" />
              </svg>
            </button>
          </div>
        </form>

        <!-- Nút mở Menu trên điện thoại/tablet -->
        <button
          id="mobileMenuToggle"
          type="button"
          aria-label="Mở danh mục trang web"
          aria-expanded="false"
          class="lg:hidden shrink-0 h-9 w-9 sm:h-10 sm:w-10 rounded-lg border border-slate-300 bg-slate-50 hover:bg-slate-100 text-brand-navy flex items-center justify-center transition-colors"
        >
          <svg id="menuIconOpen" class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
          <svg id="menuIconClose" class="w-5 h-5 hidden" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
    </div>

    <!-- Hàng 2 trên máy tính: Thanh danh mục viết liền trên 1 hàng gọn đẹp, không xuống dòng -->
    <nav class="hidden lg:block w-full bg-brand-navy text-white border-t border-brand-navyDark" aria-label="Danh mục chính">
      <div class="pn-container flex items-center justify-between">
        <ul class="flex items-center flex-nowrap gap-1 xl:gap-2 py-0 m-0 list-none">
          <li>
            <a href="#trang-chu" class="desktop-nav-link inline-flex items-center px-3 xl:px-4 py-3 text-white hover:bg-brand-red rounded-none">
              Trang chủ
            </a>
          </li>
          <li>
            <a href="#gioi-thieu" class="desktop-nav-link inline-flex items-center px-3 xl:px-4 py-3 text-slate-100 hover:text-white hover:bg-brand-red">
              Giới thiệu
            </a>
          </li>
          <!-- Dropdown Dịch vụ sửa chữa -->
          <li class="nav-dropdown-parent">
            <a href="#dich-vu" class="desktop-nav-link inline-flex items-center gap-1.5 px-3 xl:px-4 py-3 text-slate-100 hover:text-white hover:bg-brand-red">
              <span>Dịch vụ sửa chữa</span>
              <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </a>
            <ul class="nav-dropdown-menu absolute left-0 top-full w-72 bg-white text-slate-800 shadow-xl rounded-b-xl border border-slate-200 py-2 z-50 list-none m-0">
              <li>
                <a href="#dich-vu" onclick="selectServiceCategory('bao-duong')" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-red border-b border-slate-100">
                  Bảo dưỡng định kỳ
                </a>
              </li>
              <li>
                <a href="#dich-vu" onclick="selectServiceCategory('dong-co')" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-red border-b border-slate-100">
                  Sửa chữa Động cơ – Hộp số
                </a>
              </li>
              <li>
                <a href="#dich-vu" onclick="selectServiceCategory('gam-lai-phanh')" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-red border-b border-slate-100">
                  Sửa chữa Hệ thống Gầm – Lái – Phanh
                </a>
              </li>
              <li>
                <a href="#dich-vu" onclick="selectServiceCategory('dien-lanh')" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-red border-b border-slate-100">
                  Điện – Điện lạnh ô tô
                </a>
              </li>
              <li>
                <a href="#dich-vu" onclick="selectServiceCategory('cuu-ho')" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-red">
                  Cứu hộ ô tô 24/7
                </a>
              </li>
            </ul>
          </li>
          <li>
            <a href="#bang-gia" class="desktop-nav-link inline-flex items-center px-3 xl:px-4 py-3 text-slate-100 hover:text-white hover:bg-brand-red">
              Bảng giá
            </a>
          </li>
          <li>
            <a href="#tin-tuc" class="desktop-nav-link inline-flex items-center px-3 xl:px-4 py-3 text-slate-100 hover:text-white hover:bg-brand-red">
              Tin tức
            </a>
          </li>
          <li>
            <a href="#lien-he" class="desktop-nav-link inline-flex items-center px-3 xl:px-4 py-3 text-slate-100 hover:text-white hover:bg-brand-red">
              Liên hệ
            </a>
          </li>
        </ul>

        <!-- Thông tin địa chỉ ngắn gọn bên phải thanh menu máy tính -->
        <div class="hidden xl:flex items-center gap-2 text-xs text-slate-300 whitespace-nowrap">
          <svg class="w-3.5 h-3.5 text-brand-red shrink-0" fill="currentColor" viewBox="0 0 20 20">
            <path fill-rule="evenodd" d="M5.05 4.05a7 7 0 119.9 9.9L10 18.9l-4.95-4.95a7 7 0 010-9.9zM10 11a2 2 0 100-4 2 2 0 000 4z" clip-rule="evenodd" />
          </svg>
          <span>Phan Thanh Giản, Điện Ngọc, Điện Bàn, Đà Nẵng</span>
        </div>
      </div>
    </nav>

    <!-- Menu thả xuống tối ưu cho điện thoại & máy tính bảng -->
    <div id="mobileNavPanel" class="lg:hidden hidden bg-white border-t border-slate-200 shadow-lg max-h-[80vh] overflow-y-auto">
      <div class="pn-container py-3">
        <ul class="flex flex-col divide-y divide-slate-100 list-none m-0 p-0">
          <li>
            <a href="#trang-chu" class="mobile-nav-link block py-2.5 px-2 text-sm font-semibold text-brand-navy hover:text-brand-red">
              Trang chủ
            </a>
          </li>
          <li>
            <a href="#gioi-thieu" class="mobile-nav-link block py-2.5 px-2 text-sm font-semibold text-brand-navy hover:text-brand-red">
              Giới thiệu
            </a>
          </li>
          <li>
            <div class="flex items-center justify-between">
              <a href="#dich-vu" class="mobile-nav-link flex-1 py-2.5 px-2 text-sm font-semibold text-brand-navy hover:text-brand-red">
                Dịch vụ sửa chữa
              </a>
              <button
                id="mobileSubToggle"
                type="button"
                aria-label="Mở danh mục con dịch vụ"
                class="p-2.5 text-slate-500 hover:text-brand-red"
              >
                <svg id="mobileSubArrow" class="w-4 h-4 transition-transform duration-200" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
                </svg>
              </button>
            </div>
            <ul id="mobileSubMenu" class="hidden pl-4 pb-2 space-y-1 bg-slate-50 rounded-lg mb-2 list-none m-0">
              <li>
                <a href="#dich-vu" onclick="selectServiceCategory('bao-duong'); closeMobileMenu();" class="block py-2 px-2 text-[13px] text-slate-700 hover:text-brand-red">
                  + Bảo dưỡng định kỳ
                </a>
              </li>
              <li>
                <a href="#dich-vu" onclick="selectServiceCategory('dong-co'); closeMobileMenu();" class="block py-2 px-2 text-[13px] text-slate-700 hover:text-brand-red">
                  + Sửa chữa Động cơ – Hộp số
                </a>
              </li>
              <li>
                <a href="#dich-vu" onclick="selectServiceCategory('gam-lai-phanh'); closeMobileMenu();" class="block py-2 px-2 text-[13px] text-slate-700 hover:text-brand-red">
                  + Sửa chữa Hệ thống Gầm – Lái – Phanh
                </a>
              </li>
              <li>
                <a href="#dich-vu" onclick="selectServiceCategory('dien-lanh'); closeMobileMenu();" class="block py-2 px-2 text-[13px] text-slate-700 hover:text-brand-red">
                  + Điện – Điện lạnh ô tô
                </a>
              </li>
              <li>
                <a href="#dich-vu" onclick="selectServiceCategory('cuu-ho'); closeMobileMenu();" class="block py-2 px-2 text-[13px] text-slate-700 hover:text-brand-red">
                  + Cứu hộ ô tô 24/7
                </a>
              </li>
            </ul>
          </li>
          <li>
            <a href="#bang-gia" class="mobile-nav-link block py-2.5 px-2 text-sm font-semibold text-brand-navy hover:text-brand-red">
              Bảng giá
            </a>
          </li>
          <li>
            <a href="#tin-tuc" class="mobile-nav-link block py-2.5 px-2 text-sm font-semibold text-brand-navy hover:text-brand-red">
              Tin tức
            </a>
          </li>
          <li>
            <a href="#lien-he" class="mobile-nav-link block py-2.5 px-2 text-sm font-semibold text-brand-navy hover:text-brand-red">
              Liên hệ
            </a>
          </li>
        </ul>
      </div>
    </div>
  </header>

  <!-- ===================================================================== -->
  <!-- MAIN CONTENT                                                          -->
  <!-- ===================================================================== -->
  <main id="trang-chu" class="w-full overflow-x-hidden">

    <!-- =================================================================== -->
    <!-- SECTION 1: 2 BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY)                  -->
    <!-- Tỷ lệ 1920x1000 trên máy tính | 300x250 trên điện thoại             -->
    <!-- Chữ & hình ảnh nằm trọn trong banner, cách xa viền, không thiếu chữ -->
    <!-- =================================================================== -->
    <section class="w-full bg-slate-100 py-2 md:py-3">
      <div class="pn-container">
        <div
          id="heroSlider"
          class="hero-slider-viewport rounded-xl md:rounded-2xl shadow-md border border-slate-200 select-none"
          aria-roledescription="carousel"
          aria-label="Banner Garage Phương Nam"
        >
          <div id="heroSlidesTrack" class="hero-slides-track">
            <!-- BANNER 1 -->
            <div class="hero-slide">
              <img
                src="https://lh3.googleusercontent.com/d/18Gp85lNxNNZByYNICnDDuFpdHqurziU9=w1920"
                alt="Xưởng sửa chữa ô tô Garage Phương Nam"
                class="absolute inset-0 w-full h-full object-cover object-center"
                onerror="handleDriveImgError(this, '18Gp85lNxNNZByYNICnDDuFpdHqurziU9', 'GARAGE PHUONG NAM')"
              />
              <!-- Lớp phủ tối gradient giúp chữ nổi bật và dễ đọc -->
              <div class="absolute inset-0 bg-gradient-to-r from-brand-navyDark/90 via-brand-navy/75 to-brand-navyDark/40"></div>

              <!-- Nội dung nằm trọn trong khung an toàn, cách xa viền -->
              <div class="hero-content-safe">
                <div class="w-full max-w-[96%] sm:max-w-[82%] lg:max-w-[740px]">
                  <div class="inline-flex items-center gap-2 mb-1.5 sm:mb-3 md:mb-5 bg-white/95 px-2 py-1 sm:px-3 sm:py-1.5 rounded-lg shadow-sm">
                    <img
                      src="https://lh3.googleusercontent.com/d/1Op6jQA9UG3ksYcSbB6JzeRhjQzwuyXWH=w300"
                      alt="Logo Garage Phương Nam"
                      class="h-5 sm:h-7 md:h-9 w-auto object-contain"
                      onerror="handleDriveImgError(this, '1Op6jQA9UG3ksYcSbB6JzeRhjQzwuyXWH', 'PN')"
                    />
                    <span class="text-[10px] sm:text-xs md:text-sm font-extrabold text-brand-navy tracking-wide">
                      GARAGE PHƯƠNG NAM
                    </span>
                  </div>

                  <h1 class="text-[15px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug md:leading-tight mb-1.5 sm:mb-3 md:mb-4">
                    Sửa Chữa &amp; Bảo Dưỡng Ô Tô Chuyên Nghiệp Đà Nẵng
                  </h1>

                  <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-slate-200 leading-snug sm:leading-relaxed mb-2.5 sm:mb-4 md:mb-6">
                    Chuyên bảo dưỡng định kỳ, đại tu động cơ - hộp số, gầm - lái - phanh, điện lạnh ô tô chuẩn kỹ thuật, minh bạch giá cả.
                  </p>

                  <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                    <a
                      href="#bao-gia-form"
                      class="inline-flex items-center justify-center px-3 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-[11px] sm:text-sm md:text-base font-semibold shadow transition-colors"
                    >
                      Nhận báo giá ngay
                    </a>
                    <a
                      href="#dich-vu"
                      class="inline-flex items-center justify-center px-3 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/40 text-[11px] sm:text-sm md:text-base font-semibold backdrop-blur-sm transition-colors"
                    >
                      Xem dịch vụ
                    </a>
                  </div>
                </div>
              </div>
            </div>

            <!-- BANNER 2 -->
            <div class="hero-slide">
              <img
                src="https://lh3.googleusercontent.com/d/1gdvRyDnZcwz_DwPqYPo_Vqexh5_xDEm3=w1920"
                alt="Cứu hộ ô tô 24/7 Garage Phương Nam"
                class="absolute inset-0 w-full h-full object-cover object-center"
                onerror="handleDriveImgError(this, '1gdvRyDnZcwz_DwPqYPo_Vqexh5_xDEm3', 'CUU HO O TO 24/7')"
              />
              <!-- Lớp phủ tối gradient giúp chữ sắc nét -->
              <div class="absolute inset-0 bg-gradient-to-r from-brand-navyDark/90 via-brand-navy/75 to-brand-navyDark/40"></div>

              <!-- Nội dung nằm trọn trong khung an toàn, cách xa viền -->
              <div class="hero-content-safe">
                <div class="w-full max-w-[96%] sm:max-w-[82%] lg:max-w-[740px]">
                  <div class="inline-flex items-center gap-2 mb-1.5 sm:mb-3 md:mb-5 bg-white/95 px-2 py-1 sm:px-3 sm:py-1.5 rounded-lg shadow-sm">
                    <img
                      src="https://lh3.googleusercontent.com/d/1Op6jQA9UG3ksYcSbB6JzeRhjQzwuyXWH=w300"
                      alt="Logo Garage Phương Nam"
                      class="h-5 sm:h-7 md:h-9 w-auto object-contain"
                      onerror="handleDriveImgError(this, '1Op6jQA9UG3ksYcSbB6JzeRhjQzwuyXWH', 'PN')"
                    />
                    <span class="text-[10px] sm:text-xs md:text-sm font-extrabold text-brand-red tracking-wide">
                      CỨU HỘ 24/7 • 0985.156.223
                    </span>
                  </div>

                  <h2 class="text-[15px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug md:leading-tight mb-1.5 sm:mb-3 md:mb-4">
                    Chẩn Đoán Lỗi Chuyên Sâu &amp; Cứu Hộ Ô Tô 24/7
                  </h2>

                  <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-slate-200 leading-snug sm:leading-relaxed mb-2.5 sm:mb-4 md:mb-6">
                    Kích bình ắc quy, thay lốp dự phòng, cẩu kéo xe gặp sự cố nhanh chóng tại Điện Ngọc, Điện Bàn, Đà Nẵng và khu vực lân cận.
                  </p>

                  <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                    <a
                      href="tel:0985156223"
                      class="inline-flex items-center justify-center px-3 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-[11px] sm:text-sm md:text-base font-semibold shadow transition-colors"
                    >
                      Gọi 0985.156.223
                    </a>
                    <a
                      href="#bang-gia"
                      class="inline-flex items-center justify-center px-3 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/40 text-[11px] sm:text-sm md:text-base font-semibold backdrop-blur-sm transition-colors"
                    >
                      Xem bảng giá
                    </a>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Nút chuyển trái/phải gọn gàng sát mép không che chữ -->
          <button
            id="heroPrevBtn"
            type="button"
            aria-label="Banner trước"
            class="absolute left-1.5 sm:left-3 md:left-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 md:w-11 md:h-11 rounded-full bg-black/40 hover:bg-brand-red text-white flex items-center justify-center transition-colors cursor-pointer"
          >
            <svg class="w-4 h-4 md:w-5 md:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
            </svg>
          </button>
          <button
            id="heroNextBtn"
            type="button"
            aria-label="Banner tiếp theo"
            class="absolute right-1.5 sm:right-3 md:right-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 md:w-11 md:h-11 rounded-full bg-black/40 hover:bg-brand-red text-white flex items-center justify-center transition-colors cursor-pointer"
          >
            <svg class="w-4 h-4 md:w-5 md:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
            </svg>
          </button>

          <!-- Chấm chỉ báo slide -->
          <div class="absolute bottom-2 sm:bottom-3 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
            <button
              type="button"
              data-slide="0"
              aria-label="Chọn banner 1"
              class="hero-dot h-2 w-6 rounded-full bg-brand-red transition-all cursor-pointer"
            ></button>
            <button
              type="button"
              data-slide="1"
              aria-label="Chọn banner 2"
              class="hero-dot h-2 w-2.5 rounded-full bg-white/60 hover:bg-white transition-all cursor-pointer"
            ></button>
          </div>
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- SECTION 2: 4 GIÁ TRỊ CAM KẾT (MẪU FLATSOME ICON-BOX NHƯ OTOBAOKHOA)  -->
    <!-- =================================================================== -->
    <section class="w-full py-5 md:py-7 bg-white border-b border-slate-100">
      <div class="pn-container">
        <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 md:gap-4">
          <div class="flex items-start gap-2.5 sm:gap-3 p-3 sm:p-4 rounded-xl bg-brand-light border border-slate-200/80">
            <div class="w-9 h-9 sm:w-10 sm:h-10 rounded-lg bg-brand-navy text-white flex items-center justify-center shrink-0">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
              </svg>
            </div>
            <div class="min-w-0">
              <h3 class="text-xs sm:text-sm font-bold text-brand-navy product-title-safe">Cứu hộ 24/7</h3>
              <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5 leading-snug">Hỗ trợ nhanh mọi lúc mọi nơi</p>
            </div>
          </div>

          <div class="flex items-start gap-2.5 sm:gap-3 p-3 sm:p-4 rounded-xl bg-brand-light border border-slate-200/80">
            <div class="w-9 h-9 sm:w-10 sm:h-10 rounded-lg bg-brand-red text-white flex items-center justify-center shrink-0">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
              </svg>
            </div>
            <div class="min-w-0">
              <h3 class="text-xs sm:text-sm font-bold text-brand-navy product-title-safe">Bảo hành chu đáo</h3>
              <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5 leading-snug">Phụ tùng chính hãng rõ nguồn gốc</p>
            </div>
          </div>

          <div class="flex items-start gap-2.5 sm:gap-3 p-3 sm:p-4 rounded-xl bg-brand-light border border-slate-200/80">
            <div class="w-9 h-9 sm:w-10 sm:h-10 rounded-lg bg-brand-navy text-white flex items-center justify-center shrink-0">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z" />
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
              </svg>
            </div>
            <div class="min-w-0">
              <h3 class="text-xs sm:text-sm font-bold text-brand-navy product-title-safe">Kỹ thuật viên giỏi</h3>
              <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5 leading-snug">Tay nghề cao, thiết bị hiện đại</p>
            </div>
          </div>

          <div class="flex items-start gap-2.5 sm:gap-3 p-3 sm:p-4 rounded-xl bg-brand-light border border-slate-200/80">
            <div class="w-9 h-9 sm:w-10 sm:h-10 rounded-lg bg-brand-red text-white flex items-center justify-center shrink-0">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-6 9l2 2 4-4" />
              </svg>
            </div>
            <div class="min-w-0">
              <h3 class="text-xs sm:text-sm font-bold text-brand-navy product-title-safe">Báo giá minh bạch</h3>
              <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5 leading-snug">Kiểm tra kỹ, duyệt giá trước khi làm</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- SECTION 3: GIỚI THIỆU GARAGE PHƯƠNG NAM (ROW 2 CỘT CHUẨN FLATSOME)  -->
    <!-- =================================================================== -->
    <section id="gioi-thieu" class="w-full py-10 md:py-14 bg-white">
      <div class="pn-container">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-10 items-center">
          <!-- Cột ảnh thực tế xưởng -->
          <div class="lg:col-span-6 grid grid-cols-2 gap-3">
            <div class="col-span-2 rounded-2xl overflow-hidden border border-slate-200 shadow-sm aspect-[16/10] bg-slate-100">
              <img
                src="https://lh3.googleusercontent.com/d/18Gp85lNxNNZByYNICnDDuFpdHqurziU9=w1200"
                alt="Không gian xưởng Garage Phương Nam"
                class="w-full h-full object-cover"
                loading="lazy"
                onerror="handleDriveImgError(this, '18Gp85lNxNNZByYNICnDDuFpdHqurziU9', 'GARAGE PHUONG NAM')"
              />
            </div>
            <div class="rounded-xl overflow-hidden border border-slate-200 shadow-sm aspect-[16/10] bg-slate-100">
              <img
                src="https://lh3.googleusercontent.com/d/1gdvRyDnZcwz_DwPqYPo_Vqexh5_xDEm3=w800"
                alt="Khu vực tiếp nhận sửa chữa Garage Phương Nam"
                class="w-full h-full object-cover"
                loading="lazy"
                onerror="handleDriveImgError(this, '1gdvRyDnZcwz_DwPqYPo_Vqexh5_xDEm3', 'KHU VUC SUA CHUA')"
              />
            </div>
            <div class="rounded-xl overflow-hidden border border-slate-200 shadow-sm aspect-[16/10] bg-slate-100">
              <img
                src="https://lh3.googleusercontent.com/d/1jExzF72wBtUtRnMLuPbChR_xIO2amiqy=w800"
                alt="Kỹ thuật viên sửa chữa ô tô tại Garage Phương Nam"
                class="w-full h-full object-cover"
                loading="lazy"
                onerror="handleDriveImgError(this, '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', 'KY THUAT VIEN')"
              />
            </div>
          </div>

          <!-- Cột nội dung giới thiệu -->
          <div class="lg:col-span-6">
            <p class="text-xs sm:text-sm font-bold uppercase tracking-wider text-brand-red mb-2">
              Về Garage Phương Nam
            </p>
            <h2 class="text-2xl sm:text-3xl font-extrabold text-brand-navy leading-tight mb-4">
              Địa chỉ sửa chữa &amp; chăm sóc ô tô tin cậy tại Điện Ngọc, Điện Bàn, Đà Nẵng
            </h2>
            <p class="text-sm sm:text-base text-slate-600 leading-relaxed mb-4">
              Tọa lạc tại <strong class="text-slate-800">Phan Thanh Giản, Điện Ngọc, Điện Bàn, Đà Nẵng</strong>,
              <strong class="text-slate-800">Garage Phương Nam</strong> tự hào là trung tâm bảo dưỡng và sửa chữa ô tô toàn diện được đông đảo chủ xe trong khu vực tin tưởng lựa chọn.
            </p>
            <p class="text-sm sm:text-base text-slate-600 leading-relaxed mb-6">
              Chúng tôi đầu tư hệ thống cầu nâng tiêu chuẩn, máy chẩn đoán đọc lỗi chuyên dụng và quy trình làm việc rõ ràng. Mọi hạng mục từ thay nhớt bảo dưỡng định kỳ, đại tu động cơ - hộp số, cân chỉnh gầm - lái - phanh đến sửa chữa điện lạnh và cứu hộ 24/7 đều được báo giá minh bạch trước khi thi công.
            </p>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 mb-6">
              <div class="flex items-start gap-2.5 p-3 rounded-xl bg-brand-light border border-slate-200">
                <svg class="w-5 h-5 text-brand-red shrink-0 mt-0.5" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd" />
                </svg>
                <div class="text-xs sm:text-sm">
                  <div class="font-bold text-brand-navy">Thiết bị chẩn đoán hiện đại</div>
                  <div class="text-slate-600 mt-0.5">Đọc lỗi chính xác, xử lý triệt để</div>
                </div>
              </div>
              <div class="flex items-start gap-2.5 p-3 rounded-xl bg-brand-light border border-slate-200">
                <svg class="w-5 h-5 text-brand-red shrink-0 mt-0.5" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd" />
                </svg>
                <div class="text-xs sm:text-sm">
                  <div class="font-bold text-brand-navy">Phụ tùng &amp; dầu nhớt chính hãng</div>
                  <div class="text-slate-600 mt-0.5">Đảm bảo tuổi thọ và vận hành êm ái</div>
                </div>
              </div>
            </div>

            <div class="flex flex-wrap items-center gap-3">
              <a
                href="#bao-gia-form"
                class="inline-flex items-center justify-center px-5 py-2.5 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-sm font-semibold transition-colors"
              >
                Đặt lịch kiểm tra xe
              </a>
              <a
                href="#ban-do-gara"
                class="inline-flex items-center justify-center px-5 py-2.5 rounded-lg border border-slate-300 hover:border-brand-navy text-brand-navy text-sm font-semibold transition-colors"
              >
                Xem bản đồ đường đi
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- SECTION 4: DỊCH VỤ SỬA CHỮA & DANH MỤC SẢN PHẨM/GÓI DỊCH VỤ         -->
    <!-- Chia 2 cột trên điện thoại, tên hiển thị đủ không tràn hay mất chữ  -->
    <!-- =================================================================== -->
    <section id="dich-vu" class="w-full py-10 md:py-14 bg-brand-light border-y border-slate-200/80">
      <div class="pn-container">
        <!-- Tiêu đề mục -->
        <div class="text-center max-w-3xl mx-auto mb-6 md:mb-8">
          <p class="text-xs sm:text-sm font-bold uppercase tracking-wider text-brand-red mb-1.5">
            Dịch vụ sửa chữa
          </p>
          <h2 class="text-2xl sm:text-3xl font-extrabold text-brand-navy mb-2">
            Giải pháp bảo dưỡng &amp; sửa chữa ô tô toàn diện
          </h2>
          <p class="text-xs sm:text-sm md:text-base text-slate-600">
            Chọn danh mục bên dưới để xem chi tiết từng hạng mục dịch vụ tại Garage Phương Nam.
          </p>
        </div>

        <!-- Thanh lọc danh mục dịch vụ gọn nhẹ (chữ nhỏ gọn, không xuống dòng tên danh mục) -->
        <div class="flex items-center justify-start md:justify-center gap-1.5 sm:gap-2 overflow-x-auto no-scrollbar pb-2 mb-6">
          <button type="button" data-cat="all" onclick="selectServiceCategory('all')" class="service-tab cat-pill-btn px-3 py-2 rounded-lg text-xs sm:text-[13px] font-semibold bg-brand-navy text-white border border-brand-navy cursor-pointer">
            Tất cả dịch vụ
          </button>
          <button type="button" data-cat="bao-duong" onclick="selectServiceCategory('bao-duong')" class="service-tab cat-pill-btn px-3 py-2 rounded-lg text-xs sm:text-[13px] font-semibold bg-white text-slate-700 border border-slate-300 hover:border-brand-navy cursor-pointer">
            Bảo dưỡng định kỳ
          </button>
          <button type="button" data-cat="dong-co" onclick="selectServiceCategory('dong-co')" class="service-tab cat-pill-btn px-3 py-2 rounded-lg text-xs sm:text-[13px] font-semibold bg-white text-slate-700 border border-slate-300 hover:border-brand-navy cursor-pointer">
            Động cơ – Hộp số
          </button>
          <button type="button" data-cat="gam-lai-phanh" onclick="selectServiceCategory('gam-lai-phanh')" class="service-tab cat-pill-btn px-3 py-2 rounded-lg text-xs sm:text-[13px] font-semibold bg-white text-slate-700 border border-slate-300 hover:border-brand-navy cursor-pointer">
            Gầm – Lái – Phanh
          </button>
          <button type="button" data-cat="dien-lanh" onclick="selectServiceCategory('dien-lanh')" class="service-tab cat-pill-btn px-3 py-2 rounded-lg text-xs sm:text-[13px] font-semibold bg-white text-slate-700 border border-slate-300 hover:border-brand-navy cursor-pointer">
            Điện – Điện lạnh ô tô
          </button>
          <button type="button" data-cat="cuu-ho" onclick="selectServiceCategory('cuu-ho')" class="service-tab cat-pill-btn px-3 py-2 rounded-lg text-xs sm:text-[13px] font-semibold bg-white text-slate-700 border border-slate-300 hover:border-brand-navy cursor-pointer">
            Cứu hộ ô tô 24/7
          </button>
        </div>

        <!-- Thông báo kết quả tìm kiếm (chỉ hiện khi người dùng tìm kiếm) -->
        <div id="searchStatusBanner" class="hidden mb-5 p-3 rounded-xl bg-white border border-slate-200 flex items-center justify-between gap-3">
          <p id="searchStatusText" class="text-xs sm:text-sm text-slate-700 font-medium"></p>
          <button type="button" onclick="resetSearch()" class="text-xs font-semibold text-brand-red hover:underline shrink-0 cursor-pointer">
            Hiển thị tất cả
          </button>
        </div>

        <!-- Lưới 5 dịch vụ chính + gói sửa chữa chi tiết: 2 cột trên điện thoại, 3-4 cột trên máy tính -->
        <div id="servicesGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4 md:gap-5">
          <!-- Render tự động bằng JS từ dữ liệu chuẩn để hỗ trợ lọc & tìm kiếm tức thì -->
        </div>

        <!-- Trạng thái không có kết quả tìm kiếm -->
        <div id="noServiceFound" class="hidden text-center py-10 bg-white rounded-xl border border-slate-200">
          <p class="text-sm text-slate-600 mb-3">Không tìm thấy dịch vụ phù hợp với từ khóa của bạn.</p>
          <button type="button" onclick="resetSearch()" class="px-4 py-2 rounded-lg bg-brand-navy text-white text-xs sm:text-sm font-semibold cursor-pointer">
            Xem toàn bộ dịch vụ
          </button>
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- SECTION 5: BẢNG GIÁ DỊCH VỤ THAM KHẢO (ĐƠN GIẢN DỄ DỰNG FLATSOME)   -->
    <!-- =================================================================== -->
    <section id="bang-gia" class="w-full py-10 md:py-14 bg-white">
      <div class="pn-container">
        <div class="text-center max-w-3xl mx-auto mb-7">
          <p class="text-xs sm:text-sm font-bold uppercase tracking-wider text-brand-red mb-1.5">
            Bảng giá tham khảo
          </p>
          <h2 class="text-2xl sm:text-3xl font-extrabold text-brand-navy mb-2">
            Bảng giá dịch vụ sửa chữa &amp; bảo dưỡng minh bạch
          </h2>
          <p class="text-xs sm:text-sm md:text-base text-slate-600">
            Mức giá tham khảo cho các dòng xe phổ thông. Kỹ thuật viên kiểm tra thực tế và gửi báo giá chi tiết trước khi thực hiện.
          </p>
        </div>

        <div class="w-full overflow-x-auto rounded-xl border border-slate-200 shadow-sm">
          <table class="w-full text-left border-collapse min-w-[560px]">
            <thead>
              <tr class="bg-brand-navy text-white">
                <th class="py-3.5 px-4 text-xs sm:text-sm font-bold w-1/4">Danh mục dịch vụ</th>
                <th class="py-3.5 px-4 text-xs sm:text-sm font-bold w-2/5">Hạng mục thực hiện</th>
                <th class="py-3.5 px-4 text-xs sm:text-sm font-bold w-1/5">Giá tham khảo</th>
                <th class="py-3.5 px-4 text-xs sm:text-sm font-bold text-right">Đăng ký</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-200 text-xs sm:text-sm">
              <tr class="hover:bg-slate-50 transition-colors">
                <td class="py-3.5 px-4 font-bold text-brand-navy">Bảo dưỡng định kỳ</td>
                <td class="py-3.5 px-4 text-slate-600">Thay nhớt động cơ, lọc nhớt, vệ sinh lọc gió, kiểm tra tổng thể theo cấp 5.000km – 10.000km – 40.000km</td>
                <td class="py-3.5 px-4 font-bold text-brand-red whitespace-nowrap">Từ 450.000đ</td>
                <td class="py-3.5 px-4 text-right">
                  <button type="button" onclick="prefillQuote('Bảo dưỡng định kỳ')" class="px-3 py-1.5 rounded-lg bg-brand-light hover:bg-brand-navy hover:text-white text-brand-navy font-semibold text-xs transition-colors cursor-pointer">
                    Báo giá
                  </button>
                </td>
              </tr>
              <tr class="hover:bg-slate-50 transition-colors">
                <td class="py-3.5 px-4 font-bold text-brand-navy">Sửa chữa Động cơ – Hộp số</td>
                <td class="py-3.5 px-4 text-slate-600">Kiểm tra máy yếu, hao xăng, xử lý rò rỉ chảy nhớt, bảo dưỡng &amp; đại tu động cơ, hộp số tự động/số sàn</td>
                <td class="py-3.5 px-4 font-bold text-brand-red whitespace-nowrap">Kiểm tra báo giá</td>
                <td class="py-3.5 px-4 text-right">
                  <button type="button" onclick="prefillQuote('Sửa chữa Động cơ – Hộp số')" class="px-3 py-1.5 rounded-lg bg-brand-light hover:bg-brand-navy hover:text-white text-brand-navy font-semibold text-xs transition-colors cursor-pointer">
                    Báo giá
                  </button>
                </td>
              </tr>
              <tr class="hover:bg-slate-50 transition-colors">
                <td class="py-3.5 px-4 font-bold text-brand-navy">Hệ thống Gầm – Lái – Phanh</td>
                <td class="py-3.5 px-4 text-slate-600">Cân chỉnh thước lái, thay phuộc giảm xóc, bảo dưỡng hệ thống phanh (thắng), thay rô-tuyn &amp; cao su gầm</td>
                <td class="py-3.5 px-4 font-bold text-brand-red whitespace-nowrap">Từ 350.000đ</td>
                <td class="py-3.5 px-4 text-right">
                  <button type="button" onclick="prefillQuote('Sửa chữa Hệ thống Gầm – Lái – Phanh')" class="px-3 py-1.5 rounded-lg bg-brand-light hover:bg-brand-navy hover:text-white text-brand-navy font-semibold text-xs transition-colors cursor-pointer">
                    Báo giá
                  </button>
                </td>
              </tr>
              <tr class="hover:bg-slate-50 transition-colors">
                <td class="py-3.5 px-4 font-bold text-brand-navy">Điện – Điện lạnh ô tô</td>
                <td class="py-3.5 px-4 text-slate-600">Vệ sinh dàn lạnh, bơm gas điều hòa chính hãng, đọc lỗi bằng máy chẩn đoán chuyên dụng, sửa máy phát/củ đề</td>
                <td class="py-3.5 px-4 font-bold text-brand-red whitespace-nowrap">Từ 300.000đ</td>
                <td class="py-3.5 px-4 text-right">
                  <button type="button" onclick="prefillQuote('Điện – Điện lạnh ô tô')" class="px-3 py-1.5 rounded-lg bg-brand-light hover:bg-brand-navy hover:text-white text-brand-navy font-semibold text-xs transition-colors cursor-pointer">
                    Báo giá
                  </button>
                </td>
              </tr>
              <tr class="hover:bg-slate-50 transition-colors">
                <td class="py-3.5 px-4 font-bold text-brand-navy">Cứu hộ ô tô 24/7</td>
                <td class="py-3.5 px-4 text-slate-600">Kích bình ắc quy tận nơi, thay lốp dự phòng, cẩu kéo xe gặp sự cố về xưởng hỗ trợ 24/7</td>
                <td class="py-3.5 px-4 font-bold text-brand-red whitespace-nowrap">Từ 200.000đ</td>
                <td class="py-3.5 px-4 text-right">
                  <button type="button" onclick="prefillQuote('Cứu hộ ô tô 24/7')" class="px-3 py-1.5 rounded-lg bg-brand-light hover:bg-brand-navy hover:text-white text-brand-navy font-semibold text-xs transition-colors cursor-pointer">
                    Gọi cứu hộ
                  </button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- SECTION 6: HÌNH ẢNH THỰC TẾ TẠI GARAGE PHƯƠNG NAM (9 ẢNH THỰC TẾ)   -->
    <!-- =================================================================== -->
    <section id="hinh-anh-thuc-te" class="w-full py-10 md:py-14 bg-brand-light border-y border-slate-200/80">
      <div class="pn-container">
        <div class="text-center max-w-3xl mx-auto mb-7">
          <p class="text-xs sm:text-sm font-bold uppercase tracking-wider text-brand-red mb-1.5">
            Hình ảnh thực tế
          </p>
          <h2 class="text-2xl sm:text-3xl font-extrabold text-brand-navy mb-2">
            Hoạt động sửa chữa thực tế tại Garage Phương Nam
          </h2>
          <p class="text-xs sm:text-sm md:text-base text-slate-600">
            Nhấn vào từng hình ảnh để xem rõ quy trình làm việc và cơ sở vật chất thực tế tại xưởng.
          </p>
        </div>

        <!-- Lưới 9 ảnh thực tế: 2 cột trên điện thoại, 3 cột trên máy tính -->
        <div id="galleryGrid" class="grid grid-cols-2 md:grid-cols-3 gap-2.5 sm:gap-4">
          <!-- Render từ mảng 9 ảnh Google Drive thực tế -->
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- SECTION 7: LOGO CÁC DÒNG XE & ĐỐI TÁC PHỤ TÙNG TỰ TRƯỢT 3 GIÂY       -->
    <!-- =================================================================== -->
    <section class="w-full py-8 md:py-10 bg-white border-b border-slate-200/80">
      <div class="pn-container">
        <div class="flex flex-col sm:flex-row items-center justify-between gap-2 mb-5">
          <h2 class="text-base sm:text-lg font-extrabold text-brand-navy text-center sm:text-left">
            Tiếp nhận sửa chữa đa dạng các dòng xe &amp; sử dụng phụ tùng uy tín
          </h2>
          <span class="text-xs text-slate-500">Tự động chuyển mỗi 3 giây</span>
        </div>

        <div class="relative overflow-hidden rounded-xl border border-slate-200 bg-brand-light p-3 sm:p-4">
          <div id="brandLogoTrack" class="flex transition-transform duration-500 ease-in-out">
            <!-- Render các nhóm logo thương hiệu xe & dầu nhớt chính hãng -->
          </div>
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- SECTION 8: DANH MỤC BÀI VIẾT & TIN TỨC TRANG CHỦ                    -->
    <!-- =================================================================== -->
    <section id="tin-tuc" class="w-full py-10 md:py-14 bg-white">
      <div class="pn-container">
        <div class="text-center max-w-3xl mx-auto mb-6">
          <p class="text-xs sm:text-sm font-bold uppercase tracking-wider text-brand-red mb-1.5">
            Tin tức &amp; Cẩm nang
          </p>
          <h2 class="text-2xl sm:text-3xl font-extrabold text-brand-navy mb-2">
            Danh mục bài viết kiến thức chăm sóc ô tô
          </h2>
          <p class="text-xs sm:text-sm md:text-base text-slate-600">
            Chia sẻ kinh nghiệm bảo dưỡng định kỳ, nhận biết dấu hiệu hư hỏng và mẹo lái xe an toàn từ đội ngũ kỹ thuật Garage Phương Nam.
          </p>
        </div>

        <!-- Danh mục bài viết trang chủ gọn gàng -->
        <div class="flex items-center justify-start md:justify-center gap-1.5 sm:gap-2 overflow-x-auto no-scrollbar pb-2 mb-6">
          <button type="button" data-news-cat="all" onclick="filterNewsCategory('all')" class="news-tab cat-pill-btn px-3 py-2 rounded-lg text-xs sm:text-[13px] font-semibold bg-brand-navy text-white border border-brand-navy cursor-pointer">
            Tất cả bài viết
          </button>
          <button type="button" data-news-cat="bao-duong" onclick="filterNewsCategory('bao-duong')" class="news-tab cat-pill-btn px-3 py-2 rounded-lg text-xs sm:text-[13px] font-semibold bg-white text-slate-700 border border-slate-300 hover:border-brand-navy cursor-pointer">
            Kinh nghiệm bảo dưỡng
          </button>
          <button type="button" data-news-cat="ky-thuat" onclick="filterNewsCategory('ky-thuat')" class="news-tab cat-pill-btn px-3 py-2 rounded-lg text-xs sm:text-[13px] font-semibold bg-white text-slate-700 border border-slate-300 hover:border-brand-navy cursor-pointer">
            Kỹ thuật sửa chữa
          </button>
          <button type="button" data-news-cat="an-toan" onclick="filterNewsCategory('an-toan')" class="news-tab cat-pill-btn px-3 py-2 rounded-lg text-xs sm:text-[13px] font-semibold bg-white text-slate-700 border border-slate-300 hover:border-brand-navy cursor-pointer">
            Cẩm nang an toàn
          </button>
        </div>

        <!-- Lưới bài viết: 2 cột trên điện thoại, 3 cột trên máy tính -->
        <div id="newsGrid" class="grid grid-cols-2 lg:grid-cols-3 gap-2.5 sm:gap-5">
          <!-- Render từ danh sách bài viết với 3 ảnh tin tức Google Drive -->
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- SECTION 9: FORM YÊU CẦU BÁO GIÁ + FANPAGE FACEBOOK + GOOGLE MAPS    -->
    <!-- =================================================================== -->
    <section id="lien-he" class="w-full py-10 md:py-14 bg-brand-light border-t border-slate-200">
      <div class="pn-container">
        <div class="text-center max-w-3xl mx-auto mb-8">
          <p class="text-xs sm:text-sm font-bold uppercase tracking-wider text-brand-red mb-1.5">
            Liên hệ &amp; Đặt lịch
          </p>
          <h2 class="text-2xl sm:text-3xl font-extrabold text-brand-navy mb-2">
            Yêu cầu tư vấn, báo giá &amp; Kết nối Garage Phương Nam
          </h2>
          <p class="text-xs sm:text-sm md:text-base text-slate-600">
            Để lại thông tin dòng xe và tình trạng cần kiểm tra, đội ngũ kỹ thuật sẽ liên hệ báo giá chi tiết trong thời gian sớm nhất.
          </p>
        </div>

        <!-- Hàng 1: Form yêu cầu báo giá (trái) + Fanpage Facebook & Thông tin liên hệ (phải) -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 mb-8">
          <!-- Form yêu cầu & báo giá trang chủ -->
          <div id="bao-gia-form" class="lg:col-span-7 bg-white rounded-2xl border border-slate-200 shadow-sm p-5 sm:p-7">
            <h3 class="text-lg sm:text-xl font-extrabold text-brand-navy mb-1">
              Gửi yêu cầu tư vấn &amp; nhận báo giá miễn phí
            </h3>
            <p class="text-xs sm:text-sm text-slate-500 mb-5">
              Vui lòng điền đầy đủ thông tin bên dưới để được ưu tiên tiếp nhận tại xưởng.
            </p>

            <form id="quoteRequestForm" class="space-y-4">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="customerName" class="block text-xs sm:text-sm font-semibold text-slate-700 mb-1.5">
                    Họ và tên <span class="text-brand-red">*</span>
                  </label>
                  <input
                    id="customerName"
                    type="text"
                    required
                    placeholder="Ví dụ: Anh Nguyễn Văn Minh"
                    class="w-full h-11 px-3.5 text-sm rounded-lg border border-slate-300 focus:outline-none focus:border-brand-navy focus:ring-2 focus:ring-brand-navy/15"
                  />
                </div>
                <div>
                  <label for="customerPhone" class="block text-xs sm:text-sm font-semibold text-slate-700 mb-1.5">
                    Số điện thoại / Zalo <span class="text-brand-red">*</span>
                  </label>
                  <input
                    id="customerPhone"
                    type="tel"
                    required
                    placeholder="Ví dụ: 0985.156.223"
                    class="w-full h-11 px-3.5 text-sm rounded-lg border border-slate-300 focus:outline-none focus:border-brand-navy focus:ring-2 focus:ring-brand-navy/15"
                  />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="carModel" class="block text-xs sm:text-sm font-semibold text-slate-700 mb-1.5">
                    Dòng xe &amp; đời xe
                  </label>
                  <input
                    id="carModel"
                    type="text"
                    placeholder="Ví dụ: Toyota Vios 2021, Mazda 3..."
                    class="w-full h-11 px-3.5 text-sm rounded-lg border border-slate-300 focus:outline-none focus:border-brand-navy focus:ring-2 focus:ring-brand-navy/15"
                  />
                </div>
                <div>
                  <label for="serviceSelect" class="block text-xs sm:text-sm font-semibold text-slate-700 mb-1.5">
                    Dịch vụ cần báo giá
                  </label>
                  <select
                    id="serviceSelect"
                    class="w-full h-11 px-3.5 text-sm rounded-lg border border-slate-300 bg-white focus:outline-none focus:border-brand-navy focus:ring-2 focus:ring-brand-navy/15"
                  >
                    <option value="Bảo dưỡng định kỳ">Bảo dưỡng định kỳ (5.000km - 40.000km)</option>
                    <option value="Sửa chữa Động cơ – Hộp số">Sửa chữa Động cơ – Hộp số</option>
                    <option value="Sửa chữa Hệ thống Gầm – Lái – Phanh">Sửa chữa Hệ thống Gầm – Lái – Phanh</option>
                    <option value="Điện – Điện lạnh ô tô">Điện – Điện lạnh ô tô</option>
                    <option value="Cứu hộ ô tô 24/7">Cứu hộ ô tô 24/7</option>
                    <option value="Tư vấn kiểm tra tổng quát">Tư vấn kiểm tra tổng quát</option>
                  </select>
                </div>
              </div>

              <div>
                <label for="issueNote" class="block text-xs sm:text-sm font-semibold text-slate-700 mb-1.5">
                  Mô tả tình trạng xe hoặc yêu cầu cụ thể
                </label>
                <textarea
                  id="issueNote"
                  rows="3"
                  placeholder="Mô tả triệu chứng xe (ví dụ: điều hòa mát yếu, kêu gầm khi đi qua ổ gà, cần thay nhớt định kỳ...)"
                  class="w-full p-3.5 text-sm rounded-lg border border-slate-300 focus:outline-none focus:border-brand-navy focus:ring-2 focus:ring-brand-navy/15"
                ></textarea>
              </div>

              <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 pt-1">
                <button
                  type="submit"
                  class="w-full sm:w-auto px-6 py-3 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-sm font-bold shadow transition-colors cursor-pointer"
                >
                  Gửi yêu cầu báo giá
                </button>
                <p class="text-xs text-slate-500">
                  Hoặc gọi trực tiếp: <a href="tel:0985156223" class="font-bold text-brand-navy hover:text-brand-red">0985.156.223</a>
                </p>
              </div>
            </form>
          </div>

          <!-- Fanpage Facebook & Thông tin liên hệ trực tiếp -->
          <div class="lg:col-span-5 flex flex-col gap-5">
            <!-- Thông tin liên hệ -->
            <div class="bg-white rounded-2xl border border-slate-200 shadow-sm p-5">
              <h3 class="text-base sm:text-lg font-extrabold text-brand-navy mb-3.5">
                Thông tin Garage Phương Nam
              </h3>
              <ul class="space-y-3 text-xs sm:text-sm text-slate-700 list-none m-0 p-0">
                <li class="flex items-start gap-2.5">
                  <svg class="w-4 h-4 text-brand-red shrink-0 mt-0.5" fill="currentColor" viewBox="0 0 20 20">
                    <path fill-rule="evenodd" d="M5.05 4.05a7 7 0 119.9 9.9L10 18.9l-4.95-4.95a7 7 0 010-9.9zM10 11a2 2 0 100-4 2 2 0 000 4z" clip-rule="evenodd" />
                  </svg>
                  <span><strong>Địa chỉ:</strong> Phan Thanh Giản, Điện Ngọc, Điện Bàn, Đà Nẵng</span>
                </li>
                <li class="flex items-start gap-2.5">
                  <svg class="w-4 h-4 text-brand-red shrink-0 mt-0.5" fill="currentColor" viewBox="0 0 20 20">
                    <path d="M2 3a1 1 0 011-1h2.153a1 1 0 01.986.836l.74 4.435a1 1 0 01-.54 1.06l-1.548.773a11.037 11.037 0 006.105 6.105l.774-1.548a1 1 0 011.059-.54l4.435.74a1 1 0 01.836.986V17a1 1 0 01-1 1h-2C7.82 18 2 12.18 2 5V3z" />
                  </svg>
                  <span>
                    <strong>Hotline / Zalo:</strong>
                    <a href="tel:0985156223" class="font-bold text-brand-red hover:underline">0985.156.223</a>
                  </span>
                </li>
                <li class="flex items-start gap-2.5">
                  <svg class="w-4 h-4 text-brand-red shrink-0 mt-0.5" fill="currentColor" viewBox="0 0 20 20">
                    <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm1-12a1 1 0 10-2 0v4a1 1 0 00.293.707l2.828 2.829a1 1 0 101.415-1.415L11 9.586V6z" clip-rule="evenodd" />
                  </svg>
                  <span><strong>Thời gian hoạt động:</strong> Mở cửa 24/7 (Hỗ trợ cứu hộ cả ngày lễ &amp; cuối tuần)</span>
                </li>
                <li class="flex items-start gap-2.5">
                  <svg class="w-4 h-4 text-brand-red shrink-0 mt-0.5" fill="currentColor" viewBox="0 0 20 20">
                    <path fill-rule="evenodd" d="M4.083 9h1.946c.089-1.546.383-2.97.837-4.118A6.004 6.004 0 004.083 9zM10 2a8 8 0 100 16 8 8 0 000-16zm0 2c-.076 0-.232.032-.465.262-.238.234-.497.623-.737 1.182-.389.907-.673 2.142-.766 3.556h3.936c-.093-1.414-.377-2.649-.766-3.556-.24-.56-.5-.948-.737-1.182C10.232 4.032 10.076 4 10 4zm3.971 5c-.089-1.546-.383-2.97-.837-4.118A6.004 6.004 0 0115.917 9h-1.946zm-2.003 2H8.032c.093 1.414.377 2.649.766 3.556.24.56.5.948.737 1.182.233.23.389.262.465.262.076 0 .232-.032.465-.262.238-.234.498-.623.737-1.182.389-.907.673-2.142.766-3.556zm1.166 4.118c.454-1.147.748-2.572.837-4.118h1.946a6.004 6.004 0 01-2.783 4.118zm-6.268 0C6.412 13.97 6.118 12.546 6.03 11H4.083a6.004 6.004 0 002.783 4.118z" clip-rule="evenodd" />
                  </svg>
                  <span><strong>Website:</strong> garagephuongnam.com</span>
                </li>
              </ul>
            </div>

            <!-- Khối Fanpage Facebook ngay ngoài trang chủ -->
            <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden flex-1 flex flex-col">
              <div class="relative h-28 sm:h-32 w-full bg-brand-navy overflow-hidden">
                <img
                  src="https://lh3.googleusercontent.com/d/1gdvRyDnZcwz_DwPqYPo_Vqexh5_xDEm3=w900"
                  alt="Ảnh bìa Fanpage Garage Phương Nam"
                  class="w-full h-full object-cover opacity-75"
                  loading="lazy"
                  onerror="handleDriveImgError(this, '1gdvRyDnZcwz_DwPqYPo_Vqexh5_xDEm3', 'FANPAGE GARAGE PHUONG NAM')"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/35 to-transparent"></div>
                <div class="absolute bottom-3 left-3 right-3 flex items-center gap-3">
                  <div class="w-12 h-12 rounded-xl bg-white p-1 border-2 border-white shadow shrink-0 flex items-center justify-center overflow-hidden">
                    <img
                      src="https://lh3.googleusercontent.com/d/1Op6jQA9UG3ksYcSbB6JzeRhjQzwuyXWH=w256"
                      alt="Avatar Fanpage Garage Phương Nam"
                      class="w-full h-full object-contain"
                      onerror="handleDriveImgError(this, '1Op6jQA9UG3ksYcSbB6JzeRhjQzwuyXWH', 'PN')"
                    />
                  </div>
                  <div class="min-w-0 text-white">
                    <h4 class="text-sm sm:text-base font-bold leading-tight truncate">
                      Garage Ô Tô Phương Nam
                    </h4>
                    <p class="text-[11px] sm:text-xs text-slate-200 truncate">
                      facebook.com/tu.vuongtrong
                    </p>
                  </div>
                </div>
              </div>

              <div class="p-4 flex-1 flex flex-col justify-between gap-3">
                <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                  Theo dõi Fanpage chính thức để cập nhật hình ảnh sửa chữa thực tế mỗi ngày, ưu đãi bảo dưỡng định kỳ và nhắn tin tư vấn kỹ thuật trực tiếp.
                </p>
                <div class="flex flex-wrap items-center gap-2.5">
                  <a
                    href="https://www.facebook.com/tu.vuongtrong"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-lg bg-[#1877f2] hover:bg-[#1464cc] text-white text-xs sm:text-sm font-semibold transition-colors"
                  >
                    <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24">
                      <path d="M22.675 0H1.325C.593 0 0 .593 0 1.325v21.351C0 23.407.593 24 1.325 24H12.82v-9.294H9.692v-3.622h3.128V8.413c0-3.1 1.893-4.788 4.659-4.788 1.325 0 2.463.099 2.795.143v3.24l-1.918.001c-1.504 0-1.795.715-1.795 1.763v2.313h3.587l-.467 3.622h-3.12V24h6.116c.73 0 1.323-.593 1.323-1.325V1.325C24 .593 23.407 0 22.675 0z" />
                    </svg>
                    <span>Truy cập Fanpage</span>
                  </a>
                  <a
                    href="https://zalo.me/0985156223"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex items-center justify-center gap-1.5 px-4 py-2.5 rounded-lg bg-[#0068ff] hover:bg-[#0054cc] text-white text-xs sm:text-sm font-semibold transition-colors"
                  >
                    <span>Chat Zalo</span>
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Hàng 2: Bản đồ Google Maps hiển thị trực tiếp ngoài trang chủ -->
        <div id="ban-do-gara" class="w-full bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="p-4 sm:p-5 border-b border-slate-200 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <div>
              <h3 class="text-base sm:text-lg font-extrabold text-brand-navy">
                Bản đồ chỉ đường đến Garage Phương Nam
              </h3>
              <p class="text-xs sm:text-sm text-slate-600 mt-0.5">
                Phan Thanh Giản, Điện Ngọc, Điện Bàn, Đà Nẵng — Hotline: 0985.156.223
              </p>
            </div>
            <a
              href="https://www.google.com/maps/search/?api=1&amp;query=GARAGE+%C3%94+T%C3%94+PH%C6%AF%C6%A0NG+NAM+Phan+Thanh+Gi%E1%BA%A3n+%C4%90i%E1%BB%87n+Ng%E1%BB%8Dc+%C4%90i%E1%BB%87n+B%C3%A0n"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center justify-center gap-2 px-4 py-2 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs sm:text-sm font-semibold shrink-0 transition-colors"
            >
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
              </svg>
              <span>Mở trên Google Maps</span>
            </a>
          </div>
          <div class="w-full h-[290px] sm:h-[360px] md:h-[420px] bg-slate-100">
            <iframe
              title="Bản đồ Google Maps Garage Phương Nam"
              src="https://maps.google.com/maps?q=GARAGE%20%C3%94%20T%C3%94%20PH%C6%AF%C6%A0NG%20NAM%20%C4%90i%E1%BB%87n%20Ng%E1%BB%8Dc%20%C4%90i%E1%BB%87n%20B%C3%A0n&amp;t=&amp;z=15&amp;ie=UTF8&amp;iwloc=&amp;output=embed"
              width="100%"
              height="100%"
              style="border:0; display:block;"
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
              allowfullscreen
            ></iframe>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- ===================================================================== -->
  <!-- FOOTER CHUẨN FLATSOME GỌN ĐẸP                                         -->
  <!-- ===================================================================== -->
  <footer class="w-full bg-brand-navyDark text-slate-300 pt-10 pb-6 border-t border-slate-800">
    <div class="pn-container">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-7 pb-8 border-b border-slate-800">
        <!-- Cột 1: Thông tin thương hiệu -->
        <div>
          <div class="inline-flex items-center gap-2.5 bg-white px-2.5 py-1.5 rounded-lg mb-3">
            <img
              src="https://lh3.googleusercontent.com/d/1Op6jQA9UG3ksYcSbB6JzeRhjQzwuyXWH=w300"
              alt="Logo Garage Phương Nam"
              class="h-8 w-auto object-contain"
              onerror="handleDriveImgError(this, '1Op6jQA9UG3ksYcSbB6JzeRhjQzwuyXWH', 'PN')"
            />
            <span class="text-xs font-extrabold text-brand-navy">GARAGE PHƯƠNG NAM</span>
          </div>
          <p class="text-xs sm:text-sm text-slate-400 leading-relaxed mb-3">
            Trung tâm sửa chữa, bảo dưỡng ô tô uy tín và cứu hộ 24/7 tại khu vực Điện Ngọc, Điện Bàn, Đà Nẵng. Tận tâm trên từng chi tiết kỹ thuật.
          </p>
          <p class="text-xs text-slate-400">
            Website: <strong class="text-white">garagephuongnam.com</strong>
          </p>
        </div>

        <!-- Cột 2: Dịch vụ sửa chữa -->
        <div>
          <h4 class="text-sm font-bold text-white uppercase tracking-wide mb-3.5">
            Dịch vụ sửa chữa
          </h4>
          <ul class="space-y-2 text-xs sm:text-sm list-none m-0 p-0">
            <li><a href="#dich-vu" onclick="selectServiceCategory('bao-duong')" class="hover:text-white transition-colors">Bảo dưỡng định kỳ</a></li>
            <li><a href="#dich-vu" onclick="selectServiceCategory('dong-co')" class="hover:text-white transition-colors">Sửa chữa Động cơ – Hộp số</a></li>
            <li><a href="#dich-vu" onclick="selectServiceCategory('gam-lai-phanh')" class="hover:text-white transition-colors">Hệ thống Gầm – Lái – Phanh</a></li>
            <li><a href="#dich-vu" onclick="selectServiceCategory('dien-lanh')" class="hover:text-white transition-colors">Điện – Điện lạnh ô tô</a></li>
            <li><a href="#dich-vu" onclick="selectServiceCategory('cuu-ho')" class="hover:text-white transition-colors">Cứu hộ ô tô 24/7</a></li>
          </ul>
        </div>

        <!-- Cột 3: Danh mục trang -->
        <div>
          <h4 class="text-sm font-bold text-white uppercase tracking-wide mb-3.5">
            Danh mục trang web
          </h4>
          <ul class="space-y-2 text-xs sm:text-sm list-none m-0 p-0">
            <li><a href="#trang-chu" class="hover:text-white transition-colors">Trang chủ</a></li>
            <li><a href="#gioi-thieu" class="hover:text-white transition-colors">Giới thiệu</a></li>
            <li><a href="#bang-gia" class="hover:text-white transition-colors">Bảng giá dịch vụ</a></li>
            <li><a href="#tin-tuc" class="hover:text-white transition-colors">Tin tức &amp; Cẩm nang</a></li>
            <li><a href="#lien-he" class="hover:text-white transition-colors">Liên hệ &amp; Đặt lịch</a></li>
          </ul>
        </div>

        <!-- Cột 4: Liên hệ -->
        <div>
          <h4 class="text-sm font-bold text-white uppercase tracking-wide mb-3.5">
            Thông tin liên hệ
          </h4>
          <ul class="space-y-2.5 text-xs sm:text-sm list-none m-0 p-0">
            <li>Địa chỉ: Phan Thanh Giản, Điện Ngọc, Điện Bàn, Đà Nẵng</li>
            <li>
              Hotline / Zalo:
              <a href="tel:0985156223" class="text-white font-bold hover:text-brand-red transition-colors">0985.156.223</a>
            </li>
            <li>
              Fanpage:
              <a href="https://www.facebook.com/tu.vuongtrong" target="_blank" rel="noopener noreferrer" class="text-white hover:underline">Garage Phương Nam</a>
            </li>
            <li>Giờ làm việc: Phục vụ &amp; cứu hộ 24/7</li>
          </ul>
        </div>
      </div>

      <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-400 text-center sm:text-left">
        <p>© 2026 Garage Phương Nam (garagephuongnam.com). Bảo lưu mọi quyền.</p>
        <p>Phan Thanh Giản, Điện Ngọc, Điện Bàn, Đà Nẵng</p>
      </div>
    </div>
  </footer>

  <!-- ===================================================================== -->
  <!-- CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE                      -->
  <!-- Tương thích hoàn hảo trên cả máy tính và điện thoại                   -->
  <!-- ===================================================================== -->

  <!-- Phiên bản Máy tính & Tablet: Nút nổi bên góc phải dưới -->
  <div class="hidden md:flex fixed right-4 bottom-5 z-40 flex-col items-end gap-2.5">
    <!-- Nút Facebook -->
    <a
      href="https://www.facebook.com/tu.vuongtrong"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Liên hệ Facebook Garage Phương Nam"
      class="group flex items-center gap-2 bg-[#1877f2] hover:bg-[#1464cc] text-white pl-3.5 pr-4 py-2.5 rounded-full shadow-lg transition-all"
    >
      <svg class="w-5 h-5 fill-current shrink-0" viewBox="0 0 24 24">
        <path d="M22.675 0H1.325C.593 0 0 .593 0 1.325v21.351C0 23.407.593 24 1.325 24H12.82v-9.294H9.692v-3.622h3.128V8.413c0-3.1 1.893-4.788 4.659-4.788 1.325 0 2.463.099 2.795.143v3.24l-1.918.001c-1.504 0-1.795.715-1.795 1.763v2.313h3.587l-.467 3.622h-3.12V24h6.116c.73 0 1.323-.593 1.323-1.325V1.325C24 .593 23.407 0 22.675 0z" />
      </svg>
      <span class="text-xs font-bold whitespace-nowrap">Facebook</span>
    </a>

    <!-- Nút Zalo -->
    <a
      href="https://zalo.me/0985156223"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Nhắn Zalo Garage Phương Nam"
      class="group flex items-center gap-2 bg-[#0068ff] hover:bg-[#0054cc] text-white pl-3.5 pr-4 py-2.5 rounded-full shadow-lg transition-all"
    >
      <span class="w-5 h-5 rounded-full bg-white text-[#0068ff] font-extrabold text-[10px] flex items-center justify-center shrink-0">Zalo</span>
      <span class="text-xs font-bold whitespace-nowrap">Chat Zalo</span>
    </a>

    <!-- Nút Hotline -->
    <a
      href="tel:0985156223"
      aria-label="Gọi Hotline 0985.156.223"
      class="hotline-pulse flex items-center gap-2 bg-brand-red hover:bg-brand-redDark text-white pl-3.5 pr-4 py-2.5 rounded-full shadow-xl transition-all"
    >
      <svg class="w-5 h-5 shrink-0" fill="currentColor" viewBox="0 0 20 20">
        <path d="M2 3a1 1 0 011-1h2.153a1 1 0 01.986.836l.74 4.435a1 1 0 01-.54 1.06l-1.548.773a11.037 11.037 0 006.105 6.105l.774-1.548a1 1 0 011.059-.54l4.435.74a1 1 0 01.836.986V17a1 1 0 01-1 1h-2C7.82 18 2 12.18 2 5V3z" />
      </svg>
      <span class="text-xs font-extrabold whitespace-nowrap">0985.156.223</span>
    </a>
  </div>

  <!-- Phiên bản Điện thoại: Thanh liên hệ nổi bật dưới đáy màn hình, vừa khít 100%, không lệch viền -->
  <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-200 shadow-[0_-4px_16px_rgba(0,0,0,0.08)] px-2 py-2">
    <div class="grid grid-cols-3 gap-2 w-full">
      <a
        href="tel:0985156223"
        class="flex items-center justify-center gap-1.5 py-2.5 px-2 rounded-xl bg-brand-red text-white text-xs font-bold shadow-sm active:scale-95 transition-transform"
      >
        <svg class="w-4 h-4 shrink-0" fill="currentColor" viewBox="0 0 20 20">
          <path d="M2 3a1 1 0 011-1h2.153a1 1 0 01.986.836l.74 4.435a1 1 0 01-.54 1.06l-1.548.773a11.037 11.037 0 006.105 6.105l.774-1.548a1 1 0 011.059-.54l4.435.74a1 1 0 01.836.986V17a1 1 0 01-1 1h-2C7.82 18 2 12.18 2 5V3z" />
        </svg>
        <span>Hotline</span>
      </a>
      <a
        href="https://zalo.me/0985156223"
        target="_blank"
        rel="noopener noreferrer"
        class="flex items-center justify-center gap-1.5 py-2.5 px-2 rounded-xl bg-[#0068ff] text-white text-xs font-bold shadow-sm active:scale-95 transition-transform"
      >
        <span class="w-4 h-4 rounded-full bg-white text-[#0068ff] font-extrabold text-[9px] flex items-center justify-center shrink-0">Z</span>
        <span>Zalo</span>
      </a>
      <a
        href="https://www.facebook.com/tu.vuongtrong"
        target="_blank"
        rel="noopener noreferrer"
        class="flex items-center justify-center gap-1.5 py-2.5 px-2 rounded-xl bg-[#1877f2] text-white text-xs font-bold shadow-sm active:scale-95 transition-transform"
      >
        <svg class="w-4 h-4 fill-current shrink-0" viewBox="0 0 24 24">
          <path d="M22.675 0H1.325C.593 0 0 .593 0 1.325v21.351C0 23.407.593 24 1.325 24H12.82v-9.294H9.692v-3.622h3.128V8.413c0-3.1 1.893-4.788 4.659-4.788 1.325 0 2.463.099 2.795.143v3.24l-1.918.001c-1.504 0-1.795.715-1.795 1.763v2.313h3.587l-.467 3.622h-3.12V24h6.116c.73 0 1.323-.593 1.323-1.325V1.325C24 .593 23.407 0 22.675 0z" />
        </svg>
        <span>Facebook</span>
      </a>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- MODAL XEM CHI TIẾT DỊCH VỤ / BÀI VIẾT / ẢNH THỰC TẾ / THÔNG BÁO        -->
  <!-- ===================================================================== -->
  <div id="contentModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/70 p-3 sm:p-5 backdrop-blur-xs">
    <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl border border-slate-200 relative">
      <button
        type="button"
        onclick="closeContentModal()"
        aria-label="Đóng cửa sổ"
        class="sticky top-3 float-right mr-3 mt-3 z-10 w-9 h-9 rounded-full bg-slate-100 hover:bg-brand-red hover:text-white text-slate-700 flex items-center justify-center transition-colors cursor-pointer"
      >
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
      <div id="contentModalBody" class="p-5 sm:p-6"></div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- JAVASCRIPT: TẢI ẢNH AN TOÀN, SLIDER 3 GIÂY, LỌC DANH MỤC, FORM & MODAL -->
  <!-- ===================================================================== -->
  <script>
    /**
     * Hàm dự phòng tải ảnh Google Drive đa tầng để không bao giờ bị vỡ ảnh
     */
    function handleDriveImgError(imgElement, fileId, fallbackLabel) {
      try {
        const attempt = parseInt(imgElement.dataset.fallbackStep || '0', 10);
        if (attempt === 0) {
          imgElement.dataset.fallbackStep = '1';
          imgElement.src = `https://drive.google.com/thumbnail?id=${fileId}&sz=w1200`;
        } else if (attempt === 1) {
          imgElement.dataset.fallbackStep = '2';
          imgElement.src = `https://drive.google.com/uc?export=view&id=${fileId}`;
        } else {
          imgElement.onerror = null;
          const safeText = encodeURIComponent(fallbackLabel || 'GARAGE PHUONG NAM');
          imgElement.src = `https://placehold.co/800x600/0f2342/ffffff?text=${safeText}`;
        }
      } catch (err) {
        imgElement.onerror = null;
      }
    }

    function driveUrl(fileId, width = 900) {
      return `https://lh3.googleusercontent.com/d/${fileId}=w${width}`;
    }

    /* ===================================================================== */
    /* DỮ LIỆU DỊCH VỤ & SẢN PHẨM SỬA CHỮA CHUẨN THEO 5 DANH MỤC             */
    /* ===================================================================== */
    const servicesData = [
      {
        id: 'sv-1',
        category: 'bao-duong',
        categoryLabel: 'Bảo dưỡng định kỳ',
        title: 'Bảo dưỡng định kỳ cấp 5.000km – 10.000km – 40.000km',
        price: 'Từ 450.000đ',
        fileId: '1a3CRD0OD18IqYnifu1aszKoBytwDypd0',
        shortDesc: 'Thay nhớt động cơ, lọc nhớt, lọc gió, kiểm tra hệ thống an toàn theo đúng quy chuẩn.',
        details: [
          'Thay nhớt máy chính hãng phù hợp từng dòng xe (Castrol, Mobil 1, Total, Idemitsu...).',
          'Thay lọc nhớt, vệ sinh hoặc thay mới lọc gió động cơ và lọc gió điều hòa.',
          'Kiểm tra nước làm mát, dầu phanh, dầu trợ lực lái, tình trạng lốp và bình ắc quy.',
          'Bảo dưỡng các cấp lớn 20.000km – 40.000km – 80.000km đầy đủ hạng mục.'
        ]
      },
      {
        id: 'sv-2',
        category: 'dong-co',
        categoryLabel: 'Động cơ – Hộp số',
        title: 'Sửa chữa Động cơ – Đại tu máy & Hộp số tự động/số sàn',
        price: 'Kiểm tra báo giá',
        fileId: '1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX',
        shortDesc: 'Đại tu máy, sửa hộp số tự động/số sàn, xử lý triệt để chảy nhớt, máy yếu, hao xăng.',
        details: [
          'Kiểm tra nguyên nhân động cơ rung giật, máy yếu, hao nhiên liệu, nóng máy.',
          'Xử lý triệt để tình trạng rò rỉ, chảy nhớt mặt máy, phớt trục cơ, cacte.',
          'Sửa chữa, bảo dưỡng thay dầu tuần hoàn hộp số tự động (AT/CVT) và hộp số sàn.',
          'Đại tu động cơ tiêu chuẩn kỹ thuật, phụ tùng chuẩn xác và bảo hành rõ ràng.'
        ]
      },
      {
        id: 'sv-3',
        category: 'gam-lai-phanh',
        categoryLabel: 'Gầm – Lái – Phanh',
        title: 'Sửa chữa Hệ thống Gầm – Thước lái – Phuộc & Phanh',
        price: 'Từ 350.000đ',
        fileId: '1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0',
        shortDesc: 'Cân chỉnh thước lái, thay phuộc giảm xóc, bảo dưỡng hệ thống phanh (thắng), thay rô-tuyn.',
        details: [
          'Kiểm tra tiếng kêu bất thường dưới gầm khi vào cua hoặc qua ổ gà.',
          'Cân chỉnh thước lái giúp xe chạy đầm chắc, không bị lệch vô lăng hay mòn lốp không đều.',
          'Thay thế phuộc giảm xóc, rô-tuyn lái, rô-tuyn trụ, càng A, cao su chân máy.',
          'Bảo dưỡng vệ sinh 4 bánh phanh, láng đĩa phanh và thay má phanh chính hãng.'
        ]
      },
      {
        id: 'sv-4',
        category: 'dien-lanh',
        categoryLabel: 'Điện – Điện lạnh ô tô',
        title: 'Sửa chữa Điện – Điều hòa ô tô & Chẩn đoán lỗi ECU',
        price: 'Từ 300.000đ',
        fileId: '1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ',
        shortDesc: 'Bơm gas, vệ sinh dàn lạnh, đọc lỗi bằng máy chuyên dụng, sửa hệ thống khởi động/máy phát.',
        details: [
          'Vệ sinh dàn lạnh điều hòa khử mùi ẩm mốc, kiểm tra rò rỉ và nạp gas lạnh chuẩn định lượng.',
          'Chẩn đoán lỗi động cơ, túi khí, ABS, hộp số bằng máy đọc lỗi chuyên dụng.',
          'Sửa chữa hệ thống khởi động (củ đề), máy phát điện (dinamo), đèn chiếu sáng.',
          'Xử lý chập cháy đường dây điện, phục hồi cảm biến và hệ thống điều khiển.'
        ]
      },
      {
        id: 'sv-5',
        category: 'cuu-ho',
        categoryLabel: 'Cứu hộ ô tô 24/7',
        title: 'Cứu hộ ô tô 24/7 – Kích bình, Thay lốp & Cẩu kéo xe',
        price: 'Từ 200.000đ',
        fileId: '1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514',
        shortDesc: 'Hỗ trợ khẩn cấp kích bình ắc quy, thay lốp dự phòng, cẩu kéo xe gặp sự cố 24/7.',
        details: [
          'Có mặt nhanh chóng tại khu vực Điện Ngọc, Điện Bàn, Đà Nẵng và các tuyến đường lân cận.',
          'Hỗ trợ kích bình ắc quy tận nơi, kiểm tra hệ thống sạc hoặc thay bình mới tận chỗ.',
          'Thay lốp dự phòng, vá lốp lưu động giúp xe tiếp tục hành trình an toàn.',
          'Điều xe cứu hộ cẩu kéo chuyên dụng đưa xe về Garage Phương Nam xử lý sự cố nặng.'
        ]
      },
      {
        id: 'sv-6',
        category: 'bao-duong',
        categoryLabel: 'Bảo dưỡng định kỳ',
        title: 'Thay nhớt động cơ, lọc nhớt & vệ sinh khoang máy',
        price: 'Từ 450.000đ',
        fileId: '1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB',
        shortDesc: 'Thay dầu nhớt tổng hợp chất lượng cao kết hợp kiểm tra tổng thể khoang động cơ.',
        details: [
          'Tư vấn đúng cấp độ nhớt theo khuyến cáo của nhà sản xuất từng dòng xe.',
          'Thay lọc nhớt mới ngăn cặn bẩn bảo vệ các chi tiết cơ khí bên trong động cơ.',
          'Kiểm tra dây curoa, đường ống nước làm mát và các giắc nối điện khoang máy.'
        ]
      },
      {
        id: 'sv-7',
        category: 'gam-lai-phanh',
        categoryLabel: 'Gầm – Lái – Phanh',
        title: 'Bảo dưỡng phanh đĩa, thay má phanh & kiểm tra gầm bệ',
        price: 'Từ 350.000đ',
        fileId: '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu',
        shortDesc: 'Vệ sinh cùm phanh, tra mỡ ắc phanh chuyên dụng và kiểm tra độ dày má phanh an toàn.',
        details: [
          'Tháo vệ sinh sạch bụi phanh, rỉ sét trên đĩa phanh và heo dầu.',
          'Tra mỡ chịu nhiệt chuyên dụng cho ắc phanh giúp phanh ăn đều, không bó kẹt.',
          'Kiểm tra toàn diện gầm xe trên cầu nâng, phát hiện sớm hư hỏng cao su và rô-tuyn.'
        ]
      },
      {
        id: 'sv-8',
        category: 'dien-lanh',
        categoryLabel: 'Điện – Điện lạnh ô tô',
        title: 'Vệ sinh dàn lạnh, bơm gas điều hòa & thay lọc gió cabin',
        price: 'Từ 350.000đ',
        fileId: '1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r',
        shortDesc: 'Khắc phục điều hòa mát không sâu, có mùi hôi và tiếng ồn quạt gió điều hòa.',
        details: [
          'Kiểm tra áp suất gas lạnh, lốc lạnh, dàn nóng và van tiết lưu.',
          'Vệ sinh dàn lạnh giúp gió mát sâu, không khí trong cabin luôn sạch sẽ.',
          'Nạp bổ sung hoặc thay mới gas lạnh R134a tinh khiết chuẩn hãng.'
        ]
      }
    ];

    /* ===================================================================== */
    /* DỮ LIỆU 9 ẢNH THỰC TẾ TẠI GARAGE PHƯƠNG NAM                           */
    /* ===================================================================== */
    const galleryPhotos = [
      { fileId: '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', caption: 'Tiếp nhận và kiểm tra kỹ thuật xe tại Garage Phương Nam' },
      { fileId: '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu', caption: 'Kiểm tra và bảo dưỡng hệ thống gầm – phanh trên cầu nâng' },
      { fileId: '19FKSSFk_7mhto7FhTzZSajWCLP2X7oby', caption: 'Quy trình sửa chữa chuyên sâu tại khu vực xưởng dịch vụ' },
      { fileId: '1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB', caption: 'Bảo dưỡng động cơ và kiểm tra các hạng mục định kỳ' },
      { fileId: '1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r', caption: 'Kiểm tra hệ thống điện và điều hòa không khí ô tô' },
      { fileId: '1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY', caption: 'Đội ngũ kỹ thuật viên tập trung xử lý lỗi kỹ thuật chính xác' },
      { fileId: '1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr', caption: 'Cơ sở vật chất rộng rãi tiếp nhận cùng lúc nhiều dòng xe' },
      { fileId: '1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN', caption: 'Bảo dưỡng toàn diện các dòng xe du lịch và bán tải' },
      { fileId: '1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z', caption: 'Kiểm tra hoàn thiện trước khi bàn giao xe cho khách hàng' }
    ];

    /* ===================================================================== */
    /* DỮ LIỆU DANH MỤC BÀI VIẾT & TIN TỨC (3 ẢNH TIN TỨC GOOGLE DRIVE)      */
    /* ===================================================================== */
    const newsData = [
      {
        id: 'news-1',
        category: 'bao-duong',
        categoryName: 'Kinh nghiệm bảo dưỡng',
        date: '02/12/2026',
        fileId: '1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1',
        title: 'Lịch bảo dưỡng ô tô định kỳ theo mốc 5.000km, 10.000km và 40.000km cần nhớ',
        excerpt: 'Nắm rõ từng mốc bảo dưỡng giúp động cơ luôn vận hành bền bỉ, tiết kiệm nhiên liệu và tránh phát sinh hư hỏng lớn tốn kém chi phí.',
        content: [
          'Bảo dưỡng ô tô định kỳ là việc làm quan trọng nhất giúp duy trì hiệu suất vận hành và đảm bảo an toàn trên mọi hành trình.',
          'Ở mốc 5.000km: Chủ xe nên thay nhớt động cơ, vệ sinh lọc gió động cơ và lọc gió điều hòa, kiểm tra mức nước làm mát, nước rửa kính và áp suất lốp.',
          'Ở mốc 10.000km: Ngoài thay nhớt và lọc nhớt, cần đảo lốp, kiểm tra hệ thống phanh, rô-tuyn gầm và độ chụm bánh xe.',
          'Ở mốc 40.000km (bảo dưỡng cấp lớn): Nên thay lọc nhiên liệu, dầu phanh, dầu hộp số theo khuyến cáo, bugi, dây curoa và kiểm tra toàn diện hệ thống treo – lái tại Garage Phương Nam.'
        ]
      },
      {
        id: 'news-2',
        category: 'ky-thuat',
        categoryName: 'Kỹ thuật sửa chữa',
        date: '25/11/2026',
        fileId: '1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1',
        title: 'Nguyên nhân xe ô tô bị hao xăng, máy yếu và cách khắc phục triệt để',
        excerpt: 'Xe tăng tốc ì ạch, tiêu thụ nhiên liệu bất thường có thể bắt nguồn từ lọc gió bẩn, bugi mòn, kim phun nghẹt hoặc lỗi cảm biến oxy.',
        content: [
          'Khi nhận thấy xe đột ngột tốn xăng hơn bình thường, đạp ga không vọt hoặc động cơ rung giật ở chế độ không tải, chủ xe cần đưa xe đi kiểm tra sớm.',
          'Các nguyên nhân phổ biến gồm: lọc gió động cơ bám bụi làm thiếu khí nạp, bugi đánh lửa kém, kim phun nhiên liệu bị bám muội than, hoặc cảm biến lưu lượng khí nạp/cảm biến oxy hoạt động sai lệch.',
          'Tại Garage Phương Nam, chúng tôi sử dụng máy đọc lỗi chuyên dụng kết hợp kiểm tra áp suất buồng đốt và hệ thống nhiên liệu để chẩn đoán chính xác nguyên nhân, giúp tiết kiệm chi phí sửa chữa tối đa.'
        ]
      },
      {
        id: 'news-3',
        category: 'an-toan',
        categoryName: 'Cẩm nang an toàn',
        date: '18/11/2026',
        fileId: '1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI',
        title: '5 dấu hiệu cảnh báo hệ thống phanh và gầm lái cần kiểm tra ngay lập tức',
        excerpt: 'Phanh phát tiếng kêu rít, vô lăng bị lệch hay xe rung lắc khi đi tốc độ cao là những tín hiệu không thể bỏ qua để đảm bảo an toàn.',
        content: [
          'Hệ thống phanh và gầm lái quyết định trực tiếp đến sự an toàn của người ngồi trên xe, đặc biệt khi di chuyển đường dài hoặc trời mưa trơn trượt.',
          '5 dấu hiệu cần mang xe đến gara kiểm tra ngay: (1) Đạp phanh nghe tiếng kêu ken két, (2) Chân phanh bị sâu hoặc hẫng, (3) Vô lăng bị nhao sang một bên khi đi thẳng, (4) Gầm xe phát ra tiếng lọc cọc khi qua ổ gà, (5) Đèn báo lỗi phanh/ABS bật sáng trên bảng đồng hồ.',
          'Hãy liên hệ Garage Phương Nam qua hotline 0985.156.223 để được kiểm tra hệ thống phanh và gầm lái an toàn, nhanh chóng.'
        ]
      }
    ];

    /* ===================================================================== */
    /* DỮ LIỆU LOGO CÁC DÒNG XE & ĐỐI TÁC TỰ TRƯỢT 3 GIÂY                    */
    /* ===================================================================== */
    const partnerLogoSlides = [
      [
        { name: 'TOYOTA', sub: 'Sửa chữa & Bảo dưỡng' },
        { name: 'HYUNDAI', sub: 'Chẩn đoán & Phụ tùng' },
        { name: 'MAZDA', sub: 'Động cơ & Gầm lái' },
        { name: 'KIA', sub: 'Bảo dưỡng định kỳ' }
      ],
      [
        { name: 'FORD', sub: 'Bán tải & Du lịch' },
        { name: 'HONDA', sub: 'Điện lạnh & Máy gầm' },
        { name: 'MITSUBISHI', sub: 'Bảo dưỡng toàn diện' },
        { name: 'VINFAST', sub: 'Chăm sóc & Sửa chữa' }
      ],
      [
        { name: 'CASTROL', sub: 'Dầu nhớt chính hãng' },
        { name: 'MOBIL 1', sub: 'Nhớt tổng hợp cao cấp' },
        { name: 'BOSCH', sub: 'Phụ tùng & Ắc quy' },
        { name: 'DENSO', sub: 'Hệ thống điện lạnh' }
      ]
    ];

    /* ===================================================================== */
    /* TRẠNG THÁI ỨNG DỤNG                                                   */
    /* ===================================================================== */
    let currentHeroSlide = 0;
    let heroAutoTimer = null;
    let currentLogoSlide = 0;
    let logoAutoTimer = null;
    let currentServiceCat = 'all';
    let currentSearchTerm = '';
    let currentNewsCat = 'all';

    /* ===================================================================== */
    /* RENDER DỊCH VỤ (2 CỘT TRÊN MOBILE, KHÔNG CẮT TÊN SẢN PHẨM)            */
    /* ===================================================================== */
    function renderServices() {
      const grid = document.getElementById('servicesGrid');
      const noResult = document.getElementById('noServiceFound');
      const statusBanner = document.getElementById('searchStatusBanner');
      const statusText = document.getElementById('searchStatusText');

      const filtered = servicesData.filter(item => {
        const matchCat = currentServiceCat === 'all' || item.category === currentServiceCat;
        const q = currentSearchTerm.trim().toLowerCase();
        const matchSearch = !q ||
          item.title.toLowerCase().includes(q) ||
          item.categoryLabel.toLowerCase().includes(q) ||
          item.shortDesc.toLowerCase().includes(q) ||
          item.details.some(d => d.toLowerCase().includes(q));
        return matchCat && matchSearch;
      });

      if (currentSearchTerm.trim()) {
        statusBanner.classList.remove('hidden');
        statusText.textContent = `Kết quả tìm kiếm cho "${currentSearchTerm.trim()}": ${filtered.length} dịch vụ phù hợp.`;
      } else {
        statusBanner.classList.add('hidden');
      }

      if (filtered.length === 0) {
        grid.innerHTML = '';
        noResult.classList.remove('hidden');
        return;
      }

      noResult.classList.add('hidden');
      grid.innerHTML = filtered.map(item => `
        <article class="bg-white rounded-xl border border-slate-200 shadow-sm hover:shadow-md transition-shadow overflow-hidden flex flex-col">
          <div class="w-full aspect-[4/3] bg-slate-100 overflow-hidden cursor-pointer" onclick="openServiceDetail('${item.id}')">
            <img
              src="${driveUrl(item.fileId, 700)}"
              alt="${item.title}"
              loading="lazy"
              class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
              onerror="handleDriveImgError(this, '${item.fileId}', '${item.categoryLabel}')"
            />
          </div>
          <div class="p-2.5 sm:p-4 flex-1 flex flex-col justify-between gap-2">
            <div>
              <p class="text-[11px] font-semibold text-brand-red mb-1 product-title-safe">
                ${item.categoryLabel}
              </p>
              <h3
                onclick="openServiceDetail('${item.id}')"
                class="text-[13px] sm:text-[15px] font-bold text-brand-navy hover:text-brand-red transition-colors cursor-pointer product-title-safe mb-1.5"
              >
                ${item.title}
              </h3>
              <p class="text-[11.5px] sm:text-xs text-slate-600 leading-relaxed product-title-safe">
                ${item.shortDesc}
              </p>
            </div>

            <div class="pt-2 border-t border-slate-100 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
              <span class="text-xs sm:text-sm font-extrabold text-brand-red">
                ${item.price}
              </span>
              <button
                type="button"
                onclick="openServiceDetail('${item.id}')"
                class="w-full sm:w-auto px-2.5 py-1.5 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-[11.5px] sm:text-xs font-semibold transition-colors cursor-pointer"
              >
                Chi tiết
              </button>
            </div>
          </div>
        </article>
      `).join('');
    }

    function selectServiceCategory(cat) {
      currentServiceCat = cat;
      document.querySelectorAll('.service-tab').forEach(btn => {
        const isActive = btn.dataset.cat === cat;
        if (isActive) {
          btn.classList.remove('bg-white', 'text-slate-700', 'border-slate-300');
          btn.classList.add('bg-brand-navy', 'text-white', 'border-brand-navy');
        } else {
          btn.classList.remove('bg-brand-navy', 'text-white', 'border-brand-navy');
          btn.classList.add('bg-white', 'text-slate-700', 'border-slate-300');
        }
      });
      renderServices();
    }

    function resetSearch() {
      currentSearchTerm = '';
      currentServiceCat = 'all';
      const searchInput = document.getElementById('headerSearchInput');
      if (searchInput) searchInput.value = '';
      selectServiceCategory('all');
    }

    /* ===================================================================== */
    /* RENDER 9 ẢNH THỰC TẾ TẠI GARAGE                                       */
    /* ===================================================================== */
    function renderGallery() {
      const container = document.getElementById('galleryGrid');
      container.innerHTML = galleryPhotos.map((photo, idx) => `
        <div
          onclick="openGalleryLightbox(${idx})"
          class="group bg-white rounded-xl overflow-hidden border border-slate-200 shadow-sm cursor-pointer"
        >
          <div class="w-full aspect-[4/3] bg-slate-100 overflow-hidden">
            <img
              src="${driveUrl(photo.fileId, 700)}"
              alt="${photo.caption}"
              loading="lazy"
              class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
              onerror="handleDriveImgError(this, '${photo.fileId}', 'ANH THUC TE GARA')"
            />
          </div>
          <div class="p-2 sm:p-3">
            <p class="text-[11.5px] sm:text-xs font-medium text-slate-700 product-title-safe">
              ${photo.caption}
            </p>
          </div>
        </div>
      `).join('');
    }

    /* ===================================================================== */
    /* RENDER DANH MỤC BÀI VIẾT & TIN TỨC TRANG CHỦ                          */
    /* ===================================================================== */
    function renderNews() {
      const grid = document.getElementById('newsGrid');
      const filtered = newsData.filter(post => currentNewsCat === 'all' || post.category === currentNewsCat);

      grid.innerHTML = filtered.map(post => `
        <article class="bg-white rounded-xl border border-slate-200 shadow-sm hover:shadow-md transition-shadow overflow-hidden flex flex-col">
          <div class="w-full aspect-[16/10] bg-slate-100 overflow-hidden cursor-pointer" onclick="openNewsModal('${post.id}')">
            <img
              src="${driveUrl(post.fileId, 800)}"
              alt="${post.title}"
              loading="lazy"
              class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
              onerror="handleDriveImgError(this, '${post.fileId}', 'TIN TUC O TO')"
            />
          </div>
          <div class="p-3 sm:p-4 flex-1 flex flex-col justify-between gap-2.5">
            <div>
              <div class="flex flex-wrap items-center gap-x-2 gap-y-0.5 text-[11px] text-slate-500 mb-1.5">
                <span class="font-semibold text-brand-red">${post.categoryName}</span>
                <span>•</span>
                <span>${post.date}</span>
              </div>
              <h3
                onclick="openNewsModal('${post.id}')"
                class="text-[13px] sm:text-base font-bold text-brand-navy hover:text-brand-red transition-colors cursor-pointer product-title-safe mb-1.5"
              >
                ${post.title}
              </h3>
              <p class="text-[11.5px] sm:text-xs md:text-sm text-slate-600 leading-relaxed product-title-safe">
                ${post.excerpt}
              </p>
            </div>

            <div class="pt-2 border-t border-slate-100">
              <button
                type="button"
                onclick="openNewsModal('${post.id}')"
                class="inline-flex items-center gap-1 text-xs sm:text-sm font-semibold text-brand-navy hover:text-brand-red transition-colors cursor-pointer"
              >
                <span>Đọc bài viết</span>
                <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
                </svg>
              </button>
            </div>
          </div>
        </article>
      `).join('');
    }

    function filterNewsCategory(cat) {
      currentNewsCat = cat;
      document.querySelectorAll('.news-tab').forEach(btn => {
        const isActive = btn.dataset.newsCat === cat;
        if (isActive) {
          btn.classList.remove('bg-white', 'text-slate-700', 'border-slate-300');
          btn.classList.add('bg-brand-navy', 'text-white', 'border-brand-navy');
        } else {
          btn.classList.remove('bg-brand-navy', 'text-white', 'border-brand-navy');
          btn.classList.add('bg-white', 'text-slate-700', 'border-slate-300');
        }
      });
      renderNews();
    }

    /* ===================================================================== */
    /* RENDER & TỰ TRƯỢT 3 GIÂY CHO LOGO DÒNG XE / ĐỐI TÁC                   */
    /* ===================================================================== */
    function renderPartnerLogos() {
      const track = document.getElementById('brandLogoTrack');
      track.innerHTML = partnerLogoSlides.map(group => `
        <div class="w-full shrink-0 grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4 px-1">
          ${group.map(brand => `
            <div class="bg-white rounded-xl border border-slate-200 px-3 py-3 sm:py-4 text-center flex flex-col items-center justify-center">
              <span class="text-sm sm:text-base font-extrabold tracking-wider text-brand-navy">${brand.name}</span>
              <span class="text-[11px] text-slate-500 mt-0.5">${brand.sub}</span>
            </div>
          `).join('')}
        </div>
      `).join('');
    }

    function startLogoAutoSlide() {
      clearInterval(logoAutoTimer);
      logoAutoTimer = setInterval(() => {
        currentLogoSlide = (currentLogoSlide + 1) % partnerLogoSlides.length;
        const track = document.getElementById('brandLogoTrack');
        if (track) {
          track.style.transform = `translateX(-${currentLogoSlide * 100}%)`;
        }
      }, 3000);
    }

    /* ===================================================================== */
    /* BANNER SLIDER TỰ TRƯỢT 3 GIÂY + HỖ TRỢ VUỐT CẢM ỨNG MOBILE            */
    /* ===================================================================== */
    function goToHeroSlide(index) {
      const total = 2;
      currentHeroSlide = (index + total) % total;
      const track = document.getElementById('heroSlidesTrack');
      if (track) {
        track.style.transform = `translateX(-${currentHeroSlide * 100}%)`;
      }
      document.querySelectorAll('.hero-dot').forEach((dot, idx) => {
        if (idx === currentHeroSlide) {
          dot.classList.remove('w-2.5', 'bg-white/60');
          dot.classList.add('w-6', 'bg-brand-red');
        } else {
          dot.classList.remove('w-6', 'bg-brand-red');
          dot.classList.add('w-2.5', 'bg-white/60');
        }
      });
    }

    function restartHeroAutoSlide() {
      clearInterval(heroAutoTimer);
      heroAutoTimer = setInterval(() => {
        goToHeroSlide(currentHeroSlide + 1);
      }, 3000);
    }

    function initHeroSlider() {
      const prevBtn = document.getElementById('heroPrevBtn');
      const nextBtn = document.getElementById('heroNextBtn');
      const sliderEl = document.getElementById('heroSlider');

      prevBtn.addEventListener('click', () => {
        goToHeroSlide(currentHeroSlide - 1);
        restartHeroAutoSlide();
      });

      nextBtn.addEventListener('click', () => {
        goToHeroSlide(currentHeroSlide + 1);
        restartHeroAutoSlide();
      });

      document.querySelectorAll('.hero-dot').forEach(dot => {
        dot.addEventListener('click', () => {
          goToHeroSlide(parseInt(dot.dataset.slide, 10));
          restartHeroAutoSlide();
        });
      });

      // Hỗ trợ vuốt trái/phải trên điện thoại
      let touchStartX = 0;
      sliderEl.addEventListener('touchstart', e => {
        touchStartX = e.changedTouches[0].screenX;
      }, { passive: true });

      sliderEl.addEventListener('touchend', e => {
        const diff = e.changedTouches[0].screenX - touchStartX;
        if (Math.abs(diff) > 40) {
          if (diff < 0) goToHeroSlide(currentHeroSlide + 1);
          else goToHeroSlide(currentHeroSlide - 1);
          restartHeroAutoSlide();
        }
      }, { passive: true });

      restartHeroAutoSlide();
    }

    /* ===================================================================== */
    /* MODAL HIỂN THỊ CHI TIẾT DỊCH VỤ, BÀI VIẾT, ẢNH & THÔNG BÁO FORM        */
    /* ===================================================================== */
    function openContentModal(htmlContent) {
      const modal = document.getElementById('contentModal');
      const body = document.getElementById('contentModalBody');
      body.innerHTML = htmlContent;
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      document.body.style.overflow = 'hidden';
    }

    function closeContentModal() {
      const modal = document.getElementById('contentModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      document.body.style.overflow = '';
    }

    function openServiceDetail(serviceId) {
      const item = servicesData.find(s => s.id === serviceId);
      if (!item) return;

      openContentModal(`
        <div class="pr-6">
          <p class="text-xs font-bold uppercase tracking-wider text-brand-red mb-1">${item.categoryLabel}</p>
          <h3 class="text-lg sm:text-xl font-extrabold text-brand-navy mb-3 product-title-safe">${item.title}</h3>
        </div>
        <div class="w-full aspect-[16/10] rounded-xl overflow-hidden bg-slate-100 border border-slate-200 mb-4">
          <img
            src="${driveUrl(item.fileId, 1000)}"
            alt="${item.title}"
            class="w-full h-full object-cover"
            onerror="handleDriveImgError(this, '${item.fileId}', '${item.categoryLabel}')"
          />
        </div>
        <p class="text-sm text-slate-700 leading-relaxed mb-4">${item.shortDesc}</p>
        <div class="bg-brand-light rounded-xl p-4 border border-slate-200 mb-5">
          <h4 class="text-sm font-bold text-brand-navy mb-2">Hạng mục kiểm tra &amp; thực hiện:</h4>
          <ul class="space-y-2 text-xs sm:text-sm text-slate-700 list-disc pl-5 m-0">
            ${item.details.map(line => `<li>${line}</li>`).join('')}
          </ul>
        </div>
        <div class="flex flex-wrap items-center justify-between gap-3 pt-2 border-t border-slate-200">
          <div>
            <span class="text-xs text-slate-500 block">Giá tham khảo</span>
            <span class="text-base font-extrabold text-brand-red">${item.price}</span>
          </div>
          <div class="flex flex-wrap gap-2">
            <button
              type="button"
              onclick="closeContentModal(); prefillQuote('${item.categoryLabel}');"
              class="px-4 py-2.5 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-xs sm:text-sm font-semibold cursor-pointer"
            >
              Nhận báo giá dịch vụ này
            </button>
            <a
              href="tel:0985156223"
              class="px-4 py-2.5 rounded-lg bg-brand-navy hover:bg-brand-navyDark text-white text-xs sm:text-sm font-semibold"
            >
              Gọi 0985.156.223
            </a>
          </div>
        </div>
      `);
    }

    function openNewsModal(newsId) {
      const post = newsData.find(p => p.id === newsId);
      if (!post) return;

      openContentModal(`
        <div class="pr-6">
          <div class="text-xs text-slate-500 mb-1">
            <span class="font-bold text-brand-red">${post.categoryName}</span> • ${post.date}
          </div>
          <h3 class="text-lg sm:text-xl font-extrabold text-brand-navy mb-3 product-title-safe">${post.title}</h3>
        </div>
        <div class="w-full aspect-[16/10] rounded-xl overflow-hidden bg-slate-100 border border-slate-200 mb-4">
          <img
            src="${driveUrl(post.fileId, 1000)}"
            alt="${post.title}"
            class="w-full h-full object-cover"
            onerror="handleDriveImgError(this, '${post.fileId}', 'TIN TUC O TO')"
          />
        </div>
        <div class="space-y-3 text-sm text-slate-700 leading-relaxed mb-5">
          ${post.content.map(p => `<p>${p}</p>`).join('')}
        </div>
        <div class="p-4 rounded-xl bg-brand-light border border-slate-200 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div class="text-xs sm:text-sm text-slate-700">
            Cần tư vấn kỹ thuật miễn phí? Liên hệ <strong>Garage Phương Nam</strong> ngay.
          </div>
          <a href="tel:0985156223" class="inline-flex items-center justify-center px-4 py-2 rounded-lg bg-brand-red text-white text-xs sm:text-sm font-semibold shrink-0">
            Hotline: 0985.156.223
          </a>
        </div>
      `);
    }

    function openGalleryLightbox(index) {
      const photo = galleryPhotos[index];
      if (!photo) return;

      openContentModal(`
        <div class="pr-6 mb-3">
          <h3 class="text-base sm:text-lg font-bold text-brand-navy">Hình ảnh thực tế tại Garage Phương Nam</h3>
        </div>
        <div class="w-full rounded-xl overflow-hidden bg-slate-100 border border-slate-200 mb-3">
          <img
            src="${driveUrl(photo.fileId, 1400)}"
            alt="${photo.caption}"
            class="w-full h-auto max-h-[65vh] object-contain mx-auto"
            onerror="handleDriveImgError(this, '${photo.fileId}', 'ANH THUC TE GARA')"
          />
        </div>
        <p class="text-xs sm:text-sm text-slate-700 text-center font-medium">${photo.caption}</p>
      `);
    }

    /* ===================================================================== */
    /* ĐIỀN SẴN FORM BÁO GIÁ & XỬ LÝ GỬI FORM (KHÔNG DÙNG ALERT)             */
    /* ===================================================================== */
    function prefillQuote(serviceLabel) {
      const selectEl = document.getElementById('serviceSelect');
      if (selectEl) {
        for (let i = 0; i < selectEl.options.length; i++) {
          if (selectEl.options[i].value.toLowerCase().includes(serviceLabel.toLowerCase()) ||
              selectEl.options[i].text.toLowerCase().includes(serviceLabel.toLowerCase())) {
            selectEl.selectedIndex = i;
            break;
          }
        }
      }
      const formSection = document.getElementById('bao-gia-form');
      if (formSection) {
        formSection.scrollIntoView({ behavior: 'smooth', block: 'center' });
      }
      const nameInput = document.getElementById('customerName');
      if (nameInput) setTimeout(() => nameInput.focus(), 450);
    }

    function initQuoteForm() {
      const form = document.getElementById('quoteRequestForm');
      form.addEventListener('submit', e => {
        e.preventDefault();
        const name = document.getElementById('customerName').value.trim();
        const phone = document.getElementById('customerPhone').value.trim();
        const car = document.getElementById('carModel').value.trim() || 'Chưa ghi rõ dòng xe';
        const service = document.getElementById('serviceSelect').value;

        openContentModal(`
          <div class="text-center py-3">
            <div class="w-14 h-14 mx-auto rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center mb-3">
              <svg class="w-8 h-8" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
              </svg>
            </div>
            <h3 class="text-lg sm:text-xl font-extrabold text-brand-navy mb-2">
              Gửi yêu cầu báo giá thành công!
            </h3>
            <p class="text-sm text-slate-600 mb-4 leading-relaxed">
              Cảm ơn <strong>${name}</strong> đã liên hệ <strong>Garage Phương Nam</strong>.
              Kỹ thuật viên sẽ gọi lại qua số <strong>${phone}</strong> trong vòng 15 phút để tư vấn &amp; báo giá dịch vụ <strong>${service}</strong> (${car}).
            </p>
            <div class="flex flex-wrap items-center justify-center gap-2.5">
              <a href="https://zalo.me/0985156223" target="_blank" rel="noopener noreferrer" class="px-5 py-2.5 rounded-lg bg-[#0068ff] text-white text-sm font-semibold">
                Gửi ảnh xe qua Zalo
              </a>
              <button type="button" onclick="closeContentModal()" class="px-5 py-2.5 rounded-lg bg-brand-navy text-white text-sm font-semibold cursor-pointer">
                Đóng lại
              </button>
            </div>
          </div>
        `);

        form.reset();
      });
    }

    /* ===================================================================== */
    /* MENU MOBILE & TÌM KIẾM TRÊN HEADER                                    */
    /* ===================================================================== */
    function closeMobileMenu() {
      const panel = document.getElementById('mobileNavPanel');
      const toggleBtn = document.getElementById('mobileMenuToggle');
      const iconOpen = document.getElementById('menuIconOpen');
      const iconClose = document.getElementById('menuIconClose');
      if (panel) panel.classList.add('hidden');
      if (toggleBtn) toggleBtn.setAttribute('aria-expanded', 'false');
      if (iconOpen) iconOpen.classList.remove('hidden');
      if (iconClose) iconClose.classList.add('hidden');
    }

    function initNavigationAndSearch() {
      const toggleBtn = document.getElementById('mobileMenuToggle');
      const panel = document.getElementById('mobileNavPanel');
      const iconOpen = document.getElementById('menuIconOpen');
      const iconClose = document.getElementById('menuIconClose');

      toggleBtn.addEventListener('click', () => {
        const isHidden = panel.classList.contains('hidden');
        panel.classList.toggle('hidden');
        toggleBtn.setAttribute('aria-expanded', String(isHidden));
        iconOpen.classList.toggle('hidden');
        iconClose.classList.toggle('hidden');
      });

      document.querySelectorAll('.mobile-nav-link').forEach(link => {
        link.addEventListener('click', closeMobileMenu);
      });

      const subToggle = document.getElementById('mobileSubToggle');
      const subMenu = document.getElementById('mobileSubMenu');
      const subArrow = document.getElementById('mobileSubArrow');
      if (subToggle && subMenu) {
        subToggle.addEventListener('click', () => {
          subMenu.classList.toggle('hidden');
          subArrow.classList.toggle('rotate-180');
        });
      }

      // Tìm kiếm trên hàng đầu của Header
      const searchForm = document.getElementById('headerSearchForm');
      const searchInput = document.getElementById('headerSearchInput');

      searchForm.addEventListener('submit', e => {
        e.preventDefault();
        currentSearchTerm = searchInput.value;
        currentServiceCat = 'all';
        selectServiceCategory('all');
        const serviceSec = document.getElementById('dich-vu');
        if (serviceSec) {
          serviceSec.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }
      });

      searchInput.addEventListener('input', e => {
        currentSearchTerm = e.target.value;
        renderServices();
      });

      // Đóng modal khi click ra ngoài khung trắng hoặc nhấn ESC
      const modal = document.getElementById('contentModal');
      modal.addEventListener('click', e => {
        if (e.target === modal) closeContentModal();
      });
      document.addEventListener('keydown', e => {
        if (e.key === 'Escape') closeContentModal();
      });
    }

    /* ===================================================================== */
    /* KHỞI CHẠY TOÀN BỘ ỨNG DỤNG                                            */
    /* ===================================================================== */
    document.addEventListener('DOMContentLoaded', () => {
      renderServices();
      renderGallery();
      renderNews();
      renderPartnerLogos();
      initHeroSlider();
      startLogoAutoSlide();
      initQuoteForm();
      initNavigationAndSearch();
    });
  </script>
</body>
</html>
