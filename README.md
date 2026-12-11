
<!DOCTYPE html>
<html lang="ja" class="scroll-smooth">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ふなばし日和 | 千葉県船橋市の魅力・おすすめスポット紹介</title>
  <meta name="description" content="都心への抜群のアクセスと豊かな自然、歴史、グルメが揃う千葉県船橋市のいいところ・おすすめ観光スポットを紹介するガイドサイトです。">
  
  <!-- Tailwind CSS (CDN経由で読み込み・ビルド不要でGitHub Pagesですぐ動作します) -->
  <script src="https://cdn.tailwindcss.com"></script>
  
  <!-- Google Fonts: 日本語が美しく読みやすい Noto Sans JP と Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&family=Noto+Sans+JP:wght@400;500;700;900&display=swap" rel="stylesheet">

  <!-- Tailwind カスタム設定 -->
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Noto Sans JP"', '"Inter"', 'sans-serif'],
          },
          colors: {
            funabashi: {
              blue: '#0284c7',     // 東京湾・海をイメージした爽やかなブルー
              light: '#e0f2fe',    // 淡いスカイブルー
              green: '#16a34a',    // アンデルセン公園や小松菜のグリーン
              amber: '#d97706',    // 船橋の梨や歴史の温かみ
              dark: '#0f172a',     // 視認性の高いダークネイビー
            }
          }
        }
      }
    }
  </script>

  <style>
    /* カスタムアニメーション・スクロールバー微調整 */
    @keyframes floatSlow {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-6px); }
    }
    .animate-float {
      animation: floatSlow 4s ease-in-out infinite;
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 font-sans antialiased selection:bg-sky-200 selection:text-sky-900">

  <!-- =====================================================================
       ヘッダーナビゲーション（追従型・レスポンシブ対応）
  ====================================================================== -->
  <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-200/80 shadow-sm">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex justify-between items-center h-16">
        
        <!-- サイトロゴ -->
        <a href="#" class="flex items-center gap-2.5 group">
          <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-sky-500 to-emerald-500 flex items-center justify-center text-white shadow-sm group-hover:scale-105 transition-transform">
            <!-- 波と葉っぱをモチーフにしたオリジナルSVGアイコン -->
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 15c2.483 0 4.345-1.5 6-3 1.655 1.5 3.517 3 6 3s4.345-1.5 6-3M3 19c2.483 0 4.345-1.5 6-3 1.655 1.5 3.517 3 6 3s4.345-1.5 6-3M12 3c-2.5 2.5-3 5.5-1 8 2.5-1 4.5-3.5 4-6.5-1-1-2-1.5-3-1.5z"/>
            </svg>
          </div>
          <div>
            <span class="font-bold text-lg tracking-tight text-slate-900">ふなばし日和</span>
            <span class="hidden sm:inline-block text-xs text-slate-500 ml-2">Funabashi City Guide</span>
          </div>
        </a>

        <!-- デスクトップ用ナビゲーションリンク -->
        <nav class="hidden md:flex items-center gap-7 text-sm font-medium text-slate-600">
          <a href="#merits" class="hover:text-sky-600 transition-colors">船橋のいいところ</a>
          <a href="#spots" class="hover:text-sky-600 transition-colors">おすすめスポット</a>
          <a href="#gourmet" class="hover:text-sky-600 transition-colors">ご当地グルメ</a>
          <a href="#courses" class="hover:text-sky-600 transition-colors">モデルコース</a>
        </nav>

        <!-- アクションボタン（マイプラン確認 ＆ モバイルメニュー開閉） -->
        <div class="flex items-center gap-2">
          <button id="open-plan-btn" type="button" class="relative inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-sky-50 hover:bg-sky-100 text-sky-700 font-semibold text-sm transition-colors border border-sky-200/70">
            <svg class="w-4 h-4 text-sky-600" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"/>
            </svg>
            <span>行きたいリスト</span>
            <span id="plan-count-badge" class="inline-flex items-center justify-center px-1.5 py-0.5 text-xs font-bold leading-none text-white bg-sky-600 rounded-full">0</span>
          </button>

          <!-- モバイル用ハンバーガーボタン -->
          <button id="mobile-menu-btn" type="button" aria-label="メニューを開く" class="md:hidden p-2 rounded-xl text-slate-600 hover:bg-slate-100">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- モバイル用ドロップダウンメニュー -->
    <div id="mobile-menu" class="hidden md:hidden bg-white border-t border-slate-100 px-4 pt-2 pb-4 space-y-1 shadow-lg">
      <a href="#merits" class="mobile-nav-link block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-sky-50 hover:text-sky-700">船橋のいいところ</a>
      <a href="#spots" class="mobile-nav-link block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-sky-50 hover:text-sky-700">おすすめスポット</a>
      <a href="#gourmet" class="mobile-nav-link block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-sky-50 hover:text-sky-700">ご当地グルメ</a>
      <a href="#courses" class="mobile-nav-link block px-3 py-2.5 rounded-lg text-base font-medium text-slate-700 hover:bg-sky-50 hover:text-sky-700">モデルコース</a>
    </div>
  </header>

  <!-- =====================================================================
       メインビジュアル（ヒーローセクション）
  ====================================================================== -->
  <section class="relative overflow-hidden bg-gradient-to-br from-sky-600 via-sky-500 to-emerald-500 text-white">
    <!-- 背景の装飾SVGパターン -->
    <div class="absolute inset-0 opacity-15 pointer-events-none">
      <svg class="w-full h-full" viewBox="0 0 1440 560" fill="none" preserveAspectRatio="none">
        <circle cx="200" cy="120" r="240" fill="white"/>
        <circle cx="1240" cy="420" r="320" fill="white"/>
        <path d="M0 440C320 380 480 520 800 460C1120 400 1280 480 1440 430V560H0V440Z" fill="white"/>
      </svg>
    </div>

    <div class="relative max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-16 sm:py-24 lg:py-28">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-center">
        
        <!-- キャッチコピー＆説明 -->
        <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
          <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white/20 backdrop-blur-sm text-sm font-medium">
            <span>🌊 千葉県船橋市 魅力発見ガイド</span>
          </div>
          <h1 class="text-3xl sm:text-4xl lg:text-5xl font-black tracking-tight leading-tight">
            都心へ25分。<br>
            海と緑と賑わいが交差する<br class="hidden sm:inline">「ちょうどいい」街、船橋。
          </h1>
          <p class="text-base sm:text-lg text-sky-50 leading-relaxed max-w-2xl mx-auto lg:mx-0">
            日本有数の大型公園やショッピングモール、江戸前の恵みを感じる干潟、そして歴史ある神社仏閣まで。休日の散策にも、暮らしの拠点にもぴったりな船橋市の魅力をご紹介します。
          </p>
          <div class="flex flex-wrap justify-center lg:justify-start gap-3 pt-2">
            <a href="#spots" class="px-6 py-3.5 rounded-xl bg-white text-sky-700 font-bold shadow-lg hover:bg-sky-50 hover:-translate-y-0.5 transition-all">
              おすすめスポットを探す
            </a>
            <a href="#merits" class="px-6 py-3.5 rounded-xl bg-sky-700/40 hover:bg-sky-700/60 text-white font-semibold border border-white/30 backdrop-blur-sm transition-all">
              船橋の3つの魅力を見る
            </a>
          </div>
        </div>

        <!-- 船橋市のクイックデータカード -->
        <div class="lg:col-span-5">
          <div class="bg-white/95 backdrop-blur-md text-slate-800 rounded-3xl p-6 sm:p-7 shadow-2xl border border-white/50 animate-float">
            <h2 class="text-sm font-bold uppercase tracking-wider text-sky-600 mb-4 flex items-center gap-2">
              <span class="w-2 h-2 rounded-full bg-sky-500"></span>
              データで見る船橋市の魅力
            </h2>
            <div class="space-y-4">
              <div class="flex items-center justify-between p-3.5 rounded-2xl bg-slate-50 border border-slate-100">
                <div>
                  <p class="text-xs text-slate-500 font-medium">東京駅までの最短アクセス</p>
                  <p class="text-lg font-bold text-slate-900">JR総武線快速で約25分</p>
                </div>
                <span class="text-2xl">🚃</span>
              </div>
              <div class="flex items-center justify-between p-3.5 rounded-2xl bg-slate-50 border border-slate-100">
                <div>
                  <p class="text-xs text-slate-500 font-medium">市内を走る鉄道路線数</p>
                  <p class="text-lg font-bold text-slate-900">9路線・35駅が利用可能</p>
                </div>
                <span class="text-2xl">🗺️</span>
              </div>
              <div class="flex items-center justify-between p-3.5 rounded-2xl bg-slate-50 border border-slate-100">
                <div>
                  <p class="text-xs text-slate-500 font-medium">中核市としてのスケール</p>
                  <p class="text-lg font-bold text-slate-900">人口約65万人・千葉県第2位</p>
                </div>
                <span class="text-2xl">🏙️</span>
              </div>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- =====================================================================
       セクション1：船橋市のいいところ（3つの魅力）
  ====================================================================== -->
  <section id="merits" class="py-16 sm:py-24 max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="text-center max-w-2xl mx-auto mb-12">
      <span class="text-xs font-bold tracking-widest uppercase text-sky-600">WHY FUNABASHI?</span>
      <h2 class="mt-2 text-2xl sm:text-3xl font-extrabold text-slate-900">船橋市のここがいい！3つのポイント</h2>
      <p class="mt-3 text-slate-600 text-sm sm:text-base">
        観光客にも住民にも愛される理由は、都市機能と自然環境の絶妙なバランスにあります。
      </p>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-3 gap-6 lg:gap-8">
      <!-- 魅力1 -->
      <div class="bg-white rounded-3xl p-7 shadow-sm border border-slate-200/70 hover:shadow-md transition-shadow">
        <div class="w-12 h-12 rounded-2xl bg-sky-100 text-sky-600 flex items-center justify-center text-2xl mb-5">
          🚆
        </div>
        <h3 class="text-lg font-bold text-slate-900 mb-2.5">1. 圧倒的な交通アクセスと利便性</h3>
        <p class="text-slate-600 text-sm leading-relaxed">
          JR総武線・京成本線・東武アーバンパークライン・東京メトロ東西線直通・JR武蔵野線など多彩な路線が集結。都心へも成田・羽田空港へもスムーズにアクセスでき、駅前には百貨店や商店街が充実しています。
        </p>
      </div>

      <!-- 魅力2 -->
      <div class="bg-white rounded-3xl p-7 shadow-sm border border-slate-200/70 hover:shadow-md transition-shadow">
        <div class="w-12 h-12 rounded-2xl bg-emerald-100 text-emerald-600 flex items-center justify-center text-2xl mb-5">
          🌿
        </div>
        <h3 class="text-lg font-bold text-slate-900 mb-2.5">2. 海辺の干潟から緑豊かな大公園まで</h3>
        <p class="text-slate-600 text-sm leading-relaxed">
          南部には東京湾の貴重な干潟「三番瀬」が広がり、北部には緑と花に囲まれた「ふなばしアンデルセン公園」や梨園が点在。都会のすぐそばで四季折々の自然体験ができるのが大きな魅力です。
        </p>
      </div>

      <!-- 魅力3 -->
      <div class="bg-white rounded-3xl p-7 shadow-sm border border-slate-200/70 hover:shadow-md transition-shadow">
        <div class="w-12 h-12 rounded-2xl bg-amber-100 text-amber-600 flex items-center justify-center text-2xl mb-5">
          ⛩️
        </div>
        <h3 class="text-lg font-bold text-slate-900 mb-2.5">3. 宿場町の歴史と活気あるグルメ文化</h3>
        <p class="text-slate-600 text-sm leading-relaxed">
          古くから成田街道の宿場町・漁師町として栄えた歴史を持ち、船橋大神宮や中山法華経寺などの名所が点在。新鮮な海の幸やブランド野菜「小松菜」、ご当地ラーメンなど食の楽しみも尽きません。
        </p>
      </div>
    </div>
  </section>

  <!-- =====================================================================
       セクション2：おすすめスポット紹介（カテゴリーフィルター＆検索付き）
  ====================================================================== -->
  <section id="spots" class="py-16 sm:py-24 bg-white border-y border-slate-200/70">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
      
      <!-- セクション見出し -->
      <div class="text-center max-w-2xl mx-auto mb-10">
        <span class="text-xs font-bold tracking-widest uppercase text-emerald-600">RECOMMENDED SPOTS</span>
        <h2 class="mt-2 text-2xl sm:text-3xl font-extrabold text-slate-900">船橋のおすすめ観光・お出かけスポット</h2>
        <p class="mt-3 text-slate-600 text-sm sm:text-base">
          カテゴリーで絞り込んだり、気になるスポットを「行きたいリスト」に保存できます。
        </p>
      </div>

      <!-- フィルター＆検索バー -->
      <div class="flex flex-col sm:flex-row justify-between items-center gap-4 mb-8">
        <!-- カテゴリーボタン -->
        <div id="category-filters" class="flex flex-wrap justify-center gap-2">
          <button type="button" data-category="all" class="filter-btn active px-4 py-2 rounded-xl text-sm font-semibold bg-sky-600 text-white shadow-sm transition-all">
            すべて
          </button>
          <button type="button" data-category="nature" class="filter-btn px-4 py-2 rounded-xl text-sm font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition-all">
            自然・公園
          </button>
          <button type="button" data-category="leisure" class="filter-btn px-4 py-2 rounded-xl text-sm font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition-all">
            ショッピング・レジャー
          </button>
          <button type="button" data-category="history" class="filter-btn px-4 py-2 rounded-xl text-sm font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition-all">
            歴史・文化
          </button>
        </div>

        <!-- キーワード検索 -->
        <div class="relative w-full sm:w-64">
          <input id="spot-search" type="text" placeholder="スポット名・特徴で検索..." class="w-full pl-9 pr-4 py-2 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-sky-500 focus:border-sky-500">
          <svg class="w-4 h-4 text-slate-400 absolute left-3 top-1/2 -translate-y-1/2" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M17 11a6 6 0 11-12 0 6 6 0 0112 0z"/>
          </svg>
        </div>
      </div>

      <!-- スポットカード一覧コンテナ（JavaScriptで動的に描画） -->
      <div id="spots-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 lg:gap-8">
        <!-- JSによってカードが挿入されます -->
      </div>

      <!-- 検索結果ゼロ時のメッセージ -->
      <div id="no-spots-msg" class="hidden text-center py-12 bg-slate-50 rounded-3xl border border-slate-200/60">
        <p class="text-slate-500 font-medium">条件に一致するスポットが見つかりませんでした。</p>
        <button id="reset-filter-btn" type="button" class="mt-3 px-4 py-2 rounded-xl bg-sky-600 text-white text-sm font-semibold hover:bg-sky-700">
          条件をリセットする
        </button>
      </div>

    </div>
  </section>

  <!-- =====================================================================
       セクション3：船橋のご当地グルメ＆特産品
  ====================================================================== -->
  <section id="gourmet" class="py-16 sm:py-24 max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="text-center max-w-2xl mx-auto mb-12">
      <span class="text-xs font-bold tracking-widest uppercase text-amber-600">LOCAL GOURMET & SPECIALTIES</span>
      <h2 class="mt-2 text-2xl sm:text-3xl font-extrabold text-slate-900">味わいたい！船橋のグルメ＆特産品</h2>
      <p class="mt-3 text-slate-600 text-sm sm:text-base">
        海と畑の両方に恵まれた船橋ならではの美味しい名物をピックアップしました。
      </p>
    </div>

    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
      <!-- グルメ1 -->
      <div class="bg-white rounded-3xl p-6 shadow-sm border border-slate-200/70 flex flex-col justify-between">
        <div>
          <div class="w-12 h-12 rounded-2xl bg-amber-50 text-2xl flex items-center justify-center mb-4">🍜</div>
          <span class="inline-block px-2.5 py-0.5 rounded-full text-xs font-semibold bg-amber-100 text-amber-800 mb-2">ご当地グルメ</span>
          <h3 class="text-lg font-bold text-slate-900 mb-2">船橋ソースラーメン</h3>
          <p class="text-slate-600 text-sm leading-relaxed">
            戦後から船橋駅周辺で親しまれてきたソウルフード。ウスターソースベースの香ばしくスパイシーなスープがクセになる一杯です。
          </p>
        </div>
      </div>

      <!-- グルメ2 -->
      <div class="bg-white rounded-3xl p-6 shadow-sm border border-slate-200/70 flex flex-col justify-between">
        <div>
          <div class="w-12 h-12 rounded-2xl bg-sky-50 text-2xl flex items-center justify-center mb-4">🐚</div>
          <span class="inline-block px-2.5 py-0.5 rounded-full text-xs font-semibold bg-sky-100 text-sky-800 mb-2">江戸前の海の幸</span>
          <h3 class="text-lg font-bold text-slate-900 mb-2">ホンビノス貝</h3>
          <p class="text-slate-600 text-sm leading-relaxed">
            船橋漁港で水揚げされる大粒の白ハマグリ。プリッとした食感と濃厚な出汁が特徴で、浜焼きやクラムチャウダー、酒蒸しに最適！
          </p>
        </div>
      </div>

      <!-- グルメ3 -->
      <div class="bg-white rounded-3xl p-6 shadow-sm border border-slate-200/70 flex flex-col justify-between">
        <div>
          <div class="w-12 h-12 rounded-2xl bg-emerald-50 text-2xl flex items-center justify-center mb-4">🥬</div>
          <span class="inline-block px-2.5 py-0.5 rounded-full text-xs font-semibold bg-emerald-100 text-emerald-800 mb-2">ブランド野菜</span>
          <h3 class="text-lg font-bold text-slate-900 mb-2">船橋産の小松菜</h3>
          <p class="text-slate-600 text-sm leading-relaxed">
            関東有数の産地として知られる船橋の小松菜。栄養価が高く、市内では小松菜を使ったハイボールやスイーツ、餃子なども人気です。
          </p>
        </div>
      </div>

      <!-- グルメ4 -->
      <div class="bg-white rounded-3xl p-6 shadow-sm border border-slate-200/70 flex flex-col justify-between">
        <div>
          <div class="w-12 h-12 rounded-2xl bg-yellow-50 text-2xl flex items-center justify-center mb-4">🍐</div>
          <span class="inline-block px-2.5 py-0.5 rounded-full text-xs font-semibold bg-yellow-100 text-yellow-800 mb-2">地域団体商標</span>
          <h3 class="text-lg font-bold text-slate-900 mb-2">船橋のなし</h3>
          <p class="text-slate-600 text-sm leading-relaxed">
            明治時代から続く伝統の果樹栽培。夏から秋にかけて「幸水」「豊水」「新高」など、シャキッと甘くみずみずしい梨が直売所に並びます。
          </p>
        </div>
      </div>
    </div>
  </section>

  <!-- =====================================================================
       セクション4：おすすめ1日モデルコース（タブ切り替え式）
  ====================================================================== -->
  <section id="courses" class="py-16 sm:py-24 bg-slate-900 text-white">
    <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center max-w-2xl mx-auto mb-10">
        <span class="text-xs font-bold tracking-widest uppercase text-sky-400">MODEL COURSES</span>
        <h2 class="mt-2 text-2xl sm:text-3xl font-extrabold">テーマ別・船橋満喫1日モデルコース</h2>
        <p class="mt-3 text-slate-300 text-sm sm:text-base">
          誰と訪れるかに合わせて選べる3つのモデルプランをご提案します。
        </p>
      </div>

      <!-- コース選択タブ -->
      <div class="flex flex-wrap justify-center gap-2.5 mb-8">
        <button type="button" data-course="family" class="course-tab-btn px-5 py-2.5 rounded-xl text-sm font-bold bg-sky-500 text-white shadow-md transition-all">
          👨‍👩‍👧‍👦 ファミリーで一日満喫コース
        </button>
        <button type="button" data-course="history" class="course-tab-btn px-5 py-2.5 rounded-xl text-sm font-bold bg-slate-800 text-slate-300 hover:bg-slate-700 transition-all">
          ⛩️ 歴史と下町グルメ散策コース
        </button>
        <button type="button" data-course="bay" class="course-tab-btn px-5 py-2.5 rounded-xl text-sm font-bold bg-slate-800 text-slate-300 hover:bg-slate-700 transition-all">
          🌊 海辺の絶景＆ショッピングコース
        </button>
      </div>

      <!-- コースタイムライン表示エリア -->
      <div id="course-content" class="bg-slate-800/80 border border-slate-700 rounded-3xl p-6 sm:p-8 shadow-xl">
        <!-- JSでタイムラインが描画されます -->
      </div>
    </div>
  </section>

  <!-- =====================================================================
       フッター
  ====================================================================== -->
  <footer class="bg-slate-950 text-slate-400 py-12 border-t border-slate-800">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row justify-between items-center gap-6">
      <div class="text-center sm:text-left">
        <p class="text-white font-bold text-lg">ふなばし日和</p>
        <p class="text-xs mt-1 text-slate-400">千葉県船橋市の魅力・スポットを紹介するオープンソース風ガイドページ</p>
      </div>
      <div class="flex flex-wrap justify-center gap-6 text-sm">
        <a href="#merits" class="hover:text-white transition-colors">船橋のいいところ</a>
        <a href="#spots" class="hover:text-white transition-colors">スポット一覧</a>
        <a href="#gourmet" class="hover:text-white transition-colors">ご当地グルメ</a>
        <a href="#" class="hover:text-white transition-colors">トップへ戻る ↑</a>
      </div>
    </div>
  </footer>

  <!-- =====================================================================
       モーダル1：スポット詳細モーダル
  ====================================================================== -->
  <div id="spot-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/60 backdrop-blur-sm">
    <div class="bg-white rounded-3xl max-w-lg w-full overflow-hidden shadow-2xl border border-slate-200 animate-fadeIn">
      <div id="modal-banner" class="h-44 relative flex items-center justify-center">
        <!-- SVGイラストが挿入されます -->
        <button id="close-spot-modal" type="button" aria-label="閉じる" class="absolute top-3 right-3 w-9 h-9 rounded-full bg-white/90 text-slate-700 hover:bg-white flex items-center justify-center shadow-md font-bold">
          ✕
        </button>
      </div>
      <div class="p-6 sm:p-7 space-y-4">
        <div class="flex items-center justify-between gap-2">
          <span id="modal-category" class="px-3 py-1 rounded-full text-xs font-bold bg-sky-100 text-sky-700">カテゴリー</span>
          <span id="modal-area" class="text-xs font-medium text-slate-500">📍 エリア</span>
        </div>
        <h3 id="modal-title" class="text-2xl font-extrabold text-slate-900">スポット名</h3>
        <p id="modal-desc" class="text-sm text-slate-600 leading-relaxed">詳細説明</p>
        
        <div class="bg-slate-50 rounded-2xl p-4 space-y-2 border border-slate-100 text-xs sm:text-sm">
          <div class="flex gap-2">
            <span class="font-bold text-slate-700 shrink-0">🚃 アクセス：</span>
            <span id="modal-access" class="text-slate-600">アクセス情報</span>
          </div>
          <div class="flex gap-2">
            <span class="font-bold text-slate-700 shrink-0">✨ 見どころ：</span>
            <span id="modal-highlight" class="text-slate-600">おすすめポイント</span>
          </div>
        </div>

        <div class="pt-2 flex flex-col sm:flex-row gap-2.5">
          <button id="modal-fav-btn" type="button" class="flex-1 py-3 px-4 rounded-xl bg-sky-600 hover:bg-sky-700 text-white font-bold text-sm transition-colors">
            ♥ 行きたいリストに追加
          </button>
          <a id="modal-map-link" href="#" target="_blank" rel="noopener noreferrer" class="py-3 px-4 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold text-sm text-center transition-colors">
            Googleマップで開く ↗
          </a>
        </div>
      </div>
    </div>
  </div>

  <!-- =====================================================================
       モーダル2：行きたいリスト（マイお出かけプラン）
  ====================================================================== -->
  <div id="plan-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/60 backdrop-blur-sm">
    <div class="bg-white rounded-3xl max-w-md w-full overflow-hidden shadow-2xl border border-slate-200">
      <div class="p-6 border-b border-slate-100 flex justify-between items-center">
        <div>
          <h3 class="text-lg font-extrabold text-slate-900">♥ 船橋 行きたいリスト</h3>
          <p class="text-xs text-slate-500 mt-0.5">気になるスポットをまとめてメモとしてコピーできます</p>
        </div>
        <button id="close-plan-modal" type="button" aria-label="閉じる" class="w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-600 flex items-center justify-center font-bold">
          ✕
        </button>
      </div>
      
      <div id="plan-list-container" class="p-6 max-h-80 overflow-y-auto space-y-3">
        <!-- 保存済みスポットがここに表示されます -->
      </div>

      <div class="p-5 bg-slate-50 border-t border-slate-100 flex flex-col sm:flex-row gap-2">
        <button id="copy-plan-btn" type="button" class="flex-1 py-2.5 px-4 rounded-xl bg-sky-600 hover:bg-sky-700 text-white font-bold text-sm transition-colors">
          📋 リストをテキストコピー
        </button>
        <button id="clear-plan-btn" type="button" class="py-2.5 px-4 rounded-xl bg-white border border-slate-200 hover:bg-rose-50 hover:text-rose-600 text-slate-600 font-semibold text-sm transition-colors">
          すべて削除
        </button>
      </div>
    </div>
  </div>

  <!-- =====================================================================
       トースト通知（alertの代わりに使用するやさしい通知UI）
  ====================================================================== -->
  <div id="toast" class="fixed bottom-5 right-5 z-50 pointer-events-none opacity-0 translate-y-3 transition-all duration-300">
    <div class="bg-slate-900 text-white text-sm font-medium px-4 py-3 rounded-2xl shadow-xl flex items-center gap-2 border border-slate-700">
      <span id="toast-icon">✅</span>
      <span id="toast-message">通知メッセージ</span>
    </div>
  </div>

  <!-- =====================================================================
       JavaScript：データ定義・フィルター・お気に入り機能・モーダル制御
  ====================================================================== -->
  <script>
    /**
     * 1. 船橋市のおすすめスポットデータ
     *    GitHubでフォーク・編集する際は、この配列にオブジェクトを追加するだけで
     *    新しいスポットカードが自動的に画面へ追加されます。
     */
    const SPOTS_DATA = [
      {
        id: 'andersen-park',
        name: 'ふなばしアンデルセン公園',
        category: 'nature',
        categoryLabel: '自然・公園',
        area: '船橋市金堀町',
        summary: 'デンマークの田園風景を再現した日本屈指の総合公園。シンボルである風車や四季の花々、本格アスレチックが大人気です。',
        access: '新京成線「三咲駅」からバス約15分、またはJR「船橋駅」からバス約40分',
        highlight: '高さ約16mの粉ひき風車、日本最大級のフィールドアスレチック、子ども美術館',
        tags: ['ファミリー', '花と緑', 'アスレチック'],
        bgGradient: 'from-emerald-400 to-teal-600',
        svgIcon: `
          <svg class="w-24 h-24 text-white/90" viewBox="0 0 100 100" fill="none" stroke="currentColor" stroke-width="2.5">
            <path d="M38 85L44 45H56L62 85H38Z" fill="currentColor" fill-opacity="0.2"/>
            <path d="M32 85H68"/>
            <circle cx="50" cy="42" r="4" fill="currentColor"/>
            <path d="M50 42L25 18M50 42L75 66M50 42L74 18M50 42L26 66" stroke-width="3" stroke-linecap="round"/>
            <circle cx="20" cy="80" r="5" fill="currentColor" fill-opacity="0.3"/>
            <circle cx="80" cy="80" r="6" fill="currentColor" fill-opacity="0.3"/>
          </svg>
        `
      },
      {
        id: 'lalaport-tokyobay',
        name: 'ららぽーとTOKYO-BAY',
        category: 'leisure',
        categoryLabel: 'ショッピング・レジャー',
        area: '船橋市浜町',
        summary: '約440店舗が集結する日本最大級の大型ショッピングセンター。ファッション、グルメ、映画館まで一日中楽しめます。',
        access: 'JR京葉線・武蔵野線「南船橋駅」徒歩5分 / 京成本線「船橋競馬場駅」徒歩10分',
        highlight: '多彩な専門店街、海風を感じるハーバー通り、家族で楽しめるイベント広場',
        tags: ['ショッピング', 'グルメ', '雨の日OK'],
        bgGradient: 'from-sky-400 to-indigo-600',
        svgIcon: `
          <svg class="w-24 h-24 text-white/90" viewBox="0 0 100 100" fill="none" stroke="currentColor" stroke-width="2.5">
            <rect x="20" y="32" width="60" height="50" rx="6" fill="currentColor" fill-opacity="0.2"/>
            <path d="M36 32V24C36 18.477 40.477 14 46 14H54C59.523 14 64 18.477 64 24V32"/>
            <path d="M35 48H65M35 62H55" stroke-linecap="round"/>
            <circle cx="72" cy="70" r="6" fill="currentColor" fill-opacity="0.4"/>
          </svg>
        `
      },
      {
        id: 'sanbanze-park',
        name: 'ふなばし三番瀬海浜公園',
        category: 'nature',
        categoryLabel: '自然・公園',
        area: '船橋市潮見町',
        summary: '東京湾に面した貴重な干潟が広がる海浜公園。春は潮干狩り、秋冬は渡り鳥の観察や東京湾越しの富士山が絶景です。',
        access: 'JR「船橋駅」・京葉線「二俣新町駅」から京成バスシステム「船橋海浜公園」下車すぐ',
        highlight: '首都圏屈指の潮干狩りスポット、学習館での自然体験、夕暮れの富士山ビュー',
        tags: ['海辺', '潮干狩り', '絶景'],
        bgGradient: 'from-cyan-400 to-blue-600',
        svgIcon: `
          <svg class="w-24 h-24 text-white/90" viewBox="0 0 100 100" fill="none" stroke="currentColor" stroke-width="2.5">
            <circle cx="70" cy="30" r="10" fill="currentColor" fill-opacity="0.3"/>
            <path d="M15 62C25 56 35 68 45 62C55 56 65 68 75 62C80 59 83 60 85 62" stroke-linecap="round"/>
            <path d="M15 74C25 68 35 80 45 74C55 68 65 80 75 74C80 71 83 72 85 74" stroke-linecap="round"/>
            <path d="M25 42C30 37 35 42 35 42C35 42 40 37 45 42" stroke-linecap="round"/>
          </svg>
        `
      },
      {
        id: 'funabashi-daijingu',
        name: '船橋大神宮（意富比神社）',
        category: 'history',
        categoryLabel: '歴史・文化',
        area: '船橋市宮本',
        summary: '1900年以上の歴史を誇る船橋の総鎮守。境内には明治時代に建てられた木造の「灯明台」があり、地域のシンボルとなっています。',
        access: '京成本線「大神宮下駅」徒歩3分 / JR「船橋駅」徒歩15分',
        highlight: '千葉県指定有形文化財「灯明台」、緑豊かな鎮守の森、初詣や例大祭の賑わい',
        tags: ['パワースポット', '文化財', '駅チカ'],
        bgGradient: 'from-amber-400 to-orange-600',
        svgIcon: `
          <svg class="w-24 h-24 text-white/90" viewBox="0 0 100 100" fill="none" stroke="currentColor" stroke-width="2.8">
            <path d="M18 28C35 33 65 33 82 28" stroke-linecap="round"/>
            <path d="M24 42H76" stroke-linecap="round"/>
            <path d="M34 31V82M66 31V82" stroke-linecap="round"/>
            <path d="M50 31V42"/>
          </svg>
        `
      },
      {
        id: 'hokekyoji-temple',
        name: '中山法華経寺',
        category: 'history',
        categoryLabel: '歴史・文化',
        area: '市川市中山（※船橋市境界隣接・下総中山エリア）',
        summary: 'JR下総中山駅や京成中山駅から参道が続く日蓮宗大本山。重要文化財の五重塔や祖師堂が佇み、門前町の散策も楽しめます。',
        access: 'JR総武線「下総中山駅」徒歩10分 / 京成本線「京成中山駅」徒歩5分',
        highlight: '朱色が美しい重要文化財の五重塔、四季の桜や紅葉、情緒ある参道グルメ',
        tags: ['五重塔', '門前町散歩', '歴史散策'],
        bgGradient: 'from-rose-400 to-red-600',
        svgIcon: `
          <svg class="w-24 h-24 text-white/90" viewBox="0 0 100 100" fill="none" stroke="currentColor" stroke-width="2.4">
            <path d="M50 15V24"/>
            <path d="M36 32L50 24L64 32H36Z" fill="currentColor" fill-opacity="0.25"/>
            <path d="M32 46L50 38L68 46H32Z" fill="currentColor" fill-opacity="0.25"/>
            <path d="M28 60L50 52L72 60H28Z" fill="currentColor" fill-opacity="0.25"/>
            <rect x="38" y="60" width="24" height="22" fill="currentColor" fill-opacity="0.2"/>
            <path d="M24 82H76" stroke-linecap="round"/>
          </svg>
        `
      },
      {
        id: 'funabashi-port-area',
        name: '船橋漁港・親水公園エリア',
        category: 'leisure',
        categoryLabel: 'ショッピング・レジャー',
        area: '船橋市湊町・浜町周辺',
        summary: '江戸前の豊かな漁場を抱える船橋漁港と海辺の散策エリア。朝市イベントや水辺の散歩道など、港町らしい開放感を味わえます。',
        access: 'JR「船橋駅」南口から徒歩約18分 / 京成本線「大神宮下駅」徒歩12分',
        highlight: '江戸前の漁港風景、海辺のランニング・散歩コース、新鮮な魚介グルメ',
        tags: ['港町散歩', '海の幸', 'ローカル体験'],
        bgGradient: 'from-blue-500 to-indigo-700',
        svgIcon: `
          <svg class="w-24 h-24 text-white/90" viewBox="0 0 100 100" fill="none" stroke="currentColor" stroke-width="2.5">
            <path d="M50 22V58"/>
            <path d="M50 22L72 46H50V22Z" fill="currentColor" fill-opacity="0.3"/>
            <path d="M22 58H78L70 72H30L22 58Z" fill="currentColor" fill-opacity="0.25"/>
            <path d="M16 80C28 75 38 85 50 80C62 75 72 85 84 80" stroke-linecap="round"/>
          </svg>
        `
      }
    ];

    /**
     * 2. モデルコースデータ
     */
    const COURSES_DATA = {
      family: {
        title: '👨‍👩‍👧‍👦 ファミリーで一日満喫コース',
        subtitle: '自然の中で思いっきり体を動かしたあと、大型モールで快適ディナー！',
        steps: [
          { time: '09:30', place: 'ふなばしアンデルセン公園', desc: '風車前で記念撮影＆フィールドアスレチックやボート池でアクティブに遊ぼう！' },
          { time: '12:30', place: '園内レストラン・芝生広場ランチ', desc: 'デンマーク風ソーセージや焼きたてパンでピクニック気分を満喫。' },
          { time: '15:30', place: 'ららぽーとTOKYO-BAYへ移動', desc: 'バスと電車で南船橋へ。お子様向けショップや雑貨店巡りを楽しめます。' },
          { time: '18:00', place: 'ハーバーダイニングで夕食', desc: '家族みんなで好きなメニューを選べるレストラン街でゆったりディナー。' }
        ]
      },
      history: {
        title: '⛩️ 歴史と下町グルメ散策コース',
        subtitle: '宿場町の面影とパワースポットを巡り、船橋のソウルフードを味わう大人旅。',
        steps: [
          { time: '10:00', place: '中山法華経寺＆参道散策', desc: '重厚な五重塔を参拝し、風情ある門前町の和菓子屋さんでひと休み。' },
          { time: '12:15', place: '船橋駅周辺で「船橋ソースラーメン」', desc: '駅周辺の老舗中華・ラーメン店で、香ばしいご当地ソースラーメンに舌鼓！' },
          { time: '14:00', place: '船橋大神宮（意富比神社）参拝', desc: '木造の灯明台を見学し、緑豊かな境内で静かな時間を過ごします。' },
          { time: '16:30', place: '船橋駅南口の居酒屋・バルで乾杯', desc: '船橋漁港直送のホンビノス貝の酒蒸しや小松菜ハイボールで締めくくり。' }
        ]
      },
      bay: {
        title: '🌊 海辺の絶景＆ショッピングコース',
        subtitle: '潮風を感じる干潟の自然と、ベイエリアの最新トレンドを一度に体験！',
        steps: [
          { time: '10:30', place: 'ふなばし三番瀬海浜公園', desc: '干潟の生き物観察や海辺の散策。季節によっては潮干狩りも体験できます。' },
          { time: '13:00', place: '南船橋ベイエリアでランチ', desc: '海を望むカフェやレストランで、開放感たっぷりのランチタイム。' },
          { time: '14:30', place: 'ららぽーとTOKYO-BAY＆周辺施設散策', desc: 'ファッションやインテリアショップを巡りながらお買い物三昧。' },
          { time: '17:30', place: 'ベイエリアのサンセット鑑賞', desc: '夕暮れ時にオレンジ色に染まる東京湾の景色を眺めてリフレッシュ。' }
        ]
      }
    };

    // =========================================================================
    // 状態管理（カテゴリー、検索語、保存済み行きたいリスト）
    // =========================================================================
    let currentCategory = 'all';
    let currentSearch = '';
    let activeModalSpotId = null;

    // localStorageからお気に入りID配列を読み込み（エラーハンドリング付き）
    let favoriteSpotIds = [];
    try {
      const saved = localStorage.getItem('funabashi_favorite_spots');
      if (saved) {
        favoriteSpotIds = JSON.parse(saved);
      }
    } catch (e) {
      console.warn('localStorageの読み込みをスキップしました:', e);
    }

    /**
     * お気に入りリストをlocalStorageへ保存し、バッジ数を更新する関数
     */
    function saveFavorites() {
      try {
        localStorage.setItem('funabashi_favorite_spots', JSON.stringify(favoriteSpotIds));
      } catch (e) {
        console.warn('localStorageへの保存に失敗しました:', e);
      }
      updatePlanBadge();
    }

    function updatePlanBadge() {
      const badge = document.getElementById('plan-count-badge');
      if (badge) {
        badge.textContent = favoriteSpotIds.length;
      }
    }

    /**
     * トースト通知を表示する関数（alertの代替）
     */
    let toastTimer = null;
    function showToast(message, icon = '✅') {
      const toast = document.getElementById('toast');
      const msgEl = document.getElementById('toast-message');
      const iconEl = document.getElementById('toast-icon');

      msgEl.textContent = message;
      iconEl.textContent = icon;

      toast.classList.remove('opacity-0', 'translate-y-3', 'pointer-events-none');
      toast.classList.add('opacity-100', 'translate-y-0');

      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.add('opacity-0', 'translate-y-3', 'pointer-events-none');
        toast.classList.remove('opacity-100', 'translate-y-0');
      }, 2800);
    }

    /**
     * お気に入りの追加・解除を切り替える関数
     */
    function toggleFavorite(spotId) {
      const spot = SPOTS_DATA.find(s => s.id === spotId);
      if (!spot) return;

      const index = favoriteSpotIds.indexOf(spotId);
      if (index === -1) {
        favoriteSpotIds.push(spotId);
        showToast(`「${spot.name}」を行きたいリストに追加しました`, '♥');
      } else {
        favoriteSpotIds.splice(index, 1);
        showToast(`「${spot.name}」をリストから外しました`, '🗑️');
      }

      saveFavorites();
      renderSpots();
      if (activeModalSpotId === spotId) {
        updateModalFavButton(spotId);
      }
    }

    /**
     * スポット一覧カードを描画する関数
     */
    function renderSpots() {
      const grid = document.getElementById('spots-grid');
      const noMsg = document.getElementById('no-spots-msg');

      // カテゴリーと検索キーワードでフィルタリング
      const filtered = SPOTS_DATA.filter(spot => {
        const matchCategory = currentCategory === 'all' || spot.category === currentCategory;
        const keyword = currentSearch.trim().toLowerCase();
        const matchKeyword = !keyword ||
          spot.name.toLowerCase().includes(keyword) ||
          spot.summary.toLowerCase().includes(keyword) ||
          spot.area.toLowerCase().includes(keyword) ||
          spot.tags.some(t => t.toLowerCase().includes(keyword));
        return matchCategory && matchKeyword;
      });

      grid.innerHTML = '';

      if (filtered.length === 0) {
        noMsg.classList.remove('hidden');
        return;
      } else {
        noMsg.classList.add('hidden');
      }

      filtered.forEach(spot => {
        const isFav = favoriteSpotIds.includes(spot.id);
        const card = document.createElement('article');
        card.className = 'bg-slate-50 rounded-3xl overflow-hidden border border-slate-200/80 shadow-sm hover:shadow-lg transition-all flex flex-col justify-between group';

        card.innerHTML = `
          <div>
            <!-- カード上部イラストバナー -->
            <div class="h-44 bg-gradient-to-br ${spot.bgGradient} relative flex items-center justify-center overflow-hidden">
              <div class="group-hover:scale-110 transition-transform duration-500">
                ${spot.svgIcon}
              </div>
              <span class="absolute top-3.5 left-3.5 px-3 py-1 rounded-full text-xs font-bold bg-white/90 text-slate-800 shadow-sm">
                ${spot.categoryLabel}
              </span>
              <button type="button" data-fav-id="${spot.id}" aria-label="お気に入り切り替え"
                class="fav-toggle-btn absolute top-3.5 right-3.5 w-9 h-9 rounded-full flex items-center justify-center shadow-sm transition-all ${isFav ? 'bg-rose-500 text-white' : 'bg-white/90 text-slate-600 hover:text-rose-500'}">
                ♥
              </button>
            </div>

            <!-- カード本文 -->
            <div class="p-6">
              <p class="text-xs font-medium text-slate-500 mb-1">📍 ${spot.area}</p>
              <h3 class="text-lg font-extrabold text-slate-900 mb-2 group-hover:text-sky-600 transition-colors">
                ${spot.name}
              </h3>
              <p class="text-sm text-slate-600 leading-relaxed mb-4">
                ${spot.summary}
              </p>
              <div class="flex flex-wrap gap-1.5">
                ${spot.tags.map(tag => `<span class="px-2.5 py-0.5 rounded-lg bg-white border border-slate-200 text-xs font-medium text-slate-600">#${tag}</span>`).join('')}
              </div>
            </div>
          </div>

          <!-- カード下部アクションボタン -->
          <div class="px-6 pb-6 pt-2">
            <button type="button" data-detail-id="${spot.id}" class="detail-open-btn w-full py-2.5 px-4 rounded-xl bg-white hover:bg-sky-600 text-sky-700 hover:text-white font-bold text-sm border border-sky-200 hover:border-sky-600 transition-all shadow-xs">
              アクセス・詳細を見る
            </button>
          </div>
        `;

        grid.appendChild(card);
      });

      // カード内のイベントリスナー登録
      document.querySelectorAll('.fav-toggle-btn').forEach(btn => {
        btn.addEventListener('click', (e) => {
          e.stopPropagation();
          toggleFavorite(btn.getAttribute('data-fav-id'));
        });
      });

      document.querySelectorAll('.detail-open-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          openSpotModal(btn.getAttribute('data-detail-id'));
        });
      });
    }

    /**
     * スポット詳細モーダルを開く関数
     */
    function openSpotModal(spotId) {
      const spot = SPOTS_DATA.find(s => s.id === spotId);
      if (!spot) return;

      activeModalSpotId = spotId;
      const modal = document.getElementById('spot-modal');
      const banner = document.getElementById('modal-banner');

      banner.className = `h-44 relative flex items-center justify-center bg-gradient-to-br ${spot.bgGradient}`;
      // 既存のSVGを削除して新しいSVGを挿入
      const oldSvg = banner.querySelector('svg');
      if (oldSvg) oldSvg.remove();
      banner.insertAdjacentHTML('afterbegin', spot.svgIcon);

      document.getElementById('modal-category').textContent = spot.categoryLabel;
      document.getElementById('modal-area').textContent = `📍 ${spot.area}`;
      document.getElementById('modal-title').textContent = spot.name;
      document.getElementById('modal-desc').textContent = spot.summary;
      document.getElementById('modal-access').textContent = spot.access;
      document.getElementById('modal-highlight').textContent = spot.highlight;

      const mapQuery = encodeURIComponent(`千葉県船橋市 ${spot.name}`);
      document.getElementById('modal-map-link').href = `https://www.google.com/maps/search/?api=1&query=${mapQuery}`;

      updateModalFavButton(spotId);

      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function updateModalFavButton(spotId) {
      const btn = document.getElementById('modal-fav-btn');
      const isFav = favoriteSpotIds.includes(spotId);
      if (isFav) {
        btn.textContent = '✓ 行きたいリストに追加済み（解除する）';
        btn.className = 'flex-1 py-3 px-4 rounded-xl bg-rose-500 hover:bg-rose-600 text-white font-bold text-sm transition-colors';
      } else {
        btn.textContent = '♥ 行きたいリストに追加';
        btn.className = 'flex-1 py-3 px-4 rounded-xl bg-sky-600 hover:bg-sky-700 text-white font-bold text-sm transition-colors';
      }
    }

    function closeSpotModal() {
      const modal = document.getElementById('spot-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      activeModalSpotId = null;
    }

    /**
     * 「行きたいリスト」モーダルを描画・表示する関数
     */
    function openPlanModal() {
      const modal = document.getElementById('plan-modal');
      const container = document.getElementById('plan-list-container');
      container.innerHTML = '';

      if (favoriteSpotIds.length === 0) {
        container.innerHTML = `
          <div class="text-center py-8 text-slate-500 text-sm">
            <p class="text-2xl mb-2">🗺️</p>
            <p class="font-medium">まだスポットが追加されていません。</p>
            <p class="text-xs mt-1">気になるスポットの「♥」ボタンを押してリストを作りましょう！</p>
          </div>
        `;
      } else {
        favoriteSpotIds.forEach((id, idx) => {
          const spot = SPOTS_DATA.find(s => s.id === id);
          if (!spot) return;

          const item = document.createElement('div');
          item.className = 'flex items-center justify-between gap-3 p-3.5 rounded-2xl bg-slate-50 border border-slate-200/70';
          item.innerHTML = `
            <div>
              <span class="text-xs font-bold text-sky-600">スポット ${idx + 1}</span>
              <p class="font-bold text-slate-900 text-sm">${spot.name}</p>
              <p class="text-xs text-slate-500">${spot.area}</p>
            </div>
            <button type="button" data-remove-id="${spot.id}" class="remove-plan-item-btn px-2.5 py-1.5 rounded-lg text-xs font-semibold text-rose-600 hover:bg-rose-100 transition-colors">
              削除
            </button>
          `;
          container.appendChild(item);
        });

        document.querySelectorAll('.remove-plan-item-btn').forEach(btn => {
          btn.addEventListener('click', () => {
            toggleFavorite(btn.getAttribute('data-remove-id'));
            openPlanModal();
          });
        });
      }

      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closePlanModal() {
      const modal = document.getElementById('plan-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    /**
     * モデルコースを描画する関数
     */
    function renderCourse(courseKey) {
      const course = COURSES_DATA[courseKey];
      const container = document.getElementById('course-content');
      if (!course || !container) return;

      container.innerHTML = `
        <div class="mb-6 pb-5 border-b border-slate-700">
          <h3 class="text-xl sm:text-2xl font-extrabold text-white">${course.title}</h3>
          <p class="text-sm text-slate-300 mt-1">${course.subtitle}</p>
        </div>
        <div class="space-y-6 relative before:absolute before:inset-y-2 before:left-4 before:w-0.5 before:bg-sky-500/40">
          ${course.steps.map(step => `
            <div class="relative pl-11">
              <span class="absolute left-2 top-1.5 w-4 h-4 rounded-full bg-sky-500 ring-4 ring-slate-800"></span>
              <div class="flex flex-col sm:flex-row sm:items-center gap-1 sm:gap-3">
                <span class="inline-block px-2.5 py-0.5 rounded-md bg-sky-500/20 text-sky-300 font-bold text-xs w-fit">
                  ${step.time}
                </span>
                <h4 class="font-bold text-base sm:text-lg text-white">${step.place}</h4>
              </div>
              <p class="text-sm text-slate-300 mt-1 leading-relaxed">${step.desc}</p>
            </div>
          `).join('')}
        </div>
      `;
    }

    // =========================================================================
    // 初期化処理（DOM読み込み完了後）
    // =========================================================================
    document.addEventListener('DOMContentLoaded', () => {
      // 初期描画
      updatePlanBadge();
      renderSpots();
      renderCourse('family');

      // モバイルメニュー開閉
      const mobileMenuBtn = document.getElementById('mobile-menu-btn');
      const mobileMenu = document.getElementById('mobile-menu');
      mobileMenuBtn.addEventListener('click', () => {
        mobileMenu.classList.toggle('hidden');
      });
      document.querySelectorAll('.mobile-nav-link').forEach(link => {
        link.addEventListener('click', () => mobileMenu.classList.add('hidden'));
      });

      // カテゴリーフィルターボタン
      document.querySelectorAll('.filter-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          document.querySelectorAll('.filter-btn').forEach(b => {
            b.classList.remove('bg-sky-600', 'text-white', 'shadow-sm');
            b.classList.add('bg-slate-100', 'text-slate-700');
          });
          btn.classList.remove('bg-slate-100', 'text-slate-700');
          btn.classList.add('bg-sky-600', 'text-white', 'shadow-sm');

          currentCategory = btn.getAttribute('data-category');
          renderSpots();
        });
      });

      // キーワード検索入力
      const searchInput = document.getElementById('spot-search');
      searchInput.addEventListener('input', (e) => {
        currentSearch = e.target.value;
        renderSpots();
      });

      // 検索リセットボタン
      document.getElementById('reset-filter-btn').addEventListener('click', () => {
        currentCategory = 'all';
        currentSearch = '';
        searchInput.value = '';
        document.querySelectorAll('.filter-btn').forEach(b => {
          const isAll = b.getAttribute('data-category') === 'all';
          b.className = isAll
            ? 'filter-btn active px-4 py-2 rounded-xl text-sm font-semibold bg-sky-600 text-white shadow-sm transition-all'
            : 'filter-btn px-4 py-2 rounded-xl text-sm font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition-all';
        });
        renderSpots();
      });

      // スポット詳細モーダルのボタン制御
      document.getElementById('close-spot-modal').addEventListener('click', closeSpotModal);
      document.getElementById('spot-modal').addEventListener('click', (e) => {
        if (e.target.id === 'spot-modal') closeSpotModal();
      });
      document.getElementById('modal-fav-btn').addEventListener('click', () => {
        if (activeModalSpotId) toggleFavorite(activeModalSpotId);
      });

      // 行きたいリストモーダルのボタン制御
      document.getElementById('open-plan-btn').addEventListener('click', openPlanModal);
      document.getElementById('close-plan-modal').addEventListener('click', closePlanModal);
      document.getElementById('plan-modal').addEventListener('click', (e) => {
        if (e.target.id === 'plan-modal') closePlanModal();
      });

      // 行きたいリストをクリップボードへコピー（iFrame等でも確実に動作するexecCommand方式）
      document.getElementById('copy-plan-btn').addEventListener('click', () => {
        if (favoriteSpotIds.length === 0) {
          showToast('コピーするスポットがリストにありません', 'ℹ️');
          return;
        }
        const lines = ['【船橋市 お出かけ行きたいリスト】'];
        favoriteSpotIds.forEach((id, idx) => {
          const spot = SPOTS_DATA.find(s => s.id === id);
          if (spot) {
            lines.push(`${idx + 1}. ${spot.name}（${spot.area}）`);
          }
        });
        const textToCopy = lines.join('\n');

        const tempTextarea = document.createElement('textarea');
        tempTextarea.value = textToCopy;
        tempTextarea.style.position = 'fixed';
        tempTextarea.style.left = '-9999px';
        document.body.appendChild(tempTextarea);
        tempTextarea.select();
        try {
          document.execCommand('copy');
          showToast('行きたいリストをクリップボードにコピーしました！', '📋');
        } catch (err) {
          showToast('コピーに失敗しました', '⚠️');
        }
        document.body.removeChild(tempTextarea);
      });

      // 行きたいリスト全削除
      document.getElementById('clear-plan-btn').addEventListener('click', () => {
        if (favoriteSpotIds.length === 0) return;
        favoriteSpotIds = [];
        saveFavorites();
        renderSpots();
        openPlanModal();
        showToast('行きたいリストを空にしました', '🗑️');
      });

      // モデルコースタブ切り替え
      document.querySelectorAll('.course-tab-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          document.querySelectorAll('.course-tab-btn').forEach(b => {
            b.classList.remove('bg-sky-500', 'text-white', 'shadow-md');
            b.classList.add('bg-slate-800', 'text-slate-300');
          });
          btn.classList.remove('bg-slate-800', 'text-slate-300');
          btn.classList.add('bg-sky-500', 'text-white', 'shadow-md');

          renderCourse(btn.getAttribute('data-course'));
        });
      });
    });
  </script>
</body>
</html>
