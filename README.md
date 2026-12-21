[index１.html](https://github.com/user-attachments/files/36669190/index.html)
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="referrer" content="strict-origin-when-cross-origin">
  <title>Focus Tune — 音楽連携ポモドーロタイマー</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'Hiragino Sans', 'Hiragino Kaku Gothic ProN', 'Yu Gothic UI', 'sans-serif'],
          },
          colors: {
            surface: {
              light: '#ffffff',
              dark: '#17191e',
            },
            canvas: {
              light: '#f7f8fa',
              dark: '#0f1115',
            }
          }
        }
      }
    };
  </script>
  <style>
    * {
      -webkit-tap-highlight-color: transparent;
    }
    html {
      scroll-behavior: smooth;
    }
    body {
      font-feature-settings: "cv02", "cv03", "cv04", "cv11";
      transition: background-color 0.25s ease, color 0.25s ease;
    }
    .tabular-nums {
      font-variant-numeric: tabular-nums;
    }
    .ring-progress {
      transition: stroke-dashoffset 0.35s linear, stroke 0.3s ease;
      transform: rotate(-90deg);
      transform-origin: 50% 50%;
    }
    input[type="range"] {
      accent-color: #18181b;
    }
    .dark input[type="range"] {
      accent-color: #f4f4f5;
    }
    .toast-enter {
      animation: toastIn 0.22s ease forwards;
    }
    .toast-exit {
      animation: toastOut 0.22s ease forwards;
    }
    @keyframes toastIn {
      from { opacity: 0; transform: translate(-50%, 10px); }
      to { opacity: 1; transform: translate(-50%, 0); }
    }
    @keyframes toastOut {
      from { opacity: 1; transform: translate(-50%, 0); }
      to { opacity: 0; transform: translate(-50%, 10px); }
    }
    .youtube-frame-wrap iframe {
      width: 100%;
      height: 100%;
      border: 0;
      border-radius: 0.75rem;
    }
    details > summary::-webkit-details-marker {
      display: none;
    }
    .pixel-art {
      shape-rendering: crispEdges;
    }
    @keyframes popIn {
      0% { opacity: 0; transform: scale(0.92); }
      100% { opacity: 1; transform: scale(1); }
    }
    .bonus-card-enter {
      animation: popIn 0.3s ease forwards;
    }
  </style>
</head>
<body class="bg-canvas-light dark:bg-canvas-dark text-zinc-900 dark:text-zinc-100 min-h-screen antialiased">

  <div class="max-w-4xl mx-auto px-4 sm:px-6 py-5 sm:py-8 flex flex-col min-h-screen">
    <!-- Header -->
    <header class="flex items-center justify-between gap-3 mb-6 sm:mb-8">
      <div class="flex items-center gap-2.5 min-w-0">
        <div class="w-9 h-9 rounded-xl bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 flex items-center justify-center shrink-0">
          <i data-lucide="headphones" class="w-4 h-4"></i>
        </div>
        <div class="min-w-0">
          <h1 class="text-base sm:text-lg font-semibold tracking-tight leading-none truncate">Focus Tune</h1>
          <p class="text-xs text-zinc-500 dark:text-zinc-400 mt-1 truncate">音楽と合わせるポモドーロ</p>
        </div>
      </div>

      <div class="flex items-center gap-2 shrink-0">
        <div id="headerStats" class="hidden sm:flex items-center gap-1.5 px-3 py-1.5 rounded-full bg-white dark:bg-surface-dark border border-zinc-200 dark:border-zinc-800 text-xs text-zinc-600 dark:text-zinc-300">
          <i data-lucide="flame" class="w-3.5 h-3.5 text-zinc-900 dark:text-zinc-100"></i>
          <span>今日 <strong id="todayCountHeader" class="tabular-nums text-zinc-900 dark:text-zinc-100">0</strong> セット</span>
        </div>

        <button id="openCollectionBtn" type="button" aria-label="図鑑を開く" class="h-9 px-3 rounded-xl bg-white dark:bg-surface-dark border border-zinc-200 dark:border-zinc-800 flex items-center gap-1.5 text-xs font-medium text-zinc-700 dark:text-zinc-200 hover:bg-zinc-100 dark:hover:bg-zinc-800 transition-colors">
          <i data-lucide="book-open" class="w-4 h-4"></i>
          <span id="collectionHeaderBadge" class="tabular-nums">0/12</span>
        </button>

        <button id="themeToggleBtn" type="button" aria-label="テーマ切り替え" class="w-9 h-9 rounded-xl bg-white dark:bg-surface-dark border border-zinc-200 dark:border-zinc-800 flex items-center justify-center text-zinc-700 dark:text-zinc-200 hover:bg-zinc-100 dark:hover:bg-zinc-800 transition-colors">
          <i data-lucide="moon" id="themeIcon" class="w-4 h-4"></i>
        </button>

        <button id="openSettingsBtn" type="button" aria-label="設定を開く" class="w-9 h-9 rounded-xl bg-white dark:bg-surface-dark border border-zinc-200 dark:border-zinc-800 flex items-center justify-center text-zinc-700 dark:text-zinc-200 hover:bg-zinc-100 dark:hover:bg-zinc-800 transition-colors">
          <i data-lucide="sliders-horizontal" class="w-4 h-4"></i>
        </button>
      </div>
    </header>

    <!-- Main Grid -->
    <main class="grid grid-cols-1 lg:grid-cols-12 gap-5 sm:gap-6 flex-1 items-start">
      <!-- Timer Card -->
      <section class="lg:col-span-7 bg-white dark:bg-surface-dark border border-zinc-200/80 dark:border-zinc-800 rounded-2xl p-6 sm:p-8 shadow-sm transition-colors">
        <!-- Mode Switcher -->
        <div class="inline-flex w-full p-1 rounded-xl bg-zinc-100 dark:bg-zinc-900/80 mb-7" role="tablist" aria-label="タイマーモード">
          <button type="button" role="tab" data-mode="focus" aria-selected="true" class="mode-tab flex-1 py-2 px-3 rounded-lg text-sm font-medium transition-all">
            集中
          </button>
          <button type="button" role="tab" data-mode="shortBreak" aria-selected="false" class="mode-tab flex-1 py-2 px-3 rounded-lg text-sm font-medium transition-all">
            小休憩
          </button>
          <button type="button" role="tab" data-mode="longBreak" aria-selected="false" class="mode-tab flex-1 py-2 px-3 rounded-lg text-sm font-medium transition-all">
            長休憩
          </button>
        </div>

        <!-- Timer Ring -->
        <div class="flex flex-col items-center justify-center">
          <div class="relative w-56 h-56 sm:w-64 sm:h-64 flex items-center justify-center">
            <svg class="w-full h-full" viewBox="0 0 240 240" aria-hidden="true">
              <circle cx="120" cy="120" r="106" fill="none" stroke="currentColor" stroke-width="6" class="text-zinc-100 dark:text-zinc-800"></circle>
              <circle id="progressRing" cx="120" cy="120" r="106" fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round" class="ring-progress text-zinc-900 dark:text-zinc-100" stroke-dasharray="666.02" stroke-dashoffset="0"></circle>
            </svg>
            <div class="absolute inset-0 flex flex-col items-center justify-center text-center px-4">
              <span id="modeLabel" class="text-xs font-medium tracking-wider uppercase text-zinc-500 dark:text-zinc-400 mb-2">集中タイム</span>
              <div id="timeDisplay" class="text-5xl sm:text-6xl font-light tracking-tight tabular-nums text-zinc-900 dark:text-zinc-50 leading-none">25:00</div>
              <span id="statusHint" class="text-xs text-zinc-400 dark:text-zinc-500 mt-3">Spaceキーで開始・停止</span>
            </div>
          </div>

          <!-- Controls -->
          <div class="flex items-center justify-center gap-3 mt-7">
            <button id="resetBtn" type="button" aria-label="リセット" class="w-11 h-11 rounded-full border border-zinc-200 dark:border-zinc-700 text-zinc-600 dark:text-zinc-300 hover:bg-zinc-100 dark:hover:bg-zinc-800 flex items-center justify-center transition-colors">
              <i data-lucide="rotate-ccw" class="w-4 h-4"></i>
            </button>

            <button id="startPauseBtn" type="button" class="h-12 px-8 rounded-full bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 font-medium text-sm flex items-center gap-2 hover:bg-zinc-800 dark:hover:bg-white active:scale-[0.98] transition-all shadow-sm">
              <i data-lucide="play" id="startPauseIcon" class="w-4 h-4 fill-current"></i>
              <span id="startPauseText">スタート</span>
            </button>

            <button id="skipBtn" type="button" aria-label="次のモードへスキップ" class="w-11 h-11 rounded-full border border-zinc-200 dark:border-zinc-700 text-zinc-600 dark:text-zinc-300 hover:bg-zinc-100 dark:hover:bg-zinc-800 flex items-center justify-center transition-colors">
              <i data-lucide="skip-forward" class="w-4 h-4"></i>
            </button>
          </div>

          <!-- Cycle Progress Dots -->
          <div class="mt-6 flex items-center gap-3 text-xs text-zinc-500 dark:text-zinc-400">
            <div id="cycleDots" class="flex items-center gap-1.5" aria-label="サイクル進捗"></div>
            <span id="cycleText" class="tabular-nums">0 / 4 セット</span>
          </div>

          <!-- Daily Goal Bonus Bar -->
          <div class="w-full mt-5 p-3.5 rounded-xl bg-zinc-50 dark:bg-zinc-900/60 border border-zinc-200/70 dark:border-zinc-800">
            <div class="flex items-center justify-between gap-2 text-xs mb-2">
              <span class="font-medium text-zinc-700 dark:text-zinc-300 flex items-center gap-1.5">
                <i data-lucide="gift" class="w-3.5 h-3.5"></i>
                1日の目標ボーナス
              </span>
              <span id="dailyGoalLabel" class="tabular-nums text-zinc-500 dark:text-zinc-400">0 / 4 セット</span>
            </div>
            <div class="w-full h-1.5 rounded-full bg-zinc-200 dark:bg-zinc-700 overflow-hidden">
              <div id="dailyGoalBar" class="h-full rounded-full bg-zinc-900 dark:bg-zinc-100 transition-all duration-300" style="width: 0%;"></div>
            </div>
            <div class="flex items-center justify-between mt-2">
              <span id="dailyBonusStatus" class="text-[11px] text-zinc-500 dark:text-zinc-400">達成するとドット絵の動物を1匹GET</span>
              <button id="viewTodayBonusBtn" type="button" class="hidden text-[11px] font-medium text-zinc-700 dark:text-zinc-200 underline underline-offset-2 hover:opacity-80">
                図鑑を見る
              </button>
            </div>
          </div>

          <!-- Task input -->
          <div class="w-full mt-7 pt-5 border-t border-zinc-100 dark:border-zinc-800">
            <label for="currentTaskInput" class="sr-only">いま取り組むタスク</label>
            <div class="flex items-center gap-2 px-3.5 py-2.5 rounded-xl bg-zinc-50 dark:bg-zinc-900/60 border border-zinc-200/70 dark:border-zinc-800 focus-within:border-zinc-400 dark:focus-within:border-zinc-600 transition-colors">
              <i data-lucide="check-circle-2" class="w-4 h-4 text-zinc-400 shrink-0"></i>
              <input id="currentTaskInput" type="text" placeholder="いま取り組むことをメモ..." class="w-full bg-transparent text-sm text-zinc-800 dark:text-zinc-100 placeholder:text-zinc-400 dark:placeholder:text-zinc-500 focus:outline-none">
            </div>
          </div>
        </div>
      </section>

      <!-- Music Card -->
      <section class="lg:col-span-5 bg-white dark:bg-surface-dark border border-zinc-200/80 dark:border-zinc-800 rounded-2xl p-5 sm:p-6 shadow-sm transition-colors flex flex-col gap-4">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-2">
            <i data-lucide="music" class="w-4 h-4 text-zinc-700 dark:text-zinc-200"></i>
            <h2 class="text-sm font-semibold text-zinc-900 dark:text-zinc-100">作業用BGM</h2>
          </div>
          <span id="playerStatusBadge" class="inline-flex items-center gap-1.5 text-[11px] font-medium px-2.5 py-1 rounded-full bg-zinc-100 dark:bg-zinc-800 text-zinc-600 dark:text-zinc-300">
            <span id="playerStatusDot" class="w-1.5 h-1.5 rounded-full bg-zinc-400"></span>
            <span id="playerStatusText">未読み込み</span>
          </span>
        </div>

        <!-- Source Switcher -->
        <div class="inline-flex w-full p-1 rounded-xl bg-zinc-100 dark:bg-zinc-900/80" role="tablist" aria-label="音源タイプ">
          <button type="button" role="tab" data-source="youtube" aria-selected="true" class="source-tab flex-1 py-1.5 px-2 rounded-lg text-xs font-medium transition-all bg-white dark:bg-zinc-800 text-zinc-900 dark:text-zinc-50 shadow-xs">
            YouTube
          </button>
          <button type="button" role="tab" data-source="spotify" aria-selected="false" class="source-tab flex-1 py-1.5 px-2 rounded-lg text-xs font-medium transition-all text-zinc-500 dark:text-zinc-400 hover:text-zinc-800 dark:hover:text-zinc-200">
            Spotify
          </button>
          <button type="button" role="tab" data-source="local" aria-selected="false" class="source-tab flex-1 py-1.5 px-2 rounded-lg text-xs font-medium transition-all text-zinc-500 dark:text-zinc-400 hover:text-zinc-800 dark:hover:text-zinc-200">
            ローカル
          </button>
        </div>

        <!-- YouTube Panel -->
        <div id="youtubePanel" class="flex flex-col gap-3">
          <form id="youtubeForm" class="flex gap-2">
            <label for="youtubeUrlInput" class="sr-only">YouTube または YouTube Music のURL</label>
            <input id="youtubeUrlInput" type="text" placeholder="YouTube / YT Music のURLを貼付" class="flex-1 min-w-0 px-3 py-2 rounded-xl text-sm bg-zinc-50 dark:bg-zinc-900/70 border border-zinc-200 dark:border-zinc-700 text-zinc-900 dark:text-zinc-100 placeholder:text-zinc-400 focus:outline-none focus:border-zinc-500 dark:focus:border-zinc-400">
            <button type="submit" class="px-3.5 py-2 rounded-xl bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 text-xs font-medium hover:bg-zinc-800 dark:hover:bg-white transition-colors shrink-0">
              読込
            </button>
          </form>

          <!-- Embedded Player Container -->
          <div class="relative w-full aspect-video rounded-xl bg-zinc-100 dark:bg-zinc-900 border border-zinc-200/70 dark:border-zinc-800 overflow-hidden youtube-frame-wrap">
            <div id="ytPlayerPlaceholder" class="absolute inset-0 flex flex-col items-center justify-center text-center p-4">
              <i data-lucide="play-circle" class="w-8 h-8 text-zinc-400 dark:text-zinc-500 mb-2"></i>
              <p class="text-xs text-zinc-600 dark:text-zinc-300 font-medium">好きな曲・作業用BGMのURLを読み込めます</p>
              <p class="text-[11px] text-zinc-400 dark:text-zinc-500 mt-1">公式楽曲は権利元の設定で再生制限される場合があります</p>
            </div>
            <div id="ytPlayerHost" class="w-full h-full"></div>
          </div>
        </div>

        <!-- Local Audio Panel -->
        <div id="localAudioPanel" class="hidden flex-col gap-3">
          <label for="localAudioInput" class="flex flex-col items-center justify-center w-full h-36 rounded-xl border-2 border-dashed border-zinc-200 dark:border-zinc-700 bg-zinc-50 dark:bg-zinc-900/50 hover:border-zinc-400 dark:hover:border-zinc-500 cursor-pointer transition-colors p-4 text-center">
            <i data-lucide="upload" class="w-6 h-6 text-zinc-400 dark:text-zinc-500 mb-2"></i>
            <span id="localAudioName" class="text-xs font-medium text-zinc-700 dark:text-zinc-200 truncate max-w-full">MP3 / WAV / M4A ファイルを選択</span>
            <span class="text-[11px] text-zinc-400 dark:text-zinc-500 mt-1">外部の制限なしで自動再生・停止を試せます</span>
            <input id="localAudioInput" type="file" accept="audio/*" class="sr-only">
          </label>
          <audio id="localAudioEl" class="w-full hidden" controls preload="metadata"></audio>
          <label class="flex items-center justify-between text-xs text-zinc-600 dark:text-zinc-300 cursor-pointer px-1">
            <span>曲をリピート再生する</span>
            <input id="localLoopToggle" type="checkbox" class="sr-only peer" checked>
            <span class="w-8 h-4.5 rounded-full bg-zinc-200 dark:bg-zinc-700 peer-checked:bg-zinc-900 dark:peer-checked:bg-zinc-100 relative transition-colors shrink-0 after:content-[''] after:absolute after:top-0.5 after:left-0.5 after:w-3.5 after:h-3.5 after:rounded-full after:bg-white dark:after:bg-zinc-900 after:transition-transform peer-checked:after:translate-x-3.5" style="height:1.125rem;"></span>
          </label>
        </div>

        <!-- Spotify Panel (Personal Tier / OAuth PKCE + Web Playback SDK) -->
        <div id="spotifyPanel" class="hidden flex-col gap-3">
          <!-- Brand Header -->
          <div class="flex items-center justify-between gap-2 px-3 py-2 rounded-xl bg-zinc-50 dark:bg-zinc-900/60 border border-zinc-200/70 dark:border-zinc-800">
            <div class="flex items-center gap-2 min-w-0">
              <svg viewBox="0 0 24 24" class="w-4 h-4 shrink-0" aria-label="Spotify">
                <circle cx="12" cy="12" r="11" fill="#1DB954"></circle>
                <path d="M17.2 16.4c-.2.3-.6.4-.9.2-2.5-1.5-5.6-1.9-9.3-1-.4.1-.7-.1-.8-.5-.1-.4.1-.7.5-.8 4-.9 7.5-.5 10.3 1.2.3.2.4.6.2.9zm1.3-2.9c-.3.4-.8.5-1.2.3-2.8-1.7-7.1-2.2-10.5-1.2-.4.1-.9-.1-1-.6-.1-.4.1-.9.6-1 3.8-1.1 8.5-.6 11.8 1.4.4.2.5.7.3 1.1zm.1-3c-3.4-2-9-2.2-12.2-1.2-.5.2-1.1-.1-1.2-.6-.2-.5.1-1.1.6-1.2 3.7-1.1 9.9-.9 13.8 1.4.5.3.6.9.4 1.3-.3.4-.9.6-1.4.3z" fill="#ffffff"></path>
              </svg>
              <span class="text-xs font-semibold text-zinc-800 dark:text-zinc-100 truncate">Spotify</span>
              <span class="text-[10px] px-1.5 py-0.5 rounded bg-zinc-200 dark:bg-zinc-700 text-zinc-600 dark:text-zinc-300 shrink-0">Personal</span>
            </div>
            <button id="spotifyRefreshBtn" type="button" disabled class="text-[11px] font-medium text-zinc-500 dark:text-zinc-400 hover:text-zinc-900 dark:hover:text-zinc-100 disabled:opacity-40 disabled:cursor-not-allowed transition-colors shrink-0">
              状態更新
            </button>
          </div>

          <!-- Disconnected Setup View -->
          <div id="spotifySetupView" class="space-y-2.5">
            <div>
              <label for="spotifyClientIdInput" class="block text-[11px] font-medium text-zinc-600 dark:text-zinc-300 mb-1">Client ID（Client Secret不要）</label>
              <input id="spotifyClientIdInput" type="text" placeholder="Developer DashboardのClient ID" autocomplete="off" class="w-full px-3 py-2 rounded-xl text-xs font-mono bg-zinc-50 dark:bg-zinc-900/70 border border-zinc-200 dark:border-zinc-700 text-zinc-900 dark:text-zinc-100 placeholder:text-zinc-400 focus:outline-none focus:border-zinc-500">
            </div>

            <div class="p-2.5 rounded-xl bg-zinc-50 dark:bg-zinc-900/60 border border-zinc-200/70 dark:border-zinc-800">
              <div class="flex items-center justify-between gap-2 mb-1">
                <span class="text-[10px] font-medium text-zinc-500 dark:text-zinc-400">登録する Redirect URI（完全一致）</span>
                <button id="copyRedirectUriBtn" type="button" class="text-[10px] font-medium text-zinc-700 dark:text-zinc-200 underline underline-offset-2 hover:opacity-80">コピー</button>
              </div>
              <code id="spotifyRedirectUriDisplay" class="block text-[11px] font-mono text-zinc-800 dark:text-zinc-200 break-all"></code>
            </div>

            <button id="spotifyConnectBtn" type="button" class="w-full py-2.5 px-4 rounded-xl bg-[#1DB954] hover:bg-[#1aa34a] text-white text-xs font-semibold flex items-center justify-center gap-2 transition-colors">
              <i data-lucide="log-in" class="w-3.5 h-3.5"></i>
              Spotify にログインして接続
            </button>
          </div>

          <!-- Connected Player View -->
          <div id="spotifyConnectedView" class="hidden space-y-2.5">
            <div class="p-3 rounded-xl bg-zinc-50 dark:bg-zinc-900/60 border border-zinc-200/70 dark:border-zinc-800 flex items-center gap-3">
              <img id="spotifyTrackArt" src="" alt="" class="hidden w-12 h-12 rounded-lg object-cover shrink-0 border border-zinc-200 dark:border-zinc-700">
              <div id="spotifyTrackArtPlaceholder" class="w-12 h-12 rounded-lg bg-zinc-200 dark:bg-zinc-800 flex items-center justify-center shrink-0">
                <i data-lucide="disc-3" class="w-5 h-5 text-zinc-400"></i>
              </div>
              <div class="min-w-0 flex-1">
                <a id="spotifyTrackName" href="https://open.spotify.com/" target="_blank" rel="noopener noreferrer" class="block text-xs font-semibold text-zinc-900 dark:text-zinc-100 truncate hover:underline">再生中の曲を取得中...</a>
                <p id="spotifyTrackArtist" class="text-[11px] text-zinc-500 dark:text-zinc-400 truncate mt-0.5">Spotifyアプリで曲を選んで再生してください</p>
                <p id="spotifyDeviceText" class="text-[10px] text-zinc-400 dark:text-zinc-500 truncate mt-0.5"></p>
              </div>
            </div>

            <div class="flex items-center justify-between gap-2 text-[11px]">
              <a href="https://open.spotify.com/" target="_blank" rel="noopener noreferrer" class="text-zinc-500 dark:text-zinc-400 hover:text-zinc-800 dark:hover:text-zinc-200 underline underline-offset-2">
                Spotifyを開く
              </a>
              <button id="spotifyDisconnectBtn" type="button" class="text-zinc-500 dark:text-zinc-400 hover:text-red-600 dark:hover:text-red-400 transition-colors">
                接続を解除
              </button>
            </div>
          </div>

          <!-- Spotify Quota / Auth Notice -->
          <div id="spotifyNotice" class="hidden text-[11px] leading-relaxed px-3 py-2 rounded-lg bg-amber-50 dark:bg-amber-950/40 text-amber-800 dark:text-amber-200 border border-amber-200/70 dark:border-amber-900/60"></div>
        </div>

        <!-- Quick Error / Notice Banner -->
        <div id="musicNotice" class="hidden text-xs px-3 py-2 rounded-lg bg-amber-50 dark:bg-amber-950/40 text-amber-800 dark:text-amber-200 border border-amber-200/70 dark:border-amber-900/60"></div>

        <!-- Player Controls -->
        <div class="flex items-center gap-2">
          <button id="musicPlayPauseBtn" type="button" disabled class="h-9 px-3.5 rounded-xl border border-zinc-200 dark:border-zinc-700 text-xs font-medium text-zinc-700 dark:text-zinc-200 hover:bg-zinc-100 dark:hover:bg-zinc-800 disabled:opacity-40 disabled:cursor-not-allowed flex items-center gap-1.5 transition-colors shrink-0">
            <i data-lucide="play" id="musicPlayIcon" class="w-3.5 h-3.5"></i>
            <span id="musicPlayText">再生</span>
          </button>

          <div class="flex items-center gap-2 flex-1 min-w-0 px-2">
            <i data-lucide="volume-2" class="w-4 h-4 text-zinc-400 shrink-0"></i>
            <input id="musicVolumeSlider" type="range" min="0" max="100" value="70" aria-label="音楽の音量" class="w-full h-1.5 cursor-pointer">
            <span id="musicVolumeValue" class="text-[11px] tabular-nums text-zinc-500 dark:text-zinc-400 w-8 text-right shrink-0">70%</span>
          </div>
        </div>

        <!-- Auto Sync Options -->
        <div class="pt-3 border-t border-zinc-100 dark:border-zinc-800 space-y-2.5">
          <label class="flex items-center justify-between gap-3 cursor-pointer">
            <span class="text-xs text-zinc-700 dark:text-zinc-300">集中タイマー開始時に自動再生</span>
            <input id="autoPlayToggle" type="checkbox" class="sr-only peer" checked>
            <span class="w-9 h-5 rounded-full bg-zinc-200 dark:bg-zinc-700 peer-checked:bg-zinc-900 dark:peer-checked:bg-zinc-100 relative transition-colors shrink-0 after:content-[''] after:absolute after:top-0.5 after:left-0.5 after:w-4 after:h-4 after:rounded-full after:bg-white dark:after:bg-zinc-900 after:transition-transform peer-checked:after:translate-x-4"></span>
          </label>

          <label class="flex items-center justify-between gap-3 cursor-pointer">
            <span class="text-xs text-zinc-700 dark:text-zinc-300">終了時にフェードアウトして停止</span>
            <input id="fadeOutToggle" type="checkbox" class="sr-only peer" checked>
            <span class="w-9 h-5 rounded-full bg-zinc-200 dark:bg-zinc-700 peer-checked:bg-zinc-900 dark:peer-checked:bg-zinc-100 relative transition-colors shrink-0 after:content-[''] after:absolute after:top-0.5 after:left-0.5 after:w-4 after:h-4 after:rounded-full after:bg-white dark:after:bg-zinc-900 after:transition-transform peer-checked:after:translate-x-4"></span>
          </label>
        </div>

        <!-- Spotify Personal Tier Note -->
        <details class="pt-2 border-t border-zinc-100 dark:border-zinc-800 group">
          <summary class="flex items-center justify-between text-xs text-zinc-500 dark:text-zinc-400 cursor-pointer hover:text-zinc-700 dark:hover:text-zinc-200 transition-colors">
            <span class="flex items-center gap-1.5">
              <i data-lucide="info" class="w-3.5 h-3.5"></i>
              Spotify連携の注意（Personal枠）
            </span>
            <i data-lucide="chevron-down" class="w-3.5 h-3.5 transition-transform group-open:rotate-180"></i>
          </summary>
          <p class="mt-2 text-[11px] leading-relaxed text-zinc-500 dark:text-zinc-400">
            Personalアプリは非商用・個人利用向けで、アプリ所有者とUser Managementに追加した最大5人のみ利用できます。再生制御にはSpotify Premiumが必要です。商用利用や一般公開は <a href="https://developer.spotify.com/business/apply" target="_blank" rel="noopener noreferrer" class="underline">Business申請</a> をご確認ください。
          </p>
        </details>
      </section>
    </main>

    <!-- Mobile Stats Footer -->
    <footer class="mt-6 flex items-center justify-between text-xs text-zinc-400 dark:text-zinc-500">
      <span class="sm:hidden">今日 <strong id="todayCountMobile" class="tabular-nums text-zinc-700 dark:text-zinc-300">0</strong> セット完了</span>
      <span class="hidden sm:inline">設定と記録はこのブラウザに保存されます</span>
      <span id="alertQuickStatus" class="flex items-center gap-1">
        <i data-lucide="bell" class="w-3.5 h-3.5"></i>
        <span id="alertQuickText">ベル音オン</span>
      </span>
    </footer>
  </div>

  <!-- Settings Modal -->
  <div id="settingsModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/40 backdrop-blur-xs" role="dialog" aria-modal="true" aria-labelledby="settingsTitle">
    <div class="w-full max-w-md bg-white dark:bg-surface-dark border border-zinc-200 dark:border-zinc-800 rounded-2xl shadow-xl overflow-hidden">
      <div class="flex items-center justify-between px-5 py-4 border-b border-zinc-100 dark:border-zinc-800">
        <h2 id="settingsTitle" class="text-base font-semibold">タイマー・通知設定</h2>
        <button id="closeSettingsBtn" type="button" aria-label="設定を閉じる" class="w-8 h-8 rounded-lg text-zinc-500 hover:bg-zinc-100 dark:hover:bg-zinc-800 flex items-center justify-center transition-colors">
          <i data-lucide="x" class="w-4 h-4"></i>
        </button>
      </div>

      <div class="p-5 space-y-5 max-h-[75vh] overflow-y-auto">
        <!-- Durations -->
        <div>
          <h3 class="text-xs font-semibold uppercase tracking-wider text-zinc-400 dark:text-zinc-500 mb-3">時間設定（分）</h3>
          <div class="grid grid-cols-3 gap-3">
            <label class="block">
              <span class="text-xs text-zinc-600 dark:text-zinc-300">集中</span>
              <input id="focusMinutesInput" type="number" min="1" max="120" value="25" class="mt-1 w-full px-3 py-2 rounded-xl bg-zinc-50 dark:bg-zinc-900 border border-zinc-200 dark:border-zinc-700 text-sm tabular-nums focus:outline-none focus:border-zinc-500">
            </label>
            <label class="block">
              <span class="text-xs text-zinc-600 dark:text-zinc-300">小休憩</span>
              <input id="shortBreakMinutesInput" type="number" min="1" max="60" value="5" class="mt-1 w-full px-3 py-2 rounded-xl bg-zinc-50 dark:bg-zinc-900 border border-zinc-200 dark:border-zinc-700 text-sm tabular-nums focus:outline-none focus:border-zinc-500">
            </label>
            <label class="block">
              <span class="text-xs text-zinc-600 dark:text-zinc-300">長休憩</span>
              <input id="longBreakMinutesInput" type="number" min="1" max="60" value="15" class="mt-1 w-full px-3 py-2 rounded-xl bg-zinc-50 dark:bg-zinc-900 border border-zinc-200 dark:border-zinc-700 text-sm tabular-nums focus:outline-none focus:border-zinc-500">
            </label>
          </div>
          <label class="mt-3 flex items-center justify-between text-xs text-zinc-600 dark:text-zinc-300">
            <span>長休憩までのセット数</span>
            <input id="longBreakIntervalInput" type="number" min="2" max="10" value="4" class="w-16 px-2.5 py-1.5 rounded-lg bg-zinc-50 dark:bg-zinc-900 border border-zinc-200 dark:border-zinc-700 text-sm text-center tabular-nums focus:outline-none focus:border-zinc-500">
          </label>
          <label class="mt-2.5 flex items-center justify-between text-xs text-zinc-600 dark:text-zinc-300">
            <span>1日の目標セット数（動物ボーナス）</span>
            <input id="dailyGoalInput" type="number" min="1" max="20" value="4" class="w-16 px-2.5 py-1.5 rounded-lg bg-zinc-50 dark:bg-zinc-900 border border-zinc-200 dark:border-zinc-700 text-sm text-center tabular-nums focus:outline-none focus:border-zinc-500">
          </label>
        </div>

        <!-- Sound Alert -->
        <div class="pt-4 border-t border-zinc-100 dark:border-zinc-800 space-y-3">
          <h3 class="text-xs font-semibold uppercase tracking-wider text-zinc-400 dark:text-zinc-500">アラート音</h3>
          <div class="flex items-center gap-2">
            <select id="alertSoundSelect" class="flex-1 px-3 py-2 rounded-xl bg-zinc-50 dark:bg-zinc-900 border border-zinc-200 dark:border-zinc-700 text-sm focus:outline-none focus:border-zinc-500">
              <option value="bell">やわらかいベル</option>
              <option value="chime">ウォームチャイム</option>
              <option value="wood">ウッドクリック</option>
              <option value="mute">ミュート（音なし）</option>
            </select>
            <button id="testSoundBtn" type="button" class="px-3.5 py-2 rounded-xl border border-zinc-200 dark:border-zinc-700 text-xs font-medium hover:bg-zinc-100 dark:hover:bg-zinc-800 transition-colors shrink-0">
              テスト再生
            </button>
          </div>

          <div class="flex items-center gap-3">
            <span class="text-xs text-zinc-500 dark:text-zinc-400 shrink-0">音量</span>
            <input id="alertVolumeSlider" type="range" min="0" max="100" value="65" class="flex-1 h-1.5 cursor-pointer">
            <span id="alertVolumeValue" class="text-xs tabular-nums text-zinc-500 dark:text-zinc-400 w-9 text-right">65%</span>
          </div>
        </div>

        <!-- Automation & Notifications -->
        <div class="pt-4 border-t border-zinc-100 dark:border-zinc-800 space-y-3">
          <h3 class="text-xs font-semibold uppercase tracking-wider text-zinc-400 dark:text-zinc-500">自動切り替え・通知</h3>
          <label class="flex items-center justify-between gap-3 cursor-pointer">
            <span class="text-sm text-zinc-700 dark:text-zinc-300">休憩・次の集中を自動で開始</span>
            <input id="autoStartNextToggle" type="checkbox" class="sr-only peer">
            <span class="w-9 h-5 rounded-full bg-zinc-200 dark:bg-zinc-700 peer-checked:bg-zinc-900 dark:peer-checked:bg-zinc-100 relative transition-colors shrink-0 after:content-[''] after:absolute after:top-0.5 after:left-0.5 after:w-4 after:h-4 after:rounded-full after:bg-white dark:after:bg-zinc-900 after:transition-transform peer-checked:after:translate-x-4"></span>
          </label>
          <label class="flex items-center justify-between gap-3 cursor-pointer">
            <span class="text-sm text-zinc-700 dark:text-zinc-300">ブラウザ通知を使う</span>
            <input id="browserNotifyToggle" type="checkbox" class="sr-only peer">
            <span class="w-9 h-5 rounded-full bg-zinc-200 dark:bg-zinc-700 peer-checked:bg-zinc-900 dark:peer-checked:bg-zinc-100 relative transition-colors shrink-0 after:content-[''] after:absolute after:top-0.5 after:left-0.5 after:w-4 after:h-4 after:rounded-full after:bg-white dark:after:bg-zinc-900 after:transition-transform peer-checked:after:translate-x-4"></span>
          </label>
        </div>

        <!-- Reset stats -->
        <div class="pt-4 border-t border-zinc-100 dark:border-zinc-800 flex items-center justify-between gap-3">
          <span class="text-xs text-zinc-500 dark:text-zinc-400">今日のセット数記録をリセット</span>
          <button id="resetStatsBtn" type="button" class="text-xs font-medium text-zinc-600 dark:text-zinc-300 hover:text-red-600 dark:hover:text-red-400 transition-colors">
            リセット
          </button>
        </div>
      </div>

      <div class="px-5 py-3.5 bg-zinc-50 dark:bg-zinc-900/50 border-t border-zinc-100 dark:border-zinc-800 flex justify-end gap-2">
        <button id="saveSettingsBtn" type="button" class="px-4 py-2 rounded-xl bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 text-sm font-medium hover:bg-zinc-800 dark:hover:bg-white transition-colors">
          保存して閉じる
        </button>
      </div>
    </div>
  </div>

  <!-- Collection Modal (図鑑) -->
  <div id="collectionModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/40 backdrop-blur-xs" role="dialog" aria-modal="true" aria-labelledby="collectionTitle">
    <div class="w-full max-w-2xl bg-white dark:bg-surface-dark border border-zinc-200 dark:border-zinc-800 rounded-2xl shadow-xl overflow-hidden flex flex-col max-h-[85vh]">
      <div class="flex items-center justify-between px-5 py-4 border-b border-zinc-100 dark:border-zinc-800 shrink-0">
        <div>
          <h2 id="collectionTitle" class="text-base font-semibold flex items-center gap-2">
            <i data-lucide="book-open" class="w-4 h-4"></i>
            ドット絵どうぶつ図鑑
          </h2>
          <p id="collectionSummaryText" class="text-xs text-zinc-500 dark:text-zinc-400 mt-0.5 tabular-nums">コンプリート率 0%（0 / 12種）</p>
        </div>
        <button id="closeCollectionBtn" type="button" aria-label="図鑑を閉じる" class="w-8 h-8 rounded-lg text-zinc-500 hover:bg-zinc-100 dark:hover:bg-zinc-800 flex items-center justify-center transition-colors">
          <i data-lucide="x" class="w-4 h-4"></i>
        </button>
      </div>

      <div class="px-5 pt-3 pb-2 flex items-center gap-1.5 overflow-x-auto shrink-0 border-b border-zinc-100 dark:border-zinc-800/70">
        <button type="button" data-rarity-filter="ALL" class="rarity-filter-btn px-3 py-1 rounded-full text-xs font-medium bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 transition-colors">すべて</button>
        <button type="button" data-rarity-filter="N" class="rarity-filter-btn px-3 py-1 rounded-full text-xs font-medium bg-zinc-100 dark:bg-zinc-800 text-zinc-600 dark:text-zinc-300 hover:bg-zinc-200 dark:hover:bg-zinc-700 transition-colors">N (60%)</button>
        <button type="button" data-rarity-filter="R" class="rarity-filter-btn px-3 py-1 rounded-full text-xs font-medium bg-zinc-100 dark:bg-zinc-800 text-zinc-600 dark:text-zinc-300 hover:bg-zinc-200 dark:hover:bg-zinc-700 transition-colors">R (28%)</button>
        <button type="button" data-rarity-filter="SR" class="rarity-filter-btn px-3 py-1 rounded-full text-xs font-medium bg-zinc-100 dark:bg-zinc-800 text-zinc-600 dark:text-zinc-300 hover:bg-zinc-200 dark:hover:bg-zinc-700 transition-colors">SR (10%)</button>
        <button type="button" data-rarity-filter="SSR" class="rarity-filter-btn px-3 py-1 rounded-full text-xs font-medium bg-zinc-100 dark:bg-zinc-800 text-zinc-600 dark:text-zinc-300 hover:bg-zinc-200 dark:hover:bg-zinc-700 transition-colors">SSR (2%)</button>
      </div>

      <div id="collectionGrid" class="p-5 grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-3 overflow-y-auto flex-1"></div>

      <div class="px-5 py-3 bg-zinc-50 dark:bg-zinc-900/50 border-t border-zinc-100 dark:border-zinc-800 flex items-center justify-between text-[11px] text-zinc-500 dark:text-zinc-400 shrink-0">
        <span>1日の目標セット数達成で、1日1回ランダムに1匹獲得</span>
        <span id="totalCollectedCount" class="tabular-nums font-medium">累計 0匹</span>
      </div>
    </div>
  </div>

  <!-- Bonus Reveal Modal -->
  <div id="bonusModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/45 backdrop-blur-xs" role="dialog" aria-modal="true" aria-labelledby="bonusModalTitle">
    <div class="bonus-card-enter w-full max-w-sm bg-white dark:bg-surface-dark border border-zinc-200 dark:border-zinc-800 rounded-2xl shadow-xl p-6 text-center">
      <div class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-zinc-100 dark:bg-zinc-800 text-xs font-medium text-zinc-700 dark:text-zinc-200 mb-3">
        <i data-lucide="sparkles" class="w-3.5 h-3.5"></i>
        <span>1日の目標達成ボーナス</span>
      </div>
      <div id="bonusArtWrap" class="w-32 h-32 mx-auto my-3 rounded-2xl bg-zinc-50 dark:bg-zinc-900 border border-zinc-200/70 dark:border-zinc-800 flex items-center justify-center p-3"></div>
      <div class="flex items-center justify-center gap-2 mb-1">
        <span id="bonusRarityBadge" class="text-[11px] font-bold px-2 py-0.5 rounded-full"></span>
        <span id="bonusNewBadge" class="hidden text-[11px] font-semibold px-2 py-0.5 rounded-full bg-emerald-100 dark:bg-emerald-950/60 text-emerald-700 dark:text-emerald-300">NEW!</span>
      </div>
      <h2 id="bonusModalTitle" class="text-xl font-semibold text-zinc-900 dark:text-zinc-50"></h2>
      <p id="bonusSubText" class="text-xs text-zinc-500 dark:text-zinc-400 mt-1 mb-5"></p>
      <div class="flex gap-2">
        <button id="bonusOpenCollectionBtn" type="button" class="flex-1 py-2.5 rounded-xl border border-zinc-200 dark:border-zinc-700 text-sm font-medium text-zinc-700 dark:text-zinc-200 hover:bg-zinc-100 dark:hover:bg-zinc-800 transition-colors">
          図鑑を見る
        </button>
        <button id="bonusCloseBtn" type="button" class="flex-1 py-2.5 rounded-xl bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 text-sm font-medium hover:bg-zinc-800 dark:hover:bg-white transition-colors">
          とじる
        </button>
      </div>
    </div>
  </div>

  <!-- Toast Container -->
  <div id="toast" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 hidden px-4 py-2.5 rounded-full bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 text-xs font-medium shadow-lg whitespace-nowrap"></div>

  <script>
    (() => {
      const STORAGE_KEY = 'focus_tune_state_v1';
      const RING_CIRCUMFERENCE = 2 * Math.PI * 106; // 666.02

      const DEFAULT_STATE = {
        theme: null, // 'light' | 'dark' | null (OS)
        durations: {
          focus: 25,
          shortBreak: 5,
          longBreak: 15,
        },
        longBreakInterval: 4,
        alertSound: 'bell',
        alertVolume: 65,
        musicVolume: 70,
        autoPlayMusic: true,
        fadeOutMusic: true,
        autoStartNext: false,
        browserNotify: false,
        musicSource: 'youtube',
        spotifyClientId: '',
        youtubeUrl: '',
        currentTask: '',
        dailyGoal: 4,
        lastBonusDate: null,
        collection: {},
        todayKey: getTodayKey(),
        todayCompleted: 0,
        cycleCompleted: 0,
      };

      function getTodayKey() {
        const d = new Date();
        return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`;
      }

      function loadState() {
        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          if (!raw) return structuredClone(DEFAULT_STATE);
          const parsed = JSON.parse(raw);
          const merged = {
            ...DEFAULT_STATE,
            ...parsed,
            durations: { ...DEFAULT_STATE.durations, ...(parsed.durations || {}) },
            collection: { ...(parsed.collection || {}) },
          };
          if (merged.todayKey !== getTodayKey()) {
            merged.todayKey = getTodayKey();
            merged.todayCompleted = 0;
            merged.cycleCompleted = 0;
          }
          return merged;
        } catch {
          return structuredClone(DEFAULT_STATE);
        }
      }

      function saveState() {
        try {
          localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        } catch {
          // ignore storage errors in restricted environments
        }
      }

      const state = loadState();

      // Runtime timer state
      let currentMode = 'focus'; // 'focus' | 'shortBreak' | 'longBreak'
      let isRunning = false;
      let totalSeconds = state.durations.focus * 60;
      let remainingSeconds = totalSeconds;
      let targetEndMs = null;
      let timerInterval = null;
      let audioCtx = null;
      let toastTimeout = null;
      let resetConfirmArmed = false;

      // YouTube player runtime state
      let ytApiLoading = false;
      let ytApiReady = false;
      let ytPlayer = null;
      let pendingMedia = null; // { type: 'video' | 'playlist', id: string }
      let fadeInterval = null;
      let isPlayerPlaying = false;
      let hasLoadedMedia = false;
      let localObjectUrl = null;
      let hasLocalAudio = false;
      let isLocalPlaying = false;

      // DOM elements
      const progressRing = document.getElementById('progressRing');
      const timeDisplay = document.getElementById('timeDisplay');
      const modeLabel = document.getElementById('modeLabel');
      const statusHint = document.getElementById('statusHint');
      const startPauseBtn = document.getElementById('startPauseBtn');
      const startPauseText = document.getElementById('startPauseText');
      const startPauseIcon = document.getElementById('startPauseIcon');
      const resetBtn = document.getElementById('resetBtn');
      const skipBtn = document.getElementById('skipBtn');
      const modeTabs = document.querySelectorAll('.mode-tab');
      const cycleDots = document.getElementById('cycleDots');
      const cycleText = document.getElementById('cycleText');
      const todayCountHeader = document.getElementById('todayCountHeader');
      const todayCountMobile = document.getElementById('todayCountMobile');
      const currentTaskInput = document.getElementById('currentTaskInput');
      const themeToggleBtn = document.getElementById('themeToggleBtn');
      const openSettingsBtn = document.getElementById('openSettingsBtn');
      const closeSettingsBtn = document.getElementById('closeSettingsBtn');
      const saveSettingsBtn = document.getElementById('saveSettingsBtn');
      const settingsModal = document.getElementById('settingsModal');
      const focusMinutesInput = document.getElementById('focusMinutesInput');
      const shortBreakMinutesInput = document.getElementById('shortBreakMinutesInput');
      const longBreakMinutesInput = document.getElementById('longBreakMinutesInput');
      const longBreakIntervalInput = document.getElementById('longBreakIntervalInput');
      const alertSoundSelect = document.getElementById('alertSoundSelect');
      const testSoundBtn = document.getElementById('testSoundBtn');
      const alertVolumeSlider = document.getElementById('alertVolumeSlider');
      const alertVolumeValue = document.getElementById('alertVolumeValue');
      const autoStartNextToggle = document.getElementById('autoStartNextToggle');
      const browserNotifyToggle = document.getElementById('browserNotifyToggle');
      const resetStatsBtn = document.getElementById('resetStatsBtn');
      const alertQuickText = document.getElementById('alertQuickText');
      const dailyGoalInput = document.getElementById('dailyGoalInput');
      const dailyGoalLabel = document.getElementById('dailyGoalLabel');
      const dailyGoalBar = document.getElementById('dailyGoalBar');
      const dailyBonusStatus = document.getElementById('dailyBonusStatus');
      const viewTodayBonusBtn = document.getElementById('viewTodayBonusBtn');
      const openCollectionBtn = document.getElementById('openCollectionBtn');
      const collectionHeaderBadge = document.getElementById('collectionHeaderBadge');
      const collectionModal = document.getElementById('collectionModal');
      const closeCollectionBtn = document.getElementById('closeCollectionBtn');
      const collectionSummaryText = document.getElementById('collectionSummaryText');
      const collectionGrid = document.getElementById('collectionGrid');
      const totalCollectedCount = document.getElementById('totalCollectedCount');
      const rarityFilterBtns = document.querySelectorAll('.rarity-filter-btn');
      const bonusModal = document.getElementById('bonusModal');
      const bonusArtWrap = document.getElementById('bonusArtWrap');
      const bonusRarityBadge = document.getElementById('bonusRarityBadge');
      const bonusNewBadge = document.getElementById('bonusNewBadge');
      const bonusModalTitle = document.getElementById('bonusModalTitle');
      const bonusSubText = document.getElementById('bonusSubText');
      const bonusOpenCollectionBtn = document.getElementById('bonusOpenCollectionBtn');
      const bonusCloseBtn = document.getElementById('bonusCloseBtn');

      const PIXEL_ANIMALS = [{"id": "cat", "name": "チャトラネコ", "rarity": "N", "palette": {"o": "#f59e0b", "d": "#b45309", "c": "#fef3c7", "p": "#f472b6", "k": "#27272a"}, "grid": ["................", "..o..........o..", ".opo........opo.", ".ooo...dd...ooo.", ".oooooooooooooo.", ".ooodooooooodoo.", ".oooooooooooooo.", ".ooo..k..k..ooo.", ".oocccc..ccccoo.", ".ooccccppccccoo.", "..occcccccccco..", "...oooooooooo...", "..oooccccccood..", "..ooooccccoooo..", "...ooo....ooo...", "................"]}, {"id": "shiba", "name": "シバイヌ", "rarity": "N", "palette": {"b": "#d97706", "l": "#fde68a", "w": "#fffbeb", "k": "#1f2937", "p": "#fb7185"}, "grid": ["................", "..bb........bb..", ".bwwb......bwwb.", ".bwwbbbbbbbbwwb.", ".bbbbbbbbbbbbbb.", ".bbllbbbbbbllbb.", ".bbkbbbbbbbbkbb.", ".bwwbbbbbbbbwwb.", ".bwwwwwwwwwwwwb.", ".bwwwwkkwwwwwwb.", "..wwwwppwwwwww..", "...bwwwwwwwwb...", "..bbwwwwwwwwbb..", "..bbbwwwwwwbbb..", "...bb......bb...", "................"]}, {"id": "rabbit", "name": "シロウサギ", "rarity": "N", "palette": {"w": "#f8fafc", "g": "#cbd5e1", "p": "#f9a8d4", "k": "#334155"}, "grid": ["................", "...ww......ww...", "..wpw......wpw..", "..wpw......wpw..", "..wpw......wpw..", "..www..ww..www..", "..wwwwwwwwwwww..", ".gwwwwwwwwwwwwg.", ".gwwkwwwwwwkwwg.", ".gwpwwwppwwwpwg.", ".gwwwwwwwwwwwwg.", "..gwwwwwwwwwwg..", "...wwwwwwwwww...", "...gwwwwwwwwg...", "...gg......gg...", "................"]}, {"id": "chick", "name": "ヒヨコ", "rarity": "N", "palette": {"y": "#fde047", "d": "#eab308", "o": "#f97316", "k": "#1f2937", "w": "#fef9c3"}, "grid": ["................", "......yy........", ".....yyyyy......", "....yyyyyyy.....", "...yyywwwyyy....", "..yyywkwwkyyy...", "..yyyyyooyyyy...", "..yyyyyyyyyyy...", ".dyyyyyyyyyyyd..", ".dyyywwwwwyyyd..", "..dyywwwwwyyd...", "...dyyyyyyyd....", "....ddyyydd.....", ".....o...o......", "....oo...oo.....", "................"]}, {"id": "penguin", "name": "ペンギン", "rarity": "R", "palette": {"s": "#334155", "d": "#0f172a", "w": "#f8fafc", "o": "#f97316", "k": "#020617"}, "grid": ["................", ".....dddddd.....", "....dssssssd....", "...dssssssssd...", "...dsswsswssd...", "...dswksskwsd...", "...dsssoosssd...", "..ddsswwwwssdd..", ".dssswswwswsssd.", ".dssswswwswsssd.", ".dssswswwswsssd.", "..ddsswwwwssdd..", "...dssssssssd...", "....ooo..ooo....", "...ooo....ooo...", "................"]}, {"id": "frog", "name": "アマガエル", "rarity": "R", "palette": {"g": "#22c55e", "d": "#15803d", "l": "#bbf7d0", "p": "#f472b6", "k": "#14532d"}, "grid": ["................", "...gg......gg...", "..gkg......gkg..", "..gggggggggggg..", ".dggggggggggggd.", ".dggpggggggpggd.", ".dggggggggggggd.", ".dggddggggddggd.", "..gggddddddggg..", "...ggllllllgg...", "..ggllllllllgg..", "..ggllllllllgg..", "..dggllllllggd..", "...dgg....ggd...", "..ddd......ddd..", "................"]}, {"id": "owl", "name": "フクロウ", "rarity": "R", "palette": {"b": "#92400e", "d": "#78350f", "c": "#fef3c7", "w": "#ffffff", "y": "#facc15", "o": "#ea580c", "k": "#1c1917"}, "grid": ["................", "..dd........dd..", "..dbbbbbbbbbbd..", ".dbbbccbbccbbbd.", ".dbbcwkbbkwcbbd.", ".dbbbcyyyycbbbd.", ".dbbbccooccbbbd.", ".dbbbbbbbbbbbbd.", ".ddbbccccccbbdd.", ".ddbbcbcbcbcbdd.", ".ddbbccccccbbdd.", "..dbbcbcbcbcdd..", "..ddbbccccbbdd..", "...ddoobboodd...", "....oo....oo....", "................"]}, {"id": "capybara", "name": "カピバラ", "rarity": "R", "palette": {"b": "#a16207", "d": "#713f12", "l": "#ca8a04", "o": "#f97316", "g": "#16a34a", "k": "#1f2937"}, "grid": ["................", ".......gg.......", "......oooo......", "......oooo......", "..ddbbbbbbbbdd..", ".dbbbbbbbbbbbbd.", ".dbbbkbbbbkbbbd.", ".dbbbbbbbbbbbbd.", ".dbbllllllllbbd.", ".dbbllddddllbbd.", "..dbllllllllbd..", "...bbbbbbbbbb...", "..bbbbbbbbbbbb..", "..bbbbbddbbbbb..", "...ddd....ddd...", "................"]}, {"id": "red_panda", "name": "レッサーパンダ", "rarity": "SR", "palette": {"r": "#c2410c", "d": "#7c2d12", "w": "#fff7ed", "k": "#1c1917", "o": "#ea580c"}, "grid": ["................", ".dw..........wd.", ".dwr.rrrrrr.rwd.", ".rrrrrrrrrrrrrr.", ".rwrrwwrrwwrrwr.", ".rwwkrrrrrrkwwr.", ".rwwwwwwwwwwwwr.", ".rwwwwkkwwwwwwr.", "..rwwwwwwwwwwr..", "...dddddddddd...", "..ddddrrrrdddd.o", "..ddddwwwwdddddo", "..dddddwwddddd.o", "...ddd....ddd.d.", "..ddd......dd...", "................"]}, {"id": "fox", "name": "ホッキョクギツネ", "rarity": "SR", "palette": {"w": "#f8fafc", "b": "#bae6fd", "s": "#38bdf8", "k": "#0f172a"}, "grid": ["................", "..wb........bw..", ".wbsw......wbsw.", ".wbbwwwwwwwwbbw.", ".wwwwwwwwwwwwww.", ".wwkwwwwwwwwkww.", ".wwswwwwwwwwsww.", ".wwwwwwkkwwwwww.", "..wwwwwwwwwwww..", "...wwwwwwwwww..b", "..bbwwwwwwwwbbwb", "..bwwwwwwwwwwbwb", "...bwwwwwwwwb.w.", "....bb....bb.b..", "...bb......bb...", "................"]}, {"id": "dolphin", "name": "イルカ", "rarity": "SR", "palette": {"b": "#38bdf8", "d": "#0284c7", "w": "#f0f9ff", "k": "#0f172a"}, "grid": ["................", ".......dd.......", "......dbbd......", ".....dbbbbd.....", "....dbbbbbbd....", "...dbbbkbbbbd...", "..dbbbbbbbbbbd..", "..bbbbbwwwwbbd..", ".dbbbbwwwwwwbd..", ".ddbbwwwwwwwd...", "...ddwwwwwwdd...", ".....dwwwwd..d..", "......dddd..dbd.", "........ddd.dbd.", ".........ddd..d.", "................"]}, {"id": "unicorn", "name": "ユニコーン", "rarity": "SSR", "palette": {"w": "#f8fafc", "p": "#f472b6", "m": "#c084fc", "g": "#facc15", "b": "#7dd3fc", "k": "#334155"}, "grid": [".......g........", "..b...gg....m...", "......gg........", "...pw.gg.wp.....", "...pwwwwwwp..g..", "..ppwwwwwwpp....", "..mmwwwwwwmm....", "..bbwwkwwkbb....", "...wwwwpwwww....", "...wwmmwwww..b..", "...ppppwwww.....", "...mmwwwwwwb....", "..bbwwwwwwww....", "...ggwwwwgg.....", "...ww....ww.....", "................"]}];
      const RARITY_WEIGHTS = [
        { rarity: 'N', weight: 60 },
        { rarity: 'R', weight: 28 },
        { rarity: 'SR', weight: 10 },
        { rarity: 'SSR', weight: 2 },
      ];
      const RARITY_STYLE = {
        N: 'bg-zinc-200 dark:bg-zinc-700 text-zinc-700 dark:text-zinc-200',
        R: 'bg-sky-100 dark:bg-sky-950/70 text-sky-700 dark:text-sky-300',
        SR: 'bg-violet-100 dark:bg-violet-950/70 text-violet-700 dark:text-violet-300',
        SSR: 'bg-amber-100 dark:bg-amber-950/70 text-amber-700 dark:text-amber-300',
      };
      let activeRarityFilter = 'ALL';

      function renderPixelSvg(animal, silhouette = false) {
        const rects = [];
        for (let y = 0; y < 16; y++) {
          const row = animal.grid[y];
          for (let x = 0; x < 16; x++) {
            const ch = row[x];
            if (ch === '.') continue;
            const fill = silhouette ? 'currentColor' : (animal.palette[ch] || '#18181b');
            rects.push(`<rect x="${x}" y="${y}" width="1" height="1" fill="${fill}" />`);
          }
        }
        const extraClass = silhouette ? 'text-zinc-300 dark:text-zinc-700 opacity-70' : '';
        return `<svg viewBox="0 0 16 16" class="w-full h-full pixel-art ${extraClass}" aria-hidden="true">${rects.join('')}</svg>`;
      }

      function rollRandomAnimal() {
        const total = RARITY_WEIGHTS.reduce((sum, item) => sum + item.weight, 0);
        let r = Math.random() * total;
        let pickedRarity = 'N';
        for (const item of RARITY_WEIGHTS) {
          r -= item.weight;
          if (r <= 0) {
            pickedRarity = item.rarity;
            break;
          }
        }
        const pool = PIXEL_ANIMALS.filter((a) => a.rarity === pickedRarity);
        return pool[Math.floor(Math.random() * pool.length)] || PIXEL_ANIMALS[0];
      }

      function getCollectionStats() {
        const totalSpecies = PIXEL_ANIMALS.length;
        const collectedSpecies = PIXEL_ANIMALS.filter((a) => (state.collection[a.id]?.count || 0) > 0).length;
        const totalCount = Object.values(state.collection).reduce((sum, entry) => sum + (entry?.count || 0), 0);
        const pct = totalSpecies > 0 ? Math.round((collectedSpecies / totalSpecies) * 100) : 0;
        return { totalSpecies, collectedSpecies, totalCount, pct };
      }

      function grantDailyBonusIfEligible() {
        const goal = Math.max(1, Number(state.dailyGoal) || 4);
        if (state.todayCompleted < goal) return false;
        if (state.lastBonusDate === state.todayKey) return false;

        const animal = rollRandomAnimal();
        const existing = state.collection[animal.id];
        const isNew = !existing || existing.count === 0;
        const dateLabel = getTodayKey().replace(/-/g, '/');

        state.collection[animal.id] = {
          count: (existing?.count || 0) + 1,
          firstDate: existing?.firstDate || dateLabel,
        };
        state.lastBonusDate = state.todayKey;
        saveState();

        showBonusReveal(animal, isNew, state.collection[animal.id].count);
        return true;
      }

      function showBonusReveal(animal, isNew, count) {
        bonusArtWrap.innerHTML = renderPixelSvg(animal, false);
        bonusRarityBadge.textContent = animal.rarity;
        bonusRarityBadge.className = `text-[11px] font-bold px-2.5 py-0.5 rounded-full ${RARITY_STYLE[animal.rarity]}`;
        bonusNewBadge.classList.toggle('hidden', !isNew);
        bonusModalTitle.textContent = animal.name;
        bonusSubText.textContent = isNew
          ? '図鑑に新しいどうぶつが登録されました！'
          : `もう一度出会いました（所持数：${count}匹）`;
        bonusModal.classList.remove('hidden');
        bonusModal.classList.add('flex');
        refreshIcons();
      }

      function closeBonusModal() {
        bonusModal.classList.add('hidden');
        bonusModal.classList.remove('flex');
      }

      function renderCollectionModal() {
        const { totalSpecies, collectedSpecies, totalCount, pct } = getCollectionStats();
        collectionSummaryText.textContent = `コンプリート率 ${pct}%（${collectedSpecies} / ${totalSpecies}種）`;
        totalCollectedCount.textContent = `累計 ${totalCount}匹`;

        rarityFilterBtns.forEach((btn) => {
          const active = btn.dataset.rarityFilter === activeRarityFilter;
          btn.className = active
            ? 'rarity-filter-btn px-3 py-1 rounded-full text-xs font-medium bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 transition-colors'
            : 'rarity-filter-btn px-3 py-1 rounded-full text-xs font-medium bg-zinc-100 dark:bg-zinc-800 text-zinc-600 dark:text-zinc-300 hover:bg-zinc-200 dark:hover:bg-zinc-700 transition-colors';
        });

        const filtered = activeRarityFilter === 'ALL'
          ? PIXEL_ANIMALS
          : PIXEL_ANIMALS.filter((a) => a.rarity === activeRarityFilter);

        collectionGrid.innerHTML = filtered.map((animal) => {
          const entry = state.collection[animal.id];
          const owned = entry && entry.count > 0;
          return `
            <div class="rounded-xl border ${owned ? 'border-zinc-200 dark:border-zinc-700 bg-white dark:bg-zinc-900/60' : 'border-dashed border-zinc-200 dark:border-zinc-800 bg-zinc-50/70 dark:bg-zinc-900/30'} p-3 flex flex-col items-center text-center">
              <div class="w-full flex items-center justify-between mb-1.5">
                <span class="text-[10px] font-bold px-1.5 py-0.5 rounded-full ${RARITY_STYLE[animal.rarity]}">${animal.rarity}</span>
                ${owned ? `<span class="text-[10px] font-medium text-zinc-500 dark:text-zinc-400 tabular-nums">×${entry.count}</span>` : ''}
              </div>
              <div class="w-16 h-16 my-1 flex items-center justify-center">
                ${renderPixelSvg(animal, !owned)}
              </div>
              <p class="text-xs font-medium mt-1 ${owned ? 'text-zinc-800 dark:text-zinc-100' : 'text-zinc-400 dark:text-zinc-500'} truncate w-full">${owned ? animal.name : '？？？'}</p>
              <p class="text-[10px] text-zinc-400 dark:text-zinc-500 tabular-nums mt-0.5">${owned ? entry.firstDate : '未獲得'}</p>
            </div>
          `;
        }).join('');
      }

      function openCollectionModal() {
        renderCollectionModal();
        collectionModal.classList.remove('hidden');
        collectionModal.classList.add('flex');
      }

      function closeCollectionModal() {
        collectionModal.classList.add('hidden');
        collectionModal.classList.remove('flex');
      }

      // Music DOM
      const sourceTabs = document.querySelectorAll('.source-tab');
      const youtubePanel = document.getElementById('youtubePanel');
      const localAudioPanel = document.getElementById('localAudioPanel');
      const localAudioInput = document.getElementById('localAudioInput');
      const localAudioName = document.getElementById('localAudioName');
      const localAudioEl = document.getElementById('localAudioEl');
      const localLoopToggle = document.getElementById('localLoopToggle');
      const spotifyPanel = document.getElementById('spotifyPanel');
      const spotifySetupView = document.getElementById('spotifySetupView');
      const spotifyConnectedView = document.getElementById('spotifyConnectedView');
      const spotifyClientIdInput = document.getElementById('spotifyClientIdInput');
      const spotifyRedirectUriDisplay = document.getElementById('spotifyRedirectUriDisplay');
      const copyRedirectUriBtn = document.getElementById('copyRedirectUriBtn');
      const spotifyConnectBtn = document.getElementById('spotifyConnectBtn');
      const spotifyDisconnectBtn = document.getElementById('spotifyDisconnectBtn');
      const spotifyRefreshBtn = document.getElementById('spotifyRefreshBtn');
      const spotifyTrackArt = document.getElementById('spotifyTrackArt');
      const spotifyTrackArtPlaceholder = document.getElementById('spotifyTrackArtPlaceholder');
      const spotifyTrackName = document.getElementById('spotifyTrackName');
      const spotifyTrackArtist = document.getElementById('spotifyTrackArtist');
      const spotifyDeviceText = document.getElementById('spotifyDeviceText');
      const spotifyNotice = document.getElementById('spotifyNotice');
      const youtubeForm = document.getElementById('youtubeForm');
      const youtubeUrlInput = document.getElementById('youtubeUrlInput');
      const ytPlayerPlaceholder = document.getElementById('ytPlayerPlaceholder');
      const musicNotice = document.getElementById('musicNotice');
      const musicPlayPauseBtn = document.getElementById('musicPlayPauseBtn');
      const musicPlayIcon = document.getElementById('musicPlayIcon');
      const musicPlayText = document.getElementById('musicPlayText');
      const musicVolumeSlider = document.getElementById('musicVolumeSlider');
      const musicVolumeValue = document.getElementById('musicVolumeValue');
      const autoPlayToggle = document.getElementById('autoPlayToggle');
      const fadeOutToggle = document.getElementById('fadeOutToggle');
      const playerStatusDot = document.getElementById('playerStatusDot');
      const playerStatusText = document.getElementById('playerStatusText');
      const toastEl = document.getElementById('toast');

      function refreshIcons() {
        if (window.lucide && typeof window.lucide.createIcons === 'function') {
          window.lucide.createIcons();
        }
      }

      function showToast(message) {
        if (toastTimeout) clearTimeout(toastTimeout);
        toastEl.textContent = message;
        toastEl.classList.remove('hidden', 'toast-exit');
        toastEl.classList.add('toast-enter');
        toastTimeout = setTimeout(() => {
          toastEl.classList.remove('toast-enter');
          toastEl.classList.add('toast-exit');
          setTimeout(() => toastEl.classList.add('hidden'), 220);
        }, 2600);
      }

      // Theme
      function applyTheme() {
        const prefersDark = window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches;
        const useDark = state.theme ? state.theme === 'dark' : prefersDark;
        document.documentElement.classList.toggle('dark', useDark);
        const icon = document.getElementById('themeIcon');
        if (icon) {
          icon.setAttribute('data-lucide', useDark ? 'sun' : 'moon');
          refreshIcons();
        }
      }

      function toggleTheme() {
        const isDarkNow = document.documentElement.classList.contains('dark');
        state.theme = isDarkNow ? 'light' : 'dark';
        saveState();
        applyTheme();
      }

      // Formatting
      function formatSeconds(sec) {
        const clamped = Math.max(0, Math.ceil(sec));
        const m = Math.floor(clamped / 60);
        const s = clamped % 60;
        return `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`;
      }

      const MODE_META = {
        focus: { label: '集中タイム', short: '集中' },
        shortBreak: { label: '小休憩', short: '小休憩' },
        longBreak: { label: '長休憩', short: '長休憩' },
      };

      function renderTimerUI() {
        const timeStr = formatSeconds(remainingSeconds);
        timeDisplay.textContent = timeStr;
        modeLabel.textContent = MODE_META[currentMode].label;

        const fraction = totalSeconds > 0 ? Math.max(0, Math.min(1, remainingSeconds / totalSeconds)) : 0;
        const offset = RING_CIRCUMFERENCE * (1 - fraction);
        progressRing.style.strokeDasharray = `${RING_CIRCUMFERENCE}`;
        progressRing.style.strokeDashoffset = `${offset}`;

        // Active tab styling
        modeTabs.forEach((tab) => {
          const active = tab.dataset.mode === currentMode;
          tab.setAttribute('aria-selected', active ? 'true' : 'false');
          if (active) {
            tab.className = 'mode-tab flex-1 py-2 px-3 rounded-lg text-sm font-medium transition-all bg-white dark:bg-zinc-800 text-zinc-900 dark:text-zinc-50 shadow-xs';
          } else {
            tab.className = 'mode-tab flex-1 py-2 px-3 rounded-lg text-sm font-medium transition-all text-zinc-500 dark:text-zinc-400 hover:text-zinc-800 dark:hover:text-zinc-200';
          }
        });

        // Start/Pause button
        startPauseText.textContent = isRunning ? '一時停止' : 'スタート';
        startPauseIcon.setAttribute('data-lucide', isRunning ? 'pause' : 'play');
        statusHint.textContent = isRunning
          ? (currentMode === 'focus' ? '終了時に音楽を停止して通知します' : 'リラックスして休憩しましょう')
          : 'Spaceキーで開始・停止';

        // Stats & dots
        const interval = Math.max(2, Number(state.longBreakInterval) || 4);
        cycleDots.innerHTML = '';
        for (let i = 0; i < interval; i++) {
          const dot = document.createElement('span');
          const filled = i < (state.cycleCompleted % interval);
          dot.className = filled
            ? 'w-2 h-2 rounded-full bg-zinc-900 dark:bg-zinc-100 transition-colors'
            : 'w-2 h-2 rounded-full bg-zinc-200 dark:bg-zinc-700 transition-colors';
          cycleDots.appendChild(dot);
        }
        cycleText.textContent = `${state.cycleCompleted % interval} / ${interval} セット`;
        todayCountHeader.textContent = String(state.todayCompleted);
        todayCountMobile.textContent = String(state.todayCompleted);

        const goal = Math.max(1, Number(state.dailyGoal) || 4);
        const progressPct = Math.min(100, Math.round((state.todayCompleted / goal) * 100));
        dailyGoalLabel.textContent = `${state.todayCompleted} / ${goal} セット`;
        dailyGoalBar.style.width = `${progressPct}%`;
        const bonusClaimedToday = state.lastBonusDate === state.todayKey;
        if (bonusClaimedToday) {
          dailyBonusStatus.textContent = '本日の動物ボーナスを獲得しました！';
          viewTodayBonusBtn.classList.remove('hidden');
        } else {
          const remain = Math.max(0, goal - state.todayCompleted);
          dailyBonusStatus.textContent = remain > 0
            ? `あと ${remain} セットでドット絵の動物を1匹GET`
            : '目標達成！ボーナスを受け取れます';
          viewTodayBonusBtn.classList.add('hidden');
        }
        const { collectedSpecies, totalSpecies } = getCollectionStats();
        collectionHeaderBadge.textContent = `${collectedSpecies}/${totalSpecies}`;

        // Alert status footer
        const soundNames = {
          bell: 'ベル音オン',
          chime: 'チャイム音オン',
          wood: 'ウッド音オン',
          mute: 'ミュート中',
        };
        alertQuickText.textContent = soundNames[state.alertSound] || 'ベル音オン';

        // Title
        document.title = isRunning
          ? `${timeStr} - ${MODE_META[currentMode].short} | Focus Tune`
          : 'Focus Tune — 音楽連携ポモドーロタイマー';

        refreshIcons();
      }

      function switchMode(mode, keepRunning = false) {
        stopTimerInterval();
        currentMode = mode;
        totalSeconds = Math.max(1, Number(state.durations[mode]) || 25) * 60;
        remainingSeconds = totalSeconds;
        targetEndMs = null;
        isRunning = false;
        renderTimerUI();
        if (keepRunning) {
          startTimer();
        }
      }

      function stopTimerInterval() {
        if (timerInterval) {
          clearInterval(timerInterval);
          timerInterval = null;
        }
      }

      function startTimer() {
        if (isRunning) return;
        ensureAudioContext();
        isRunning = true;
        targetEndMs = Date.now() + remainingSeconds * 1000;

        if (currentMode === 'focus' && state.autoPlayMusic && isCurrentSourceReady()) {
          playMusic();
        }

        timerInterval = setInterval(tick, 250);
        renderTimerUI();
      }

      function pauseTimer() {
        if (!isRunning) return;
        if (targetEndMs !== null) {
          remainingSeconds = Math.max(0, (targetEndMs - Date.now()) / 1000);
        }
        targetEndMs = null;
        isRunning = false;
        stopTimerInterval();
        renderTimerUI();
      }

      function resetTimer() {
        stopTimerInterval();
        isRunning = false;
        targetEndMs = null;
        totalSeconds = Math.max(1, Number(state.durations[currentMode]) || 25) * 60;
        remainingSeconds = totalSeconds;
        renderTimerUI();
      }

      function tick() {
        if (!isRunning || targetEndMs === null) return;
        const left = (targetEndMs - Date.now()) / 1000;
        if (left <= 0) {
          remainingSeconds = 0;
          renderTimerUI();
          handleTimerComplete();
          return;
        }
        remainingSeconds = left;
        renderTimerUI();
      }

      function handleTimerComplete() {
        stopTimerInterval();
        isRunning = false;
        targetEndMs = null;

        // Pause music gracefully on focus end
        if (currentMode === 'focus' && isCurrentSourceReady()) {
          pauseMusic(state.fadeOutMusic);
        }

        // Play alert chime
        playAlertSound(state.alertSound, state.alertVolume);

        // Update stats & choose next mode
        let nextMode = 'focus';
        let notifyTitle = '';
        let notifyBody = '';

        if (currentMode === 'focus') {
          state.todayCompleted += 1;
          state.cycleCompleted += 1;
          saveState();
          grantDailyBonusIfEligible();
          const interval = Math.max(2, Number(state.longBreakInterval) || 4);
          const isLong = state.cycleCompleted % interval === 0;
          nextMode = isLong ? 'longBreak' : 'shortBreak';
          notifyTitle = isLong ? '長休憩の時間です' : '休憩の時間です';
          notifyBody = '集中セットが完了しました。少し目を休めましょう。';
          showToast(isLong ? 'お疲れさまです！長休憩の時間です' : 'お疲れさまです！休憩の時間です');
        } else {
          nextMode = 'focus';
          notifyTitle = '集中の時間です';
          notifyBody = '休憩が終了しました。次のセットを始めましょう。';
          showToast('休憩終了！次の集中を始めましょう');
        }

        sendBrowserNotification(notifyTitle, notifyBody);
        switchMode(nextMode, state.autoStartNext);
      }

      function skipMode() {
        stopTimerInterval();
        isRunning = false;
        targetEndMs = null;
        if (currentMode === 'focus') {
          const interval = Math.max(2, Number(state.longBreakInterval) || 4);
          const next = ((state.cycleCompleted + 1) % interval === 0) ? 'longBreak' : 'shortBreak';
          switchMode(next, false);
        } else {
          switchMode('focus', false);
        }
      }

      // Web Audio API Synthesized Chimes
      function ensureAudioContext() {
        if (!audioCtx) {
          const AudioCtx = window.AudioContext || window.webkitAudioContext;
          if (AudioCtx) {
            audioCtx = new AudioCtx();
          }
        }
        if (audioCtx && audioCtx.state === 'suspended') {
          audioCtx.resume().catch(() => {});
        }
      }

      function playAlertSound(type, volPercent) {
        if (type === 'mute' || volPercent <= 0) return;
        ensureAudioContext();
        if (!audioCtx) return;

        const now = audioCtx.currentTime;
        const gainLevel = Math.max(0.01, Math.min(1, volPercent / 100)) * 0.35;

        if (type === 'bell') {
          const notes = [523.25, 659.25];
          notes.forEach((freq, idx) => {
            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();
            osc.type = 'sine';
            osc.frequency.setValueAtTime(freq, now + idx * 0.22);
            gain.gain.setValueAtTime(0.0001, now + idx * 0.22);
            gain.gain.exponentialRampToValueAtTime(gainLevel, now + idx * 0.22 + 0.02);
            gain.gain.exponentialRampToValueAtTime(0.0001, now + idx * 0.22 + 1.4);
            osc.connect(gain);
            gain.connect(audioCtx.destination);
            osc.start(now + idx * 0.22);
            osc.stop(now + idx * 0.22 + 1.5);
          });
        } else if (type === 'chime') {
          const notes = [440, 554.37, 659.25, 880];
          notes.forEach((freq, idx) => {
            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();
            osc.type = 'triangle';
            const start = now + idx * 0.14;
            osc.frequency.setValueAtTime(freq, start);
            gain.gain.setValueAtTime(0.0001, start);
            gain.gain.exponentialRampToValueAtTime(gainLevel * 0.7, start + 0.03);
            gain.gain.exponentialRampToValueAtTime(0.0001, start + 1.2);
            osc.connect(gain);
            gain.connect(audioCtx.destination);
            osc.start(start);
            osc.stop(start + 1.3);
          });
        } else if (type === 'wood') {
          [0, 0.24].forEach((offset) => {
            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();
            osc.type = 'sine';
            const start = now + offset;
            osc.frequency.setValueAtTime(760, start);
            osc.frequency.exponentialRampToValueAtTime(380, start + 0.08);
            gain.gain.setValueAtTime(gainLevel, start);
            gain.gain.exponentialRampToValueAtTime(0.0001, start + 0.12);
            osc.connect(gain);
            gain.connect(audioCtx.destination);
            osc.start(start);
            osc.stop(start + 0.14);
          });
        }
      }

      // Browser Notifications
      function sendBrowserNotification(title, body) {
        if (!state.browserNotify) return;
        if (!('Notification' in window)) return;
        if (Notification.permission === 'granted') {
          try {
            new Notification(title, { body });
          } catch {
            // ignore notification errors in restricted frames
          }
        }
      }

      // YouTube URL parsing & IFrame Player API
      function parseYouTubeUrl(input) {
        const trimmed = input.trim();
        if (!trimmed) return null;

        // Raw 11-char video ID
        if (/^[a-zA-Z0-9_-]{11}$/.test(trimmed)) {
          return { type: 'video', id: trimmed };
        }

        let url;
        try {
          url = new URL(trimmed.startsWith('http') ? trimmed : `https://${trimmed}`);
        } catch {
          return null;
        }

        const host = url.hostname.replace(/^www\./, '').replace(/^m\./, '');
        const listId = url.searchParams.get('list');
        const vParam = url.searchParams.get('v');

        if (host === 'youtu.be') {
          const vid = url.pathname.replace(/^\//, '').split('/')[0];
          if (vid && /^[a-zA-Z0-9_-]{11}$/.test(vid)) {
            return listId ? { type: 'playlist', id: listId } : { type: 'video', id: vid };
          }
        }

        if (host === 'youtube.com' || host === 'music.youtube.com' || host === 'youtube-nocookie.com') {
          if (vParam && /^[a-zA-Z0-9_-]{11}$/.test(vParam)) {
            return { type: 'video', id: vParam };
          }
          if (listId) {
            return { type: 'playlist', id: listId };
          }
          const embedMatch = url.pathname.match(/\/embed\/([a-zA-Z0-9_-]{11})/);
          if (embedMatch) {
            return { type: 'video', id: embedMatch[1] };
          }
          const shortsMatch = url.pathname.match(/\/shorts\/([a-zA-Z0-9_-]{11})/);
          if (shortsMatch) {
            return { type: 'video', id: shortsMatch[1] };
          }
        }

        return null;
      }

      function setMusicNotice(msg) {
        if (!msg) {
          musicNotice.classList.add('hidden');
          musicNotice.textContent = '';
          return;
        }
        musicNotice.textContent = msg;
        musicNotice.classList.remove('hidden');
      }

      function setPlayerStatus(label, colorClass) {
        playerStatusText.textContent = label;
        playerStatusDot.className = `w-1.5 h-1.5 rounded-full ${colorClass}`;
      }

      // --- Spotify Personal-tier OAuth PKCE & Web Playback SDK ---
      const SPOTIFY_SCOPES = [
        'streaming',
        'user-read-playback-state',
        'user-modify-playback-state',
        'user-read-currently-playing',
      ].join(' ');
      const SPOTIFY_TOKEN_KEY = 'focus_tune_spotify_tokens_v1';
      const SPOTIFY_VERIFIER_KEY = 'focus_tune_spotify_verifier';
      const SPOTIFY_STATE_KEY = 'focus_tune_spotify_oauth_state';
      const SPOTIFY_PLAYER_NAME = 'Focus Tune Timer';

      let spotifyTokens = loadSpotifyTokens(); // stored in sessionStorage only
      let spotifySdkPlayer = null;
      let spotifySdkDeviceId = null;
      let spotifySdkLoading = false;
      let spotifyIsPlaying = false;
      let spotifyQuotaBlocked = false;
      let spotifyLastPlayerCache = { data: null, fetchedAt: 0 };
      let spotifyCurrentDeviceId = null;

      function getSpotifyRedirectUri() {
        try {
          const u = new URL(window.location.href);
          if (u.protocol === 'file:') return 'http://127.0.0.1:5500/';
          // Keep clean origin + pathname (no query/hash)
          return `${u.origin}${u.pathname}`;
        } catch {
          return 'https://kouhina0513-ui.github.io/focustune/';
        }
      }

      function loadSpotifyTokens() {
        try {
          const raw = sessionStorage.getItem(SPOTIFY_TOKEN_KEY);
          return raw ? JSON.parse(raw) : null;
        } catch {
          return null;
        }
      }

      function saveSpotifyTokens(tokens) {
        spotifyTokens = tokens;
        try {
          if (tokens) {
            sessionStorage.setItem(SPOTIFY_TOKEN_KEY, JSON.stringify(tokens));
          } else {
            sessionStorage.removeItem(SPOTIFY_TOKEN_KEY);
          }
        } catch {
          // ignore
        }
      }

      function setSpotifyNotice(msg) {
        if (!msg) {
          spotifyNotice.classList.add('hidden');
          spotifyNotice.textContent = '';
          return;
        }
        spotifyNotice.textContent = msg;
        spotifyNotice.classList.remove('hidden');
      }

      function randomString(len = 64) {
        const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789-._~';
        const arr = new Uint8Array(len);
        crypto.getRandomValues(arr);
        return Array.from(arr, (x) => chars[x % chars.length]).join('');
      }

      async function sha256Base64Url(plain) {
        const data = new TextEncoder().encode(plain);
        const digest = await crypto.subtle.digest('SHA-256', data);
        const bytes = new Uint8Array(digest);
        let str = '';
        for (const b of bytes) str += String.fromCharCode(b);
        return btoa(str).replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');
      }

      async function startSpotifyLogin() {
        const clientId = spotifyClientIdInput.value.trim();
        if (!clientId) {
          setSpotifyNotice('先に Spotify Developer Dashboard の Client ID を入力してください。');
          return;
        }
        const redirectUri = getSpotifyRedirectUri();
        if (redirectUri.includes('localhost')) {
          setSpotifyNotice('Spotify の仕様により localhost は使用できません。http://127.0.0.1:ポート番号/ または HTTPS の公開URLで開いてください。');
          return;
        }

        state.spotifyClientId = clientId;
        saveState();
        setSpotifyNotice('');

        try {
          const verifier = randomString(64);
          const challenge = await sha256Base64Url(verifier);
          const oauthState = randomString(24);
          sessionStorage.setItem(SPOTIFY_VERIFIER_KEY, verifier);
          sessionStorage.setItem(SPOTIFY_STATE_KEY, oauthState);

          const params = new URLSearchParams({
            response_type: 'code',
            client_id: clientId,
            scope: SPOTIFY_SCOPES,
            redirect_uri: redirectUri,
            state: oauthState,
            code_challenge_method: 'S256',
            code_challenge: challenge,
          });
          window.location.href = `https://accounts.spotify.com/authorize?${params.toString()}`;
        } catch {
          setSpotifyNotice('認証URLの生成に失敗しました。ブラウザのセキュリティ設定をご確認ください。');
        }
      }

      async function handleSpotifyCallbackIfPresent() {
        const params = new URLSearchParams(window.location.search);
        const code = params.get('code');
        const err = params.get('error');
        const returnedState = params.get('state');
        if (!code && !err) return;

        // Clean URL immediately
        try {
          window.history.replaceState({}, document.title, `${window.location.origin}${window.location.pathname}`);
        } catch {
          // ignore
        }

        state.musicSource = 'spotify';
        saveState();
        applySourceTabUI();

        if (err) {
          setSpotifyNotice(`Spotify認証がキャンセルまたは拒否されました（${err}）。`);
          return;
        }

        let expectedState = null;
        let verifier = null;
        try {
          expectedState = sessionStorage.getItem(SPOTIFY_STATE_KEY);
          verifier = sessionStorage.getItem(SPOTIFY_VERIFIER_KEY);
          sessionStorage.removeItem(SPOTIFY_STATE_KEY);
          sessionStorage.removeItem(SPOTIFY_VERIFIER_KEY);
        } catch {
          // ignore
        }

        if (!expectedState || returnedState !== expectedState) {
          setSpotifyNotice('認証ステートの検証に失敗しました。もう一度ログインしてください。');
          return;
        }
        if (!verifier || !state.spotifyClientId) {
          setSpotifyNotice('認証情報が不足しています。Client IDを確認して再ログインしてください。');
          return;
        }

        try {
          const body = new URLSearchParams({
            grant_type: 'authorization_code',
            code,
            redirect_uri: getSpotifyRedirectUri(),
            client_id: state.spotifyClientId,
            code_verifier: verifier,
          });
          const res = await fetch('https://accounts.spotify.com/api/token', {
            method: 'POST',
            headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
            body,
          });
          const data = await res.json().catch(() => ({}));
          if (!res.ok || !data.access_token) {
            setSpotifyNotice(`トークン取得に失敗しました（HTTP ${res.status}）。Redirect URI が Dashboard と完全一致しているか確認してください。`);
            return;
          }
          saveSpotifyTokens({
            access_token: data.access_token,
            refresh_token: data.refresh_token || null,
            expires_at: Date.now() + ((Number(data.expires_in) || 3600) - 60) * 1000,
          });
          spotifyQuotaBlocked = false;
          setSpotifyNotice('');
          updateSpotifyAuthUI();
          initSpotifySdk();
          await fetchSpotifyPlaybackState(true);
          showToast('Spotifyに接続しました');
        } catch {
          setSpotifyNotice('Spotify認証サーバーへの通信に失敗しました。');
        }
      }

      async function refreshSpotifyToken() {
        if (!spotifyTokens || !spotifyTokens.refresh_token || !state.spotifyClientId) {
          disconnectSpotify(true);
          return false;
        }
        try {
          const body = new URLSearchParams({
            grant_type: 'refresh_token',
            refresh_token: spotifyTokens.refresh_token,
            client_id: state.spotifyClientId,
          });
          const res = await fetch('https://accounts.spotify.com/api/token', {
            method: 'POST',
            headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
            body,
          });
          const data = await res.json().catch(() => ({}));
          if (!res.ok || !data.access_token) {
            disconnectSpotify(true);
            return false;
          }
          saveSpotifyTokens({
            access_token: data.access_token,
            refresh_token: data.refresh_token || spotifyTokens.refresh_token,
            expires_at: Date.now() + ((Number(data.expires_in) || 3600) - 60) * 1000,
          });
          return true;
        } catch {
          setSpotifyNotice('トークン更新に失敗しました。もう一度ログインしてください。');
          return false;
        }
      }

      function disconnectSpotify(needRelogin = false) {
        saveSpotifyTokens(null);
        spotifyIsPlaying = false;
        spotifyLastPlayerCache = { data: null, fetchedAt: 0 };
        spotifyCurrentDeviceId = null;
        if (spotifySdkPlayer) {
          try { spotifySdkPlayer.disconnect(); } catch { /* ignore */ }
          spotifySdkPlayer = null;
          spotifySdkDeviceId = null;
        }
        updateSpotifyAuthUI();
        if (needRelogin) {
          setSpotifyNotice('セッションの有効期限が切れました。もう一度 Spotify にログインしてください。');
        }
        if (state.musicSource === 'spotify') {
          setPlayerStatus('未接続', 'bg-zinc-400');
          updateMusicPlayButton();
        }
      }

      async function spotifyApiRequest(endpoint, options = {}, retryCount = 0) {
        if (!spotifyTokens) return { ok: false, status: 401, error: null };
        if (spotifyQuotaBlocked) {
          return { ok: false, status: 429, error: { reason: 'QUOTA_EXCEEDED' } };
        }
        if (Date.now() >= spotifyTokens.expires_at) {
          const ok = await refreshSpotifyToken();
          if (!ok) return { ok: false, status: 401, error: null };
        }

        try {
          const res = await fetch(`https://api.spotify.com/v1${endpoint}`, {
            ...options,
            headers: {
              Authorization: `Bearer ${spotifyTokens.access_token}`,
              ...(options.body ? { 'Content-Type': 'application/json' } : {}),
              ...(options.headers || {}),
            },
          });

          if (res.status === 204) {
            return { ok: true, status: 204, data: null };
          }

          if (res.status === 401 && retryCount === 0) {
            const refreshed = await refreshSpotifyToken();
            if (refreshed) return spotifyApiRequest(endpoint, options, 1);
            return { ok: false, status: 401, error: null };
          }

          const body = await res.json().catch(() => null);

          if (res.status === 429) {
            const retryAfter = Number(res.headers.get('Retry-After')) || 3;
            const reason = body && body.error ? body.error.reason : (body ? body.reason : null);
            if (reason === 'QUOTA_EXCEEDED') {
              spotifyQuotaBlocked = true;
              setSpotifyNotice(`Spotify API の1日クォータ上限（QUOTA_EXCEEDED）に達しました。自動リトライを停止します。${retryAfter > 0 ? `（目安待機: ${retryAfter}秒）` : ''}`);
              return { ok: false, status: 429, error: { reason: 'QUOTA_EXCEEDED' } };
            }
            if (retryCount < 2 && retryAfter <= 5) {
              await new Promise((resolve) => setTimeout(resolve, retryAfter * 1000));
              return spotifyApiRequest(endpoint, options, retryCount + 1);
            }
            setSpotifyNotice(`一時的なレート制限（429）です。${retryAfter}秒ほど待ってからもう一度お試しください。`);
            return { ok: false, status: 429, error: body };
          }

          if (res.status === 403) {
            setSpotifyNotice('Spotifyからアクセスが拒否されました（403）。Personalアプリの許可リスト（User Management）に未登録、アプリ所有者または利用者がSpotify Premiumでない、または必要な権限（Scope）が不足している可能性があります。');
            return { ok: false, status: 403, error: body };
          }

          if (res.status === 404) {
            setSpotifyNotice('操作できるSpotifyデバイスが見つかりません（404）。Spotifyアプリを開くか、ブラウザプレーヤーの接続完了後に再生をお試しください。');
            return { ok: false, status: 404, error: body };
          }

          if (!res.ok) {
            setSpotifyNotice(`Spotify API エラーが発生しました（HTTP ${res.status}）。時間をおいて再度お試しください。`);
            return { ok: false, status: res.status, error: body };
          }

          return { ok: true, status: res.status, data: body };
        } catch {
          setSpotifyNotice('Spotify API との通信に失敗しました。ネットワーク環境をご確認ください。');
          return { ok: false, status: 0, error: null };
        }
      }

      function renderSpotifyTrack(item, deviceName, playing) {
        if (!item) {
          spotifyTrackArt.classList.add('hidden');
          spotifyTrackArtPlaceholder.classList.remove('hidden');
          spotifyTrackName.textContent = '再生中の曲はありません';
          spotifyTrackName.href = 'https://open.spotify.com/';
          spotifyTrackArtist.textContent = 'Spotifyで再生を開始し「状態更新」を押してください';
          spotifyDeviceText.textContent = deviceName ? `デバイス: ${deviceName}` : '';
          return;
        }
        const img = item.album && item.album.images && item.album.images[0] ? item.album.images[0].url : '';
        if (img) {
          spotifyTrackArt.src = img;
          spotifyTrackArt.alt = item.name || 'Album art';
          spotifyTrackArt.classList.remove('hidden');
          spotifyTrackArtPlaceholder.classList.add('hidden');
        } else {
          spotifyTrackArt.classList.add('hidden');
          spotifyTrackArtPlaceholder.classList.remove('hidden');
        }
        spotifyTrackName.textContent = item.name || '不明なトラック';
        spotifyTrackName.href = (item.external_urls && item.external_urls.spotify) || 'https://open.spotify.com/';
        const artists = Array.isArray(item.artists) ? item.artists.map((a) => a.name).join(', ') : '';
        spotifyTrackArtist.textContent = artists || 'Spotify';
        spotifyDeviceText.textContent = deviceName ? `デバイス: ${deviceName}` : (spotifySdkDeviceId ? `デバイス: ${SPOTIFY_PLAYER_NAME}` : '');
        spotifyIsPlaying = Boolean(playing);
        if (state.musicSource === 'spotify') {
          setPlayerStatus(spotifyIsPlaying ? '再生中' : '待機中', spotifyIsPlaying ? 'bg-emerald-500' : 'bg-amber-500');
          updateMusicPlayButton();
        }
      }

      async function fetchSpotifyPlaybackState(force = false) {
        if (!spotifyTokens) return;
        // Cache for 15 seconds to preserve Personal tier quota
        if (!force && spotifyLastPlayerCache.data && Date.now() - spotifyLastPlayerCache.fetchedAt < 15000) {
          return;
        }
        const res = await spotifyApiRequest('/me/player');
        if (!res.ok) return;
        spotifyLastPlayerCache = { data: res.data, fetchedAt: Date.now() };
        if (!res.data) {
          renderSpotifyTrack(null, spotifySdkDeviceId ? SPOTIFY_PLAYER_NAME : '', false);
          return;
        }
        spotifyCurrentDeviceId = res.data.device ? res.data.device.id : null;
        renderSpotifyTrack(res.data.item, res.data.device ? res.data.device.name : '', res.data.is_playing);
      }

      function initSpotifySdk() {
        if (!spotifyTokens || spotifySdkPlayer || spotifySdkLoading) return;
        spotifySdkLoading = true;

        const createPlayer = () => {
          spotifySdkLoading = false;
          if (!window.Spotify || !window.Spotify.Player || !spotifyTokens) return;
          spotifySdkPlayer = new window.Spotify.Player({
            name: SPOTIFY_PLAYER_NAME,
            volume: Math.max(0, Math.min(1, state.musicVolume / 100)),
            getOAuthToken: async (cb) => {
              if (!spotifyTokens) return;
              if (Date.now() >= spotifyTokens.expires_at) {
                const ok = await refreshSpotifyToken();
                if (!ok) return;
              }
              cb(spotifyTokens.access_token);
            },
          });

          spotifySdkPlayer.addListener('ready', ({ device_id }) => {
            spotifySdkDeviceId = device_id;
            spotifyDeviceText.textContent = `ブラウザプレーヤー準備完了（Spotifyのデバイス一覧で「${SPOTIFY_PLAYER_NAME}」を選択可）`;
          });

          spotifySdkPlayer.addListener('player_state_changed', (sdkState) => {
            if (!sdkState) return;
            const track = sdkState.track_window ? sdkState.track_window.current_track : null;
            const playing = !sdkState.paused;
            if (track) {
              renderSpotifyTrack(
                {
                  name: track.name,
                  artists: track.artists,
                  album: track.album,
                  external_urls: track.uri ? { spotify: `https://open.spotify.com/track/${track.id}` } : null,
                },
                SPOTIFY_PLAYER_NAME,
                playing
              );
            } else {
              spotifyIsPlaying = playing;
              if (state.musicSource === 'spotify') {
                setPlayerStatus(playing ? '再生中' : '待機中', playing ? 'bg-emerald-500' : 'bg-amber-500');
                updateMusicPlayButton();
              }
            }
          });

          spotifySdkPlayer.addListener('authentication_error', () => {
            disconnectSpotify(true);
          });
          spotifySdkPlayer.addListener('account_error', () => {
            setSpotifyNotice('ブラウザ内再生には Spotify Premium アカウントが必要です。');
          });
          spotifySdkPlayer.connect();
        };

        if (window.Spotify && window.Spotify.Player) {
          createPlayer();
          return;
        }
        window.onSpotifyWebPlaybackSDKReady = createPlayer;
        const script = document.createElement('script');
        script.src = 'https://sdk.scdn.co/spotify-player.js';
        script.async = true;
        script.onerror = () => {
          spotifySdkLoading = false;
        };
        document.head.appendChild(script);
      }

      function updateSpotifyAuthUI() {
        const connected = Boolean(spotifyTokens);
        spotifySetupView.classList.toggle('hidden', connected);
        spotifyConnectedView.classList.toggle('hidden', !connected);
        spotifyRefreshBtn.disabled = !connected;
        spotifyRedirectUriDisplay.textContent = getSpotifyRedirectUri();
        if (state.spotifyClientId && !spotifyClientIdInput.value) {
          spotifyClientIdInput.value = state.spotifyClientId;
        }
      }

      function isCurrentSourceReady() {
        if (state.musicSource === 'local') return hasLocalAudio;
        if (state.musicSource === 'spotify') return Boolean(spotifyTokens) && !spotifyQuotaBlocked;
        return hasLoadedMedia;
      }

      function isCurrentSourcePlaying() {
        if (state.musicSource === 'local') return isLocalPlaying;
        if (state.musicSource === 'spotify') return spotifyIsPlaying;
        return isPlayerPlaying;
      }

      function applySourceTabUI() {
        const src = state.musicSource;
        const isYoutube = src === 'youtube';
        const isSpotify = src === 'spotify';
        const isLocal = src === 'local';

        copyRedirectUriBtn.addEventListener('click', () => {
        const uri = getSpotifyRedirectUri();
        if (navigator.clipboard && navigator.clipboard.writeText) {
          navigator.clipboard.writeText(uri).then(() => showToast('Redirect URI をコピーしました')).catch(() => {
            showToast('URLを選択してコピーしてください');
          });
        } else {
          const ta = document.createElement('textarea');
          ta.value = uri;
          document.body.appendChild(ta);
          ta.select();
          try { document.execCommand('copy'); showToast('Redirect URI をコピーしました'); } catch { /* ignore */ }
          document.body.removeChild(ta);
        }
      });
      spotifyConnectBtn.addEventListener('click', startSpotifyLogin);
      spotifyDisconnectBtn.addEventListener('click', () => {
        disconnectSpotify(false);
        showToast('Spotifyの接続を解除しました');
      });
      spotifyRefreshBtn.addEventListener('click', () => fetchSpotifyPlaybackState(true));

      sourceTabs.forEach((tab) => {
          const active = tab.dataset.source === src;
          tab.setAttribute('aria-selected', active ? 'true' : 'false');
          tab.className = active
            ? 'source-tab flex-1 py-1.5 px-2 rounded-lg text-xs font-medium transition-all bg-white dark:bg-zinc-800 text-zinc-900 dark:text-zinc-50 shadow-xs'
            : 'source-tab flex-1 py-1.5 px-2 rounded-lg text-xs font-medium transition-all text-zinc-500 dark:text-zinc-400 hover:text-zinc-800 dark:hover:text-zinc-200';
        });

        youtubePanel.classList.toggle('hidden', !isYoutube);
        youtubePanel.classList.toggle('flex', isYoutube);
        spotifyPanel.classList.toggle('hidden', !isSpotify);
        spotifyPanel.classList.toggle('flex', isSpotify);
        localAudioPanel.classList.toggle('hidden', !isLocal);
        localAudioPanel.classList.toggle('flex', isLocal);

        if (isLocal) {
          setMusicNotice('');
          if (hasLocalAudio) {
            setPlayerStatus(isLocalPlaying ? '再生中' : '準備完了', 'bg-emerald-500');
          } else {
            setPlayerStatus('未選択', 'bg-zinc-400');
          }
        } else if (isSpotify) {
          setMusicNotice('');
          updateSpotifyAuthUI();
          if (spotifyTokens) {
            setPlayerStatus(spotifyIsPlaying ? '再生中' : '接続済み', 'bg-emerald-500');
          } else {
            setPlayerStatus('未接続', 'bg-zinc-400');
          }
        } else if (hasLoadedMedia) {
          setPlayerStatus(isPlayerPlaying ? '再生中' : '準備完了', 'bg-emerald-500');
        } else {
          setPlayerStatus('未読み込み', 'bg-zinc-400');
        }
        updateMusicPlayButton();
      }

      function updateMusicPlayButton() {
        const ready = isCurrentSourceReady();
        const playing = isCurrentSourcePlaying();
        musicPlayPauseBtn.disabled = !ready;
        musicPlayText.textContent = playing ? '一時停止' : '再生';
        musicPlayIcon.setAttribute('data-lucide', playing ? 'pause' : 'play');
        refreshIcons();
      }

      function ensureYouTubeApi() {
        if (ytApiReady && window.YT && window.YT.Player) {
          initOrUpdatePlayer();
          return;
        }
        if (ytApiLoading) return;
        ytApiLoading = true;
        window.onYouTubeIframeAPIReady = () => {
          ytApiReady = true;
          ytApiLoading = false;
          initOrUpdatePlayer();
        };
        const tag = document.createElement('script');
        tag.src = 'https://www.youtube.com/iframe_api';
        tag.onerror = () => {
          ytApiLoading = false;
          setMusicNotice('YouTubeプレーヤーの読み込みに失敗しました。通信環境をご確認ください。');
          setPlayerStatus('エラー', 'bg-red-500');
        };
        document.head.appendChild(tag);
      }

      function initOrUpdatePlayer() {
        if (!pendingMedia || !window.YT || !window.YT.Player) return;
        ytPlayerPlaceholder.classList.add('hidden');
        setMusicNotice('');

        if (ytPlayer) {
          try {
            if (pendingMedia.type === 'playlist') {
              ytPlayer.loadPlaylist({ list: pendingMedia.id, listType: 'playlist' });
            } else {
              ytPlayer.loadVideoById(pendingMedia.id);
            }
            ytPlayer.setVolume(state.musicVolume);
            hasLoadedMedia = true;
            setPlayerStatus('準備完了', 'bg-emerald-500');
            updateMusicPlayButton();
          } catch {
            setMusicNotice('動画の読み込みに失敗しました。別のURLでお試しください。');
          }
          return;
        }

        const playerVars = {
          autoplay: 0,
          rel: 0,
          modestbranding: 1,
          playsinline: 1,
        };
        const options = {
          width: '100%',
          height: '100%',
          playerVars,
          events: {
            onReady: (e) => {
              hasLoadedMedia = true;
              e.target.setVolume(state.musicVolume);
              setPlayerStatus('準備完了', 'bg-emerald-500');
              updateMusicPlayButton();
              showToast('YouTube音源を読み込みました');
            },
            onStateChange: (e) => {
              if (!window.YT) return;
              if (e.data === window.YT.PlayerState.PLAYING) {
                isPlayerPlaying = true;
                setPlayerStatus('再生中', 'bg-emerald-500');
              } else if (e.data === window.YT.PlayerState.PAUSED) {
                isPlayerPlaying = false;
                setPlayerStatus('一時停止中', 'bg-amber-500');
              } else if (e.data === window.YT.PlayerState.ENDED) {
                isPlayerPlaying = false;
                setPlayerStatus('再生終了', 'bg-zinc-400');
              }
              updateMusicPlayButton();
            },
            onError: (e) => {
              isPlayerPlaying = false;
              const code = e ? e.data : null;
              setPlayerStatus('再生不可', 'bg-red-500');
              const messages = {
                2: 'URLまたは動画IDが無効です（エラーコード: 2）。URLをもう一度確認してください。',
                5: 'HTML5プレーヤーで再生できませんでした（エラーコード: 5）。別の動画をお試しください。',
                100: '動画が見つからないか、非公開・削除されています（エラーコード: 100）。',
                101: '投稿者・権利元の設定により、外部ページでの埋め込み再生が禁止されています（エラーコード: 101）。別の作業用BGM動画か「ローカル音源」タブをお試しください。',
                150: '投稿者・権利元の設定により、外部ページでの埋め込み再生が禁止されています（エラーコード: 150）。公式楽曲に多い制限のため、別の動画か「ローカル音源」タブをお試しください。',
                153: 'エラー153：現在の表示環境ではYouTubeへ参照元情報（Referer）が送られないため再生できません。このプレビュー内では「ローカル音源」タブをご利用いただくか、ファイルをローカルサーバー（http://localhost）や公開URL（Vercel / GitHub Pages等）上で開いてお試しください。',
              };
              setMusicNotice(messages[code] || `この動画・プレイリストは埋め込み再生できませんでした（エラーコード: ${code ?? '不明'}）。別の動画か「ローカル音源」タブをお試しください。`);
              updateMusicPlayButton();
            }
          }
        };

        if (pendingMedia.type === 'playlist') {
          options.playerVars.listType = 'playlist';
          options.playerVars.list = pendingMedia.id;
        } else {
          options.videoId = pendingMedia.id;
        }

        ytPlayer = new window.YT.Player('ytPlayerHost', options);
        setTimeout(() => {
          const frame = document.querySelector('#ytPlayerHost iframe, iframe#ytPlayerHost');
          if (frame) frame.setAttribute('referrerpolicy', 'strict-origin-when-cross-origin');
        }, 0);
      }

      function clearFadeInterval() {
        if (fadeInterval) {
          clearInterval(fadeInterval);
          fadeInterval = null;
        }
      }

      function playMusic() {
        clearFadeInterval();
        if (state.musicSource === 'spotify') {
          if (!spotifyTokens || spotifyQuotaBlocked) return;
          if (spotifySdkPlayer && spotifySdkDeviceId && spotifyCurrentDeviceId === spotifySdkDeviceId) {
            spotifySdkPlayer.setVolume(Math.max(0, Math.min(1, state.musicVolume / 100))).catch(() => {});
            spotifySdkPlayer.resume().catch(() => {});
            return;
          }
          const q = spotifyCurrentDeviceId ? `?device_id=${encodeURIComponent(spotifyCurrentDeviceId)}` : '';
          spotifyApiRequest(`/me/player/play${q}`, { method: 'PUT' }).then((res) => {
            if (res.ok) {
              spotifyIsPlaying = true;
              setPlayerStatus('再生中', 'bg-emerald-500');
              updateMusicPlayButton();
            }
          });
          return;
        }
        if (state.musicSource === 'local') {
          if (!hasLocalAudio) return;
          localAudioEl.volume = Math.max(0, Math.min(1, state.musicVolume / 100));
          localAudioEl.play().catch(() => {
            showToast('再生ボタンを押して音声を有効にしてください');
          });
          return;
        }
        if (!ytPlayer || !hasLoadedMedia) return;
        try {
          ytPlayer.setVolume(state.musicVolume);
          ytPlayer.playVideo();
        } catch {
          // ignore
        }
      }

      function pauseMusic(withFadeOut = false) {
        clearFadeInterval();
        if (state.musicSource === 'spotify') {
          if (!spotifyTokens || spotifyQuotaBlocked) return;
          // Use local Web Playback SDK fade-out when active (0 API quota cost!)
          if (spotifySdkPlayer && spotifySdkDeviceId && spotifyCurrentDeviceId === spotifySdkDeviceId && withFadeOut && spotifyIsPlaying) {
            const startVol = Math.max(0, Math.min(1, state.musicVolume / 100));
            const steps = 10;
            let step = 0;
            fadeInterval = setInterval(() => {
              step += 1;
              spotifySdkPlayer.setVolume(Math.max(0, startVol * (1 - step / steps))).catch(() => {});
              if (step >= steps) {
                clearFadeInterval();
                spotifySdkPlayer.pause().then(() => {
                  spotifySdkPlayer.setVolume(startVol).catch(() => {});
                }).catch(() => {});
              }
            }, 220);
            return;
          }
          const q = spotifyCurrentDeviceId ? `?device_id=${encodeURIComponent(spotifyCurrentDeviceId)}` : '';
          spotifyApiRequest(`/me/player/pause${q}`, { method: 'PUT' }).then((res) => {
            if (res.ok) {
              spotifyIsPlaying = false;
              setPlayerStatus('一時停止中', 'bg-amber-500');
              updateMusicPlayButton();
            }
          });
          return;
        }
        if (state.musicSource === 'local') {
          if (!hasLocalAudio) return;
          if (!withFadeOut || localAudioEl.paused) {
            localAudioEl.pause();
            localAudioEl.volume = Math.max(0, Math.min(1, state.musicVolume / 100));
            return;
          }
          const startVol = Math.max(0, Math.min(1, state.musicVolume / 100));
          const steps = 12;
          const stepMs = 200;
          let currentStep = 0;
          fadeInterval = setInterval(() => {
            currentStep += 1;
            localAudioEl.volume = Math.max(0, startVol * (1 - currentStep / steps));
            if (currentStep >= steps) {
              clearFadeInterval();
              localAudioEl.pause();
              localAudioEl.volume = startVol;
            }
          }, stepMs);
          return;
        }

        if (!ytPlayer || !hasLoadedMedia) return;

        if (!withFadeOut || !isPlayerPlaying) {
          try {
            ytPlayer.pauseVideo();
            ytPlayer.setVolume(state.musicVolume);
          } catch {
            // ignore
          }
          return;
        }

        const startVol = state.musicVolume;
        const steps = 12;
        const stepMs = 200; // ~2.4s fade out
        let currentStep = 0;

        fadeInterval = setInterval(() => {
          currentStep += 1;
          const nextVol = Math.max(0, Math.round(startVol * (1 - currentStep / steps)));
          try {
            ytPlayer.setVolume(nextVol);
          } catch {
            clearFadeInterval();
            return;
          }
          if (currentStep >= steps) {
            clearFadeInterval();
            try {
              ytPlayer.pauseVideo();
              ytPlayer.setVolume(startVol);
            } catch {
              // ignore
            }
          }
        }, stepMs);
      }

      // Settings modal helpers
      function openSettings() {
        focusMinutesInput.value = String(state.durations.focus);
        shortBreakMinutesInput.value = String(state.durations.shortBreak);
        longBreakMinutesInput.value = String(state.durations.longBreak);
        longBreakIntervalInput.value = String(state.longBreakInterval);
        dailyGoalInput.value = String(state.dailyGoal || 4);
        alertSoundSelect.value = state.alertSound;
        alertVolumeSlider.value = String(state.alertVolume);
        alertVolumeValue.textContent = `${state.alertVolume}%`;
        autoStartNextToggle.checked = Boolean(state.autoStartNext);
        browserNotifyToggle.checked = Boolean(state.browserNotify);
        resetConfirmArmed = false;
        resetStatsBtn.textContent = 'リセット';
        settingsModal.classList.remove('hidden');
        settingsModal.classList.add('flex');
      }

      function closeSettings() {
        settingsModal.classList.add('hidden');
        settingsModal.classList.remove('flex');
      }

      function saveSettings() {
        const focusM = Math.max(1, Math.min(120, Number(focusMinutesInput.value) || 25));
        const shortM = Math.max(1, Math.min(60, Number(shortBreakMinutesInput.value) || 5));
        const longM = Math.max(1, Math.min(60, Number(longBreakMinutesInput.value) || 15));
        const interval = Math.max(2, Math.min(10, Number(longBreakIntervalInput.value) || 4));
        const dailyGoal = Math.max(1, Math.min(20, Number(dailyGoalInput.value) || 4));

        const durationChanged =
          focusM !== state.durations.focus ||
          shortM !== state.durations.shortBreak ||
          longM !== state.durations.longBreak;

        state.durations = { focus: focusM, shortBreak: shortM, longBreak: longM };
        state.longBreakInterval = interval;
        state.dailyGoal = dailyGoal;
        state.alertSound = alertSoundSelect.value;
        state.alertVolume = Math.max(0, Math.min(100, Number(alertVolumeSlider.value) || 0));
        state.autoStartNext = autoStartNextToggle.checked;
        state.browserNotify = browserNotifyToggle.checked;
        saveState();

        if (!isRunning && durationChanged) {
          totalSeconds = state.durations[currentMode] * 60;
          remainingSeconds = totalSeconds;
        }
        renderTimerUI();
        closeSettings();
        showToast('設定を保存しました');
      }

      // Bind events
      themeToggleBtn.addEventListener('click', toggleTheme);
      startPauseBtn.addEventListener('click', () => (isRunning ? pauseTimer() : startTimer()));
      resetBtn.addEventListener('click', () => {
        resetTimer();
        showToast('タイマーをリセットしました');
      });
      skipBtn.addEventListener('click', skipMode);

      modeTabs.forEach((tab) => {
        tab.addEventListener('click', () => {
          const targetMode = tab.dataset.mode;
          if (targetMode && targetMode !== currentMode) {
            switchMode(targetMode, false);
          }
        });
      });

      currentTaskInput.addEventListener('input', (e) => {
        state.currentTask = e.target.value;
        saveState();
      });

      openCollectionBtn.addEventListener('click', openCollectionModal);
      viewTodayBonusBtn.addEventListener('click', openCollectionModal);
      closeCollectionBtn.addEventListener('click', closeCollectionModal);
      collectionModal.addEventListener('click', (e) => {
        if (e.target === collectionModal) closeCollectionModal();
      });
      rarityFilterBtns.forEach((btn) => {
        btn.addEventListener('click', () => {
          activeRarityFilter = btn.dataset.rarityFilter || 'ALL';
          renderCollectionModal();
        });
      });
      bonusCloseBtn.addEventListener('click', closeBonusModal);
      bonusOpenCollectionBtn.addEventListener('click', () => {
        closeBonusModal();
        openCollectionModal();
      });
      bonusModal.addEventListener('click', (e) => {
        if (e.target === bonusModal) closeBonusModal();
      });
      openSettingsBtn.addEventListener('click', openSettings);
      closeSettingsBtn.addEventListener('click', closeSettings);
      saveSettingsBtn.addEventListener('click', saveSettings);
      settingsModal.addEventListener('click', (e) => {
        if (e.target === settingsModal) closeSettings();
      });

      alertVolumeSlider.addEventListener('input', (e) => {
        alertVolumeValue.textContent = `${e.target.value}%`;
      });

      testSoundBtn.addEventListener('click', () => {
        const previewSound = alertSoundSelect.value;
        const previewVol = Number(alertVolumeSlider.value) || 0;
        if (previewSound === 'mute') {
          showToast('ミュートが選択されています');
          return;
        }
        playAlertSound(previewSound, previewVol);
      });

      browserNotifyToggle.addEventListener('change', (e) => {
        if (!e.target.checked) return;
        if (!('Notification' in window)) {
          e.target.checked = false;
          showToast('このブラウザでは通知機能が利用できません');
          return;
        }
        if (Notification.permission === 'default') {
          Notification.requestPermission().then((perm) => {
            if (perm !== 'granted') {
              e.target.checked = false;
              showToast('通知の許可が得られませんでした');
            }
          }).catch(() => {
            e.target.checked = false;
          });
        } else if (Notification.permission === 'denied') {
          e.target.checked = false;
          showToast('ブラウザ設定で通知がブロックされています');
        }
      });

      resetStatsBtn.addEventListener('click', () => {
        if (!resetConfirmArmed) {
          resetConfirmArmed = true;
          resetStatsBtn.textContent = '本当にリセットする';
          return;
        }
        state.todayCompleted = 0;
        state.cycleCompleted = 0;
        saveState();
        renderTimerUI();
        resetConfirmArmed = false;
        resetStatsBtn.textContent = 'リセット';
        showToast('今日の記録をリセットしました');
      });

      // Music events
      youtubeForm.addEventListener('submit', (e) => {
        e.preventDefault();
        const rawUrl = youtubeUrlInput.value.trim();
        const parsed = parseYouTubeUrl(rawUrl);
        if (!parsed) {
          setMusicNotice('有効なYouTubeまたはYouTube MusicのURL（動画・プレイリスト）を入力してください。');
          return;
        }
        state.youtubeUrl = rawUrl;
        saveState();
        pendingMedia = parsed;
        setPlayerStatus('読込中...', 'bg-amber-500');
        ensureYouTubeApi();
      });

      sourceTabs.forEach((tab) => {
        tab.addEventListener('click', () => {
          const nextSource = tab.dataset.source;
          if (!nextSource || nextSource === state.musicSource) return;
          pauseMusic(false);
          state.musicSource = nextSource;
          saveState();
          applySourceTabUI();
        });
      });

      localAudioInput.addEventListener('change', (e) => {
        const file = e.target.files && e.target.files[0];
        if (!file) return;
        if (localObjectUrl) URL.revokeObjectURL(localObjectUrl);
        localObjectUrl = URL.createObjectURL(file);
        localAudioEl.src = localObjectUrl;
        localAudioEl.loop = localLoopToggle.checked;
        localAudioEl.volume = Math.max(0, Math.min(1, state.musicVolume / 100));
        localAudioEl.classList.remove('hidden');
        localAudioName.textContent = file.name;
        hasLocalAudio = true;
        setPlayerStatus('準備完了', 'bg-emerald-500');
        updateMusicPlayButton();
        showToast('音源ファイルを読み込みました');
      });

      localLoopToggle.addEventListener('change', (e) => {
        localAudioEl.loop = e.target.checked;
      });

      localAudioEl.addEventListener('play', () => {
        isLocalPlaying = true;
        if (state.musicSource === 'local') setPlayerStatus('再生中', 'bg-emerald-500');
        updateMusicPlayButton();
      });

      localAudioEl.addEventListener('pause', () => {
        isLocalPlaying = false;
        if (state.musicSource === 'local' && hasLocalAudio) setPlayerStatus('一時停止中', 'bg-amber-500');
        updateMusicPlayButton();
      });

      localAudioEl.addEventListener('ended', () => {
        isLocalPlaying = false;
        if (state.musicSource === 'local') setPlayerStatus('再生終了', 'bg-zinc-400');
        updateMusicPlayButton();
      });

      musicPlayPauseBtn.addEventListener('click', () => {
        if (!isCurrentSourceReady()) return;
        if (isCurrentSourcePlaying()) {
          pauseMusic(false);
        } else {
          playMusic();
        }
      });

      musicVolumeSlider.addEventListener('input', (e) => {
        const vol = Number(e.target.value);
        state.musicVolume = vol;
        musicVolumeValue.textContent = `${vol}%`;
        saveState();
        if (!fadeInterval) {
          localAudioEl.volume = Math.max(0, Math.min(1, vol / 100));
          if (spotifySdkPlayer && spotifySdkDeviceId) {
            spotifySdkPlayer.setVolume(Math.max(0, Math.min(1, vol / 100))).catch(() => {});
          }
          if (ytPlayer && hasLoadedMedia) {
            try {
              ytPlayer.setVolume(vol);
            } catch {
              // ignore
            }
          }
        }
      });

      autoPlayToggle.addEventListener('change', (e) => {
        state.autoPlayMusic = e.target.checked;
        saveState();
      });

      fadeOutToggle.addEventListener('change', (e) => {
        state.fadeOutMusic = e.target.checked;
        saveState();
      });

      // Keyboard shortcut
      document.addEventListener('keydown', (e) => {
        const tag = (e.target && e.target.tagName) || '';
        if (tag === 'INPUT' || tag === 'TEXTAREA' || tag === 'SELECT') return;
        if (e.code === 'Space' && settingsModal.classList.contains('hidden') && collectionModal.classList.contains('hidden') && bonusModal.classList.contains('hidden')) {
          e.preventDefault();
          isRunning ? pauseTimer() : startTimer();
        } else if (e.code === 'Escape') {
          if (!settingsModal.classList.contains('hidden')) closeSettings();
          if (!collectionModal.classList.contains('hidden')) closeCollectionModal();
          if (!bonusModal.classList.contains('hidden')) closeBonusModal();
        }
      });

      // Initial hydrate
      currentTaskInput.value = state.currentTask || '';
      youtubeUrlInput.value = state.youtubeUrl || '';
      musicVolumeSlider.value = String(state.musicVolume);
      musicVolumeValue.textContent = `${state.musicVolume}%`;
      autoPlayToggle.checked = Boolean(state.autoPlayMusic);
      fadeOutToggle.checked = Boolean(state.fadeOutMusic);
      applyTheme();
      renderTimerUI();
      applySourceTabUI();
      refreshIcons();

      updateSpotifyAuthUI();
      handleSpotifyCallbackIfPresent();
      if (spotifyTokens) {
        initSpotifySdk();
        fetchSpotifyPlaybackState(false);
      }

      if (state.musicSource === 'youtube' && state.youtubeUrl) {
        const savedMedia = parseYouTubeUrl(state.youtubeUrl);
        if (savedMedia) {
          pendingMedia = savedMedia;
          setPlayerStatus('読込中...', 'bg-amber-500');
          ensureYouTubeApi();
        }
      }
    })();
  </script>
</body>
</html>
