<!DOCTYPE html>
<html lang="ja" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>学生団体 CReIU（クレイユ） | 未成年のまま、現実を動かす。</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Montserrat, Roboto & Noto Sans JP -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:ital,wght@0,700;0,800;1,700;1,800;1,900&family=Noto+Sans+JP:wght@400;500;700&family=Roboto:wght@400;500;700&display=swap" rel="stylesheet">
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Noto Sans JP"', '"Roboto"', 'sans-serif'],
                        en: ['"Montserrat"', '"Roboto"', 'sans-serif'],
                    },
                    colors: {
                        cyanMain: '#00A8CC',
                        cyanDark: '#0097B2',
                        cyanLight: '#F0F8FA',
                        purpleDeep: '#3E2D84',
                        purpleDarker: '#2C1F63',
                        purpleHover: '#4D399E',
                        bgSub: '#F7F9FB',
                        textMain: '#333333',
                        textMuted: '#666666',
                        borderGray: '#E2E8F0',
                    }
                }
            }
        };
    </script>

    <style>
        body {
            background-color: #FFFFFF;
            color: #333333;
            font-family: "Noto Sans JP", "Roboto", sans-serif;
            overflow-x: hidden;
        }

        /* 3連シアンブルーバナーの斜め光沢アクセント */
        .banner-shine {
            position: relative;
            overflow: hidden;
        }
        .banner-shine::after {
            content: '';
            position: absolute;
            top: 0;
            right: -30%;
            width: 55%;
            height: 100%;
            background: linear-gradient(120deg, transparent 0%, rgba(255, 255, 255, 0.18) 50%, rgba(255, 255, 255, 0.05) 100%);
            transform: skewX(-24deg);
            pointer-events: none;
            transition: transform 0.4s ease;
        }
        .banner-shine:hover::after {
            transform: skewX(-24deg) translateX(-18%);
        }

        /* グローバルナビのホバーアンダーライン */
        .nav-link-item {
            position: relative;
        }
        .nav-link-item::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 50%;
            width: 0;
            height: 3px;
            background-color: #00A8CC;
            transition: all 0.25s ease;
            transform: translateX(-50%);
        }
        .nav-link-item:hover::after {
            width: 100%;
        }

        /* トースト通知アニメーション */
        #copy-toast {
            transition: opacity 0.3s ease, transform 0.3s ease;
        }

        /* スクロールプログレスバー */
        #scroll-progress-bar {
            position: fixed;
            top: 0;
            left: 0;
            height: 3px;
            width: 0%;
            background: linear-gradient(90deg, #00A8CC 0%, #3E2D84 100%);
            z-index: 60;
            transition: width 0.08s ease-out;
            pointer-events: none;
        }

        /* スクロール連動リビール（安全のため初期表示も考慮し、JS無効時や遅延時も見える） */
        .reveal {
            opacity: 1;
            transform: translateY(0);
            transition: opacity 0.6s cubic-bezier(0.22, 1, 0.36, 1), transform 0.6s cubic-bezier(0.22, 1, 0.36, 1);
        }
        .js-reveal-enabled .reveal {
            opacity: 0;
            transform: translateY(18px);
        }
        .js-reveal-enabled .reveal.is-visible {
            opacity: 1;
            transform: translateY(0);
        }
        .reveal-delay-1 { transition-delay: 0.06s; }
        .reveal-delay-2 { transition-delay: 0.12s; }
        .reveal-delay-3 { transition-delay: 0.18s; }
        .reveal-delay-4 { transition-delay: 0.24s; }

        /* パルスするステータスドット */
        @keyframes statusPing {
            0% { transform: scale(1); opacity: 0.8; }
            75%, 100% { transform: scale(2.2); opacity: 0; }
        }
        .status-dot {
            position: relative;
            display: inline-block;
            width: 7px;
            height: 7px;
            border-radius: 9999px;
            vertical-align: middle;
        }
        .status-dot::after {
            content: '';
            position: absolute;
            inset: 0;
            border-radius: 9999px;
            background-color: inherit;
            animation: statusPing 2s cubic-bezier(0, 0, 0.2, 1) infinite;
        }

        /* ホバーリフト & ボーダーグロー */
        .hover-lift-card {
            transition: transform 0.25s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.25s ease, border-color 0.25s ease;
        }
        .hover-lift-card:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 24px -8px rgba(0, 168, 204, 0.25), 0 0 0 1px rgba(0, 168, 204, 0.35);
            border-color: #00A8CC;
        }
        .feature-tile {
            transition: transform 0.25s ease, box-shadow 0.25s ease;
        }
        .feature-tile:hover {
            transform: translateY(-2px);
            box-shadow: inset 0 -3px 0 0 #ffffff;
        }

        /* 高速・安全プリローダー（pointer-events: none で絶対に操作をブロックしない） */
        #preloader {
            position: fixed;
            inset: 0;
            z-index: 100;
            display: flex;
            align-items: center;
            justify-content: center;
            pointer-events: none;
            animation: preloaderFadeOut 0.85s cubic-bezier(0.77, 0, 0.175, 1) forwards;
        }
        .preloader-curtain {
            position: absolute;
            left: 0;
            width: 100%;
            height: 50.5%;
            background: linear-gradient(135deg, #2C1F63 0%, #3E2D84 100%);
            z-index: 1;
        }
        .preloader-curtain-top {
            top: 0;
            animation: curtainUp 0.6s cubic-bezier(0.77, 0, 0.175, 1) 0.25s forwards;
        }
        .preloader-curtain-bottom {
            bottom: 0;
            animation: curtainDown 0.6s cubic-bezier(0.77, 0, 0.175, 1) 0.25s forwards;
        }
        .preloader-content {
            position: relative;
            z-index: 2;
            text-align: center;
            animation: contentFadeOut 0.25s ease 0.2s forwards;
        }
        @keyframes curtainUp {
            to { transform: translateY(-100%); }
        }
        @keyframes curtainDown {
            to { transform: translateY(100%); }
        }
        @keyframes contentFadeOut {
            to { opacity: 0; transform: scale(0.95); }
        }
        @keyframes preloaderFadeOut {
            0%, 95% { visibility: visible; }
            100% { visibility: hidden; opacity: 0; }
        }

        /* ヒーローのインタラクティブCanvas */
        #hero-particle-canvas {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            z-index: 4;
            pointer-events: none;
        }

        /* キネティック・ヒーロータイポグラフィ＆光沢シマー */
        .hero-kinetic-wrap {
            transition: transform 0.18s ease-out;
            will-change: transform;
        }
        .hero-shimmer-text {
            background: linear-gradient(
                110deg,
                #FFFFFF 0%,
                #FFFFFF 38%,
                #A5F3FC 48%,
                #FFFFFF 52%,
                #FFFFFF 100%
            );
            background-size: 260% 100%;
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            filter: drop-shadow(0 4px 16px rgba(30, 20, 70, 0.5)) drop-shadow(2px 2px 0px rgba(0, 151, 178, 0.65));
            animation: heroTextShimmer 4.5s ease-in-out infinite 1s;
        }
        @keyframes heroTextShimmer {
            0%, 60% { background-position: 130% 0; }
            100% { background-position: -130% 0; }
        }
    </style>
</head>
<body class="antialiased bg-white text-textMain">
    <!-- 高速・安全オープニング演出（pointer-events: none で操作を一切止めない） -->
    <div id="preloader" aria-hidden="true">
        <div class="preloader-curtain preloader-curtain-top"></div>
        <div class="preloader-curtain preloader-curtain-bottom"></div>
        <div class="preloader-content px-6">
            <div class="font-en italic font-black text-3xl sm:text-4xl tracking-widest text-white">CReIU</div>
            <div class="font-en text-[10px] tracking-[0.28em] text-cyanMain font-bold mt-1 uppercase">Create Ideal Underage</div>
        </div>
    </div>

    <!-- スクロールプログレスバー -->
    <div id="scroll-progress-bar" aria-hidden="true"></div>

    <!-- 1. トップヘッダー -->
    <header id="top" class="bg-white border-b border-borderGray">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-stretch justify-between min-h-[82px]">
                <!-- 左側：エンブレムロゴ＋団体名 -->
                <a href="#top" class="flex items-center space-x-3 py-3 group">
                    <div class="w-11 h-11 rounded bg-purpleDeep flex items-center justify-center flex-shrink-0 shadow-sm group-hover:bg-cyanMain transition-colors">
                        <svg class="w-7 h-7 text-white" viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <circle cx="16" cy="16" r="12" stroke="currentColor" stroke-width="2.5"/>
                            <path d="M20.5 11.5C19.3 10.3 17.7 9.5 16 9.5C12.4 9.5 9.5 12.4 9.5 16C9.5 19.6 12.4 22.5 16 22.5C17.8 22.5 19.4 21.7 20.6 20.4" stroke="#00A8CC" stroke-width="2.5" stroke-linecap="round"/>
                            <path d="M14 16H22.5" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
                        </svg>
                    </div>
                    <div class="flex flex-col leading-tight">
                        <span class="text-xl sm:text-2xl font-bold tracking-wide text-textMain">
                            学生団体 <span class="font-en font-extrabold text-purpleDeep">CReIU</span>
                        </span>
                        <span class="font-en text-[10px] sm:text-[11px] font-bold tracking-[0.14em] text-cyanDark uppercase mt-0.5">
                            Create Ideal Underage
                        </span>
                    </div>
                </a>

                <!-- 中央：短い説明文（PC表示） -->
                <div class="hidden lg:flex items-center px-6 text-xs text-textMuted leading-relaxed">
                    学生が理想を現実にする、<br>
                    本気のビジネス・イベント運営団体です。
                </div>

                <!-- 右側：ディープパープルの四角いお問い合わせボックス（PC・タブレット表示） -->
                <div class="hidden md:flex items-stretch">
                    <button type="button" onclick="copyEmailAndScroll(event)" class="bg-purpleDeep hover:bg-purpleHover text-white px-6 py-3 flex flex-col justify-center items-start transition-colors text-left cursor-pointer">
                        <span class="text-[11px] font-medium tracking-wider opacity-90 flex items-center gap-1.5">
                            お問い合わせはこちらから
                            <i class="fa-regular fa-copy text-[10px] opacity-80"></i>
                        </span>
                        <span class="font-en text-base lg:text-lg font-bold tracking-wide mt-0.5 flex items-center gap-2">
                            <i class="fa-regular fa-envelope text-cyanMain text-sm"></i>
                            creiu.group@gmail.com
                        </span>
                    </button>
                </div>

                <!-- モバイル用メニューボタン -->
                <div class="flex md:hidden items-center">
                    <button type="button" id="mobile-menu-btn" class="p-2.5 rounded border border-borderGray text-purpleDeep hover:bg-bgSub" aria-label="メニューを開く">
                        <i class="fa-solid fa-bars text-xl"></i>
                    </button>
                </div>
            </div>
        </div>
    </header>

    <!-- 2. グローバルナビゲーション（7列・白背景・上下境界線・縦仕切り線） -->
    <nav class="hidden md:block bg-white border-b border-borderGray sticky top-0 z-40 shadow-[0_2px_8px_rgba(0,0,0,0.03)]">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <ul class="grid grid-cols-7 divide-x divide-borderGray text-center">
                <li>
                    <a href="#top" class="nav-link-item block py-3.5 hover:bg-bgSub transition-colors">
                        <span class="block text-[13px] font-bold text-textMain whitespace-nowrap">TOP</span>
                        <span class="block font-en text-[10px] font-bold text-cyanDark tracking-wider mt-0.5">HOME</span>
                    </a>
                </li>
                <li>
                    <a href="#features" class="nav-link-item block py-3.5 hover:bg-bgSub transition-colors">
                        <span class="block text-[13px] font-bold text-textMain whitespace-nowrap">理念・ビジョン</span>
                        <span class="block font-en text-[10px] font-bold text-cyanDark tracking-wider mt-0.5">VISION</span>
                    </a>
                </li>
                <li>
                    <a href="#feature-detail" class="nav-link-item block py-3.5 hover:bg-bgSub transition-colors">
                        <span class="block text-[13px] font-bold text-textMain whitespace-nowrap">特徴</span>
                        <span class="block font-en text-[10px] font-bold text-cyanDark tracking-wider mt-0.5">APPROACH</span>
                    </a>
                </li>
                <li>
                    <a href="#news" class="nav-link-item block py-3.5 hover:bg-bgSub transition-colors">
                        <span class="block text-[13px] font-bold text-textMain whitespace-nowrap">NEWS</span>
                        <span class="block font-en text-[10px] font-bold text-cyanDark tracking-wider mt-0.5">INFO</span>
                    </a>
                </li>
                <li>
                    <a href="#events-achievements" class="nav-link-item block py-3.5 hover:bg-bgSub transition-colors">
                        <span class="block text-[13px] font-bold text-textMain whitespace-nowrap">イベント・実績</span>
                        <span class="block font-en text-[10px] font-bold text-cyanDark tracking-wider mt-0.5">EVENTS</span>
                    </a>
                </li>
                <li>
                    <a href="#sponsors" class="nav-link-item block py-3.5 hover:bg-bgSub transition-colors">
                        <span class="block text-[13px] font-bold text-textMain whitespace-nowrap">スポンサー</span>
                        <span class="block font-en text-[10px] font-bold text-cyanDark tracking-wider mt-0.5">SPONSORS</span>
                    </a>
                </li>
                <li>
                    <a href="#contact" class="nav-link-item block py-3.5 hover:bg-bgSub transition-colors">
                        <span class="block text-[13px] font-bold text-textMain whitespace-nowrap">お問い合わせ</span>
                        <span class="block font-en text-[10px] font-bold text-cyanDark tracking-wider mt-0.5">CONTACT</span>
                    </a>
                </li>
            </ul>
        </div>
    </nav>

    <!-- モバイル用ドロップダウンメニュー -->
    <div id="mobile-menu" class="hidden md:hidden bg-white border-b border-borderGray sticky top-0 z-40 shadow-md">
        <div class="divide-y divide-borderGray text-sm font-bold">
            <a href="#top" class="mobile-link flex justify-between items-center px-5 py-3.5 hover:bg-bgSub">
                <span>TOP</span><span class="font-en text-[10px] text-cyanMain">HOME</span>
            </a>
            <a href="#features" class="mobile-link flex justify-between items-center px-5 py-3.5 hover:bg-bgSub">
                <span>理念・ビジョン</span><span class="font-en text-[10px] text-cyanMain">VISION</span>
            </a>
            <a href="#feature-detail" class="mobile-link flex justify-between items-center px-5 py-3.5 hover:bg-bgSub">
                <span>特徴</span><span class="font-en text-[10px] text-cyanMain">APPROACH</span>
            </a>
            <a href="#news" class="mobile-link flex justify-between items-center px-5 py-3.5 hover:bg-bgSub">
                <span>NEWS</span><span class="font-en text-[10px] text-cyanMain">INFO</span>
            </a>
            <a href="#events-achievements" class="mobile-link flex justify-between items-center px-5 py-3.5 hover:bg-bgSub">
                <span>イベント・実績</span><span class="font-en text-[10px] text-cyanMain">EVENTS</span>
            </a>
            <a href="#sponsors" class="mobile-link flex justify-between items-center px-5 py-3.5 hover:bg-bgSub">
                <span>スポンサー</span><span class="font-en text-[10px] text-cyanMain">SPONSORS</span>
            </a>
            <a href="#contact" class="mobile-link flex justify-between items-center px-5 py-3.5 bg-purpleDeep text-white">
                <span>お問い合わせ (creiu.group@gmail.com)</span><i class="fa-solid fa-chevron-right text-xs"></i>
            </a>
        </div>
    </div>

    <!-- 3. ヒーローセクション（ファーストビュー） -->
    <section id="hero-section" class="relative w-full min-h-[380px] sm:min-h-[440px] lg:min-h-[500px] py-16 sm:py-20 overflow-hidden bg-purpleDeep flex items-center">
        <!-- 背景イメージ（中高生くらいの若い学生がノートやPCを使って議論・協働している写真） -->
        <img
            src="https://images.unsplash.com/photo-1509062522246-3755977927d7?auto=format&fit=crop&w=1600&q=80"
            onerror="this.src='https://placehold.co/1600x600/3E2D84/00A8CC?text=CReIU+HIGH+SCHOOL+%26+YOUTH+PROJECTS'"
            alt="中高生くらいの学生たちがノートやパソコンを使いながら学び・議論している風景"
            class="absolute inset-0 w-full h-full object-cover object-center opacity-45 mix-blend-luminosity"
        >
        <!-- 青〜紫のクールなグラデーションフィルター -->
        <div class="absolute inset-0 bg-gradient-to-r from-[#3E2D84]/90 via-[#0097B2]/70 to-[#00A8CC]/80"></div>

        <!-- さりげない幾何学グリッドオーバーレイ -->
        <div class="absolute inset-0 opacity-10" style="background-image: linear-gradient(to right, #fff 1px, transparent 1px), linear-gradient(to bottom, #fff 1px, transparent 1px); background-size: 40px 40px;"></div>

        <!-- 軽量・安全 HTML5 Canvas パーティクルネットワーク -->
        <canvas id="hero-particle-canvas" aria-hidden="true"></canvas>

        <!-- 中央コンテンツ -->
        <div id="hero-parallax-content" class="hero-kinetic-wrap relative z-10 w-full max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col items-center justify-center text-center">
            <h1 class="hero-shimmer-text font-en italic font-black text-3xl sm:text-5xl lg:text-6xl tracking-wider px-2 leading-tight mb-4">
                CREATE IDEAL UNDERAGE
            </h1>
            <p class="text-white font-bold text-lg sm:text-2xl tracking-wide drop-shadow mb-3">
                未成年「学生」が理想を現実にする。
            </p>
            <p class="text-white/90 text-xs sm:text-sm md:text-base max-w-xl leading-relaxed drop-shadow mb-8">
                学生が社会人・起業家と対等に関わり、本気のビジネス・イベントを形にする学生団体です。
            </p>
            <div class="flex flex-wrap items-center justify-center gap-3 sm:gap-4">
                <a href="#vision-pillars" class="px-6 py-3 bg-white text-purpleDeep hover:bg-cyanLight text-xs sm:text-sm font-bold tracking-wide shadow-md transition-colors">
                    理念・ビジョンを見る
                </a>
                <a href="#contact" onclick="selectInquiryType('スポンサー・協賛について')" class="px-6 py-3 bg-cyanMain hover:bg-cyanDark text-white border border-white/30 text-xs sm:text-sm font-bold tracking-wide shadow-md transition-colors">
                    協賛・お問い合わせ
                </a>
            </div>
        </div>
    </section>

    <!-- 理念・ビジョン（5列シアン特徴バー ＋ 4つの柱 ＋ 活動紹介スプリット） -->
    <section id="features" class="bg-white">
        <!-- 5列シアンブルー特徴バー -->
        <div class="bg-cyanMain text-white">
            <div class="max-w-6xl mx-auto grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 divide-y sm:divide-y-0 sm:divide-x divide-white/25">
                <a href="#vision-pillars" class="feature-tile reveal p-5 flex flex-col items-center text-center">
                    <i class="fa-solid fa-compass-drafting text-2xl mb-2"></i>
                    <span class="text-xs font-bold">理念</span>
                    <span class="font-en text-[10px] opacity-85 mt-0.5">IDEAL</span>
                </a>
                <a href="#vision-pillars" class="feature-tile reveal reveal-delay-1 p-5 flex flex-col items-center text-center">
                    <i class="fa-solid fa-handshake text-2xl mb-2"></i>
                    <span class="text-xs font-bold">対等な関係</span>
                    <span class="font-en text-[10px] opacity-85 mt-0.5">PARTNERSHIP</span>
                </a>
                <a href="#feature-detail" class="feature-tile reveal reveal-delay-2 p-5 flex flex-col items-center text-center">
                    <i class="fa-solid fa-lightbulb text-2xl mb-2"></i>
                    <span class="text-xs font-bold">独自の視点</span>
                    <span class="font-en text-[10px] opacity-85 mt-0.5">PERSPECTIVE</span>
                </a>
                <a href="#vision-pillars" class="feature-tile reveal reveal-delay-3 p-5 flex flex-col items-center text-center">
                    <i class="fa-solid fa-fire text-2xl mb-2"></i>
                    <span class="text-xs font-bold">本気の挑戦</span>
                    <span class="font-en text-[10px] opacity-85 mt-0.5">COMMITMENT</span>
                </a>
                <a href="#events-achievements" class="feature-tile reveal reveal-delay-4 col-span-2 sm:col-span-1 p-5 flex flex-col items-center text-center">
                    <i class="fa-solid fa-seedling text-2xl mb-2"></i>
                    <span class="text-xs font-bold">実績</span>
                    <span class="font-en text-[10px] opacity-85 mt-0.5">COMING SOON</span>
                </a>
            </div>
        </div>

        <!-- 理念・ビジョン 4つの柱 -->
        <div id="vision-pillars" class="py-16 max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="reveal flex flex-col sm:flex-row sm:items-end justify-between border-b-2 border-purpleDeep pb-3 mb-8 gap-2">
                <div>
                    <span class="font-en text-[11px] font-bold tracking-widest text-cyanDark uppercase">Philosophy &amp; Vision</span>
                    <h2 class="text-xl sm:text-2xl font-bold text-purpleDeep">理念・ビジョン</h2>
                </div>
                <p class="text-xs text-textMuted">
                    名前の由来：<span class="font-en font-bold text-purpleDeep">create ideal underage</span>（未成年「学生」が理想を現実にする）
                </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <article class="reveal hover-lift-card bg-bgSub border border-borderGray p-6 border-l-4 border-l-cyanMain">
                    <span class="font-en text-xs font-extrabold text-cyanDark">01 / REALIZATION</span>
                    <h3 class="text-base font-bold text-textMain mt-1 mb-2">理想を現実の壁にぶつかりながらも形にする</h3>
                    <p class="text-xs sm:text-sm text-textMuted leading-relaxed">
                        「未成年だからまだ早い」という前提を疑い、学生自身が描く理想や問いを現実の制約と向き合いながら形にしていきます。
                    </p>
                </article>
                <article class="reveal reveal-delay-1 hover-lift-card bg-bgSub border border-borderGray p-6 border-l-4 border-l-purpleDeep">
                    <span class="font-en text-xs font-extrabold text-purpleDeep">02 / EQUALITY</span>
                    <h3 class="text-base font-bold text-textMain mt-1 mb-2">社会人・起業家と対等な関係で関わり、はばたく土台を作る</h3>
                    <p class="text-xs sm:text-sm text-textMuted leading-relaxed">
                        保護や体験枠にとどまらず、社会人・起業家と同じ立場・対等な関係で議論し、将来はばたくための実践的な土台（経験）を築きます。
                    </p>
                </article>
                <article class="reveal reveal-delay-2 hover-lift-card bg-bgSub border border-borderGray p-6 border-l-4 border-l-purpleDeep">
                    <span class="font-en text-xs font-extrabold text-purpleDeep">03 / DIFFERENTIATION</span>
                    <h3 class="text-base font-bold text-textMain mt-1 mb-2">学校やイベント運営とは違う角度からの経験・視点を育む</h3>
                    <p class="text-xs sm:text-sm text-textMuted leading-relaxed">
                        一般的な部活動や単発のイベント運営とは異なる角度から課題設定・交渉・設計を行い、独自の視点と差別化できる力を育みます。
                    </p>
                </article>
                <article class="reveal reveal-delay-3 hover-lift-card bg-bgSub border border-borderGray p-6 border-l-4 border-l-cyanMain">
                    <span class="font-en text-xs font-extrabold text-cyanDark">04 / ACCOUNTABILITY</span>
                    <h3 class="text-base font-bold text-textMain mt-1 mb-2">人生・夢・考えを掛けた本気のビジネス・イベント作り</h3>
                    <p class="text-xs sm:text-sm text-textMuted leading-relaxed">
                        ごっこ遊びではない覚悟を重視します。たとえば赤字が出たら全部自払いするなど、責任を引き受ける本気の挑戦を行います。
                    </p>
                </article>
            </div>
        </div>

        <!-- 活動の特徴（左右分割スプリット） -->
        <div id="feature-detail" class="bg-cyanLight border-y border-borderGray">
            <div class="max-w-6xl mx-auto grid grid-cols-1 lg:grid-cols-12 items-stretch">
                <div class="lg:col-span-6 min-h-[260px] overflow-hidden bg-purpleDeep">
                    <img
                        src="https://images.unsplash.com/photo-1588072432836-e10032774350?auto=format&fit=crop&w=1200&q=80"
                        onerror="this.src='https://placehold.co/900x600/3E2D84/FFFFFF?text=CReIU+HIGH+SCHOOL+STUDENTS'"
                        alt="中高生くらいの学生たちがノートやパソコンを広げて話し合い・企画を練る様子"
                        class="w-full h-full object-cover object-center"
                    >
                </div>
                <div class="reveal lg:col-span-6 p-8 sm:p-12 flex flex-col justify-center">
                    <span class="font-en text-xs font-extrabold tracking-widest text-cyanDark mb-2">&raquo; OUR APPROACH</span>
                    <h3 class="text-xl sm:text-2xl font-bold text-purpleDeep mb-4">「未成年の挑戦」を、一過性で終わらせない。</h3>
                    <p class="text-xs sm:text-sm text-textMain leading-relaxed mb-6">
                        CReIUは、SNSやイベントページを行き来しながら誰でも理念と最新情報に触れられる拠点を目指しています。協賛企業様・メンター・学生メンバーがそれぞれの強みを持ち寄り、現実を動かすプロジェクトを立ち上げます。
                    </p>
                    <div class="flex flex-wrap gap-3">
                        <a href="#events-achievements" class="px-5 py-2.5 bg-purpleDeep hover:bg-purpleHover text-white text-xs font-bold transition-colors">
                            イベント・実績を見る
                        </a>
                        <a href="#contact" onclick="selectInquiryType('運営メンバー応募')" class="px-5 py-2.5 bg-white border border-cyanMain text-cyanDark hover:bg-cyanMain hover:text-white text-xs font-bold transition-colors">
                            運営メンバーに応募する
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- イベント・活動実績（Coming Soon ベース・架空データなし） -->
    <section id="events-achievements" class="py-16 bg-white border-b border-borderGray">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="reveal flex flex-col sm:flex-row sm:items-end justify-between border-b-2 border-purpleDeep pb-3 mb-8 gap-2">
                <div>
                    <span class="font-en text-[11px] font-bold tracking-widest text-cyanDark uppercase">Events &amp; Achievements</span>
                    <h2 class="text-xl sm:text-2xl font-bold text-purpleDeep">イベント・活動実績</h2>
                </div>
                <span class="inline-flex items-center gap-2 text-xs font-bold text-cyanDark bg-cyanLight px-3 py-1">
                    <span class="status-dot bg-cyanMain"></span>
                    COMING SOON（公開準備中）
                </span>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
                <!-- 開催予定のイベント -->
                <div class="reveal hover-lift-card bg-bgSub border border-borderGray p-6 sm:p-8 flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between gap-2 mb-4">
                            <span class="font-en text-xs font-extrabold tracking-widest text-purpleDeep">UPCOMING EVENTS</span>
                            <span class="text-[11px] font-bold px-2.5 py-0.5 bg-purpleDeep text-white">COMING SOON</span>
                        </div>
                        <h3 class="text-lg font-bold text-textMain mb-2">開催予定のイベント</h3>
                        <p class="text-xs sm:text-sm text-textMuted leading-relaxed mb-6">
                            現在、学生主導のビジネス・イベント企画を準備中です。日程・会場・参加方法などの詳細は確定次第、本ページおよび公式SNSにてお知らせいたします。
                        </p>
                    </div>
                    <div class="flex flex-wrap items-center gap-3 pt-4 border-t border-borderGray">
                        <button
                            type="button"
                            onclick="openEventModal('開催予定イベント（準備中）', '日程未定（確定次第公開）', '未定（オンライン／会場調整中）', 'CReIUでは現在、学生が社会人・起業家と対等に関わりながら企画する初回イベントを準備しています。事前案内をご希望の方は、お問い合わせフォームよりご連絡ください。')"
                            class="px-4 py-2 bg-cyanMain hover:bg-cyanDark text-white text-xs font-bold transition-colors cursor-pointer"
                        >
                            準備状況の詳細を見る
                        </button>
                        <a href="#contact" onclick="selectInquiryType('イベント参加・その他')" class="text-xs font-bold text-purpleDeep hover:text-cyanDark underline">
                            案内を希望する &raquo;
                        </a>
                    </div>
                </div>

                <!-- 活動実績 -->
                <div id="achievements" class="reveal reveal-delay-1 hover-lift-card bg-bgSub border border-borderGray p-6 sm:p-8 flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between gap-2 mb-4">
                            <span class="font-en text-xs font-extrabold tracking-widest text-cyanDark">ACHIEVEMENTS</span>
                            <span class="text-[11px] font-bold px-2.5 py-0.5 bg-cyanLight text-cyanDark border border-cyanMain/40">COMING SOON</span>
                        </div>
                        <h3 class="text-lg font-bold text-textMain mb-2">これまでの活動実績</h3>
                        <p class="text-xs sm:text-sm text-textMuted leading-relaxed mb-6">
                            設立直後のため、実績数値や事例は公開準備中です。虚偽や仮の数字は掲載せず、実際に形になった取り組みや協賛・連携事例を順次公開していきます。
                        </p>
                    </div>
                    <div class="flex flex-wrap items-center justify-between gap-3 pt-4 border-t border-borderGray text-xs text-textMuted">
                        <span>掲載予定：企画レポート・協賛事例・登壇記録</span>
                        <a href="#contact" onclick="selectInquiryType('スポンサー・協賛について')" class="font-bold text-purpleDeep hover:text-cyanDark underline">
                            協賛・連携のご相談 &raquo;
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- お知らせ（NEWS：設立のお知らせ1件のみ） -->
    <section id="news" class="py-12 bg-white">
        <div class="reveal max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between border-b-2 border-purpleDeep pb-2.5 mb-5">
                <div class="flex items-baseline gap-3">
                    <h2 class="font-en text-xl sm:text-2xl font-extrabold text-purpleDeep tracking-wide">NEWS</h2>
                    <span class="text-xs font-bold text-textMuted">お知らせ</span>
                </div>
                <span class="font-en text-[11px] font-bold text-cyanDark tracking-widest">FOUNDING</span>
            </div>

            <div class="divide-y divide-borderGray border-b border-borderGray">
                <button
                    type="button"
                    onclick="openEventModal('学生団体「CReIU（クレイユ）」を設立しました。', '設立記念お知らせ', 'CReIU 事務局', '名前の由来は「create ideal underage（未成年『学生』が理想を現実にする）」。学生が理想を現実の壁にぶつかりながらも形にし、社会人・起業家と対等な関係で関わる土台を作るため、CReIUを設立しました。')"
                    class="w-full py-4 px-2 hover:bg-bgSub transition-colors flex flex-col sm:flex-row sm:items-center gap-2 sm:gap-4 text-left group cursor-pointer"
                >
                    <span class="inline-flex items-center gap-1.5 w-fit px-2.5 py-0.5 text-[11px] font-bold bg-purpleDeep text-white">
                        <span class="status-dot bg-cyanMain" style="width:6px;height:6px;"></span>
                        設立
                    </span>
                    <span class="text-sm font-bold text-textMain group-hover:text-cyanDark transition-colors flex-1">
                        学生団体「CReIU（クレイユ）」を設立しました。
                    </span>
                    <span class="text-xs font-bold text-cyanDark shrink-0">由来・詳細を見る &raquo;</span>
                </button>
            </div>
        </div>
    </section>

    <!-- 7. 3連シアンブルー・バナーボタン ＋ スポンサー企業様募集（Coming Soon） -->
    <section id="recruit-banners" class="py-10 bg-bgSub border-y border-borderGray">
        <div class="reveal max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col lg:flex-row items-stretch justify-between gap-6">
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 w-full lg:w-3/4">
                    <a href="#contact" onclick="selectInquiryType('運営メンバー応募')" class="banner-shine hover-lift-card bg-cyanMain hover:bg-cyanDark text-white px-5 py-4 flex items-center justify-between shadow-sm">
                        <div>
                            <span class="block text-sm font-bold">運営メンバー募集</span>
                            <span class="block font-en text-[10px] tracking-widest opacity-85 mt-0.5">RECRUIT</span>
                        </div>
                        <span class="text-white/80 text-lg">&raquo;</span>
                    </a>
                    <a href="#contact" onclick="selectInquiryType('スポンサー・協賛について')" class="banner-shine hover-lift-card bg-cyanMain hover:bg-cyanDark text-white px-5 py-4 flex items-center justify-between shadow-sm">
                        <div>
                            <span class="block text-sm font-bold">スポンサー・協賛企業募集</span>
                            <span class="block font-en text-[10px] tracking-widest opacity-85 mt-0.5">SPONSORS</span>
                        </div>
                        <span class="text-white/80 text-lg">&raquo;</span>
                    </a>
                    <a href="#achievements" class="banner-shine hover-lift-card bg-cyanMain hover:bg-cyanDark text-white px-5 py-4 flex items-center justify-between shadow-sm">
                        <div>
                            <span class="block text-sm font-bold">これまでの実績</span>
                            <span class="block font-en text-[10px] tracking-widest opacity-85 mt-0.5">ACHIEVEMENTS</span>
                        </div>
                        <span class="text-white/80 text-lg">&raquo;</span>
                    </a>
                </div>

                <!-- 協賛企業・スポンサー紹介（Coming Soon） -->
                <div id="sponsors" class="hover-lift-card w-full lg:w-1/4 bg-white border border-dashed border-cyanMain/50 p-4 flex flex-col justify-center items-center text-center">
                    <span class="font-en text-[10px] font-extrabold text-purpleDeep tracking-widest inline-flex items-center gap-1.5">
                        <span class="status-dot bg-cyanMain" style="width: 6px; height: 6px;"></span>
                        SPONSORS / COMING SOON
                    </span>
                    <p class="text-[11px] text-textMuted leading-snug mt-1 mb-2">
                        協賛企業様を募集中です。<br>決まり次第こちらに掲載いたします。
                    </p>
                    <a href="#contact" onclick="selectInquiryType('スポンサー・協賛について')" class="text-[11px] font-bold text-cyanDark hover:text-purpleDeep underline transition-colors">
                        協賛のご相談はこちら &raquo;
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- 8. お問い合わせフォームセクション（安全・確実なGoogleフォーム＋mailto連携） -->
    <section id="contact" class="py-16 sm:py-20 bg-white">
        <div class="reveal max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-10">
                <h2 class="font-en text-2xl sm:text-3xl font-extrabold text-purpleDeep tracking-wide mb-2">CONTACT</h2>
                <p class="text-sm font-bold text-textMain mb-2">お問い合わせフォーム</p>
                <p class="text-xs sm:text-sm text-textMuted">
                    スポンサー・協賛のご相談、運営メンバーへの応募、取材やイベントに関するお問い合わせはこちらからご連絡ください。
                </p>
            </div>

            <form id="contact-form" class="bg-bgSub border border-borderGray p-6 sm:p-10 space-y-5">
                <div>
                    <label for="inquiry-type" class="block text-xs font-bold text-textMain mb-2">
                        お問い合わせ種別 <span class="text-red-500">*</span>
                    </label>
                    <select id="inquiry-type" name="inquiry-type" required class="w-full px-4 py-3 bg-white border border-borderGray text-sm text-textMain focus:outline-none focus:border-cyanMain">
                        <option value="スポンサー・協賛について">スポンサー・協賛について</option>
                        <option value="運営メンバー応募">運営メンバー応募</option>
                        <option value="イベント参加・その他">イベント参加・その他</option>
                    </select>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                    <div>
                        <label for="name" class="block text-xs font-bold text-textMain mb-2">
                            お名前・団体/企業名 <span class="text-red-500">*</span>
                        </label>
                        <input type="text" id="name" name="name" required placeholder="山田 太郎 / 株式会社〇〇" class="w-full px-4 py-3 bg-white border border-borderGray text-sm text-textMain focus:outline-none focus:border-cyanMain">
                    </div>
                    <div>
                        <label for="email" class="block text-xs font-bold text-textMain mb-2">
                            メールアドレス <span class="text-red-500">*</span>
                        </label>
                        <input type="email" id="email" name="email" required placeholder="example@gmail.com" class="w-full px-4 py-3 bg-white border border-borderGray text-sm text-textMain focus:outline-none focus:border-cyanMain">
                    </div>
                </div>

                <div>
                    <label for="message" class="block text-xs font-bold text-textMain mb-2">
                        メッセージ内容 <span class="text-red-500">*</span>
                    </label>
                    <textarea id="message" name="message" rows="5" required placeholder="ご相談内容やご用件をご記入ください。" class="w-full px-4 py-3 bg-white border border-borderGray text-sm text-textMain focus:outline-none focus:border-cyanMain resize-none"></textarea>
                </div>

                <div class="pt-2 flex flex-col sm:flex-row items-center justify-center gap-3">
                    <button id="contact-submit-btn" type="submit" class="w-full sm:w-64 py-3.5 bg-purpleDeep hover:bg-purpleHover text-white font-bold text-sm tracking-widest transition-colors shadow-sm flex items-center justify-center gap-2 cursor-pointer">
                        <span>内容を確認して送信</span>
                    </button>
                    <button id="google-form-btn" type="button" onclick="openGoogleForm()" class="w-full sm:w-64 py-3.5 bg-white hover:bg-cyanLight text-purpleDeep border border-purpleDeep font-bold text-sm tracking-wide transition-colors flex items-center justify-center gap-2 cursor-pointer">
                        <i class="fa-brands fa-google text-cyanMain"></i>
                        <span>Googleフォームで回答する</span>
                    </button>
                </div>

                <!-- Googleフォーム未設定時の案内メッセージ -->
                <div id="google-form-notice" class="hidden mt-3 p-3 bg-white border border-cyanMain/60 text-xs text-textMain text-center">
                    現在GoogleフォームのURLが未設定です。コード内の <code class="bg-bgSub px-1.5 py-0.5 font-mono text-purpleDeep">GOOGLE_FORM_URL</code> にフォームURLを設定するか、<button type="button" onclick="copyEmailOnly()" class="text-cyanDark font-bold underline cursor-pointer">creiu.group@gmail.com</button> まで直接ご連絡ください。
                </div>
            </form>

            <!-- 確認・送信案内パネル（外部fetchを一切行わないためエラーやフリーズが起きない） -->
            <div id="form-success" class="hidden mt-6 p-8 bg-cyanLight border border-cyanMain text-center space-y-4">
                <i class="fa-solid fa-circle-check text-3xl text-cyanMain"></i>
                <div>
                    <h3 class="text-base font-bold text-purpleDeep mb-1">お問い合わせ内容を確認しました</h3>
                    <p class="text-xs sm:text-sm text-textMain leading-relaxed">
                        下のボタンを押すと、入力内容を反映した状態でメールソフトが起動します。<br>
                        宛先：<span class="font-en font-bold text-purpleDeep">creiu.group@gmail.com</span>
                    </p>
                </div>
                <div class="flex flex-wrap items-center justify-center gap-3 pt-1">
                    <a id="mailto-launch-btn" href="mailto:creiu.group@gmail.com" class="inline-flex items-center gap-2 px-6 py-3 bg-purpleDeep hover:bg-purpleHover text-white font-bold text-xs sm:text-sm transition-colors shadow-sm">
                        <i class="fa-regular fa-envelope"></i>
                        <span>メールソフトを開いて送信する</span>
                    </a>
                    <button type="button" onclick="copyEmailOnly()" class="inline-flex items-center gap-2 px-5 py-3 bg-white hover:bg-bgSub text-purpleDeep border border-purpleDeep font-bold text-xs sm:text-sm transition-colors cursor-pointer">
                        <i class="fa-regular fa-copy"></i>
                        <span>メールアドレスをコピー</span>
                    </button>
                    <button type="button" onclick="resetContactForm()" class="inline-flex items-center gap-2 px-4 py-3 text-xs font-bold text-textMuted hover:text-purpleDeep underline cursor-pointer">
                        フォームを修正する
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- 9. フッター（ディープパープル背景） -->
    <footer class="relative bg-purpleDeep text-white pt-14 pb-0 mt-10">
        <a href="#top" class="absolute -top-6 right-6 sm:right-12 w-12 h-12 rounded-full bg-white text-purpleDeep border-2 border-purpleDeep hover:bg-cyanMain hover:text-white hover:border-cyanMain flex items-center justify-center shadow-md transition-colors" aria-label="ページトップへ戻る">
            <i class="fa-solid fa-chevron-up text-sm"></i>
        </a>

        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 pb-12">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-10">
                <div class="lg:col-span-6 grid grid-cols-2 sm:grid-cols-3 gap-6 text-xs text-white/90">
                    <ul class="space-y-3">
                        <li><a href="#top" class="hover:text-cyanMain transition-colors">&gt; トップ</a></li>
                        <li><a href="#features" class="hover:text-cyanMain transition-colors">&gt; 理念・ビジョン</a></li>
                        <li><a href="#feature-detail" class="hover:text-cyanMain transition-colors">&gt; 活動の特徴</a></li>
                    </ul>
                    <ul class="space-y-3">
                        <li><a href="#news" class="hover:text-cyanMain transition-colors">&gt; NEWS</a></li>
                        <li><a href="#events-achievements" class="hover:text-cyanMain transition-colors">&gt; イベント・実績</a></li>
                        <li><a href="#sponsors" class="hover:text-cyanMain transition-colors">&gt; スポンサー企業様</a></li>
                    </ul>
                    <ul class="space-y-3">
                        <li><a href="#recruit-banners" class="hover:text-cyanMain transition-colors">&gt; 運営メンバー募集</a></li>
                        <li><a href="#contact" class="hover:text-cyanMain transition-colors">&gt; お問い合わせ</a></li>
                    </ul>
                </div>

                <div class="lg:col-span-6 lg:border-l lg:border-white/20 lg:pl-10 flex flex-col gap-5">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                        <div class="flex items-center space-x-2.5">
                            <div class="w-8 h-8 rounded bg-white text-purpleDeep flex items-center justify-center font-en font-black text-sm">
                                C
                            </div>
                            <div class="leading-tight">
                                <span class="block text-base font-bold">学生団体 CReIU</span>
                                <span class="block font-en text-[9px] tracking-widest opacity-80">CREATE IDEAL UNDERAGE</span>
                            </div>
                        </div>
                        <a href="#contact" class="inline-block border border-white/70 hover:bg-white hover:text-purpleDeep text-white text-xs font-bold px-5 py-2.5 text-center transition-colors">
                            お問い合わせはこちら
                        </a>
                    </div>
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 text-xs text-white/80">
                        <button type="button" onclick="copyEmailOnly()" class="hover:text-cyanMain transition-colors flex items-center gap-2 cursor-pointer w-fit">
                            <i class="fa-regular fa-envelope"></i>
                            <span>creiu.group@gmail.com</span>
                            <i class="fa-regular fa-copy text-[10px] opacity-75"></i>
                        </button>
                        <div class="flex items-center gap-4 text-sm">
                            <a href="#contact" aria-label="お問い合わせ" class="hover:text-cyanMain transition-colors"><i class="fa-brands fa-x-twitter"></i></a>
                            <a href="#contact" aria-label="お問い合わせ" class="hover:text-cyanMain transition-colors"><i class="fa-brands fa-instagram"></i></a>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <div class="bg-purpleDarker py-4 text-center text-[11px] text-white/75 tracking-wide">
            &copy; 学生団体 CReIU（クレイユ） All rights reserved.
        </div>
    </footer>

    <!-- 詳細モーダル（設立NEWS・イベント準備状況共通） -->
    <div id="event-modal" class="hidden fixed inset-0 z-50 bg-black/55 backdrop-blur-[2px] items-center justify-center p-4" role="dialog" aria-modal="true" aria-labelledby="modal-title">
        <div class="bg-white max-w-lg w-full border-t-4 border-t-cyanMain shadow-2xl p-6 sm:p-8 relative">
            <button type="button" onclick="closeEventModal()" class="absolute top-4 right-4 w-8 h-8 flex items-center justify-center text-textMuted hover:text-purpleDeep cursor-pointer" aria-label="閉じる">
                <i class="fa-solid fa-xmark text-lg"></i>
            </button>
            <div class="mb-4">
                <span id="modal-date" class="inline-block text-[11px] font-bold px-2.5 py-0.5 bg-cyanLight text-cyanDark mb-2"></span>
                <h3 id="modal-title" class="text-lg sm:text-xl font-bold text-purpleDeep leading-snug pr-6"></h3>
                <p id="modal-location" class="text-xs text-textMuted mt-1.5 flex items-center gap-1.5">
                    <i class="fa-solid fa-location-dot text-cyanMain"></i>
                    <span></span>
                </p>
            </div>
            <p id="modal-desc" class="text-xs sm:text-sm text-textMain leading-relaxed mb-6 border-t border-borderGray pt-4"></p>
            <div class="flex flex-wrap justify-end gap-3">
                <button type="button" onclick="closeEventModal()" class="px-5 py-2.5 bg-bgSub hover:bg-borderGray text-textMain text-xs font-bold transition-colors cursor-pointer">
                    閉じる
                </button>
                <a href="#contact" onclick="closeEventModal()" class="px-5 py-2.5 bg-purpleDeep hover:bg-purpleHover text-white text-xs font-bold transition-colors">
                    お問い合わせへ
                </a>
            </div>
        </div>
    </div>

    <!-- メールコピー完了トースト通知 -->
    <div id="copy-toast" class="fixed bottom-6 left-1/2 -translate-x-1/2 z-50 bg-purpleDeep text-white text-xs font-bold px-5 py-3 shadow-lg border border-cyanMain/50 opacity-0 translate-y-2 pointer-events-none flex items-center gap-2">
        <i class="fa-solid fa-check text-cyanMain"></i>
        <span>creiu.group@gmail.com をコピーしました</span>
    </div>

    <!-- 安全・非ブロック型 JavaScript -->
    <script>
        // ============================================================
        // Googleフォーム連携設定
        // Googleフォームを作成したら、下の "" の中に公開URLを貼り付けてください。
        // 例: const GOOGLE_FORM_URL = "https://docs.google.com/forms/d/e/XXXX/viewform";
        // ============================================================
        const GOOGLE_FORM_URL = "";

        // トースト通知表示
        function showToast() {
            const toast = document.getElementById('copy-toast');
            if (!toast) return;
            toast.classList.remove('opacity-0', 'translate-y-2', 'pointer-events-none');
            toast.classList.add('opacity-100', 'translate-y-0');
            setTimeout(() => {
                toast.classList.remove('opacity-100', 'translate-y-0');
                toast.classList.add('opacity-0', 'translate-y-2', 'pointer-events-none');
            }, 2500);
        }

        // メールアドレスコピー（iFrame制限対応のため execCommand を使用）
        function copyEmailOnly() {
            try {
                const email = 'creiu.group@gmail.com';
                const tempInput = document.createElement('input');
                tempInput.value = email;
                document.body.appendChild(tempInput);
                tempInput.select();
                document.execCommand('copy');
                document.body.removeChild(tempInput);
                showToast();
            } catch (e) {
                showToast();
            }
        }

        // コピーしつつお問い合わせへスクロール
        function copyEmailAndScroll(e) {
            if (e && e.preventDefault) e.preventDefault();
            copyEmailOnly();
            const contactSection = document.getElementById('contact');
            if (contactSection) {
                contactSection.scrollIntoView({ behavior: 'smooth' });
            }
        }

        // お問い合わせ種別を自動選択
        function selectInquiryType(type) {
            const select = document.getElementById('inquiry-type');
            if (select) select.value = type;
        }

        // Googleフォームを開く
        function openGoogleForm() {
            const notice = document.getElementById('google-form-notice');
            if (GOOGLE_FORM_URL && GOOGLE_FORM_URL.trim() !== '') {
                if (notice) notice.classList.add('hidden');
                window.open(GOOGLE_FORM_URL.trim(), '_blank', 'noopener,noreferrer');
            } else if (notice) {
                notice.classList.remove('hidden');
            }
        }

        // フォームを初期状態に戻す
        function resetContactForm() {
            const contactForm = document.getElementById('contact-form');
            const formSuccess = document.getElementById('form-success');
            if (formSuccess) formSuccess.classList.add('hidden');
            if (contactForm) contactForm.classList.remove('hidden');
        }

        // 詳細モーダル開閉
        function openEventModal(title, date, location, desc) {
            const eventModal = document.getElementById('event-modal');
            const titleEl = document.getElementById('modal-title');
            const dateEl = document.getElementById('modal-date');
            const locationContainer = document.getElementById('modal-location');
            const descEl = document.getElementById('modal-desc');

            if (!eventModal) return;
            if (titleEl) titleEl.textContent = title || '';
            if (dateEl) dateEl.textContent = date || '';
            if (locationContainer) {
                const span = locationContainer.querySelector('span');
                if (span) span.textContent = location || '';
            }
            if (descEl) descEl.textContent = desc || '';

            eventModal.classList.remove('hidden');
            eventModal.classList.add('flex');
        }

        function closeEventModal() {
            const eventModal = document.getElementById('event-modal');
            if (!eventModal) return;
            eventModal.classList.add('hidden');
            eventModal.classList.remove('flex');
        }

        // すべての初期化処理を DOMContentLoaded 内で安全に実行
        document.addEventListener('DOMContentLoaded', () => {
            // 1. プリローダーの強制除去（window.loadに依存しない）
            setTimeout(() => {
                const preloader = document.getElementById('preloader');
                if (preloader) preloader.remove();
            }, 900);

            // 2. モバイルメニュー開閉
            const mobileMenuBtn = document.getElementById('mobile-menu-btn');
            const mobileMenu = document.getElementById('mobile-menu');
            if (mobileMenuBtn && mobileMenu) {
                mobileMenuBtn.addEventListener('click', () => {
                    mobileMenu.classList.toggle('hidden');
                });
                const mobileLinks = document.querySelectorAll('.mobile-link');
                mobileLinks.forEach((link) => {
                    link.addEventListener('click', () => mobileMenu.classList.add('hidden'));
                });
            }

            // 3. モーダル背景クリックで閉じる
            const eventModal = document.getElementById('event-modal');
            if (eventModal) {
                eventModal.addEventListener('click', (e) => {
                    if (e.target === eventModal) closeEventModal();
                });
            }

            // 4. 安全なお問い合わせフォーム処理（外部fetchを使わず即時mailtoリンク生成）
            const contactForm = document.getElementById('contact-form');
            const formSuccess = document.getElementById('form-success');
            const mailtoBtn = document.getElementById('mailto-launch-btn');
            if (contactForm && formSuccess) {
                contactForm.addEventListener('submit', (e) => {
                    e.preventDefault();
                    const typeEl = document.getElementById('inquiry-type');
                    const nameEl = document.getElementById('name');
                    const emailEl = document.getElementById('email');
                    const messageEl = document.getElementById('message');

                    const typeVal = typeEl ? typeEl.value : 'お問い合わせ';
                    const nameVal = nameEl ? nameEl.value.trim() : '';
                    const emailVal = emailEl ? emailEl.value.trim() : '';
                    const messageVal = messageEl ? messageEl.value.trim() : '';

                    const subject = encodeURIComponent(`【CReIU公式サイト】${typeVal}`);
                    const body = encodeURIComponent(
                        `お問い合わせ種別: ${typeVal}\n` +
                        `お名前・団体/企業名: ${nameVal}\n` +
                        `メールアドレス: ${emailVal}\n\n` +
                        `メッセージ内容:\n${messageVal}`
                    );

                    if (mailtoBtn) {
                        mailtoBtn.setAttribute('href', `mailto:creiu.group@gmail.com?subject=${subject}&body=${body}`);
                    }

                    contactForm.classList.add('hidden');
                    formSuccess.classList.remove('hidden');
                    formSuccess.scrollIntoView({ behavior: 'smooth', block: 'center' });
                });
            }

            // 5. スクロールプログレスバー
            const scrollProgressBar = document.getElementById('scroll-progress-bar');
            if (scrollProgressBar) {
                window.addEventListener('scroll', () => {
                    const scrollTop = window.scrollY || document.documentElement.scrollTop;
                    const docHeight = document.documentElement.scrollHeight - document.documentElement.clientHeight;
                    const percent = docHeight > 0 ? (scrollTop / docHeight) * 100 : 0;
                    scrollProgressBar.style.width = percent + '%';
                }, { passive: true });
            }

            // 6. スクロール連動リビール（IntersectionObserver非対応環境では常時表示）
            if ('IntersectionObserver' in window) {
                document.body.classList.add('js-reveal-enabled');
                const revealElements = document.querySelectorAll('.reveal');
                const revealObserver = new IntersectionObserver((entries, observer) => {
                    entries.forEach((entry) => {
                        if (entry.isIntersecting) {
                            entry.target.classList.add('is-visible');
                            observer.unobserve(entry.target);
                        }
                    });
                }, { threshold: 0.08, rootMargin: '0px 0px -20px 0px' });

                revealElements.forEach((el) => revealObserver.observe(el));

                // 万一Observerが発火しにくい画面サイズでも1.2秒後にすべて表示するフェイルセーフ
                setTimeout(() => {
                    revealElements.forEach((el) => el.classList.add('is-visible'));
                }, 1200);
            }

            // 7. 軽量・安全 ヒーロー Canvas パーティクルネットワーク（try/catchで保護・最大35個）
            try {
                const heroSection = document.getElementById('hero-section');
                const canvas = document.getElementById('hero-particle-canvas');
                const parallaxContent = document.getElementById('hero-parallax-content');
                if (heroSection && canvas && canvas.getContext) {
                    const ctx = canvas.getContext('2d');
                    if (ctx) {
                        let width = 0;
                        let height = 0;
                        let particles = [];
                        const pointer = { x: null, y: null, active: false };
                        const colors = ['#FFFFFF', '#00A8CC', '#7CE7FF', '#C4B5FD'];

                        const createParticles = () => {
                            const count = Math.min(35, Math.max(18, Math.floor((width * height) / 18000)));
                            particles = [];
                            for (let i = 0; i < count; i++) {
                                const depth = 0.5 + Math.random() * 0.7;
                                particles.push({
                                    x: Math.random() * width,
                                    y: Math.random() * height,
                                    vx: (Math.random() - 0.5) * 0.45 * depth,
                                    vy: (Math.random() - 0.5) * 0.45 * depth,
                                    r: (1.3 + Math.random() * 1.9) * depth,
                                    color: colors[i % colors.length]
                                });
                            }
                        };

                        const resizeCanvas = () => {
                            const rect = heroSection.getBoundingClientRect();
                            const dpr = Math.min(window.devicePixelRatio || 1, 2);
                            width = Math.max(1, rect.width);
                            height = Math.max(1, rect.height);
                            canvas.width = width * dpr;
                            canvas.height = height * dpr;
                            ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
                            createParticles();
                        };

                        const updatePointer = (clientX, clientY) => {
                            const rect = heroSection.getBoundingClientRect();
                            pointer.x = clientX - rect.left;
                            pointer.y = clientY - rect.top;
                            pointer.active = true;
                            if (parallaxContent && width > 0 && height > 0) {
                                const rx = ((pointer.x / width) - 0.5) * 12;
                                const ry = ((pointer.y / height) - 0.5) * 8;
                                parallaxContent.style.transform = `translate3d(${rx}px, ${ry}px, 0)`;
                            }
                        };

                        const resetPointer = () => {
                            pointer.active = false;
                            if (parallaxContent) {
                                parallaxContent.style.transform = 'translate3d(0px, 0px, 0)';
                            }
                        };

                        heroSection.addEventListener('mousemove', (e) => updatePointer(e.clientX, e.clientY));
                        heroSection.addEventListener('mouseleave', resetPointer);
                        heroSection.addEventListener('touchstart', (e) => {
                            if (e.touches && e.touches[0]) updatePointer(e.touches[0].clientX, e.touches[0].clientY);
                        }, { passive: true });
                        heroSection.addEventListener('touchmove', (e) => {
                            if (e.touches && e.touches[0]) updatePointer(e.touches[0].clientX, e.touches[0].clientY);
                        }, { passive: true });
                        heroSection.addEventListener('touchend', resetPointer);

                        const draw = () => {
                            ctx.clearRect(0, 0, width, height);
                            const maxLinkDist = width < 640 ? 90 : 125;

                            for (let i = 0; i < particles.length; i++) {
                                const p = particles[i];
                                p.x += p.vx;
                                p.y += p.vy;

                                if (p.x < -10) p.x = width + 10;
                                if (p.x > width + 10) p.x = -10;
                                if (p.y < -10) p.y = height + 10;
                                if (p.y > height + 10) p.y = -10;

                                if (pointer.active && pointer.x !== null) {
                                    const dx = p.x - pointer.x;
                                    const dy = p.y - pointer.y;
                                    const dist = Math.hypot(dx, dy);
                                    if (dist < 140 && dist > 0) {
                                        ctx.beginPath();
                                        ctx.moveTo(p.x, p.y);
                                        ctx.lineTo(pointer.x, pointer.y);
                                        ctx.strokeStyle = `rgba(0, 168, 204, ${((1 - dist / 140) * 0.6).toFixed(3)})`;
                                        ctx.lineWidth = 1.1;
                                        ctx.stroke();
                                    }
                                }

                                for (let j = i + 1; j < particles.length; j++) {
                                    const p2 = particles[j];
                                    const dx = p.x - p2.x;
                                    const dy = p.y - p2.y;
                                    const dist = Math.hypot(dx, dy);
                                    if (dist < maxLinkDist) {
                                        ctx.beginPath();
                                        ctx.moveTo(p.x, p.y);
                                        ctx.lineTo(p2.x, p2.y);
                                        ctx.strokeStyle = `rgba(255, 255, 255, ${((1 - dist / maxLinkDist) * 0.35).toFixed(3)})`;
                                        ctx.lineWidth = 0.8;
                                        ctx.stroke();
                                    }
                                }

                                ctx.beginPath();
                                ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
                                ctx.fillStyle = p.color;
                                ctx.globalAlpha = 0.8;
                                ctx.fill();
                                ctx.globalAlpha = 1;
                            }

                            requestAnimationFrame(draw);
                        };

                        window.addEventListener('resize', resizeCanvas);
                        resizeCanvas();
                        draw();
                    }
                }
            } catch (e) {
                // Canvas初期化に失敗してもページ全体は正常に動作させる
            }
        });
    </script>
</body>
</html>
