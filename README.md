<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>シス単 ミニマル・フレーズ マスター</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & Noto Sans JP -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+JP:wght@400;500;700;800&display=swap" rel="stylesheet">
    <!-- Font Awesome for Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Inter"', '"Noto Sans JP"', 'sans-serif'],
                    },
                    colors: {
                        systan: {
                            50: '#eff6ff',
                            100: '#dbeafe',
                            200: '#bfdbfe',
                            300: '#93c5fd',
                            400: '#60a5fa',
                            500: '#2563eb', // メインの鮮やかなブルー
                            600: '#1d4ed8',
                            700: '#1e40af',
                            800: '#1e3a8a',
                            900: '#172554',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        /* カスタムスクロールバーと微調整 */
        body {
            background-color: #f8fafc;
            color: #0f172a;
            -webkit-tap-highlight-color: transparent;
        }
        .jp-phrase-box {
            border: 2.5px solid #2563eb;
            background: linear-gradient(180deg, #ffffff 0%, #eff6ff 100%);
            box-shadow: 0 4px 14px rgba(37, 99, 235, 0.08);
        }
        .fade-in {
            animation: fadeIn 0.25s ease-out forwards;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(6px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body class="min-h-screen flex flex-col">

    <!-- ヘッダー -->
    <header class="bg-white border-b border-slate-200 sticky top-0 z-30 shadow-sm">
        <div class="max-w-4xl mx-auto px-4 h-16 flex items-center justify-between">
            <button onclick="navigateMenu()" class="flex items-center gap-2.5 text-left group focus:outline-none">
                <div class="w-9 h-9 rounded-xl bg-systan-500 text-white flex items-center justify-center font-extrabold text-lg shadow-sm group-hover:bg-systan-600 transition">
                    S
                </div>
                <div>
                    <span class="text-xs font-bold text-systan-600 tracking-wider block leading-none">SYSTEM ENGLISH WORDS</span>
                    <h1 class="text-base sm:text-lg font-extrabold text-slate-800 tracking-tight leading-tight">
                        シス単 ミニマル・フレーズ マスター
                    </h1>
                </div>
            </button>

            <div id="header-actions" class="flex items-center gap-2">
                <button id="btn-home-nav" onclick="confirmQuitStudy()" class="hidden px-3 py-1.5 text-sm font-semibold text-slate-600 hover:text-systan-600 hover:bg-systan-50 rounded-lg transition">
                    <i class="fa-solid fa-house mr-1"></i>設定へ
                </button>
            </div>
        </div>
    </header>

    <!-- メインコンテンツ領域 -->
    <main class="flex-1 max-w-4xl w-full mx-auto px-4 py-6 sm:py-8">

        <!-- ==========================================
             0. モード選択（ホーム）画面
             ========================================== -->
        <section id="view-menu" class="space-y-6 fade-in">
            <div class="bg-white rounded-2xl p-5 sm:p-6 border border-slate-200 shadow-sm space-y-4">
                <h2 class="text-lg font-bold text-slate-800 flex items-center gap-2">
                    <i class="fa-solid fa-book-open text-systan-500"></i>
                    学習する教材を選択
                </h2>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-3.5">
                    <button type="button" onclick="selectMode('vocab')" class="group text-left p-5 rounded-2xl bg-systan-500 hover:bg-systan-600 active:scale-[0.98] text-white shadow-lg shadow-systan-500/20 transition">
                        <div class="inline-flex items-center gap-1.5 text-xs font-bold bg-white/20 px-2.5 py-0.5 rounded-full mb-2"><i class="fa-solid fa-spell-check"></i> 全2027語</div>
                        <div class="text-2xl font-extrabold tracking-tight">シス単</div>
                        <div class="text-xs text-systan-100 mt-1">システム英単語のミニマル・フレーズ</div>
                        <div id="menu-stat-vocab" class="text-[11px] font-bold mt-3 text-white/90"></div>
                    </button>
                    <button type="button" onclick="selectMode('sent')" class="group text-left p-5 rounded-2xl bg-emerald-600 hover:bg-emerald-700 active:scale-[0.98] text-white shadow-lg shadow-emerald-600/20 transition">
                        <div class="inline-flex items-center gap-1.5 text-xs font-bold bg-white/20 px-2.5 py-0.5 rounded-full mb-2"><i class="fa-solid fa-quote-left"></i> 全572文</div>
                        <div class="text-2xl font-extrabold tracking-tight">暗唱例文</div>
                        <div class="text-xs text-emerald-100 mt-1">暗唱例文集の英文（( )は省略可・[ ]は別解）</div>
                        <div id="menu-stat-sent" class="text-[11px] font-bold mt-3 text-white/90"></div>
                    </button>
                    <button type="button" onclick="selectMode('both')" class="group text-left p-5 rounded-2xl bg-slate-800 hover:bg-slate-900 active:scale-[0.98] text-white shadow-lg shadow-slate-800/20 transition">
                        <div class="inline-flex items-center gap-1.5 text-xs font-bold bg-white/15 text-amber-300 px-2.5 py-0.5 rounded-full mb-2"><i class="fa-solid fa-layer-group"></i> ミックス</div>
                        <div class="text-2xl font-extrabold tracking-tight">シス単と暗唱例文</div>
                        <div class="text-xs text-slate-300 mt-1">両方の範囲を選んで一緒に出題（採点は暗唱例文方式）</div>
                        <div id="menu-stat-both" class="text-[11px] font-bold mt-3 text-white/80"></div>
                    </button>
                </div>
            </div>
            <!-- 学習サマリーカード -->
            <div class="bg-white rounded-2xl p-5 sm:p-6 border border-slate-200 shadow-sm">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-4">
                    <div>
                        <h2 class="text-lg font-bold text-slate-800 flex items-center gap-2">
                            <i class="fa-solid fa-chart-pie text-systan-500"></i>
                            現在の学習状況（全収録数: <span id="stat-total-count">2599</span>問 ＝ シス単2027語＋暗唱例文572文）
                        </h2>
                        <p class="text-xs text-slate-500 mt-0.5">学習データはブラウザに自動保存されます</p>
                    </div>
                    <button onclick="openResetModal()" class="self-start sm:self-auto text-xs font-semibold text-slate-500 hover:text-red-600 bg-slate-100 hover:bg-red-50 px-3 py-1.5 rounded-lg transition">
                        <i class="fa-solid fa-rotate-left mr-1"></i>学習記録をリセット
                    </button>
                </div>

                <!-- ステータスバー -->
                <div class="w-full h-3 bg-slate-100 rounded-full overflow-hidden flex mb-4">
                    <div id="bar-mastered" class="bg-emerald-500 h-full transition-all duration-500" style="width: 0%"></div>
                    <div id="bar-review" class="bg-amber-400 h-full transition-all duration-500" style="width: 0%"></div>
                </div>

                <div class="grid grid-cols-3 gap-3 text-center">
                    <div class="bg-emerald-50/70 border border-emerald-100 rounded-xl p-3">
                        <div class="text-xs font-bold text-emerald-700 mb-0.5">習得済み</div>
                        <div class="text-xl sm:text-2xl font-extrabold text-emerald-600" id="stat-mastered">0</div>
                    </div>
                    <div class="bg-amber-50/70 border border-amber-100 rounded-xl p-3">
                        <div class="text-xs font-bold text-amber-700 mb-0.5">要復習（苦手）</div>
                        <div class="text-xl sm:text-2xl font-extrabold text-amber-600" id="stat-review">0</div>
                    </div>
                    <div class="bg-slate-50 border border-slate-200/70 rounded-xl p-3">
                        <div class="text-xs font-bold text-slate-600 mb-0.5">未学習</div>
                        <div class="text-xl sm:text-2xl font-extrabold text-slate-700" id="stat-unlearned">2599</div>
                    </div>
                </div>
            </div>

            <!-- サイト内バックアップ & 復元パネル（ダウンロード不要） -->
            <div class="bg-white rounded-2xl p-5 sm:p-6 border border-slate-200 shadow-sm space-y-4">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                    <div>
                        <h2 class="text-base sm:text-lg font-bold text-slate-800 flex items-center gap-2">
                            <i class="fa-solid fa-shield-halved text-systan-500"></i>
                            学習データのバックアップ・復元（サイト内完結）
                        </h2>
                        <p class="text-xs text-slate-500 mt-0.5">ファイルダウンロード不要。ブラウザ内の退避スロットまたはテキストコピペで保存・復元できます。</p>
                    </div>
                    <span id="backup-slot-status" class="self-start sm:self-auto text-[11px] font-bold px-2.5 py-1 rounded-full bg-slate-100 text-slate-500">
                        スロット未保存
                    </span>
                </div>

                <!-- ブラウザ内バックアップスロット操作 -->
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                    <button type="button" onclick="saveBackupSlot()" class="py-2.5 px-4 rounded-xl bg-systan-50 hover:bg-systan-100 border border-systan-200 text-systan-700 font-bold text-xs sm:text-sm transition flex items-center justify-center gap-2">
                        <i class="fa-solid fa-floppy-disk"></i>現在の記録をスロットに保存
                    </button>
                    <button type="button" id="btn-restore-slot" onclick="restoreBackupSlot()" disabled class="py-2.5 px-4 rounded-xl bg-slate-100 hover:bg-amber-50 border border-slate-200 hover:border-amber-300 text-slate-600 hover:text-amber-800 font-bold text-xs sm:text-sm transition disabled:opacity-45 disabled:pointer-events-none flex items-center justify-center gap-2">
                        <i class="fa-solid fa-clock-rotate-left"></i>スロットから復元
                    </button>
                </div>

                <!-- テキストでのコピペバックアップ -->
                <details class="group bg-slate-50 border border-slate-200 rounded-xl p-3">
                    <summary class="text-xs sm:text-sm font-bold text-slate-700 cursor-pointer flex items-center justify-between select-none list-none">
                        <span class="flex items-center gap-1.5">
                            <i class="fa-solid fa-copy text-slate-500"></i>
                            テキストでコピー・貼り付け復元（別端末・別ブラウザへの移行用）
                        </span>
                        <i class="fa-solid fa-chevron-down text-[10px] text-slate-400 group-open:rotate-180 transition"></i>
                    </summary>
                    <div class="mt-3 space-y-2.5">
                        <textarea id="backup-text-box" rows="3" placeholder="「現在の記録をテキスト出力」を押すとバックアップ用文字列が表示されます。復元したい場合はここに文字列を貼り付けて「テキストから復元」を押してください。" class="w-full bg-white border border-slate-300 rounded-lg p-2.5 text-xs font-mono text-slate-700 focus:outline-none focus:ring-2 focus:ring-systan-500"></textarea>
                        <div class="flex flex-wrap items-center gap-2">
                            <button type="button" onclick="exportBackupTextToBox()" class="px-3 py-1.5 rounded-lg bg-white hover:bg-systan-50 border border-slate-300 text-slate-700 hover:text-systan-700 text-xs font-bold transition">
                                <i class="fa-solid fa-code mr-1"></i>現在の記録をテキスト出力
                            </button>
                            <button type="button" onclick="copyBackupText()" class="px-3 py-1.5 rounded-lg bg-systan-500 hover:bg-systan-600 text-white text-xs font-bold transition">
                                <i class="fa-solid fa-copy mr-1"></i>コピー
                            </button>
                            <button type="button" onclick="importBackupTextFromBox()" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-900 text-white text-xs font-bold transition">
                                <i class="fa-solid fa-file-import mr-1"></i>テキストから復元
                            </button>
                        </div>
                        <p id="backup-feedback-msg" class="hidden text-xs font-bold"></p>
                    </div>
                </details>
            </div>

        </section>

        <!-- ==========================================
             1. ホーム画面
             ========================================== -->
        <section id="view-home" class="hidden space-y-6 fade-in">
            
            <!-- 出題設定 & モード選択パネル -->
            <div class="bg-white rounded-2xl p-5 sm:p-6 border border-slate-200 shadow-sm space-y-5">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2.5">
                    <h2 class="text-lg font-bold text-slate-800 flex items-center gap-2">
                        <i class="fa-solid fa-sliders text-systan-500"></i>
                        学習設定・モード選択
                        <span id="mode-badge" class="text-xs font-extrabold px-2.5 py-1 rounded-full bg-systan-100 text-systan-700"></span>
                    </h2>
                    <button type="button" onclick="navigateMenu()" class="self-start sm:self-auto text-xs font-bold text-slate-600 hover:text-systan-700 bg-slate-100 hover:bg-systan-50 px-3 py-1.5 rounded-lg transition">
                        <i class="fa-solid fa-arrow-left mr-1"></i>教材選択に戻る
                    </button>
                </div>
                <!-- 出題範囲（教材ごとに生成） -->
                <div id="range-panels" class="space-y-4"></div>
                <!-- 出題順序オプション -->
                <div>
                    <label class="block text-sm font-bold text-slate-700 mb-2">
                        <span id="order-step-label">2</span>. 出題順序・フィルター
                    </label>
                    <div class="grid grid-cols-3 gap-1.5 bg-slate-100 p-1.5 rounded-xl items-center">
                        <button type="button" onclick="setOrderMode('sequential')" id="order-sequential" class="order-btn h-full py-2.5 px-2 text-xs sm:text-sm font-bold rounded-lg transition bg-white text-systan-600 shadow-sm">
                            順番通り
                        </button>
                        <button type="button" onclick="setOrderMode('random')" id="order-random" class="order-btn h-full py-2.5 px-2 text-xs sm:text-sm font-bold rounded-lg transition text-slate-600 hover:text-slate-900">
                            ランダム
                        </button>
                        <button type="button" onclick="setOrderMode('weak')" id="order-weak" class="order-btn h-full py-2.5 px-2 text-xs sm:text-sm font-bold rounded-lg transition text-slate-600 hover:text-slate-900">
                            苦手のみ
                        </button>
                    </div>
                </div>

                <!-- 対象問題数プレビュー -->
                <div class="bg-systan-50/80 border border-systan-100 rounded-xl px-4 py-2.5 flex items-center justify-between text-sm">
                    <span class="text-slate-700 font-medium">
                        選択区間: <strong id="selected-range-summary" class="text-systan-700">No. 1 〜 No. 2027</strong>
                    </span>
                    <span class="font-extrabold text-systan-700 text-base shrink-0 ml-2">出題数: <span id="filtered-count">2027</span> 問</span>
                </div>

                <!-- モード開始ボタン -->
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-1">
                    <button onclick="startStudy('card')" class="group relative flex items-center justify-between p-5 rounded-2xl bg-systan-500 hover:bg-systan-600 active:scale-[0.99] text-white shadow-md shadow-systan-500/20 transition text-left">
                        <div>
                            <div class="inline-flex items-center gap-1.5 text-xs font-bold bg-white/20 px-2.5 py-0.5 rounded-full mb-1.5">
                                <i class="fa-solid fa-layer-group"></i> スピード暗記
                            </div>
                            <div class="text-xl font-extrabold tracking-tight">カードで覚える</div>
                            <div class="text-xs text-systan-100 mt-1">日本語を見て意味・フレーズを想起</div>
                        </div>
                        <div class="w-11 h-11 rounded-full bg-white/15 flex items-center justify-center group-hover:translate-x-1 transition">
                            <i class="fa-solid fa-arrow-right text-lg"></i>
                        </div>
                    </button>

                    <button onclick="startStudy('write')" class="group relative flex items-center justify-between p-5 rounded-2xl bg-slate-800 hover:bg-slate-900 active:scale-[0.99] text-white shadow-md shadow-slate-800/15 transition text-left">
                        <div>
                            <div class="inline-flex items-center gap-1.5 text-xs font-bold bg-white/15 text-amber-300 px-2.5 py-0.5 rounded-full mb-1.5">
                                <i class="fa-solid fa-keyboard"></i> 完全一致判定
                            </div>
                            <div class="text-xl font-extrabold tracking-tight">書いて覚える</div>
                            <div id="write-btn-desc" class="text-xs text-slate-300 mt-1">スペル・記号・大文字小文字まで厳密チェック</div>
                        </div>
                        <div class="w-11 h-11 rounded-full bg-white/10 flex items-center justify-center group-hover:translate-x-1 transition">
                            <i class="fa-solid fa-pen-nib text-lg"></i>
                        </div>
                    </button>
                </div>
            </div>

            <!-- 単語・フレーズ一覧テーブル -->
            <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
                <div class="p-4 sm:p-5 border-b border-slate-200 flex flex-col gap-3">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                        <h3 class="text-base font-bold text-slate-800 flex items-center gap-2">
                            <i class="fa-solid fa-list-check text-systan-500"></i>
                            フレーズ一覧（<span id="list-range-label">すべて</span>）
                        </h3>
                        <div class="flex items-center gap-1.5 text-xs flex-wrap">
                            <button onclick="setListFilter('all')" id="list-filter-all" class="list-filter-btn px-2.5 py-1 rounded-md font-bold bg-systan-100 text-systan-700">すべて</button>
                            <button onclick="setListFilter('mastered')" id="list-filter-mastered" class="list-filter-btn px-2.5 py-1 rounded-md font-bold text-slate-500 hover:bg-slate-100">習得済</button>
                            <button onclick="setListFilter('review')" id="list-filter-review" class="list-filter-btn px-2.5 py-1 rounded-md font-bold text-slate-500 hover:bg-slate-100">要復習</button>
                            <button onclick="setListFilter('unlearned')" id="list-filter-unlearned" class="list-filter-btn px-2.5 py-1 rounded-md font-bold text-slate-500 hover:bg-slate-100">未学習</button>
                        </div>
                    </div>
                    <!-- 検索フィルター -->
                    <div class="relative">
                        <i class="fa-solid fa-magnifying-glass text-slate-400 text-xs absolute left-3.5 top-1/2 -translate-y-1/2"></i>
                        <input type="text" id="list-search-input" oninput="renderWordList()" placeholder="選択範囲内の単語・フレーズを検索（英語 / 日本語 / 番号）..." class="w-full bg-slate-50 border border-slate-200 rounded-xl pl-9 pr-4 py-2 text-xs sm:text-sm text-slate-700 focus:outline-none focus:bg-white focus:border-systan-500 transition">
                    </div>
                </div>
                <div class="divide-y divide-slate-100 max-h-[420px] overflow-y-auto" id="word-list-container">
                    <!-- JSで動的に生成 -->
                </div>
            </div>
        </section>

        <!-- ==========================================
             2. 「カードで覚える」モード画面
             ========================================== -->
        <section id="view-card" class="hidden max-w-2xl mx-auto space-y-5 fade-in">
            <!-- 進捗ヘッダー -->
            <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-sm">
                <div class="flex items-center justify-between text-sm font-bold mb-2">
                    <span class="text-systan-600 bg-systan-50 px-3 py-1 rounded-lg">
                        <i class="fa-solid fa-layer-group mr-1.5"></i>カードで覚える
                    </span>
                    <div class="flex items-center gap-3">
                        <span class="text-slate-500"><span id="card-kind-label"></span>No. <strong id="card-word-id" class="text-slate-800 text-base">1</strong></span>
                        <span class="text-slate-700 bg-slate-100 px-3 py-1 rounded-lg">
                            <span id="card-progress-current">1</span> / <span id="card-progress-total">50</span>
                        </span>
                    </div>
                </div>
                <div class="w-full h-2 bg-slate-100 rounded-full overflow-hidden">
                    <div id="card-progress-bar" class="bg-systan-500 h-full transition-all duration-300" style="width: 2%"></div>
                </div>
            </div>

            <!-- 問題カード本体 -->
            <div class="bg-white rounded-3xl p-6 sm:p-8 border border-slate-200 shadow-md space-y-6">
                
                <!-- ステップA: 青枠の日本語フレーズ -->
                <div>
                    <div class="text-xs font-bold text-systan-600 mb-2 flex items-center gap-1.5">
                        <span class="w-2 h-2 rounded-full bg-systan-500"></span>
                        日本語フレーズに対応する英語を思い浮かべよう
                    </div>
                    <div class="jp-phrase-box rounded-2xl p-6 sm:p-8 text-center">
                        <p id="card-jp-text" class="text-2xl sm:text-3xl font-extrabold text-slate-900 tracking-tight leading-snug">
                            彼女の助言に従う
                        </p>
                    </div>
                </div>

                <!-- ステップA用ボタン（「知ってる」「知らない」） -->
                <div id="card-step-a-controls" class="grid grid-cols-2 gap-3 sm:gap-4 pt-2">
                    <button onclick="handleCardStepA(false)" class="py-4 px-4 rounded-2xl border-2 border-slate-200 bg-white hover:bg-slate-50 hover:border-slate-300 active:scale-[0.98] text-slate-700 font-extrabold text-base sm:text-lg transition flex flex-col items-center justify-center gap-1">
                        <span class="text-xs font-bold text-slate-400">思い浮かばない</span>
                        <span><i class="fa-solid fa-xmark text-rose-500 mr-1.5"></i>知らない</span>
                    </button>
                    <button onclick="handleCardStepA(true)" class="py-4 px-4 rounded-2xl bg-systan-500 hover:bg-systan-600 active:scale-[0.98] text-white font-extrabold text-base sm:text-lg shadow-md shadow-systan-500/20 transition flex flex-col items-center justify-center gap-1">
                        <span class="text-xs font-bold text-systan-100">フレーズが浮かんだ</span>
                        <span><i class="fa-solid fa-check mr-1.5"></i>知ってる</span>
                    </button>
                </div>

                <!-- ステップB: 解答表示エリア -->
                <div id="card-step-b-area" class="hidden space-y-6 pt-2 border-t border-slate-100 fade-in">
                    <div class="bg-slate-50 rounded-2xl p-5 sm:p-6 border border-slate-200/80 text-center space-y-3">
                        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white border border-slate-200 text-xs font-bold text-slate-600">
                            <span id="card-headword-label">見出し語:</span>
                            <span id="card-headword" class="text-systan-600 font-extrabold text-sm">follow</span>
                        </div>
                        <p id="card-en-text" class="whitespace-pre-line text-2xl sm:text-3xl font-extrabold text-slate-900 tracking-tight leading-relaxed">
                            <!-- ハイライト付き英文 -->
                        </p>
                        <div>
                            <button onclick="speakCurrentPhrase()" class="inline-flex items-center gap-1.5 text-xs font-bold text-systan-600 hover:text-systan-700 bg-systan-50 hover:bg-systan-100 px-3 py-1.5 rounded-full transition">
                                <i class="fa-solid fa-volume-high"></i> 音声を聞く
                            </button>
                        </div>
                    </div>

                    <!-- ステップB判定ボタン（Aで「知ってる」を選んだ場合） -->
                    <div id="card-step-b-known-choices" class="hidden grid grid-cols-2 gap-3 sm:gap-4">
                        <button onclick="finalizeCardAnswer(false)" class="py-4 px-3 rounded-2xl border-2 border-amber-300 bg-amber-50 hover:bg-amber-100 active:scale-[0.98] text-amber-900 font-extrabold text-sm sm:text-base transition">
                            <i class="fa-solid fa-face-sweat mr-1 text-amber-600"></i>やはり知らなかった…
                        </button>
                        <button onclick="finalizeCardAnswer(true)" class="py-4 px-3 rounded-2xl bg-emerald-500 hover:bg-emerald-600 active:scale-[0.98] text-white font-extrabold text-sm sm:text-base shadow-md shadow-emerald-500/20 transition">
                            <i class="fa-solid fa-circle-check mr-1"></i>知ってた！
                        </button>
                    </div>

                    <!-- ステップB次へボタン（Aで「知らない」を選んだ場合） -->
                    <div id="card-step-b-unknown-choices" class="hidden">
                        <button onclick="finalizeCardAnswer(false)" class="w-full py-4 px-4 rounded-2xl bg-slate-800 hover:bg-slate-900 active:scale-[0.98] text-white font-extrabold text-base shadow-md transition">
                            次へ進む（復習リストに記録） <i class="fa-solid fa-arrow-right ml-1.5"></i>
                        </button>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==========================================
             3. 「書いて覚える」モード画面
             ========================================== -->
        <section id="view-write" class="hidden max-w-2xl mx-auto space-y-5 fade-in">
            <!-- 進捗ヘッダー -->
            <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-sm">
                <div class="flex items-center justify-between text-sm font-bold mb-2">
                    <span class="text-slate-800 bg-slate-100 px-3 py-1 rounded-lg">
                        <i class="fa-solid fa-pen-nib mr-1.5 text-systan-500"></i>書いて覚える
                    </span>
                    <div class="flex items-center gap-3">
                        <span class="text-slate-500"><span id="write-kind-label"></span>No. <strong id="write-word-id" class="text-slate-800 text-base">1</strong></span>
                        <span class="text-slate-700 bg-slate-100 px-3 py-1 rounded-lg">
                            <span id="write-progress-current">1</span> / <span id="write-progress-total">50</span>
                        </span>
                    </div>
                </div>
                <div class="w-full h-2 bg-slate-100 rounded-full overflow-hidden">
                    <div id="write-progress-bar" class="bg-systan-500 h-full transition-all duration-300" style="width: 2%"></div>
                </div>
            </div>

            <!-- 問題カード本体 -->
            <div class="bg-white rounded-3xl p-6 sm:p-8 border border-slate-200 shadow-md space-y-6">
                
                <!-- 青枠の日本語フレーズ -->
                <div>
                    <div class="flex items-center justify-between mb-2">
                        <span class="text-xs font-bold text-systan-600 flex items-center gap-1.5">
                            <span class="w-2 h-2 rounded-full bg-systan-500"></span>
                            完全一致で英文を入力してください
                        </span>
                        <span id="write-strict-note" class="text-[11px] font-semibold text-slate-400">※大文字・小文字・記号も厳密判定</span>
                    </div>
                    <div class="jp-phrase-box rounded-2xl p-6 sm:p-7 text-center">
                        <p id="write-jp-text" class="text-2xl sm:text-3xl font-extrabold text-slate-900 tracking-tight leading-snug">
                            彼女の助言に従う
                        </p>
                    </div>
                </div>

                <!-- 入力フォーム -->
                <div class="space-y-3">
                    <label for="write-input" class="block text-xs font-bold text-slate-500">
                        英語ミニマル・フレーズを入力（Enterで判定 / 次へ）：
                    </label>
                    <input type="text" id="write-input" autocomplete="off" autocorrect="off" autocapitalize="off" spellcheck="false"
                        placeholder="例: follow her advice"
                        class="w-full text-lg sm:text-xl font-bold text-slate-900 bg-slate-50 border-2 border-slate-300 rounded-2xl px-4 py-4 focus:outline-none focus:bg-white focus:border-systan-500 focus:ring-4 focus:ring-systan-500/10 transition">
                    
                    <button id="btn-write-submit" onclick="checkWriteAnswer()" class="w-full py-4 rounded-2xl bg-systan-500 hover:bg-systan-600 active:scale-[0.99] text-white font-extrabold text-base sm:text-lg shadow-md shadow-systan-500/20 transition">
                        判定する <span class="text-xs font-normal opacity-80 ml-1">(Enter)</span>
                    </button>
                </div>

                <!-- 判定結果フィードバックエリア -->
                <div id="write-feedback-area" class="hidden space-y-4 pt-4 border-t border-slate-100 fade-in">
                    
                    <!-- 正解バナー -->
                    <div id="write-result-correct" class="hidden bg-emerald-50 border-2 border-emerald-400 rounded-2xl p-4 sm:p-5 flex items-center gap-3.5">
                        <div class="w-10 h-10 rounded-full bg-emerald-500 text-white flex items-center justify-center shrink-0 text-lg">
                            <i class="fa-solid fa-check"></i>
                        </div>
                        <div class="flex-1">
                            <div class="text-base sm:text-lg font-extrabold text-emerald-800">正解！完全一致です</div>
                            <p id="write-correct-en-display" class="whitespace-pre-line text-sm sm:text-base font-bold text-emerald-700 mt-0.5"></p>
                        </div>
                        <button onclick="speakCurrentPhrase()" class="p-2.5 rounded-xl bg-white text-emerald-600 hover:bg-emerald-100 border border-emerald-200 transition" title="音声を聞く">
                            <i class="fa-solid fa-volume-high"></i>
                        </button>
                    </div>

                    <!-- 不正解バナー＆差分表示 -->
                    <div id="write-result-incorrect" class="hidden bg-rose-50 border-2 border-rose-300 rounded-2xl p-4 sm:p-5 space-y-3">
                        <div class="flex items-center justify-between">
                            <div class="flex items-center gap-2.5">
                                <div class="w-8 h-8 rounded-full bg-rose-500 text-white flex items-center justify-center shrink-0 text-sm">
                                    <i class="fa-solid fa-xmark"></i>
                                </div>
                                <span class="text-base sm:text-lg font-extrabold text-rose-800">不正解（完全一致しませんでした）</span>
                            </div>
                            <button onclick="speakCurrentPhrase()" class="px-3 py-1.5 rounded-lg bg-white text-rose-600 hover:bg-rose-100 border border-rose-200 text-xs font-bold transition">
                                <i class="fa-solid fa-volume-high mr-1"></i>音声
                            </button>
                        </div>

                        <div class="bg-white rounded-xl p-3.5 border border-rose-200/80 space-y-2.5 text-sm sm:text-base">
                            <div>
                                <div class="text-xs font-bold text-slate-400 mb-0.5">あなたの入力（赤背景が不一致箇所）：</div>
                                <div id="write-diff-user" class="whitespace-pre-wrap font-mono font-bold text-slate-800 break-all bg-slate-50 px-2.5 py-1.5 rounded-lg border border-slate-200"></div>
                            </div>
                            <div>
                                <div class="text-xs font-bold text-systan-600 mb-0.5">正解のフレーズ（<span id="write-headword-caption">見出し語: </span><span id="write-headword-label"></span>）：</div>
                                <div id="write-diff-expected" class="whitespace-pre-line font-mono font-extrabold text-slate-900 break-all bg-systan-50/60 px-2.5 py-1.5 rounded-lg border border-systan-200"></div>
                            </div>
                        </div>
                    </div>

                    <button id="btn-write-next" onclick="nextWriteQuestion()" class="w-full py-4 rounded-2xl bg-slate-800 hover:bg-slate-900 active:scale-[0.99] text-white font-extrabold text-base sm:text-lg shadow-md transition">
                        次の問題へ <span class="text-xs font-normal opacity-75 ml-1">(Enter)</span> <i class="fa-solid fa-arrow-right ml-1.5"></i>
                    </button>
                </div>

            </div>
        </section>

        <!-- ==========================================
             4. 結果画面
             ========================================== -->
        <section id="view-result" class="hidden max-w-2xl mx-auto space-y-6 fade-in">
            <div class="bg-white rounded-3xl p-6 sm:p-8 border border-slate-200 shadow-md text-center space-y-5">
                <div class="inline-flex items-center justify-center w-16 h-16 rounded-2xl bg-systan-50 text-systan-600 text-3xl mb-1">
                    <i class="fa-solid fa-award"></i>
                </div>
                <div>
                    <h2 class="text-2xl font-extrabold text-slate-900">学習セッション完了！</h2>
                    <p id="result-mode-subtitle" class="text-sm text-slate-500 mt-1">お疲れさまでした。今回の学習結果です。</p>
                </div>

                <!-- スコア表示 -->
                <div class="grid grid-cols-3 gap-3 max-w-md mx-auto">
                    <div class="bg-slate-50 rounded-2xl p-3.5 border border-slate-200/80">
                        <div class="text-xs font-bold text-slate-500">出題数</div>
                        <div class="text-2xl font-extrabold text-slate-800 mt-0.5"><span id="res-total">0</span><span class="text-xs ml-0.5">問</span></div>
                    </div>
                    <div class="bg-emerald-50 rounded-2xl p-3.5 border border-emerald-200/80">
                        <div class="text-xs font-bold text-emerald-700">正解数</div>
                        <div class="text-2xl font-extrabold text-emerald-600 mt-0.5"><span id="res-correct">0</span><span class="text-xs ml-0.5">問</span></div>
                    </div>
                    <div class="bg-systan-50 rounded-2xl p-3.5 border border-systan-200/80">
                        <div class="text-xs font-bold text-systan-700">正答率</div>
                        <div class="text-2xl font-extrabold text-systan-600 mt-0.5"><span id="res-rate">0</span><span class="text-xs ml-0.5">%</span></div>
                    </div>
                </div>

                <!-- アクションボタン -->
                <div class="flex flex-col sm:flex-row gap-3 pt-2">
                    <button id="btn-retry-missed" onclick="retryMissedQuestions()" class="flex-1 py-3.5 px-5 rounded-2xl bg-amber-500 hover:bg-amber-600 text-white font-extrabold text-sm sm:text-base shadow-md shadow-amber-500/20 transition">
                        <i class="fa-solid fa-rotate-right mr-1.5"></i>間違えた問題だけ復習する (<span id="res-missed-count">0</span>問)
                    </button>
                    <button onclick="navigateHome()" class="flex-1 py-3.5 px-5 rounded-2xl bg-slate-800 hover:bg-slate-900 text-white font-extrabold text-sm sm:text-base transition">
                        <i class="fa-solid fa-house mr-1.5"></i>設定画面に戻る
                    </button>
                </div>
            </div>

            <!-- 間違えた問題一覧 -->
            <div id="result-missed-section" class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
                <div class="p-4 sm:p-5 border-b border-slate-200 bg-rose-50/50 flex items-center justify-between">
                    <h3 class="text-base font-bold text-rose-800 flex items-center gap-2">
                        <i class="fa-solid fa-triangle-exclamation text-rose-500"></i>
                        今回間違えた・要復習となったフレーズ
                    </h3>
                </div>
                <div id="result-missed-list" class="divide-y divide-slate-100">
                    <!-- JSで動的に生成 -->
                </div>
            </div>
        </section>

    </main>

    <!-- ==========================================
         カスタムモーダル（メッセージボックス / 確認ダイアログ）
         ========================================== -->
    <div id="custom-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-sm w-full p-6 shadow-xl border border-slate-200 space-y-4 fade-in">
            <h3 id="modal-title" class="text-lg font-extrabold text-slate-900">確認</h3>
            <p id="modal-message" class="text-sm text-slate-600 leading-relaxed"></p>
            <div class="flex justify-end gap-2.5 pt-2">
                <button id="modal-cancel-btn" onclick="closeModal()" class="px-4 py-2 rounded-xl text-sm font-bold text-slate-600 hover:bg-slate-100 transition">
                    キャンセル
                </button>
                <button id="modal-confirm-btn" class="px-4 py-2 rounded-xl text-sm font-bold bg-systan-500 hover:bg-systan-600 text-white transition">
                    OK
                </button>
            </div>
        </div>
    </div>

    <!-- ==========================================
         JavaScript アプリケーションロジック
         ========================================== -->
    <script>
        (function() {
        /**
         * 1. データ定義（システム英単語 全2027語・ミニマルフレーズ完全収録）
         */
        const PHRASE_DATA = [
            { id: 1, word: "follow", jp: "彼女の助言に従う", en: "follow her advice", highlightWord: "follow" },
            { id: 2, word: "consider", jp: "真剣にその問題を考える", en: "consider the problem seriously", highlightWord: "consider" },
            { id: 3, word: "increase", jp: "20%増加する", en: "increase by 20%", highlightWord: "increase" },
            { id: 4, word: "expect", jp: "君がすぐ着くことを予期する", en: "expect you to arrive soon", highlightWord: "expect" },
            { id: 5, word: "decide", jp: "真実を語る決意をする", en: "decide to tell the truth", highlightWord: "decide" },
            { id: 6, word: "develop", jp: "特異な能力を発達させる", en: "develop a unique ability", highlightWord: "develop" },
            { id: 7, word: "provide", jp: "彼に情報を与える", en: "provide him with information", highlightWord: "provide" },
            { id: 8, word: "continue", jp: "急速に成長し続ける", en: "continue to grow fast", highlightWord: "continue" },
            { id: 9, word: "include", jp: "リストは彼の名前を含んでいる", en: "The list includes his name.", highlightWord: "includes" },
            { id: 10, word: "remain", jp: "黙ったままでいる", en: "remain silent", highlightWord: "remain" },
            { id: 11, word: "reach", jp: "山頂に達する", en: "reach the mountain top", highlightWord: "reach" },
            { id: 12, word: "allow", jp: "彼に外出を許可する", en: "allow him to go out", highlightWord: "allow" },
            { id: 13, word: "force", jp: "働くよう強制される", en: "be forced to work", highlightWord: "forced" },
            { id: 14, word: "offer", jp: "貧しい人に援助を申し出る", en: "offer help to the poor", highlightWord: "offer" },
            { id: 15, word: "realize", jp: "まちがいを悟る", en: "realize the error", highlightWord: "realize" },
            { id: 16, word: "suggest", jp: "新しいやり方を提案する", en: "suggest a new way", highlightWord: "suggest" },
            { id: 17, word: "require", jp: "もっと注意を必要とする", en: "require more attention", highlightWord: "require" },
            { id: 18, word: "worry", jp: "お金のことを心配する", en: "worry about money", highlightWord: "worry" },
            { id: 19, word: "wonder", jp: "彼はどこに行ったのかと思う", en: "wonder where he has gone", highlightWord: "wonder" },
            { id: 20, word: "cost", jp: "その車には5万ドルかかった", en: "The car cost me $50,000.", highlightWord: "cost" },
            { id: 21, word: "tend", jp: "腹を立てがちである", en: "tend to get angry", highlightWord: "tend" },
            { id: 22, word: "depend", jp: "すべては彼しだいだ", en: "Everything depends on him.", highlightWord: "depends" },
            { id: 23, word: "share", jp: "友人と部屋を共有する", en: "share a room with a friend", highlightWord: "share" },
            { id: 24, word: "demand", jp: "もっと自由を要求する", en: "demand more freedom", highlightWord: "demand" },
            { id: 25, word: "support", jp: "大統領を支持する", en: "support the president", highlightWord: "support" },
            { id: 26, word: "hire", jp: "多くの若者を雇う", en: "hire many young people", highlightWord: "hire" },
            { id: 27, word: "regard", jp: "彼を友達とみなす", en: "regard him as a friend", highlightWord: "regard" },
            { id: 28, word: "base", jp: "この話は事実に基づいている", en: "This story is based on fact.", highlightWord: "based" },
            { id: 29, word: "improve", jp: "生活状態を向上させる", en: "improve living conditions", highlightWord: "improve" },
            { id: 30, word: "recognize", jp: "重要性を認める", en: "recognize the importance", highlightWord: "recognize" },
            { id: 31, word: "notice", jp: "色彩の変化に気づく", en: "notice the color change", highlightWord: "notice" },
            { id: 32, word: "suppose", jp: "シートベルトを締めることになっている", en: "You are supposed to wear a seat belt.", highlightWord: "supposed" },
            { id: 33, word: "raise", jp: "両手を上げる", en: "raise both hands", highlightWord: "raise" },
            { id: 34, word: "prefer", jp: "コーヒーよりお茶を好む", en: "prefer tea to coffee", highlightWord: "prefer" },
            { id: 35, word: "cheer", jp: "患者たちを元気づける", en: "cheer up the patients", highlightWord: "cheer" },
            { id: 36, word: "suffer", jp: "ひどい損害を受ける", en: "suffer heavy damage", highlightWord: "suffer" },
            { id: 37, word: "describe", jp: "なくしたバッグの特徴を言う", en: "describe the lost bag", highlightWord: "describe" },
            { id: 38, word: "prevent", jp: "彼が眠るのをさまたげる", en: "prevent him from sleeping", highlightWord: "prevent" },
            { id: 39, word: "reduce", jp: "エネルギー費を減らす", en: "reduce energy costs", highlightWord: "reduce" },
            { id: 40, word: "mistake", jp: "塩を砂糖とまちがえる", en: "mistake salt for sugar", highlightWord: "mistake" },
            { id: 41, word: "prepare", jp: "客のために部屋を準備する", en: "prepare a room for a guest", highlightWord: "prepare" },
            { id: 42, word: "encourage", jp: "子供に読書をすすめる", en: "encourage children to read", highlightWord: "encourage" },
            { id: 43, word: "prove", jp: "本当だとわかる", en: "prove to be true", highlightWord: "prove" },
            { id: 44, word: "treat", jp: "子供みたいに彼をあつかう", en: "treat him like a child", highlightWord: "treat" },
            { id: 45, word: "establish", jp: "会社を設立する", en: "establish a company", highlightWord: "establish" },
            { id: 46, word: "relate", jp: "ストレスと関係のある病気", en: "stress-related illness", highlightWord: "related" },
            { id: 47, word: "compare", jp: "日本と中国を比較する", en: "compare Japan with China", highlightWord: "compare" },
            { id: 48, word: "spread", jp: "テーブルクロスを広げる", en: "spread the tablecloth", highlightWord: "spread" },
            { id: 49, word: "refer", jp: "この語は何を指示するか", en: "What does this word refer to?", highlightWord: "refer" },
            { id: 50, word: "supply", jp: "その都市に水を供給する", en: "supply the city with water", highlightWord: "supply" },
            { id: 51, word: "gain", jp: "有益な知識を得る", en: "gain useful knowledge", highlightWord: "gain" },
            { id: 52, word: "destroy", jp: "森林を破壊する", en: "destroy forests", highlightWord: "destroy" },
            { id: 53, word: "apply", jp: "全ての場合に規則を当てはめる", en: "apply the rule to every case", highlightWord: "apply" },
            { id: 54, word: "seek", jp: "警察に助けを求める", en: "seek help from the police", highlightWord: "seek" },
            { id: 55, word: "search", jp: "盗難車を捜す", en: "search for the stolen car", highlightWord: "search" },
            { id: 56, word: "claim", jp: "彼はUFOを見たと主張する", en: "He claims that he saw a UFO.", highlightWord: "claims" },
            { id: 57, word: "draw", jp: "地図を描く", en: "draw a map", highlightWord: "draw" },
            { id: 58, word: "refuse", jp: "希望を捨てるのを拒む", en: "refuse to give up hope", highlightWord: "refuse" },
            { id: 59, word: "respond", jp: "質問に答える", en: "respond to questions", highlightWord: "respond" },
            { id: 60, word: "mention", jp: "二度とそのことを口にするな", en: "Never mention it again.", highlightWord: "mention" },
            { id: 61, word: "judge", jp: "人を外見で判断する", en: "judge a person by his looks", highlightWord: "judge" },
            { id: 62, word: "approach", jp: "飛行機はシカゴに接近している", en: "The plane is approaching Chicago.", highlightWord: "approaching" },
            { id: 63, word: "admit", jp: "自分がまちがっていたと認める", en: "I admit that I was wrong.", highlightWord: "admit" },
            { id: 64, word: "reflect", jp: "時代の気分を反映する", en: "reflect the mood of the times", highlightWord: "reflect" },
            { id: 65, word: "perform", jp: "仕事を遂行する", en: "perform the job", highlightWord: "perform" },
            { id: 66, word: "bore", jp: "すごく退屈な映画", en: "a very boring movie", highlightWord: "boring" },
            { id: 67, word: "survive", jp: "ジャングルで生き残る", en: "survive in the jungle", highlightWord: "survive" },
            { id: 68, word: "represent", jp: "言葉は考えを表す", en: "Words represent ideas.", highlightWord: "represent" },
            { id: 69, word: "argue", jp: "彼は正しいと主張する", en: "argue that he is right", highlightWord: "argue" },
            { id: 70, word: "grant", jp: "自由を当然と考える", en: "take freedom for granted", highlightWord: "granted" },
            { id: 71, word: "indicate", jp: "データは彼が正しいことを示す", en: "The data indicate that he is right.", highlightWord: "indicate" },
            { id: 72, word: "belong", jp: "その本はハワードのものだ", en: "The book belongs to Howard.", highlightWord: "belongs" },
            { id: 73, word: "acquire", jp: "言語を習得する", en: "acquire a language", highlightWord: "acquire" },
            { id: 74, word: "reply", jp: "彼の手紙に返事をする", en: "reply to his letter", highlightWord: "reply" },
            { id: 75, word: "feed", jp: "大勢の家族を養う", en: "feed a large family", highlightWord: "feed" },
            { id: 76, word: "escape", jp: "現実から逃避する", en: "escape from reality", highlightWord: "escape" },
            { id: 77, word: "replace", jp: "古い制度に取って代わる", en: "replace the old system", highlightWord: "replace" },
            { id: 78, word: "reveal", jp: "驚くべき事実を明らかにする", en: "reveal a surprising fact", highlightWord: "reveal" },
            { id: 79, word: "surround", jp: "日本は海に囲まれている", en: "Japan is surrounded by the sea.", highlightWord: "surrounded" },
            { id: 80, word: "suit", jp: "その仕事は君に合っている", en: "The job suits you.", highlightWord: "suits" },
            { id: 81, word: "estimate", jp: "日本の推定人口", en: "the estimated population of Japan", highlightWord: "estimated" },
            { id: 82, word: "aim", jp: "アジア市場をねらう", en: "aim at the Asian market", highlightWord: "aim" },
            { id: 83, word: "earn", jp: "家族のためにお金をかせぐ", en: "earn money for the family", highlightWord: "earn" },
            { id: 84, word: "decline", jp: "記憶力が低下し始めた", en: "My memory began to decline.", highlightWord: "decline" },
            { id: 85, word: "afford", jp: "フォードの車を買う余裕がない", en: "can't afford to buy a Ford", highlightWord: "afford" },
            { id: 86, word: "confuse", jp: "彼女の怒りに当惑する", en: "be confused by her anger", highlightWord: "confused" },
            { id: 87, word: "graduate", jp: "高校を卒業する", en: "graduate from high school", highlightWord: "graduate" },
            { id: 88, word: "vary", jp: "国によって変わる", en: "vary from country to country", highlightWord: "vary" },
            { id: 89, word: "remove", jp: "カバーを取り除く", en: "remove the cover", highlightWord: "remove" },
            { id: 90, word: "insist", jp: "フランスに行くと言い張る", en: "insist on going to France", highlightWord: "insist" },
            { id: 91, word: "examine", jp: "あらゆる記録を調べる", en: "examine every record", highlightWord: "examine" },
            { id: 92, word: "remind", jp: "彼に約束を思い出させる", en: "remind him of the promise", highlightWord: "remind" },
            { id: 93, word: "contribute", jp: "世界平和に貢献する", en: "contribute to world peace", highlightWord: "contribute" },
            { id: 94, word: "warn", jp: "彼に危険を警告する", en: "warn him of the danger", highlightWord: "warn" },
            { id: 95, word: "connect", jp: "コンピュータをインターネットにつなぐ", en: "connect the computer to the Internet", highlightWord: "connect" },
            { id: 96, word: "match", jp: "力で彼に匹敵する", en: "match him in power", highlightWord: "match" },
            { id: 97, word: "focus", jp: "その問題に焦点を合わせる", en: "focus on the problem", highlightWord: "focus" },
            { id: 98, word: "reject", jp: "提案を拒否する", en: "reject the proposal", highlightWord: "reject" },
            { id: 99, word: "convince", jp: "それは本当だと彼に確信させる", en: "convince him that it is true", highlightWord: "convince" },
            { id: 100, word: "associate", jp: "健康は幸福と関連している", en: "Health is associated with happiness.", highlightWord: "associated" },
            { id: 101, word: "rush", jp: "病院へ急いで行く", en: "rush into the hospital", highlightWord: "rush" },
            { id: 102, word: "stress", jp: "情報の必要性を強調する", en: "stress the need for information", highlightWord: "stress" },
            { id: 103, word: "attract", jp: "彼の注意を引きつける", en: "attract his attention", highlightWord: "attract" },
            { id: 104, word: "rely", jp: "彼らの力に頼る", en: "rely on their power", highlightWord: "rely" },
            { id: 105, word: "regret", jp: "家を出たのを後悔する", en: "regret leaving home", highlightWord: "regret" },
            { id: 106, word: "adopt", jp: "新しいシステムを採用する", en: "adopt a new system", highlightWord: "adopt" },
            { id: 107, word: "shake", jp: "ビンをよく振る", en: "shake the bottle well", highlightWord: "shake" },
            { id: 108, word: "hurt", jp: "彼女の気持ちを傷つける", en: "hurt her feelings", highlightWord: "hurt" },
            { id: 109, word: "operate", jp: "マウスでコンピュータを操作する", en: "operate a computer with a mouse", highlightWord: "operate" },
            { id: 110, word: "extend", jp: "運動は寿命を延ばす", en: "Exercise extends life.", highlightWord: "extends" },
            { id: 111, word: "blame", jp: "失敗を他人のせいにする", en: "blame others for the failure", highlightWord: "blame" },
            { id: 112, word: "consist", jp: "その本は6課で構成されている", en: "The book consists of six lessons.", highlightWord: "consists" },
            { id: 113, word: "persuade", jp: "彼らを説得して帰らせる", en: "persuade them to go back", highlightWord: "persuade" },
            { id: 114, word: "admire", jp: "彼女の仕事に感嘆する", en: "admire her work", highlightWord: "admire" },
            { id: 115, word: "disappoint", jp: "試験の結果に失望する", en: "be disappointed with the test results", highlightWord: "disappointed" },
            { id: 116, word: "expand", jp: "海外へ事業を拡大する", en: "expand business overseas", highlightWord: "expand" },
            { id: 117, word: "preserve", jp: "森林を保護する", en: "preserve forests", highlightWord: "preserve" },
            { id: 118, word: "struggle", jp: "自由になろうともがく", en: "struggle to get free", highlightWord: "struggle" },
            { id: 119, word: "arrange", jp: "会議の手はずを整える", en: "arrange the meeting", highlightWord: "arrange" },
            { id: 120, word: "disturb", jp: "彼の睡眠をさまたげる", en: "disturb his sleep", highlightWord: "disturb" },
            { id: 121, word: "employ", jp: "外国人労働者を雇う", en: "employ foreign workers", highlightWord: "employ" },
            { id: 122, word: "engage", jp: "ボランティア活動に従事する", en: "engage in volunteer activities", highlightWord: "engage" },
            { id: 123, word: "abandon", jp: "捨てられたペット", en: "an abandoned pet", highlightWord: "abandoned" },
            { id: 124, word: "display", jp: "価格を示す", en: "display prices", highlightWord: "display" },
            { id: 125, word: "encounter", jp: "数々の困難に出会う", en: "encounter many difficulties", highlightWord: "encounter" },
            { id: 126, word: "amuse", jp: "冗談で学生を笑わせる", en: "amuse students with jokes", highlightWord: "amuse" },
            { id: 127, word: "bother", jp: "おじゃましてすみませんが…", en: "Sorry to bother you, but ...", highlightWord: "bother" },
            { id: 128, word: "concentrate", jp: "彼の話に集中する", en: "concentrate on what he is saying", highlightWord: "concentrate" },
            { id: 129, word: "adapt", jp: "新しい文化に適応する", en: "adapt to a new culture", highlightWord: "adapt" },
            { id: 130, word: "puzzle", jp: "その問題に頭を悩ませる", en: "be puzzled by the problem", highlightWord: "puzzled" },
            { id: 131, word: "appeal", jp: "彼の感情に訴えかける", en: "appeal to his feelings", highlightWord: "appeal" },
            { id: 132, word: "combine", jp: "歌と踊りを組み合わせる", en: "combine song and dance", highlightWord: "combine" },
            { id: 133, word: "delay", jp: "彼の到着を遅らせる", en: "delay his arrival", highlightWord: "delay" },
            { id: 134, word: "repair", jp: "車を修理する", en: "repair the car", highlightWord: "repair" },
            { id: 135, word: "fascinate", jp: "夢中にさせる物語", en: "a fascinating story", highlightWord: "fascinating" },
            { id: 136, word: "pardon", jp: "ごめんなさい", en: "Pardon me.", highlightWord: "Pardon" },
            { id: 137, word: "import", jp: "海外から食料を輸入する", en: "import food from abroad", highlightWord: "import" },
            { id: 138, word: "remark", jp: "彼は親切だと述べる", en: "remark that he is kind", highlightWord: "remark" },
            { id: 139, word: "reserve", jp: "ホテルの部屋を予約する", en: "reserve a room at a hotel", highlightWord: "reserve" },
            { id: 140, word: "amaze", jp: "驚異的な速さで", en: "at an amazing speed", highlightWord: "amazing" },
            { id: 141, word: "frighten", jp: "ぞっとするような経験", en: "frightening experiences", highlightWord: "frightening" },
            { id: 142, word: "release", jp: "仕事から彼を解放する", en: "release him from work", highlightWord: "release" },
            { id: 143, word: "rent", jp: "アパートを借りる", en: "rent an apartment", highlightWord: "rent" },
            { id: 144, word: "recover", jp: "病気から回復する", en: "recover from illness", highlightWord: "recover" },
            { id: 145, word: "suspect", jp: "私は彼がスパイではないかと思う", en: "I suspect that he is a spy.", highlightWord: "suspect" },
            { id: 146, word: "deliver", jp: "友人に伝言を渡す", en: "deliver a message to a friend", highlightWord: "deliver" },
            { id: 147, word: "identify", jp: "目で人の本人確認をする", en: "identify people by their eyes", highlightWord: "identify" },
            { id: 148, word: "locate", jp: "オフィスはその地域にある", en: "The office is located in the area.", highlightWord: "located" },
            { id: 149, word: "manufacture", jp: "車を製造する会社", en: "a car manufacturing company", highlightWord: "manufacturing" },
            { id: 150, word: "occupy", jp: "高い地位を占める", en: "occupy a high position", highlightWord: "occupy" },
            { id: 151, word: "own", jp: "家を所有している", en: "own a house", highlightWord: "own" },
            { id: 152, word: "expose", jp: "危険にさらされる", en: "be exposed to danger", highlightWord: "exposed" },
            { id: 153, word: "translate", jp: "小説を英語に翻訳する", en: "translate a novel into English", highlightWord: "translate" },
            { id: 154, word: "cure", jp: "彼の病気を治す", en: "cure him of his illness", highlightWord: "cure" },
            { id: 155, word: "perceive", jp: "危険に気づく", en: "perceive danger", highlightWord: "perceive" },
            { id: 156, word: "adjust", jp: "新しい学校に慣れる", en: "adjust to a new school", highlightWord: "adjust" },
            { id: 157, word: "alarm", jp: "その音にぎょっとする", en: "be alarmed by the noise", highlightWord: "alarmed" },
            { id: 158, word: "assist", jp: "彼の仕事を手伝う", en: "assist him in his work", highlightWord: "assist" },
            { id: 159, word: "freeze", jp: "凍った小川", en: "a frozen stream", highlightWord: "frozen" },
            { id: 160, word: "spoil", jp: "パーティを台無しにする", en: "spoil the party", highlightWord: "spoil" },
            { id: 161, word: "shift", jp: "ギアを変える", en: "shift gears", highlightWord: "shift" },
            { id: 162, word: "embarrass", jp: "そのまちがいが恥ずかしい", en: "be embarrassed by the mistake", highlightWord: "embarrassed" },
            { id: 163, word: "approve", jp: "2人の結婚を承認する", en: "approve of their marriage", highlightWord: "approve" },
            { id: 164, word: "weigh", jp: "65キロの重さがある", en: "weigh 65 kilograms", highlightWord: "weigh" },
            { id: 165, word: "stretch", jp: "足を広げる", en: "stretch my legs", highlightWord: "stretch" },
            { id: 166, word: "participate", jp: "会議に参加する", en: "participate in the meeting", highlightWord: "participate" },
            { id: 167, word: "exhibit", jp: "ピカソの作品を展示する", en: "exhibit Picasso's works", highlightWord: "exhibit" },
            { id: 168, word: "owe", jp: "私の成功はあなたのおかげだ", en: "I owe my success to you.", highlightWord: "owe" },
            { id: 169, word: "celebrate", jp: "彼の誕生日を祝う", en: "celebrate his birthday", highlightWord: "celebrate" },
            { id: 170, word: "decorate", jp: "電球で飾られた木々", en: "trees decorated with lights", highlightWord: "decorated" },
            { id: 171, word: "forgive", jp: "彼の遅刻を許す", en: "forgive him for being late", highlightWord: "forgive" },
            { id: 172, word: "seat", jp: "ベンチで座っている", en: "be seated on the bench", highlightWord: "seated" },
            { id: 173, word: "injure", jp: "その事故で負傷する", en: "be injured in the accident", highlightWord: "injured" },
            { id: 174, word: "sew", jp: "ウエディングドレスを縫う", en: "sew a wedding dress", highlightWord: "sew" },
            { id: 175, word: "result", jp: "テストの結果", en: "the result of the test", highlightWord: "result" },
            { id: 176, word: "feature", jp: "人類の言語の特徴", en: "features of human language", highlightWord: "features" },
            { id: 177, word: "society", jp: "現代社会の問題", en: "the problems of modern society", highlightWord: "society" },
            { id: 178, word: "wheel", jp: "水車", en: "a water wheel", highlightWord: "wheel" },
            { id: 179, word: "value", jp: "教育に高い価値をおく", en: "put a high value on education", highlightWord: "value" },
            { id: 180, word: "effect", jp: "二酸化炭素の温室効果", en: "the greenhouse effect of CO2", highlightWord: "effect" },
            { id: 181, word: "individual", jp: "社会の中の個人", en: "individuals in society", highlightWord: "individuals" },
            { id: 182, word: "influence", jp: "子供に悪い影響を与える", en: "have a bad influence on children", highlightWord: "influence" },
            { id: 183, word: "fee", jp: "サービス料を請求する", en: "charge a fee for the service", highlightWord: "fee" },
            { id: 184, word: "rate", jp: "年40%の割合で", en: "at the rate of 40% a year", highlightWord: "rate" },
            { id: 185, word: "sign", jp: "春のきざし", en: "a sign of spring", highlightWord: "sign" },
            { id: 186, word: "service", jp: "水道とガスの事業", en: "water and gas service", highlightWord: "service" },
            { id: 187, word: "advance", jp: "科学技術の進歩", en: "advances in technology", highlightWord: "advances" },
            { id: 188, word: "laughter", jp: "笑いは最高の良薬だ", en: "Laughter is the best medicine.", highlightWord: "Laughter" },
            { id: 189, word: "material", jp: "新しい物質を作る", en: "produce new materials", highlightWord: "materials" },
            { id: 190, word: "industry", jp: "重工業の中心地", en: "a center of heavy industry", highlightWord: "industry" },
            { id: 191, word: "attempt", jp: "記録を破ろうとする試み", en: "an attempt to break the record", highlightWord: "attempt" },
            { id: 192, word: "trade", jp: "アメリカとフランスの貿易", en: "US trade with France", highlightWord: "trade" },
            { id: 193, word: "progress", jp: "君の英語は進歩した", en: "You've made progress in English.", highlightWord: "progress" },
            { id: 194, word: "excuse", jp: "早く帰るための言い訳をする", en: "make an excuse to leave early", highlightWord: "excuse" },
            { id: 195, word: "custom", jp: "チップを払う習慣", en: "the custom of tipping", highlightWord: "custom" },
            { id: 196, word: "passage", jp: "次の一節を読みなさい", en: "Read the following passage.", highlightWord: "passage" },
            { id: 197, word: "economy", jp: "市場経済", en: "the market economy", highlightWord: "economy" },
            { id: 198, word: "track", jp: "ライオンの足跡", en: "the tracks of a lion", highlightWord: "tracks" },
            { id: 199, word: "transportation", jp: "公共交通機関を使う", en: "use public transportation", highlightWord: "transportation" },
            { id: 200, word: "official", jp: "政府の役人", en: "a government official", highlightWord: "official" },
            { id: 201, word: "sight", jp: "一目ぼれ", en: "love at first sight", highlightWord: "sight" },
            { id: 202, word: "taste", jp: "レモンの味", en: "a taste of lemon", highlightWord: "taste" },
            { id: 203, word: "range", jp: "広範囲の情報", en: "a wide range of information", highlightWord: "range" },
            { id: 204, word: "appointment", jp: "医者に予約する", en: "make an appointment with the doctor", highlightWord: "appointment" },
            { id: 205, word: "patient", jp: "医者と患者", en: "a doctor and a patient", highlightWord: "patient" },
            { id: 206, word: "project", jp: "事業計画", en: "a business project", highlightWord: "project" },
            { id: 207, word: "favor", jp: "頼みをきいてもらえませんか", en: "Would you do me a favor?", highlightWord: "favor" },
            { id: 208, word: "appearance", jp: "外見が違う", en: "differ in appearance", highlightWord: "appearance" },
            { id: 209, word: "risk", jp: "お金を失う危険を冒す", en: "run the risk of losing money", highlightWord: "risk" },
            { id: 210, word: "benefit", jp: "仕事のコストと利益", en: "costs and benefits of the business", highlightWord: "benefits" },
            { id: 211, word: "resident", jp: "ニューヨークの住民", en: "residents of New York", highlightWord: "residents" },
            { id: 212, word: "relative", jp: "彼らの親戚と友達", en: "their relatives and friends", highlightWord: "relatives" },
            { id: 213, word: "region", jp: "山岳地方", en: "a mountain region", highlightWord: "region" },
            { id: 214, word: "characteristic", jp: "ユニークな特徴", en: "unique characteristics", highlightWord: "characteristics" },
            { id: 215, word: "pain", jp: "鋭い痛みを感じる", en: "feel a sharp pain", highlightWord: "pain" },
            { id: 216, word: "twin", jp: "一組の一卵性双生児", en: "a pair of identical twins", highlightWord: "twins" },
            { id: 217, word: "occasion", jp: "特別な場合に", en: "on special occasions", highlightWord: "occasions" },
            { id: 218, word: "principle", jp: "自由貿易の原則", en: "the principle of free trade", highlightWord: "principle" },
            { id: 219, word: "department", jp: "歴史学科", en: "the history department", highlightWord: "department" },
            { id: 220, word: "duty", jp: "君を助けるのが私の義務だ", en: "It is my duty to help you.", highlightWord: "duty" },
            { id: 221, word: "scene", jp: "事故の現場", en: "the scene of the accident", highlightWord: "scene" },
            { id: 222, word: "jam", jp: "交通渋滞を避ける", en: "avoid traffic jams", highlightWord: "jams" },
            { id: 223, word: "spirit", jp: "フェアプレーの精神", en: "the spirit of fair play", highlightWord: "spirit" },
            { id: 224, word: "medium", jp: "コミュニケーションの手段", en: "the medium of communication", highlightWord: "medium" },
            { id: 225, word: "mass", jp: "大量生産", en: "mass production", highlightWord: "mass" },
            { id: 226, word: "audience", jp: "大勢の観客を集める", en: "gather a large audience", highlightWord: "audience" },
            { id: 227, word: "element", jp: "最も重要な要素", en: "the most important element", highlightWord: "element" },
            { id: 228, word: "climate", jp: "地球規模の気候変動", en: "global climate change", highlightWord: "climate" },
            { id: 229, word: "revolution", jp: "フランス革命", en: "the French Revolution", highlightWord: "Revolution" },
            { id: 230, word: "quarter", jp: "今世紀の最初の4分の1", en: "the first quarter of this century", highlightWord: "quarter" },
            { id: 231, word: "furniture", jp: "家具の少ない部屋", en: "a room with little furniture", highlightWord: "furniture" },
            { id: 232, word: "brain", jp: "人間の脳", en: "the human brain", highlightWord: "brain" },
            { id: 233, word: "atmosphere", jp: "地球の大気中の二酸化炭素", en: "CO2 in the earth's atmosphere", highlightWord: "atmosphere" },
            { id: 234, word: "property", jp: "私有財産", en: "private property", highlightWord: "property" },
            { id: 235, word: "reward", jp: "努力の報酬", en: "a reward for hard work", highlightWord: "reward" },
            { id: 236, word: "security", jp: "国家の安全保障", en: "national security", highlightWord: "security" },
            { id: 237, word: "delight", jp: "喜びの声をあげる", en: "give a cry of delight", highlightWord: "delight" },
            { id: 238, word: "desert", jp: "砂漠の人影のない道", en: "a deserted road in the desert", highlightWord: "desert" },
            { id: 239, word: "background", jp: "経歴の違う人々", en: "people from different backgrounds", highlightWord: "backgrounds" },
            { id: 240, word: "trend", jp: "少子化の傾向", en: "a trend toward fewer children", highlightWord: "trend" },
            { id: 241, word: "vote", jp: "20%の票を得る", en: "get 20% of the vote", highlightWord: "vote" },
            { id: 242, word: "impact", jp: "環境に対する悪い影響", en: "a negative impact on the environment", highlightWord: "impact" },
            { id: 243, word: "institution", jp: "教育機関", en: "educational institutions", highlightWord: "institutions" },
            { id: 244, word: "interaction", jp: "他人との社会的交流", en: "social interaction with others", highlightWord: "interaction" },
            { id: 245, word: "alternative", jp: "石油の代わりになるもの", en: "an alternative to oil", highlightWord: "alternative" },
            { id: 246, word: "harm", jp: "子供に害を与えない", en: "do no harm to children", highlightWord: "harm" },
            { id: 247, word: "agency", jp: "旅行代理店", en: "a travel agency", highlightWord: "agency" },
            { id: 248, word: "capacity", jp: "人間のすばらしい学習能力", en: "people's great capacity to learn", highlightWord: "capacity" },
            { id: 249, word: "minister", jp: "イタリアの大臣", en: "the Italian minister", highlightWord: "minister" },
            { id: 250, word: "volunteer", jp: "病院で働くボランティア", en: "a hospital volunteer", highlightWord: "volunteer" },
            { id: 251, word: "access", jp: "インターネットを利用できる", en: "have access to the Internet", highlightWord: "access" },
            { id: 252, word: "quantity", jp: "ぼう大な量のデータ", en: "large quantities of data", highlightWord: "quantities" },
            { id: 253, word: "branch", jp: "科学の一分野", en: "a branch of science", highlightWord: "branch" },
            { id: 254, word: "common", jp: "共通の言語", en: "a common language", highlightWord: "common" },
            { id: 255, word: "rough", jp: "大ざっぱなスケッチ", en: "a rough sketch", highlightWord: "rough" },
            { id: 256, word: "likely", jp: "彼が勝つ可能性が高い", en: "He is likely to win.", highlightWord: "likely" },
            { id: 257, word: "serious", jp: "深刻な社会問題", en: "serious social problems", highlightWord: "serious" },
            { id: 258, word: "particular", jp: "特有の性質", en: "a particular character", highlightWord: "particular" },
            { id: 259, word: "available", jp: "みんなが利用できる情報", en: "information available to everyone", highlightWord: "available" },
            { id: 260, word: "bilingual", jp: "二言語使用の子どもたち", en: "bilingual children", highlightWord: "bilingual" },
            { id: 261, word: "ready", jp: "出発の用意ができている", en: "I am ready to start.", highlightWord: "ready" },
            { id: 262, word: "correct", jp: "正しい答え", en: "the correct answer", highlightWord: "correct" },
            { id: 263, word: "familiar", jp: "日本の文化にくわしい", en: "be familiar with Japanese culture", highlightWord: "familiar" },
            { id: 264, word: "physical", jp: "肉体美", en: "physical beauty", highlightWord: "physical" },
            { id: 265, word: "worth", jp: "その本は読む価値がある", en: "The book is worth reading.", highlightWord: "worth" },
            { id: 266, word: "involved", jp: "事故に巻き込まれている", en: "be involved in the accident", highlightWord: "involved" },
            { id: 267, word: "fantastic", jp: "私はすばらしい時をすごした", en: "I had a fantastic time.", highlightWord: "fantastic" },
            { id: 268, word: "private", jp: "彼女の私生活", en: "her private life", highlightWord: "private" },
            { id: 269, word: "obvious", jp: "明白なまちがい", en: "an obvious mistake", highlightWord: "obvious" },
            { id: 270, word: "native", jp: "母語", en: "a native language", highlightWord: "native" },
            { id: 271, word: "complex", jp: "複雑なシステム", en: "a complex system", highlightWord: "complex" },
            { id: 272, word: "willing", jp: "おいしいものにお金を払ってもかまわない", en: "I'm willing to pay for good food.", highlightWord: "willing" },
            { id: 273, word: "current", jp: "今日の国際状況", en: "the current international situation", highlightWord: "current" },
            { id: 274, word: "male", jp: "男性の労働者", en: "male workers", highlightWord: "male" },
            { id: 275, word: "proper", jp: "言葉の適切な使い方", en: "the proper use of words", highlightWord: "proper" },
            { id: 276, word: "capable", jp: "彼はその仕事をする能力がある", en: "He is capable of doing the job.", highlightWord: "capable" },
            { id: 277, word: "independent", jp: "彼は親から独立している", en: "He is independent of his parents.", highlightWord: "independent" },
            { id: 278, word: "positive", jp: "積極的な考え方", en: "positive thinking", highlightWord: "positive" },
            { id: 279, word: "pleasant", jp: "楽しい経験", en: "a pleasant experience", highlightWord: "pleasant" },
            { id: 280, word: "significant", jp: "重要な違い", en: "a significant difference", highlightWord: "significant" },
            { id: 281, word: "former", jp: "前大統領", en: "the former president", highlightWord: "former" },
            { id: 282, word: "chemical", jp: "化学反応", en: "a chemical reaction", highlightWord: "chemical" },
            { id: 283, word: "upset", jp: "事故で動揺している", en: "be upset by the accident", highlightWord: "upset" },
            { id: 284, word: "previous", jp: "前の年から", en: "from the previous year", highlightWord: "previous" },
            { id: 285, word: "calm", jp: "冷静でいる", en: "keep calm", highlightWord: "calm" },
            { id: 286, word: "specific", jp: "特定の個人", en: "a specific individual", highlightWord: "specific" },
            { id: 287, word: "conscious", jp: "健康を意識するアメリカ人", en: "health-conscious Americans", highlightWord: "conscious" },
            { id: 288, word: "superior", jp: "他の人よりすぐれている", en: "be superior to others", highlightWord: "superior" },
            { id: 289, word: "efficient", jp: "効率のよいエネルギーの使い方", en: "an efficient use of energy", highlightWord: "efficient" },
            { id: 290, word: "fundamental", jp: "基本的人権", en: "fundamental human rights", highlightWord: "fundamental" },
            { id: 291, word: "narrow", jp: "狭い通り", en: "a narrow street", highlightWord: "narrow" },
            { id: 292, word: "reasonable", jp: "理にかなった説明", en: "a reasonable explanation", highlightWord: "reasonable" },
            { id: 293, word: "nervous", jp: "将来のことで不安になる", en: "feel nervous about the future", highlightWord: "nervous" },
            { id: 294, word: "alike", jp: "その兄弟は似ている", en: "The brothers look alike.", highlightWord: "alike" },
            { id: 295, word: "domestic", jp: "家庭内暴力", en: "domestic violence", highlightWord: "domestic" },
            { id: 296, word: "negative", jp: "否定的な答え", en: "a negative answer", highlightWord: "negative" },
            { id: 297, word: "moral", jp: "道徳的な判断をする", en: "make a moral judgment", highlightWord: "moral" },
            { id: 298, word: "eager", jp: "アメリカ留学を熱望する", en: "be eager to study in the US", highlightWord: "eager" },
            { id: 299, word: "remarkable", jp: "脳のすばらしい能力", en: "the brain's remarkable ability", highlightWord: "remarkable" },
            { id: 300, word: "evil", jp: "悪い霊を追い払う", en: "drive away evil spirits", highlightWord: "evil" },
            { id: 301, word: "awake", jp: "夜通し目が覚めている", en: "stay awake all night", highlightWord: "awake" },
            { id: 302, word: "aged", jp: "彼の年老いた父母", en: "his aged parents", highlightWord: "aged" },
            { id: 303, word: "anxious", jp: "君の健康が心配だ", en: "I am anxious about your health.", highlightWord: "anxious" },
            { id: 304, word: "tough", jp: "たくましいボクサー", en: "a tough boxer", highlightWord: "tough" },
            { id: 305, word: "nuclear", jp: "原子力エネルギー", en: "nuclear energy", highlightWord: "nuclear" },
            { id: 306, word: "legal", jp: "イギリスの法律の制度", en: "the British legal system", highlightWord: "legal" },
            { id: 307, word: "curious", jp: "何にでも好奇心を持つ", en: "be curious about everything", highlightWord: "curious" },
            { id: 308, word: "civil", jp: "市民権", en: "civil rights", highlightWord: "civil" },
            { id: 309, word: "recent", jp: "最近の研究によると", en: "according to a recent study", highlightWord: "recent" },
            { id: 310, word: "senior", jp: "クラブの先輩の部員", en: "a senior member of the club", highlightWord: "senior" },
            { id: 311, word: "afterward", jp: "その後すぐ彼は去った", en: "Soon afterward, he left.", highlightWord: "afterward" },
            { id: 312, word: "nearly", jp: "30年近く前に", en: "nearly 30 years ago", highlightWord: "nearly" },
            { id: 313, word: "therefore", jp: "その車は小さい。それゆえ安い", en: "The car is small and therefore cheap.", highlightWord: "therefore" },
            { id: 314, word: "exactly", jp: "ぴったり同時に", en: "at exactly the same time", highlightWord: "exactly" },
            { id: 315, word: "possibly", jp: "ひょっとすると彼は来るかもしれない", en: "He will possibly come.", highlightWord: "possibly" },
            { id: 316, word: "contrary", jp: "予想に反して", en: "contrary to expectations", highlightWord: "contrary" },
            { id: 317, word: "occasionally", jp: "私はたまに劇場に行く", en: "I occasionally go to the theater.", highlightWord: "occasionally" },
            { id: 318, word: "somehow", jp: "なぜか寂しい", en: "Somehow I feel lonely.", highlightWord: "somehow" },
            { id: 319, word: "seldom", jp: "彼に会うことはめったにない", en: "I seldom see him.", highlightWord: "seldom" },
            { id: 320, word: "thus", jp: "この方が小さく、したがって安い", en: "This is smaller and thus cheaper.", highlightWord: "thus" },
            { id: 321, word: "throughout", jp: "世界中の人々", en: "people throughout the world", highlightWord: "throughout" },
            { id: 322, word: "unlike", jp: "妻と違って私は早起きだ", en: "Unlike my wife, I get up early.", highlightWord: "Unlike" },
            { id: 323, word: "besides", jp: "彼は金持ちの上にやさしい", en: "Besides being rich, he is kind.", highlightWord: "Besides" },
            { id: 324, word: "beyond", jp: "私の理解をこえている", en: "It's beyond my understanding.", highlightWord: "beyond" },
            { id: 325, word: "within", jp: "駅から1マイル以内で", en: "within a mile of the station", highlightWord: "within" },
            { id: 326, word: "nor", jp: "時間もお金もない", en: "have neither time nor money", highlightWord: "nor" },
            { id: 327, word: "unless", jp: "明日雨が降らない限り出発する", en: "I'll leave tomorrow unless it rains.", highlightWord: "unless" },
            { id: 328, word: "except", jp: "日曜以外毎日働く", en: "work every day except Sunday", highlightWord: "except" },
            { id: 329, word: "ought", jp: "君は医者に診てもらうべきだ", en: "You ought to see a doctor.", highlightWord: "ought" },
            { id: 330, word: "in spite of", jp: "困難にもかかわらず", en: "in spite of difficulties", highlightWord: "in spite of" },
            { id: 331, word: "whether", jp: "本当かどうかわからない", en: "I don't know whether it is true or not.", highlightWord: "whether" },
            { id: 332, word: "explain", jp: "彼がなぜ遅れたかを説明する", en: "explain why he was late", highlightWord: "explain" },
            { id: 333, word: "accept", jp: "ありのまま真実を受け入れる", en: "accept the truth as it is", highlightWord: "accept" },
            { id: 334, word: "produce", jp: "十分な食料を生産する", en: "produce enough food", highlightWord: "produce" },
            { id: 335, word: "exist", jp: "神は本当に存在するのか", en: "Does God really exist?", highlightWord: "exist" },
            { id: 336, word: "express", jp: "私の気持ちを表現する", en: "express my feelings", highlightWord: "express" },
            { id: 337, word: "add", jp: "スープにミルクを加える", en: "add some milk to the soup", highlightWord: "add" },
            { id: 338, word: "avoid", jp: "まちがいを犯すのを避ける", en: "avoid making mistakes", highlightWord: "avoid" },
            { id: 339, word: "marry", jp: "メアリと結婚する", en: "marry Mary", highlightWord: "marry" },
            { id: 340, word: "protect", jp: "危険から子供たちを守る", en: "protect children from danger", highlightWord: "protect" },
            { id: 341, word: "affect", jp: "アルコールは脳に影響する", en: "Alcohol affects the brain.", highlightWord: "affects" },
            { id: 342, word: "determine", jp: "君の未来を決定する", en: "determine your future", highlightWord: "determine" },
            { id: 343, word: "solve", jp: "問題を解決する", en: "solve the problem", highlightWord: "solve" },
            { id: 344, word: "contain", jp: "野菜はたくさんの水を含んでいる", en: "Vegetables contain a lot of water.", highlightWord: "contain" },
            { id: 345, word: "discuss", jp: "彼とその問題を議論する", en: "discuss the problem with him", highlightWord: "discuss" },
            { id: 346, word: "ignore", jp: "医者の忠告を無視する", en: "ignore the doctor's advice", highlightWord: "ignore" },
            { id: 347, word: "guess", jp: "彼女の年を推測する", en: "guess how old she is", highlightWord: "guess" },
            { id: 348, word: "exchange", jp: "円をドルに交換する", en: "exchange yen for dollars", highlightWord: "exchange" },
            { id: 349, word: "satisfy", jp: "学生の要求を満たす", en: "satisfy the needs of students", highlightWord: "satisfy" },
            { id: 350, word: "complain", jp: "騒音のことで苦情を言う", en: "complain about the noise", highlightWord: "complain" },
            { id: 351, word: "achieve", jp: "ついに目標を達成する", en: "finally achieve the goal", highlightWord: "achieve" },
            { id: 352, word: "enable", jp: "人々の長寿を可能にする", en: "enable people to live longer", highlightWord: "enable" },
            { id: 353, word: "intend", jp: "アメリカに住むつもりだ", en: "intend to live in America", highlightWord: "intend" },
            { id: 354, word: "obtain", jp: "彼に関する情報を得る", en: "obtain information about him", highlightWord: "obtain" },
            { id: 355, word: "divide", jp: "ケーキを6個に分割する", en: "divide the cake into six pieces", highlightWord: "divide" },
            { id: 356, word: "annoy", jp: "その音が私をいらだたせる", en: "The noise annoys me.", highlightWord: "annoys" },
            { id: 357, word: "differ", jp: "私の考えは彼女と異なる", en: "My opinion differs from hers.", highlightWord: "differs" },
            { id: 358, word: "educate", jp: "子供を教育する方法", en: "how to educate children", highlightWord: "educate" },
            { id: 359, word: "borrow", jp: "友達から本を借りる", en: "borrow a book from a friend", highlightWord: "borrow" },
            { id: 360, word: "invent", jp: "タイムマシンを発明する", en: "invent a time machine", highlightWord: "invent" },
            { id: 361, word: "promote", jp: "経済成長を促進する", en: "promote economic growth", highlightWord: "promote" },
            { id: 362, word: "advise", jp: "野菜を食べるよう彼に忠告する", en: "advise him to eat vegetables", highlightWord: "advise" },
            { id: 363, word: "retire", jp: "60で仕事を辞める", en: "retire from work at sixty", highlightWord: "retire" },
            { id: 364, word: "permit", jp: "彼に外出することを許す", en: "permit him to go out", highlightWord: "permit" },
            { id: 365, word: "recommend", jp: "あなたにこの本を勧める", en: "recommend this book to you", highlightWord: "recommend" },
            { id: 366, word: "apologize", jp: "遅れたことを彼に謝る", en: "apologize to him for being late", highlightWord: "apologize" },
            { id: 367, word: "inform", jp: "息子の成功を彼に知らせる", en: "inform him of his son's success", highlightWord: "inform" },
            { id: 368, word: "oppose", jp: "彼らの結婚に反対する", en: "oppose their marriage", highlightWord: "oppose" },
            { id: 369, word: "trust", jp: "古い友達を信用する", en: "trust an old friend", highlightWord: "trust" },
            { id: 370, word: "select", jp: "最良の答えを選ぶ", en: "select the best answer", highlightWord: "select" },
            { id: 371, word: "praise", jp: "仕事のことで彼をほめる", en: "praise him for his work", highlightWord: "praise" },
            { id: 372, word: "handle", jp: "どう問題に対処するべきか", en: "how to handle problems", highlightWord: "handle" },
            { id: 373, word: "propose", jp: "新しいやり方を提案する", en: "propose a new way", highlightWord: "propose" },
            { id: 374, word: "breathe", jp: "新鮮な空気を呼吸する", en: "breathe fresh air", highlightWord: "breathe" },
            { id: 375, word: "criticize", jp: "遅刻したことで彼を非難する", en: "criticize him for being late", highlightWord: "criticize" },
            { id: 376, word: "overcome", jp: "困難に打ち勝つ", en: "overcome difficulties", highlightWord: "overcome" },
            { id: 377, word: "possess", jp: "大きな力を持っている", en: "possess great power", highlightWord: "possess" },
            { id: 378, word: "predict", jp: "未来を予言する", en: "predict the future", highlightWord: "predict" },
            { id: 379, word: "publish", jp: "本を出版する", en: "publish a book", highlightWord: "publish" },
            { id: 380, word: "float", jp: "川面に浮かぶ木の葉", en: "leaves floating on the river", highlightWord: "floating" },
            { id: 381, word: "recall", jp: "古き良き時代を思い出す", en: "recall the good old days", highlightWord: "recall" },
            { id: 382, word: "explore", jp: "アマゾン川を探検する", en: "explore the Amazon River", highlightWord: "explore" },
            { id: 383, word: "pretend", jp: "眠っているふりをする", en: "pretend to be asleep", highlightWord: "pretend" },
            { id: 384, word: "absorb", jp: "大量の水を吸収する", en: "absorb a lot of water", highlightWord: "absorb" },
            { id: 385, word: "resemble", jp: "彼は父親に似ている", en: "He resembles his father.", highlightWord: "resembles" },
            { id: 386, word: "tear", jp: "ずたずたに手紙を引き裂く", en: "tear the letter to pieces", highlightWord: "tear" },
            { id: 387, word: "consume", jp: "多量のエネルギーを消費する", en: "consume a lot of energy", highlightWord: "consume" },
            { id: 388, word: "compete", jp: "金メダルを目指して彼と競争する", en: "compete with him for the gold medal", highlightWord: "compete" },
            { id: 389, word: "quit", jp: "タバコをやめる", en: "quit smoking", highlightWord: "quit" },
            { id: 390, word: "announce", jp: "新しい計画を発表する", en: "announce a new plan", highlightWord: "announce" },
            { id: 391, word: "react", jp: "光にすばやく反応する", en: "react quickly to light", highlightWord: "react" },
            { id: 392, word: "wander", jp: "街を歩き回る", en: "wander around the streets", highlightWord: "wander" },
            { id: 393, word: "text", jp: "運転中にメールを送るな", en: "Don't text while driving.", highlightWord: "text" },
            { id: 394, word: "generate", jp: "電力を生み出す", en: "generate electricity", highlightWord: "generate" },
            { id: 395, word: "score", jp: "10点を取る", en: "score 10 goals", highlightWord: "score" },
            { id: 396, word: "government", jp: "日本政府", en: "the Japanese government", highlightWord: "government" },
            { id: 397, word: "knowledge", jp: "英語の知識がほとんどない", en: "have little knowledge of English", highlightWord: "knowledge" },
            { id: 398, word: "nation", jp: "アジアの諸国", en: "the Asian nations", highlightWord: "nations" },
            { id: 399, word: "effort", jp: "彼を助けようと努力する", en: "make an effort to help him", highlightWord: "effort" },
            { id: 400, word: "period", jp: "冷戦時代", en: "the Cold War period", highlightWord: "period" },
            { id: 401, word: "population", jp: "人口の増加", en: "population growth", highlightWord: "population" },
            { id: 402, word: "purpose", jp: "平和的な目的で", en: "for peaceful purposes", highlightWord: "purposes" },
            { id: 403, word: "behavior", jp: "人間の行動を研究する", en: "study human behavior", highlightWord: "behavior" },
            { id: 404, word: "lack", jp: "食糧不足", en: "lack of food", highlightWord: "lack" },
            { id: 405, word: "skill", jp: "基本的な技術を学ぶ", en: "learn basic skills", highlightWord: "skills" },
            { id: 406, word: "quality", jp: "CDの音質", en: "the sound quality of the CD", highlightWord: "quality" },
            { id: 407, word: "environment", jp: "自然環境", en: "the natural environment", highlightWord: "environment" },
            { id: 408, word: "role", jp: "重要な役割を果たす", en: "play an important role", highlightWord: "role" },
            { id: 409, word: "attitude", jp: "人生に対する前向きな態度", en: "a positive attitude toward life", highlightWord: "attitude" },
            { id: 410, word: "author", jp: "この文章の筆者", en: "the author of this passage", highlightWord: "author" },
            { id: 411, word: "research", jp: "科学的な研究", en: "scientific research", highlightWord: "research" },
            { id: 412, word: "opportunity", jp: "彼女と話す機会", en: "an opportunity to talk to her", highlightWord: "opportunity" },
            { id: 413, word: "source", jp: "情報源", en: "a source of information", highlightWord: "source" },
            { id: 414, word: "carbon", jp: "二酸化炭素", en: "carbon dioxide", highlightWord: "carbon" },
            { id: 415, word: "shape", jp: "彼女の鼻の形", en: "the shape of her nose", highlightWord: "shape" },
            { id: 416, word: "advantage", jp: "会員の利点", en: "the advantage of membership", highlightWord: "advantage" },
            { id: 417, word: "method", jp: "英語を教える方法", en: "a method of teaching English", highlightWord: "method" },
            { id: 418, word: "habit", jp: "ベッドで本を読む習慣がある", en: "be in the habit of reading in bed", highlightWord: "habit" },
            { id: 419, word: "detail", jp: "話を細部まで覚えている", en: "remember the details of the story", highlightWord: "details" },
            { id: 420, word: "distance", jp: "私の家から歩ける距離で", en: "within walking distance of my house", highlightWord: "distance" },
            { id: 421, word: "crowd", jp: "大群衆が集まった", en: "A large crowd gathered.", highlightWord: "crowd" },
            { id: 422, word: "instance", jp: "最もよく知られた例", en: "the best known instance", highlightWord: "instance" },
            { id: 423, word: "desire", jp: "歌手になりたいという強い願望", en: "a strong desire to be a singer", highlightWord: "desire" },
            { id: 424, word: "standard", jp: "生活水準", en: "the standard of living", highlightWord: "standard" },
            { id: 425, word: "task", jp: "難しい仕事", en: "a difficult task", highlightWord: "task" },
            { id: 426, word: "generation", jp: "未来の世代のために", en: "for future generations", highlightWord: "generations" },
            { id: 427, word: "responsibility", jp: "事故の責任をとる", en: "take responsibility for the accident", highlightWord: "responsibility" },
            { id: 428, word: "experiment", jp: "動物を用いる実験", en: "experiments with animals", highlightWord: "experiments" },
            { id: 429, word: "athlete", jp: "プロの運動選手", en: "a professional athlete", highlightWord: "athlete" },
            { id: 430, word: "decade", jp: "ほんの10年前に", en: "only a decade ago", highlightWord: "decade" },
            { id: 431, word: "loss", jp: "5,000ドルの損失", en: "a loss of $5,000", highlightWord: "loss" },
            { id: 432, word: "fever", jp: "高熱を出している", en: "have a high fever", highlightWord: "fever" },
            { id: 433, word: "theory", jp: "相対性理論", en: "the theory of relativity", highlightWord: "theory" },
            { id: 434, word: "statement", jp: "次の記述を読む", en: "read the following statement", highlightWord: "statement" },
            { id: 435, word: "professor", jp: "ボストン大学の教授", en: "a professor at Boston University", highlightWord: "professor" },
            { id: 436, word: "function", jp: "コンピュータの基本的機能", en: "the basic functions of a computer", highlightWord: "functions" },
            { id: 437, word: "surface", jp: "地球の表面", en: "the surface of the earth", highlightWord: "surface" },
            { id: 438, word: "envelope", jp: "ピンクの封筒に手紙を入れる", en: "put the letter in a pink envelope", highlightWord: "envelope" },
            { id: 439, word: "organization", jp: "国際的な組織", en: "an international organization", highlightWord: "organization" },
            { id: 440, word: "policy", jp: "日本の外交政策", en: "Japan's foreign policy", highlightWord: "policy" },
            { id: 441, word: "resource", jp: "天然資源", en: "natural resources", highlightWord: "resources" },
            { id: 442, word: "contrast", jp: "光と影の対比", en: "the contrast between light and shadow", highlightWord: "contrast" },
            { id: 443, word: "flood", jp: "情報の洪水", en: "a flood of information", highlightWord: "flood" },
            { id: 444, word: "mate", jp: "連れ合いを探す", en: "look for a mate", highlightWord: "mate" },
            { id: 445, word: "goods", jp: "商品の売り買い", en: "buying and selling goods", highlightWord: "goods" },
            { id: 446, word: "creature", jp: "人間と他の動物", en: "humans and other creatures", highlightWord: "creatures" },
            { id: 447, word: "structure", jp: "社会構造の変化", en: "changes in social structure", highlightWord: "structure" },
            { id: 448, word: "tradition", jp: "歴史と伝統", en: "history and tradition", highlightWord: "tradition" },
            { id: 449, word: "weight", jp: "体重を減らす", en: "lose weight", highlightWord: "weight" },
            { id: 450, word: "charity", jp: "慈善のために寄付する", en: "give money to charity", highlightWord: "charity" },
            { id: 451, word: "citizen", jp: "平均的アメリカ市民", en: "the average American citizen", highlightWord: "citizen" },
            { id: 452, word: "impression", jp: "彼によい印象を与える", en: "make a good impression on him", highlightWord: "impression" },
            { id: 453, word: "cartoon", jp: "人気マンガのキャラクター", en: "a popular cartoon character", highlightWord: "cartoon" },
            { id: 454, word: "career", jp: "女優としての長い経歴", en: "a long career as an actress", highlightWord: "career" },
            { id: 455, word: "site", jp: "新しいホテルの用地", en: "a site for a new hotel", highlightWord: "site" },
            { id: 456, word: "passenger", jp: "列車の乗客", en: "train passengers", highlightWord: "passengers" },
            { id: 457, word: "violence", jp: "テレビにおける暴力", en: "violence on TV", highlightWord: "violence" },
            { id: 458, word: "income", jp: "低所得の家族", en: "low-income families", highlightWord: "income" },
            { id: 459, word: "temperature", jp: "パリの平均気温", en: "the average temperature in Paris", highlightWord: "temperature" },
            { id: 460, word: "majority", jp: "大多数の学生", en: "the majority of students", highlightWord: "majority" },
            { id: 461, word: "origin", jp: "言語の起源", en: "the origin of language", highlightWord: "origin" },
            { id: 462, word: "literature", jp: "英文学を研究する", en: "study English literature", highlightWord: "literature" },
            { id: 463, word: "equipment", jp: "オフィスの設備", en: "office equipment", highlightWord: "equipment" },
            { id: 464, word: "stranger", jp: "見知らぬ人に話しかける", en: "talk to a stranger", highlightWord: "stranger" },
            { id: 465, word: "strength", jp: "強さと弱さ", en: "strength and weakness", highlightWord: "strength" },
            { id: 466, word: "planet", jp: "地球という惑星", en: "the planet Earth", highlightWord: "planet" },
            { id: 467, word: "fiction", jp: "事実は小説よりも奇なり", en: "Truth is stranger than fiction.", highlightWord: "fiction" },
            { id: 468, word: "religion", jp: "科学と宗教", en: "science and religion", highlightWord: "religion" },
            { id: 469, word: "pollution", jp: "環境汚染", en: "environmental pollution", highlightWord: "pollution" },
            { id: 470, word: "wealth", jp: "富と権力", en: "wealth and power", highlightWord: "wealth" },
            { id: 471, word: "document", jp: "公文書にサインする", en: "sign an official document", highlightWord: "document" },
            { id: 472, word: "profit", jp: "200万ドルのもうけを得る", en: "make a $2 million profit", highlightWord: "profit" },
            { id: 473, word: "technique", jp: "映画作りの技術", en: "the technique of film-making", highlightWord: "technique" },
            { id: 474, word: "emotion", jp: "感情を表現する", en: "express emotions", highlightWord: "emotions" },
            { id: 475, word: "phenomenon", jp: "自然現象", en: "a natural phenomenon", highlightWord: "phenomenon" },
            { id: 476, word: "horror", jp: "恐怖映画", en: "a horror movie", highlightWord: "horror" },
            { id: 477, word: "ladder", jp: "はしごを登る", en: "climb a ladder", highlightWord: "ladder" },
            { id: 478, word: "billion", jp: "八十億の人々", en: "8 billion people", highlightWord: "billion" },
            { id: 479, word: "status", jp: "女性の社会的地位", en: "the social status of women", highlightWord: "status" },
            { id: 480, word: "youth", jp: "現代の若者", en: "modern youth", highlightWord: "youth" },
            { id: 481, word: "confidence", jp: "自分の能力に自信がある", en: "have confidence in my ability", highlightWord: "confidence" },
            { id: 482, word: "edge", jp: "太平洋の周辺", en: "the edge of the Pacific Ocean", highlightWord: "edge" },
            { id: 483, word: "household", jp: "家庭用品", en: "household goods", highlightWord: "household" },
            { id: 484, word: "scholar", jp: "偉大な学者", en: "a great scholar", highlightWord: "scholar" },
            { id: 485, word: "survey", jp: "新しい調査によると", en: "according to a new survey", highlightWord: "survey" },
            { id: 486, word: "vocabulary", jp: "5,000語の語彙", en: "a vocabulary of 5,000 words", highlightWord: "vocabulary" },
            { id: 487, word: "enemy", jp: "天敵", en: "a natural enemy", highlightWord: "enemy" },
            { id: 488, word: "construction", jp: "建設中の橋", en: "a bridge under construction", highlightWord: "construction" },
            { id: 489, word: "lecture", jp: "歴史に関する講義", en: "a lecture on history", highlightWord: "lecture" },
            { id: 490, word: "instruction", jp: "彼の指示に従う", en: "follow his instructions", highlightWord: "instructions" },
            { id: 491, word: "crisis", jp: "経済危機を乗り越える", en: "get over the economic crisis", highlightWord: "crisis" },
            { id: 492, word: "instrument", jp: "歯医者の道具", en: "a dentist's instrument", highlightWord: "instrument" },
            { id: 493, word: "crop", jp: "さまざまな作物を育てる", en: "grow various crops", highlightWord: "crops" },
            { id: 494, word: "weapon", jp: "レーザー兵器", en: "a laser weapon", highlightWord: "weapon" },
            { id: 495, word: "device", jp: "電子装置", en: "an electronic device", highlightWord: "device" },
            { id: 496, word: "path", jp: "勝利への道", en: "the path to victory", highlightWord: "path" },
            { id: 497, word: "earthquake", jp: "地震を予知する", en: "predict earthquakes", highlightWord: "earthquakes" },
            { id: 498, word: "stream", jp: "きれいな山の小川", en: "a clear mountain stream", highlightWord: "stream" },
            { id: 499, word: "notion", jp: "自由の概念", en: "the notion of freedom", highlightWord: "notion" },
            { id: 500, word: "yard", jp: "庭の木", en: "a tree in the yard", highlightWord: "yard" },
            { id: 501, word: "victim", jp: "戦争の犠牲者", en: "victims of the war", highlightWord: "victims" },
            { id: 502, word: "fuel", jp: "燃料を使い果たす", en: "run out of fuel", highlightWord: "fuel" },
            { id: 503, word: "ancestor", jp: "すべての人類の共通の祖先", en: "the common ancestors of all humans", highlightWord: "ancestors" },
            { id: 504, word: "soil", jp: "ナイル川の豊かな土壌", en: "the rich soil of the Nile River", highlightWord: "soil" },
            { id: 505, word: "debate", jp: "教育についての討論", en: "a debate on education", highlightWord: "debate" },
            { id: 506, word: "crime", jp: "凶悪犯罪", en: "a violent crime", highlightWord: "crime" },
            { id: 507, word: "colleague", jp: "私の友人と同僚", en: "my friends and colleagues", highlightWord: "colleagues" },
            { id: 508, word: "shelf", jp: "たなから本を取る", en: "take a book from the shelf", highlightWord: "shelf" },
            { id: 509, word: "analysis", jp: "DNAの分析", en: "analysis of DNA", highlightWord: "analysis" },
            { id: 510, word: "universe", jp: "宇宙の星", en: "stars in the universe", highlightWord: "universe" },
            { id: 511, word: "electricity", jp: "電気で動く機械", en: "a machine run by electricity", highlightWord: "electricity" },
            { id: 512, word: "insect", jp: "アリのような社会性昆虫", en: "social insects like ants", highlightWord: "insects" },
            { id: 513, word: "web", jp: "クモの巣にかかる", en: "be caught in a spider's web", highlightWord: "web" },
            { id: 514, word: "storm", jp: "激しい嵐", en: "a heavy storm", highlightWord: "storm" },
            { id: 515, word: "plenty", jp: "十分な時間がある", en: "have plenty of time", highlightWord: "plenty" },
            { id: 516, word: "agriculture", jp: "農業に向いた土地", en: "land suitable for agriculture", highlightWord: "agriculture" },
            { id: 517, word: "gene", jp: "目の色を決める遺伝子", en: "the gene for eye color", highlightWord: "gene" },
            { id: 518, word: "evidence", jp: "火星に生物がいるという証拠", en: "evidence of life on Mars", highlightWord: "evidence" },
            { id: 519, word: "consequence", jp: "重大な結果をまねく", en: "have serious consequences", highlightWord: "consequences" },
            { id: 520, word: "infant", jp: "母親と幼児の関係", en: "the mother-infant relationship", highlightWord: "infant" },
            { id: 521, word: "leisure", jp: "スポーツをする暇がない", en: "have no leisure time for sports", highlightWord: "leisure" },
            { id: 522, word: "cell", jp: "灰色の脳細胞", en: "the gray cells of the brain", highlightWord: "cells" },
            { id: 523, word: "talent", jp: "音楽の才能がある", en: "have musical talent", highlightWord: "talent" },
            { id: 524, word: "advertising", jp: "新聞広告", en: "newspaper advertising", highlightWord: "advertising" },
            { id: 525, word: "extent", jp: "ある程度まで増える", en: "increase to some extent", highlightWord: "extent" },
            { id: 526, word: "garbage", jp: "ゴミを出す", en: "take out the garbage", highlightWord: "garbage" },
            { id: 527, word: "general", jp: "一般大衆", en: "the general public", highlightWord: "general" },
            { id: 528, word: "various", jp: "さまざまな種類の花", en: "various kinds of flowers", highlightWord: "various" },
            { id: 529, word: "similar", jp: "お互いに似ている", en: "be similar to each other", highlightWord: "similar" },
            { id: 530, word: "complete", jp: "完全な失敗", en: "a complete failure", highlightWord: "complete" },
            { id: 531, word: "sharp", jp: "物価の急激な上昇", en: "a sharp rise in prices", highlightWord: "sharp" },
            { id: 532, word: "expensive", jp: "高価なレストラン", en: "an expensive restaurant", highlightWord: "expensive" },
            { id: 533, word: "political", jp: "政治的な指導者", en: "a political leader", highlightWord: "political" },
            { id: 534, word: "aware", jp: "危険に気づいている", en: "be aware of the danger", highlightWord: "aware" },
            { id: 535, word: "ancient", jp: "古代のギリシャとローマ", en: "ancient Greece and Rome", highlightWord: "ancient" },
            { id: 536, word: "medical", jp: "医学の研究", en: "a medical study", highlightWord: "medical" },
            { id: 537, word: "essential", jp: "水は生命に不可欠だ", en: "Water is essential to life.", highlightWord: "essential" },
            { id: 538, word: "huge", jp: "巨大な都市", en: "a huge city", highlightWord: "huge" },
            { id: 539, word: "terrible", jp: "ひどい事故", en: "a terrible accident", highlightWord: "terrible" },
            { id: 540, word: "practical", jp: "実用的な英語", en: "practical English", highlightWord: "practical" },
            { id: 541, word: "entire", jp: "全世界", en: "the entire world", highlightWord: "entire" },
            { id: 542, word: "favorite", jp: "私のいちばん好きな食べ物", en: "my favorite food", highlightWord: "favorite" },
            { id: 543, word: "comfortable", jp: "快適な生活を楽しむ", en: "enjoy a comfortable life", highlightWord: "comfortable" },
            { id: 544, word: "minor", jp: "小さい問題", en: "a minor problem", highlightWord: "minor" },
            { id: 545, word: "typical", jp: "典型的なアメリカの家族", en: "a typical American family", highlightWord: "typical" },
            { id: 546, word: "ideal", jp: "生活するのに理想的な土地", en: "an ideal place to live", highlightWord: "ideal" },
            { id: 547, word: "principal", jp: "ヨーロッパの主要な都市", en: "the principal cities of Europe", highlightWord: "principal" },
            { id: 548, word: "appropriate", jp: "最も適切な単語", en: "the most appropriate word", highlightWord: "appropriate" },
            { id: 549, word: "empty", jp: "からのビン", en: "an empty bottle", highlightWord: "empty" },
            { id: 550, word: "rapid", jp: "急速な経済成長", en: "rapid economic growth", highlightWord: "rapid" },
            { id: 551, word: "mental", jp: "精神の病", en: "a mental illness", highlightWord: "mental" },
            { id: 552, word: "excellent", jp: "すばらしいアイディア", en: "an excellent idea", highlightWord: "excellent" },
            { id: 553, word: "convenient", jp: "君の都合がいいときに", en: "when it's convenient for you", highlightWord: "convenient" },
            { id: 554, word: "potential", jp: "潜在的な危険", en: "potential danger", highlightWord: "potential" },
            { id: 555, word: "financial", jp: "アメリカからの財政的援助", en: "financial support from the US", highlightWord: "financial" },
            { id: 556, word: "enormous", jp: "ばくだいな額の損害", en: "an enormous amount of damage", highlightWord: "enormous" },
            { id: 557, word: "rare", jp: "珍しい切手", en: "a rare stamp", highlightWord: "rare" },
            { id: 558, word: "artificial", jp: "人工知能 (AI)", en: "artificial intelligence", highlightWord: "artificial" },
            { id: 559, word: "tiny", jp: "ちっちゃな子猫", en: "a tiny kitten", highlightWord: "tiny" },
            { id: 560, word: "considerable", jp: "かなりの時間を費やす", en: "spend considerable time", highlightWord: "considerable" },
            { id: 561, word: "sensitive", jp: "彼女の肌は日光に敏感だ", en: "Her skin is sensitive to sunlight.", highlightWord: "sensitive" },
            { id: 562, word: "intellectual", jp: "高度な知的能力", en: "high intellectual ability", highlightWord: "intellectual" },
            { id: 563, word: "thirsty", jp: "塩分の多い食事でのどが渇く", en: "Salty food makes you thirsty.", highlightWord: "thirsty" },
            { id: 564, word: "polite", jp: "女性に対して礼儀正しい", en: "be polite to ladies", highlightWord: "polite" },
            { id: 565, word: "accurate", jp: "正確な情報", en: "accurate information", highlightWord: "accurate" },
            { id: 566, word: "rude", jp: "失礼な振る舞い", en: "rude behavior", highlightWord: "rude" },
            { id: 567, word: "sufficient", jp: "十分な注意を払う", en: "pay sufficient attention", highlightWord: "sufficient" },
            { id: 568, word: "urban", jp: "都会の暮らし", en: "urban life", highlightWord: "urban" },
            { id: 569, word: "temporary", jp: "一時的な記憶喪失", en: "temporary loss of memory", highlightWord: "temporary" },
            { id: 570, word: "primitive", jp: "原始的な社会", en: "a primitive society", highlightWord: "primitive" },
            { id: 571, word: "permanent", jp: "永久歯", en: "permanent teeth", highlightWord: "permanent" },
            { id: 572, word: "elderly", jp: "高齢者のケア", en: "the care of elderly people", highlightWord: "elderly" },
            { id: 573, word: "severe", jp: "厳しい冬の天候", en: "severe winter weather", highlightWord: "severe" },
            { id: 574, word: "brief", jp: "簡潔な説明", en: "a brief explanation", highlightWord: "brief" },
            { id: 575, word: "mobile", jp: "流動的な社会", en: "a mobile society", highlightWord: "mobile" },
            { id: 576, word: "latest", jp: "中国からの最新のニュース", en: "the latest news from China", highlightWord: "latest" },
            { id: 577, word: "military", jp: "イスラエルへの軍事的援助", en: "military aid to Israel", highlightWord: "military" },
            { id: 578, word: "strict", jp: "厳しい規則", en: "strict rules", highlightWord: "strict" },
            { id: 579, word: "solid", jp: "固体の状態", en: "a solid state", highlightWord: "solid" },
            { id: 580, word: "stupid", jp: "ばかなことを言う", en: "say stupid things", highlightWord: "stupid" },
            { id: 581, word: "biological", jp: "生物兵器", en: "biological weapons", highlightWord: "biological" },
            { id: 582, word: "probably", jp: "おそらく彼は来ないだろう", en: "Probably he won't come.", highlightWord: "Probably" },
            { id: 583, word: "hardly", jp: "ビルのことはほとんど知らない", en: "I hardly know Bill.", highlightWord: "hardly" },
            { id: 584, word: "immediately", jp: "昼食後すぐに出発する", en: "leave immediately after lunch", highlightWord: "immediately" },
            { id: 585, word: "eventually", jp: "ついに彼は大統領になった", en: "He eventually became president.", highlightWord: "eventually" },
            { id: 586, word: "frequently", jp: "しばしば使われる言葉", en: "a frequently used word", highlightWord: "frequently" },
            { id: 587, word: "extremely", jp: "非常に難しい問題", en: "an extremely difficult problem", highlightWord: "extremely" },
            { id: 588, word: "gradually", jp: "だんだん冷たくなる", en: "gradually become colder", highlightWord: "gradually" },
            { id: 589, word: "instantly", jp: "すぐにそれとわかる歌", en: "instantly recognizable songs", highlightWord: "instantly" },
            { id: 590, word: "nevertheless", jp: "彼は金持ちだが、それにもかかわらず、不幸だ", en: "He is rich; nevertheless he is unhappy.", highlightWord: "nevertheless" },
            { id: 591, word: "moreover", jp: "彼は親切で、その上強い", en: "He's kind; moreover, he's strong.", highlightWord: "moreover" },
            { id: 592, word: "relatively", jp: "比較的少数の人々", en: "relatively few people", highlightWord: "relatively" },
            { id: 593, word: "apparently", jp: "一見簡単な問題", en: "an apparently simple question", highlightWord: "apparently" },
            { id: 594, word: "definitely", jp: "絶対あなたとは結婚しない", en: "I will definitely not marry you.", highlightWord: "definitely" },
            { id: 595, word: "largely", jp: "主にその問題のせいで", en: "largely because of the problem", highlightWord: "largely" },
            { id: 596, word: "mostly", jp: "クラスの大部分は日本人だ", en: "The class is mostly Japanese.", highlightWord: "mostly" },
            { id: 597, word: "approximately", jp: "およそ1万年前", en: "approximately 10,000 years ago", highlightWord: "approximately" },
            { id: 598, word: "overnight", jp: "彼の家で一晩泊まる", en: "stay overnight in his house", highlightWord: "overnight" },
            { id: 599, word: "accidentally", jp: "偶然島を発見する", en: "accidentally discover an island", highlightWord: "accidentally" },
            { id: 600, word: "despite", jp: "努力にもかかわらず彼は負けた", en: "He lost despite his efforts.", highlightWord: "despite" },
            { id: 601, word: "proceed", jp: "まっすぐ前に進む", en: "proceed straight ahead", highlightWord: "proceed" },
            { id: 602, word: "ensure", jp: "ドライバーの安全を確保する", en: "ensure the safety of drivers", highlightWord: "ensure" },
            { id: 603, word: "interpret", jp: "その言葉の意味を解釈する", en: "interpret the meaning of the word", highlightWord: "interpret" },
            { id: 604, word: "cease", jp: "いくつかの国は存在しなくなった", en: "Some countries ceased to exist.", highlightWord: "ceased" },
            { id: 605, word: "ban", jp: "公共の場の喫煙を禁ずる", en: "ban smoking in public places", highlightWord: "ban" },
            { id: 606, word: "obey", jp: "法に従う", en: "obey the law", highlightWord: "obey" },
            { id: 607, word: "eliminate", jp: "紙の必要性をなくす", en: "eliminate the need for paper", highlightWord: "eliminate" },
            { id: 608, word: "resist", jp: "上からの圧力に抵抗する", en: "resist pressure from above", highlightWord: "resist" },
            { id: 609, word: "accompany", jp: "大統領に同伴する", en: "accompany the president", highlightWord: "accompany" },
            { id: 610, word: "commit", jp: "犯罪を犯す", en: "commit a crime", highlightWord: "commit" },
            { id: 611, word: "pursue", jp: "アメリカンドリームを追い求める", en: "pursue the American Dream", highlightWord: "pursue" },
            { id: 612, word: "demonstrate", jp: "それが不可能なことを示す", en: "demonstrate that it is impossible", highlightWord: "demonstrate" },
            { id: 613, word: "bet", jp: "きっと君は勝つと思う", en: "I bet you'll win.", highlightWord: "bet" },
            { id: 614, word: "ruin", jp: "彼の人生を破滅させる", en: "ruin his life", highlightWord: "ruin" },
            { id: 615, word: "threaten", jp: "警察に言うとおどす", en: "threaten to tell the police", highlightWord: "threaten" },
            { id: 616, word: "attach", jp: "壁に取り付けられた本棚", en: "a bookcase attached to the wall", highlightWord: "attached" },
            { id: 617, word: "reverse", jp: "立場を逆転する", en: "reverse the positions", highlightWord: "reverse" },
            { id: 618, word: "restrict", jp: "言論の自由を制限する", en: "restrict freedom of speech", highlightWord: "restrict" },
            { id: 619, word: "compose", jp: "体は細胞で構成されている", en: "The body is composed of cells.", highlightWord: "composed" },
            { id: 620, word: "lean", jp: "壁にもたれる", en: "lean against the wall", highlightWord: "lean" },
            { id: 621, word: "substitute", jp: "マーガリンをバターの代わりに用いる", en: "substitute margarine for butter", highlightWord: "substitute" },
            { id: 622, word: "trace", jp: "人類の歴史をたどる", en: "trace human history", highlightWord: "trace" },
            { id: 623, word: "interrupt", jp: "彼らの会話をじゃまする", en: "interrupt their conversation", highlightWord: "interrupt" },
            { id: 624, word: "confront", jp: "困難な問題に立ち向かう", en: "confront a difficult problem", highlightWord: "confront" },
            { id: 625, word: "illustrate", jp: "この例が彼の能力を示す", en: "This example illustrates his ability.", highlightWord: "illustrates" },
            { id: 626, word: "arrest", jp: "スピード違反で彼を逮捕する", en: "arrest him for speeding", highlightWord: "arrest" },
            { id: 627, word: "stimulate", jp: "想像力を刺激する", en: "stimulate the imagination", highlightWord: "stimulate" },
            { id: 628, word: "assure", jp: "君が勝つことを保証する", en: "assure you that you will win", highlightWord: "assure" },
            { id: 629, word: "consult", jp: "医者に相談して助言を求める", en: "consult a doctor for advice", highlightWord: "consult" },
            { id: 630, word: "depress", jp: "憂うつで出かける気がしない", en: "feel too depressed to go out", highlightWord: "depressed" },
            { id: 631, word: "crash", jp: "壁に激突する", en: "crash into the wall", highlightWord: "crash" },
            { id: 632, word: "inspire", jp: "彼に詩を書く気を起こさせる", en: "inspire him to write a poem", highlightWord: "inspire" },
            { id: 633, word: "specialize", jp: "中国史を専攻する", en: "specialize in Chinese history", highlightWord: "specialize" },
            { id: 634, word: "cultivate", jp: "植物を栽培する", en: "cultivate plants", highlightWord: "cultivate" },
            { id: 635, word: "fulfill", jp: "約束を果たす", en: "fulfill the promise", highlightWord: "fulfill" },
            { id: 636, word: "transmit", jp: "メッセージを伝える", en: "transmit messages", highlightWord: "transmit" },
            { id: 637, word: "found", jp: "コンピュータ会社を設立する", en: "found a computer company", highlightWord: "found" },
            { id: 638, word: "clap", jp: "歌いながら手をたたきなさい", en: "Clap your hands as you sing.", highlightWord: "Clap" },
            { id: 639, word: "burst", jp: "急に泣き出す", en: "burst into tears", highlightWord: "burst" },
            { id: 640, word: "bow", jp: "女王様におじぎする", en: "bow to the queen", highlightWord: "bow" },
            { id: 641, word: "dismiss", jp: "その考えをばからしいと無視する", en: "dismiss the idea as nonsense", highlightWord: "dismiss" },
            { id: 642, word: "breed", jp: "動物を繁殖させる方法", en: "how to breed animals", highlightWord: "breed" },
            { id: 643, word: "prohibit", jp: "子供が働くのを禁じる", en: "prohibit children from working", highlightWord: "prohibit" },
            { id: 644, word: "oblige", jp: "対価を支払わざるをえない", en: "be obliged to pay the price", highlightWord: "obliged" },
            { id: 645, word: "qualify", jp: "その地位に適任である", en: "qualify for the position", highlightWord: "qualify" },
            { id: 646, word: "invest", jp: "ビジネスにお金を投資する", en: "invest money in a business", highlightWord: "invest" },
            { id: 647, word: "grasp", jp: "彼の言うことを理解する", en: "grasp what he is saying", highlightWord: "grasp" },
            { id: 648, word: "collapse", jp: "建物が崩壊した", en: "The building collapsed.", highlightWord: "collapsed" },
            { id: 649, word: "overlook", jp: "事実を見逃す", en: "overlook the fact", highlightWord: "overlook" },
            { id: 650, word: "accuse", jp: "彼がうそをついたと非難する", en: "accuse him of lying", highlightWord: "accuse" },
            { id: 651, word: "frustrate", jp: "金がなくて欲求不満になる", en: "be frustrated by the lack of money", highlightWord: "frustrated" },
            { id: 652, word: "deprive", jp: "彼からチャンスを奪う", en: "deprive him of the chance", highlightWord: "deprive" },
            { id: 653, word: "astonish", jp: "驚異的な記憶力", en: "an astonishing memory", highlightWord: "astonishing" },
            { id: 654, word: "register", jp: "新車を登録する", en: "register a new car", highlightWord: "register" },
            { id: 655, word: "correspond", jp: "その事実は私の理論と一致する", en: "The fact corresponds to my theory.", highlightWord: "corresponds" },
            { id: 656, word: "cast", jp: "壁に影を投げかける", en: "cast a shadow on the wall", highlightWord: "cast" },
            { id: 657, word: "attribute", jp: "成功は幸運のおかげだと思う", en: "attribute success to luck", highlightWord: "attribute" },
            { id: 658, word: "neglect", jp: "人権を無視する", en: "neglect human rights", highlightWord: "neglect" },
            { id: 659, word: "starve", jp: "飢えた子どもたちに食事を与える", en: "feed starving children", highlightWord: "starving" },
            { id: 660, word: "resolve", jp: "意見の不一致を解決する", en: "resolve disagreements", highlightWord: "resolve" },
            { id: 661, word: "impose", jp: "学生に規則を押しつける", en: "impose rules on students", highlightWord: "impose" },
            { id: 662, word: "convert", jp: "太陽の光を電気に転換する", en: "convert sunlight into electricity", highlightWord: "convert" },
            { id: 663, word: "scare", jp: "その音が彼をおびえさせる", en: "The noise scares him.", highlightWord: "scares" },
            { id: 664, word: "constitute", jp: "車が輸出の10%を占める", en: "Cars constitute 10% of exports.", highlightWord: "constitute" },
            { id: 665, word: "appoint", jp: "重要なポストに任命される", en: "be appointed to an important post", highlightWord: "appointed" },
            { id: 666, word: "imply", jp: "彼女の微笑は何を意味するのか", en: "What does her smile imply?", highlightWord: "imply" },
            { id: 667, word: "assign", jp: "各メンバーに仕事を割り当てる", en: "assign work to each member", highlightWord: "assign" },
            { id: 668, word: "nod", jp: "うなずいて「はい」と言う", en: "nod and say \"yes\"", highlightWord: "nod" },
            { id: 669, word: "elect", jp: "大統領に選ばれる", en: "be elected president", highlightWord: "elected" },
            { id: 670, word: "transfer", jp: "彼は大阪に転勤した", en: "He was transferred to Osaka.", highlightWord: "transferred" },
            { id: 671, word: "rob", jp: "銀行から5万ドル奪う", en: "rob the bank of $50,000", highlightWord: "rob" },
            { id: 672, word: "capture", jp: "野生動物を捕らえる", en: "capture wild animals", highlightWord: "capture" },
            { id: 673, word: "undertake", jp: "仕事を引き受ける", en: "undertake the work", highlightWord: "undertake" },
            { id: 674, word: "drown", jp: "おぼれている子供を救う", en: "save a drowning child", highlightWord: "drowning" },
            { id: 675, word: "split", jp: "2つのグループに分裂する", en: "split into two groups", highlightWord: "split" },
            { id: 676, word: "resort", jp: "暴力に訴える", en: "resort to violence", highlightWord: "resort" },
            { id: 677, word: "descend", jp: "地面に降りる", en: "descend to the ground", highlightWord: "descend" },
            { id: 678, word: "irritate", jp: "いらいらさせる騒音", en: "irritating noise", highlightWord: "irritating" },
            { id: 679, word: "pronounce", jp: "正確にその単語を発音する", en: "pronounce the word correctly", highlightWord: "pronounce" },
            { id: 680, word: "equip", jp: "その車はAIが装備されている", en: "The car is equipped with AI.", highlightWord: "equipped" },
            { id: 681, word: "cheat", jp: "消費者をだます", en: "cheat consumers", highlightWord: "cheat" },
            { id: 682, word: "emerge", jp: "新たな問題が出現した", en: "A new problem has emerged.", highlightWord: "emerged" },
            { id: 683, word: "devote", jp: "彼は仕事に身をささげた", en: "He devoted himself to his work.", highlightWord: "devoted" },
            { id: 684, word: "heal", jp: "時はすべての傷をいやす", en: "Time heals all wounds.", highlightWord: "heals" },
            { id: 685, word: "urge", jp: "帰宅するよう彼を説得する", en: "urge him to go home", highlightWord: "urge" },
            { id: 686, word: "envy", jp: "金持ちをうらやむ", en: "envy the rich", highlightWord: "envy" },
            { id: 687, word: "chase", jp: "その車を追跡する", en: "chase the car", highlightWord: "chase" },
            { id: 688, word: "prompt", jp: "彼に話をするよう促す", en: "prompt him to speak", highlightWord: "prompt" },
            { id: 689, word: "withdraw", jp: "手を引っ込める", en: "withdraw my hand", highlightWord: "withdraw" },
            { id: 690, word: "detect", jp: "うそを発見する方法", en: "how to detect lies", highlightWord: "detect" },
            { id: 691, word: "interfere", jp: "彼の仕事をじゃまする", en: "interfere with his work", highlightWord: "interfere" },
            { id: 692, word: "kid", jp: "冗談でしょう", en: "You must be kidding.", highlightWord: "kidding" },
            { id: 693, word: "launch", jp: "スペースシャトルを発射する", en: "launch a space shuttle", highlightWord: "launch" },
            { id: 694, word: "endanger", jp: "絶滅危惧種", en: "an endangered species", highlightWord: "endangered" },
            { id: 695, word: "foster", jp: "創造性を養う", en: "foster creativity", highlightWord: "foster" },
            { id: 696, word: "diminish", jp: "彼の力は衰えた", en: "His power diminished.", highlightWord: "diminished" },
            { id: 697, word: "spill", jp: "キーボードにコーヒーをこぼす", en: "spill coffee on the keyboard", highlightWord: "spill" },
            { id: 698, word: "infect", jp: "ウイルスに感染している", en: "be infected with the virus", highlightWord: "infected" },
            { id: 699, word: "stem", jp: "古い伝統に由来する", en: "stem from an ancient tradition", highlightWord: "stem" },
            { id: 700, word: "tap", jp: "彼女の肩を軽くたたく", en: "tap her on the shoulder", highlightWord: "tap" },
            { id: 701, word: "embrace", jp: "新しい考えを受け入れる", en: "embrace a new idea", highlightWord: "embrace" },
            { id: 702, word: "proportion", jp: "男子と女子の比率", en: "the proportion of boys to girls", highlightWord: "proportion" },
            { id: 703, word: "contract", jp: "グーグルとの契約にサインする", en: "sign a contract with Google", highlightWord: "contract" },
            { id: 704, word: "chest", jp: "胸が痛む", en: "have chest pains", highlightWord: "chest" },
            { id: 705, word: "treasure", jp: "財宝を発見する", en: "discover treasure", highlightWord: "treasure" },
            { id: 706, word: "stock", jp: "東京株式市場", en: "the Tokyo stock market", highlightWord: "stock" },
            { id: 707, word: "facility", jp: "公共施設", en: "public facilities", highlightWord: "facilities" },
            { id: 708, word: "sum", jp: "多額のお金", en: "a large sum of money", highlightWord: "sum" },
            { id: 709, word: "rank", jp: "高い地位の人", en: "a man of high rank", highlightWord: "rank" },
            { id: 710, word: "democracy", jp: "近代民主国家", en: "a modern democracy", highlightWord: "democracy" },
            { id: 711, word: "emergency", jp: "救急治療室", en: "an emergency room", highlightWord: "emergency" },
            { id: 712, word: "protest", jp: "戦争に対する抗議", en: "a protest against war", highlightWord: "protest" },
            { id: 713, word: "immigrant", jp: "メキシコからの移民", en: "immigrants from Mexico", highlightWord: "immigrants" },
            { id: 714, word: "vehicle", jp: "意思伝達の手段", en: "a vehicle for communication", highlightWord: "vehicle" },
            { id: 715, word: "routine", jp: "健康的ないつもの日課", en: "a healthy daily routine", highlightWord: "routine" },
            { id: 716, word: "stuff", jp: "本当によいものを書く", en: "write really good stuff", highlightWord: "stuff" },
            { id: 717, word: "row", jp: "最前列に座る", en: "sit in the front row", highlightWord: "row" },
            { id: 718, word: "profile", jp: "君のオンラインのプロフィール", en: "your online profile", highlightWord: "profile" },
            { id: 719, word: "dawn", jp: "夜明けに家を出る", en: "leave home at dawn", highlightWord: "dawn" },
            { id: 720, word: "welfare", jp: "社会福祉", en: "social welfare", highlightWord: "welfare" },
            { id: 721, word: "perspective", jp: "新しい見方で人生を考える", en: "see life from a new perspective", highlightWord: "perspective" },
            { id: 722, word: "enthusiasm", jp: "彼のサッカーに対する情熱", en: "his enthusiasm for soccer", highlightWord: "enthusiasm" },
            { id: 723, word: "faith", jp: "技術を信頼する", en: "have faith in technology", highlightWord: "faith" },
            { id: 724, word: "occupation", jp: "給料のよい職業", en: "a well-paid occupation", highlightWord: "occupation" },
            { id: 725, word: "witness", jp: "事故の目撃者", en: "a witness to the accident", highlightWord: "witness" },
            { id: 726, word: "kingdom", jp: "デンマーク王国", en: "the kingdom of Denmark", highlightWord: "kingdom" },
            { id: 727, word: "equivalent", jp: "俳句に相当するものは英語にない", en: "There's no English equivalent to haiku.", highlightWord: "equivalent" },
            { id: 728, word: "objective", jp: "目標を達成する", en: "achieve the objective", highlightWord: "objective" },
            { id: 729, word: "pile", jp: "皿を積み重ねて置く", en: "put the plates in a pile", highlightWord: "pile" },
            { id: 730, word: "shelter", jp: "寒さから逃れる場所を見つける", en: "find shelter from the cold", highlightWord: "shelter" },
            { id: 731, word: "trial", jp: "試行錯誤", en: "trial and error", highlightWord: "trial" },
            { id: 732, word: "honor", jp: "ここで働けるのは大変名誉です", en: "It's a great honor to work here.", highlightWord: "honor" },
            { id: 733, word: "territory", jp: "なわ張りを守る", en: "defend a territory", highlightWord: "territory" },
            { id: 734, word: "frame", jp: "窓わく", en: "a window frame", highlightWord: "frame" },
            { id: 735, word: "border", jp: "ロシア国境を越える", en: "cross the Russian border", highlightWord: "border" },
            { id: 736, word: "statistics", jp: "公式の統計によると", en: "according to official statistics", highlightWord: "statistics" },
            { id: 737, word: "enterprise", jp: "民間企業", en: "a private enterprise", highlightWord: "enterprise" },
            { id: 738, word: "context", jp: "この文脈における意味", en: "the meaning in this context", highlightWord: "context" },
            { id: 739, word: "load", jp: "重い荷物を運ぶ", en: "carry a heavy load", highlightWord: "load" },
            { id: 740, word: "grain", jp: "世界の穀物生産高", en: "world grain production", highlightWord: "grain" },
            { id: 741, word: "review", jp: "その法律の再検討", en: "a review of the law", highlightWord: "review" },
            { id: 742, word: "prejudice", jp: "女性に対する偏見", en: "prejudice against women", highlightWord: "prejudice" },
            { id: 743, word: "strain", jp: "心臓に負担をかける", en: "put a strain on the heart", highlightWord: "strain" },
            { id: 744, word: "trap", jp: "わなにはまる", en: "fall into a trap", highlightWord: "trap" },
            { id: 745, word: "temper", jp: "すぐかっとなる気性である", en: "have a quick temper", highlightWord: "temper" },
            { id: 746, word: "slave", jp: "黒人の奴隷", en: "a black slave", highlightWord: "slave" },
            { id: 747, word: "wound", jp: "ナイフの傷", en: "a knife wound", highlightWord: "wound" },
            { id: 748, word: "divorce", jp: "離婚率の増加", en: "an increase in the divorce rate", highlightWord: "divorce" },
            { id: 749, word: "tune", jp: "その曲の美しさ", en: "the beauty of the tune", highlightWord: "tune" },
            { id: 750, word: "height", jp: "夏真っ盛りだ", en: "Summer is at its height.", highlightWord: "height" },
            { id: 751, word: "faculty", jp: "理学部", en: "the science faculty", highlightWord: "faculty" },
            { id: 752, word: "span", jp: "平均寿命", en: "the average life span", highlightWord: "span" },
            { id: 753, word: "dimension", jp: "科学の道徳的側面", en: "the moral dimension of science", highlightWord: "dimension" },
            { id: 754, word: "version", jp: "そのソフトの最新版", en: "the latest version of the software", highlightWord: "version" },
            { id: 755, word: "parallel", jp: "歴史上匹敵するものがない", en: "have no parallel in history", highlightWord: "parallel" },
            { id: 756, word: "horizon", jp: "地平線に昇る月", en: "the moon rising on the horizon", highlightWord: "horizon" },
            { id: 757, word: "acquaintance", jp: "友人と知人", en: "friends and acquaintances", highlightWord: "acquaintances" },
            { id: 758, word: "burden", jp: "社会の重荷になる", en: "become a burden on society", highlightWord: "burden" },
            { id: 759, word: "basis", jp: "彼の理論の科学的根拠", en: "the scientific basis of his theory", highlightWord: "basis" },
            { id: 760, word: "poison", jp: "毒ガス", en: "poison gas", highlightWord: "poison" },
            { id: 761, word: "constitution", jp: "日本国憲法", en: "the Constitution of Japan", highlightWord: "Constitution" },
            { id: 762, word: "administration", jp: "企業の経営", en: "business administration", highlightWord: "administration" },
            { id: 763, word: "charm", jp: "魅力にあふれた都市", en: "a city full of charm", highlightWord: "charm" },
            { id: 764, word: "organ", jp: "感覚器官", en: "sense organs", highlightWord: "organs" },
            { id: 765, word: "prey", jp: "ライオンのえじき", en: "the prey of the lion", highlightWord: "prey" },
            { id: 766, word: "venture", jp: "台湾との共同事業", en: "a joint venture with Taiwan", highlightWord: "venture" },
            { id: 767, word: "mission", jp: "危険な任務を果たす", en: "carry out a dangerous mission", highlightWord: "mission" },
            { id: 768, word: "inquiry", jp: "事故に関する調査", en: "an inquiry into the accident", highlightWord: "inquiry" },
            { id: 769, word: "award", jp: "アカデミー最優秀作品賞", en: "the Academy Award for Best Picture", highlightWord: "Award" },
            { id: 770, word: "strip", jp: "長い紙切れ", en: "a long strip of paper", highlightWord: "strip" },
            { id: 771, word: "distress", jp: "経済的苦難におちいる", en: "be in economic distress", highlightWord: "distress" },
            { id: 772, word: "circulation", jp: "血液の循環を高める", en: "increase blood circulation", highlightWord: "circulation" },
            { id: 773, word: "shade", jp: "ビールを日陰に置く", en: "keep the beer in the shade", highlightWord: "shade" },
            { id: 774, word: "stereotype", jp: "アメリカ人に関する型にはまったイメージ", en: "a stereotype of Americans", highlightWord: "stereotype" },
            { id: 775, word: "client", jp: "弁護士とその依頼人", en: "a lawyer and his client", highlightWord: "client" },
            { id: 776, word: "output", jp: "その工場の生産高", en: "the factory's output", highlightWord: "output" },
            { id: 777, word: "lord", jp: "神をたたえる", en: "praise the Lord", highlightWord: "Lord" },
            { id: 778, word: "convention", jp: "社会の慣習に従う", en: "follow social conventions", highlightWord: "conventions" },
            { id: 779, word: "mine", jp: "金鉱を発見する", en: "discover a gold mine", highlightWord: "mine" },
            { id: 780, word: "craft", jp: "日本の伝統工芸", en: "a traditional Japanese craft", highlightWord: "craft" },
            { id: 781, word: "core", jp: "問題の核心", en: "the core of the problem", highlightWord: "core" },
            { id: 782, word: "stroke", jp: "脳卒中になる", en: "have a stroke", highlightWord: "stroke" },
            { id: 783, word: "frontier", jp: "アメリカ最後の辺境", en: "America's last frontier", highlightWord: "frontier" },
            { id: 784, word: "peer", jp: "彼は同僚に人気だ", en: "He's popular with his peers.", highlightWord: "peers" },
            { id: 785, word: "vessel", jp: "血管", en: "blood vessels", highlightWord: "vessels" },
            { id: 786, word: "disability", jp: "障害を持つ人々", en: "people with disabilities", highlightWord: "disabilities" },
            { id: 787, word: "gravity", jp: "宇宙の無重力状態", en: "zero gravity in space", highlightWord: "gravity" },
            { id: 788, word: "ethic", jp: "医学の倫理の問題", en: "a question of medical ethics", highlightWord: "ethics" },
            { id: 789, word: "terminal", jp: "鉄道の終点", en: "a railroad terminal", highlightWord: "terminal" },
            { id: 790, word: "tide", jp: "潮流に逆らって泳ぐ", en: "swim against the tide", highlightWord: "tide" },
            { id: 791, word: "abuse", jp: "児童虐待", en: "child abuse", highlightWord: "abuse" },
            { id: 792, word: "guilty", jp: "彼を捨てたことに罪の意識を感じる", en: "feel guilty about leaving him", highlightWord: "guilty" },
            { id: 793, word: "vital", jp: "人の健康にきわめて重要だ", en: "be vital to human health", highlightWord: "vital" },
            { id: 794, word: "fellow", jp: "彼の仕事仲間", en: "his fellow workers", highlightWord: "fellow" },
            { id: 795, word: "contemporary", jp: "現代の日本社会", en: "contemporary Japanese society", highlightWord: "contemporary" },
            { id: 796, word: "annual", jp: "彼の年収", en: "his annual income", highlightWord: "annual" },
            { id: 797, word: "accustomed", jp: "車の運転に慣れる", en: "become accustomed to driving", highlightWord: "accustomed" },
            { id: 798, word: "steady", jp: "着実な経済成長", en: "steady economic growth", highlightWord: "steady" },
            { id: 799, word: "dull", jp: "とても退屈な仕事", en: "very dull work", highlightWord: "dull" },
            { id: 800, word: "keen", jp: "私は彼と話をしたい", en: "I'm keen to talk to him.", highlightWord: "keen" },
            { id: 801, word: "loose", jp: "ゆったりとした服を着る", en: "wear loose clothes", highlightWord: "loose" },
            { id: 802, word: "delicate", jp: "自然界の微妙なバランス", en: "the delicate balance of nature", highlightWord: "delicate" },
            { id: 803, word: "internal", jp: "内科", en: "internal medicine", highlightWord: "internal" },
            { id: 804, word: "casual", jp: "気楽な服装をする", en: "wear casual clothes", highlightWord: "casual" },
            { id: 805, word: "mature", jp: "成熟した大人", en: "mature adults", highlightWord: "mature" },
            { id: 806, word: "concrete", jp: "具体的な例をあげる", en: "give a concrete example", highlightWord: "concrete" },
            { id: 807, word: "awful", jp: "なんてひどい!", en: "How awful!", highlightWord: "awful" },
            { id: 808, word: "exhausted", jp: "過労で疲れ切っている", en: "be exhausted from overwork", highlightWord: "exhausted" },
            { id: 809, word: "overall", jp: "全体的な計画の一部", en: "part of an overall plan", highlightWord: "overall" },
            { id: 810, word: "tight", jp: "きついジーンズ", en: "tight jeans", highlightWord: "tight" },
            { id: 811, word: "prime", jp: "主要な原因", en: "the prime cause", highlightWord: "prime" },
            { id: 812, word: "genuine", jp: "科学に対する真の関心", en: "a genuine interest in science", highlightWord: "genuine" },
            { id: 813, word: "modest", jp: "控えめな服装", en: "a modest dress", highlightWord: "modest" },
            { id: 814, word: "intimate", jp: "親密な関係", en: "an intimate relationship", highlightWord: "intimate" },
            { id: 815, word: "minimum", jp: "最小の努力", en: "minimum effort", highlightWord: "minimum" },
            { id: 816, word: "sophisticated", jp: "高度なコンピュータ技術", en: "sophisticated computer technology", highlightWord: "sophisticated" },
            { id: 817, word: "latter", jp: "犬と猫を飼っているが、後者の方が大きい", en: "I have a dog and a cat. The latter is bigger.", highlightWord: "latter" },
            { id: 818, word: "bitter", jp: "苦い経験", en: "a bitter experience", highlightWord: "bitter" },
            { id: 819, word: "peculiar", jp: "英語特有の表現", en: "expressions peculiar to English", highlightWord: "peculiar" },
            { id: 820, word: "passive", jp: "消極的な態度", en: "a passive attitude", highlightWord: "passive" },
            { id: 821, word: "ethnic", jp: "異なる民族集団", en: "different ethnic groups", highlightWord: "ethnic" },
            { id: 822, word: "noble", jp: "高貴な生まれの人", en: "a person of noble birth", highlightWord: "noble" },
            { id: 823, word: "vain", jp: "むだな努力をする", en: "make a vain effort", highlightWord: "vain" },
            { id: 824, word: "innocent", jp: "罪の無い人々を責める", en: "blame innocent people", highlightWord: "innocent" },
            { id: 825, word: "underlying", jp: "根本的な原因", en: "the underlying cause", highlightWord: "underlying" },
            { id: 826, word: "alien", jp: "外来種", en: "an alien species", highlightWord: "alien" },
            { id: 827, word: "relevant", jp: "その問題に関係がある", en: "be relevant to the question", highlightWord: "relevant" },
            { id: 828, word: "inclined", jp: "彼の言葉を信じたい気がする", en: "I am inclined to believe him.", highlightWord: "inclined" },
            { id: 829, word: "awkward", jp: "気まずい沈黙", en: "an awkward silence", highlightWord: "awkward" },
            { id: 830, word: "brilliant", jp: "それはすばらしいアイディアだ!", en: "That's a brilliant idea!", highlightWord: "brilliant" },
            { id: 831, word: "desperate", jp: "必死の試み", en: "a desperate attempt", highlightWord: "desperate" },
            { id: 832, word: "refreshing", jp: "さわやかな飲み物", en: "a refreshing drink", highlightWord: "refreshing" },
            { id: 833, word: "thrilled", jp: "君の声が聞けてとてもうれしい", en: "I'm thrilled to hear your voice.", highlightWord: "thrilled" },
            { id: 834, word: "inner", jp: "彼女の内なる自分", en: "her inner self", highlightWord: "inner" },
            { id: 835, word: "consistent", jp: "理論と一致する", en: "be consistent with the theory", highlightWord: "consistent" },
            { id: 836, word: "plain", jp: "平易な英語で書かれている", en: "be written in plain English", highlightWord: "plain" },
            { id: 837, word: "vivid", jp: "鮮やかな思い出がある", en: "have vivid memories", highlightWord: "vivid" },
            { id: 838, word: "miserable", jp: "惨めな生活", en: "a miserable life", highlightWord: "miserable" },
            { id: 839, word: "substantial", jp: "相当な数の人々", en: "a substantial number of people", highlightWord: "substantial" },
            { id: 840, word: "fond", jp: "彼女は読書が大好きだ", en: "She is very fond of reading.", highlightWord: "fond" },
            { id: 841, word: "false", jp: "正しいかまちがいか", en: "True or false?", highlightWord: "false" },
            { id: 842, word: "lazy", jp: "怠惰な学生", en: "a lazy student", highlightWord: "lazy" },
            { id: 843, word: "precisely", jp: "ちょうど正午に", en: "precisely at noon", highlightWord: "precisely" },
            { id: 844, word: "meanwhile", jp: "彼女は料理をしていた。その間私は酒を飲んでいた", en: "She was cooking. Meanwhile, I was drinking.", highlightWord: "Meanwhile" },
            { id: 845, word: "altogether", jp: "完全に消滅する", en: "disappear altogether", highlightWord: "altogether" },
            { id: 846, word: "lately", jp: "最近彼に会いましたか", en: "Have you seen him lately?", highlightWord: "lately" },
            { id: 847, word: "barely", jp: "かろうじて戦争を生き延びる", en: "barely survive the war", highlightWord: "barely" },
            { id: 848, word: "scarcely", jp: "ほとんど信じられなかった", en: "I could scarcely believe it.", highlightWord: "scarcely" },
            { id: 849, word: "accordingly", jp: "君は大人なのだからそれ相応に行動しなさい", en: "You're an adult, so act accordingly.", highlightWord: "accordingly" },
            { id: 850, word: "deliberately", jp: "彼をわざと無視する", en: "deliberately ignore him", highlightWord: "deliberately" },
            { id: 851, word: "beneath", jp: "水面下で", en: "beneath the surface of the water", highlightWord: "beneath" },
            { id: 852, word: "whereas", jp: "イギリス人は「リフト」と言うが、アメリカ人は「エレベータ」と言う", en: "The British say “lift,” whereas Americans say “elevator.”", highlightWord: "whereas" },
            { id: 853, word: "declare", jp: "イギリスからの独立を宣言する", en: "declare independence from Britain", highlightWord: "declare" },
            { id: 854, word: "alter", jp: "行動パターンを変える", en: "alter the pattern of behavior", highlightWord: "alter" },
            { id: 855, word: "arise", jp: "不注意から問題が生じる", en: "Problems arise from carelessness.", highlightWord: "arise" },
            { id: 856, word: "transform", jp: "食べ物をエネルギーに変える", en: "transform food into energy", highlightWord: "transform" },
            { id: 857, word: "defeat", jp: "チャンピオンを打ち負かす", en: "defeat the champion", highlightWord: "defeat" },
            { id: 858, word: "investigate", jp: "失敗の原因を調査する", en: "investigate the cause of the failure", highlightWord: "investigate" },
            { id: 859, word: "distinguish", jp: "うそと真実を見分ける", en: "distinguish a lie from the truth", highlightWord: "distinguish" },
            { id: 860, word: "bury", jp: "宝物を埋める", en: "bury treasure", highlightWord: "bury" },
            { id: 861, word: "cope", jp: "問題にうまく対処する", en: "cope with problems", highlightWord: "cope" },
            { id: 862, word: "occur", jp: "この問題はしばしば起こる", en: "This problem often occurs.", highlightWord: "occurs" },
            { id: 863, word: "accomplish", jp: "困難な仕事をやりとげる", en: "accomplish the difficult task", highlightWord: "accomplish" },
            { id: 864, word: "hesitate", jp: "質問するのをためらうな", en: "Don’t hesitate to ask questions.", highlightWord: "hesitate" },
            { id: 865, word: "endure", jp: "ひどい苦痛に耐える", en: "endure great pain", highlightWord: "endure" },
            { id: 866, word: "conclude", jp: "彼は大丈夫だと結論づける", en: "conclude that he is OK", highlightWord: "conclude" },
            { id: 867, word: "guarantee", jp: "君の成功を保証する", en: "guarantee your success", highlightWord: "guarantee" },
            { id: 868, word: "dominate", jp: "世界経済を支配する", en: "dominate the world economy", highlightWord: "dominate" },
            { id: 869, word: "confirm", jp: "ダーウィンの理論を裏づける", en: "confirm Darwin’s theory", highlightWord: "confirm" },
            { id: 870, word: "greet", jp: "笑顔で人にあいさつする", en: "greet people with a smile", highlightWord: "greet" },
            { id: 871, word: "entertain", jp: "観客を楽しませる", en: "entertain the audience", highlightWord: "entertain" },
            { id: 872, word: "defend", jp: "攻撃から自分たちを守る", en: "defend ourselves against attack", highlightWord: "defend" },
            { id: 873, word: "forbid", jp: "彼の外出を禁じる", en: "forbid him to go out", highlightWord: "forbid" },
            { id: 874, word: "broadcast", jp: "生でコンサートを放送する", en: "broadcast the concert live", highlightWord: "broadcast" },
            { id: 875, word: "sacrifice", jp: "愛のためすべてを犠牲にする", en: "sacrifice everything for love", highlightWord: "sacrifice" },
            { id: 876, word: "punish", jp: "その罪で彼を罰する", en: "punish him for the crime", highlightWord: "punish" },
            { id: 877, word: "glance", jp: "時計をちらりと見る", en: "glance at the clock", highlightWord: "glance" },
            { id: 878, word: "retain", jp: "世界タイトルを保持する", en: "retain the world title", highlightWord: "retain" },
            { id: 879, word: "calculate", jp: "コストを計算する", en: "calculate the cost", highlightWord: "calculate" },
            { id: 880, word: "sink", jp: "沈む船から逃げる", en: "leave a sinking ship", highlightWord: "sinking" },
            { id: 881, word: "rescue", jp: "火事で人を救助する", en: "rescue a man from a fire", highlightWord: "rescue" },
            { id: 882, word: "beg", jp: "彼に帰って来てと乞う", en: "beg him to come back", highlightWord: "beg" },
            { id: 883, word: "define", jp: "1日を24時間と定義する", en: "define a day as twenty-four hours", highlightWord: "define" },
            { id: 884, word: "deceive", jp: "人をだますのは簡単だ", en: "It is easy to deceive people.", highlightWord: "deceive" },
            { id: 885, word: "convey", jp: "情報を伝える", en: "convey information", highlightWord: "convey" },
            { id: 886, word: "sustain", jp: "生命を維持するためのエネルギー", en: "energy to sustain life", highlightWord: "sustain" },
            { id: 887, word: "purchase", jp: "その土地を購入する", en: "purchase the land", highlightWord: "purchase" },
            { id: 888, word: "fade", jp: "戦争の記憶が薄れる", en: "Memories of the war fade away.", highlightWord: "fade" },
            { id: 889, word: "regulate", jp: "交通を規制する", en: "regulate traffic", highlightWord: "regulate" },
            { id: 890, word: "distribute", jp: "平等に食料を分配する", en: "distribute food equally", highlightWord: "distribute" },
            { id: 891, word: "enhance", jp: "生活の質を向上させる", en: "enhance the quality of life", highlightWord: "enhance" },
            { id: 892, word: "chat", jp: "友達とおしゃべりする", en: "chat with friends", highlightWord: "chat" },
            { id: 893, word: "exceed", jp: "需要が供給を超える", en: "Demand exceeds supply.", highlightWord: "exceeds" },
            { id: 894, word: "wipe", jp: "テーブルをふく", en: "wipe the table", highlightWord: "wipe" },
            { id: 895, word: "cooperate", jp: "お互いに協力する", en: "cooperate with each other", highlightWord: "cooperate" },
            { id: 896, word: "inherit", jp: "親から遺伝子を受け継ぐ", en: "inherit genes from our parents", highlightWord: "inherit" },
            { id: 897, word: "unite", jp: "アラブ世界を団結させる", en: "unite the Arab world", highlightWord: "unite" },
            { id: 898, word: "leap", jp: "跳ぶ前によく見よ", en: "Look before you leap.", highlightWord: "leap" },
            { id: 899, word: "exaggerate", jp: "魚の大きさを誇張する", en: "exaggerate the size of the fish", highlightWord: "exaggerate" },
            { id: 900, word: "conquer", jp: "世界を征服する", en: "conquer the world", highlightWord: "conquer" },
            { id: 901, word: "melt", jp: "雪は間もなく溶けるだろう", en: "The snow will melt soon.", highlightWord: "melt" },
            { id: 902, word: "invade", jp: "ポーランドに侵入する", en: "invade Poland", highlightWord: "invade" },
            { id: 903, word: "modify", jp: "計画を修正する", en: "modify the plan", highlightWord: "modify" },
            { id: 904, word: "scatter", jp: "床におもちゃをばらまく", en: "scatter toys on the floor", highlightWord: "scatter" },
            { id: 905, word: "undergo", jp: "大きな変化を経験する", en: "undergo great changes", highlightWord: "undergo" },
            { id: 906, word: "evaluate", jp: "オンライン情報を評価する", en: "evaluate online information", highlightWord: "evaluate" },
            { id: 907, word: "bend", jp: "カンを拾おうと身をかがめる", en: "bend down to pick up the can", highlightWord: "bend" },
            { id: 908, word: "derive", jp: "その単語はラテン語に由来する", en: "The word derives from Latin.", highlightWord: "derives" },
            { id: 909, word: "scream", jp: "助けを求め悲鳴をあげる少女", en: "a girl screaming for help", highlightWord: "screaming" },
            { id: 910, word: "gaze", jp: "星を見つめる", en: "gaze at the stars", highlightWord: "gaze" },
            { id: 911, word: "pray", jp: "病気の子供のために祈る", en: "pray for a sick child", highlightWord: "pray" },
            { id: 912, word: "polish", jp: "靴を磨く", en: "polish the shoes", highlightWord: "polish" },
            { id: 913, word: "classify", jp: "人間を動物として分類する", en: "classify man as an animal", highlightWord: "classify" },
            { id: 914, word: "assert", jp: "それは不可能だと主張する", en: "assert that it is impossible", highlightWord: "assert" },
            { id: 915, word: "grab", jp: "彼の腕をつかむ", en: "grab him by the arm", highlightWord: "grab" },
            { id: 916, word: "fold", jp: "紙を折りたたむ", en: "fold a piece of paper", highlightWord: "fold" },
            { id: 917, word: "sweep", jp: "床を掃く", en: "sweep the floor", highlightWord: "sweep" },
            { id: 918, word: "whisper", jp: "彼女の耳にささやく", en: "whisper in her ear", highlightWord: "whisper" },
            { id: 919, word: "imitate", jp: "人間の行動をまねる", en: "imitate human behavior", highlightWord: "imitate" },
            { id: 920, word: "stare", jp: "立ち止まって彼女をじっと見る", en: "stop and stare at her", highlightWord: "stare" },
            { id: 921, word: "emphasize", jp: "健康の大切さを強調する", en: "emphasize the importance of health", highlightWord: "emphasize" },
            { id: 922, word: "rid", jp: "ストレスを取り除く", en: "get rid of stress", highlightWord: "rid" },
            { id: 923, word: "pour", jp: "グラスにワインを注ぐ", en: "pour wine into the glass", highlightWord: "pour" },
            { id: 924, word: "vanish", jp: "視界から消える", en: "vanish from sight", highlightWord: "vanish" },
            { id: 925, word: "restore", jp: "古い建物を修復する", en: "restore the old building", highlightWord: "restore" },
            { id: 926, word: "deserve", jp: "罰を受けて当然だ", en: "deserve to be punished", highlightWord: "deserve" },
            { id: 927, word: "laboratory", jp: "宇宙科学研究所", en: "a space science laboratory", highlightWord: "laboratory" },
            { id: 928, word: "conference", jp: "国際会議", en: "an international conference", highlightWord: "conference" },
            { id: 929, word: "continent", jp: "アメリカ大陸を横断する", en: "cross the American continent", highlightWord: "continent" },
            { id: 930, word: "insurance", jp: "国民健康保険", en: "national health insurance", highlightWord: "insurance" },
            { id: 931, word: "crew", jp: "スペースシャトルの乗組員たち", en: "the crew of the space shuttle", highlightWord: "crew" },
            { id: 932, word: "poverty", jp: "貧乏な生活をする", en: "live in poverty", highlightWord: "poverty" },
            { id: 933, word: "shortage", jp: "水不足", en: "water shortage", highlightWord: "shortage" },
            { id: 934, word: "affair", jp: "国際情勢", en: "international affairs", highlightWord: "affairs" },
            { id: 935, word: "exception", jp: "その規則の唯一の例外", en: "the only exception to the rule", highlightWord: "exception" },
            { id: 936, word: "wage", jp: "安い賃金で働く", en: "work for low wages", highlightWord: "wages" },
            { id: 937, word: "wisdom", jp: "知識と知恵", en: "knowledge and wisdom", highlightWord: "wisdom" },
            { id: 938, word: "tax", jp: "その土地にかかる税金を払う", en: "pay taxes on the land", highlightWord: "taxes" },
            { id: 939, word: "evolution", jp: "人類の進化", en: "human evolution", highlightWord: "evolution" },
            { id: 940, word: "barrier", jp: "言葉の壁", en: "the language barrier", highlightWord: "barrier" },
            { id: 941, word: "category", jp: "同じ範ちゅうに属する", en: "fall into the same category", highlightWord: "category" },
            { id: 942, word: "unit", jp: "社会の単位としての家族", en: "the family as a social unit", highlightWord: "unit" },
            { id: 943, word: "reputation", jp: "そのレストランの評判", en: "the restaurant’s reputation", highlightWord: "reputation" },
            { id: 944, word: "virtue", jp: "勤勉の美徳", en: "the virtue of hard work", highlightWord: "virtue" },
            { id: 945, word: "courage", jp: "真実を話す勇気を持つ", en: "have the courage to tell the truth", highlightWord: "courage" },
            { id: 946, word: "sympathy", jp: "犠牲者に同情する", en: "feel sympathy for the victim", highlightWord: "sympathy" },
            { id: 947, word: "union", jp: "労働組合", en: "a labor union", highlightWord: "union" },
            { id: 948, word: "civilization", jp: "西洋文明", en: "Western civilization", highlightWord: "civilization" },
            { id: 949, word: "volume", jp: "蔵書1万冊の図書館", en: "a 10,000-volume library", highlightWord: "volume" },
            { id: 950, word: "blossom", jp: "サクラの花", en: "cherry blossoms", highlightWord: "blossoms" },
            { id: 951, word: "era", jp: "新しい時代の始まり", en: "the beginning of a new era", highlightWord: "era" },
            { id: 952, word: "dispute", jp: "国際紛争を解決する", en: "settle international disputes", highlightWord: "disputes" },
            { id: 953, word: "tourism", jp: "日本の観光産業", en: "the tourism industry in Japan", highlightWord: "tourism" },
            { id: 954, word: "mankind", jp: "人類の歴史", en: "the history of mankind", highlightWord: "mankind" },
            { id: 955, word: "murder", jp: "大量殺人", en: "mass murder", highlightWord: "murder" },
            { id: 956, word: "landscape", jp: "風景画", en: "landscape painting", highlightWord: "landscape" },
            { id: 957, word: "destination", jp: "最終目的地に着く", en: "reach the final destination", highlightWord: "destination" },
            { id: 958, word: "tale", jp: "おとぎ話をする", en: "tell a fairy tale", highlightWord: "tale" },
            { id: 959, word: "reform", jp: "政治改革", en: "political reform", highlightWord: "reform" },
            { id: 960, word: "muscle", jp: "筋肉と骨", en: "muscles and bones", highlightWord: "muscles" },
            { id: 961, word: "prospect", jp: "将来の見通し", en: "future prospects", highlightWord: "prospects" },
            { id: 962, word: "corporation", jp: "大企業を経営する", en: "run a large corporation", highlightWord: "corporation" },
            { id: 963, word: "colony", jp: "元イギリスの植民地", en: "a former British colony", highlightWord: "colony" },
            { id: 964, word: "quarrel", jp: "妻との口論", en: "a quarrel with my wife", highlightWord: "quarrel" },
            { id: 965, word: "profession", jp: "知的職業", en: "an intellectual profession", highlightWord: "profession" },
            { id: 966, word: "aspect", jp: "日本文化のユニークな側面", en: "unique aspects of Japanese culture", highlightWord: "aspects" },
            { id: 967, word: "pause", jp: "3分間の休止", en: "a three-minute pause", highlightWord: "pause" },
            { id: 968, word: "conflict", jp: "その両者間の対立", en: "the conflict between the two sides", highlightWord: "conflict" },
            { id: 969, word: "privilege", jp: "白人の特権", en: "white privilege", highlightWord: "privilege" },
            { id: 970, word: "prosperity", jp: "経済的繁栄", en: "economic prosperity", highlightWord: "prosperity" },
            { id: 971, word: "genius", jp: "音楽の天才", en: "a musical genius", highlightWord: "genius" },
            { id: 972, word: "seed", jp: "カボチャの種をまく", en: "plant pumpkin seeds", highlightWord: "seeds" },
            { id: 973, word: "symptom", jp: "カゼの症状", en: "symptoms of a cold", highlightWord: "symptoms" },
            { id: 974, word: "merit", jp: "彼の最大の長所", en: "his greatest merit", highlightWord: "merit" },
            { id: 975, word: "layer", jp: "オゾン層を破壊する", en: "destroy the ozone layer", highlightWord: "layer" },
            { id: 976, word: "clue", jp: "その謎を解く手がかり", en: "a clue to the mystery", highlightWord: "clue" },
            { id: 977, word: "circumstance", jp: "いかなる状況においても", en: "under any circumstances", highlightWord: "circumstances" },
            { id: 978, word: "district", jp: "その都市の商業地区", en: "the city’s business district", highlightWord: "district" },
            { id: 979, word: "prison", jp: "刑務所で2年過ごす", en: "spend two years in prison", highlightWord: "prison" },
            { id: 980, word: "companion", jp: "私の旅行仲間", en: "my traveling companion", highlightWord: "companion" },
            { id: 981, word: "executive", jp: "最高経営責任者(CEO)", en: "chief executive officer", highlightWord: "executive" },
            { id: 982, word: "justice", jp: "強い正義感", en: "a strong sense of justice", highlightWord: "justice" },
            { id: 983, word: "procedure", jp: "チェックインの手続き", en: "the check-in procedure", highlightWord: "procedure" },
            { id: 984, word: "ray", jp: "太陽光線", en: "the sun’s rays", highlightWord: "rays" },
            { id: 985, word: "heaven", jp: "天国に昇る", en: "go to heaven", highlightWord: "heaven" },
            { id: 986, word: "luxury", jp: "ぜいたくな生活を送る", en: "lead a life of luxury", highlightWord: "luxury" },
            { id: 987, word: "oxygen", jp: "空気中の酸素", en: "oxygen in the air", highlightWord: "oxygen" },
            { id: 988, word: "fund", jp: "資金不足", en: "lack of funds", highlightWord: "funds" },
            { id: 989, word: "theme", jp: "その本の主題", en: "the theme of the book", highlightWord: "theme" },
            { id: 990, word: "boundary", jp: "二国間の境界", en: "the boundary between two countries", highlightWord: "boundary" },
            { id: 991, word: "ambition", jp: "作家になりたいという彼の熱望", en: "his ambition to be a writer", highlightWord: "ambition" },
            { id: 992, word: "forecast", jp: "天気予報", en: "the weather forecast", highlightWord: "forecast" },
            { id: 993, word: "psychology", jp: "社会心理学を研究する", en: "study social psychology", highlightWord: "psychology" },
            { id: 994, word: "labor", jp: "重労働を行う", en: "do hard labor", highlightWord: "labor" },
            { id: 995, word: "committee", jp: "国際オリンピック委員会(IOC)", en: "the International Olympic Committee", highlightWord: "Committee" },
            { id: 996, word: "physician", jp: "その病院の医者", en: "a physician at the hospital", highlightWord: "physician" },
            { id: 997, word: "philosophy", jp: "彼の人生哲学", en: "his philosophy of life", highlightWord: "philosophy" },
            { id: 998, word: "affection", jp: "動物への深い愛情", en: "a deep affection for animals", highlightWord: "affection" },
            { id: 999, word: "candidate", jp: "大統領候補", en: "a candidate for President", highlightWord: "candidate" },
            { id: 1000, word: "bomb", jp: "原子爆弾", en: "an atomic bomb", highlightWord: "bomb" },
            { id: 1001, word: "priority", jp: "安全を最優先する", en: "give top priority to safety", highlightWord: "priority" },
            { id: 1002, word: "obstacle", jp: "コミュニケーションの障害", en: "an obstacle to communication", highlightWord: "obstacle" },
            { id: 1003, word: "appetite", jp: "食欲がない", en: "have no appetite", highlightWord: "appetite" },
            { id: 1004, word: "tension", jp: "緊張を緩和する", en: "relieve tension", highlightWord: "tension" },
            { id: 1005, word: "tribe", jp: "アメリカ先住民の部族", en: "a Native American tribe", highlightWord: "tribe" },
            { id: 1006, word: "defense", jp: "防衛予算を削減する", en: "cut the defense budget", highlightWord: "defense" },
            { id: 1007, word: "campaign", jp: "観光を促進する運動", en: "the campaign to promote tourism", highlightWord: "campaign" },
            { id: 1008, word: "sorrow", jp: "喜びと悲しみ", en: "joy and sorrow", highlightWord: "sorrow" },
            { id: 1009, word: "satellite", jp: "通信衛星", en: "a communications satellite", highlightWord: "satellite" },
            { id: 1010, word: "insight", jp: "人生に対する深い洞察", en: "a deep insight into life", highlightWord: "insight" },
            { id: 1011, word: "cough", jp: "ひどいせきが出る", en: "have a bad cough", highlightWord: "cough" },
            { id: 1012, word: "fate", jp: "世界の運命を決定する", en: "decide the fate of the world", highlightWord: "fate" },
            { id: 1013, word: "scheme", jp: "パイロットの訓練計画", en: "a training scheme for pilots", highlightWord: "scheme" },
            { id: 1014, word: "insult", jp: "女性に対する侮辱", en: "an insult to women", highlightWord: "insult" },
            { id: 1015, word: "inhabitant", jp: "その国の住民", en: "the inhabitants of the country", highlightWord: "inhabitants" },
            { id: 1016, word: "fuel", jp: "化石燃料を燃やす", en: "burn fossil fuels", highlightWord: "fuels" },
            { id: 1017, word: "motive", jp: "犯罪の動機", en: "the motive for the crime", highlightWord: "motive" },
            { id: 1018, word: "instinct", jp: "人間の闘争本能", en: "human instinct to fight", highlightWord: "instinct" },
            { id: 1019, word: "legend", jp: "ロビン・フッドの伝説", en: "the legend of Robin Hood", highlightWord: "legend" },
            { id: 1020, word: "empire", jp: "ローマ帝国", en: "the Roman Empire", highlightWord: "Empire" },
            { id: 1021, word: "suburb", jp: "ロンドンの郊外に住む", en: "live in the suburbs of London", highlightWord: "suburbs" },
            { id: 1022, word: "architecture", jp: "近代建築を学ぶ", en: "study modern architecture", highlightWord: "architecture" },
            { id: 1023, word: "passion", jp: "愛と情熱", en: "love and passion", highlightWord: "passion" },
            { id: 1024, word: "treatment", jp: "がんの治療", en: "the treatment of cancer", highlightWord: "treatment" },
            { id: 1025, word: "logic", jp: "彼を論理で説得する", en: "persuade him with logic", highlightWord: "logic" },
            { id: 1026, word: "dozen", jp: "2ダースの卵", en: "two dozen eggs", highlightWord: "dozen" },
            { id: 1027, word: "harvest", jp: "米の豊かな収穫", en: "a good harvest of rice", highlightWord: "harvest" },
            { id: 1028, word: "ingredient", jp: "ケーキの材料", en: "the ingredients of the cake", highlightWord: "ingredients" },
            { id: 1029, word: "hypothesis", jp: "仮説を検証する", en: "test the hypothesis", highlightWord: "hypothesis" },
            { id: 1030, word: "voyage", jp: "コロンブスの最初の航海", en: "the first voyage of Columbus", highlightWord: "voyage" },
            { id: 1031, word: "editor", jp: "ファッション雑誌の編集長", en: "the editor of a fashion magazine", highlightWord: "editor" },
            { id: 1032, word: "option", jp: "選択の自由がない", en: "have no option", highlightWord: "option" },
            { id: 1033, word: "hemisphere", jp: "南半球", en: "the southern hemisphere", highlightWord: "hemisphere" },
            { id: 1034, word: "mechanism", jp: "時計の仕組み", en: "the mechanism of a clock", highlightWord: "mechanism" },
            { id: 1035, word: "anthropologist", jp: "人類学者は人間を研究する", en: "Anthropologists study people.", highlightWord: "Anthropologists" },
            { id: 1036, word: "tragedy", jp: "ギリシャ悲劇", en: "Greek tragedy", highlightWord: "tragedy" },
            { id: 1037, word: "antibiotic", jp: "抗生物質に対する耐性", en: "resistance to antibiotics", highlightWord: "antibiotics" },
            { id: 1038, word: "fare", jp: "バスの運賃を払う", en: "pay the bus fare", highlightWord: "fare" },
            { id: 1039, word: "debt", jp: "借金を返す", en: "pay the debt", highlightWord: "debt" },
            { id: 1040, word: "curriculum", jp: "高校の教育課程", en: "the high school curriculum", highlightWord: "curriculum" },
            { id: 1041, word: "component", jp: "人体の構成要素", en: "the components of the body", highlightWord: "components" },
            { id: 1042, word: "wheat", jp: "小麦とコーンを植える", en: "plant wheat and corn", highlightWord: "wheat" },
            { id: 1043, word: "usage", jp: "現代英語の語法", en: "modern English usage", highlightWord: "usage" },
            { id: 1044, word: "castle", jp: "砂の城", en: "a sand castle", highlightWord: "castle" },
            { id: 1045, word: "famine", jp: "アフリカのひどい飢饉", en: "a terrible famine in Africa", highlightWord: "famine" },
            { id: 1046, word: "extinction", jp: "絶滅の危機にある動物たち", en: "animals in danger of extinction", highlightWord: "extinction" },
            { id: 1047, word: "purse", jp: "財布からお金を取り出す", en: "take money out of the purse", highlightWord: "purse" },
            { id: 1048, word: "folk", jp: "イギリスの民族音楽", en: "English folk music", highlightWord: "folk" },
            { id: 1049, word: "explosion", jp: "人口爆発", en: "the population explosion", highlightWord: "explosion" },
            { id: 1050, word: "portion", jp: "給料の大部分", en: "a large portion of your salary", highlightWord: "portion" },
            { id: 1051, word: "organism", jp: "海洋生物", en: "marine organisms", highlightWord: "organisms" },
            { id: 1052, word: "merchant", jp: "ヴェニスの商人", en: "The Merchant of Venice", highlightWord: "Merchant" },
            { id: 1053, word: "myth", jp: "古代ギリシャの神話", en: "ancient Greek myths", highlightWord: "myths" },
            { id: 1054, word: "incident", jp: "日常生活の小さな出来事", en: "the small incidents of everyday life", highlightWord: "incidents" },
            { id: 1055, word: "wildlife", jp: "野生生物を保護する", en: "protect wildlife", highlightWord: "wildlife" },
            { id: 1056, word: "congress", jp: "合衆国議会", en: "the United States Congress", highlightWord: "Congress" },
            { id: 1057, word: "bay", jp: "東京湾に浮かぶ船", en: "a boat in Tokyo Bay", highlightWord: "Bay" },
            { id: 1058, word: "penalty", jp: "死刑", en: "the death penalty", highlightWord: "penalty" },
            { id: 1059, word: "heritage", jp: "日本の文化遺産", en: "Japanese cultural heritage", highlightWord: "heritage" },
            { id: 1060, word: "diversity", jp: "アメリカの文化的多様性", en: "American cultural diversity", highlightWord: "diversity" },
            { id: 1061, word: "thumb", jp: "私の左手の親指", en: "the thumb of my left hand", highlightWord: "thumb" },
            { id: 1062, word: "geography", jp: "歴史と地理", en: "history and geography", highlightWord: "geography" },
            { id: 1063, word: "factor", jp: "成功の重要な要因", en: "an important factor in success", highlightWord: "factor" },
            { id: 1064, word: "discrimination", jp: "女性に対する差別", en: "discrimination against women", highlightWord: "discrimination" },
            { id: 1065, word: "virus", jp: "インフルエンザウイルス", en: "the flu virus", highlightWord: "virus" },
            { id: 1066, word: "liberty", jp: "自由の女神像", en: "the Statue of Liberty", highlightWord: "Liberty" },
            { id: 1067, word: "priest", jp: "教会の神父", en: "a priest in the church", highlightWord: "priest" },
            { id: 1068, word: "pioneer", jp: "ロックンロールの先駆者", en: "a rock’n’roll pioneer", highlightWord: "pioneer" },
            { id: 1069, word: "trait", jp: "人格の特徴", en: "personality traits", highlightWord: "traits" },
            { id: 1070, word: "bond", jp: "家族の強いきずな", en: "strong family bonds", highlightWord: "bonds" },
            { id: 1071, word: "grocery", jp: "食料品店に行く", en: "go to the grocery store", highlightWord: "grocery" },
            { id: 1072, word: "secretary", jp: "彼の秘書の机", en: "his secretary’s desk", highlightWord: "secretary’s" },
            { id: 1073, word: "dialect", jp: "地元の方言を話す", en: "speak the local dialect", highlightWord: "dialect" },
            { id: 1074, word: "astronomy", jp: "ガリレオの天文学", en: "Galileo’s astronomy", highlightWord: "astronomy" },
            { id: 1075, word: "youngster", jp: "今日の子供たち", en: "today’s youngsters", highlightWord: "youngsters" },
            { id: 1076, word: "substance", jp: "危険な物質", en: "a dangerous substance", highlightWord: "substance" },
            { id: 1077, word: "finding", jp: "最近の研究による発見", en: "recent research findings", highlightWord: "findings" },
            { id: 1078, word: "strategy", jp: "イギリスの軍事戦略", en: "British military strategy", highlightWord: "strategy" },
            { id: 1079, word: "lung", jp: "彼の心臓と肺", en: "his heart and lungs", highlightWord: "lungs" },
            { id: 1080, word: "beat", jp: "敵を倒す", en: "beat an opponent", highlightWord: "beat" },
            { id: 1081, word: "ritual", jp: "宗教的な儀式", en: "a religious ritual", highlightWord: "ritual" },
            { id: 1082, word: "outcome", jp: "レースの結果", en: "the outcome of the race", highlightWord: "outcome" },
            { id: 1083, word: "conservation", jp: "環境保護団体", en: "conservation groups", highlightWord: "conservation" },
            { id: 1084, word: "mammal", jp: "クジラなどの海の哺乳類", en: "whales and other sea mammals", highlightWord: "mammals" },
            { id: 1085, word: "telescope", jp: "NASAの宇宙望遠鏡", en: "NASA’s space telescope", highlightWord: "telescope" },
            { id: 1086, word: "refugee", jp: "パレスチナの難民キャンプ", en: "refugee camps in Palestine", highlightWord: "refugee" },
            { id: 1087, word: "code", jp: "厳しい服装規則", en: "a strict dress code", highlightWord: "code" },
            { id: 1088, word: "flavor", jp: "新鮮なフルーツの風味", en: "the flavor of fresh fruit", highlightWord: "flavor" },
            { id: 1089, word: "particle", jp: "光の粒子", en: "the particles of light", highlightWord: "particles" },
            { id: 1090, word: "nurse", jp: "24時間看護", en: "24-hour nursing", highlightWord: "nursing" },
            { id: 1091, word: "suicide", jp: "自殺をする", en: "commit suicide", highlightWord: "suicide" },
            { id: 1092, word: "habitat", jp: "クマの自然生息地", en: "the natural habitat of bears", highlightWord: "habitat" },
            { id: 1093, word: "bully", jp: "学校のいじめ", en: "bullying in schools", highlightWord: "bullying" },
            { id: 1094, word: "dinosaur", jp: "恐竜は絶滅した", en: "Dinosaurs died out.", highlightWord: "Dinosaurs" },
            { id: 1095, word: "council", jp: "ニューヨーク市議会", en: "the New York City Council", highlightWord: "Council" },
            { id: 1096, word: "gender", jp: "年齢と性別", en: "age and gender", highlightWord: "gender" },
            { id: 1097, word: "surgery", jp: "心臓切開手術を受ける", en: "have open heart surgery", highlightWord: "surgery" },
            { id: 1098, word: "innovation", jp: "技術革新", en: "technological innovation", highlightWord: "innovation" },
            { id: 1099, word: "protein", jp: "高タンパク質の食べ物", en: "high-protein food", highlightWord: "protein" },
            { id: 1100, word: "nutrition", jp: "十分な睡眠と栄養", en: "enough sleep and nutrition", highlightWord: "nutrition" },
            { id: 1101, word: "disaster", jp: "自然災害に備える", en: "prepare for natural disaster", highlightWord: "disaster" },
            { id: 1102, word: "emission", jp: "温室効果ガスの排出", en: "greenhouse gas emissions", highlightWord: "emissions" },
            { id: 1103, word: "ape", jp: "猿と類人猿", en: "monkeys and apes", highlightWord: "apes" },
            { id: 1104, word: "molecule", jp: "1つのDNA分子", en: "a single DNA molecule", highlightWord: "molecule" },
            { id: 1105, word: "sweat", jp: "汗の臭い", en: "the smell of sweat", highlightWord: "sweat" },
            { id: 1106, word: "transplant", jp: "心臓移植の手術", en: "a heart transplant operation", highlightWord: "transplant" },
            { id: 1107, word: "species", jp: "多くの種の鳥", en: "many species of birds", highlightWord: "species" },
            { id: 1108, word: "tip", jp: "私の指の先", en: "the tip of my finger", highlightWord: "tip" },
            { id: 1109, word: "cattle", jp: "羊と牛を育てる", en: "raise sheep and cattle", highlightWord: "cattle" },
            { id: 1110, word: "density", jp: "高い人口密度", en: "high population density", highlightWord: "density" },
            { id: 1111, word: "concept", jp: "時間の概念", en: "the concept of time", highlightWord: "concept" },
            { id: 1112, word: "pale", jp: "君は青白い顔をしている", en: "You look pale.", highlightWord: "pale" },
            { id: 1113, word: "jewel", jp: "貴重な宝石", en: "precious jewels", highlightWord: "jewels" },
            { id: 1114, word: "loyal", jp: "会社に忠実な労働者", en: "a worker loyal to the company", highlightWord: "loyal" },
            { id: 1115, word: "isolate", jp: "世界から孤立している", en: "be isolated from the world", highlightWord: "isolated" },
            { id: 1116, word: "generous", jp: "気前のよい申し出", en: "a generous offer", highlightWord: "generous" },
            { id: 1117, word: "tropical", jp: "熱帯雨林", en: "tropical rain forests", highlightWord: "tropical" },
            { id: 1118, word: "reluctant", jp: "過去について話したがらない", en: "be reluctant to talk about the past", highlightWord: "reluctant" },
            { id: 1119, word: "vague", jp: "漠然とした不安感", en: "a vague feeling of uneasiness", highlightWord: "vague" },
            { id: 1120, word: "vast", jp: "ロシアの広大な土地", en: "the vast land of Russia", highlightWord: "vast" },
            { id: 1121, word: "numerous", jp: "たくさんの種の鳥", en: "numerous species of birds", highlightWord: "numerous" },
            { id: 1122, word: "rural", jp: "小さな田舎の町に引っ越す", en: "move to a small rural town", highlightWord: "rural" },
            { id: 1123, word: "widespread", jp: "広まっている携帯電話の利用", en: "the widespread use of cell phones", highlightWord: "widespread" },
            { id: 1124, word: "complicated", jp: "複雑な問題", en: "a complicated problem", highlightWord: "complicated" },
            { id: 1125, word: "visible", jp: "目に見える進歩をとげる", en: "make visible progress", highlightWord: "visible" },
            { id: 1126, word: "raw", jp: "生の肉を食べる", en: "eat raw meat", highlightWord: "raw" },
            { id: 1127, word: "remote", jp: "へんぴな村に住む", en: "live in a remote village", highlightWord: "remote" },
            { id: 1128, word: "urgent", jp: "緊急の行動を必要とする", en: "need urgent action", highlightWord: "urgent" },
            { id: 1129, word: "silly", jp: "ばかな冗談を言う", en: "tell silly jokes", highlightWord: "silly" },
            { id: 1130, word: "striking", jp: "いちじるしい対照", en: "a striking contrast", highlightWord: "striking" },
            { id: 1131, word: "adequate", jp: "十分な食料を供給する", en: "provide adequate food", highlightWord: "adequate" },
            { id: 1132, word: "extraordinary", jp: "並はずれた才能の持ち主", en: "a man of extraordinary talent", highlightWord: "extraordinary" },
            { id: 1133, word: "odd", jp: "おかしな2人", en: "the odd couple", highlightWord: "odd" },
            { id: 1134, word: "abstract", jp: "抽象的な概念", en: "an abstract concept", highlightWord: "abstract" },
            { id: 1135, word: "mutual", jp: "相互の理解", en: "mutual understanding", highlightWord: "mutual" },
            { id: 1136, word: "excessive", jp: "過度のアルコール摂取", en: "excessive use of alcohol", highlightWord: "excessive" },
            { id: 1137, word: "ashamed", jp: "自分が恥ずかしい", en: "I’m ashamed of myself.", highlightWord: "ashamed" },
            { id: 1138, word: "tremendous", jp: "とてつもない量のエネルギー", en: "a tremendous amount of energy", highlightWord: "tremendous" },
            { id: 1139, word: "inevitable", jp: "変化は避けられない", en: "Change is inevitable.", highlightWord: "inevitable" },
            { id: 1140, word: "pure", jp: "純金", en: "pure gold", highlightWord: "pure" },
            { id: 1141, word: "stable", jp: "安定した状態", en: "a stable condition", highlightWord: "stable" },
            { id: 1142, word: "indifferent", jp: "政治に無関心だ", en: "be indifferent to politics", highlightWord: "indifferent" },
            { id: 1143, word: "aggressive", jp: "子供の攻撃的な行動", en: "children’s aggressive behavior", highlightWord: "aggressive" },
            { id: 1144, word: "ultimate", jp: "究極の目標", en: "the ultimate goal", highlightWord: "ultimate" },
            { id: 1145, word: "shy", jp: "静かで内気な女の子", en: "a quiet, shy girl", highlightWord: "shy" },
            { id: 1146, word: "solar", jp: "太陽エネルギー", en: "solar energy", highlightWord: "solar" },
            { id: 1147, word: "profound", jp: "深い意味", en: "a profound meaning", highlightWord: "profound" },
            { id: 1148, word: "subtle", jp: "微妙な違い", en: "a subtle difference", highlightWord: "subtle" },
            { id: 1149, word: "conservative", jp: "保守党", en: "the Conservative Party", highlightWord: "Conservative" },
            { id: 1150, word: "brave", jp: "勇敢な若い兵士", en: "a brave young soldier", highlightWord: "brave" },
            { id: 1151, word: "intense", jp: "強烈なプレッシャーを感じる", en: "feel intense pressure", highlightWord: "intense" },
            { id: 1152, word: "alcoholic", jp: "ワインのようなアルコール飲料", en: "alcoholic drinks like wine", highlightWord: "alcoholic" },
            { id: 1153, word: "manual", jp: "手を使う仕事", en: "manual work", highlightWord: "manual" },
            { id: 1154, word: "cruel", jp: "動物に対する残酷な扱い", en: "cruel treatment of animals", highlightWord: "cruel" },
            { id: 1155, word: "rational", jp: "理性的な思考", en: "rational thought", highlightWord: "rational" },
            { id: 1156, word: "initial", jp: "発達の最初の段階", en: "the initial stages of development", highlightWord: "initial" },
            { id: 1157, word: "immune", jp: "人体の免疫機構", en: "the body’s immune system", highlightWord: "immune" },
            { id: 1158, word: "linguistic", jp: "子供の言語能力", en: "the linguistic ability of children", highlightWord: "linguistic" },
            { id: 1159, word: "crucial", jp: "重大な役割を果たす", en: "play a crucial role", highlightWord: "crucial" },
            { id: 1160, word: "verbal", jp: "言葉によるコミュニケーション", en: "verbal communication", highlightWord: "verbal" },
            { id: 1161, word: "optimistic", jp: "将来に関する楽観的な見方", en: "an optimistic view of the future", highlightWord: "optimistic" },
            { id: 1162, word: "flexible", jp: "柔軟な考えを持っている", en: "have flexible thinking", highlightWord: "flexible" },
            { id: 1163, word: "grateful", jp: "君の助けに感謝している", en: "I’m grateful for your help.", highlightWord: "grateful" },
            { id: 1164, word: "lively", jp: "生き生きとした会話", en: "a lively conversation", highlightWord: "lively" },
            { id: 1165, word: "overwhelming", jp: "圧倒的な多数", en: "an overwhelming majority", highlightWord: "overwhelming" },
            { id: 1166, word: "abundant", jp: "豊富な食料供給", en: "an abundant supply of food", highlightWord: "abundant" },
            { id: 1167, word: "selfish", jp: "利己的な態度", en: "a selfish attitude", highlightWord: "selfish" },
            { id: 1168, word: "ugly", jp: "みにくいアヒルの子", en: "an ugly duckling", highlightWord: "ugly" },
            { id: 1169, word: "racial", jp: "人種の違い", en: "racial differences", highlightWord: "racial" },
            { id: 1170, word: "prominent", jp: "有名な科学者", en: "a prominent scientist", highlightWord: "prominent" },
            { id: 1171, word: "controversial", jp: "論議を呼ぶ社会問題", en: "a controversial social issue", highlightWord: "controversial" },
            { id: 1172, word: "federal", jp: "連邦政府", en: "the Federal Government", highlightWord: "Federal" },
            { id: 1173, word: "ridiculous", jp: "ばかげたまちがい", en: "a ridiculous error", highlightWord: "ridiculous" },
            { id: 1174, word: "imaginary", jp: "架空の国", en: "an imaginary country", highlightWord: "imaginary" },
            { id: 1175, word: "harsh", jp: "厳しい人生の現実", en: "the harsh realities of life", highlightWord: "harsh" },
            { id: 1176, word: "random", jp: "無作為な選択", en: "a random choice", highlightWord: "random" },
            { id: 1177, word: "adolescent", jp: "思春期の少年少女", en: "adolescent boys and girls", highlightWord: "adolescent" },
            { id: 1178, word: "up-to-date", jp: "最新の流行", en: "up-to-date fashions", highlightWord: "up-to-date" },
            { id: 1179, word: "liberal", jp: "自由主義の政治", en: "liberal politics", highlightWord: "liberal" },
            { id: 1180, word: "prior", jp: "戦争より前の時代", en: "the period prior to the war", highlightWord: "prior" },
            { id: 1181, word: "moderate", jp: "適度な運動をする", en: "do moderate exercise", highlightWord: "moderate" },
            { id: 1182, word: "fluent", jp: "英語が流ちょうだ", en: "be fluent in English", highlightWord: "fluent" },
            { id: 1183, word: "elaborate", jp: "手の込んだシステム", en: "an elaborate system", highlightWord: "elaborate" },
            { id: 1184, word: "incredible", jp: "信じられない話", en: "an incredible story", highlightWord: "incredible" },
            { id: 1185, word: "radical", jp: "根本的な変化", en: "radical changes", highlightWord: "radical" },
            { id: 1186, word: "acid", jp: "酸性雨", en: "acid rain", highlightWord: "acid" },
            { id: 1187, word: "deaf", jp: "耳が不自由な人のための手話", en: "sign language for deaf people", highlightWord: "deaf" },
            { id: 1188, word: "medieval", jp: "中世の城", en: "a medieval castle", highlightWord: "medieval" },
            { id: 1189, word: "ecological", jp: "生態系を保護する", en: "protect the ecological system", highlightWord: "ecological" },
            { id: 1190, word: "slight", jp: "少しの疑いもなく", en: "without the slightest doubt", highlightWord: "slightest" },
            { id: 1191, word: "ignorant", jp: "その事実を知らない", en: "be ignorant of the fact", highlightWord: "ignorant" },
            { id: 1192, word: "cognitive", jp: "子供の認知能力", en: "children’s cognitive abilities", highlightWord: "cognitive" },
            { id: 1193, word: "absolutely", jp: "絶対に必要だ", en: "It's absolutely necessary.", highlightWord: "absolutely" },
            { id: 1194, word: "virtually", jp: "ほとんどすべての女性", en: "virtually every woman", highlightWord: "virtually" },
            { id: 1195, word: "somewhat", jp: "去年より多少よい", en: "somewhat better than last year", highlightWord: "somewhat" },
            { id: 1196, word: "merely", jp: "単に運が悪いだけです", en: "It is merely bad luck.", highlightWord: "merely" },
            { id: 1197, word: "literally", jp: "そこには文字通り何もない", en: "There's literally nothing there.", highlightWord: "literally" },
            { id: 1198, word: "seemingly", jp: "一見不可能な仕事", en: "a seemingly impossible task", highlightWord: "seemingly" },
            { id: 1199, word: "regardless", jp: "年齢に関係なく", en: "regardless of age", highlightWord: "regardless" },
            { id: 1200, word: "thoroughly", jp: "パーティを徹底的に楽しむ", en: "thoroughly enjoy the party", highlightWord: "thoroughly" },
            { id: 1201, word: "submit", jp: "権威に服従する", en: "submit to authority", highlightWord: "submit" },
            { id: 1202, word: "tempt", jp: "彼女に電話をかけたくなる", en: "be tempted to call her", highlightWord: "tempted" },
            { id: 1203, word: "resign", jp: "社長はまもなく辞任する", en: "The president will resign soon.", highlightWord: "resign" },
            { id: 1204, word: "conform", jp: "ルールに従う", en: "conform to the rules", highlightWord: "conform" },
            { id: 1205, word: "confine", jp: "小さな部屋に閉じ込められる", en: "be confined to a small room", highlightWord: "confined" },
            { id: 1206, word: "assemble", jp: "小さい部品を組み立てる", en: "assemble small parts", highlightWord: "assemble" },
            { id: 1207, word: "dedicate", jp: "私は仕事に身をささげている", en: "I am dedicated to my work.", highlightWord: "dedicated" },
            { id: 1208, word: "advocate", jp: "平和を主張する", en: "advocate peace", highlightWord: "advocate" },
            { id: 1209, word: "thrive", jp: "繁栄する経済", en: "a thriving economy", highlightWord: "thriving" },
            { id: 1210, word: "provoke", jp: "反応を引き起こす", en: "provoke a reaction", highlightWord: "provoke" },
            { id: 1211, word: "dictate", jp: "市場が価格を決める", en: "The market dictates prices.", highlightWord: "dictates" },
            { id: 1212, word: "exploit", jp: "天然資源を開発する", en: "exploit natural resources", highlightWord: "exploit" },
            { id: 1213, word: "surrender", jp: "アメリカ軍に降参する", en: "surrender to the US army", highlightWord: "surrender" },
            { id: 1214, word: "reproduce", jp: "正確に音を再生する", en: "accurately reproduce the sound", highlightWord: "reproduce" },
            { id: 1215, word: "acknowledge", jp: "問題があると認める", en: "acknowledge that a problem exists", highlightWord: "acknowledge" },
            { id: 1216, word: "swell", jp: "風船のようにふくらむ", en: "swell like a balloon", highlightWord: "swell" },
            { id: 1217, word: "shed", jp: "木々が葉を落とす", en: "Trees shed their leaves.", highlightWord: "shed" },
            { id: 1218, word: "wind", jp: "長く曲がりくねった道", en: "the long and winding road", highlightWord: "winding" },
            { id: 1219, word: "cite", jp: "2つの例を引き合いに出す", en: "cite two examples", highlightWord: "cite" },
            { id: 1220, word: "digest", jp: "食べ物を消化する", en: "digest food", highlightWord: "digest" },
            { id: 1221, word: "skip", jp: "昼食を抜く", en: "skip lunch", highlightWord: "skip" },
            { id: 1222, word: "bind", jp: "伝統に縛られている", en: "be bound by tradition", highlightWord: "bound" },
            { id: 1223, word: "dissolve", jp: "水に砂糖を溶かす", en: "dissolve sugar in water", highlightWord: "dissolve" },
            { id: 1224, word: "implement", jp: "秘密の計画を実行する", en: "implement the secret plan", highlightWord: "implement" },
            { id: 1225, word: "steer", jp: "船を操縦する", en: "steer the ship", highlightWord: "steer" },
            { id: 1226, word: "congratulate", jp: "君の成功を祝福する", en: "congratulate you on your success", highlightWord: "congratulate" },
            { id: 1227, word: "designate", jp: "指定された喫煙場所", en: "a designated smoking area", highlightWord: "designated" },
            { id: 1228, word: "violate", jp: "法律に違反する", en: "violate the law", highlightWord: "violate" },
            { id: 1229, word: "presume", jp: "彼は無罪だと推定される", en: "He is presumed innocent.", highlightWord: "presumed" },
            { id: 1230, word: "recruit", jp: "新しいスタッフを入れる", en: "recruit new staff", highlightWord: "recruit" },
            { id: 1231, word: "coincide", jp: "彼の誕生日は私のと重なる", en: "His birthday coincides with mine.", highlightWord: "coincides" },
            { id: 1232, word: "enforce", jp: "新しい法律を施行する", en: "enforce the new law", highlightWord: "enforce" },
            { id: 1233, word: "displace", jp: "戦争で国を追われた人々", en: "people displaced by war", highlightWord: "displaced" },
            { id: 1234, word: "shrink", jp: "そのシャツは縮むだろう", en: "The shirts will shrink.", highlightWord: "shrink" },
            { id: 1235, word: "betray", jp: "親友を裏切る", en: "betray a good friend", highlightWord: "betray" },
            { id: 1236, word: "comprise", jp: "そのグループは10人から構成される", en: "The group comprises ten members.", highlightWord: "comprises" },
            { id: 1237, word: "indulge", jp: "悪い習慣にふける", en: "indulge in bad habits", highlightWord: "indulge" },
            { id: 1238, word: "penetrate", jp: "ジャングルに奥深く入り込む", en: "penetrate deep into the jungle", highlightWord: "penetrate" },
            { id: 1239, word: "devastate", jp: "自然に対する壊滅的な影響", en: "a devastating effect on nature", highlightWord: "devastating" },
            { id: 1240, word: "plunge", jp: "水に突っ込む", en: "plunge into the water", highlightWord: "plunge" },
            { id: 1241, word: "bounce", jp: "ボールがはね返る", en: "The ball bounces back.", highlightWord: "bounces" },
            { id: 1242, word: "contradict", jp: "彼の言ったことと矛盾する", en: "contradict what he said", highlightWord: "contradict" },
            { id: 1243, word: "prescribe", jp: "薬を処方する", en: "prescribe medicine", highlightWord: "prescribe" },
            { id: 1244, word: "oppress", jp: "小国をしいたげる", en: "oppress small nations", highlightWord: "oppress" },
            { id: 1245, word: "cherish", jp: "夢を胸に抱く", en: "cherish a dream", highlightWord: "cherish" },
            { id: 1246, word: "illuminate", jp: "道を照らす", en: "illuminate the road", highlightWord: "illuminate" },
            { id: 1247, word: "trigger", jp: "戦争の引き金を引く", en: "trigger war", highlightWord: "trigger" },
            { id: 1248, word: "commute", jp: "千葉から東京に通勤する", en: "commute from Chiba to Tokyo", highlightWord: "commute" },
            { id: 1249, word: "induce", jp: "深い眠りを誘う", en: "induce deep sleep", highlightWord: "induce" },
            { id: 1250, word: "utilize", jp: "廃棄物を利用する", en: "utilize waste materials", highlightWord: "utilize" },
            { id: 1251, word: "snap", jp: "棒がポキンと折れた", en: "The stick snapped.", highlightWord: "snapped" },
            { id: 1252, word: "donate", jp: "血液や臓器を提供する", en: "donate blood and organs", highlightWord: "donate" },
            { id: 1253, word: "hatch", jp: "かえったばかりのヒヨコ", en: "a newly hatched chick", highlightWord: "hatched" },
            { id: 1254, word: "enclose", jp: "閉ざされた空間で暮らす", en: "live in an enclosed space", highlightWord: "enclosed" },
            { id: 1255, word: "prevail", jp: "広まっている考え方", en: "the prevailing view", highlightWord: "prevailing" },
            { id: 1256, word: "sigh", jp: "深くため息をつく", en: "sigh deeply", highlightWord: "sigh" },
            { id: 1257, word: "leak", jp: "油がタンクから漏れた", en: "Oil leaked from the tank.", highlightWord: "leaked" },
            { id: 1258, word: "compel", jp: "重労働を強制される", en: "be compelled to work hard", highlightWord: "compelled" },
            { id: 1259, word: "crush", jp: "プレッシャーに押しつぶされる", en: "be crushed by the pressure", highlightWord: "crushed" },
            { id: 1260, word: "comprehend", jp: "言語を理解する能力", en: "the ability to comprehend language", highlightWord: "comprehend" },
            { id: 1261, word: "negotiate", jp: "和平交渉をする", en: "negotiate for peace", highlightWord: "negotiate" },
            { id: 1262, word: "persist", jp: "生涯を通じて残る", en: "persist throughout life", highlightWord: "persist" },
            { id: 1263, word: "multiply", jp: "5倍に増える", en: "multiply by five", highlightWord: "multiply" },
            { id: 1264, word: "conceive", jp: "人生をゲームと考える", en: "conceive of life as a game", highlightWord: "conceive" },
            { id: 1265, word: "compensate", jp: "損失を埋め合わせる", en: "compensate for the loss", highlightWord: "compensate" },
            { id: 1266, word: "suspend", jp: "計画を中止する", en: "suspend the project", highlightWord: "suspend" },
            { id: 1267, word: "stir", jp: "感情をかきたてる", en: "stir emotions", highlightWord: "stir" },
            { id: 1268, word: "soak", jp: "湯にタオルを浸す", en: "soak a towel in hot water", highlightWord: "soak" },
            { id: 1269, word: "refine", jp: "技術に磨きをかける", en: "refine techniques", highlightWord: "refine" },
            { id: 1270, word: "arouse", jp: "彼女の好奇心をかきたてる", en: "arouse her curiosity", highlightWord: "arouse" },
            { id: 1271, word: "precede", jp: "話し言葉は書き言葉に先行する", en: "Speech precedes writing.", highlightWord: "precedes" },
            { id: 1272, word: "render", jp: "水を飲めなくする", en: "render water undrinkable", highlightWord: "render" },
            { id: 1273, word: "mount", jp: "車にエンジンをすえつける", en: "mount the engine in the car", highlightWord: "mount" },
            { id: 1274, word: "retreat", jp: "安全な距離まで退く", en: "retreat to a safe distance", highlightWord: "retreat" },
            { id: 1275, word: "startle", jp: "驚くような結果", en: "startling results", highlightWord: "startling" },
            { id: 1276, word: "dare", jp: "真実を話す勇気がある人はいない", en: "No one dares to tell the truth.", highlightWord: "dares" },
            { id: 1277, word: "sphere", jp: "幅広い活動範囲", en: "a wide sphere of activity", highlightWord: "sphere" },
            { id: 1278, word: "sequence", jp: "一連の事件", en: "a sequence of events", highlightWord: "sequence" },
            { id: 1279, word: "deposit", jp: "多額の銀行預金", en: "a large deposit in the bank", highlightWord: "deposit" },
            { id: 1280, word: "poll", jp: "世論調査", en: "an opinion poll", highlightWord: "poll" },
            { id: 1281, word: "caution", jp: "慎重に進む", en: "proceed with caution", highlightWord: "caution" },
            { id: 1282, word: "rage", jp: "激しい怒りを感じる", en: "feel a great rage", highlightWord: "rage" },
            { id: 1283, word: "formula", jp: "数式", en: "a mathematical formula", highlightWord: "formula" },
            { id: 1284, word: "plot", jp: "その映画の筋", en: "the plot of the movie", highlightWord: "plot" },
            { id: 1285, word: "scope", jp: "科学の範囲を越えて", en: "beyond the scope of science", highlightWord: "scope" },
            { id: 1286, word: "norm", jp: "社会的に認められた規範", en: "the socially accepted norm", highlightWord: "norm" },
            { id: 1287, word: "disgust", jp: "反感を持って彼らを見る", en: "look at them in disgust", highlightWord: "disgust" },
            { id: 1288, word: "compromise", jp: "小さな妥協をする", en: "make a small compromise", highlightWord: "compromise" },
            { id: 1289, word: "supervisor", jp: "生産監督者", en: "a production supervisor", highlightWord: "supervisor" },
            { id: 1290, word: "paradox", jp: "奇妙な逆説", en: "a strange paradox", highlightWord: "paradox" },
            { id: 1291, word: "tissue", jp: "神経組織", en: "nerve tissue", highlightWord: "tissue" },
            { id: 1292, word: "breakdown", jp: "家庭の崩壊", en: "the breakdown of the family", highlightWord: "breakdown" },
            { id: 1293, word: "initiative", jp: "新たな平和構想", en: "a new peace initiative", highlightWord: "initiative" },
            { id: 1294, word: "fabric", jp: "日本の社会組織", en: "the social fabric of Japan", highlightWord: "fabric" },
            { id: 1295, word: "publicity", jp: "新聞広告", en: "newspaper publicity", highlightWord: "publicity" },
            { id: 1296, word: "summit", jp: "頂上に達する", en: "reach the summit", highlightWord: "summit" },
            { id: 1297, word: "flock", jp: "白いヒツジの群れ", en: "a flock of white sheep", highlightWord: "flock" },
            { id: 1298, word: "plague", jp: "疫病の広がりを防ぐ", en: "prevent the spread of plague", highlightWord: "plague" },
            { id: 1299, word: "haste", jp: "あわてて手紙を書く", en: "write a letter in haste", highlightWord: "haste" },
            { id: 1300, word: "nap", jp: "午後にうたた寝をする", en: "take a nap in the afternoon", highlightWord: "nap" },
            { id: 1301, word: "ally", jp: "アメリカとその同盟国", en: "America and its allies", highlightWord: "allies" },
            { id: 1302, word: "draft", jp: "彼の小説の最初の草稿", en: "the first draft of his novel", highlightWord: "draft" },
            { id: 1303, word: "spectacle", jp: "劇的な光景", en: "a dramatic spectacle", highlightWord: "spectacle" },
            { id: 1304, word: "premise", jp: "大前提", en: "the major premise", highlightWord: "premise" },
            { id: 1305, word: "asset", jp: "価値ある財産", en: "a valuable asset", highlightWord: "asset" },
            { id: 1306, word: "lag", jp: "時差ぼけで苦しむ", en: "suffer from jet lag", highlightWord: "lag" },
            { id: 1307, word: "therapy", jp: "遺伝子療法", en: "gene therapy", highlightWord: "therapy" },
            { id: 1308, word: "reception", jp: "あたたかいもてなしを受ける", en: "receive a warm reception", highlightWord: "reception" },
            { id: 1309, word: "compound", jp: "有機化合物", en: "organic compounds", highlightWord: "compounds" },
            { id: 1310, word: "blessing", jp: "自然の恵み", en: "the blessings of nature", highlightWord: "blessings" },
            { id: 1311, word: "sensation", jp: "飛んでいるような感覚", en: "the sensation of flying", highlightWord: "sensation" },
            { id: 1312, word: "recession", jp: "最悪の不況", en: "the worst economic recession", highlightWord: "recession" },
            { id: 1313, word: "pole", jp: "北極", en: "the North Pole", highlightWord: "Pole" },
            { id: 1314, word: "outlook", jp: "人生に対する肯定的な考え方", en: "a positive outlook on life", highlightWord: "outlook" },
            { id: 1315, word: "endeavor", jp: "人間活動のあらゆる分野", en: "every field of human endeavor", highlightWord: "endeavor" },
            { id: 1316, word: "mercy", jp: "情け容赦のない戦争", en: "war without mercy", highlightWord: "mercy" },
            { id: 1317, word: "counterpart", jp: "中国の子供は日本の子供よりよく勉強する", en: "Chinese children work harder than their Japanese counterparts.", highlightWord: "counterparts" },
            { id: 1318, word: "session", jp: "訓練期間", en: "a training session", highlightWord: "session" },
            { id: 1319, word: "spectrum", jp: "広範囲の関心事", en: "a wide spectrum of interests", highlightWord: "spectrum" },
            { id: 1320, word: "junk", jp: "ジャンクフードを避ける", en: "avoid junk food", highlightWord: "junk" },
            { id: 1321, word: "worship", jp: "神に対する崇拝", en: "the worship of God", highlightWord: "worship" },
            { id: 1322, word: "apt", jp: "名前を忘れやすい", en: "be apt to forget names", highlightWord: "apt" },
            { id: 1323, word: "humble", jp: "謙虚な態度", en: "a humble attitude", highlightWord: "humble" },
            { id: 1324, word: "entitled", jp: "そのお金をもらう権利がある", en: "be entitled to the money", highlightWord: "entitled" },
            { id: 1325, word: "valid", jp: "遅れてくる正当な理由", en: "a valid reason for being late", highlightWord: "valid" },
            { id: 1326, word: "faint", jp: "かすかな光が見える", en: "see a faint light", highlightWord: "faint" },
            { id: 1327, word: "stiff", jp: "堅苦しい答え", en: "a stiff reply", highlightWord: "stiff" },
            { id: 1328, word: "obscure", jp: "はっきりとわからない理由で", en: "for some obscure reason", highlightWord: "obscure" },
            { id: 1329, word: "fierce", jp: "激しい競争に生き残る", en: "survive the fierce competition", highlightWord: "fierce" },
            { id: 1330, word: "acute", jp: "最も深刻な問題", en: "the most acute problem", highlightWord: "acute" },
            { id: 1331, word: "idle", jp: "何もせず一日座っている", en: "sit idle all day", highlightWord: "idle" },
            { id: 1332, word: "crude", jp: "粗末な石器", en: "crude stone tools", highlightWord: "crude" },
            { id: 1333, word: "jealous", jp: "彼の成功をねたむ", en: "be jealous of his success", highlightWord: "jealous" },
            { id: 1334, word: "pregnant", jp: "彼の妊娠している妻", en: "his pregnant wife", highlightWord: "pregnant" },
            { id: 1335, word: "liable", jp: "それを忘れがちである", en: "be liable to forget it", highlightWord: "liable" },
            { id: 1336, word: "stubborn", jp: "頑固な父親", en: "a stubborn father", highlightWord: "stubborn" },
            { id: 1337, word: "decent", jp: "まともな暮らしをする", en: "make a decent living", highlightWord: "decent" },
            { id: 1338, word: "marvelous", jp: "驚くべき記録", en: "a marvelous record", highlightWord: "marvelous" },
            { id: 1339, word: "misleading", jp: "誤解を招く表現", en: "a misleading expression", highlightWord: "misleading" },
            { id: 1340, word: "synthetic", jp: "合成繊維", en: "synthetic fiber", highlightWord: "synthetic" },
            { id: 1341, word: "classical", jp: "クラシック音楽", en: "classical music", highlightWord: "classical" },
            { id: 1342, word: "Muslim", jp: "イスラム世界で", en: "in the Muslim world", highlightWord: "Muslim" },
            { id: 1343, word: "anticipate", jp: "未来を予想する", en: "anticipate the future", highlightWord: "anticipate" },
            { id: 1344, word: "rub", jp: "タオルで肌をこする", en: "rub the skin with a towel", highlightWord: "rub" },
            { id: 1345, word: "dispose", jp: "ゴミを処分する", en: "dispose of garbage", highlightWord: "dispose" },
            { id: 1346, word: "refrain", jp: "タバコを吸うのを控える", en: "refrain from smoking", highlightWord: "refrain" },
            { id: 1347, word: "accumulate", jp: "知識を蓄積する", en: "accumulate knowledge", highlightWord: "accumulate" },
            { id: 1348, word: "boost", jp: "経済を活気づける", en: "boost the economy", highlightWord: "boost" },
            { id: 1349, word: "drag", jp: "車まで重いかばんを引きずる", en: "drag a heavy bag to the car", highlightWord: "drag" },
            { id: 1350, word: "revise", jp: "ガイドラインを修正する", en: "revise the guidelines", highlightWord: "revise" },
            { id: 1351, word: "scratch", jp: "君の背中をかく", en: "scratch your back", highlightWord: "scratch" },
            { id: 1352, word: "roar", jp: "ライオンのようにほえる", en: "roar like a lion", highlightWord: "roar" },
            { id: 1353, word: "quote", jp: "聖書を引用する", en: "quote the Bible", highlightWord: "quote" },
            { id: 1354, word: "bloom", jp: "バラの花が咲く頃", en: "when roses bloom", highlightWord: "bloom" },
            { id: 1355, word: "insert", jp: "穴にかぎを差し込む", en: "insert the key into the hole", highlightWord: "insert" },
            { id: 1356, word: "await", jp: "心臓移植を待つ患者", en: "patients awaiting a heart transplant", highlightWord: "awaiting" },
            { id: 1357, word: "dread", jp: "歯医者に行くのを恐れる", en: "dread going to the dentist", highlightWord: "dread" },
            { id: 1358, word: "conceal", jp: "彼に事実を隠す", en: "conceal the fact from him", highlightWord: "conceal" },
            { id: 1359, word: "enrich", jp: "芸術は人生を豊かにする", en: "Art enriches our lives.", highlightWord: "enriches" },
            { id: 1360, word: "cling", jp: "伝統に固執する", en: "cling to tradition", highlightWord: "cling" },
            { id: 1361, word: "surpass", jp: "科学技術でアメリカにまさる", en: "surpass the US in technology", highlightWord: "surpass" },
            { id: 1362, word: "suppress", jp: "怒りを抑える", en: "suppress anger", highlightWord: "suppress" },
            { id: 1363, word: "portray", jp: "自然の美を描く", en: "portray natural beauty", highlightWord: "portray" },
            { id: 1364, word: "soar", jp: "急上昇する石油の価格", en: "the soaring price of oil", highlightWord: "soaring" },
            { id: 1365, word: "drain", jp: "タンクから水を排出する", en: "drain water from the tank", highlightWord: "drain" },
            { id: 1366, word: "glow", jp: "暗闇でボーッと光る", en: "glow in the dark", highlightWord: "glow" },
            { id: 1367, word: "migrate", jp: "カリフォルニアに移住する", en: "migrate to California", highlightWord: "migrate" },
            { id: 1368, word: "exclaim", jp: "驚いて叫ぶ", en: "exclaim in surprise", highlightWord: "exclaim" },
            { id: 1369, word: "exert", jp: "強い影響を及ぼす", en: "exert a strong influence", highlightWord: "exert" },
            { id: 1370, word: "disguise", jp: "笑顔で怒りを隠す", en: "disguise anger with a smile", highlightWord: "disguise" },
            { id: 1371, word: "accelerate", jp: "改革の進行を加速する", en: "accelerate the process of reform", highlightWord: "accelerate" },
            { id: 1372, word: "dwell", jp: "森の中に住む", en: "dwell in the forest", highlightWord: "dwell" },
            { id: 1373, word: "integrate", jp: "社会に移民を融けこませる", en: "integrate immigrants into society", highlightWord: "integrate" },
            { id: 1374, word: "weep", jp: "一晩中泣く", en: "weep all night long", highlightWord: "weep" },
            { id: 1375, word: "reassure", jp: "患者を安心させる", en: "reassure the patient", highlightWord: "reassure" },
            { id: 1376, word: "crawl", jp: "ベッドまではって進む", en: "crawl into bed", highlightWord: "crawl" },
            { id: 1377, word: "restrain", jp: "インフレを抑制する", en: "restrain inflation", highlightWord: "restrain" },
            { id: 1378, word: "resent", jp: "外国人と呼ばれるのに腹を立てる", en: "resent being called foreigners", highlightWord: "resent" },
            { id: 1379, word: "yell", jp: "子供たちに大声で叫ぶ", en: "yell at the children", highlightWord: "yell" },
            { id: 1380, word: "assess", jp: "学生の能力を評価する", en: "assess students' ability", highlightWord: "assess" },
            { id: 1381, word: "carve", jp: "石に彼女の名前を彫る", en: "carve her name in stone", highlightWord: "carve" },
            { id: 1382, word: "halt", jp: "地球温暖化を止める", en: "halt global warming", highlightWord: "halt" },
            { id: 1383, word: "inspect", jp: "欠陥がないか車を検査する", en: "inspect the car for defects", highlightWord: "inspect" },
            { id: 1384, word: "tackle", jp: "環境問題に取り組む", en: "tackle environmental problems", highlightWord: "tackle" },
            { id: 1385, word: "omit", jp: "その言葉を省く", en: "omit the word", highlightWord: "omit" },
            { id: 1386, word: "chew", jp: "食べ物をよくかむ", en: "chew food well", highlightWord: "chew" },
            { id: 1387, word: "resume", jp: "ふだんの活動を再開する", en: "resume normal activities", highlightWord: "resume" },
            { id: 1388, word: "mold", jp: "プラスチック製品を作る", en: "mold plastic products", highlightWord: "mold" },
            { id: 1389, word: "accommodate", jp: "800人を収容できる", en: "can accommodate 800 people", highlightWord: "accommodate" },
            { id: 1390, word: "erase", jp: "データを消す", en: "erase the data", highlightWord: "erase" },
            { id: 1391, word: "infer", jp: "文章から推量することができる", en: "can be inferred from the passage", highlightWord: "inferred" },
            { id: 1392, word: "revive", jp: "英国経済を生き返らせる", en: "revive the British economy", highlightWord: "revive" },
            { id: 1393, word: "contemplate", jp: "彼との結婚を考える", en: "contemplate marrying him", highlightWord: "contemplate" },
            { id: 1394, word: "rotate", jp: "地球は日に1回回転する", en: "The earth rotates once a day.", highlightWord: "rotates" },
            { id: 1395, word: "disrupt", jp: "彼らの生活をかき乱す", en: "disrupt their lives", highlightWord: "disrupt" },
            { id: 1396, word: "navigate", jp: "星によって進路を決める", en: "navigate by the stars", highlightWord: "navigate" },
            { id: 1397, word: "ache", jp: "体中が痛む", en: "My whole body aches.", highlightWord: "aches" },
            { id: 1398, word: "discard", jp: "古い考えを捨てる", en: "discard old ideas", highlightWord: "discard" },
            { id: 1399, word: "incorporate", jp: "教室にインターネットを取り入れる", en: "incorporate the Internet into the classroom", highlightWord: "incorporate" },
            { id: 1400, word: "overtake", jp: "パソコンの売上で日本を追い越す", en: "overtake Japan in PC sales", highlightWord: "overtake" },
            { id: 1401, word: "supplement", jp: "食事を補う", en: "supplement your diet", highlightWord: "supplement" },
            { id: 1402, word: "manipulate", jp: "コンピュータを操作する", en: "manipulate a computer", highlightWord: "manipulate" },
            { id: 1403, word: "nourish", jp: "子供たちの能力を養う", en: "nourish children’s abilities", highlightWord: "nourish" },
            { id: 1404, word: "squeeze", jp: "オレンジをしぼる", en: "squeeze an orange", highlightWord: "squeeze" },
            { id: 1405, word: "depict", jp: "英雄として彼を描く", en: "depict him as a hero", highlightWord: "depict" },
            { id: 1406, word: "distract", jp: "問題から注意をそらす", en: "distract attention from the problem", highlightWord: "distract" },
            { id: 1407, word: "disclose", jp: "彼の秘密を暴露する", en: "disclose his secret", highlightWord: "disclose" },
            { id: 1408, word: "enroll", jp: "医学部に入学する", en: "enroll in medical school", highlightWord: "enroll" },
            { id: 1409, word: "nurture", jp: "新しい科学技術を育てる", en: "nurture new technology", highlightWord: "nurture" },
            { id: 1410, word: "speculate", jp: "将来のことを推測する", en: "speculate about the future", highlightWord: "speculate" },
            { id: 1411, word: "prolong", jp: "寿命を延ばす", en: "prolong life", highlightWord: "prolong" },
            { id: 1412, word: "execute", jp: "殺人犯を処刑する", en: "execute the murderer", highlightWord: "execute" },
            { id: 1413, word: "uncover", jp: "新しい証拠を明らかにする", en: "uncover new evidence", highlightWord: "uncover" },
            { id: 1414, word: "tremble", jp: "恐怖でふるえる", en: "tremble with fear", highlightWord: "tremble" },
            { id: 1415, word: "seize", jp: "チャンスをつかむ", en: "seize the opportunity", highlightWord: "seize" },
            { id: 1416, word: "abolish", jp: "奴隷制を廃止する", en: "abolish slavery", highlightWord: "abolish" },
            { id: 1417, word: "scold", jp: "怠けたことで息子をしかる", en: "scold my son for being lazy", highlightWord: "scold" },
            { id: 1418, word: "attain", jp: "目標を達成する", en: "attain the goal", highlightWord: "attain" },
            { id: 1419, word: "utter", jp: "言葉を発する", en: "utter a word", highlightWord: "utter" },
            { id: 1420, word: "flee", jp: "自由な国に逃げる", en: "flee to free countries", highlightWord: "flee" },
            { id: 1421, word: "offend", jp: "他人を怒らせるのを避ける", en: "avoid offending others", highlightWord: "offending" },
            { id: 1422, word: "confess", jp: "私がやったと告白する", en: "confess that I did it", highlightWord: "confess" },
            { id: 1423, word: "postpone", jp: "決定するのを延期する", en: "postpone making a decision", highlightWord: "postpone" },
            { id: 1424, word: "drift", jp: "雲のようにただよう", en: "drift like a cloud", highlightWord: "drift" },
            { id: 1425, word: "weave", jp: "木綿の布を織る", en: "weave cotton cloth", highlightWord: "weave" },
            { id: 1426, word: "install", jp: "屋根にソーラーパネルを備えつける", en: "install solar panels on the roof", highlightWord: "install" },
            { id: 1427, word: "twist", jp: "針金をねじ曲げる", en: "twist a wire", highlightWord: "twist" },
            { id: 1428, word: "extract", jp: "血液からDNAを取り出す", en: "extract DNA from blood", highlightWord: "extract" },
            { id: 1429, word: "bump", jp: "人にぶつかる", en: "bump into someone", highlightWord: "bump" },
            { id: 1430, word: "despise", jp: "貧しい人を軽蔑するな", en: "Don’t despise poor people.", highlightWord: "despise" },
            { id: 1431, word: "tolerate", jp: "苦痛を我慢する", en: "tolerate pain", highlightWord: "tolerate" },
            { id: 1432, word: "boast", jp: "金持ちなのを自慢する", en: "boast of being rich", highlightWord: "boast" },
            { id: 1433, word: "flourish", jp: "ヨーロッパ経済は栄えている", en: "The European economy is flourishing.", highlightWord: "flourishing" },
            { id: 1434, word: "disregard", jp: "安全規則を無視する", en: "disregard safety rules", highlightWord: "disregard" },
            { id: 1435, word: "tease", jp: "私をからかうな", en: "Don’t tease me!", highlightWord: "tease" },
            { id: 1436, word: "reinforce", jp: "信念を強める", en: "reinforce the belief", highlightWord: "reinforce" },
            { id: 1437, word: "strive", jp: "生き残るために努力する", en: "strive to survive", highlightWord: "strive" },
            { id: 1438, word: "coordinate", jp: "互いに動きを合わせる", en: "coordinate movements with each other", highlightWord: "coordinate" },
            { id: 1439, word: "yawn", jp: "退屈なときにあくびをする", en: "yawn when you are bored", highlightWord: "yawn" },
            { id: 1440, word: "hug", jp: "彼を抱きしめキスする", en: "hug and kiss him", highlightWord: "hug" },
            { id: 1441, word: "combat", jp: "地球温暖化と戦う", en: "combat global warming", highlightWord: "combat" },
            { id: 1442, word: "knit", jp: "セーターを編む", en: "knit a sweater", highlightWord: "knit" },
            { id: 1443, word: "fatigue", jp: "精神疲労", en: "mental fatigue", highlightWord: "fatigue" },
            { id: 1444, word: "fortune", jp: "名声と富を得る", en: "win fame and fortune", highlightWord: "fortune" },
            { id: 1445, word: "mess", jp: "部屋の中がめちゃくちゃだ", en: "The room is a mess.", highlightWord: "mess" },
            { id: 1446, word: "dignity", jp: "尊厳死", en: "death with dignity", highlightWord: "dignity" },
            { id: 1447, word: "canal", jp: "パナマ運河", en: "the Panama Canal", highlightWord: "Canal" },
            { id: 1448, word: "drought", jp: "アフリカの長い干ばつ", en: "a long drought in Africa", highlightWord: "drought" },
            { id: 1449, word: "despair", jp: "絶望してあきらめる", en: "give up in despair", highlightWord: "despair" },
            { id: 1450, word: "interval", jp: "10分の間隔で", en: "at intervals of ten minutes", highlightWord: "intervals" },
            { id: 1451, word: "luggage", jp: "彼が荷物を持つのを手伝う", en: "help him with his luggage", highlightWord: "luggage" },
            { id: 1452, word: "behalf", jp: "クラスを代表して", en: "on behalf of the class", highlightWord: "behalf" },
            { id: 1453, word: "impulse", jp: "叫びたい衝動を感じる", en: "feel an impulse to shout", highlightWord: "impulse" },
            { id: 1454, word: "debris", jp: "爆発による破片", en: "debris from an explosion", highlightWord: "debris" },
            { id: 1455, word: "beast", jp: "美女と野獣", en: "Beauty and the Beast", highlightWord: "Beast" },
            { id: 1456, word: "superstition", jp: "ばかげた迷信を信じる", en: "believe a foolish superstition", highlightWord: "superstition" },
            { id: 1457, word: "illusion", jp: "日本が安全だという幻想", en: "the illusion that Japan is safe", highlightWord: "illusion" },
            { id: 1458, word: "thread", jp: "木綿の糸", en: "cotton thread", highlightWord: "thread" },
            { id: 1459, word: "intake", jp: "塩分の摂取量を減らす", en: "reduce salt intake", highlightWord: "intake" },
            { id: 1460, word: "feast", jp: "宴会に客を招待する", en: "invite guests to the feast", highlightWord: "feast" },
            { id: 1461, word: "transition", jp: "季節の移り変わり", en: "a seasonal transition", highlightWord: "transition" },
            { id: 1462, word: "misery", jp: "戦争の悲惨さ", en: "the misery of war", highlightWord: "misery" },
            { id: 1463, word: "radiation", jp: "危険な放射線", en: "dangerous radiation", highlightWord: "radiation" },
            { id: 1464, word: "cabin", jp: "丸太小屋", en: "a log cabin", highlightWord: "cabin" },
            { id: 1465, word: "consensus", jp: "その問題で合意に達する", en: "reach consensus on the issue", highlightWord: "consensus" },
            { id: 1466, word: "deed", jp: "1日に1つよい行いをする", en: "do a good deed a day", highlightWord: "deed" },
            { id: 1467, word: "proverb", jp: "古い中国のことわざ", en: "an old Chinese proverb", highlightWord: "proverb" },
            { id: 1468, word: "compliment", jp: "ほめ言葉をありがとう", en: "Thank you for the compliment.", highlightWord: "compliment" },
            { id: 1469, word: "flame", jp: "ろうそくの炎を見つめる", en: "watch the candle flame", highlightWord: "flame" },
            { id: 1470, word: "anniversary", jp: "2人の結婚記念日を祝う", en: "celebrate their wedding anniversary", highlightWord: "anniversary" },
            { id: 1471, word: "conscience", jp: "自分の良心に従え", en: "Follow your conscience.", highlightWord: "conscience" },
            { id: 1472, word: "expedition", jp: "月世界探検", en: "an expedition to the moon", highlightWord: "expedition" },
            { id: 1473, word: "offspring", jp: "子孫をつくる", en: "produce offspring", highlightWord: "offspring" },
            { id: 1474, word: "allowance", jp: "僕の毎月のこづかい", en: "my monthly allowance", highlightWord: "allowance" },
            { id: 1475, word: "headline", jp: "新聞の大見出し", en: "a newspaper headline", highlightWord: "headline" },
            { id: 1476, word: "treaty", jp: "平和条約に署名する", en: "sign a peace treaty", highlightWord: "treaty" },
            { id: 1477, word: "monument", jp: "歴史的な記念碑", en: "a historical monument", highlightWord: "monument" },
            { id: 1478, word: "worm", jp: "リンゴの中の虫", en: "a worm in the apple", highlightWord: "worm" },
            { id: 1479, word: "remedy", jp: "風邪のよい治療法", en: "a good remedy for colds", highlightWord: "remedy" },
            { id: 1480, word: "encyclopedia", jp: "20巻の百科事典", en: "a 20-volume encyclopedia", highlightWord: "encyclopedia" },
            { id: 1481, word: "glimpse", jp: "彼女の顔がちらりと見える", en: "catch a glimpse of her face", highlightWord: "glimpse" },
            { id: 1482, word: "personnel", jp: "学校の職員", en: "school personnel", highlightWord: "personnel" },
            { id: 1483, word: "triumph", jp: "科学の勝利", en: "the triumph of science", highlightWord: "triumph" },
            { id: 1484, word: "arithmetic", jp: "読み書き算数", en: "reading, writing, and arithmetic", highlightWord: "arithmetic" },
            { id: 1485, word: "esteem", jp: "自尊心の低い人々", en: "people with low self-esteem", highlightWord: "esteem" },
            { id: 1486, word: "microbe", jp: "土壌にすむ微生物", en: "microbes in the soil", highlightWord: "microbes" },
            { id: 1487, word: "odds", jp: "治療が成功する可能性", en: "the odds of successful treatment", highlightWord: "odds" },
            { id: 1488, word: "chaos", jp: "混沌とした社会", en: "a society in chaos", highlightWord: "chaos" },
            { id: 1489, word: "destiny", jp: "人類の運命を支配する", en: "control the destiny of mankind", highlightWord: "destiny" },
            { id: 1490, word: "diameter", jp: "直径5インチのディスク", en: "a disk five inches in diameter", highlightWord: "diameter" },
            { id: 1491, word: "lottery", jp: "宝くじに当たる", en: "win the lottery", highlightWord: "lottery" },
            { id: 1492, word: "souvenir", jp: "香港のみやげ物屋", en: "a souvenir shop in Hong Kong", highlightWord: "souvenir" },
            { id: 1493, word: "trail", jp: "山の小道を歩く", en: "walk along a mountain trail", highlightWord: "trail" },
            { id: 1494, word: "ratio", jp: "10対1の比率", en: "a ratio of 10 to 1", highlightWord: "ratio" },
            { id: 1495, word: "sword", jp: "剣で戦う", en: "fight with a sword", highlightWord: "sword" },
            { id: 1496, word: "whistle", jp: "笛を吹く", en: "blow a whistle", highlightWord: "whistle" },
            { id: 1497, word: "sentiment", jp: "奴隷制に対する国民感情", en: "public sentiment against slavery", highlightWord: "sentiment" },
            { id: 1498, word: "chore", jp: "家庭の雑用を分担する", en: "share household chores", highlightWord: "chores" },
            { id: 1499, word: "courtesy", jp: "礼儀正しい扱いを受ける", en: "be treated with courtesy", highlightWord: "courtesy" },
            { id: 1500, word: "mayor", jp: "ニューヨーク市長", en: "the New York City mayor", highlightWord: "mayor" },
            { id: 1501, word: "surveillance", jp: "映像監視システム", en: "video surveillance systems", highlightWord: "surveillance" },
            { id: 1502, word: "trash", jp: "大きな黒いゴミ袋", en: "a big black trash bag", highlightWord: "trash" },
            { id: 1503, word: "prestige", jp: "富と名声を手に入れる", en: "gain wealth and prestige", highlightWord: "prestige" },
            { id: 1504, word: "headquarters", jp: "警察本部", en: "police headquarters", highlightWord: "headquarters" },
            { id: 1505, word: "wilderness", jp: "広大な荒野を探検する", en: "explore the vast wilderness", highlightWord: "wilderness" },
            { id: 1506, word: "orbit", jp: "太陽を回る地球の軌道", en: "the earth’s orbit around the sun", highlightWord: "orbit" },
            { id: 1507, word: "bias", jp: "女性に対して個人的偏見を持つ", en: "have a personal bias against women", highlightWord: "bias" },
            { id: 1508, word: "republic", jp: "アイルランド共和国", en: "the Republic of Ireland", highlightWord: "Republic" },
            { id: 1509, word: "bargain", jp: "この家は掘り出し物だ", en: "This house is a bargain.", highlightWord: "bargain" },
            { id: 1510, word: "domain", jp: "心理学の領域で", en: "in the domain of psychology", highlightWord: "domain" },
            { id: 1511, word: "fragment", jp: "青いガラスの破片", en: "a fragment of blue glass", highlightWord: "fragment" },
            { id: 1512, word: "galaxy", jp: "アンドロメダ星雲", en: "the Andromeda Galaxy", highlightWord: "Galaxy" },
            { id: 1513, word: "lap", jp: "母親のひざの上に座る", en: "sit on mother’s lap", highlightWord: "lap" },
            { id: 1514, word: "deadline", jp: "レポートの締め切り", en: "the deadline for the report", highlightWord: "deadline" },
            { id: 1515, word: "bullet", jp: "弾丸よりも速く", en: "faster than a bullet", highlightWord: "bullet" },
            { id: 1516, word: "pedestrian", jp: "歩行者の安全", en: "the safety of pedestrians", highlightWord: "pedestrians" },
            { id: 1517, word: "wit", jp: "機知に富んだ会話", en: "a conversation full of wit", highlightWord: "wit" },
            { id: 1518, word: "nuisance", jp: "他人の迷惑", en: "a nuisance to others", highlightWord: "nuisance" },
            { id: 1519, word: "criterion", jp: "安全基準を満たす", en: "meet the criteria for safety", highlightWord: "criteria" },
            { id: 1520, word: "hardship", jp: "経済的苦難に直面する", en: "face economic hardship", highlightWord: "hardship" },
            { id: 1521, word: "glory", jp: "大英帝国の栄光", en: "the glory of the British Empire", highlightWord: "glory" },
            { id: 1522, word: "pavement", jp: "歩道を歩く", en: "walk along the pavement", highlightWord: "pavement" },
            { id: 1523, word: "navy", jp: "英国海軍", en: "the British Navy", highlightWord: "Navy" },
            { id: 1524, word: "script", jp: "映画の台本", en: "a movie script", highlightWord: "script" },
            { id: 1525, word: "pension", jp: "老齢年金", en: "the old-age pension", highlightWord: "pension" },
            { id: 1526, word: "province", jp: "ケベック州(カナダ)", en: "the province of Quebec", highlightWord: "province" },
            { id: 1527, word: "surplus", jp: "食糧の余剰", en: "a surplus of food", highlightWord: "surplus" },
            { id: 1528, word: "moisture", jp: "肌に水分を加える", en: "add moisture to the skin", highlightWord: "moisture" },
            { id: 1529, word: "patch", jp: "革のひじ当て", en: "a leather elbow patch", highlightWord: "patch" },
            { id: 1530, word: "altitude", jp: "高度3万フィートで", en: "at an altitude of 30,000 feet", highlightWord: "altitude" },
            { id: 1531, word: "thermometer", jp: "温度計が0℃を示す", en: "The thermometer shows 0℃.", highlightWord: "thermometer" },
            { id: 1532, word: "tuition", jp: "大学の授業料を支払う", en: "pay college tuition", highlightWord: "tuition" },
            { id: 1533, word: "troop", jp: "日本の軍隊を海外に送る", en: "send Japanese troops abroad", highlightWord: "troops" },
            { id: 1534, word: "primate", jp: "人間と他の霊長類", en: "humans and other primates", highlightWord: "primates" },
            { id: 1535, word: "flaw", jp: "彼の主張に欠陥を見つける", en: "find flaws in his argument", highlightWord: "flaws" },
            { id: 1536, word: "nephew", jp: "彼の息子と甥", en: "his son and nephew", highlightWord: "nephew" },
            { id: 1537, word: "garment", jp: "絹の衣服を身につける", en: "wear a silk garment", highlightWord: "garment" },
            { id: 1538, word: "diagnosis", jp: "病気の診断", en: "the diagnosis of disease", highlightWord: "diagnosis" },
            { id: 1539, word: "commerce", jp: "工業と商業", en: "industry and commerce", highlightWord: "commerce" },
            { id: 1540, word: "antiquity", jp: "古代の美術", en: "the art of antiquity", highlightWord: "antiquity" },
            { id: 1541, word: "fraction", jp: "その金のほんの一部", en: "a small fraction of the money", highlightWord: "fraction" },
            { id: 1542, word: "irony", jp: "運命の皮肉", en: "the irony of fate", highlightWord: "irony" },
            { id: 1543, word: "nightmare", jp: "悪夢を見る", en: "have a nightmare", highlightWord: "nightmare" },
            { id: 1544, word: "defect", jp: "構造上の欠陥", en: "a defect in the structure", highlightWord: "defect" },
            { id: 1545, word: "certificate", jp: "出生証明書", en: "a birth certificate", highlightWord: "certificate" },
            { id: 1546, word: "decay", jp: "食品の腐敗を防ぐ", en: "prevent the decay of food", highlightWord: "decay" },
            { id: 1547, word: "erosion", jp: "土壌の浸食を防ぐ", en: "prevent soil erosion", highlightWord: "erosion" },
            { id: 1548, word: "recipe", jp: "幸福の秘けつ", en: "a recipe for happiness", highlightWord: "recipe" },
            { id: 1549, word: "skeleton", jp: "人間の骨格", en: "the human skeleton", highlightWord: "skeleton" },
            { id: 1550, word: "grace", jp: "彼女のしぐさの優雅さ", en: "the grace of her movements", highlightWord: "grace" },
            { id: 1551, word: "landmark", jp: "パリの名所を訪ねる", en: "visit some Paris landmarks", highlightWord: "landmarks" },
            { id: 1552, word: "dementia", jp: "認知症の症状", en: "the symptoms of dementia", highlightWord: "dementia" },
            { id: 1553, word: "flesh", jp: "肉と血", en: "flesh and blood", highlightWord: "flesh" },
            { id: 1554, word: "collision", jp: "地球との衝突", en: "collision with the earth", highlightWord: "collision" },
            { id: 1555, word: "hazard", jp: "健康にとって危険なもの", en: "a hazard to health", highlightWord: "hazard" },
            { id: 1556, word: "tomb", jp: "無名戦士の墓", en: "the tomb of the unknown soldier", highlightWord: "tomb" },
            { id: 1557, word: "injection", jp: "毎日注射を受ける", en: "take daily injections", highlightWord: "injections" },
            { id: 1558, word: "breakthrough", jp: "技術の飛躍的進歩", en: "a breakthrough in technology", highlightWord: "breakthrough" },
            { id: 1559, word: "leather", jp: "革のかばん", en: "a leather bag", highlightWord: "leather" },
            { id: 1560, word: "jewelry", jp: "宝石店", en: "a jewelry store", highlightWord: "jewelry" },
            { id: 1561, word: "cue", jp: "非言語的な合図を読み取る", en: "read nonverbal cues", highlightWord: "cues" },
            { id: 1562, word: "ambulance", jp: "すぐに救急車を呼べ", en: "Call an ambulance right away.", highlightWord: "ambulance" },
            { id: 1563, word: "estate", jp: "不動産業者", en: "a real estate agent", highlightWord: "estate" },
            { id: 1564, word: "commodity", jp: "輸出向けの商品", en: "an export commodity", highlightWord: "commodity" },
            { id: 1565, word: "departure", jp: "出発時刻を確認する", en: "check the departure time", highlightWord: "departure" },
            { id: 1566, word: "phase", jp: "新しい段階に入る", en: "enter a new phase", highlightWord: "phase" },
            { id: 1567, word: "thief", jp: "車泥棒", en: "a car thief", highlightWord: "thief" },
            { id: 1568, word: "saint", jp: "聖バレンタイン", en: "Saint Valentine", highlightWord: "Saint" },
            { id: 1569, word: "sculpture", jp: "絵と彫刻", en: "painting and sculpture", highlightWord: "sculpture" },
            { id: 1570, word: "grief", jp: "彼の死に深い悲しみを感じる", en: "feel deep grief over his death", highlightWord: "grief" },
            { id: 1571, word: "lane", jp: "追い越し車線を走る", en: "drive in the fast lane", highlightWord: "lane" },
            { id: 1572, word: "predator", jp: "ライオンのような捕食動物", en: "predators like lions", highlightWord: "predators" },
            { id: 1573, word: "fluid", jp: "水や空気のような流体", en: "fluids like water and air", highlightWord: "fluids" },
            { id: 1574, word: "incentive", jp: "仕事のはげみ", en: "an incentive to work", highlightWord: "incentive" },
            { id: 1575, word: "bride", jp: "花嫁とその父", en: "the bride and her father", highlightWord: "bride" },
            { id: 1576, word: "intervention", jp: "イラクへの軍事介入", en: "military intervention in Iraq", highlightWord: "intervention" },
            { id: 1577, word: "margin", jp: "大差で勝つ", en: "win by a wide margin", highlightWord: "margin" },
            { id: 1578, word: "biography", jp: "アインシュタインの伝記", en: "a biography of Einstein", highlightWord: "biography" },
            { id: 1579, word: "consent", jp: "親の同意なしに結婚する", en: "marry without parental consent", highlightWord: "consent" },
            { id: 1580, word: "volcano", jp: "噴煙を上げる火山", en: "a smoking volcano", highlightWord: "volcano" },
            { id: 1581, word: "rebel", jp: "反政府の反逆者たち", en: "anti-government rebels", highlightWord: "rebels" },
            { id: 1582, word: "metaphor", jp: "「人種のるつぼ」という比喩", en: "the metaphor of the “melting pot”", highlightWord: "metaphor" },
            { id: 1583, word: "legislation", jp: "銃規制の法律", en: "gun control legislation", highlightWord: "legislation" },
            { id: 1584, word: "lightning", jp: "雷に打たれる", en: "be struck by lightning", highlightWord: "lightning" },
            { id: 1585, word: "pesticide", jp: "殺虫剤の使用", en: "the use of pesticides", highlightWord: "pesticides" },
            { id: 1586, word: "column", jp: "新聞のコラムを書く", en: "write a newspaper column", highlightWord: "column" },
            { id: 1587, word: "rumor", jp: "幽霊のうわさを広める", en: "spread a rumor about a ghost", highlightWord: "rumor" },
            { id: 1588, word: "dust", jp: "細かいほこりの粒子", en: "tiny dust particles", highlightWord: "dust" },
            { id: 1589, word: "dialogue", jp: "2人の学生の対話", en: "a dialogue between two students", highlightWord: "dialogue" },
            { id: 1590, word: "kindergarten", jp: "幼稚園で英語を学ぶ", en: "learn English in kindergarten", highlightWord: "kindergarten" },
            { id: 1591, word: "diabetes", jp: "2型糖尿病の患者", en: "a patient with type 2 diabetes", highlightWord: "diabetes" },
            { id: 1592, word: "obesity", jp: "肥満の危険", en: "the risk of obesity", highlightWord: "obesity" },
            { id: 1593, word: "patent", jp: "新発明の特許を取る", en: "get a patent for a new invention", highlightWord: "patent" },
            { id: 1594, word: "chapter", jp: "源氏物語の第1章", en: "the first chapter of The Tale of Genji", highlightWord: "chapter" },
            { id: 1595, word: "palace", jp: "バッキンガム宮殿", en: "Buckingham Palace", highlightWord: "Palace" },
            { id: 1596, word: "laundry", jp: "洗濯をする", en: "do the laundry", highlightWord: "laundry" },
            { id: 1597, word: "ward", jp: "病棟の患者", en: "patients in the ward", highlightWord: "ward" },
            { id: 1598, word: "outbreak", jp: "戦争がぼっ発したとき", en: "at the outbreak of the war", highlightWord: "outbreak" },
            { id: 1599, word: "equation", jp: "難しい方程式を解く", en: "solve a difficult equation", highlightWord: "equation" },
            { id: 1600, word: "archaeologist", jp: "考古学者に発見された骨", en: "bones found by an archaeologist", highlightWord: "archaeologist" },
            { id: 1601, word: "corruption", jp: "政治の腐敗", en: "political corruption", highlightWord: "corruption" },
            { id: 1602, word: "germ", jp: "細菌とウイルス", en: "germs and viruses", highlightWord: "germs" },
            { id: 1603, word: "revenue", jp: "10万ドルの収入がある", en: "have revenue of $100,000", highlightWord: "revenue" },
            { id: 1604, word: "spouse", jp: "配偶者に頼る", en: "rely on your spouse", highlightWord: "spouse" },
            { id: 1605, word: "epidemic", jp: "コレラの流行", en: "cholera epidemic", highlightWord: "epidemic" },
            { id: 1606, word: "mortality", jp: "アメリカの幼児死亡率", en: "America’s infant mortality rate", highlightWord: "mortality" },
            { id: 1607, word: "syndrome", jp: "エコノミークラス症候群", en: "economy class syndrome", highlightWord: "syndrome" },
            { id: 1608, word: "retail", jp: "小売りの値段", en: "the retail price", highlightWord: "retail" },
            { id: 1609, word: "dose", jp: "大量のビタミンCを服用する", en: "take a large dose of vitamin C", highlightWord: "dose" },
            { id: 1610, word: "beverage", jp: "アルコール飲料", en: "alcoholic beverages", highlightWord: "beverages" },
            { id: 1611, word: "metabolism", jp: "新陳代謝を調整する", en: "regulate metabolism", highlightWord: "metabolism" },
            { id: 1612, word: "hybrid", jp: "2つの植物の交配種", en: "a hybrid of two plants", highlightWord: "hybrid" },
            { id: 1613, word: "scent", jp: "バラの甘い香り", en: "the sweet scent of roses", highlightWord: "scent" },
            { id: 1614, word: "inflammation", jp: "眼の炎症を軽減する", en: "reduce inflammation in the eye", highlightWord: "inflammation" },
            { id: 1615, word: "pill", jp: "睡眠薬を飲む", en: "take sleeping pills", highlightWord: "pills" },
            { id: 1616, word: "grave", jp: "重大な危機にある", en: "be in grave danger", highlightWord: "grave" },
            { id: 1617, word: "fertile", jp: "肥えた土壌", en: "fertile soil", highlightWord: "fertile" },
            { id: 1618, word: "hostile", jp: "政府に反感を持つ", en: "be hostile to the government", highlightWord: "hostile" },
            { id: 1619, word: "indispensable", jp: "水は生命にとって不可欠だ", en: "Water is indispensable to life.", highlightWord: "indispensable" },
            { id: 1620, word: "oriented", jp: "情報志向の社会", en: "an information-oriented society", highlightWord: "oriented" },
            { id: 1621, word: "splendid", jp: "すばらしい景色", en: "a splendid view", highlightWord: "splendid" },
            { id: 1622, word: "competent", jp: "有能な教師", en: "a competent teacher", highlightWord: "competent" },
            { id: 1623, word: "supreme", jp: "最高の喜び", en: "supreme joy", highlightWord: "supreme" },
            { id: 1624, word: "straightforward", jp: "わかりやすい言葉遣い", en: "straightforward language", highlightWord: "straightforward" },
            { id: 1625, word: "sacred", jp: "イスラム教徒の聖地", en: "a land sacred to Islam", highlightWord: "sacred" },
            { id: 1626, word: "bold", jp: "大胆な行動をとる", en: "take bold action", highlightWord: "bold" },
            { id: 1627, word: "uneasy", jp: "将来について不安な気持ちになる", en: "feel uneasy about the future", highlightWord: "uneasy" },
            { id: 1628, word: "neat", jp: "きちんとした服", en: "neat clothes", highlightWord: "neat" },
            { id: 1629, word: "shallow", jp: "浅い川", en: "a shallow river", highlightWord: "shallow" },
            { id: 1630, word: "fake", jp: "にせ物のケーキを作る", en: "make a fake cake", highlightWord: "fake" },
            { id: 1631, word: "superficial", jp: "表面的な違い", en: "a superficial difference", highlightWord: "superficial" },
            { id: 1632, word: "absurd", jp: "まったくばかげた考え", en: "a completely absurd idea", highlightWord: "absurd" },
            { id: 1633, word: "fragile", jp: "壊れやすい物", en: "fragile items", highlightWord: "fragile" },
            { id: 1634, word: "respectable", jp: "ちゃんとした家の娘", en: "a girl from a respectable family", highlightWord: "respectable" },
            { id: 1635, word: "magnificent", jp: "すばらしい光景", en: "a magnificent view", highlightWord: "magnificent" },
            { id: 1636, word: "infinite", jp: "無限の数の星", en: "an infinite number of stars", highlightWord: "infinite" },
            { id: 1637, word: "comprehensive", jp: "包括的研究", en: "a comprehensive study", highlightWord: "comprehensive" },
            { id: 1638, word: "steep", jp: "険しい坂", en: "a steep slope", highlightWord: "steep" },
            { id: 1639, word: "gross", jp: "国内総生産(=GDP)", en: "the gross domestic product", highlightWord: "gross" },
            { id: 1640, word: "subsequent", jp: "次に起こる出来事に備える", en: "prepare for subsequent events", highlightWord: "subsequent" },
            { id: 1641, word: "sincere", jp: "私の心からの謝罪", en: "my sincere apologies", highlightWord: "sincere" },
            { id: 1642, word: "toxic", jp: "有毒なガス", en: "a toxic gas", highlightWord: "toxic" },
            { id: 1643, word: "neutral", jp: "中立の立場をとる", en: "take a neutral position", highlightWord: "neutral" },
            { id: 1644, word: "diligent", jp: "勤勉な学生", en: "a diligent student", highlightWord: "diligent" },
            { id: 1645, word: "sore", jp: "のどが痛い", en: "have a sore throat", highlightWord: "sore" },
            { id: 1646, word: "contaminated", jp: "汚染された水を飲む", en: "drink contaminated water", highlightWord: "contaminated" },
            { id: 1647, word: "ambiguous", jp: "あいまいな表現", en: "an ambiguous expression", highlightWord: "ambiguous" },
            { id: 1648, word: "oral", jp: "口述の試験", en: "an oral examination", highlightWord: "oral" },
            { id: 1649, word: "restless", jp: "落ち着かない夜を過ごす", en: "spend a restless night", highlightWord: "restless" },
            { id: 1650, word: "rotten", jp: "腐った卵のようににおう", en: "smell like rotten eggs", highlightWord: "rotten" },
            { id: 1651, word: "vigorous", jp: "精力的な活動", en: "vigorous activity", highlightWord: "vigorous" },
            { id: 1652, word: "immense", jp: "莫大な量の情報", en: "an immense amount of information", highlightWord: "immense" },
            { id: 1653, word: "metropolitan", jp: "大都市圏", en: "metropolitan areas", highlightWord: "metropolitan" },
            { id: 1654, word: "punctual", jp: "約束の時間をきっちり守る", en: "be punctual for an appointment", highlightWord: "punctual" },
            { id: 1655, word: "solitary", jp: "孤独な老人", en: "a solitary old man", highlightWord: "solitary" },
            { id: 1656, word: "collective", jp: "集団行動を起こす", en: "take collective action", highlightWord: "collective" },
            { id: 1657, word: "diplomatic", jp: "外交関係を断絶する", en: "break off diplomatic relations", highlightWord: "diplomatic" },
            { id: 1658, word: "nasty", jp: "不快なにおい", en: "a nasty smell", highlightWord: "nasty" },
            { id: 1659, word: "helpless", jp: "無力な赤ん坊", en: "a helpless baby", highlightWord: "helpless" },
            { id: 1660, word: "explicit", jp: "明確な指示を与える", en: "give explicit instructions", highlightWord: "explicit" },
            { id: 1661, word: "bankrupt", jp: "彼の会社は破産した", en: "His company went bankrupt.", highlightWord: "bankrupt" },
            { id: 1662, word: "eternal", jp: "永遠の命の望み", en: "the hope of eternal life", highlightWord: "eternal" },
            { id: 1663, word: "sole", jp: "唯一の生存者", en: "the sole survivor", highlightWord: "sole" },
            { id: 1664, word: "sour", jp: "すっぱいブドウ", en: "sour grapes", highlightWord: "sour" },
            { id: 1665, word: "notable", jp: "注目すべき例外", en: "a notable exception", highlightWord: "notable" },
            { id: 1666, word: "affluent", jp: "裕福な社会", en: "an affluent society", highlightWord: "affluent" },
            { id: 1667, word: "naked", jp: "裸の男", en: "a naked man", highlightWord: "naked" },
            { id: 1668, word: "vocal", jp: "発声器官", en: "the vocal organ", highlightWord: "vocal" },
            { id: 1669, word: "feminine", jp: "女性の美しさ", en: "feminine beauty", highlightWord: "feminine" },
            { id: 1670, word: "vacant", jp: "空いている席に座る", en: "sit down in a vacant seat", highlightWord: "vacant" },
            { id: 1671, word: "exotic", jp: "在来と外来の動物", en: "native and exotic animals", highlightWord: "exotic" },
            { id: 1672, word: "rigid", jp: "厳格な規則", en: "rigid rules", highlightWord: "rigid" },
            { id: 1673, word: "humid", jp: "夏の蒸し暑い天気", en: "humid summer weather", highlightWord: "humid" },
            { id: 1674, word: "outstanding", jp: "傑出した学者", en: "an outstanding scholar", highlightWord: "outstanding" },
            { id: 1675, word: "addicted", jp: "麻薬中毒である", en: "be addicted to drugs", highlightWord: "addicted" },
            { id: 1676, word: "vulnerable", jp: "攻撃を受けやすい", en: "be vulnerable to attack", highlightWord: "vulnerable" },
            { id: 1677, word: "spontaneous", jp: "自然に起こる笑い", en: "spontaneous laughter", highlightWord: "spontaneous" },
            { id: 1678, word: "greedy", jp: "金にどん欲だ", en: "be greedy for money", highlightWord: "greedy" },
            { id: 1679, word: "trivial", jp: "ささいな事柄", en: "a trivial matter", highlightWord: "trivial" },
            { id: 1680, word: "capita", jp: "日本の一人当たりの国民所得", en: "Japan’s per capita income", highlightWord: "capita" },
            { id: 1681, word: "inherent", jp: "そのスポーツに元から伴う危険", en: "the risks inherent in the sport", highlightWord: "inherent" },
            { id: 1682, word: "promising", jp: "前途有望な新人女優", en: "a promising new actress", highlightWord: "promising" },
            { id: 1683, word: "physiological", jp: "生理的な反応", en: "physiological reactions", highlightWord: "physiological" },
            { id: 1684, word: "clinical", jp: "新薬の臨床試験", en: "clinical trials of new drugs", highlightWord: "clinical" },
            { id: 1685, word: "chronic", jp: "慢性の病気", en: "chronic disease", highlightWord: "chronic" },
            { id: 1686, word: "geological", jp: "地質学的な時代区分", en: "divisions of geological time", highlightWord: "geological" },
            { id: 1687, word: "countless", jp: "無数の種類の昆虫", en: "countless species of insects", highlightWord: "countless" },
            { id: 1688, word: "innate", jp: "先天的な学習能力", en: "innate ability to learn", highlightWord: "innate" },
            { id: 1689, word: "alert", jp: "あらゆる音に用心する", en: "be alert to every sound", highlightWord: "alert" },
            { id: 1690, word: "autonomous", jp: "自動運転車", en: "autonomous cars", highlightWord: "autonomous" },
            { id: 1691, word: "simultaneously", jp: "同時に起こる", en: "occur simultaneously", highlightWord: "simultaneously" },
            { id: 1692, word: "utterly", jp: "他人とまったく異なる", en: "utterly different from others", highlightWord: "utterly" },
            { id: 1693, word: "drastically", jp: "劇的に変化する", en: "change drastically", highlightWord: "drastically" },
            { id: 1694, word: "necessarily", jp: "必ずしも本当でない", en: "not necessarily true", highlightWord: "necessarily" },
            { id: 1695, word: "thereby", jp: "彼はいつも真実を述べ、そうすることで、面倒を避けている", en: "He always tells the truth, thereby avoiding trouble.", highlightWord: "thereby" },
            { id: 1696, word: "frankly", jp: "率直に話す", en: "speak frankly", highlightWord: "frankly" },
            { id: 1697, word: "namely", jp: "その2つの都市、すなわちパリと東京", en: "the two cities, namely, Paris and Tokyo", highlightWord: "namely" },
            { id: 1698, word: "hence", jp: "彼は努力した。だから成功した。", en: "He tried hard, hence his success.", highlightWord: "hence" },
            { id: 1699, word: "via", jp: "インターネット経由で代金を払う", en: "pay bills via the Internet", highlightWord: "via" },
            { id: 1700, word: "owing to", jp: "燃料不足のために", en: "owing to lack of fuel", highlightWord: "owing to" },
            { id: 1701, word: "clarify", jp: "単語の意味を明らかにする", en: "clarify the meaning of the word", highlightWord: "clarify" },
            { id: 1702, word: "smash", jp: "ビンを粉々に砕く", en: "smash a bottle", highlightWord: "smash" },
            { id: 1703, word: "mourn", jp: "ガンジーの死を悲しむ", en: "mourn Gandhi’s death", highlightWord: "mourn" },
            { id: 1704, word: "summon", jp: "警察を呼ぶ", en: "summon the police", highlightWord: "summon" },
            { id: 1705, word: "shatter", jp: "窓を粉々にする", en: "shatter windows", highlightWord: "shatter" },
            { id: 1706, word: "linger", jp: "私の記憶に残る", en: "linger in my memory", highlightWord: "linger" },
            { id: 1707, word: "lament", jp: "人生の短さを嘆く", en: "lament the shortness of life", highlightWord: "lament" },
            { id: 1708, word: "endow", jp: "才能に恵まれる", en: "be endowed with a talent", highlightWord: "endowed" },
            { id: 1709, word: "rejoice", jp: "成功を喜ぶ", en: "rejoice in the success", highlightWord: "rejoice" },
            { id: 1710, word: "allocate", jp: "資源を配分する", en: "allocate resources", highlightWord: "allocate" },
            { id: 1711, word: "slap", jp: "彼の顔をピシャリと打つ", en: "slap his face", highlightWord: "slap" },
            { id: 1712, word: "contend", jp: "お金で幸福は買えないと主張する", en: "contend that money cannot buy happiness", highlightWord: "contend" },
            { id: 1713, word: "swear", jp: "二度と酒を飲まないと誓う", en: "swear never to drink again", highlightWord: "swear" },
            { id: 1714, word: "discern", jp: "違いを識別することができる", en: "can discern the difference", highlightWord: "discern" },
            { id: 1715, word: "degrade", jp: "環境を悪化させる", en: "degrade the environment", highlightWord: "degrade" },
            { id: 1716, word: "erect", jp: "障壁を築く", en: "erect barriers", highlightWord: "erect" },
            { id: 1717, word: "testify", jp: "法廷で証言する", en: "testify in court", highlightWord: "testify" },
            { id: 1718, word: "spur", jp: "行動へと彼を駆りたてる", en: "spur him into action", highlightWord: "spur" },
            { id: 1719, word: "roam", jp: "自由に街を歩き回る", en: "roam the streets freely", highlightWord: "roam" },
            { id: 1720, word: "frown", jp: "喫煙にまゆをひそめる", en: "frown on smoking", highlightWord: "frown" },
            { id: 1721, word: "lure", jp: "日本に観光客を呼び込む", en: "lure tourists to Japan", highlightWord: "lure" },
            { id: 1722, word: "defy", jp: "重力に逆らう", en: "defy gravity", highlightWord: "defy" },
            { id: 1723, word: "stroll", jp: "公園をぶらつく", en: "stroll in the park", highlightWord: "stroll" },
            { id: 1724, word: "rattle", jp: "窓をがたがた鳴らす", en: "rattle the windows", highlightWord: "rattle" },
            { id: 1725, word: "reconcile", jp: "宗教と科学を調和させる", en: "reconcile religion with science", highlightWord: "reconcile" },
            { id: 1726, word: "blur", jp: "区別をぼやかす", en: "blur the distinction", highlightWord: "blur" },
            { id: 1727, word: "soothe", jp: "泣く子供をなだめる", en: "soothe a crying child", highlightWord: "soothe" },
            { id: 1728, word: "impair", jp: "学習能力を低下させる", en: "impair learning ability", highlightWord: "impair" },
            { id: 1729, word: "comply", jp: "基準に従う", en: "comply with the standards", highlightWord: "comply" },
            { id: 1730, word: "pierce", jp: "耳に穴をあける", en: "pierce my ears", highlightWord: "pierce" },
            { id: 1731, word: "stumble", jp: "階段でつまずく", en: "stumble on the stairs", highlightWord: "stumble" },
            { id: 1732, word: "hinder", jp: "経済の発展をさまたげる", en: "hinder economic development", highlightWord: "hinder" },
            { id: 1733, word: "mock", jp: "彼女の努力をあざける", en: "mock her efforts", highlightWord: "mock" },
            { id: 1734, word: "embody", jp: "時代の精神を具現する", en: "embody the spirit of the age", highlightWord: "embody" },
            { id: 1735, word: "stalk", jp: "獲物に忍び寄る", en: "stalk the prey", highlightWord: "stalk" },
            { id: 1736, word: "proclaim", jp: "日本は安全だと宣言する", en: "proclaim that Japan is safe", highlightWord: "proclaim" },
            { id: 1737, word: "applaud", jp: "観客が拍手する", en: "The audience applauds.", highlightWord: "applauds" },
            { id: 1738, word: "inflict", jp: "人に苦痛を与える", en: "inflict pain on other people", highlightWord: "inflict" },
            { id: 1739, word: "merge", jp: "その会社と合併する", en: "merge with the company", highlightWord: "merge" },
            { id: 1740, word: "evacuate", jp: "人々はその地域から避難した", en: "People were evacuated from the area.", highlightWord: "evacuated" },
            { id: 1741, word: "undo", jp: "一度したことは元に戻らない", en: "What is done cannot be undone.", highlightWord: "undone" },
            { id: 1742, word: "poke", jp: "彼のわき腹を突く", en: "poke him in the ribs", highlightWord: "poke" },
            { id: 1743, word: "haunt", jp: "戦争の記憶につきまとわれる", en: "be haunted by memories of war", highlightWord: "haunted" },
            { id: 1744, word: "adhere", jp: "国際基準を固く守る", en: "adhere to the international standards", highlightWord: "adhere" },
            { id: 1745, word: "compile", jp: "顧客のリストをまとめる", en: "compile a list of customers", highlightWord: "compile" },
            { id: 1746, word: "wither", jp: "花は寒さでしぼむだろう", en: "The flowers will wither in the cold.", highlightWord: "wither" },
            { id: 1747, word: "stun", jp: "聴衆をびっくりさせる", en: "stun the audience", highlightWord: "stun" },
            { id: 1748, word: "choke", jp: "食べ物でのどがつまる", en: "choke on a piece of food", highlightWord: "choke" },
            { id: 1749, word: "deteriorate", jp: "彼の健康状態は悪化するだろう", en: "His health will deteriorate.", highlightWord: "deteriorate" },
            { id: 1750, word: "dump", jp: "通りにゴミを捨てる", en: "dump garbage in the street", highlightWord: "dump" },
            { id: 1751, word: "murmur", jp: "低い声でつぶやく", en: "murmur in a low voice", highlightWord: "murmur" },
            { id: 1752, word: "delete", jp: "古いeメールを削除する", en: "delete old emails", highlightWord: "delete" },
            { id: 1753, word: "inhibit", jp: "バクテリアの成長を阻害する", en: "inhibit the growth of bacteria", highlightWord: "inhibit" },
            { id: 1754, word: "divert", jp: "事実から注意をそらす", en: "divert attention from the fact", highlightWord: "divert" },
            { id: 1755, word: "tame", jp: "野生動物を飼いならす", en: "tame wild animals", highlightWord: "tame" },
            { id: 1756, word: "reap", jp: "大きな報酬を手に入れる", en: "reap large rewards", highlightWord: "reap" },
            { id: 1757, word: "affirm", jp: "それは本当だと断言する", en: "affirm that it is true", highlightWord: "affirm" },
            { id: 1758, word: "immerse", jp: "異なる文化に浸る", en: "be immersed in a different culture", highlightWord: "immersed" },
            { id: 1759, word: "expire", jp: "私の免許は来月に期限が切れる", en: "My license expires next month.", highlightWord: "expires" },
            { id: 1760, word: "embark", jp: "新しい冒険に乗り出す", en: "embark on a new adventure", highlightWord: "embark" },
            { id: 1761, word: "vow", jp: "戦うことを誓う", en: "vow to fight", highlightWord: "vow" },
            { id: 1762, word: "foresee", jp: "未来を予知する", en: "foresee the future", highlightWord: "foresee" },
            { id: 1763, word: "adore", jp: "神として彼を崇拝する", en: "adore him as a god", highlightWord: "adore" },
            { id: 1764, word: "yearn", jp: "自由を切望する", en: "yearn for freedom", highlightWord: "yearn" },
            { id: 1765, word: "undermine", jp: "アメリカの立場を弱める", en: "undermine the US position", highlightWord: "undermine" },
            { id: 1766, word: "suck", jp: "人間の血を吸う", en: "suck blood from humans", highlightWord: "suck" },
            { id: 1767, word: "pledge", jp: "彼らを支持することを誓う", en: "pledge to support them", highlightWord: "pledge" },
            { id: 1768, word: "intrude", jp: "彼のプライバシーに立ち入る", en: "intrude on his privacy", highlightWord: "intrude" },
            { id: 1769, word: "sue", jp: "医者を訴える", en: "sue a doctor", highlightWord: "sue" },
            { id: 1770, word: "distort", jp: "事実を歪曲する", en: "distort the facts", highlightWord: "distort" },
            { id: 1771, word: "extinguish", jp: "火を消す", en: "extinguish the fire", highlightWord: "extinguish" },
            { id: 1772, word: "preach", jp: "群衆に説教する", en: "preach to the crowd", highlightWord: "preach" },
            { id: 1773, word: "curb", jp: "人口増加を抑制する", en: "curb population growth", highlightWord: "curb" },
            { id: 1774, word: "withstand", jp: "高温に耐える", en: "withstand high temperatures", highlightWord: "withstand" },
            { id: 1775, word: "dip", jp: "ソースに肉をひたす", en: "dip the meat in the sauce", highlightWord: "dip" },
            { id: 1776, word: "recite", jp: "詩を暗唱する", en: "recite poetry", highlightWord: "recite" },
            { id: 1777, word: "thrust", jp: "彼のポケットにお金を押し込む", en: "thrust the money into his pocket", highlightWord: "thrust" },
            { id: 1778, word: "plead", jp: "彼女に戻るよう嘆願する", en: "plead with her to come back", highlightWord: "plead" },
            { id: 1779, word: "humiliate", jp: "人前で彼に恥をかかせる", en: "humiliate him in front of others", highlightWord: "humiliate" },
            { id: 1780, word: "discharge", jp: "川に廃水を放出する", en: "discharge waste into rivers", highlightWord: "discharge" },
            { id: 1781, word: "condemn", jp: "彼の振る舞いを非難する", en: "condemn his behavior", highlightWord: "condemn" },
            { id: 1782, word: "retrieve", jp: "情報を検索する", en: "retrieve information", highlightWord: "retrieve" },
            { id: 1783, word: "shrug", jp: "肩をすくめる", en: "shrug your shoulders", highlightWord: "shrug" },
            { id: 1784, word: "evoke", jp: "反応を呼び起こす", en: "evoke a response", highlightWord: "evoke" },
            { id: 1785, word: "fetch", jp: "川から水を取ってくる", en: "fetch water from the river", highlightWord: "fetch" },
            { id: 1786, word: "flatter", jp: "上司におせじを言う", en: "flatter the boss", highlightWord: "flatter" },
            { id: 1787, word: "prose", jp: "散文と詩を書く", en: "write prose and poetry", highlightWord: "prose" },
            { id: 1788, word: "textile", jp: "織物工業", en: "the textile industry", highlightWord: "textile" },
            { id: 1789, word: "timber", jp: "材木を切る", en: "cut timber", highlightWord: "timber" },
            { id: 1790, word: "masterpiece", jp: "フランス美術の傑作", en: "masterpieces of French art", highlightWord: "masterpieces" },
            { id: 1791, word: "riot", jp: "反政府の暴動", en: "an anti-government riot", highlightWord: "riot" },
            { id: 1792, word: "carriage", jp: "列車の車両", en: "a train carriage", highlightWord: "carriage" },
            { id: 1793, word: "apparatus", jp: "呼吸装置", en: "breathing apparatus", highlightWord: "apparatus" },
            { id: 1794, word: "fuss", jp: "くだらないことに大騒ぎする", en: "make a fuss about nothing", highlightWord: "fuss" },
            { id: 1795, word: "deficiency", jp: "ビタミンの欠乏", en: "a vitamin deficiency", highlightWord: "deficiency" },
            { id: 1796, word: "heir", jp: "財産の相続人", en: "the heir to a fortune", highlightWord: "heir" },
            { id: 1797, word: "equator", jp: "赤道直下のジャングル", en: "a jungle at the equator", highlightWord: "equator" },
            { id: 1798, word: "petroleum", jp: "石油を輸入する", en: "import petroleum", highlightWord: "petroleum" },
            { id: 1799, word: "witch", jp: "邪悪な魔女", en: "an evil witch", highlightWord: "witch" },
            { id: 1800, word: "vapor", jp: "水が蒸気に変わる", en: "Water changes into vapor.", highlightWord: "vapor" },
            { id: 1801, word: "probe", jp: "宇宙探査機", en: "a space probe", highlightWord: "probe" },
            { id: 1802, word: "expertise", jp: "プログラミングの専門知識", en: "expertise in programming", highlightWord: "expertise" },
            { id: 1803, word: "scorn", jp: "軽蔑のまなざし", en: "a look of scorn", highlightWord: "scorn" },
            { id: 1804, word: "prophet", jp: "聖書の預言者", en: "the prophets of the Bible", highlightWord: "prophets" },
            { id: 1805, word: "breeze", jp: "海からの涼しいそよ風", en: "a cool breeze from the sea", highlightWord: "breeze" },
            { id: 1806, word: "sin", jp: "罪に対する罰", en: "punishment for sin", highlightWord: "sin" },
            { id: 1807, word: "surge", jp: "血糖の急増", en: "a surge in blood sugar", highlightWord: "surge" },
            { id: 1808, word: "complement", jp: "医療を補うもの", en: "a complement to medical treatment", highlightWord: "complement" },
            { id: 1809, word: "queue", jp: "一列で待つ", en: "wait in a queue", highlightWord: "queue" },
            { id: 1810, word: "stake", jp: "賭け金の高いポーカー", en: "a high-stakes poker game", highlightWord: "stakes" },
            { id: 1811, word: "ambassador", jp: "駐日フランス大使", en: "the French ambassador to Japan", highlightWord: "ambassador" },
            { id: 1812, word: "jury", jp: "裁判官と陪審員(団)", en: "the judge and jury", highlightWord: "jury" },
            { id: 1813, word: "cluster", jp: "ニューロンの集団", en: "a cluster of neurons", highlightWord: "cluster" },
            { id: 1814, word: "lump", jp: "頭のこぶ", en: "a lump on the head", highlightWord: "lump" },
            { id: 1815, word: "meadow", jp: "緑の牧草地", en: "the green meadow", highlightWord: "meadow" },
            { id: 1816, word: "feat", jp: "すばらしい偉業をなしとげる", en: "accomplish a remarkable feat", highlightWord: "feat" },
            { id: 1817, word: "temperament", jp: "芸術的な気質", en: "artistic temperament", highlightWord: "temperament" },
            { id: 1818, word: "chill", jp: "寒気を感じる", en: "feel a chill", highlightWord: "chill" },
            { id: 1819, word: "appliance", jp: "電気器具", en: "electrical appliances", highlightWord: "appliances" },
            { id: 1820, word: "predecessor", jp: "彼の前任の経営者", en: "his predecessor as manager", highlightWord: "predecessor" },
            { id: 1821, word: "entity", jp: "独立した存在としての子供", en: "a child as a separate entity", highlightWord: "entity" },
            { id: 1822, word: "hospitality", jp: "あたたかいもてなしを受ける", en: "receive warm hospitality", highlightWord: "hospitality" },
            { id: 1823, word: "narrative", jp: "彼の旅行の話", en: "a narrative of his journey", highlightWord: "narrative" },
            { id: 1824, word: "segment", jp: "住民のほんの一部分", en: "a small segment of the population", highlightWord: "segment" },
            { id: 1825, word: "catastrophe", jp: "大災害を防止する", en: "prevent a catastrophe", highlightWord: "catastrophe" },
            { id: 1826, word: "monarch", jp: "イギリスの君主", en: "the British monarch", highlightWord: "monarch" },
            { id: 1827, word: "constraint", jp: "時間的制約があるので", en: "due to time constraints", highlightWord: "constraints" },
            { id: 1828, word: "amendment", jp: "法律の改正", en: "an amendment to the law", highlightWord: "amendment" },
            { id: 1829, word: "cosmos", jp: "宇宙の構造", en: "the structure of the cosmos", highlightWord: "cosmos" },
            { id: 1830, word: "aisle", jp: "通路を歩く", en: "walk down the aisle", highlightWord: "aisle" },
            { id: 1831, word: "hierarchy", jp: "階級制度の頂点", en: "the top of the hierarchy", highlightWord: "hierarchy" },
            { id: 1832, word: "toll", jp: "高速道路の通行料", en: "an expressway toll", highlightWord: "toll" },
            { id: 1833, word: "transaction", jp: "その会社との取引", en: "a transaction with the company", highlightWord: "transaction" },
            { id: 1834, word: "burglar", jp: "その家に強盗が入った", en: "A burglar broke into the house.", highlightWord: "burglar" },
            { id: 1835, word: "tyranny", jp: "圧政に耐える", en: "put up with tyranny", highlightWord: "tyranny" },
            { id: 1836, word: "parasite", jp: "動物寄生生物", en: "an animal parasite", highlightWord: "parasite" },
            { id: 1837, word: "intuition", jp: "女の直感", en: "women’s intuition", highlightWord: "intuition" },
            { id: 1838, word: "communist", jp: "元共産主義の国々", en: "former communist countries", highlightWord: "communist" },
            { id: 1839, word: "legacy", jp: "ルネサンスの遺産", en: "a legacy of the Renaissance", highlightWord: "legacy" },
            { id: 1840, word: "vein", jp: "額の静脈(青筋)", en: "the veins in the forehead", highlightWord: "veins" },
            { id: 1841, word: "discourse", jp: "政治についての論説", en: "a discourse on politics", highlightWord: "discourse" },
            { id: 1842, word: "dairy", jp: "乳製品", en: "dairy products", highlightWord: "dairy" },
            { id: 1843, word: "artifact", jp: "アジアの美術と工芸品", en: "Asian art and artifacts", highlightWord: "artifacts" },
            { id: 1844, word: "outlet", jp: "欲求不満のはけ口", en: "an outlet for frustration", highlightWord: "outlet" },
            { id: 1845, word: "apprehension", jp: "不安そうに見つめる", en: "watch with apprehension", highlightWord: "apprehension" },
            { id: 1846, word: "melancholy", jp: "憂うつな気分", en: "a mood of melancholy", highlightWord: "melancholy" },
            { id: 1847, word: "novelty", jp: "目新しさの追求", en: "the quest for novelty", highlightWord: "novelty" },
            { id: 1848, word: "specimen", jp: "珍しい植物の標本", en: "a specimen of a rare plant", highlightWord: "specimen" },
            { id: 1849, word: "hygiene", jp: "よい衛生習慣", en: "good hygiene practices", highlightWord: "hygiene" },
            { id: 1850, word: "guerrilla", jp: "ゲリラ戦術を使う", en: "use guerrilla tactics", highlightWord: "guerrilla" },
            { id: 1851, word: "monopoly", jp: "茶の市場の独占", en: "a monopoly on the tea market", highlightWord: "monopoly" },
            { id: 1852, word: "token", jp: "我々の友情の印として", en: "as a token of our friendship", highlightWord: "token" },
            { id: 1853, word: "aristocracy", jp: "イギリスの貴族階級", en: "the English aristocracy", highlightWord: "aristocracy" },
            { id: 1854, word: "revenge", jp: "敵に復讐する", en: "take revenge on an enemy", highlightWord: "revenge" },
            { id: 1855, word: "activist", jp: "人権活動家", en: "a human rights activist", highlightWord: "activist" },
            { id: 1856, word: "rhetoric", jp: "中身のない美辞麗句", en: "empty rhetoric", highlightWord: "rhetoric" },
            { id: 1857, word: "entrepreneur", jp: "成功した起業家", en: "a successful entrepreneur", highlightWord: "entrepreneur" },
            { id: 1858, word: "census", jp: "10年毎に国勢調査をおこなう", en: "take a census every ten years", highlightWord: "census" },
            { id: 1859, word: "verge", jp: "絶滅の瀬戸際にいる", en: "be on the verge of extinction", highlightWord: "verge" },
            { id: 1860, word: "advent", jp: "インターネットの出現", en: "the advent of the Internet", highlightWord: "advent" },
            { id: 1861, word: "analogy", jp: "心臓とポンプの類似点", en: "an analogy between the heart and a pump", highlightWord: "analogy" },
            { id: 1862, word: "irrigation", jp: "かんがいシステム", en: "irrigation systems", highlightWord: "irrigation" },
            { id: 1863, word: "coverage", jp: "メディアによるその事故の報道", en: "media coverage of the accident", highlightWord: "coverage" },
            { id: 1864, word: "cuisine", jp: "伝統的なフランス料理", en: "traditional French cuisine", highlightWord: "cuisine" },
            { id: 1865, word: "menace", jp: "世界平和に対する脅威", en: "a menace to world peace", highlightWord: "menace" },
            { id: 1866, word: "peril", jp: "道路の危険", en: "the perils of the road", highlightWord: "perils" },
            { id: 1867, word: "limb", jp: "手足が長い", en: "have long limbs", highlightWord: "limbs" },
            { id: 1868, word: "assault", jp: "敵基地への攻撃", en: "assault on the enemy's base", highlightWord: "assault" },
            { id: 1869, word: "hatred", jp: "戦争に対する憎しみ", en: "hatred of war", highlightWord: "hatred" },
            { id: 1870, word: "autonomy", jp: "患者の自主性", en: "patient autonomy", highlightWord: "autonomy" },
            { id: 1871, word: "cram", jp: "塾に通う", en: "go to cram school", highlightWord: "cram" },
            { id: 1872, word: "subsidy", jp: "政府の補助金", en: "a government subsidy", highlightWord: "subsidy" },
            { id: 1873, word: "empathy", jp: "他者への共感", en: "empathy for others", highlightWord: "empathy" },
            { id: 1874, word: "slang", jp: "俗語表現", en: "slang expressions", highlightWord: "slang" },
            { id: 1875, word: "posture", jp: "よい姿勢を保つ", en: "maintain good posture", highlightWord: "posture" },
            { id: 1876, word: "ideology", jp: "政治的なイデオロギー", en: "a political ideology", highlightWord: "ideology" },
            { id: 1877, word: "curse", jp: "富は災いのもとになりうる", en: "Wealth can be a curse.", highlightWord: "curse" },
            { id: 1878, word: "tumor", jp: "脳腫瘍がある", en: "have a brain tumor", highlightWord: "tumor" },
            { id: 1879, word: "intersection", jp: "交差点で右に曲がる", en: "turn right at the intersection", highlightWord: "intersection" },
            { id: 1880, word: "duration", jp: "契約の期間", en: "the duration of the contract", highlightWord: "duration" },
            { id: 1881, word: "deforestation", jp: "アマゾンの森林破壊", en: "deforestation in the Amazon", highlightWord: "deforestation" },
            { id: 1882, word: "precaution", jp: "火事に用心する", en: "take precautions against fires", highlightWord: "precautions" },
            { id: 1883, word: "bunch", jp: "ひとたばの花", en: "a bunch of flowers", highlightWord: "bunch" },
            { id: 1884, word: "shortcoming", jp: "彼女の欠点を我慢する", en: "put up with her shortcomings", highlightWord: "shortcomings" },
            { id: 1885, word: "aspiration", jp: "芸術家になりたいという熱望", en: "aspirations to be an artist", highlightWord: "aspirations" },
            { id: 1886, word: "psychiatrist", jp: "心理学者と精神科医", en: "psychologists and psychiatrists", highlightWord: "psychiatrists" },
            { id: 1887, word: "shipping", jp: "包装と発送", en: "packaging and shipping", highlightWord: "shipping" },
            { id: 1888, word: "Senator", jp: "合衆国上院議員", en: "a United States Senator", highlightWord: "Senator" },
            { id: 1889, word: "statesman", jp: "国際的な政治家", en: "an international statesman", highlightWord: "statesman" },
            { id: 1890, word: "subordinate", jp: "部下に指示する", en: "instruct a subordinate", highlightWord: "subordinate" },
            { id: 1891, word: "vacuum", jp: "空白を埋める", en: "fill a vacuum", highlightWord: "vacuum" },
            { id: 1892, word: "quest", jp: "真理の探究", en: "the quest for the truth", highlightWord: "quest" },
            { id: 1893, word: "meditation", jp: "仏教の瞑想", en: "Buddhist meditation", highlightWord: "meditation" },
            { id: 1894, word: "subscriber", jp: "その事業の加入者", en: "subscribers to the service", highlightWord: "subscribers" },
            { id: 1895, word: "riddle", jp: "謎を解く", en: "solve a riddle", highlightWord: "riddle" },
            { id: 1896, word: "rag", jp: "ぼろを着ている", en: "be dressed in rags", highlightWord: "rags" },
            { id: 1897, word: "rust", jp: "さびで覆われる", en: "be covered with rust", highlightWord: "rust" },
            { id: 1898, word: "sanitation", jp: "公衆衛生", en: "public sanitation", highlightWord: "sanitation" },
            { id: 1899, word: "midst", jp: "授業のまっただ中に", en: "in the midst of the lecture", highlightWord: "midst" },
            { id: 1900, word: "mischief", jp: "子供時代のいたずら", en: "childhood mischief", highlightWord: "mischief" },
            { id: 1901, word: "proficiency", jp: "英語検定試験", en: "an English proficiency test", highlightWord: "proficiency" },
            { id: 1902, word: "recollection", jp: "過去の記憶がない", en: "have no recollection of the past", highlightWord: "recollection" },
            { id: 1903, word: "latitude", jp: "北緯38度", en: "38 degrees north latitude", highlightWord: "latitude" },
            { id: 1904, word: "friction", jp: "二国間の摩擦", en: "friction between the two countries", highlightWord: "friction" },
            { id: 1905, word: "botanist", jp: "植物学者は植物を研究する", en: "Botanists study plants.", highlightWord: "Botanists" },
            { id: 1906, word: "heredity", jp: "メンデルの遺伝の法則", en: "Mendel's laws of heredity", highlightWord: "heredity" },
            { id: 1907, word: "contempt", jp: "権威に対する軽蔑", en: "contempt for authority", highlightWord: "contempt" },
            { id: 1908, word: "anatomy", jp: "ヒトの脳の構造", en: "the anatomy of the human brain", highlightWord: "anatomy" },
            { id: 1909, word: "integrity", jp: "誠実な人", en: "a man of integrity", highlightWord: "integrity" },
            { id: 1910, word: "cargo", jp: "貨物船", en: "a cargo ship", highlightWord: "cargo" },
            { id: 1911, word: "bribe", jp: "わいろを受け取る", en: "take a bribe", highlightWord: "bribe" },
            { id: 1912, word: "eruption", jp: "大規模な火山の噴火", en: "a massive volcanic eruption", highlightWord: "eruption" },
            { id: 1913, word: "funeral", jp: "結婚式と葬式", en: "weddings and funerals", highlightWord: "funerals" },
            { id: 1914, word: "deficit", jp: "アメリカの貿易赤字", en: "America's trade deficit", highlightWord: "deficit" },
            { id: 1915, word: "bulk", jp: "人口の大部分", en: "the bulk of the population", highlightWord: "bulk" },
            { id: 1916, word: "millionaire", jp: "百万長者と結婚する方法", en: "how to marry a millionaire", highlightWord: "millionaire" },
            { id: 1917, word: "ash", jp: "燃えて灰になる", en: "be burned to ashes", highlightWord: "ashes" },
            { id: 1918, word: "realm", jp: "科学の領域外", en: "outside the realm of science", highlightWord: "realm" },
            { id: 1919, word: "plantation", jp: "バナナ農園の労働者", en: "workers on banana plantations", highlightWord: "plantations" },
            { id: 1920, word: "plow", jp: "すきを持った農民", en: "a farmer with his plow", highlightWord: "plow" },
            { id: 1921, word: "vending", jp: "自動販売機で飲み物を買う", en: "buy a drink from a vending machine", highlightWord: "vending" },
            { id: 1922, word: "orphan", jp: "孤児の世話をする", en: "look after orphans", highlightWord: "orphans" },
            { id: 1923, word: "neuron", jp: "ニューロン間の結合", en: "connections between neurons", highlightWord: "neurons" },
            { id: 1924, word: "vegetation", jp: "その地域の植生を破壊する", en: "destroy the vegetation in the area", highlightWord: "vegetation" },
            { id: 1925, word: "warrior", jp: "勇敢な戦士", en: "a brave warrior", highlightWord: "warrior" },
            { id: 1926, word: "mutation", jp: "遺伝子の突然変異", en: "a genetic mutation", highlightWord: "mutation" },
            { id: 1927, word: "sewage", jp: "その都市の下水設備", en: "the city's sewage system", highlightWord: "sewage" },
            { id: 1928, word: "paradigm", jp: "新しい理論的枠組を提起する", en: "propose a new paradigm", highlightWord: "paradigm" },
            { id: 1929, word: "Protocol", jp: "京都議定書", en: "the Kyoto Protocol", highlightWord: "Protocol" },
            { id: 1930, word: "skyscraper", jp: "100階の超高層ビルを建てる", en: "build a hundred-story skyscraper", highlightWord: "skyscraper" },
            { id: 1931, word: "accord", jp: "彼の意見は私と一致する", en: "His opinion is in accord with mine.", highlightWord: "accord" },
            { id: 1932, word: "bureaucrat", jp: "政府の官僚", en: "government bureaucrats", highlightWord: "bureaucrats" },
            { id: 1933, word: "array", jp: "非常に多彩なスパイス", en: "a vast array of spices", highlightWord: "array" },
            { id: 1934, word: "clash", jp: "文明同士の衝突", en: "a clash of civilizations", highlightWord: "clash" },
            { id: 1935, word: "torture", jp: "恐ろしい拷問に耐える", en: "endure terrible torture", highlightWord: "torture" },
            { id: 1936, word: "reign", jp: "ヴィクトリア女王の統治", en: "Queen Victoria's reign", highlightWord: "reign" },
            { id: 1937, word: "thesis", jp: "卒業論文", en: "a graduation thesis", highlightWord: "thesis" },
            { id: 1938, word: "digit", jp: "4桁の数字", en: "a four-digit number", highlightWord: "digit" },
            { id: 1939, word: "agenda", jp: "政治的課題", en: "a political agenda", highlightWord: "agenda" },
            { id: 1940, word: "onset", jp: "認知症の発症", en: "the onset of dementia", highlightWord: "onset" },
            { id: 1941, word: "peasant", jp: "インドの土地を持たない小作農", en: "landless peasants in India", highlightWord: "peasants" },
            { id: 1942, word: "ultraviolet", jp: "有害な紫外線", en: "harmful ultraviolet light", highlightWord: "ultraviolet" },
            { id: 1943, word: "renowned", jp: "世界的に有名な歌手", en: "a world-renowned singer", highlightWord: "renowned" },
            { id: 1944, word: "transparent", jp: "透き通った絹のナイトガウン", en: "a transparent silk nightgown", highlightWord: "transparent" },
            { id: 1945, word: "dim", jp: "薄暗い明かりで本を読む", en: "read in dim light", highlightWord: "dim" },
            { id: 1946, word: "legitimate", jp: "正当な要求", en: "a legitimate claim", highlightWord: "legitimate" },
            { id: 1947, word: "adverse", jp: "地球温暖化の悪影響", en: "the adverse effect of global warming", highlightWord: "adverse" },
            { id: 1948, word: "swift", jp: "すばやい反応", en: "a swift reaction", highlightWord: "swift" },
            { id: 1949, word: "naive", jp: "世間知らずの若者", en: "naive young people", highlightWord: "naive" },
            { id: 1950, word: "dumb", jp: "私は見かけほどばかではない", en: "I'm not as dumb as I look.", highlightWord: "dumb" },
            { id: 1951, word: "gloomy", jp: "暗い見通し", en: "gloomy prospects", highlightWord: "gloomy" },
            { id: 1952, word: "furious", jp: "父は私に激怒した", en: "My father was furious with me.", highlightWord: "furious" },
            { id: 1953, word: "earnest", jp: "まじめな努力をする", en: "make an earnest effort", highlightWord: "earnest" },
            { id: 1954, word: "terrific", jp: "何とすばらしい考えだろう", en: "What a terrific idea!", highlightWord: "terrific" },
            { id: 1955, word: "vertical", jp: "垂直な岩壁", en: "a vertical wall of rock", highlightWord: "vertical" },
            { id: 1956, word: "wicked", jp: "邪悪な欲望", en: "a wicked desire", highlightWord: "wicked" },
            { id: 1957, word: "subjective", jp: "主観的な印象", en: "a subjective impression", highlightWord: "subjective" },
            { id: 1958, word: "enlightened", jp: "進んだ考えの若者たち", en: "enlightened young people", highlightWord: "enlightened" },
            { id: 1959, word: "authentic", jp: "本物のイタリア料理", en: "authentic Italian food", highlightWord: "authentic" },
            { id: 1960, word: "brutal", jp: "残忍な殺人事件", en: "a brutal murder", highlightWord: "brutal" },
            { id: 1961, word: "dizzy", jp: "立ち上がるとめまいがする", en: "I feel dizzy when I stand up.", highlightWord: "dizzy" },
            { id: 1962, word: "sheer", jp: "まったくの幸運", en: "sheer good luck", highlightWord: "sheer" },
            { id: 1963, word: "naughty", jp: "いたずらな少年", en: "a naughty little boy", highlightWord: "naughty" },
            { id: 1964, word: "damp", jp: "湿ったタオルでふく", en: "wipe with a damp towel", highlightWord: "damp" },
            { id: 1965, word: "static", jp: "静電気", en: "static electricity", highlightWord: "static" },
            { id: 1966, word: "doomed", jp: "その計画は失敗する運命にある", en: "The plan is doomed to failure.", highlightWord: "doomed" },
            { id: 1967, word: "respiratory", jp: "急性呼吸器病", en: "acute respiratory disease", highlightWord: "respiratory" },
            { id: 1968, word: "innumerable", jp: "無数の点で異なる", en: "differ in innumerable ways", highlightWord: "innumerable" },
            { id: 1969, word: "clumsy", jp: "私の不器用な指", en: "my clumsy fingers", highlightWord: "clumsy" },
            { id: 1970, word: "aesthetic", jp: "美的感性", en: "aesthetic sensibility", highlightWord: "aesthetic" },
            { id: 1971, word: "obsessed", jp: "ダイエットにとりつかれている", en: "be obsessed with dieting", highlightWord: "obsessed" },
            { id: 1972, word: "detached", jp: "世間から切り離された生活", en: "a life detached from the world", highlightWord: "detached" },
            { id: 1973, word: "wrecked", jp: "難破した船", en: "a wrecked ship", highlightWord: "wrecked" },
            { id: 1974, word: "reckless", jp: "彼の無謀な運転", en: "his reckless driving", highlightWord: "reckless" },
            { id: 1975, word: "arrogant", jp: "あいつのごう慢な態度", en: "his arrogant attitude", highlightWord: "arrogant" },
            { id: 1976, word: "preoccupied", jp: "その問題で頭がいっぱいだ", en: "be preoccupied with the problem", highlightWord: "preoccupied" },
            { id: 1977, word: "gigantic", jp: "巨大な宇宙船", en: "a gigantic spaceship", highlightWord: "gigantic" },
            { id: 1978, word: "conspicuous", jp: "最も顕著な例", en: "the most conspicuous example", highlightWord: "conspicuous" },
            { id: 1979, word: "slender", jp: "長い髪のすらりとした女の子", en: "a slender girl with long hair", highlightWord: "slender" },
            { id: 1980, word: "manifest", jp: "明らかな誤り", en: "a manifest mistake", highlightWord: "manifest" },
            { id: 1981, word: "tidy", jp: "部屋をきちんとしておく", en: "keep the room tidy", highlightWord: "tidy" },
            { id: 1982, word: "skeptical", jp: "懐疑的な人生観", en: "a skeptical view of life", highlightWord: "skeptical" },
            { id: 1983, word: "notorious", jp: "悪名高い犯罪", en: "a notorious crime", highlightWord: "notorious" },
            { id: 1984, word: "anonymous", jp: "匿名の手紙", en: "an anonymous letter", highlightWord: "anonymous" },
            { id: 1985, word: "monotonous", jp: "単調な学校生活", en: "a monotonous school life", highlightWord: "monotonous" },
            { id: 1986, word: "ample", jp: "学習する機会が豊富にある", en: "have ample opportunity to learn", highlightWord: "ample" },
            { id: 1987, word: "trim", jp: "こぎれいな服装", en: "a trim appearance", highlightWord: "trim" },
            { id: 1988, word: "savage", jp: "野蛮な暴力", en: "savage violence", highlightWord: "savage" },
            { id: 1989, word: "coherent", jp: "論理的に一貫した制度", en: "a logically coherent system", highlightWord: "coherent" },
            { id: 1990, word: "eloquent", jp: "雄弁な演説", en: "an eloquent speech", highlightWord: "eloquent" },
            { id: 1991, word: "foul", jp: "不快なにおいのするガス", en: "a foul-smelling gas", highlightWord: "foul" },
            { id: 1992, word: "juvenile", jp: "青少年の犯罪の増加", en: "a rise in juvenile crime", highlightWord: "juvenile" },
            { id: 1993, word: "compulsory", jp: "義務教育", en: "compulsory education", highlightWord: "compulsory" },
            { id: 1994, word: "prone", jp: "燃えやすい", en: "be prone to catch fire", highlightWord: "prone" },
            { id: 1995, word: "arbitrary", jp: "勝手な決定", en: "an arbitrary decision", highlightWord: "arbitrary" },
            { id: 1996, word: "ingenious", jp: "独創的な設計", en: "an ingenious design", highlightWord: "ingenious" },
            { id: 1997, word: "divine", jp: "神聖なる王の権利", en: "the divine right of kings", highlightWord: "divine" },
            { id: 1998, word: "tender", jp: "やさしい笑顔", en: "a tender smile", highlightWord: "tender" },
            { id: 1999, word: "outraged", jp: "彼の振る舞いに憤慨している", en: "be outraged by his behavior", highlightWord: "outraged" },
            { id: 2000, word: "intrinsic", jp: "金の本来の価値", en: "the intrinsic value of gold", highlightWord: "intrinsic" },
            { id: 2001, word: "paralyzed", jp: "下半身が麻痺している", en: "be paralyzed from the waist down", highlightWord: "paralyzed" },
            { id: 2002, word: "compatible", jp: "彼らの価値観に適合する", en: "be compatible with their values", highlightWord: "compatible" },
            { id: 2003, word: "patriotic", jp: "愛国的なスローガンを叫ぶ", en: "shout patriotic slogans", highlightWord: "patriotic" },
            { id: 2004, word: "eminent", jp: "名高い科学者", en: "an eminent scientist", highlightWord: "eminent" },
            { id: 2005, word: "potent", jp: "強力な武器", en: "a potent weapon", highlightWord: "potent" },
            { id: 2006, word: "insane", jp: "完全に正気を失っている", en: "be completely insane", highlightWord: "insane" },
            { id: 2007, word: "staple", jp: "主食", en: "a staple food", highlightWord: "staple" },
            { id: 2008, word: "secondhand", jp: "間接喫煙", en: "secondhand smoke", highlightWord: "secondhand" },
            { id: 2009, word: "indigenous", jp: "オーストラリアの先住民", en: "indigenous peoples of Australia", highlightWord: "indigenous" },
            { id: 2010, word: "utmost", jp: "最も重要である", en: "be of the utmost importance", highlightWord: "utmost" },
            { id: 2011, word: "integral", jp: "社会の不可欠な部分", en: "an integral part of society", highlightWord: "integral" },
            { id: 2012, word: "intricate", jp: "複雑な模様", en: "intricate pattern", highlightWord: "intricate" },
            { id: 2013, word: "demographic", jp: "人口統計の変化", en: "demographic changes", highlightWord: "demographic" },
            { id: 2014, word: "mighty", jp: "強力な王", en: "a mighty king", highlightWord: "mighty" },
            { id: 2015, word: "intact", jp: "その建物は無傷のままだ", en: "The building remains intact.", highlightWord: "intact" },
            { id: 2016, word: "intent", jp: "彼と結婚する決意をしている", en: "be intent on marrying him", highlightWord: "intent" },
            { id: 2017, word: "intriguing", jp: "非常に興味深い問題", en: "a very intriguing question", highlightWord: "intriguing" },
            { id: 2018, word: "merry", jp: "陽気なメリーと結婚する", en: "marry merry Mary", highlightWord: "merry" },
            { id: 2019, word: "perpetual", jp: "永続する平和", en: "perpetual peace", highlightWord: "perpetual" },
            { id: 2020, word: "spinal", jp: "脊椎のけが", en: "a spinal injury", highlightWord: "spinal" },
            { id: 2021, word: "susceptible", jp: "病気にかかりやすい", en: "be susceptible to disease", highlightWord: "susceptible" },
            { id: 2022, word: "mandatory", jp: "義務的な安全基準", en: "mandatory standards for safety", highlightWord: "mandatory" },
            { id: 2023, word: "upright", jp: "まっすぐに立つ", en: "stand upright", highlightWord: "upright" },
            { id: 2024, word: "abruptly", jp: "不意に停止する", en: "stop abruptly", highlightWord: "abruptly" },
            { id: 2025, word: "Conversely", jp: "彼は犬好きだ。逆に私は猫好きだ", en: "He's a dog lover. Conversely, I'm a cat lover.", highlightWord: "Conversely" },
            { id: 2026, word: "predominantly", jp: "主に女性の仕事", en: "predominantly female jobs", highlightWord: "predominantly" },
            { id: 2027, word: "lest", jp: "忘れないように彼は書き留めた", en: "He wrote it down lest he forget.", highlightWord: "lest" }
        ];


        PHRASE_DATA.forEach(it => { it.kind = "vocab"; it.key = it.id; it.speak = it.en; });

        // ===== 暗唱例文データ（()=省略可 / {a|b}=別解 / ||=別の言い方） =====
        const SENT_RAW = [[1,"{Bill is a high school student.|Bill {is not|isn't} a high school student.}","ビルは高校生です / 高校生ではありません。"],[2,"{My mother can drive a car.|My mother {cannot|can't} drive a car.}","母は車の運転ができます / できません。"],[3,"{I know her address.|I {do not|don't} know her address.}","私は彼女の住所を知っています / 知りません。"],[4,"Is this Bill's bag? — {Yes, it is.|No, it isn't.}","これはビルのかばんですか。―はい、そうです。/ いいえ、ちがいます。"],[5,"Can Emily speak Japanese well? — {Yes, she can.|No, she can't.}","エミリーは日本語をじょうずに話せますか。―はい、話せます。/ いいえ、話せません。"],[6,"Does Ann go to school by train? — {Yes, she does.|No, she doesn't.}","アンは電車通学ですか。―はい、そうです。/ いいえ、ちがいます。"],[7,"Didn't you visit New York? — {Yes, I did.|No, I didn't.}","ニューヨークには行かなかったのですか。―いいえ、行きました。/ はい、行きませんでした。"],[8,"Are you going by air or by train? — (I'm going) By train.","飛行機で行きますか、電車で行きますか。―電車で行きます。"],[9,"Who painted this picture? — John did.","だれがこの絵を描いたのですか。―ジョンが描きました。"],[10,"What do you want for your birthday? — I want a PC.","誕生日に何が欲しいの？―パソコンが欲しいな。"],[11,"When will you be back? — (I'll be back) By five.","いつ戻ってきますか。―5時までには戻ってきます。"],[12,"It is very cold today, isn't it? — Yes, it is.","今日はとても寒いですね。―ええ、そうですね。"],[13,"Tom doesn't like math, does he? — Yes, he does.","トムは数学が好きではないんですね。―いいえ、好きですよ。"],[14,"Listen to me carefully.","私の言うことを注意して聞きなさい。"],[15,"Be careful! The cup is very hot.","気をつけて！カップがとても熱いから。"],[16,"Don't give up. Try it again.","あきらめてはいけません。もう一度やってごらん。"],[17,"Don't be so noisy, please.","どうかそんなに騒がないでください。"],[18,"Let's play tennis. — {Sure.|Sorry, I can't.}","テニスをしようよ。―うん、やろう。/ ごめん、できないんだ。"],[19,"How big this steak is!","このステーキはなんて大きいんだろう。"],[20,"What a good swimmer (he is)!","(彼は)なんて水泳がじょうずなんだろう。"],[21,"Emily smiled.","エミリーはにっこり笑った。"],[22,"Our school day begins at eight thirty.","私たちの学校は8時半に始まります。"],[23,"We are high school students.","私たちは高校生です。"],[24,"My sister became a teacher.","姉は教師になりました。"],[25,"Your father looks young for his age.","あなたのお父さんは年齢のわりに若く見える。"],[26,"Andy remained silent all day.","アンディは1日中黙ったままだった。"],[27,"I feel great today.","今日は気分がいい[気分よく感じる]。"],[28,"I got this trumpet from my father.","私はこのトランペットを父からもらいました。"],[29,"My friends sometimes give me advice.","友人たちはときどき私にアドバイスをくれる。"],[30,"Kate bought her father a tie.","ケイトはお父さんにネクタイを買ってあげた。"],[31,"I asked the doctor some questions.","私は医師に少し質問をした。"],[32,"The present made her happy.","そのプレゼントは彼女を幸せにした / 喜ばせた[→そのプレゼントをもらって彼女は喜んだ]。"],[33,"You must keep your desk clean.","君は机をいつもきれいにしておかなければなりません。"],[34,"My friends call me Meg.","友人たちは私をメグと呼びます。"],[35,"I found this book very interesting.","私はこの本がとてもおもしろいとわかった[→この本を読んだらとてもおもしろかった]。"],[36,"There is a swimming pool near my house.","私の家の近くにスイミング・プールがあります。"],[37,"I found the book easily.","私はその本を容易に見つけた。"],[38,"I found the book easy.","私はその本が易しいとわかった[→読んでみたらその本は易しかった]。"],[39,"I found her a good guidebook.","私は彼女によいガイドブックを見つけてあげた。"],[40,"We discussed the problem for an hour.","私たちはその問題について1時間話し合った。"],[41,"The bus started from Tokyo for Fukuoka.","バスは福岡へ向けて東京を出発した。"],[42,"I explained the problem to the teacher.","私は先生にその問題を説明した。"],[43,"Mika has two dogs.","ミカはイヌを2匹飼っています。"],[44,"Ryota usually goes to school by bike.","リョウタはたいてい自転車で学校に行きます。"],[45,"The earth moves around the sun.","地球は太陽の周りを回っている。"],[46,"Peter was very shy when he was young.","ピーターは若いころはとても内気だった。"],[47,"Did you see Meg? — Yes, I saw her in the library.","メグに会いましたか。―ええ、図書館で会いました。"],[48,"I usually spent my summer vacations at my uncle's house.","私はたいてい夏休みをおじの家で過ごした。"],[49,"The leaves will turn red in two or three weeks.","2、3週間たてば、木の葉は紅葉するでしょう。"],[50,"How old will you be next year? — I'll be sixteen.","来年は何歳になりますか。―16歳になります。"],[51,"All right, {I will|I'll} do it.","よし、ぼくがやろう。"],[52,"{I am|I'm} going to see the dentist tomorrow.","明日歯医者さんに診てもらおうと思っています。"],[53,"Black clouds are gathering. It's going to rain.","黒い雲が出てきた。雨になりそうだ。"],[54,"The exams begin next Monday.","試験は今度の月曜に[月曜から]始まります。"],[55,"If it rains tomorrow, we'll go by taxi.","もし明日雨が降れば、私たちはタクシーで行きます。"],[56,"What are you doing? — I'm making travel plans.","何をしているの。―旅行の計画を立てているんだ。"],[57,"You're always looking at your smartphone.","君はいつもスマホばかり見ているね。[他に何かしてはどうか]"],[58,"We're giving a farewell party for Jim next Sunday.","今度の日曜日にジムの送別会を開きます。"],[59,"When you called me last night, I was watching a TV drama.","昨夜あなたが電話をしてきたとき、私はテレビドラマを見ていました。"],[60,"In their childhood they were always quarreling with each other.","子供のころ、彼らはいつもお互いに口げんかをしていた。"],[61,"The President was giving an interview on TV that evening.","大統領はその晩にテレビのインタビューに答えることになっていた。"],[62,"We will be flying over the Pacific about this time tomorrow.","私たちは明日の今ごろは太平洋上を飛んでいることでしょう。"],[63,"My father will be leaving for Europe next week.","父は来週ヨーロッパに向けて出発することになります。"],[64,"The train has just left.","電車はちょうど出たところだ。"],[65,"My goodness! I've lost the key to my bike.","大変だ。自転車のかぎをなくしてしまった。"],[66,"I've visited Kiyomizu-dera three times.","私は清水寺に3回行ったことがあります。"],[67,"We have lived in Chiba since last year.","私たちは昨年から(ずっと)千葉に住んでいます。"],[68,"Nami has been absent from school for three days.","ナミは3日間ずっと学校を休んでいます。"],[69,"I've been traveling in Aomori with my family for three days.","私は3日間家族と青森を旅行しています。"],[70,"The party had already finished when we got to the hall.","私たちがホールに着いたとき、パーティーはすでに終わっていた。"],[71,"Eric hadn't seen a snowfall until that day.","その日まで、エリックは雪が降るのを見たことがなかった。"],[72,"They had known each other for 15 years when they started their business together.","共同で事業を始めたとき、彼らは15年来の知り合いだった。"],[73,"I lost the watch (that) I had bought the day before.","私はその前の日に買った腕時計をなくした。"],[74,"It had been raining for three days before you came here yesterday.","あなたがたが昨日ここに来られるまで、3日間ずっと雨が降っていました。"],[75,"By this time next week we will have finished the job.","来週の今ごろまでには私たちはその仕事を終えているでしょう。"],[76,"If I read this book again, I'll have read it three times.","この本をもう1度読めば、3回読んだことになります。"],[77,"We will have lived here for ten years next month.","来月で、私たちは10年間ここで暮らしたことになります。"],[78,"Can you swim? — {Yes, I can.|No, I {cannot|can't}.}","君は泳げますか。―ええ、泳げます。/ いいえ、泳げません。"],[79,"Can you come to the meeting tomorrow?","明日ミーティングに来られますか[都合はつきますか]。"],[80,"Such accidents can happen from time to time.","そういう事故はときどき起こりうる。"],[81,"That story {can't|cannot} be true.","その話が本当のはずがない。"],[82,"Can the rumor be true? I cannot believe it.","いったいそのうわさは本当だろうか。とても信じられない。"],[83,"Can I use your eraser, Tom? — Yes, of course (you can).","トム、君の消しゴムを使ってもいい？―うん、もちろんいいよ。"],[84,"Can you wait a minute? — Sure.","ちょっと待ってくれる？―もちろん。"],[85,"May I ask you a question, Mr. Hall? — Of course, go ahead.","ホール先生、質問してもよろしいですか。―もちろん、どうぞ。"],[86,"The news may be true.","そのニュースは本当かもしれない。"],[87,"I must hand in my essay by Tuesday.","私は小論文を火曜日までに提出しなければならない。"],[88,"Must I wear a jacket at the ceremony? — {Yes, you must.|No, you don't have to.}","式典ではジャケットを着用しなければなりませんか。―ええ、しなければなりません。/ いいえ、その必要はありません。"],[89,"John came here on an overnight bus, so he must be tired.","ジョンはここまで夜行バスで来たので、疲れているにちがいない。"],[90,"The engine {will not|won't} start.","エンジンがどうしてもかからない。"],[91,"My cat will often sit in the sun for hours.","私のネコはよく何時間も日なたぼっこしている。"],[92,"Don't phone them now. They'll be having dinner.","今は電話しないように。あの人たちは食事中でしょうから。"],[93,"Jim wouldn't listen to my advice.","ジムは私の助言にどうしても耳をかそうとはしなかった。"],[94,"Emily would often stay up late when (she was) a student.","エミリーは学生のころはよく夜ふかしをしたものだった。"],[95,"Jason would be enjoying his trip now.","ジェイソンは今ごろ、旅を楽しんでいることだろう。"],[96,"{Will|Won't} you join us for a cup of coffee? — Yes, thank you.","いっしょにコーヒーを飲みませんか。―はい、ありがとう。"],[97,"Shall we eat out? — {Yes, let's.|No, let's not.}","外食しようか。―うん、そうしよう。/ いや、やめておこう。"],[98,"Shall I make you some tea? — {Yes, please.|No, thanks.}","お茶[紅茶]をいれましょうか。―はい、お願いします。/ いいえ、結構です。"],[99,"We should respect the rights of others.","我々は他人の権利を尊重すべきである。"],[100,"They should arrive there by ten o'clock.","彼らはきっと10時までにはそこに着くと思います。"],[101,"It is necessary that you should see a doctor.","君は医者に診てもらうことが必要だ。"],[102,"She insisted that we should go out of the room.","彼女は私たちに部屋から出るように強要した。"],[103,"It is surprising that she should say so.","彼女がそんなことを言うなんて驚きだ。"],[104,"You ought to get enough sleep.","君は十分な睡眠をとるべきです。"],[105,"What weather! {We had|We'd} better stay indoors today.","なんてひどい天気だ。今日は家にいるべきだな。"],[106,"In those days people used to travel on foot.","当時人々は歩いて旅をしたものだ。"],[107,"There used to be several good restaurants around here.","この辺りには以前、おいしいレストランが何軒かあった。"],[108,"The road is wet. It must have rained last night.","道がぬれている。昨夜雨が降ったにちがいない。"],[109,"I can't find my umbrella. I may have left it on the train.","傘が見つからない。電車に置き忘れたのかもしれない。"],[110,"Jim has just left. He {can't|cannot} have gone very far.","ジムはちょうど今出たところだ。そう遠くに行ったはずがない。"],[111,"You {should|ought to} have called me beforehand.","前もって電話をしておいてくれればよかったのに。"],[112,"Would you wait in line, please? — Oh, I'm sorry.","一列に並んで待っていただけませんか。―ああ、ごめんなさい。"],[113,"Could I see the picture? — Yes, of course you can.","その写真を見せていただけますか[見てもよろしいですか]。―ええ、どうぞ。"],[114,"I'd like to try on these jeans.","このジーンズを試着したいのですが。"],[115,"Would you like some milk? — Yes, please.","ミルクはいかがですか。―ええ、いただきます。"],[116,"{I would|I'd} rather walk than wait for the next bus.","次のバスを待つくらいならむしろ歩いたほうがよい。"],[117,"The news may well be true.","そのニュースはたぶん本当だろう。"],[118,"I {may|might} as well clean my room. There's nothing else to do.","部屋のそうじでもしようか。ほかに何もすることがないし。"],[119,"You only have to push the button.","君はそのボタンを押しさえすればいいんだ。"],[120,"The book is widely read.","その本はよく読まれています。"],[121,"The picture was painted by my father.","その絵は父によって描かれました。"],[122,"English and French are spoken in Canada.","カナダでは英語とフランス語が話されている。"],[123,"Many young people were killed in the war.","多くの若者がその戦争で亡くなった。"],[124,"We {were not|weren't} invited to the wedding.","私たちは結婚式に招かれませんでした。"],[125,"Was your wallet found yesterday?","君のさいふは昨日見つかったのですか。"],[126,"When was this article published?","この記事はいつ発表されたのですか。"],[127,"A lot of stars can be seen tonight.","今夜はたくさんの星が見られます。"],[128,"The farewell party will be held next month.","送別会[さよならパーティー]は来月開催されます。"],[129,"The date for the concert has already been decided.","コンサートの日はすでに決定しています。"],[130,"The restroom is being cleaned now.","お手洗いはただ今清掃中[←掃除されているところ]です。"],[131,"{I was given the watch by my brother.|The watch was given to me by my brother.}","私はその腕時計を兄にもらった。/ その腕時計は兄が私にくれたものだ。"],[132,"Roses are called the queen of flowers.","バラは花の女王と呼ばれる。"],[133,"His name is known to a lot of music lovers.","彼の名は多くの音楽愛好家に知られている。"],[134,"The top of Mt. Fuji is usually covered with snow at this time of year.","富士山の頂上は毎年この時期はたいてい雪で覆われています。"],[135,"I was surprised at the sound.","私はその音に[→その音を聞いて]驚いた。"],[136,"They say that he is a genius in soccer. || It is said that he is a genius in soccer. || He is said to be a genius in soccer.","彼はサッカーの天才だそうだ。"],[137,"I was spoken to by a stranger.","私は知らない人に話しかけられた。"],[138,"To get some exercise is good for your health. || It is good for your health to get some exercise.","運動することは健康によい。"],[139,"My goal is to win the speech contest.","私の目標はスピーチコンテストで優勝することだ。"],[140,"I want to be an IT engineer in the future.","私は将来ITエンジニアになりたい[←なることを望む]。"],[141,"I found it difficult to read this book.","この本を読むのは難しいとわかった。"],[142,"Kim pretended not to hear me.","キムは私の言うことが聞こえていないふりをした。"],[143,"Olivia was the first student to solve the problem.","オリビアは一番最初にその問題を解いた生徒でした。"],[144,"I have a lot of things to do today.","私は今日やること[←(私が)やるべきこと]がいっぱいだ。"],[145,"Please lend me something to write with.","何か書くもの[←書くための道具]を貸してください。"],[146,"My sister has the desire to study abroad.","姉は[留学したいという願望をもっている→]ぜひ留学したいと望んでいる。"],[147,"It's time to go to bed.","もう寝る時間だ。"],[148,"Bob hurried to the airport to see his friend off.","ボブは友人を見送るために空港へ急いだ。"],[149,"I'm glad to see you, James.","ジェームズ、会えてうれしいです。"],[150,"You're careless to make such a childish mistake.","こんな幼稚な間違いをするなんて[するとは]君は不注意だ。"],[151,"He {awoke|woke up} to find himself in a strange room.","彼は目が覚めてみたら見知らぬ部屋にいた。"],[152,"He tried it again, only to fail.","彼はもう1度試したが、結局失敗した。"],[153,"Your question is impossible to answer.","君の質問に答えるのは不可能だ。"],[154,"It is unusual for Meg to be late for class.","メグが授業に遅れるのは珍しいことだ。"],[155,"It is very kind of you to lend me the book.","本を貸してくださって、どうもありがとう[←本を貸してくれるとはあなたはとても親切だ]。"],[156,"I want you to come with me.","君にいっしょに来てほしい。"],[157,"Her parents allowed her to travel Europe alone.","彼女の両親は彼女が一人でヨーロッパを旅行することを許した。"],[158,"She told her son not to stay up late.","彼女は息子に夜ふかしをしないように言った。"],[159,"I saw him cross the street.","彼が通りを横切るのが見えた。"],[160,"I heard someone say my name.","だれかが私の名前を言うのが聞こえた。"],[161,"My mother made me clean my room.","母は私に(私の)部屋を掃除させた。"],[162,"Our teacher let us use her computer.","先生は私たちにコンピュータを使わせてくれた。"],[163,"I'll have my son carry your baggage.","息子にあなたのお荷物を運ばせましょう。"],[164,"John seems to be sick.","ジョンは(現在)病気であるらしい。"],[165,"John seems to have been sick.","ジョンは(以前に)病気であったらしい。[過去]/(今までずっと)病気であったらしい。[現在完了]"],[166,"The software needs to be updated.","そのソフトはアップデートする[←される]必要がある。"],[167,"Bob seems to be studying in his room now.","ボブは今部屋で勉強しているようだ。"],[168,"Would you help me? — I'd be glad to (help you).","手伝ってもらえませんか。―喜んで(お手伝いしましょう)。"],[169,"I don't know how to play shogi.","私は将棋の指し方[どう指したらよいのか]を知りません。"],[170,"He kindly showed me where to find a taxi.","彼は親切にもどこでタクシーを拾えばよいかを教えてくれた。"],[171,"Lisa went to Australia {in order to|so as to} learn English.","リサは英語を学ぶために、オーストラリアに行った。"],[172,"Bill was too shy to sing in public.","ビルは人前で歌うには内気すぎた[歌えないほど内気だった]。[程度]/ ビルはとても内気なので、人前では歌えなかった。[結果]"],[173,"I arrived early enough to get a good seat.","私はよい席が取れるくらい早く着いた。[程度]/ 私は早く着いたのでよい席が取れた。[結果]"],[174,"To tell the truth, I haven't read the novel yet.","実を言うと、私はまだその小説を読んでいません。"],[175,"He is, so to speak, a mere robot.","彼は、いわばただのロボットだ[他人の言いなりだ]。"],[176,"The President of the United States is to visit Japan next month.","米国の大統領は来月日本を訪問することになっている。"],[177,"We are to be polite.","礼儀正しくすべきである。"],[178,"Not a star is to be seen in the sky.","空には星ひとつ見えない。"],[179,"I happened to sit by Alice.","私はたまたまアリスのそばに座った。"],[180,"I can't afford to buy another car.","私には車をもう1台買う余裕はありません。"],[181,"Recycling paper is really important to save forests.","紙をリサイクルすることは森林を守るのに本当に重要です。"],[182,"Her hobby is making model railways.","彼女の趣味は鉄道模型を作ることです。"],[183,"Have you finished reading today's paper?","今日の新聞を読み終わりましたか。"],[184,"Brush your teeth before going to bed.","寝る前に歯を磨きなさい。"],[185,"Excuse me for not coming on time.","時間どおり来なくてごめんなさい。"],[186,"She is proud of being a lawyer.","彼女は(自分が)弁護士であることを誇りに思っている。"],[187,"She is proud of her son('s) being a lawyer.","彼女は自分の息子が弁護士であることを誇りに思っている。"],[188,"Meg is proud of being a regular player on the team.","メグはチームのレギュラー選手であることを誇らしく思っている。"],[189,"Meg is proud of having been a regular player on the team.","メグは(以前に)チームのレギュラー選手だった[過去]/(今までずっと)チームのレギュラー選手である[現在]ことを誇らしく思っている。"],[190,"I hate being treated like a child.","私は子供扱いされるのは大嫌いだ。"],[191,"My bag needs mending. || My bag needs to be mended.","私のかばんは修理する[←修理される]必要がある。"],[192,"I've enjoyed talking to you.","君と話をして楽しかったよ。"],[193,"You should avoid calling a person after ten at night.","夜10時以後に人に電話するのは避けるべきだ。"],[194,"My father has decided to buy an electric car.","父は電気自動車を買うことに決めました。"],[195,"I like {getting up|to get up} early.","私は早起きするのが好きです。"],[196,"I've started {buying|to buy} eco-friendly notebooks.","私は環境に優しいノートを買い始めました。"],[197,"I remember changing the password.","私はパスワードを変更したことを覚えています。"],[198,"Remember to change the password.","パスワードを変更することを覚えておきなさい[→忘れずに変更しなさい]。"],[199,"We're looking forward to seeing you again.","私たちはあなたにまた会えるのを楽しみにしています。"],[200,"I'm not used to eating with a knife and fork.","私はナイフとフォークで食事をとることに慣れていません。"],[201,"{What|How} about eating out tonight? — Sounds great.","今夜は外食してはどうかな。―いいね。"],[202,"This book is worth reading repeatedly.","この本は繰り返し読む価値がある。"],[203,"I don't feel like studying today.","今日は勉強する気になれない。"],[204,"We cannot help admiring his talent.","彼の才能に感嘆せずにはいられない。"],[205,"It is no use hiding the fact.","その事実を隠してもむだだ。"],[206,"There is no knowing what may happen in the future.","将来どんなことが起こるかわからない。"],[207,"On seeing the picture, she burst out laughing.","その絵を見たとたん彼女はぷっと吹き出した。"],[208,"The bad weather {prevented|kept} us from going out.","悪天候のため私たちは外出することができなかった。"],[209,"Who is the girl waving her hand?","手を振っている女の子はだれですか。"],[210,"My parents admired the picture painted by John.","両親はジョンが描いた絵をほめた。"],[211,"A barking dog seldom bites.","ほえる犬はめったにかまない[→口うるさい人は実はこわくない(諺)]。"],[212,"You cannot recover lost time.","失われた時を取り戻すことはできない。"],[213,"The boy kept crying for hours.","その男の子は何時間も泣きどおしだった。"],[214,"Mary sat surrounded by her fans.","メアリーはファンに囲まれて座っていた。"],[215,"Who left the water running?","だれが水を出しっぱなしに[←流れているままに]したのですか。"],[216,"We kept the window closed all day yesterday.","私たちは昨日1日中窓を閉めていました。"],[217,"We saw Emily standing at the door.","私たちはエミリーが戸口に立っているのを見かけた。"],[218,"I heard my name called by someone behind me.","背後で自分の名前がだれかに呼ばれるのが聞こえた。"],[219,"My brother had his bike repaired.","兄は自転車を修理してもらった。"],[220,"Kate had her passport stolen in the airport.","ケイトは空港でパスポートを盗まれた。"],[221,"I couldn't make myself understood in English.","私の英語は通じなかった[←英語で私の言うことを理解されるようにすることができなかった]。"],[222,"Smiling brightly, Chris spoke to the little boy.","明るくほほ笑みながら、クリスはその幼い男の子に話しかけた。"],[223,"Raising his hand, the student stood up.","その生徒は手をあげて、起立した。"],[224,"Seeing me, she waved her hand.","私を見かけると、彼女は手を振った。"],[225,"Feeling tired, he took a short rest.","彼は疲れていたので、少し休んだ。"],[226,"Not knowing what to say, he remained silent.","何を言ったらよいかわからなかったので、彼は黙っていた。"],[227,"Written in plain English, the book is easy to read.","平易な英語で書かれているので、その本は読みやすい。"],[228,"Having had dinner, we played chess.","私たちは夕食をすませてから、チェスをした。"],[229,"My mother being sick, I took care of her.","母が病気だったので、私が母の世話をした。"],[230,"Generally speaking, trains in Japan run on time.","一般的に言えば、日本の電車は時間通りに運行する。"],[231,"I saw Bob just now. — Speaking of Bob, tomorrow is his birthday.","ついさっき、ボブに会ったよ。―ボブと言えば、明日が誕生日だね。"],[232,"My mother left the kitchen with the water running.","母は水を流したままで台所を離れた。"],[233,"Tom was working with his sleeves rolled up.","トムは袖をまくり上げて仕事をしていた。"],[234,"I have a friend who is good at cooking.","私には料理が得意な友人がいます。"],[235,"A man who wants to see you is waiting outside.","面会の男性[←あなたに会いたい男性]が外でお待ちです。"],[236,"The person {whom|who} I respect most is Ohtani Shohei.","私が最も尊敬している人は大谷翔平です。"],[237,"Look at the players whose uniforms are blue.","青いユニフォームの選手たち[←ユニフォームが青色の選手たち]を見てごらん。"],[238,"This is the cafe {which|that} opened last week.","これが先週オープンしたカフェです。"],[239,"The train ({which|that}) we took was very crowded.","私たちが乗った列車は非常に込んでいた。"],[240,"They live in a town whose history goes back to the Nara period.","彼らはその歴史が奈良時代にまでさかのぼる町に住んでいます。"],[241,"This is the only room that can be used now.","これは今使える唯一の部屋です。"],[242,"Is there anything else (that) you want me to do?","ほかに何か私にしてほしいことはありますか。"],[243,"That is the church at which my sister's wedding was held.","あれが姉の結婚式が開かれた教会です。"],[244,"That is the church {which|that} my sister's wedding was held at. || That is the church my sister's wedding was held at.","あれが姉の結婚式が開かれた教会です。"],[245,"She is a student who I think will succeed in the future.","彼女は、将来成功するだろうと私が思っている生徒です。"],[246,"Yesterday I saw the movie {which|that} you had told me about.","昨日私は君が話していた映画を見た。"],[247,"Yesterday I saw a movie, which was very moving.","昨日私は映画を見たが、それはとても感動的だった。"],[248,"The 8:30 train, which is usually very punctual, was late today.","8時半の列車は、いつもはまったく時間どおりなのだが、今日は遅れた。"],[249,"I tried to break the door open, which was impossible.","私はドアをこじ開けようとしたが、それは不可能だった。"],[250,"What is important is to be honest.","大切なことは、正直であることだ。"],[251,"Tell me what you think about the matter.","その問題についてあなたが思うことを話してください。"],[252,"This is what is called a generation gap.","これはいわゆるジェネレーション・ギャップ[世代間の断絶]だ。"],[253,"Riding a bike is healthy, and what is more, it is eco-friendly.","自転車に乗ることは健康的で、そのうえ環境に優しい。"],[254,"The station is not what it was ten years ago.","その駅は10年前(の姿)とは違う。"],[255,"Read only such books as will help you.","あなたの役に立つような本だけを読みなさい。"],[256,"As is often the case with me, I forgot the password.","私にはよくあることだが、パスワードを忘れた。"],[257,"Let me know the time when he will arrive.","彼が着く時間を知らせてください。"],[258,"That's the house where we used to live.","あそこが私たちが以前住んでいた家です。"],[259,"Please tell me (the reason) why you want to live in Mexico.","あなたがメキシコに住みたい理由を教えてください。"],[260,"This is how I trained my dog. || This is the way (in which) I trained my dog.","こんなふうにして、私は犬をしつけました。"],[261,"April is when the school year starts in Japan.","4月は日本で学年が始まる月[時期]です。"],[262,"That is where the new station will be built.","あれが新しい駅が建設される場所です。"],[263,"I overslept. That's why I was late for the appointment.","私は寝過ごした。それが、私が約束に遅れた理由です(→そういうわけで、私は約束に遅れたのです)。"],[264,"I was born in 2012, when the London Olympics were held.","私は2012年に生まれたが、その年にロンドンオリンピックが開催された。"],[265,"She moved to Fukuoka, where she started her new business.","彼女は福岡に引っ越し、そこで新しい事業を始めた。"],[266,"Whoever wants to join our soccer team will be welcome.","私たちのサッカーチームに入りたい人はだれでも、歓迎します。"],[267,"You may take whichever pleases you.","どれでも気に入ったものをとってよろしい。"],[268,"Ask me whatever you want to know about my country.","私の国について知りたいことは何でも私に聞いてください。"],[269,"Whoever opposes my plan, I won't change it.","だれが私の計画に反対しても、それを変えるつもりはありません。"],[270,"Stay calm whatever happens.","どんなことが起こっても、落ち着いていなさい。"],[271,"Contact me whenever you are in trouble.","困ったときはいつでも、私に連絡してください。"],[272,"You may sit wherever you like.","好きなところにどこにでも、座ってもかまいません。"],[273,"Whenever she comes, I will welcome her.","彼女がいつ来られても、歓迎します。"],[274,"Wherever I am, I will never forget you.","どこにいても、あなたのことは決して忘れません。"],[275,"However humble it is, there is no place like home.","どんなに粗末でも、わが家ほどよいところはない。[諺]"],[276,"Dick is as old as my brother.","ディックは私の兄[弟]と同い年だ。"],[277,"John plays the piano just as well as you (do).","ジョンはちょうど君と同じくらいじょうずにピアノを弾く。"],[278,"Mr. White is not {as|so} young as he looks.","ホワイト氏は見かけほど若くはない。"],[279,"Indonesia is about five times as large as Japan.","インドネシアは日本の約5倍の広さだ。"],[280,"In Europe soccer is more popular than baseball.","ヨーロッパでは野球よりサッカーのほうが人気がある。"],[281,"This morning I left home earlier than usual.","今朝はいつもより早く家を出た。"],[282,"This coat is less expensive than that one.","このコートはあのコートほど高価ではない。"],[283,"The taller of the two girls is my sister.","2人の女の子のうち背の高いほうが私の姉[妹]です。"],[284,"I feel much better today than I did yesterday.","私は昨日よりも今日のほうがずっと気分がいい。"],[285,"Jack is about ten kilograms heavier than me.","ジャックは僕より約10キロ重い。"],[286,"Who is the fastest runner in your class?","君のクラスの中でだれが一番速く走りますか[←一番速いランナーはだれですか]。"],[287,"This book is the most interesting of these three.","これら3冊のうちではこの本が一番おもしろい。"],[288,"This morning I got up (the) earliest in my family.","今朝私は家族の中で一番早く起きた。"],[289,"Tom is by far the tallest student in this class.","トムはこのクラスで、ずばぬけて背が高い。"],[290,"Canada is the second largest country in the world.","カナダは世界で2番目に広い国だ。"],[291,"Tower Bridge is one of the most popular tourist attractions in London.","タワーブリッジはロンドンで最も人気のある観光名所の1つです。"],[292,"No (other) animal in the sea is {as|so} clever as the dolphin.","イルカほど賢い海中の動物はいない。"],[293,"No (other) animal in the sea is cleverer than the dolphin.","イルカより賢い海中の動物はいない。"],[294,"The dolphin is cleverer than any other animal in the sea. || The dolphin is the cleverest animal in the sea.","イルカは海中のどの動物よりも賢い。(→イルカは海中で最も賢い動物だ。)"],[295,"Nothing is {as|so} precious as time.","時間ほど貴重なものはない。"],[296,"Nothing is more precious than time.","時間より貴重なものはない。"],[297,"Time is more precious than anything else. || Time is the most precious of all.","時間は他のどんなものよりも貴重である。(→時間はすべての中で最も貴重である。)"],[298,"Meg studies as hard as anybody else in her class.","メグはクラスの他のだれにも劣らずよく勉強する。"],[299,"He is as great a statesman as ever lived.","彼はきわめて偉大な政治家だ。"],[300,"This backpack is {superior|inferior} to that in design.","このリュックはあのリュックよりもデザインの点で優れて[劣って]いる。"],[301,"Lisa is more shy than unsociable.","リサはつき合いが悪い[非社交的]というよりも、むしろ恥ずかしがりやなのだ。"],[302,"This lake is deepest at this point.","この湖はここが一番深い。"],[303,"The smallest child knows such a thing. || Even the smallest child knows such a thing.","どんな幼い子でもそんなことは知っている。"],[304,"Jim swam as fast as possible. || Jim swam as fast as he could.","ジムはできるだけ速く泳いだ。"],[305,"He is not so much a scholar as a TV personality.","彼は学者というよりはむしろテレビタレントだ。"],[306,"As many as fifty students agreed to the plan.","50人もの生徒がその計画に賛成した。"],[307,"The global temperature is getting higher and higher every year.","地球の気温は、毎年ますます上昇している。"],[308,"The higher we go up, the colder it becomes.","高く登れば登るほどますます寒くなる。"],[309,"I like him all the better for his faults. || I like him all the better because he has faults.","彼には欠点があるから、かえってよけいに私は彼が好きだ。"],[310,"Jim paid me back no more than 10 dollars.","ジムは私に、たったの10ドルしか返してくれなかった。"],[311,"Jim paid me back no less than 10 dollars.","ジムは私に10ドルも返してくれた。"],[312,"Jim paid me back not more than 10 dollars.","ジムが私に返したのはせいぜい10ドルだ。"],[313,"Jim paid me back not less than 10 dollars.","ジムが私に返したのは少なくとも10ドルだ。"],[314,"A whale is no more a fish than a horse is (a fish). || A whale is not a fish any more than a horse is (a fish).","クジラが魚でないのは馬が魚でないのと同じだ。/ 馬が魚でないように、クジラは魚ではない。"],[315,"A whale is no less a mammal than a horse is (a mammal).","クジラが哺乳動物なのは馬が哺乳動物なのと同じである。/ クジラは馬と同様哺乳動物である。"],[316,"I can pay fifty dollars at (the) most.","私はせいぜい50ドルしか出せない。"],[317,"It costs at least fifty dollars.","それは少なくとも50ドルはする。"],[318,"If I knew her phone number, I would call her.","もし(今)彼女の電話番号を知っていたら、彼女に電話するのだが。"],[319,"If I were a bird, I could fly to you.","もし私が鳥ならば、あなたのところへ飛んで行けるのに。"],[320,"If she had been more careful, she wouldn't have made a mistake like that.","もし彼女がもっと気をつけていたら、あのような間違いはしなかったでしょう。"],[321,"If you should need any help, please feel free to contact me.","万一お手伝いが必要であれば、お気軽にご連絡ください。"],[322,"If I were to offer you a million dollars, what would you do with it?","仮に私が君に100万ドルをあげるとしたら、それでどうしますか。"],[323,"Had I known it was an important document, I would not have thrown it away.","それが重要な書類だと知っていたら、捨てなかったのだが。"],[324,"A true friend wouldn't desert you.","本当の友だちなら、君を見捨てないだろう。"],[325,"With a little more money, I could have bought it.","もう少しお金があったら、それが買えたのだが。"],[326,"I wish I were better at drawing.","(私が)もっと絵がうまければいいのに。"],[327,"I wish I had prepared more for the final exams.","期末試験に向けて、もっと準備をしておけばよかった。"],[328,"It is necessary that each individual be given equal opportunities.","一人ひとりに均等に機会が与えられることが必要だ。"],[329,"The opposition demanded that the minister resign.","野党は大臣が辞任することを要求した。"],[330,"Andy looks as if he {were|was} ill.","アンディはまるで病気であるかのような顔をしている。"],[331,"You look as if you had seen a ghost.","君はまるで幽霊でも見たかのような顔をしているよ。"],[332,"It's (high) time you went to bed.","もう(とっくに)寝る時間ですよ。"],[333,"If it were not for water, no living things would exist on earth.","水がなければ、どんな生物も地球に存在しないだろう。"],[334,"If it had not been for your help, I would have failed.","あなたの援助がなかったら、私は失敗していたでしょう。"],[335,"I know (that) he is busy.","彼が忙しいことを私は知っている。"],[336,"I knew (that) he was busy.","彼が忙しいことを私は知っていた。"],[337,"I know (that) he {has been|was} busy.","彼が忙しかったことを私は知っている。"],[338,"I knew (that) he had been busy.","彼が忙しかったことを私は知っていた。"],[339,"Bill said to me, \"I will leave here tonight.\" || Bill told me (that) he would leave there that night.","「私は今夜ここを出発します」とビルは私に言いました。→ビルはその晩にそこを出発すると私に言いました。"],[340,"John said to me, \"Who is she?\" || John asked me who she was.","「彼女はだれですか」とジョンは私に言いました。→ジョンは私に彼女はだれかと尋ねました。"],[341,"He said to me, \"Do you like fish?\" || He asked me {if|whether} I liked fish.","「魚は好きですか」と彼は私に言いました。→彼は私に魚が好きかどうか尋ねました。"],[342,"He said to me, \"Shut the door.\" || He told me to shut the door.","「ドアを閉めなさい」と彼は私に言いました。→彼は私にドアを閉めるように言いました。"],[343,"He said to me, \"Don't shut the door.\" || He told me not to shut the door.","「ドアを閉めないで」と彼は私に言いました。→彼は私にドアを閉めないように言いました。"],[344,"John promised me not to be late for the meeting again.","ジョンは私に二度と会議に遅刻しないと約束した。"],[345,"I don't think (that) he'll come tomorrow.","彼は明日は来ないと思う。"],[346,"Will he come tomorrow? — I'm afraid not.","明日彼は来るでしょうか。―(残念ながら)来ないのではないかと思います。"],[347,"Sally never tells me what she really thinks.","サリーは心の中で本当に思っていることを決して私に話さない。"],[348,"I {hardly|scarcely} remember what I said.","何を言ったかほとんど覚えていない。"],[349,"Billy has {rarely|seldom} made such careless mistakes.","ビリーがそんなうっかりミスを犯したことはめったにない。"],[350,"I had no money in my wallet.","私のさいふにはまったくお金がなかった。"],[351,"It's no joke.","決して冗談ではない。"],[352,"I don't like cats. — {I don't like them, either.|Neither do I.|Nor do I.}","私はネコが苦手です。―私も(苦手)です。"],[353,"Not all the students are present.","生徒が全員出席しているわけではない。"],[354,"None of the students are present.","生徒たちは1人も出席していない。"],[355,"I'm not always home on Sundays.","日曜日はいつも家にいるとは限りません。"],[356,"I {never|cannot} see this picture without thinking of my school days.","この写真を見ると必ず学校時代を思い出す。"],[357,"She is anything but a musician.","彼女が音楽家だなんてとんでもない[彼女は決して音楽家ではない]。"],[358,"We failed to find anything valuable in that article.","その記事の中に役に立つ内容は何も見つからなかった。"],[359,"Meg would be the last person to tell a lie.","メグは決してうそをつくような人ではない。"],[360,"You cannot be too careful when driving a car.","車を運転するときはいくら注意してもしすぎることはない。"],[361,"What you are saying is nothing but a dream.","君が言っていることは、ただの夢に過ぎない。"],[362,"It was my PC {that|which} she used.","彼女が使ったのは私のパソコンでした。"],[363,"It was at this store that I bought my sneakers.","私がスニーカーを買ったのはこの店でした。"],[364,"Alice does play golf, but not well.","アリスはゴルフをやるにはやるが、うまくはない。"],[365,"Where on earth have you been?","いったいぜんたいどこに行っていたのですか。"],[366,"Andy cannot speak French at all.","アンディはフランス語は全然話せない。"],[367,"This is the very book I've been looking for.","これこそまさしく私が探していた本です。"],[368,"Never have I seen such a beautiful sunset.","かつて一度もこんな美しい夕日は見たことがない。"],[369,"Little did I dream that I would win the race.","レースに勝つなんて夢にも思わなかった。"],[370,"I'm hungry. — So am I.","おなかがすいた。―僕もだ。"],[371,"I haven't seen the movie. — {Neither|Nor} have I.","私はその映画を見たことがない。―私も見たことがない。"],[372,"Tired {as|though} he was, he went on working.","疲れてはいたが、彼は仕事を続けた。"],[373,"Call me when you get to the station if you can.","できれば、駅に着いたら電話してください。"],[374,"You don't have to go if you don't want to.","行きたくなければ、行かなくていいですよ。"],[375,"When a boy, I liked to go by bicycle to the lighthouse.","少年のころ、私は灯台まで自転車で行くのが好きだった。"],[376,"I'd like to see you if possible.","もし可能なら、あなたにお目にかかりたいです。"],[377,"Correct errors, if any.","間違いがあれば正しなさい。"],[378,"Those students were, after all, severely scolded by the teacher.","その生徒たちは結局、先生にこっぴどく叱られた。"],[379,"Ms. Williams has, as far as I know, three children.","ウィリアムズ先生には、私の知る限りでは、3人のお子さんがいる。"],[380,"John Smith, my best friend, wants to see you.","私の親友であるジョン・スミスがあなたに会いたがっています。"],[381,"The fact that Ms. White is leaving our school is known to everybody.","ホワイト先生が私たちの学校を出て行かれるという事実はみなに知られている。"],[382,"This medicine will make you feel better.","この薬を飲めば気分がよくなるでしょう。"],[383,"An early start enabled us to avoid the crowds.","早めに出発したので、私たちは混雑を避けることができた。"],[384,"This train will take you directly to the airport in 50 minutes.","この列車に乗れば、空港まで50分で直行できます。"],[385,"The weather forecast says that a typhoon is coming this weekend.","天気予報によれば、今週末に台風がやってくるそうだ。"],[386,"What prevented you from coming?","なぜあなたは来られなかったのですか。"],[387,"This song always reminds me of my school days.","この歌を聞くと私はいつも学生時代を思い出す。"],[388,"Saki is a good tennis player.","サキはテニスがじょうずだ。"],[389,"Did you have a good sleep last night?","昨晩はよく眠れましたか。"],[390,"I was very happy to hear about his success.","彼が成功したと聞いてとてもうれしかった。"],[391,"Bell is known for his invention of the telephone.","ベルは電話を発明したことで知られている。"],[392,"John and I are close friends.","ジョンと僕は親友です。"],[393,"Go a little farther, and you'll come to a busy street.","もう少し行きなさい。そうしたら繁華街に出ます。"],[394,"Our car is old, but it still runs well.","私たちの車は古いですが、まだよく走ります。"],[395,"It's true (that) the dish doesn't look good, but it's delicious.","確かにその料理の見た目はよくないが、おいしいですよ。"],[396,"Did you see her in the morning or in the afternoon?","あなたは彼女に午前中に会ったのですか、午後に会ったのですか。"],[397,"Take a taxi, or you'll miss your flight.","タクシーで行きなさい。さもないと飛行機に乗り遅れますよ。"],[398,"Andy must be sick, for he looks pale.","アンディは病気にちがいない。顔色がよくないから。"],[399,"They are not rich, nor do they want to be.","彼らは裕福ではないし、また裕福になりたいとも思わない。"],[400,"This game app is both interesting and instructive.","このゲームアプリはおもしろくてためにもなる。"],[401,"I watched the movie either in the theater or on TV.","私はその映画を映画館かテレビのどちらかで見た。"],[402,"I have neither time nor money for a long vacation.","私には長い休暇をとれる暇も金もない。"],[403,"Not only you but (also) I am wrong.","あなただけではなく私もまちがっています。"],[404,"It is obvious that John is right.","ジョンが正しいのは明らかだ。"],[405,"The fact is (that) I've spent all the money.","実はそのお金は全部使ってしまったんだ。[←事実は、私がそのお金を全部使ってしまったということだ]"],[406,"The fact that he was an actor is well known.","彼が俳優だったという事実はよく知られている。"],[407,"It is doubtful whether she is equal to the task.","彼女がその仕事に耐えられるかどうか疑わしい。"],[408,"Do you know {if|whether} he likes Japanese food?","彼が和食を好きかどうかご存じですか。"],[409,"When I awoke, it was snowing gently.","私が目を覚ましたときには、雪が静かに降っていた。"],[410,"I fell asleep while I was reading.","私は本を読んでいる間に眠ってしまった。"],[411,"As he became older, he grew more selfish.","彼は年をとるにつれて、ますます利己的になった。"],[412,"We have plenty of time before the train leaves.","列車が出るまでにまだ十分時間があります。"],[413,"We waved {until|till} the car was out of sight.","私たちは車が見えなくなるまで手を振った。"],[414,"Once you make up your mind, you must do your best.","いったん決心したら、最善を尽くしなさい。"],[415,"The game was called off because it began to rain heavily.","激しく雨が降り出したので、試合は中止された。"],[416,"Since we were in the same class, we know each other well.","私たちは同じクラスにいたので、お互いをよく知っています。"],[417,"You may use that desk if you need it for your job.","仕事に必要なら、あの机を使ってもよろしい。"],[418,"I won't forgive him unless he apologizes.","彼が謝らない限り私は彼を許さない。"],[419,"{Though|Although} the dog is big, he's very gentle.","その犬は体は大きいが、とてもおとなしい。"],[420,"Do as you were told.","言われたとおりにしなさい。"],[421,"Give me a call as soon as you arrive at the station.","駅に着いたらすぐに電話をください。"],[422,"I had no sooner left home than it began to rain.","私が家を出るとすぐに雨が降り出した。"],[423,"I had {hardly|scarcely} left home {when|before} it began to rain.","私が家を出るとすぐに雨が降り出した。"],[424,"Please speak louder so (that) I can hear you.","私に聞こえるように、もっと大きな声で話してください。"],[425,"Take your umbrella with you in case it {rains|should rain}.","雨が降るといけないから[降る場合に備えて]傘を持って行きなさい。"],[426,"The train was so crowded that I could hardly move an inch.","列車はとても込んでいたのでほとんど身動きできなかった。"],[427,"It was such nice weather that we enjoyed cycling.","とても天気がよかったので私たちはサイクリングを楽しんだ。"],[428,"My father's got well, so (that) he can eat anything now.","父は全快したので、もう何でも食べられます。"],[429,"Eat vegetables {even if|even though} you don't like them.","たとえ好きでなくても、野菜を食べなさい。"],[430,"You must play fair whether you win or lose.","勝とうが負けようが、正々堂々と[規則に従って]競技しなければならない。"],[431,"{As|So} far as I know, Ms. Smith is a polite person.","私の知っている限りでは、スミスさんは礼儀正しい人です。"],[432,"You may stay here {as|so} long as you keep quiet.","静かにしていさえすれば、ここにいてもよろしい。"],[433,"We met at the street corner in Shibuya.","私たちは渋谷の街かどで会いました。"],[434,"She poured the milk out of the carton into a glass.","彼女はミルクをパックからグラスに移した。"],[435,"There's a map on the wall.","壁に地図が掛かっている。"],[436,"The sun {has risen above|has sunk below} the horizon.","太陽は地平線の上に昇った[地平線の下に沈んだ]。"],[437,"We walked {around|about} the town.","私たちは町をあちこち歩き回った。"],[438,"The hotel is near the castle.","そのホテルは城の近くにある。"],[439,"Come and sit {beside|by} me.","こっちへ来て私のそばに座りなさい。"],[440,"The girl sat between her parents.","少女は両親の間に座った。"],[441,"The man disappeared among the crowd.","その男は群衆の中に姿を消した。"],[442,"The man quickly hid himself behind the building.","その男はすばやく建物のかげに隠れた。"],[443,"Mr. Smith drove me to the station.","スミスさんは私を車で駅まで連れて行ってくれた。"],[444,"The plane left for Hokkaido.","飛行機は北海道に向かって出発した。"],[445,"I saw someone running {toward|towards} me.","だれかが私のほうに向かって走って来るのが見えた。"],[446,"We walked along the river.","私たちは川沿いに歩いた。"],[447,"We saw a dog swim across the river.","私たちは犬が川を泳いで渡るのを見た。"],[448,"The Kamo River runs through Kyoto.","鴨川は京都を貫流している。"],[449,"School begins at half past eight in the morning.","授業は午前8時半から始まる。"],[450,"My father returned home on Saturday morning.","父は土曜日の朝帰宅した。"],[451,"I'll be here {until|till} eight.","8時まで(ずっと)ここにいます。"],[452,"I'll be back by eight.","8時までには戻ります。"],[453,"She'll arrive {in|within} an hour.","彼女は(今から)1時間後に/1時間以内に着くでしょう。"],[454,"Helen stayed there (for) three days.","ヘレンは3日間そこに滞在していた。"],[455,"I climbed Mt. Fuji during the summer.","私は夏の間に富士山に登った。"],[456,"My brother is suffering from hay fever.","兄[弟]は花粉症で苦しんでいます。"],[457,"Put the following sentences into English.","次の文を英訳しなさい。"],[458,"My mother went to Osaka on business.","母は仕事で大阪へ行った。"],[459,"You shouldn't fill in the form {with a pencil|in pencil}.","その書類は鉛筆で記入するべきではありません。[道具]"],[460,"Mr. Brown is an authority on zoology.","ブラウン氏は動物学の権威です。"],[461,"Are you for or against my idea?","あなたは私の意見に賛成ですか、反対ですか。"],[462,"He exchanged his yen for dollars.","彼は円をドルに両替した。"],[463,"The T-shirts were sold {at|for} ten dollars each.","そのTシャツは1着10ドルで売られた。"],[464,"According to the weather forecast, it will rain this evening.","天気予報によれば、今夜は雨が降るそうだ。"],[465,"Give me that instead of this.","これの代わりにあれをください。"],[466,"Thoughts are expressed by means of words.","思想はことばによって表現される。"],[467,"The children played outside in spite of the bad weather.","子供たちは悪天候にもかかわらず外で遊んだ。"],[468,"Who teaches you history? — Mr. Suzuki (does).","だれが君たちに歴史を教えているのですか。―鈴木先生です。"],[469,"Whose shoes are these? — They are my father's.","これはだれのくつですか。―父のです。"],[470,"What will you have for dessert? — I'll have apple pie.","デザートには何を召し上がりますか。―アップルパイをいただきます。"],[471,"What color do you like? — I like green.","何色が好きですか。―緑色が好きです。"],[472,"Which travels faster, light or sound? — Light (does).","光と音とでは、どちらが速く伝わりますか。―光です。"],[473,"When does the second term begin? — On September 1st.","2学期はいつ始まるのですか。―9月1日です。"],[474,"Where are you going? — (I'm going) To the drugstore to buy some tissues.","どこに行くの。―ティッシュペーパーを買いにドラッグストアへね。"],[475,"Why didn't you come yesterday? — Because I didn't feel well.","なぜ昨日来なかったの。―気分がよくなかったからです。"],[476,"How did you come here? — (I came here) By taxi.","どうやってここへ来られましたか。―タクシーで来ました。"],[477,"How is the weather? — It's raining a little.","天気はどうですか。―小雨が降っています。"],[478,"How far is it to your school? — It's about two kilometers.","学校までどれくらい(距離が)ありますか。―2キロくらいです。"],[479,"I wonder who that tall man is.","あの背の高い男性はだれだろうか。"],[480,"I can't remember where I left my glasses.","めがねをどこに置いたか思い出せない。"],[481,"Do you know what this is? — {Yes, I do.|No, I don't.}","これは何だか知っていますか。―はい、知っています。/ いいえ、知りません。"],[482,"What do you think this is? — I think it's some fruit.","これは何だと思いますか。―何か果物だと思います。"],[483,"What do you think of his idea? — I think it's nice.","彼の考えをどう思いますか。―よいと思います。"],[484,"What is your mother like? — She's so cheerful.","あなたのお母さんはどんな方ですか。―とても陽気な人です。"],[485,"How did you like the movie last night? — It was great.","昨晩の映画はどうでしたか。―すばらしかったです。"],[486,"How come you didn't go to the party? — Because I was sick.","なぜパーティーに行かなかったの。―気分が悪かったから。"],[487,"His family is a large one, isn't it?","彼の家族は大家族ですね。"],[488,"His family are all early risers, aren't they?","彼の家族はみな早起きですね。"],[489,"There was not much furniture in the room.","その部屋には家具はあまりなかった。"],[490,"Cheese is made from milk.","チーズはミルクから作られる。"],[491,"There is little water in the pot.","ポットには水はほとんどありません。"],[492,"I had a glass of milk and two slices of toast for lunch.","私は昼食にミルク1杯を飲みトーストを2枚食べました。"],[493,"Health is better than wealth.","健康は富にまさる。[諺]"],[494,"This website offers information and advice on job hunting.","このサイトは就職活動に関する情報やアドバイスを提供している。"],[495,"My mother put two glasses on the table.","母はテーブルの上にコップ[グラス]を2つ置いた。"],[496,"We have many difficulties before us.","我々の前には多くの困難な事柄がある[→我々の前途は多難である]。"],[497,"That girl is a friend of Tom's.","あの女の子はトムの友人です。"],[498,"A small plane landed. They ran toward the plane.","小型機が着陸した。彼らはその飛行機のほうへ走って行った。"],[499,"Turn off the light.","電灯を消しなさい。"],[500,"The water from this spring is very cold.","この泉の水はとても冷たい。"],[501,"The sun was shining brightly.","太陽は光り輝いていた。"],[502,"The young should help the old. || Young people should help the old.","若者たちは老人たちを助けるべきだ。"],[503,"Gasoline is sold by the liter.","ガソリンはリットル単位で売られる。"],[504,"He took me by the hand.","彼は私の手を取った。"],[505,"Ms. Green lives in a big house by the lake.","グリーンさんは湖のそばの大きな家に住んでいる。"],[506,"There was not a cloud in the sky.","空には雲1つなかった。"],[507,"A student came to see you yesterday afternoon.","ある[1人の]生徒が昨日の午後あなたを訪ねて来ました。"],[508,"This watch loses two seconds a day.","この腕時計は1日に2秒遅れる。"],[509,"We go to school from Monday to Friday.","私たちは月曜から金曜まで学校に行きます。"],[510,"Dinner is ready.","夕食の用意ができました。"],[511,"We elected Eddy captain of our team.","僕たちはエディをチームのキャプテンに選んだ。"],[512,"I've never seen such a glorious sunset.","私はこんなすばらしい日没を見たことがない。"],[513,"I've never seen so glorious a sunset.","私はこんなすばらしい日没を見たことがない。"],[514,"We have little snow here. Do you have much in Sydney?","当地ではほとんど雪は降りません。(あなたの住む)シドニーでは雪は多いですか。"],[515,"These shoes are hers, not mine.","このくつは彼女のくつで、私のではありません。"],[516,"A friend of mine is coming to see me this evening.","私の(ある)友人が今晩会いに[遊びに]来ます。"],[517,"His mother fell and hurt herself.","彼のお母さんは転んでけがをした。"],[518,"Please help yourself to some salad and drinks.","どうぞサラダと飲み物を自由にお取りください。"],[519,"The President himself answered the phone. || The President answered the phone himself.","ほかでもない大統領自身が電話に出た。"],[520,"It rained on and off yesterday.","昨日は雨が降ったり止んだりした。"],[521,"It {seems|appears} to me that she feels lonely.","彼女は寂しがっているように私には思える。"],[522,"It is not clear when and where she was born.","彼女がいつどこで生まれたかははっきりしない。"],[523,"He made it clear that he was against the war.","彼はその戦争に反対であることを明らかにした。"],[524,"The climate here is like that of Japan.","当地の気候は日本の気候に似ている。"],[525,"Will it be fine tomorrow? — {I hope so.|I'm afraid not.}","明日は天気だろうか。―そうだといいね。/ どうも天気ではなさそうだね。"],[526,"John is very kind. — {So he is.|So is Tom.}","ジョンはとても親切だ。―そのとおりだ[本当にそうだね]。/ トムもそうだよ。"],[527,"I've lost my umbrella. I must buy one.","傘をなくしてしまった。買わなければならない。"],[528,"This coat is too expensive. Show me some cheaper ones.","このコートは高すぎます。もっと安いのをいくつか見せてください。"],[529,"This towel is dirty; hand me another.","このタオルは汚れています。別のを(1枚)ください。"],[530,"He has two sons; one is in New York, the other (is) in Tokyo.","彼には2人の息子がいて、1人はニューヨークにおり、もう1人は東京にいる。"],[531,"He has three sons; one is in New York, the others (are) in Tokyo.","彼には3人の息子がいて、1人はニューヨークにおり、ほかの2人[残り全部]は東京にいる。"],[532,"All (of) the passengers were rescued.","乗客は全員救出された。"],[533,"We all thought (that) John was right.","私たちはみなジョンが正しいと思った。"],[534,"Both (of) his parents come from Osaka.","彼のご両親とも大阪の出身だ。"],[535,"Each of the rooms has a computer.","部屋にはそれぞれコンピュータが1台ずつある。"],[536,"You can choose either of the two colors.","その2色のうちどちらか一方を選べます。"],[537,"I like neither of these photos. || I don't like either of these photos.","この写真は2枚とも気に入らない。"],[538,"None of the milk was left.","ミルクは全然残っていなかった。"],[539,"Some of the students live in the dormitory.","その学生たちの中には寮に住んでいる者もいる。"],[540,"I haven't read any of her novels yet.","彼女の小説はまだ何も読んでいません。"],[541,"Do you have any brothers or sisters?","君にごきょうだいはいますか。"],[542,"Any time will do if it suits you.","君の都合のよいときならいつでも結構です。"],[543,"Would you like some more tea?","お茶のお代わりはいかがですか[←もう少しお茶を飲みませんか]。"],[544,"There's something noble about her.","彼女にはどこか気品がある。"],[545,"Is there anything wrong with you?","どうかしたのですか[どこか悪いのですか]。"],[546,"He has lost that new gold watch.","彼はあの新しい金の腕時計をなくした。"],[547,"Lucy was carrying a basket full of eggs.","ルーシーは卵のいっぱい入ったかごを持っていた。"],[548,"There's something wrong with this washing machine.","この洗濯機はどこか故障している。"],[549,"Who is the present mayor of this city?","この市の現在の市長はだれですか。"],[550,"The mayor was present at the ceremony.","市長はその式に出席していた。"],[551,"The British are said to be conservative.","イギリス人は保守的であると言われている。"],[552,"Americans usually like coffee better than tea.","アメリカ人は普通紅茶よりもコーヒーのほうが好きです。"],[553,"There were many tourists on the beach.","海辺にはたくさんの旅行者がいた。"],[554,"We didn't have much fun.","私たちはたいして楽しくなかった。"],[555,"We've had a few sunny days this winter.","今年の冬は天気のよい日が少しはあった。"],[556,"We've had few sunny days this winter.","今年の冬はほとんど天気のよい日がなかった。"],[557,"There is a little time left before departure.","出発までに時間が少しは残っている。"],[558,"There is little time left before departure.","出発までに時間がほとんど残っていない。"],[559,"Hundreds of people gathered in the concert hall.","何百人という人がコンサートホールに集まった。"],[560,"John married Kate in his early thirties.","ジョンは30代の初めにケイトと結婚した。"],[561,"My sister often watches dramas.","姉[妹]はよくドラマを見る。"],[562,"My father is usually home on Sundays.","父は日曜日にはたいてい家にいる。"],[563,"You should always be careful in your speech.","ことばづかいにはいつも気をつけるべきです。"],[564,"My brother began to study soon after supper.","兄[弟]は夕食がすむとすぐに勉強を始めた。"],[565,"Fortunately(,) the weather was very nice.","運よく天気はとてもよかった。"],[566,"I told him to come. However, he did not.","私は彼に来るように言った。しかしながら、彼は来なかった。"],[567,"I saw Mr. Wilson a week ago.","私は(今から)1週間前にウィルソン先生に会った。"],[568,"She said she had seen Mr. Wilson a week before.","彼女はその時から1週間前にウィルソン先生に会ったと言った。"],[569,"I never rode a roller coaster before.","私はこれまでにジェットコースターに乗ったことがありません。"],[570,"I saw Akira two years ago, but I haven't seen him since.","私は2年前アキラに会ったが、それ以来、会っていない。"],[571,"The room is large enough for us to work in.","その部屋は私たちが仕事をするのに十分な広さだ。"],[572,"There seems to be something wrong with John.","ジョンはどこかぐあいが悪いようだ。"]];

        // ==LOGIC-START==
        // マークアップ解析: テキスト / opt( ) / choice{a|b}
        function parseMarkup(str, i, stops) {
            const nodes = [];
            let buf = "";
            const flush = () => { if (buf) { nodes.push({ t: "text", v: buf }); buf = ""; } };
            while (i < str.length) {
                const c = str[i];
                if (stops.indexOf(c) >= 0) break;
                if (c === "{") {
                    flush();
                    i++;
                    const alts = [];
                    for (;;) {
                        const r = parseMarkup(str, i, ["|", "}"]);
                        alts.push(r.nodes);
                        i = r.i;
                        if (str[i] === "|") { i++; continue; }
                        if (str[i] === "}") i++;
                        break;
                    }
                    nodes.push({ t: "choice", alts: alts });
                } else if (c === "(") {
                    flush();
                    const r = parseMarkup(str, i + 1, [")"]);
                    i = r.i + 1;
                    nodes.push({ t: "opt", nodes: r.nodes });
                } else {
                    buf += c;
                    i++;
                }
            }
            flush();
            return { nodes: nodes, i: i };
        }

        function crossJoin(a, b) {
            const out = [];
            a.forEach(x => b.forEach(y => out.push(x + y)));
            return out;
        }

        function expandNodes(nodes) {
            let variants = [""];
            nodes.forEach(n => {
                if (n.t === "text") {
                    variants = variants.map(v => v + n.v);
                } else if (n.t === "opt") {
                    variants = crossJoin(variants, expandNodes(n.nodes).concat([""]));
                } else {
                    let flat = [];
                    n.alts.forEach(a => { flat = flat.concat(expandNodes(a)); });
                    variants = crossJoin(variants, flat);
                }
            });
            return variants;
        }

        function formatNodes(nodes) {
            return nodes.map(n => {
                if (n.t === "text") return n.v;
                if (n.t === "opt") return "(" + formatNodes(n.nodes) + ")";
                const alts = n.alts.map(formatNodes);
                const allSentences = alts.every(a => /[.?!]$/.test(a.trim()));
                if (allSentences) return alts.join(" / ");
                return alts[0] + " [" + alts.slice(1).join(" / ") + "]";
            }).join("");
        }

        // 比較用の正規化（引用符・ダッシュ・空白のゆれだけ吸収。大文字小文字・スペル・句読点は厳密）
        function normalizeAnswer(str) {
            return String(str)
                .replace(/[\u2018\u2019\u02BC]/g, "'")
                .replace(/[\u201C\u201D]/g, '"')
                .replace(/\s*[\u2014\u2013\u2015\u2212]\s*/g, " \u2014 ")
                .replace(/\s+-\s+/g, " \u2014 ")
                .replace(/\s+/g, " ")
                .trim();
        }

        // 1つのマークアップ文字列から {display, variants} を作る
        function compileSentence(markup) {
            const parts = markup.split("||").map(p => p.trim()).filter(Boolean);
            const display = [];
            let variants = [];
            parts.forEach(p => {
                const nodes = parseMarkup(p, 0, []).nodes;
                display.push(formatNodes(nodes).replace(/\s+/g, " ").trim());
                variants = variants.concat(expandNodes(nodes));
            });
            const seen = new Set();
            const uniq = [];
            variants.forEach(v => {
                const n = normalizeAnswer(v).replace(/\s+([.,!?;:])/g, "$1");
                if (!seen.has(n)) { seen.add(n); uniq.push(n); }
            });
            return { display: display.join("\n"), variants: uniq };
        }

        function levenshtein(a, b) {
            const m = a.length, n = b.length;
            let prev = new Array(n + 1);
            for (let j = 0; j <= n; j++) prev[j] = j;
            for (let i = 1; i <= m; i++) {
                const cur = [i];
                for (let j = 1; j <= n; j++) {
                    cur[j] = Math.min(prev[j] + 1, cur[j - 1] + 1, prev[j - 1] + (a[i - 1] === b[j - 1] ? 0 : 1));
                }
                prev = cur;
            }
            return prev[n];
        }

        function closestVariant(userNorm, variants) {
            let best = variants[0], bestD = Infinity;
            variants.forEach(v => {
                const d = levenshtein(userNorm, v);
                if (d < bestD) { bestD = d; best = v; }
            });
            return best;
        }
        // ==LOGIC-END==

        const SENT_DATA = SENT_RAW.map(r => {
            const c = compileSentence(r[1]);
            return {
                id: r[0], key: "s" + r[0], kind: "sent",
                word: "暗唱例文", jp: r[2], en: c.display,
                variants: c.variants, speak: c.variants[0],
                highlightWord: ""
            };
        });
        const ALL_ITEMS = PHRASE_DATA.concat(SENT_DATA);

        function getVariants(item) {
            if (item.variants) return item.variants;
            item.variants = [normalizeAnswer(item.en)];
            return item.variants;
        }

        // クイック選択プリセット定義
        const RANGE_PRESETS = {
            vocab: [
                { label: "全範囲 (1〜2027)", min: 1, max: 2027 },
                { label: "Stage 1 基礎 (1〜600)", min: 1, max: 600 },
                { label: "Stage 2 重要 (601〜1200)", min: 601, max: 1200 },
                { label: "Stage 3 発展 (1201〜1685)", min: 1201, max: 1685 },
                { label: "Stage 4 最難関 (1686〜2027)", min: 1686, max: 2027 }
            ],
            sent: [
                { label: "全範囲 (1〜572)", min: 1, max: 572 },
                { label: "1〜66", min: 1, max: 66 },
                { label: "67〜184", min: 67, max: 184 },
                { label: "185〜296", min: 185, max: 296 },
                { label: "297〜395", min: 297, max: 395 },
                { label: "396〜515", min: 396, max: 515 },
                { label: "516〜572", min: 516, max: 572 }
            ]
        };

        const STORAGE_KEY = "systan_minimal_phrase_progress_v1";
        const BACKUP_STORAGE_KEY = "systan_minimal_phrase_backup_slot_v1";

        // 既存文字列('mastered'|'review')と新オブジェクト形式の両方を安全に扱う正規化関数
        function normalizeRecord(rawVal) {
            if (!rawVal) {
                return { status: "unlearned", wrongCount: 0, streak: 0, updatedAt: null };
            }
            if (typeof rawVal === "string") {
                return {
                    status: rawVal,
                    wrongCount: rawVal === "review" ? 1 : 0,
                    streak: rawVal === "mastered" ? 2 : 0,
                    updatedAt: null
                };
            }
            return {
                status: rawVal.status || "unlearned",
                wrongCount: Number(rawVal.wrongCount) || 0,
                streak: Number(rawVal.streak) || 0,
                updatedAt: rawVal.updatedAt || null
            };
        }

        function getItemStatus(id) {
            return normalizeRecord(progressMap[id]).status;
        }

        function getItemRecord(id) {
            return normalizeRecord(progressMap[id]);
        }

        // 回答結果を記録（2回連続正解で習得済み、間違えたら要復習）
        function recordStudyResult(id, isCorrect) {
            const prev = normalizeRecord(progressMap[id]);
            const nextWrong = isCorrect ? prev.wrongCount : prev.wrongCount + 1;
            const nextStreak = isCorrect ? prev.streak + 1 : 0;
            const nextStatus = !isCorrect
                ? "review"
                : (nextStreak >= 2 ? "mastered" : (prev.status === "mastered" ? "mastered" : "review"));

            progressMap[id] = {
                status: nextStatus,
                wrongCount: nextWrong,
                streak: nextStreak,
                updatedAt: Date.now()
            };
            saveProgress();
        }

        // 間違えた問題を2問後に再出題キューへ挿入（1回のみ再出題）
        function enqueueReviewIfNeeded(item, isCorrect) {
            if (isCorrect || item._isRequeue) return;
            const requeueItem = { ...item, _isRequeue: true };
            const insertOffset = 2;
            const targetIdx = Math.min(
                sessionState.queue.length,
                sessionState.currentIndex + 1 + insertOffset
            );
            sessionState.queue.splice(targetIdx, 0, requeueItem);
        }

        // サイト内バックアップUIの更新
        function updateBackupUI() {
            const statusEl = document.getElementById("backup-slot-status");
            const restoreBtn = document.getElementById("btn-restore-slot");
            if (!statusEl || !restoreBtn) return;
            try {
                const raw = localStorage.getItem(BACKUP_STORAGE_KEY);
                if (!raw) {
                    statusEl.textContent = "スロット未保存";
                    statusEl.className = "self-start sm:self-auto text-[11px] font-bold px-2.5 py-1 rounded-full bg-slate-100 text-slate-500";
                    restoreBtn.disabled = true;
                    return;
                }
                const parsed = JSON.parse(raw);
                const dateStr = parsed.savedAt ? new Date(parsed.savedAt).toLocaleString("ja-JP", { month: "numeric", day: "numeric", hour: "2-digit", minute: "2-digit" }) : "保存済み";
                statusEl.textContent = `保存済み: ${dateStr}`;
                statusEl.className = "self-start sm:self-auto text-[11px] font-bold px-2.5 py-1 rounded-full bg-emerald-50 text-emerald-700 border border-emerald-200";
                restoreBtn.disabled = false;
            } catch (e) {
                statusEl.textContent = "スロット読込エラー";
                restoreBtn.disabled = true;
            }
        }

        function showBackupFeedback(msg, isError = false) {
            const el = document.getElementById("backup-feedback-msg");
            if (!el) return;
            el.textContent = msg;
            el.className = isError
                ? "text-xs font-bold text-rose-600"
                : "text-xs font-bold text-emerald-600";
            el.classList.remove("hidden");
        }

        function saveBackupSlot() {
            try {
                const payload = {
                    savedAt: new Date().toISOString(),
                    progressMap: progressMap
                };
                localStorage.setItem(BACKUP_STORAGE_KEY, JSON.stringify(payload));
                updateBackupUI();
                showMessageModal("バックアップ完了", "現在の学習記録をブラウザ内の退避スロットに保存しました。");
            } catch (e) {
                showMessageModal("保存エラー", "ブラウザの保存容量が不足しているか、保存がブロックされています。");
            }
        }

        function restoreBackupSlot() {
            showModal(
                "スロットから復元しますか？",
                "現在の学習記録は、退避スロットに保存された内容で上書きされます。よろしいですか？",
                () => {
                    try {
                        const raw = localStorage.getItem(BACKUP_STORAGE_KEY);
                        if (!raw) return;
                        const parsed = JSON.parse(raw);
                        if (parsed && typeof parsed.progressMap === "object") {
                            progressMap = parsed.progressMap;
                            saveProgress();
                            updateHomeUI();
                            updateBackupUI();
                            showMessageModal("復元完了", "退避スロットから学習記録を復元しました。");
                        }
                    } catch (e) {
                        showMessageModal("復元エラー", "バックアップデータの読み込みに失敗しました。");
                    }
                }
            );
        }

        function exportBackupTextToBox() {
            const box = document.getElementById("backup-text-box");
            if (!box) return;
            const bundle = {
                app: "systan-minimal-phrase",
                version: 2,
                exportedAt: new Date().toISOString(),
                progressMap: progressMap
            };
            box.value = JSON.stringify(bundle);
            showBackupFeedback("バックアップ文字列を出力しました。「コピー」ボタンで保存できます。", false);
        }

        function copyBackupText() {
            const box = document.getElementById("backup-text-box");
            if (!box) return;
            if (!box.value.trim()) {
                exportBackupTextToBox();
            }
            box.select();
            if (navigator.clipboard && navigator.clipboard.writeText) {
                navigator.clipboard.writeText(box.value)
                    .then(() => showBackupFeedback("クリップボードにコピーしました。メモ帳などに貼り付けて保管してください。", false))
                    .catch(() => {
                        document.execCommand("copy");
                        showBackupFeedback("テキストを選択・コピーしました。", false);
                    });
            } else {
                document.execCommand("copy");
                showBackupFeedback("テキストを選択・コピーしました。", false);
            }
        }

        function importBackupTextFromBox() {
            const box = document.getElementById("backup-text-box");
            if (!box || !box.value.trim()) {
                showBackupFeedback("復元するバックアップ文字列を貼り付けてください。", true);
                return;
            }
            try {
                const parsed = JSON.parse(box.value.trim());
                const data = parsed && parsed.progressMap ? parsed.progressMap : parsed;
                if (!data || typeof data !== "object" || Array.isArray(data)) {
                    throw new Error("Invalid format");
                }
                showModal(
                    "テキストから復元しますか？",
                    "現在の学習記録を、貼り付けたバックアップ文字列の内容で上書きします。よろしいですか？",
                    () => {
                        progressMap = data;
                        saveProgress();
                        updateHomeUI();
                        updateBackupUI();
                        showBackupFeedback("学習記録を復元しました！", false);
                    }
                );
            } catch (e) {
                showBackupFeedback("形式が正しくありません。出力された文字列をそのまま貼り付けてください。", true);
            }
        }

        /**
         * 2. アプリケーション状態管理
         */
        let progressMap = {}; // { [id]: 'mastered' | 'review' } (未登録は未学習)
        let appMode = null; // 'vocab' | 'sent' | 'both'
        const CORPORA = {
            vocab: { label: "システム英単語", short: "シス単", items: PHRASE_DATA, color: "systan" },
            sent: { label: "暗唱例文", short: "暗唱例文", items: SENT_DATA, color: "emerald" }
        };
        const rangeState = {
            vocab: { start: 1, end: PHRASE_DATA.length },
            sent: { start: 1, end: SENT_DATA.length }
        };
        let selectedOrderMode = "sequential"; // 'sequential' | 'random' | 'weak'
        let listFilterStatus = "all"; // 'all' | 'mastered' | 'review' | 'unlearned'

        // 学習セッション状態
        let sessionState = {
            active: false,
            mode: null, // 'card' | 'write'
            queue: [],
            currentIndex: 0,
            results: [], // { item, isCorrect, userInput? }
            cardStepAKnown: false,
            writeChecked: false
        };

        /**
         * 3. 初期化処理
         */
        window.onload = function() {
            loadProgress();
            updateHomeUI();
            updateBackupUI();
            setupKeyboardShortcuts();
        };

        // localStorageから学習記録を読み込み
        function loadProgress() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (raw) {
                    progressMap = JSON.parse(raw);
                }
            } catch (e) {
                console.error("Failed to load progress:", e);
                progressMap = {};
            }
        }

        // localStorageへ学習記録を保存
        function saveProgress() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(progressMap));
            } catch (e) {
                console.error("Failed to save progress:", e);
            }
        }

        function activeCorpora() {
            if (appMode === "vocab") return ["vocab"];
            if (appMode === "sent") return ["sent"];
            if (appMode === "both") return ["vocab", "sent"];
            return [];
        }

        function optionLabel(c, item) {
            if (c === "vocab") return `No. ${item.id} (${item.word})`;
            const t = item.en.split("\n")[0].replace(/[{}]/g, "");
            return `No. ${item.id} ${t.length > 34 ? t.slice(0, 34) + "…" : t}`;
        }

        // 教材ごとの範囲選択パネルを生成
        function renderRangePanels() {
            const container = document.getElementById("range-panels");
            const list = activeCorpora();
            container.innerHTML = list.map((c, idx) => {
                const info = CORPORA[c];
                const st = rangeState[c];
                const opts = info.items.map(it => `<option value="${it.id}">${escapeHtml(optionLabel(c, it))}</option>`).join("");
                const presets = RANGE_PRESETS[c].map(p => `
                    <button type="button" onclick="applyRangePreset('${c}', ${p.min}, ${p.max})" class="text-[11px] font-bold px-2.5 py-1 rounded-full bg-white text-slate-700 hover:bg-slate-100 border border-slate-300 transition">${p.label}</button>`).join("");
                const accent = c === "vocab" ? "text-systan-700 bg-systan-50 border-systan-200" : "text-emerald-700 bg-emerald-50 border-emerald-200";
                const title = list.length === 2 ? `${idx + 1}. ${info.label}の出題範囲` : "1. 出題範囲を選択（1番ずつ指定可能）";
                return `
                <div class="rounded-2xl border ${accent} p-3.5 space-y-2.5" data-corpus="${c}">
                    <div class="flex flex-wrap items-center justify-between gap-2">
                        <label class="block text-sm font-bold text-slate-700">${title}</label>
                        <div class="flex items-center gap-1">
                            <button type="button" onclick="shiftRange('${c}', -1)" title="範囲全体を1つ前へずらす" class="px-2 py-1 text-xs font-bold text-slate-600 bg-white hover:bg-slate-100 border border-slate-300 rounded-md transition"><i class="fa-solid fa-caret-left mr-0.5"></i>1つ前へ</button>
                            <button type="button" onclick="shiftRange('${c}', 1)" title="範囲全体を1つ次へずらす" class="px-2 py-1 text-xs font-bold text-slate-600 bg-white hover:bg-slate-100 border border-slate-300 rounded-md transition">1つ次へ<i class="fa-solid fa-caret-right ml-0.5"></i></button>
                        </div>
                    </div>
                    <div class="flex flex-wrap items-center gap-1.5">${presets}</div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                        ${["start", "end"].map(side => `
                        <div class="bg-white border border-slate-200 rounded-xl p-2">
                            <div class="text-[11px] font-bold text-slate-500 px-1 mb-1">${side === "start" ? "開始 (From)" : "終了 (To)"}</div>
                            <div class="flex items-center gap-1">
                                <button type="button" onclick="step${side === "start" ? "Start" : "End"}Range('${c}', -1)" aria-label="1つ減らす" class="w-9 h-9 shrink-0 rounded-lg bg-white border border-slate-300 hover:bg-slate-100 text-slate-600 transition"><i class="fa-solid fa-minus text-xs"></i></button>
                                <div class="relative flex-1 min-w-0">
                                    <select id="select-range-${side}-${c}" onchange="onGranularRangeChange('${c}', '${side}')" class="w-full appearance-none bg-white border border-slate-300 rounded-lg pl-3 pr-7 py-2 text-sm font-bold text-slate-800 focus:outline-none focus:border-systan-500 truncate">${opts}</select>
                                    <div class="pointer-events-none absolute inset-y-0 right-0 flex items-center px-2 text-slate-400"><i class="fa-solid fa-chevron-down text-[10px]"></i></div>
                                </div>
                                <button type="button" onclick="step${side === "start" ? "Start" : "End"}Range('${c}', 1)" aria-label="1つ増やす" class="w-9 h-9 shrink-0 rounded-lg bg-white border border-slate-300 hover:bg-slate-100 text-slate-600 transition"><i class="fa-solid fa-plus text-xs"></i></button>
                            </div>
                        </div>`).join("")}
                    </div>
                </div>`;
            }).join("");
            list.forEach(syncRangeDropdownValues);
            document.getElementById("order-step-label").textContent = String(list.length + 1);
        }

        function syncRangeDropdownValues(c) {
            const st = rangeState[c];
            const s = document.getElementById(`select-range-start-${c}`);
            const e = document.getElementById(`select-range-end-${c}`);
            if (s) s.value = st.start;
            if (e) e.value = st.end;
        }

        function corpusBounds(c) {
            const items = CORPORA[c].items;
            return { min: items[0].id, max: items[items.length - 1].id };
        }

        // プルダウン直接変更時の処理（常に start <= end を維持）
        function onGranularRangeChange(c, side) {
            const st = rangeState[c];
            const sv = parseInt(document.getElementById(`select-range-start-${c}`).value, 10);
            const ev = parseInt(document.getElementById(`select-range-end-${c}`).value, 10);
            if (side === "start") {
                st.start = sv;
                if (st.start > st.end) st.end = st.start;
            } else {
                st.end = ev;
                if (st.end < st.start) st.start = st.end;
            }
            syncRangeDropdownValues(c);
            updateHomeUI();
        }

        function stepStartRange(c, delta) {
            const st = rangeState[c], b = corpusBounds(c);
            st.start = Math.max(b.min, Math.min(b.max, st.start + delta));
            if (st.start > st.end) st.end = st.start;
            syncRangeDropdownValues(c);
            updateHomeUI();
        }

        function stepEndRange(c, delta) {
            const st = rangeState[c], b = corpusBounds(c);
            st.end = Math.max(b.min, Math.min(b.max, st.end + delta));
            if (st.end < st.start) st.start = st.end;
            syncRangeDropdownValues(c);
            updateHomeUI();
        }

        // 選択中の範囲幅を保ったまま全体を1つずつスライド
        function shiftRange(c, delta) {
            const st = rangeState[c], b = corpusBounds(c);
            const span = st.end - st.start;
            let ns = st.start + delta, ne = st.end + delta;
            if (ns < b.min) { ns = b.min; ne = b.min + span; }
            if (ne > b.max) { ne = b.max; ns = b.max - span; }
            st.start = ns;
            st.end = ne;
            syncRangeDropdownValues(c);
            updateHomeUI();
        }

        function applyRangePreset(c, min, max) {
            rangeState[c].start = min;
            rangeState[c].end = max;
            syncRangeDropdownValues(c);
            updateHomeUI();
        }

        // 教材（モード）選択
        function selectMode(mode) {
            appMode = mode;
            const badge = document.getElementById("mode-badge");
            badge.textContent = mode === "vocab" ? "シス単" : mode === "sent" ? "暗唱例文" : "シス単＋暗唱例文";
            document.getElementById("write-btn-desc").textContent = mode === "vocab"
                ? "スペル・記号・大文字小文字まで厳密チェック"
                : "完全一致（( )内は省略可・別解もOK）";
            renderRangePanels();
            switchView("view-home");
        }

        function navigateMenu() {
            switchView("view-menu");
        }

        /**
         * 4. ホーム画面のUI更新・フィルタリングロジック
         */
        function getRangeItems() {
            let out = [];
            activeCorpora().forEach(c => {
                const st = rangeState[c];
                out = out.concat(CORPORA[c].items.filter(item => item.id >= st.start && item.id <= st.end));
            });
            return out;
        }

        function rangeSummaryText() {
            return activeCorpora().map(c => {
                const st = rangeState[c];
                const body = st.start === st.end ? `No. ${st.start}（1問指定）` : `No. ${st.start} 〜 No. ${st.end}`;
                return appMode === "both" ? `${CORPORA[c].short} ${body}` : body;
            }).join(" ／ ");
        }

        function getTargetStudyItems() {
            let items = getRangeItems();
            if (selectedOrderMode === "weak") {
                items = items
                    .filter(item => getItemStatus(item.key) === "review")
                    .sort((a, b) => {
                        const recA = getItemRecord(a.key);
                        const recB = getItemRecord(b.key);
                        if (recB.wrongCount !== recA.wrongCount) {
                            return recB.wrongCount - recA.wrongCount;
                        }
                        return (recA.updatedAt || 0) - (recB.updatedAt || 0);
                    });
            }
            if (selectedOrderMode === "random") {
                items = shuffleArray([...items]);
            }
            return items;
        }

        function shuffleArray(array) {
            for (let i = array.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [array[i], array[j]] = [array[j], array[i]];
            }
            return array;
        }

        function setOrderMode(mode) {
            selectedOrderMode = mode;
            document.querySelectorAll(".order-btn").forEach(btn => {
                btn.classList.remove("bg-white", "text-systan-600", "shadow-sm");
                btn.classList.add("text-slate-600");
            });
            const activeBtn = document.getElementById(`order-${mode}`);
            activeBtn.classList.remove("text-slate-600");
            activeBtn.classList.add("bg-white", "text-systan-600", "shadow-sm");
            updateHomeUI();
        }

        function setListFilter(status) {
            listFilterStatus = status;
            document.querySelectorAll(".list-filter-btn").forEach(btn => {
                btn.classList.remove("bg-systan-100", "text-systan-700");
                btn.classList.add("text-slate-500");
            });
            const activeBtn = document.getElementById(`list-filter-${status}`);
            activeBtn.classList.remove("text-slate-500");
            activeBtn.classList.add("bg-systan-100", "text-systan-700");
            renderWordList();
        }

        function countStatus(items) {
            let mastered = 0, review = 0;
            items.forEach(item => {
                const status = getItemStatus(item.key);
                if (status === "mastered") mastered++;
                else if (status === "review") review++;
            });
            return { total: items.length, mastered: mastered, review: review, unlearned: items.length - mastered - review };
        }

        function updateHomeUI() {
            // 全体統計（シス単＋暗唱例文の合計）
            const all = countStatus(ALL_ITEMS);
            document.getElementById("stat-total-count").textContent = all.total;
            document.getElementById("stat-mastered").textContent = all.mastered;
            document.getElementById("stat-review").textContent = all.review;
            document.getElementById("stat-unlearned").textContent = all.unlearned;
            document.getElementById("bar-mastered").style.width = `${(all.mastered / all.total) * 100}%`;
            document.getElementById("bar-review").style.width = `${(all.review / all.total) * 100}%`;

            const v = countStatus(PHRASE_DATA), se = countStatus(SENT_DATA);
            const line = (x) => `習得 ${x.mastered} ／ 要復習 ${x.review} ／ 全${x.total}`;
            document.getElementById("menu-stat-vocab").textContent = line(v);
            document.getElementById("menu-stat-sent").textContent = line(se);
            document.getElementById("menu-stat-both").textContent = `合計 習得 ${all.mastered} ／ 要復習 ${all.review}`;

            if (!appMode) return;

            // 選択中の出題数更新
            const targetItems = getTargetStudyItems();
            const rangeLabelText = rangeSummaryText();
            document.getElementById("selected-range-summary").textContent = rangeLabelText;
            document.getElementById("filtered-count").textContent = targetItems.length;

            // 一覧ラベルとリスト更新
            document.getElementById("list-range-label").textContent = rangeLabelText;
            renderWordList();
        }

        function renderWordList() {
            const container = document.getElementById("word-list-container");
            const rangeItems = getRangeItems();
            const searchInput = document.getElementById("list-search-input");
            const query = searchInput ? searchInput.value.trim().toLowerCase() : "";

            const filtered = rangeItems.filter(item => {
                const st = getItemStatus(item.key);
                if (listFilterStatus !== "all" && st !== listFilterStatus) return false;
                if (query) {
                    const matchId = String(item.id) === query;
                    const matchWord = item.kind === "vocab" && item.word.toLowerCase().includes(query);
                    const matchEn = item.en.toLowerCase().includes(query);
                    const matchJp = item.jp.toLowerCase().includes(query);
                    return matchId || matchWord || matchEn || matchJp;
                }
                return true;
            });

            if (filtered.length === 0) {
                container.innerHTML = `
                    <div class="p-8 text-center text-slate-400 text-sm">
                        該当するフレーズはありません。
                    </div>
                `;
                return;
            }

            // パフォーマンス最適化のため初期表示上限を設けつつ描画
            const displayItems = filtered.slice(0, 300);
            const remainingCount = filtered.length - displayItems.length;

            let html = displayItems.map(item => {
                const st = getItemStatus(item.key);
                let badgeHtml = "";
                if (st === "mastered") {
                    badgeHtml = `<span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-bold bg-emerald-100 text-emerald-700"><i class="fa-solid fa-check"></i>習得済</span>`;
                } else if (st === "review") {
                    badgeHtml = `<span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-bold bg-amber-100 text-amber-800"><i class="fa-solid fa-rotate-right"></i>要復習</span>`;
                } else {
                    badgeHtml = `<span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-bold bg-slate-100 text-slate-500">未学習</span>`;
                }

                return `
                    <div class="p-3.5 sm:px-5 hover:bg-slate-50/80 transition flex items-center justify-between gap-3">
                        <div class="flex items-start sm:items-center gap-3 min-w-0">
                            <span class="text-xs font-extrabold ${item.kind === "sent" ? "text-emerald-700 bg-emerald-50" : "text-systan-600 bg-systan-50"} px-2 py-1 rounded-md shrink-0 w-16 text-center">
                                ${item.kind === "sent" ? "例文 " : ""}${item.id}
                            </span>
                            <div class="min-w-0">
                                <div class="text-sm font-bold text-slate-800 truncate">${escapeHtml(item.jp)}</div>
                                <div class="text-xs font-medium text-slate-500 truncate mt-0.5">${highlightPhraseHtml(item.en, item.highlightWord)}</div>
                            </div>
                        </div>
                        <div class="shrink-0">
                            ${badgeHtml}
                        </div>
                    </div>
                `;
            }).join("");

            if (remainingCount > 0) {
                html += `
                    <div class="p-4 text-center text-xs font-semibold text-slate-500 bg-slate-50">
                        他 ${remainingCount} 件のフレーズが含まれています（範囲を狭めるか検索ボックスで絞り込めます）
                    </div>
                `;
            }

            container.innerHTML = html;
        }

        /**
         * 5. 画面遷移・ナビゲーション
         */
        function switchView(viewId) {
            ["view-menu", "view-home", "view-card", "view-write", "view-result"].forEach(id => {
                document.getElementById(id).classList.add("hidden");
            });
            document.getElementById(viewId).classList.remove("hidden");

            const homeNavBtn = document.getElementById("btn-home-nav");
            if (viewId === "view-home" || viewId === "view-menu") {
                homeNavBtn.classList.add("hidden");
                sessionState.active = false;
                updateHomeUI();
            } else {
                homeNavBtn.classList.remove("hidden");
            }
            window.scrollTo({ top: 0, behavior: "smooth" });
        }

        function navigateHome() {
            switchView(appMode ? "view-home" : "view-menu");
        }

        function confirmQuitStudy() {
            if (sessionState.active && (document.getElementById("view-card").classList.contains("hidden") === false || document.getElementById("view-write").classList.contains("hidden") === false)) {
                showModal(
                    "学習を中断しますか？",
                    "これまでの回答はすでに記録されています。設定画面に戻りますか？",
                    () => navigateHome()
                );
            } else {
                navigateHome();
            }
        }

        /**
         * 6. 学習セッション開始
         */
        function startStudy(mode, customItems = null) {
            const items = customItems || getTargetStudyItems();
            if (items.length === 0) {
                showMessageModal(
                    "出題できる問題がありません",
                    selectedOrderMode === "weak"
                        ? "選択中の範囲に「要復習（苦手）」の問題がありません。他の出題順序をお試しください！"
                        : "出題範囲に問題が見つかりませんでした。"
                );
                return;
            }

            sessionState = {
                active: true,
                mode: mode,
                queue: items,
                currentIndex: 0,
                results: [],
                cardStepAKnown: false,
                writeChecked: false
            };

            if (mode === "card") {
                switchView("view-card");
                renderCardQuestion();
            } else {
                switchView("view-write");
                renderWriteQuestion();
            }
        }

        /**
         * 7. 「カードで覚える」モードロジック
         */
        function renderCardQuestion() {
            const item = sessionState.queue[sessionState.currentIndex];
            const total = sessionState.queue.length;
            const currentNum = sessionState.currentIndex + 1;

            const isSent = item.kind === "sent";
            document.getElementById("card-kind-label").textContent = isSent ? "例文 " : "";
            document.getElementById("card-word-id").textContent = item.id;
            const jpCard = document.getElementById("card-jp-text");
            jpCard.className = (isSent ? "text-xl sm:text-2xl leading-relaxed" : "text-2xl sm:text-3xl leading-snug") + " font-extrabold text-slate-900 tracking-tight";
            document.getElementById("card-progress-current").textContent = currentNum;
            document.getElementById("card-progress-total").textContent = total;
            document.getElementById("card-progress-bar").style.width = `${(currentNum / total) * 100}%`;

            // 日本語フレーズを表示
            document.getElementById("card-jp-text").textContent = item.jp;

            // ステップA状態にリセット
            document.getElementById("card-step-a-controls").classList.remove("hidden");
            document.getElementById("card-step-b-area").classList.add("hidden");
            document.getElementById("card-step-b-known-choices").classList.add("hidden");
            document.getElementById("card-step-b-unknown-choices").classList.add("hidden");
        }

        // ステップAで「知ってる(true)」「知らない(false)」を選択
        function handleCardStepA(isKnown) {
            sessionState.cardStepAKnown = isKnown;
            const item = sessionState.queue[sessionState.currentIndex];

            // 解答データセット
            const isSentCard = item.kind === "sent";
            document.getElementById("card-headword-label").textContent = isSentCard ? "出典:" : "見出し語:";
            document.getElementById("card-headword").textContent = isSentCard ? `暗唱例文 No. ${item.id}` : item.word;
            const enCard = document.getElementById("card-en-text");
            enCard.className = "whitespace-pre-line " + (isSentCard ? "text-xl sm:text-2xl leading-relaxed" : "text-2xl sm:text-3xl leading-relaxed") + " font-extrabold text-slate-900 tracking-tight";
            enCard.innerHTML = highlightPhraseHtml(item.en, item.highlightWord, true);

            // UI切り替え
            document.getElementById("card-step-a-controls").classList.add("hidden");
            document.getElementById("card-step-b-area").classList.remove("hidden");

            if (isKnown) {
                document.getElementById("card-step-b-known-choices").classList.remove("hidden");
                document.getElementById("card-step-b-unknown-choices").classList.add("hidden");
            } else {
                document.getElementById("card-step-b-known-choices").classList.add("hidden");
                document.getElementById("card-step-b-unknown-choices").classList.remove("hidden");
            }
        }

        // ステップBで最終確定して次へ進む
        function finalizeCardAnswer(isMastered) {
            const item = sessionState.queue[sessionState.currentIndex];

            // ステータス更新（2回連続正解で習得済み）
            recordStudyResult(item.key, isMastered);
            enqueueReviewIfNeeded(item, isMastered);

            sessionState.results.push({
                item: item,
                isCorrect: isMastered,
                isRequeue: Boolean(item._isRequeue)
            });

            sessionState.currentIndex++;
            if (sessionState.currentIndex < sessionState.queue.length) {
                renderCardQuestion();
            } else {
                showResultView();
            }
        }

        /**
         * 8. 「書いて覚える」モードロジック（厳密一致判定）
         */
        function renderWriteQuestion() {
            const item = sessionState.queue[sessionState.currentIndex];
            const total = sessionState.queue.length;
            const currentNum = sessionState.currentIndex + 1;

            sessionState.writeChecked = false;

            const isSentW = item.kind === "sent";
            document.getElementById("write-kind-label").textContent = isSentW ? "例文 " : "";
            document.getElementById("write-word-id").textContent = item.id;
            document.getElementById("write-strict-note").textContent = appMode === "vocab"
                ? "※大文字・小文字・記号も厳密判定"
                : "※完全一致（( )内は省略可・別解もOK）";
            document.getElementById("write-jp-text").className = (isSentW ? "text-xl sm:text-2xl leading-relaxed" : "text-2xl sm:text-3xl leading-snug") + " font-extrabold text-slate-900 tracking-tight";
            document.getElementById("write-progress-current").textContent = currentNum;
            document.getElementById("write-progress-total").textContent = total;
            document.getElementById("write-progress-bar").style.width = `${(currentNum / total) * 100}%`;

            document.getElementById("write-jp-text").textContent = item.jp;

            const inputEl = document.getElementById("write-input");
            inputEl.value = "";
            inputEl.disabled = false;
            inputEl.classList.remove("border-emerald-400", "bg-emerald-50/40", "border-rose-400", "bg-rose-50/40");

            document.getElementById("btn-write-submit").classList.remove("hidden");
            document.getElementById("write-feedback-area").classList.add("hidden");
            document.getElementById("write-result-correct").classList.add("hidden");
            document.getElementById("write-result-incorrect").classList.add("hidden");

            setTimeout(() => inputEl.focus(), 50);
        }

        function checkWriteAnswer() {
            if (sessionState.writeChecked) return;

            const inputEl = document.getElementById("write-input");
            // 前後の不要な空白のみtrimし、文中の大文字・小文字・記号・スペースは完全一致を要求
            const userTrimmed = inputEl.value.trim();

            if (userTrimmed.length === 0) {
                inputEl.focus();
                return;
            }

            sessionState.writeChecked = true;
            inputEl.disabled = true;

            const item = sessionState.queue[sessionState.currentIndex];
            const expected = item.en;
            // シス単のみ: 従来どおり完全一致 / 暗唱例文・ミックス: ( )省略可・別解OKの完全一致
            const lenient = appMode !== "vocab";
            const userNorm = normalizeAnswer(userTrimmed);
            const variants = getVariants(item);
            const isExactMatch = lenient ? variants.indexOf(userNorm) >= 0 : (userTrimmed === expected);
            const diffTarget = lenient ? closestVariant(userNorm, variants) : expected;

            // 学習履歴を更新（2回連続正解で習得済み）
            recordStudyResult(item.key, isExactMatch);
            enqueueReviewIfNeeded(item, isExactMatch);

            sessionState.results.push({
                item: item,
                isCorrect: isExactMatch,
                userInput: userTrimmed,
                isRequeue: Boolean(item._isRequeue)
            });

            // フィードバックUI表示
            document.getElementById("btn-write-submit").classList.add("hidden");
            document.getElementById("write-feedback-area").classList.remove("hidden");

            if (isExactMatch) {
                inputEl.classList.add("border-emerald-400", "bg-emerald-50/40");
                document.getElementById("write-result-correct").classList.remove("hidden");
                document.getElementById("write-correct-en-display").innerHTML = highlightPhraseHtml(expected, item.highlightWord, false);
            } else {
                inputEl.classList.add("border-rose-400", "bg-rose-50/40");
                document.getElementById("write-result-incorrect").classList.remove("hidden");
                const isSentF = item.kind === "sent";
                document.getElementById("write-headword-caption").textContent = isSentF ? "出典: " : "見出し語: ";
                document.getElementById("write-headword-label").textContent = isSentF ? `暗唱例文 No. ${item.id}` : item.word;
                document.getElementById("write-diff-user").innerHTML = buildCharDiffHtml(lenient ? userNorm : userTrimmed, diffTarget);
                document.getElementById("write-diff-expected").innerHTML = highlightPhraseHtml(expected, item.highlightWord, false);
            }
        }

        function nextWriteQuestion() {
            sessionState.currentIndex++;
            if (sessionState.currentIndex < sessionState.queue.length) {
                renderWriteQuestion();
            } else {
                showResultView();
            }
        }

        // ユーザー入力と正解を編集距離で対応づけ、一致しない文字を赤くハイライト表示
        function buildCharDiffHtml(userStr, expectedStr) {
            const m = userStr.length, n = expectedStr.length;
            const dp = [];
            for (let i = 0; i <= m; i++) {
                dp.push(new Array(n + 1).fill(0));
                dp[i][0] = i;
            }
            for (let j = 0; j <= n; j++) dp[0][j] = j;
            for (let i = 1; i <= m; i++) {
                for (let j = 1; j <= n; j++) {
                    dp[i][j] = Math.min(
                        dp[i - 1][j] + 1,
                        dp[i][j - 1] + 1,
                        dp[i - 1][j - 1] + (userStr[i - 1] === expectedStr[j - 1] ? 0 : 1)
                    );
                }
            }
            const ok = new Array(m).fill(false);
            let missing = 0;
            let i = m, j = n;
            while (i > 0 || j > 0) {
                if (i > 0 && j > 0 && userStr[i - 1] === expectedStr[j - 1] && dp[i][j] === dp[i - 1][j - 1]) {
                    ok[i - 1] = true; i--; j--;
                } else if (i > 0 && j > 0 && dp[i][j] === dp[i - 1][j - 1] + 1) {
                    i--; j--;
                } else if (i > 0 && dp[i][j] === dp[i - 1][j] + 1) {
                    i--;
                } else {
                    missing++; j--;
                }
            }
            let html = "";
            for (let k = 0; k < m; k++) {
                const ch = userStr[k];
                const displayChar = ch === " " ? "&nbsp;" : escapeHtml(ch);
                html += ok[k]
                    ? `<span class="text-slate-800">${displayChar}</span>`
                    : `<span class="bg-rose-200 text-rose-900 px-0.5 rounded underline decoration-rose-500">${displayChar}</span>`;
            }
            if (missing > 0) {
                html += `<span class="inline-block ml-1 text-xs font-sans font-bold text-rose-600 bg-rose-100 px-1.5 py-0.5 rounded">（文字不足: ${missing}文字）</span>`;
            }
            return html;
        }

        /**
         * 9. 結果画面ロジック
         */
        function showResultView() {
            sessionState.active = false;
            switchView("view-result");

            const firstAttemptResults = sessionState.results.filter(r => !r.isRequeue);
            const total = firstAttemptResults.length;
            const correctCount = firstAttemptResults.filter(r => r.isCorrect).length;
            const rate = total > 0 ? Math.round((correctCount / total) * 100) : 0;
            const missedResults = firstAttemptResults.filter(r => !r.isCorrect);

            document.getElementById("result-mode-subtitle").textContent =
                sessionState.mode === "card" ? "「カードで覚える」モードの学習結果" : (appMode === "vocab" ? "「書いて覚える」モード（完全一致判定）の学習結果" : "「書いて覚える」モード（完全一致・( )省略可・別解OK）の学習結果");

            document.getElementById("res-total").textContent = total;
            document.getElementById("res-correct").textContent = correctCount;
            document.getElementById("res-rate").textContent = rate;
            document.getElementById("res-missed-count").textContent = missedResults.length;

            const retryBtn = document.getElementById("btn-retry-missed");
            const missedSection = document.getElementById("result-missed-section");
            const missedList = document.getElementById("result-missed-list");

            if (missedResults.length === 0) {
                retryBtn.classList.add("hidden");
                missedSection.classList.add("hidden");
            } else {
                retryBtn.classList.remove("hidden");
                missedSection.classList.remove("hidden");

                missedList.innerHTML = missedResults.map(res => {
                    const userInputHtml = res.userInput
                        ? `<div class="text-xs text-rose-600 mt-1 font-mono">あなたの入力: <span class="bg-rose-50 px-1.5 py-0.5 rounded border border-rose-200">${escapeHtml(res.userInput)}</span></div>`
                        : "";
                    return `
                        <div class="p-4 sm:px-5 flex items-start justify-between gap-3">
                            <div>
                                <div class="flex items-center gap-2">
                                    <span class="text-xs font-extrabold ${res.item.kind === "sent" ? "text-emerald-700 bg-emerald-50" : "text-systan-600 bg-systan-50"} px-2 py-0.5 rounded">${res.item.kind === "sent" ? "例文 " : ""}No. ${res.item.id}</span>
                                    <span class="text-sm font-bold text-slate-800">${escapeHtml(res.item.jp)}</span>
                                </div>
                                <div class="text-sm sm:text-base font-extrabold text-slate-900 mt-1 whitespace-pre-line">
                                    ${highlightPhraseHtml(res.item.en, res.item.highlightWord, false)}
                                </div>
                                ${userInputHtml}
                            </div>
                            <button onclick="speakText('${escapeAttr(res.item.speak || res.item.en)}')" class="p-2 rounded-lg text-slate-400 hover:text-systan-600 hover:bg-systan-50 transition shrink-0" title="音声を聞く">
                                <i class="fa-solid fa-volume-high"></i>
                            </button>
                        </div>
                    `;
                }).join("");
            }
        }

        function retryMissedQuestions() {
            const missedItems = sessionState.results
                .filter(r => !r.isCorrect)
                .map(r => r.item);
            if (missedItems.length > 0) {
                startStudy(sessionState.mode, missedItems);
            }
        }

        /**
         * 10. ユーティリティ（ハイライト、音声読み上げ、キーボード操作、モーダル）
         */
        function highlightPhraseHtml(enText, highlightWord, largeStyle = false) {
            if (!highlightWord) return escapeHtml(enText);
            const escapedWord = highlightWord.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
            const regex = new RegExp(`(${escapedWord})`, "i");
            const parts = enText.split(regex);
            return parts.map(part => {
                if (part.toLowerCase() === highlightWord.toLowerCase()) {
                    return largeStyle
                        ? `<span class="text-systan-600 underline decoration-systan-300 decoration-4 underline-offset-4">${escapeHtml(part)}</span>`
                        : `<span class="text-systan-600 font-extrabold">${escapeHtml(part)}</span>`;
                }
                return escapeHtml(part);
            }).join("");
        }

        function escapeHtml(str) {
            return String(str)
                .replace(/&/g, "&amp;")
                .replace(/</g, "&lt;")
                .replace(/>/g, "&gt;")
                .replace(/"/g, "&quot;")
                .replace(/'/g, "&#039;");
        }

        function escapeAttr(str) {
            return String(str).replace(/'/g, "\\'").replace(/"/g, '&quot;');
        }

        // Web Speech API による英語音声読み上げ
        function speakCurrentPhrase() {
            const item = sessionState.queue[sessionState.currentIndex];
            if (item) speakText(item.speak || item.en);
        }

        function speakText(text) {
            if (!("speechSynthesis" in window)) return;
            window.speechSynthesis.cancel();
            const utter = new SpeechSynthesisUtterance(text);
            utter.lang = "en-US";
            utter.rate = 0.95;
            window.speechSynthesis.speak(utter);
        }

        // Enterキーによる快適操作（「書いて覚える」モード）
        function setupKeyboardShortcuts() {
            document.addEventListener("keydown", (e) => {
                if (e.key === "Enter") {
                    const writeView = document.getElementById("view-write");
                    if (!writeView.classList.contains("hidden") && sessionState.active) {
                        e.preventDefault();
                        if (!sessionState.writeChecked) {
                            checkWriteAnswer();
                        } else {
                            nextWriteQuestion();
                        }
                    }
                }
            });
        }

        // 学習記録リセットモーダル
        function openResetModal() {
            showModal(
                "学習記録のリセット",
                "すべての単語の「習得済み」「要復習」の記録を消去し、初期状態（未学習）に戻します。よろしいですか？",
                () => {
                    progressMap = {};
                    saveProgress();
                    updateHomeUI();
                }
            );
        }

        // カスタムモーダル制御
        let currentModalCallback = null;

        function showModal(title, message, onConfirm) {
            document.getElementById("modal-title").textContent = title;
            document.getElementById("modal-message").textContent = message;
            document.getElementById("modal-cancel-btn").classList.remove("hidden");
            currentModalCallback = onConfirm;

            const confirmBtn = document.getElementById("modal-confirm-btn");
            confirmBtn.onclick = () => {
                closeModal();
                if (currentModalCallback) currentModalCallback();
            };

            document.getElementById("custom-modal").classList.remove("hidden");
        }

        function showMessageModal(title, message) {
            document.getElementById("modal-title").textContent = title;
            document.getElementById("modal-message").textContent = message;
            document.getElementById("modal-cancel-btn").classList.add("hidden");

            const confirmBtn = document.getElementById("modal-confirm-btn");
            confirmBtn.onclick = () => closeModal();

            document.getElementById("custom-modal").classList.remove("hidden");
        }

        function closeModal() {
            document.getElementById("custom-modal").classList.add("hidden");
        }

        // HTMLのイベントハンドラから呼び出せるようwindowに公開
        Object.assign(window, {
            navigateHome,
            navigateMenu,
            selectMode,
            confirmQuitStudy,
            openResetModal,
            shiftRange,
            stepStartRange,
            onGranularRangeChange,
            stepEndRange,
            applyRangePreset,
            setOrderMode,
            startStudy,
            setListFilter,
            renderWordList,
            handleCardStepA,
            speakCurrentPhrase,
            speakText,
            finalizeCardAnswer,
            checkWriteAnswer,
            nextWriteQuestion,
            retryMissedQuestions,
            saveBackupSlot,
            restoreBackupSlot,
            exportBackupTextToBox,
            copyBackupText,
            importBackupTextFromBox,
            closeModal
        });
        })();
    </script>
</body>
</html>
