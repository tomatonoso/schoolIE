<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>教室時間割表 システム</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+JP:wght@400;500;700;800&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Noto Sans JP', 'Inter', sans-serif;
      background-color: #f1f5f9;
      color: #0f172a;
    }

    /* 教室時間割表の罫線・レイアウト設定 */
    .classroom-table {
      border-collapse: collapse;
      table-layout: fixed;
    }
    .classroom-table th,
    .classroom-table td {
      border: 1px solid #64748b;
    }
    /* 曜日ごとの太い縦区切り線 */
    .day-col-start {
      border-left: 2px solid #0f172a !important;
    }
    .day-col-end {
      border-right: 2px solid #0f172a !important;
    }
    /* 時間軸列（クリーム色の縦帯） */
    .time-axis-col {
      background-color: #fef3c7 !important;
      border-left: 2.5px solid #0f172a !important;
      border-right: 2.5px solid #0f172a !important;
    }
    /* 各時限の境目の濃い黒線 */
    .period-start-row td {
      border-top: 2.5px solid #000000 !important;
    }
    .period-row-divider td {
      border-bottom: 2.5px solid #000000 !important;
    }
    /* ブース間の区切り（2行ごと） */
    .booth-bottom-divider td:not([rowspan]) {
      border-bottom: 1.5px solid #334155 !important;
    }

    /* カスタムスクロールバー */
    ::-webkit-scrollbar {
      width: 7px;
      height: 7px;
    }
    ::-webkit-scrollbar-track {
      background: #e2e8f0;
      border-radius: 4px;
    }
    ::-webkit-scrollbar-thumb {
      background: #94a3b8;
      border-radius: 4px;
    }

    /* 印刷専用スタイル（通常期間：A3横向き / 講習期間：A3縦向きに自動切替） */
    @media print {
      @page {
        size: A3 landscape;
        margin: 4mm;
      }
      html, body {
        width: 100% !important;
        background-color: #ffffff !important;
        -webkit-print-color-adjust: exact;
        print-color-adjust: exact;
        margin: 0 !important;
        padding: 0 !important;
      }
      .no-print {
        display: none !important;
      }
      .print-full-width {
        max-width: 100% !important;
        width: 100% !important;
        padding: 0 !important;
        margin: 0 !important;
        box-shadow: none !important;
        border: none !important;
      }
      .classroom-table {
        width: 100% !important;
        min-width: 100% !important;
      }
      /* 講習期間モード時（A3縦表示）の行高さバランス調整 */
      body.print-season-portrait .season-portrait-table td {
        height: 17px !important;
        padding-top: 1px !important;
        padding-bottom: 1px !important;
      }
    }
  </style>
  <!-- 講習期間中のみA3縦向き（A3 portrait）印刷に切り替える動的スタイルタグ -->
  <style id="dynamic-print-orientation"></style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- ヘッダーナビゲーション -->
  <header class="bg-slate-900 text-white shadow-md sticky top-0 z-30 no-print">
    <div class="max-w-[1920px] mx-auto px-3 sm:px-5 py-2.5 flex flex-wrap items-center justify-between gap-2">
      <div class="flex items-center gap-2.5">
        <div class="w-9 h-9 rounded-lg bg-blue-600 flex items-center justify-center text-white text-base shadow">
          <i class="fa-solid fa-table-cells"></i>
        </div>
        <div>
          <h1 class="text-base sm:text-lg font-bold tracking-tight">教室時間割表 システム</h1>
          <p class="text-[11px] text-slate-300 hidden sm:block">週間カレンダー・1対2ブース・固定/講習/振替/面談・研修・検定対応</p>
        </div>
      </div>

      <!-- アクションボタン群 -->
      <div class="flex flex-wrap items-center gap-1.5">
        <button onclick="loadSampleData()" class="px-2.5 py-1.5 rounded-lg bg-slate-700 hover:bg-slate-600 text-xs font-medium text-slate-100 transition flex items-center gap-1.5" title="サンプルデータ読込">
          <i class="fa-solid fa-wand-magic-sparkles text-amber-400"></i>
          <span>サンプル読込</span>
        </button>
        <button onclick="exportTimetableCSV()" class="px-2.5 py-1.5 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-xs font-medium text-white shadow-sm transition flex items-center gap-1.5" title="CSV出力">
          <i class="fa-solid fa-file-csv"></i>
          <span>CSV出力</span>
        </button>
        <button onclick="window.print()" class="px-3 py-1.5 rounded-lg bg-blue-600 hover:bg-blue-500 text-xs font-medium text-white shadow-sm transition flex items-center gap-1.5" title="A3全体印刷">
          <i class="fa-solid fa-print"></i>
          <span>A3印刷 / PDF</span>
        </button>
      </div>
    </div>
  </header>

  <!-- メインコンテンツ -->
  <main class="flex-1 max-w-[1920px] w-full mx-auto px-3 sm:px-5 py-4 space-y-4 print-full-width">

    <!-- タブ切り替えメニュー -->
    <div class="bg-white rounded-xl shadow-sm border border-slate-200 p-1.5 flex flex-wrap gap-1 no-print">
      <button id="tab-btn-timetable" onclick="switchTab('timetable')" class="flex-1 min-w-[140px] py-2 px-3 rounded-lg font-bold text-xs sm:text-sm transition flex items-center justify-center gap-1.5 bg-blue-600 text-white shadow-sm">
        <i class="fa-solid fa-calendar-week"></i>
        <span>1. 教室時間割表</span>
      </button>
      <button id="tab-btn-teachers" onclick="switchTab('teachers')" class="flex-1 min-w-[140px] py-2 px-3 rounded-lg font-bold text-xs sm:text-sm transition flex items-center justify-center gap-1.5 text-slate-600 hover:bg-slate-100">
        <i class="fa-solid fa-chalkboard-user"></i>
        <span>2. 講師登録・管理</span>
        <span id="badge-teachers" class="ml-1 px-1.5 py-0.2 text-[11px] rounded-full bg-slate-200 text-slate-700">0</span>
      </button>
      <button id="tab-btn-students" onclick="switchTab('students')" class="flex-1 min-w-[140px] py-2 px-3 rounded-lg font-bold text-xs sm:text-sm transition flex items-center justify-center gap-1.5 text-slate-600 hover:bg-slate-100">
        <i class="fa-solid fa-user-graduate"></i>
        <span>3. 生徒登録・管理</span>
        <span id="badge-students" class="ml-1 px-1.5 py-0.2 text-[11px] rounded-full bg-slate-200 text-slate-700">0</span>
      </button>
      <button id="tab-btn-extra" onclick="switchTab('extra')" class="flex-1 min-w-[155px] py-2 px-3 rounded-lg font-bold text-xs sm:text-sm transition flex items-center justify-center gap-1.5 text-slate-600 hover:bg-slate-100">
        <i class="fa-solid fa-calendar-plus text-amber-500"></i>
        <span>4. 講習・増コマ・振替</span>
        <span id="badge-extra" class="ml-1 px-1.5 py-0.2 text-[11px] rounded-full bg-slate-200 text-slate-700">0</span>
      </button>
      <button id="tab-btn-events" onclick="switchTab('events')" class="flex-1 min-w-[155px] py-2 px-3 rounded-lg font-bold text-xs sm:text-sm transition flex items-center justify-center gap-1.5 text-slate-600 hover:bg-slate-100">
        <i class="fa-solid fa-handshake text-purple-500"></i>
        <span>5. 面談・研修・検定等登録</span>
        <span id="badge-events" class="ml-1 px-1.5 py-0.2 text-[11px] rounded-full bg-slate-200 text-slate-700">0</span>
      </button>
      <button id="tab-btn-settings" onclick="switchTab('settings')" class="flex-1 min-w-[140px] py-2 px-3 rounded-lg font-bold text-xs sm:text-sm transition flex items-center justify-center gap-1.5 text-slate-600 hover:bg-slate-100">
        <i class="fa-solid fa-gear text-slate-600"></i>
        <span>6. 設定（講習期間）</span>
        <span id="badge-settings" class="ml-1 px-1.5 py-0.2 text-[11px] rounded-full bg-slate-200 text-slate-700">0</span>
      </button>
    </div>

    <!-- ========================================== -->
    <!-- ビュー 1: 教室時間割表（週間カレンダー）     -->
    <!-- ========================================== -->
    <section id="view-timetable" class="space-y-3">
      <!-- カレンダー操作・自動作成バー -->
      <div class="bg-white rounded-xl shadow-sm border border-slate-200 p-3 flex flex-wrap items-center justify-between gap-3 no-print">
        <div class="flex flex-wrap items-center gap-2">
          <div class="flex items-center bg-slate-100 rounded-lg p-1 border border-slate-200">
            <button onclick="shiftWeek(-7)" class="px-2.5 py-1 rounded-md hover:bg-white text-slate-700 text-xs font-bold transition">
              <i class="fa-solid fa-chevron-left"></i> 前週
            </button>
            <button onclick="resetToTodayWeek()" class="px-2.5 py-1 rounded-md hover:bg-white text-blue-700 text-xs font-bold transition mx-1">
              今週
            </button>
            <button onclick="shiftWeek(7)" class="px-2.5 py-1 rounded-md hover:bg-white text-slate-700 text-xs font-bold transition">
              翌週 <i class="fa-solid fa-chevron-right"></i>
            </button>
          </div>

          <div class="flex items-center gap-1.5">
            <label for="calendar-date-picker" class="text-xs font-bold text-slate-600">基準日:</label>
            <input type="date" id="calendar-date-picker" onchange="onDatePickerChange(this.value)"
              class="px-2.5 py-1 rounded-lg border border-slate-300 text-xs font-bold text-slate-800 focus:ring-2 focus:ring-blue-500 outline-none">
          </div>

          <div id="week-summary-badge" class="px-3 py-1 rounded-lg bg-blue-50 border border-blue-200 text-blue-900 font-bold text-xs sm:text-sm">
            2026年 12月 1週目
          </div>

          <!-- 講習期間連動バッジ＆横3列ブロック切替 -->
          <div id="season-mode-controls" class="hidden flex items-center gap-1.5 bg-amber-100 border border-amber-400 rounded-lg px-2.5 py-1">
            <span id="season-mode-badge" class="text-xs font-extrabold text-amber-900">
              <i class="fa-solid fa-sun text-amber-600 mr-1"></i>講習期間モード (1〜5限・横3列・A3縦印刷)
            </span>
            <div id="season-half-buttons" class="flex items-center bg-white rounded border border-amber-300 p-0.5 text-[11px] font-bold">
              <button id="btn-season-half-first" onclick="setSeasonHalf('first')" class="px-2 py-0.5 rounded bg-amber-500 text-white">月・火・水</button>
              <button id="btn-season-half-second" onclick="setSeasonHalf('second')" class="px-2 py-0.5 rounded text-slate-700 hover:bg-amber-50">木・金・土</button>
              <button id="btn-season-half-third" onclick="setSeasonHalf('third')" class="hidden px-2 py-0.5 rounded text-slate-700 hover:bg-amber-50">日〜（補完3列）</button>
            </div>
          </div>
        </div>

        <div class="flex flex-wrap items-center gap-2">
          <button onclick="runWeeklyAutoSchedule()" class="px-4 py-2 rounded-lg bg-gradient-to-r from-blue-600 to-indigo-600 hover:from-blue-500 hover:to-indigo-500 text-white font-bold text-xs sm:text-sm shadow transition flex items-center gap-1.5">
            <i class="fa-solid fa-bolt text-amber-300"></i>
            <span>週間自動時間割を作成（月〜土）</span>
          </button>
          <button onclick="clearWeeklyTimetable()" class="px-3 py-2 rounded-lg bg-slate-100 hover:bg-red-50 text-slate-600 hover:text-red-600 border border-slate-200 text-xs font-semibold transition flex items-center gap-1">
            <i class="fa-solid fa-eraser"></i>
            <span>今週をクリア</span>
          </button>
        </div>
      </div>

      <!-- 教室時間割表シート -->
      <div id="timetable-sheet-wrapper" class="bg-white rounded-xl shadow-sm border border-slate-300 p-3 sm:p-4 print-full-width mx-auto">
        <div class="flex flex-wrap items-center justify-between pb-2 mb-1 gap-2">
          <div class="flex items-baseline gap-6 sm:gap-16">
            <h2 id="sheet-year-title" class="text-base sm:text-xl font-extrabold tracking-wider text-slate-900">2026年度 時間割</h2>
            <span id="sheet-week-title" class="text-base sm:text-xl font-extrabold text-slate-900">12月　1週目</span>
          </div>
          <div class="flex flex-wrap items-center gap-2 text-[11px] text-slate-600 no-print">
            <span><span class="inline-block w-2.5 h-2.5 bg-red-50 border border-red-300 mr-1"></span>固定担当</span>
            <span><span class="inline-block w-2.5 h-2.5 bg-amber-100 border border-amber-400 mr-1"></span>講習/増コマ</span>
            <span><span class="inline-block w-2.5 h-2.5 bg-cyan-50 border border-cyan-300 mr-1"></span>振替</span>
            <span><span class="inline-block w-2.5 h-2.5 bg-purple-100 border border-purple-400 mr-1"></span>面談</span>
            <span><span class="inline-block w-2.5 h-2.5 bg-indigo-100 border border-indigo-400 mr-1"></span>研修</span>
            <span><span class="inline-block w-2.5 h-2.5 bg-rose-100 border border-rose-400 mr-1"></span>検定</span>
            <span class="text-slate-400">| 枠クリックで手動編集可</span>
          </div>
        </div>

        <div class="w-full overflow-hidden pb-1">
          <div id="timetable-container" class="w-full"></div>
        </div>
      </div>

      <!-- 未割り当てアラートエリア -->
      <div id="unassigned-panel" class="hidden bg-amber-50 border border-amber-300 rounded-xl p-4 shadow-sm no-print">
        <div class="flex items-center gap-2 text-amber-900 font-bold text-sm mb-2">
          <i class="fa-solid fa-triangle-exclamation text-amber-600"></i>
          <span>以下の受講希望は条件に合う空きブースが見つからず未割り当てとなりました</span>
        </div>
        <div id="unassigned-list" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-2"></div>
      </div>
    </section>

    <!-- ========================================== -->
    <!-- ビュー 2: 講師登録・管理                   -->
    <!-- ========================================== -->
    <section id="view-teachers" class="hidden space-y-5">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
        <div class="lg:col-span-5 bg-white rounded-xl shadow-sm border border-slate-200 p-5 space-y-4">
          <div class="flex items-center justify-between border-b border-slate-100 pb-3">
            <h2 id="teacher-form-title" class="text-base font-bold text-slate-800 flex items-center gap-2">
              <i class="fa-solid fa-user-plus text-blue-600"></i>
              <span>新規講師の登録</span>
            </h2>
            <button type="button" id="teacher-cancel-edit" onclick="resetTeacherForm()" class="hidden text-xs text-slate-500 hover:text-slate-800 underline">キャンセル</button>
          </div>

          <form id="teacher-form" onsubmit="saveTeacher(event)" class="space-y-3.5">
            <input type="hidden" id="teacher-id">
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">講師名 <span class="text-red-500">*</span></label>
              <input type="text" id="teacher-name" required placeholder="例：佐藤 健太"
                class="w-full px-3 py-2 rounded-lg border border-slate-300 focus:ring-2 focus:ring-blue-500 outline-none text-sm">
            </div>

            <!-- 担当可能学年 -->
            <div>
              <div class="flex items-center justify-between mb-1">
                <label class="text-xs font-bold text-slate-700">担当可能学年 <span class="text-red-500">*</span></label>
                <div class="flex flex-wrap gap-1 text-[10px]">
                  <button type="button" onclick="selectTeacherGrades('elem')" class="px-1.5 py-0.5 rounded bg-slate-100 hover:bg-slate-200">小学生</button>
                  <button type="button" onclick="selectTeacherGrades('jr')" class="px-1.5 py-0.5 rounded bg-slate-100 hover:bg-slate-200">中学生</button>
                  <button type="button" onclick="selectTeacherGrades('high')" class="px-1.5 py-0.5 rounded bg-slate-100 hover:bg-slate-200">高校生</button>
                  <button type="button" onclick="selectTeacherGrades('all')" class="px-2 py-0.5 rounded bg-blue-600 text-white hover:bg-blue-500 font-bold">すべて選択</button>
                  <button type="button" onclick="selectTeacherGrades('none')" class="px-1.5 py-0.5 rounded bg-slate-200 text-slate-700 hover:bg-slate-300">解除</button>
                </div>
              </div>
              <div class="grid grid-cols-6 gap-1 bg-slate-50 p-2 rounded-lg border border-slate-200 text-xs">
                <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="t-grade" value="小1">小1</label>
                <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="t-grade" value="小2">小2</label>
                <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="t-grade" value="小3">小3</label>
                <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="t-grade" value="小4">小4</label>
                <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="t-grade" value="小5">小5</label>
                <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="t-grade" value="小6">小6</label>
                <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="t-grade" value="中1" checked>中1</label>
                <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="t-grade" value="中2" checked>中2</label>
                <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="t-grade" value="中3" checked>中3</label>
                <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="t-grade" value="高1">高1</label>
                <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="t-grade" value="高2">高2</label>
                <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="t-grade" value="高3">高3</label>
              </div>
            </div>

            <!-- 担当可能科目 -->
            <div>
              <div class="flex items-center justify-between mb-1">
                <label class="text-xs font-bold text-slate-700">担当可能科目 <span class="text-red-500">*</span></label>
                <div class="flex gap-1 text-[10px]">
                  <button type="button" onclick="selectTeacherSubjects('all')" class="px-2 py-0.5 rounded bg-blue-600 text-white hover:bg-blue-500 font-bold">すべて選択</button>
                  <button type="button" onclick="selectTeacherSubjects('none')" class="px-1.5 py-0.5 rounded bg-slate-200 text-slate-700 hover:bg-slate-300">解除</button>
                </div>
              </div>
              <div id="teacher-subjects-container" class="grid grid-cols-3 gap-1.5 bg-slate-50 p-2 rounded-lg border border-slate-200 text-xs max-h-40 overflow-y-auto"></div>
              <!-- その他科目（自由記述） -->
              <div class="mt-1.5 flex items-center gap-2 bg-slate-50 p-2 rounded-lg border border-slate-200 text-xs">
                <label class="flex items-center gap-1 font-bold text-slate-700 whitespace-nowrap cursor-pointer">
                  <input type="checkbox" id="t-subject-other-check" onchange="toggleTeacherOtherSubjectInput()">
                  <span>その他</span>
                </label>
                <input type="text" id="t-subject-other-text" disabled placeholder="自由記述（例：英検対策, 小論文, 簿記）"
                  class="flex-1 px-2 py-1 rounded border border-slate-300 text-xs bg-white disabled:bg-slate-100 disabled:text-slate-400">
              </div>
            </div>

            <!-- 出勤可能曜日・コマ -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">出勤可能曜日 <span class="text-red-500">*</span></label>
                <div class="grid grid-cols-3 gap-1 bg-slate-50 p-2 rounded-lg border border-slate-200 text-xs">
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="t-day" value="mon" checked>月</label>
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="t-day" value="tue" checked>火</label>
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="t-day" value="wed" checked>水</label>
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="t-day" value="thu" checked>木</label>
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="t-day" value="fri" checked>金</label>
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="t-day" value="sat">土</label>
                </div>
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">出勤可能コマ <span class="text-red-500">*</span></label>
                <div class="grid grid-cols-3 gap-1 bg-slate-50 p-2 rounded-lg border border-slate-200 text-xs">
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="t-period" value="1">1限</label>
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="t-period" value="2">2限</label>
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="t-period" value="3" checked>3限</label>
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="t-period" value="4" checked>4限</label>
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="t-period" value="5" checked>5限</label>
                </div>
              </div>
            </div>

            <!-- 講師自身の固定日程（毎週・特定日） -->
            <div class="bg-blue-50/60 border border-blue-200 rounded-lg p-2.5 space-y-2">
              <div class="flex items-center justify-between">
                <label class="text-xs font-bold text-blue-900">講師の固定出勤日程（毎週 / 特定日付）</label>
                <button type="button" onclick="addTeacherFixedScheduleRow()" class="px-2 py-0.5 rounded bg-blue-600 hover:bg-blue-500 text-white text-[11px] font-bold">
                  + 固定日程を追加
                </button>
              </div>
              <div id="teacher-fixed-schedules-list" class="space-y-1.5"></div>
            </div>

            <!-- 優先・固定担当生徒（曜日・時間・科目指定） -->
            <div class="bg-red-50/50 border border-red-200 rounded-lg p-2.5 space-y-2">
              <label class="block text-xs font-bold text-red-900">優先・固定担当生徒（チェックで担当曜日・時間・科目を指定）</label>
              <div id="teacher-students-checklist" class="space-y-1.5 max-h-44 overflow-y-auto text-xs"></div>
            </div>

            <button type="submit" class="w-full py-2.5 px-4 rounded-lg bg-blue-600 hover:bg-blue-500 text-white font-bold text-sm shadow transition flex items-center justify-center gap-2">
              <i class="fa-solid fa-check"></i>
              <span id="teacher-submit-text">講師を登録・時間割へ反映</span>
            </button>
          </form>
        </div>

        <!-- 右7列: 登録済み講師一覧 -->
        <div class="lg:col-span-7 bg-white rounded-xl shadow-sm border border-slate-200 p-5 space-y-4">
          <div class="flex items-center justify-between border-b border-slate-100 pb-3">
            <h2 class="text-base font-bold text-slate-800 flex items-center gap-2">
              <i class="fa-solid fa-users text-blue-600"></i>
              <span>登録済み講師一覧</span>
            </h2>
            <span id="teacher-list-count" class="text-xs font-bold text-slate-500">0名登録中</span>
          </div>
          <div id="teacher-list-container" class="grid grid-cols-1 md:grid-cols-2 gap-3"></div>
        </div>
      </div>
    </section>

    <!-- ========================================== -->
    <!-- ビュー 3: 生徒登録・管理                   -->
    <!-- ========================================== -->
    <section id="view-students" class="hidden space-y-5">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
        <div class="lg:col-span-5 bg-white rounded-xl shadow-sm border border-slate-200 p-5 space-y-4">
          <div class="flex items-center justify-between border-b border-slate-100 pb-3">
            <h2 id="student-form-title" class="text-base font-bold text-slate-800 flex items-center gap-2">
              <i class="fa-solid fa-user-plus text-emerald-600"></i>
              <span>新規生徒の登録</span>
            </h2>
            <button type="button" id="student-cancel-edit" onclick="resetStudentForm()" class="hidden text-xs text-slate-500 hover:text-slate-800 underline">キャンセル</button>
          </div>

          <form id="student-form" onsubmit="saveStudent(event)" class="space-y-3.5">
            <input type="hidden" id="student-id">
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
              <div class="sm:col-span-2">
                <label class="block text-xs font-bold text-slate-700 mb-1">生徒氏名（フルネーム） <span class="text-red-500">*</span></label>
                <input type="text" id="student-name" required placeholder="例：田中 蓮"
                  class="w-full px-3 py-2 rounded-lg border border-slate-300 focus:ring-2 focus:ring-emerald-500 outline-none text-sm">
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">学年 <span class="text-red-500">*</span></label>
                <select id="student-grade" class="w-full px-2.5 py-2 rounded-lg border border-slate-300 text-sm bg-white font-bold">
                  <option value="小1">小1</option>
                  <option value="小2">小2</option>
                  <option value="小3">小3</option>
                  <option value="小4">小4</option>
                  <option value="小5">小5</option>
                  <option value="小6">小6</option>
                  <option value="中1">中1</option>
                  <option value="中2" selected>中2</option>
                  <option value="中3">中3</option>
                  <option value="高1">高1</option>
                  <option value="高2">高2</option>
                  <option value="高3">高3</option>
                </select>
              </div>
            </div>

            <!-- 通常授業の曜日・科目 固定枠 -->
            <div class="bg-emerald-50/70 border border-emerald-200 rounded-lg p-2.5 space-y-2">
              <div class="flex items-center justify-between">
                <label class="text-xs font-bold text-emerald-900">通常授業の曜日・科目 固定枠（優先反映）</label>
                <button type="button" onclick="addStudentFixedSlotRow()" class="px-2 py-0.5 rounded bg-emerald-600 hover:bg-emerald-500 text-white text-[11px] font-bold">
                  + 固定枠を追加
                </button>
              </div>
              <div id="student-fixed-slots-list" class="space-y-1.5"></div>
            </div>

            <!-- 通常受講科目と週コマ数（自由振り分け） -->
            <div class="bg-slate-50 border border-slate-200 rounded-lg p-2.5 space-y-2">
              <div class="flex items-center justify-between">
                <label class="text-xs font-bold text-slate-700">通常受講科目（自由曜日振り分け）</label>
                <button type="button" onclick="addStudentSubjectRow()" class="px-2 py-0.5 rounded bg-slate-700 hover:bg-slate-600 text-white text-[11px] font-bold">
                  + 科目を追加
                </button>
              </div>
              <div id="student-subjects-list" class="space-y-1.5"></div>
            </div>

            <!-- 通塾可能曜日・時間帯 -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">通塾可能曜日 <span class="text-red-500">*</span></label>
                <div class="grid grid-cols-3 gap-1 bg-slate-50 p-2 rounded-lg border border-slate-200 text-xs">
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="s-day" value="mon" checked>月</label>
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="s-day" value="tue" checked>火</label>
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="s-day" value="wed" checked>水</label>
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="s-day" value="thu" checked>木</label>
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="s-day" value="fri" checked>金</label>
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="s-day" value="sat">土</label>
                </div>
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">通塾可能時間帯 <span class="text-red-500">*</span></label>
                <div class="grid grid-cols-3 gap-1 bg-slate-50 p-2 rounded-lg border border-slate-200 text-xs">
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="s-period" value="1">1限</label>
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="s-period" value="2">2限</label>
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="s-period" value="3" checked>3限</label>
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="s-period" value="4" checked>4限</label>
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="s-period" value="5" checked>5限</label>
                </div>
              </div>
            </div>

            <button type="submit" class="w-full py-2.5 px-4 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-sm shadow transition flex items-center justify-center gap-2">
              <i class="fa-solid fa-check"></i>
              <span id="student-submit-text">生徒を登録・固定枠を反映</span>
            </button>
          </form>
        </div>

        <!-- 右7列: 登録済み生徒一覧 -->
        <div class="lg:col-span-7 bg-white rounded-xl shadow-sm border border-slate-200 p-5 space-y-4">
          <div class="flex items-center justify-between border-b border-slate-100 pb-3">
            <h2 class="text-base font-bold text-slate-800 flex items-center gap-2">
              <i class="fa-solid fa-user-graduate text-emerald-600"></i>
              <span>登録済み生徒一覧</span>
            </h2>
            <span id="student-list-count" class="text-xs font-bold text-slate-500">0名登録中</span>
          </div>
          <div id="student-list-container" class="grid grid-cols-1 md:grid-cols-2 gap-3"></div>
        </div>
      </div>
    </section>

    <!-- ========================================== -->
    <!-- ビュー 4: 講習・増コマ・振替登録           -->
    <!-- ========================================== -->
    <section id="view-extra" class="hidden space-y-5">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
        <div class="lg:col-span-5 bg-white rounded-xl shadow-sm border border-slate-200 p-5 space-y-4">
          <div class="flex items-center justify-between border-b border-slate-100 pb-3">
            <h2 id="extra-form-title" class="text-base font-bold text-slate-800 flex items-center gap-2">
              <i class="fa-solid fa-calendar-plus text-amber-500"></i>
              <span>講習・増コマ・振替の新規登録</span>
            </h2>
            <button type="button" id="extra-cancel-edit" onclick="resetExtraForm()" class="hidden text-xs text-slate-500 hover:text-slate-800 underline">キャンセル</button>
          </div>

          <form id="extra-form" onsubmit="saveExtraLesson(event)" class="space-y-3.5">
            <input type="hidden" id="extra-id">

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">種別 <span class="text-red-500">*</span></label>
              <div class="grid grid-cols-2 gap-2">
                <label class="flex items-center justify-center gap-1.5 p-2 rounded-lg border border-amber-300 bg-amber-50 cursor-pointer text-xs font-bold text-amber-900">
                  <input type="radio" name="extra-type" value="extra" checked onchange="toggleExtraTypeUI()">
                  <span>講習・増コマ</span>
                </label>
                <label class="flex items-center justify-center gap-1.5 p-2 rounded-lg border border-cyan-300 bg-cyan-50 cursor-pointer text-xs font-bold text-cyan-900">
                  <input type="radio" name="extra-type" value="makeup" onchange="toggleExtraTypeUI()">
                  <span>振替授業（休講・振替）</span>
                </label>
              </div>
            </div>

            <div id="extra-course-name-box">
              <label class="block text-xs font-bold text-slate-700 mb-1">講習・増コマ名 <span class="text-red-500">*</span></label>
              <input type="text" id="extra-course-name" required placeholder="例：冬期講習 / テスト対策増コマ"
                class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm">
            </div>

            <!-- 振替元の欠席日時設定 -->
            <div id="extra-makeup-origin-box" class="hidden bg-cyan-50/70 border border-cyan-200 rounded-lg p-3 space-y-2">
              <div class="text-xs font-bold text-cyan-900">振替元の欠席コマ（自動時間割作成時に元の通常授業を休講にします）</div>
              <div class="grid grid-cols-2 gap-2">
                <div>
                  <label class="block text-[11px] font-bold text-cyan-800 mb-0.5">元の曜日</label>
                  <select id="extra-origin-day" class="w-full px-2 py-1.5 rounded border border-cyan-300 text-xs bg-white">
                    <option value="">指定なし（1コマ分振替）</option>
                    <option value="mon">月曜</option>
                    <option value="tue">火曜</option>
                    <option value="wed">水曜</option>
                    <option value="thu">木曜</option>
                    <option value="fri">金曜</option>
                    <option value="sat">土曜</option>
                  </select>
                </div>
                <div>
                  <label class="block text-[11px] font-bold text-cyan-800 mb-0.5">元の時限</label>
                  <select id="extra-origin-period" class="w-full px-2 py-1.5 rounded border border-cyan-300 text-xs bg-white">
                    <option value="">指定なし</option>
                    <option value="1">1限</option>
                    <option value="2">2限</option>
                    <option value="3">3限</option>
                    <option value="4">4限</option>
                    <option value="5">5限</option>
                  </select>
                </div>
              </div>
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">対象生徒 <span class="text-red-500">*</span></label>
              <select id="extra-student" onchange="onExtraStudentChange()" required class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm bg-white"></select>
              <p id="extra-dedicated-hint" class="hidden text-[11px] text-blue-700 font-bold mt-1"></p>
            </div>

            <div class="grid grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">科目 <span class="text-red-500">*</span></label>
                <select id="extra-subject" class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm bg-white"></select>
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">コマ数</label>
                <select id="extra-count" class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm bg-white">
                  <option value="1" selected>1コマ</option>
                  <option value="2">2コマ</option>
                  <option value="3">3コマ</option>
                  <option value="4">4コマ</option>
                  <option value="5">5コマ</option>
                  <option value="6">6コマ</option>
                </select>
              </div>
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">優先担当講師（満席時は適合する他講師へ自動振分）</label>
              <select id="extra-teacher" class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm bg-white">
                <option value="auto">自動（担当先生優先・空き枠自動探索）</option>
              </select>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">希望曜日</label>
                <div class="grid grid-cols-3 gap-1 bg-slate-50 p-2 rounded-lg border border-slate-200 text-xs">
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="extra-day" value="mon" checked>月</label>
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="extra-day" value="tue" checked>火</label>
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="extra-day" value="wed" checked>水</label>
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="extra-day" value="thu" checked>木</label>
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="extra-day" value="fri" checked>金</label>
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="extra-day" value="sat" checked>土</label>
                </div>
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">希望時間帯</label>
                <div class="grid grid-cols-3 gap-1 bg-slate-50 p-2 rounded-lg border border-slate-200 text-xs">
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="extra-period" value="1">1限</label>
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="extra-period" value="2">2限</label>
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="extra-period" value="3" checked>3限</label>
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="extra-period" value="4" checked>4限</label>
                  <label class="flex items-center gap-1 cursor-pointer"><input type="checkbox" name="extra-period" value="5" checked>5限</label>
                </div>
              </div>
            </div>

            <button type="submit" class="w-full py-2.5 px-4 rounded-lg bg-amber-500 hover:bg-amber-600 text-white font-bold text-sm shadow transition flex items-center justify-center gap-2">
              <i class="fa-solid fa-check"></i>
              <span id="extra-submit-text">講習・増コマ・振替を登録する</span>
            </button>
          </form>
        </div>

        <div class="lg:col-span-7 bg-white rounded-xl shadow-sm border border-slate-200 p-5 space-y-4">
          <div class="flex items-center justify-between border-b border-slate-100 pb-3">
            <h2 class="text-base font-bold text-slate-800 flex items-center gap-2">
              <i class="fa-solid fa-list-check text-amber-500"></i>
              <span>登録済みの講習・増コマ・振替一覧</span>
            </h2>
            <span id="extra-list-count" class="text-xs font-bold text-slate-500">0件登録中</span>
          </div>
          <div id="extra-list-container" class="space-y-2.5"></div>
        </div>
      </div>
    </section>

    <!-- ========================================== -->
    <!-- ビュー 5: 面談・研修・検定等登録           -->
    <!-- ========================================== -->
    <section id="view-events" class="hidden space-y-5">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
        <!-- 左6列: 面談・研修登録 -->
        <div class="lg:col-span-6 bg-white rounded-xl shadow-sm border border-slate-200 p-5 space-y-4">
          <div class="flex items-center justify-between border-b border-slate-100 pb-3">
            <h2 class="text-base font-bold text-slate-800 flex items-center gap-2">
              <i class="fa-solid fa-handshake text-purple-600"></i>
              <span>面談・研修登録（各時限の最下段・2名分枠）</span>
            </h2>
          </div>

          <form id="interview-form" onsubmit="saveInterview(event)" class="space-y-3.5">
            <input type="hidden" id="interview-id">

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">種別</label>
              <div class="grid grid-cols-2 gap-2">
                <label class="flex items-center justify-center gap-1.5 p-2 rounded-lg border border-purple-300 bg-purple-50 cursor-pointer text-xs font-bold text-purple-900">
                  <input type="radio" name="event-subtype" value="interview" checked onchange="toggleEventSubtypeUI()">
                  <span>面談（〇〇様面談）</span>
                </label>
                <label class="flex items-center justify-center gap-1.5 p-2 rounded-lg border border-indigo-300 bg-indigo-50 cursor-pointer text-xs font-bold text-indigo-900">
                  <input type="radio" name="event-subtype" value="training" onchange="toggleEventSubtypeUI()">
                  <span>研修（〇〇先生・全員研修）</span>
                </label>
              </div>
            </div>

            <div id="interview-family-box">
              <label class="block text-xs font-bold text-slate-700 mb-1">ご家庭の名前 <span class="text-red-500">*</span></label>
              <input type="text" id="interview-family" required placeholder="例：田中（→ 田中様面談 と表示）"
                class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm">
            </div>

            <div id="training-scope-box" class="hidden space-y-2 bg-indigo-50/70 border border-indigo-200 rounded-lg p-3">
              <label class="block text-xs font-bold text-indigo-900">研修対象</label>
              <div class="flex gap-4 text-xs font-bold text-indigo-950">
                <label class="flex items-center gap-1.5 cursor-pointer">
                  <input type="radio" name="training-scope" value="teacher" checked onchange="toggleTrainingScopeUI()">
                  <span>特定の先生（〇〇先生研修）</span>
                </label>
                <label class="flex items-center gap-1.5 cursor-pointer">
                  <input type="radio" name="training-scope" value="all" onchange="toggleTrainingScopeUI()">
                  <span>全員研修</span>
                </label>
              </div>
              <input type="text" id="training-note" placeholder="研修内容メモ（任意）" class="w-full px-2.5 py-1.5 rounded border border-indigo-200 text-xs bg-white">
            </div>

            <div id="interview-teacher-input-box" class="grid grid-cols-1 sm:grid-cols-2 gap-2">
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">講師リストから選択</label>
                <select id="interview-teacher-select" onchange="onInterviewTeacherSelect(this.value)" class="w-full px-2.5 py-2 rounded-lg border border-slate-300 text-xs bg-white"></select>
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">担当先生の名前 <span class="text-red-500">*</span></label>
                <input type="text" id="interview-teacher-name" required placeholder="例：佐藤 健太"
                  class="w-full px-3 py-2 rounded-lg border border-slate-300 text-xs">
              </div>
            </div>

            <div class="grid grid-cols-3 gap-2">
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">日付（任意）</label>
                <input type="date" id="interview-date" onchange="syncDayFromDate('interview-date', 'interview-day')"
                  class="w-full px-2 py-2 rounded-lg border border-slate-300 text-xs bg-white">
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">曜日 <span class="text-red-500">*</span></label>
                <select id="interview-day" class="w-full px-2.5 py-2 rounded-lg border border-slate-300 text-xs bg-white">
                  <option value="mon">月曜</option>
                  <option value="tue">火曜</option>
                  <option value="wed">水曜</option>
                  <option value="thu">木曜</option>
                  <option value="fri">金曜</option>
                  <option value="sat">土曜</option>
                </select>
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">時限 <span class="text-red-500">*</span></label>
                <select id="interview-period" class="w-full px-2.5 py-2 rounded-lg border border-slate-300 text-xs bg-white">
                  <option value="1">1限</option>
                  <option value="2">2限</option>
                  <option value="3" selected>3限</option>
                  <option value="4">4限</option>
                  <option value="5">5限</option>
                </select>
              </div>
            </div>

            <button type="submit" id="event-submit-btn" class="w-full py-2.5 px-4 rounded-lg bg-purple-600 hover:bg-purple-500 text-white font-bold text-sm shadow transition flex items-center justify-center gap-2">
              <i class="fa-solid fa-check"></i>
              <span id="event-submit-text">面談を登録・時間割へ反映</span>
            </button>
          </form>

          <div class="border-t border-slate-100 pt-3">
            <h3 class="text-xs font-bold text-slate-700 mb-2">登録済みの面談・研修一覧</h3>
            <div id="interview-list-container" class="space-y-1.5"></div>
          </div>
        </div>

        <!-- 右6列: 検定等登録 -->
        <div class="lg:col-span-6 bg-white rounded-xl shadow-sm border border-slate-200 p-5 space-y-4">
          <div class="flex items-center justify-between border-b border-slate-100 pb-3">
            <h2 class="text-base font-bold text-slate-800 flex items-center gap-2">
              <i class="fa-solid fa-award text-rose-600"></i>
              <span>検定等登録（指定時限の曜日列全体にカード展開）</span>
            </h2>
          </div>

          <form id="exam-form" onsubmit="saveExam(event)" class="space-y-3.5">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">検定種別 <span class="text-red-500">*</span></label>
                <select id="exam-type" onchange="toggleExamCustomInput()" class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm bg-white font-bold">
                  <option value="漢検">漢検</option>
                  <option value="英検">英検</option>
                  <option value="数検">数検</option>
                  <option value="その他">その他（自由入力）</option>
                </select>
              </div>
              <div id="exam-custom-box" class="hidden">
                <label class="block text-xs font-bold text-slate-700 mb-1">検定・行事名</label>
                <input type="text" id="exam-custom-name" placeholder="例：模擬試験" class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm">
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">備考・メモ（任意）</label>
                <input type="text" id="exam-note" placeholder="例：準会場実施" class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm">
              </div>
            </div>

            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2">
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">日付（任意）</label>
                <input type="date" id="exam-date" onchange="syncDayFromDate('exam-date', 'exam-day')"
                  class="w-full px-2 py-2 rounded-lg border border-slate-300 text-xs bg-white">
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">曜日 <span class="text-red-500">*</span></label>
                <select id="exam-day" class="w-full px-2 py-2 rounded-lg border border-slate-300 text-xs bg-white">
                  <option value="mon">月曜</option>
                  <option value="tue">火曜</option>
                  <option value="wed">水曜</option>
                  <option value="thu">木曜</option>
                  <option value="fri">金曜</option>
                  <option value="sat" selected>土曜</option>
                </select>
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">何限から <span class="text-red-500">*</span></label>
                <select id="exam-start-period" class="w-full px-2 py-2 rounded-lg border border-slate-300 text-xs bg-white">
                  <option value="1" selected>1限から</option>
                  <option value="2">2限から</option>
                  <option value="3">3限から</option>
                  <option value="4">4限から</option>
                  <option value="5">5限から</option>
                </select>
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">何限まで <span class="text-red-500">*</span></label>
                <select id="exam-end-period" class="w-full px-2 py-2 rounded-lg border border-slate-300 text-xs bg-white">
                  <option value="1">1限まで</option>
                  <option value="2" selected>2限まで</option>
                  <option value="3">3限まで</option>
                  <option value="4">4限まで</option>
                  <option value="5">5限まで</option>
                </select>
              </div>
            </div>

            <button type="submit" class="w-full py-2.5 px-4 rounded-lg bg-rose-600 hover:bg-rose-500 text-white font-bold text-sm shadow transition flex items-center justify-center gap-2">
              <i class="fa-solid fa-check"></i>
              <span>検定等を登録・時間割へ反映</span>
            </button>
          </form>

          <div class="border-t border-slate-100 pt-3">
            <h3 class="text-xs font-bold text-slate-700 mb-2">登録済みの検定等一覧</h3>
            <div id="exam-list-container" class="space-y-1.5"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================== -->
    <!-- ビュー 6: 設定（講習期間・時間割表示モード） -->
    <!-- ========================================== -->
    <section id="view-settings" class="hidden space-y-5">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
        <!-- 左5列: 講習期間の設定フォーム -->
        <div class="lg:col-span-5 bg-white rounded-xl shadow-sm border border-slate-200 p-5 space-y-4">
          <div class="flex items-center justify-between border-b border-slate-100 pb-3">
            <h2 class="text-base font-bold text-slate-800 flex items-center gap-2">
              <i class="fa-solid fa-calendar-days text-amber-500"></i>
              <span>講習期間の設定（1番の時間割表と自動連動）</span>
            </h2>
          </div>

          <form id="season-form" onsubmit="saveSeasonPeriod(event)" class="space-y-3.5">
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">講習期間名 <span class="text-red-500">*</span></label>
              <input type="text" id="season-name" required placeholder="例：2026年度 冬期講習期間 / 春期講習"
                class="w-full px-3 py-2 rounded-lg border border-slate-300 focus:ring-2 focus:ring-amber-500 outline-none text-sm">
            </div>

            <div class="grid grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">開始日 <span class="text-red-500">*</span></label>
                <input type="date" id="season-start-date" required
                  class="w-full px-3 py-2 rounded-lg border border-slate-300 text-xs bg-white font-bold">
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">終了日 <span class="text-red-500">*</span></label>
                <input type="date" id="season-end-date" required
                  class="w-full px-3 py-2 rounded-lg border border-slate-300 text-xs bg-white font-bold">
              </div>
            </div>

            <div class="bg-amber-50/80 border border-amber-200 rounded-lg p-3 text-xs text-amber-950 space-y-1">
              <div class="font-bold flex items-center gap-1.5">
                <i class="fa-solid fa-circle-info text-amber-600"></i>
                <span>講習期間中の自動連動ルール</span>
              </div>
              <ul class="list-disc pl-4 space-y-0.5 text-[11px] text-amber-900">
                <li>1番「教室時間割表」で期間内の日付を開くと自動的に<strong>講習時間割（1限〜5限・横3列「月・火・水」/「木・金・土」形式・A3縦表示）</strong>に切り替わります。</li>
                <li>残り日数が2日や1日になった場合も、隣接する通常授業日を自動追加して横3列に整えます。</li>
                <li>講師登録・生徒登録で設定した<strong>通常授業の固定授業</strong>は、講習期間中もそのまま固定枠として維持・反映されます。</li>
              </ul>
            </div>

            <button type="submit" class="w-full py-2.5 px-4 rounded-lg bg-amber-500 hover:bg-amber-600 text-white font-bold text-sm shadow transition flex items-center justify-center gap-2">
              <i class="fa-solid fa-check"></i>
              <span>講習期間を登録・時間割表へ連動</span>
            </button>
          </form>
        </div>

        <!-- 右7列: 登録済み講習期間一覧 -->
        <div class="lg:col-span-7 bg-white rounded-xl shadow-sm border border-slate-200 p-5 space-y-4">
          <div class="flex items-center justify-between border-b border-slate-100 pb-3">
            <h2 class="text-base font-bold text-slate-800 flex items-center gap-2">
              <i class="fa-solid fa-list text-slate-600"></i>
              <span>登録済みの講習期間一覧</span>
            </h2>
            <span id="season-list-count" class="text-xs font-bold text-slate-500">0件登録中</span>
          </div>
          <div id="season-list-container" class="space-y-2.5"></div>
        </div>
      </div>
    </section>

  </main>

  <!-- ========================================== -->
  <!-- モーダル1: 講師枠の追加・編集              -->
  <!-- ========================================== -->
  <div id="booth-modal" class="hidden fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-50 flex items-center justify-center p-4 no-print">
    <div class="bg-white rounded-2xl shadow-xl max-w-md w-full p-5 space-y-4">
      <div class="flex items-center justify-between border-b border-slate-100 pb-3">
        <h3 class="font-bold text-slate-800 text-base flex items-center gap-2">
          <i class="fa-solid fa-chalkboard-user text-blue-600"></i>
          <span>担当講師の設定・変更</span>
        </h3>
        <button onclick="closeBoothModal()" class="text-slate-400 hover:text-slate-600"><i class="fa-solid fa-xmark text-lg"></i></button>
      </div>
      <div id="booth-modal-info" class="text-xs text-slate-600 bg-slate-50 px-3 py-2 rounded-lg border border-slate-200"></div>
      <div class="grid grid-cols-3 gap-2">
        <div>
          <label class="block text-xs font-bold text-red-700 mb-1">席番号（赤文字）</label>
          <input type="text" id="booth-modal-seat-input" placeholder="例：1 / A-1"
            class="w-full px-2.5 py-2 rounded-lg border border-slate-300 text-sm font-bold text-red-600 bg-white focus:ring-2 focus:ring-red-400 outline-none">
        </div>
        <div class="col-span-2">
          <label class="block text-xs font-bold text-slate-700 mb-1">担当する講師を選択</label>
          <select id="booth-modal-teacher-select" class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm bg-white"></select>
        </div>
      </div>
      <div class="flex flex-wrap justify-between gap-2 pt-2">
        <button type="button" id="booth-modal-delete-btn" onclick="deleteBoothFromModal()" class="px-3 py-2 rounded-lg bg-red-50 hover:bg-red-100 text-red-600 text-xs font-bold transition">
          <i class="fa-solid fa-trash-can mr-1"></i>このブースを削除
        </button>
        <div class="flex gap-2 ml-auto">
          <button type="button" onclick="closeBoothModal()" class="px-4 py-2 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold">キャンセル</button>
          <button type="button" onclick="saveBoothFromModal()" class="px-4 py-2 rounded-lg bg-blue-600 hover:bg-blue-500 text-white text-xs font-bold shadow">保存する</button>
        </div>
      </div>
    </div>
  </div>

  <!-- ========================================== -->
  <!-- モーダル2: 生徒枠の手動編集                -->
  <!-- ========================================== -->
  <div id="slot-modal" class="hidden fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-50 flex items-center justify-center p-4 no-print">
    <div class="bg-white rounded-2xl shadow-xl max-w-md w-full p-5 space-y-4">
      <div class="flex items-center justify-between border-b border-slate-100 pb-3">
        <h3 class="font-bold text-slate-800 text-base flex items-center gap-2">
          <i class="fa-solid fa-user-pen text-emerald-600"></i>
          <span>生徒枠の手動編集</span>
        </h3>
        <button onclick="closeSlotModal()" class="text-slate-400 hover:text-slate-600"><i class="fa-solid fa-xmark text-lg"></i></button>
      </div>
      <div id="slot-modal-info" class="text-xs text-slate-600 bg-slate-50 px-3 py-2 rounded-lg border border-slate-200"></div>
      <div class="space-y-3">
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">配置する生徒</label>
          <select id="slot-modal-student-select" onchange="onSlotModalStudentChange()" class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm bg-white"></select>
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">受講科目</label>
          <select id="slot-modal-subject-select" class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm bg-white"></select>
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">区分ラベル</label>
          <select id="slot-modal-tag-select" class="w-full px-3 py-2 rounded-lg border border-slate-300 text-sm bg-white">
            <option value="normal">通常授業</option>
            <option value="fixed">固定担当</option>
            <option value="extra">講習・増コマ</option>
            <option value="makeup">振替授業</option>
          </select>
        </div>
      </div>
      <div class="flex justify-between gap-2 pt-2">
        <button type="button" onclick="clearSlotFromModal()" class="px-3 py-2 rounded-lg bg-slate-100 hover:bg-red-50 text-slate-600 hover:text-red-600 text-xs font-bold">
          空き枠に戻す
        </button>
        <div class="flex gap-2">
          <button type="button" onclick="closeSlotModal()" class="px-4 py-2 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold">キャンセル</button>
          <button type="button" onclick="saveSlotFromModal()" class="px-4 py-2 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-bold shadow">決定する</button>
        </div>
      </div>
    </div>
  </div>

  <!-- ========================================== -->
  <!-- モーダル3: 汎用確認ダイアログ              -->
  <!-- ========================================== -->
  <div id="confirm-modal" class="hidden fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-50 flex items-center justify-center p-4 no-print">
    <div class="bg-white rounded-2xl shadow-xl max-w-sm w-full p-5 space-y-4">
      <h3 id="confirm-modal-title" class="font-bold text-slate-800 text-base">確認</h3>
      <p id="confirm-modal-message" class="text-xs text-slate-600 leading-relaxed"></p>
      <div class="flex justify-end gap-2 pt-2">
        <button type="button" onclick="closeConfirmModal()" class="px-4 py-2 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold">キャンセル</button>
        <button type="button" id="confirm-modal-ok" class="px-4 py-2 rounded-lg bg-red-600 hover:bg-red-500 text-white text-xs font-bold shadow">実行する</button>
      </div>
    </div>
  </div>

  <!-- トースト通知 -->
  <div id="toast-container" class="fixed bottom-4 right-4 z-50 space-y-2 pointer-events-none no-print"></div>

  <script>
    // ==========================================
    // 1. マスタ定数 & アプリケーション状態管理
    // ==========================================
    const STORAGE_KEY = 'tutor_classroom_scheduler_v4';
    const MIN_ROWS_PER_PERIOD = 9;

    const DAYS = [
      { key: 'mon', short: '月', label: '月曜' },
      { key: 'tue', short: '火', label: '火曜' },
      { key: 'wed', short: '水', label: '水曜' },
      { key: 'thu', short: '木', label: '木曜' },
      { key: 'fri', short: '金', label: '金曜' },
      { key: 'sat', short: '土', label: '土曜' },
      { key: 'sun', short: '日', label: '日曜' }
    ];

    const PERIODS = [
      { id: 1, label: '1限', start: '12:40', end: '14:10', time: '12:40〜14:10' },
      { id: 2, label: '2限', start: '14:20', end: '15:50', time: '14:20〜15:50' },
      { id: 3, label: '3限', start: '16:50', end: '18:20', time: '16:50〜18:20' },
      { id: 4, label: '4限', start: '18:30', end: '20:00', time: '18:30〜20:00' },
      { id: 5, label: '5限', start: '20:10', end: '21:40', time: '20:10〜21:40' }
    ];

    const ALL_STANDARD_SUBJECTS = [
      '英語', '数学', '算数', '国語', '理科', '社会',
      '数学I・A', '数学II・B・C', '数学III',
      '現代文', '古文・漢文',
      '物理基礎', '物理', '化学基礎', '化学', '生物基礎', '生物', '地学基礎', '地学',
      '日本史', '世界史', '地理', '情報'
    ];

    const ALL_GRADES = ['小1', '小2', '小3', '小4', '小5', '小6', '中1', '中2', '中3', '高1', '高2', '高3'];

    let appState = {
      baseDateStr: '',
      seasonHalf: 'first',
      teachers: [],
      students: [],
      extraLessons: [],
      interviews: [],
      exams: [],
      seasonPeriods: [],
      schedule: createEmptySchedule(),
      unassigned: []
    };

    let currentBoothModalContext = null;
    let currentSlotModalContext = null;

    function createEmptySchedule() {
      const sch = {};
      DAYS.forEach(d => {
        sch[d.key] = {};
        PERIODS.forEach(p => {
          sch[d.key][p.id] = [];
        });
      });
      return sch;
    }

    function escapeHtml(str) {
      if (str === null || str === undefined) return '';
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#039;');
    }

    function generateId(prefix = 'id') {
      return `${prefix}_${Date.now()}_${Math.random().toString(36).slice(2, 7)}`;
    }

    function getAllKnownSubjects() {
      const custom = [];
      (appState.teachers || []).forEach(t => {
        (t.subjects || []).forEach(s => {
          if (!ALL_STANDARD_SUBJECTS.includes(s) && !custom.includes(s)) custom.push(s);
        });
      });
      return [...ALL_STANDARD_SUBJECTS, ...custom];
    }

    // ==========================================
    // 2. ローカルストレージ永続化 & トースト通知
    // ==========================================
    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
      } catch (e) {
        console.error('保存エラー:', e);
      }
    }

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          appState = {
            baseDateStr: parsed.baseDateStr || formatDateISO(new Date()),
            seasonHalf: parsed.seasonHalf || 'first',
            teachers: Array.isArray(parsed.teachers) ? parsed.teachers : [],
            students: Array.isArray(parsed.students) ? parsed.students : [],
            extraLessons: Array.isArray(parsed.extraLessons) ? parsed.extraLessons : [],
            interviews: Array.isArray(parsed.interviews) ? parsed.interviews : [],
            exams: Array.isArray(parsed.exams) ? parsed.exams : [],
            seasonPeriods: Array.isArray(parsed.seasonPeriods) ? parsed.seasonPeriods : [],
            schedule: parsed.schedule || createEmptySchedule(),
            unassigned: Array.isArray(parsed.unassigned) ? parsed.unassigned : []
          };
          DAYS.forEach(d => {
            if (!appState.schedule[d.key]) appState.schedule[d.key] = {};
            PERIODS.forEach(p => {
              if (!Array.isArray(appState.schedule[d.key][p.id])) {
                appState.schedule[d.key][p.id] = [];
              }
            });
          });
        } else {
          appState.baseDateStr = formatDateISO(new Date());
        }
      } catch (e) {
        console.error('読込エラー:', e);
        appState.baseDateStr = formatDateISO(new Date());
      }
    }

    function showToast(message, type = 'info') {
      const container = document.getElementById('toast-container');
      if (!container) return;
      const colors = {
        info: 'bg-slate-800 text-white border-slate-700',
        success: 'bg-emerald-700 text-white border-emerald-600',
        warning: 'bg-amber-600 text-white border-amber-500',
        error: 'bg-red-700 text-white border-red-600'
      };
      const el = document.createElement('div');
      el.className = `pointer-events-auto px-4 py-2.5 rounded-xl border shadow-lg text-xs sm:text-sm font-bold flex items-center gap-2 transition-all transform translate-y-0 opacity-100 ${colors[type] || colors.info}`;
      el.innerHTML = `<i class="fa-solid fa-circle-info"></i><span>${escapeHtml(message)}</span>`;
      container.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        el.style.transform = 'translateY(8px)';
        setTimeout(() => el.remove(), 250);
      }, 2800);
    }

    function openConfirmModal(title, message, onConfirm) {
      document.getElementById('confirm-modal-title').textContent = title;
      document.getElementById('confirm-modal-message').textContent = message;
      const okBtn = document.getElementById('confirm-modal-ok');
      okBtn.onclick = () => {
        closeConfirmModal();
        onConfirm();
      };
      document.getElementById('confirm-modal').classList.remove('hidden');
    }

    function closeConfirmModal() {
      document.getElementById('confirm-modal').classList.add('hidden');
    }

    // ==========================================
    // 3. カレンダー日付計算・講習期間連動判定
    // ==========================================
    function formatDateISO(d) {
      const y = d.getFullYear();
      const m = String(d.getMonth() + 1).padStart(2, '0');
      const day = String(d.getDate()).padStart(2, '0');
      return `${y}-${m}-${day}`;
    }

    function parseISODate(isoStr) {
      if (!isoStr) return new Date();
      const [y, m, d] = isoStr.split('-').map(Number);
      return new Date(y, (m || 1) - 1, d || 1);
    }

    function getWeekDatesInfo(baseIso) {
      const base = parseISODate(baseIso);
      const dayOfWeek = base.getDay(); // 0:Sun, 1:Mon ... 6:Sat
      const diffToMon = (dayOfWeek === 0) ? -6 : (1 - dayOfWeek);
      const monday = new Date(base);
      monday.setDate(base.getDate() + diffToMon);

      const weekDays = DAYS.map((d, idx) => {
        const dt = new Date(monday);
        dt.setDate(monday.getDate() + idx);
        const iso = formatDateISO(dt);
        return {
          key: d.key,
          short: d.short,
          label: d.label,
          iso,
          month: dt.getMonth() + 1,
          dayNum: dt.getDate(),
          displayDate: `${dt.getMonth() + 1}月${dt.getDate()}日`
        };
      });

      const thursday = weekDays[3];
      const thursdayDate = parseISODate(thursday.iso);
      const year = thursdayDate.getFullYear();
      const month = thursdayDate.getMonth() + 1;
      const weekOfMonth = Math.ceil(thursdayDate.getDate() / 7);

      return { year, month, weekOfMonth, weekDays };
    }

    function getActiveSeasonForWeek(weekDays) {
      if (!appState.seasonPeriods || appState.seasonPeriods.length === 0) return null;
      const weekStart = weekDays[0].iso;
      const weekEnd = weekDays[weekDays.length - 1].iso;
      return appState.seasonPeriods.find(sp => sp.startDate <= weekEnd && sp.endDate >= weekStart) || null;
    }

    function isDateInSeason(isoStr, season) {
      if (!season || !isoStr) return false;
      return isoStr >= season.startDate && isoStr <= season.endDate;
    }

    // 講習期間中の横3列構成を生成（残り2日・1日の場合は通常授業日を追加して3列に整形）
    function getSeasonThreeColumnGroups(weekDays, season) {
      const groups = [];
      const firstSlice = weekDays.slice(0, 3); // 月・火・水
      const secondSlice = weekDays.slice(3, 6); // 木・金・土
      const sunDay = weekDays[6]; // 日

      const hasSeasonInFirst = firstSlice.some(d => isDateInSeason(d.iso, season));
      const hasSeasonInSecond = secondSlice.some(d => isDateInSeason(d.iso, season));
      const hasSeasonOnSun = sunDay && isDateInSeason(sunDay.iso, season);

      if (hasSeasonInFirst) {
        groups.push({
          key: 'first',
          label: '月・火・水',
          days: firstSlice.map(d => ({ ...d, isSupplementNormal: !isDateInSeason(d.iso, season) }))
        });
      }
      if (hasSeasonInSecond) {
        groups.push({
          key: 'second',
          label: '木・金・土',
          days: secondSlice.map(d => ({ ...d, isSupplementNormal: !isDateInSeason(d.iso, season) }))
        });
      }
      if (hasSeasonOnSun) {
        // 日曜が含まれる場合、前後の通常授業日（土曜＋翌週月曜）を追加して3列に整える
        const nextMonDate = parseISODate(sunDay.iso);
        nextMonDate.setDate(nextMonDate.getDate() + 1);
        const nextMonIso = formatDateISO(nextMonDate);
        const nextMonObj = {
          key: 'mon',
          short: '月',
          label: '月曜',
          iso: nextMonIso,
          month: nextMonDate.getMonth() + 1,
          dayNum: nextMonDate.getDate(),
          displayDate: `${nextMonDate.getMonth() + 1}月${nextMonDate.getDate()}日`,
          isSupplementNormal: !isDateInSeason(nextMonIso, season)
        };
        const satObj = {
          ...weekDays[5],
          isSupplementNormal: !isDateInSeason(weekDays[5].iso, season)
        };
        groups.push({
          key: 'third',
          label: '土・日・月（補完3列）',
          days: [satObj, { ...sunDay, isSupplementNormal: false }, nextMonObj]
        });
      }

      if (groups.length === 0) {
        groups.push({
          key: 'first',
          label: '月・火・水',
          days: firstSlice.map(d => ({ ...d, isSupplementNormal: !isDateInSeason(d.iso, season) }))
        });
      }
      return groups;
    }

    function shiftWeek(daysOffset) {
      const d = parseISODate(appState.baseDateStr);
      d.setDate(d.getDate() + daysOffset);
      appState.baseDateStr = formatDateISO(d);
      saveState();
      updateCalendarHeaderUI();
      renderTimetable();
    }

    function resetToTodayWeek() {
      appState.baseDateStr = formatDateISO(new Date());
      saveState();
      updateCalendarHeaderUI();
      renderTimetable();
    }

    function onDatePickerChange(val) {
      if (!val) return;
      appState.baseDateStr = val;
      saveState();
      updateCalendarHeaderUI();
      renderTimetable();
    }

    function setSeasonHalf(halfKey) {
      appState.seasonHalf = halfKey;
      saveState();
      updateCalendarHeaderUI();
      renderTimetable();
    }

    function updateCalendarHeaderUI() {
      const picker = document.getElementById('calendar-date-picker');
      if (picker) picker.value = appState.baseDateStr;

      const info = getWeekDatesInfo(appState.baseDateStr);
      const summaryBadge = document.getElementById('week-summary-badge');
      const yearTitle = document.getElementById('sheet-year-title');
      const weekTitle = document.getElementById('sheet-week-title');

      if (summaryBadge) summaryBadge.textContent = `${info.year}年 ${info.month}月 ${info.weekOfMonth}週目`;
      if (yearTitle) yearTitle.textContent = `${info.year}年度 時間割`;
      if (weekTitle) weekTitle.textContent = `${info.month}月　${info.weekOfMonth}週目`;

      const activeSeason = getActiveSeasonForWeek(info.weekDays);
      const seasonControls = document.getElementById('season-mode-controls');
      const dynStyle = document.getElementById('dynamic-print-orientation');
      const sheetWrapper = document.getElementById('timetable-sheet-wrapper');

      if (activeSeason) {
        if (seasonControls) seasonControls.classList.remove('hidden');
        const badge = document.getElementById('season-mode-badge');
        if (badge) {
          badge.innerHTML = `<i class="fa-solid fa-sun text-amber-600 mr-1"></i>${escapeHtml(activeSeason.name)} (1〜5限・横3列・A3縦表示)`;
        }

        const groups = getSeasonThreeColumnGroups(info.weekDays, activeSeason);
        const validKeys = groups.map(g => g.key);
        if (!validKeys.includes(appState.seasonHalf)) {
          appState.seasonHalf = validKeys[0];
        }

        ['first', 'second', 'third'].forEach(k => {
          const btn = document.getElementById(`btn-season-half-${k}`);
          const grp = groups.find(g => g.key === k);
          if (!btn) return;
          if (!grp) {
            btn.classList.add('hidden');
          } else {
            btn.classList.remove('hidden');
            btn.textContent = grp.label;
            if (appState.seasonHalf === k) {
              btn.className = 'px-2 py-0.5 rounded bg-amber-500 text-white';
            } else {
              btn.className = 'px-2 py-0.5 rounded text-slate-700 hover:bg-amber-50';
            }
          }
        });

        // 講習期間中はA3縦向き（A3 portrait）印刷・縦長表示へ自動切替
        document.body.classList.add('print-season-portrait');
        if (sheetWrapper) {
          sheetWrapper.classList.add('max-w-[1120px]');
        }
        if (dynStyle) {
          dynStyle.textContent = `@media print { @page { size: A3 portrait; margin: 4mm; } }`;
        }
      } else {
        if (seasonControls) seasonControls.classList.add('hidden');
        document.body.classList.remove('print-season-portrait');
        if (sheetWrapper) {
          sheetWrapper.classList.remove('max-w-[1120px]');
        }
        if (dynStyle) {
          dynStyle.textContent = `@media print { @page { size: A3 landscape; margin: 4mm; } }`;
        }
      }
    }

    function syncDayFromDate(dateInputId, daySelectId) {
      const val = document.getElementById(dateInputId)?.value;
      if (!val) return;
      const dt = parseISODate(val);
      const map = ['sun', 'mon', 'tue', 'wed', 'thu', 'fri', 'sat'];
      const key = map[dt.getDay()];
      const sel = document.getElementById(daySelectId);
      if (sel && Array.from(sel.options).some(o => o.value === key)) {
        sel.value = key;
      }
    }

    // ==========================================
    // 4. タブ切り替え & 初期フォーム要素構築
    // ==========================================
    function switchTab(tabName) {
      const views = ['timetable', 'teachers', 'students', 'extra', 'events', 'settings'];
      views.forEach(v => {
        const viewEl = document.getElementById(`view-${v}`);
        const btnEl = document.getElementById(`tab-btn-${v}`);
        if (!viewEl || !btnEl) return;
        if (v === tabName) {
          viewEl.classList.remove('hidden');
          btnEl.className = 'flex-1 min-w-[140px] py-2 px-3 rounded-lg font-bold text-xs sm:text-sm transition flex items-center justify-center gap-1.5 bg-blue-600 text-white shadow-sm';
        } else {
          viewEl.classList.add('hidden');
          btnEl.className = 'flex-1 min-w-[140px] py-2 px-3 rounded-lg font-bold text-xs sm:text-sm transition flex items-center justify-center gap-1.5 text-slate-600 hover:bg-slate-100';
        }
      });

      if (tabName === 'timetable') {
        updateCalendarHeaderUI();
        renderTimetable();
      } else if (tabName === 'teachers') {
        renderTeacherStudentChecklist();
        renderTeachersList();
      } else if (tabName === 'students') {
        renderStudentsList();
      } else if (tabName === 'extra') {
        refreshExtraSelectors();
        renderExtraList();
      } else if (tabName === 'events') {
        refreshEventSelectors();
        renderInterviewsList();
        renderExamsList();
      } else if (tabName === 'settings') {
        renderSeasonPeriodsList();
      }
    }

    function updateBadges() {
      const setTxt = (id, val) => { const el = document.getElementById(id); if (el) el.textContent = val; };
      setTxt('badge-teachers', appState.teachers.length);
      setTxt('badge-students', appState.students.length);
      setTxt('badge-extra', appState.extraLessons.length);
      setTxt('badge-events', appState.interviews.length + appState.exams.length);
      setTxt('badge-settings', appState.seasonPeriods.length);
    }

    function initSubjectSelectors() {
      const tSubBox = document.getElementById('teacher-subjects-container');
      if (tSubBox) {
        tSubBox.innerHTML = ALL_STANDARD_SUBJECTS.map(sub => `
          <label class="flex items-center gap-1 cursor-pointer truncate" title="${escapeHtml(sub)}">
            <input type="checkbox" name="t-subject" value="${escapeHtml(sub)}" ${['英語', '数学'].includes(sub) ? 'checked' : ''}>
            <span class="truncate">${escapeHtml(sub)}</span>
          </label>
        `).join('');
      }

      const sFixedList = document.getElementById('student-fixed-slots-list');
      if (sFixedList && sFixedList.children.length === 0) {
        addStudentFixedSlotRow();
      }
      const sSubList = document.getElementById('student-subjects-list');
      if (sSubList && sSubList.children.length === 0) {
        addStudentSubjectRow('英語', 1);
      }

      refreshExtraSelectors();
      refreshEventSelectors();
      renderTeachersList();
      renderStudentsList();
      renderExtraList();
      renderInterviewsList();
      renderExamsList();
      renderSeasonPeriodsList();
    }

    // ==========================================
    // 5. 講師登録・管理
    // ==========================================
    function selectTeacherGrades(group) {
      const boxes = document.querySelectorAll('input[name="t-grade"]');
      boxes.forEach(b => {
        if (group === 'all') b.checked = true;
        else if (group === 'none') b.checked = false;
        else if (group === 'elem') b.checked = b.value.startsWith('小');
        else if (group === 'jr') b.checked = b.value.startsWith('中');
        else if (group === 'high') b.checked = b.value.startsWith('高');
      });
    }

    function selectTeacherSubjects(mode) {
      const checked = (mode === 'all');
      document.querySelectorAll('input[name="t-subject"]').forEach(b => {
        b.checked = checked;
      });
    }

    function toggleTeacherOtherSubjectInput() {
      const chk = document.getElementById('t-subject-other-check');
      const txt = document.getElementById('t-subject-other-text');
      if (!chk || !txt) return;
      txt.disabled = !chk.checked;
      if (chk.checked) txt.focus();
    }

    function addTeacherFixedScheduleRow(data = {}) {
      const container = document.getElementById('teacher-fixed-schedules-list');
      if (!container) return;
      const row = document.createElement('div');
      row.className = 'flex flex-wrap items-center gap-1.5 bg-white p-1.5 rounded border border-blue-200 text-xs';
      const mode = data.mode || 'weekly';
      row.innerHTML = `
        <select class="t-fs-mode px-1.5 py-1 rounded border border-slate-300 bg-white" onchange="toggleTeacherFixedRowMode(this)">
          <option value="weekly" ${mode === 'weekly' ? 'selected' : ''}>毎週</option>
          <option value="date" ${mode === 'date' ? 'selected' : ''}>特定日</option>
        </select>
        <select class="t-fs-day px-1.5 py-1 rounded border border-slate-300 bg-white ${mode === 'date' ? 'hidden' : ''}">
          ${DAYS.slice(0, 6).map(d => `<option value="${d.key}" ${data.day === d.key ? 'selected' : ''}>${d.label}</option>`).join('')}
        </select>
        <input type="date" class="t-fs-date px-1.5 py-1 rounded border border-slate-300 bg-white ${mode === 'weekly' ? 'hidden' : ''}" value="${data.dateStr || ''}">
        <select class="t-fs-period px-1.5 py-1 rounded border border-slate-300 bg-white">
          ${PERIODS.map(p => `<option value="${p.id}" ${Number(data.period || 3) === p.id ? 'selected' : ''}>${p.label}</option>`).join('')}
        </select>
        <button type="button" onclick="this.parentElement.remove()" class="ml-auto text-slate-400 hover:text-red-500 px-1">
          <i class="fa-solid fa-xmark"></i>
        </button>
      `;
      container.appendChild(row);
    }

    function toggleTeacherFixedRowMode(sel) {
      const row = sel.parentElement;
      const daySel = row.querySelector('.t-fs-day');
      const dateInp = row.querySelector('.t-fs-date');
      if (sel.value === 'date') {
        daySel.classList.add('hidden');
        dateInp.classList.remove('hidden');
      } else {
        daySel.classList.remove('hidden');
        dateInp.classList.add('hidden');
      }
    }

    function renderTeacherStudentChecklist(selectedIds = [], fixedRules = {}) {
      const container = document.getElementById('teacher-students-checklist');
      if (!container) return;
      if (appState.students.length === 0) {
        container.innerHTML = `<div class="text-slate-400 italic py-1">先に「3. 生徒登録・管理」で生徒を登録するとここで固定担当を指定できます。</div>`;
        return;
      }

      const knownSubjects = getAllKnownSubjects();
      container.innerHTML = appState.students.map(st => {
        const checked = selectedIds.includes(st.id);
        const rule = fixedRules[st.id] || {};
        return `
          <div class="bg-white p-2 rounded border border-red-200 space-y-1">
            <label class="flex items-center gap-1.5 font-bold text-slate-800 cursor-pointer">
              <input type="checkbox" class="t-assigned-st" value="${st.id}" ${checked ? 'checked' : ''}
                onchange="this.closest('div').querySelector('.t-st-rule-box').classList.toggle('hidden', !this.checked)">
              <span>${escapeHtml(st.name)}（${escapeHtml(st.grade)}）</span>
            </label>
            <div class="t-st-rule-box ${checked ? '' : 'hidden'} pl-4 flex flex-wrap items-center gap-1.5 text-[11px]">
              <select class="t-st-day px-1.5 py-0.5 rounded border border-slate-300 bg-slate-50">
                <option value="">曜日指定なし</option>
                ${DAYS.slice(0, 6).map(d => `<option value="${d.key}" ${rule.day === d.key ? 'selected' : ''}>${d.label}</option>`).join('')}
              </select>
              <select class="t-st-period px-1.5 py-0.5 rounded border border-slate-300 bg-slate-50">
                <option value="">時限指定なし</option>
                ${PERIODS.map(p => `<option value="${p.id}" ${Number(rule.period) === p.id ? 'selected' : ''}>${p.label}</option>`).join('')}
              </select>
              <select class="t-st-subject px-1.5 py-0.5 rounded border border-slate-300 bg-slate-50">
                <option value="">科目指定なし</option>
                ${knownSubjects.map(sub => `<option value="${escapeHtml(sub)}" ${rule.subject === sub ? 'selected' : ''}>${escapeHtml(sub)}</option>`).join('')}
              </select>
            </div>
          </div>
        `;
      }).join('');
    }

    function saveTeacher(event) {
      event.preventDefault();
      const id = document.getElementById('teacher-id').value;
      const name = document.getElementById('teacher-name').value.trim();
      if (!name) return;

      const grades = Array.from(document.querySelectorAll('input[name="t-grade"]:checked')).map(el => el.value);
      const baseSubjects = Array.from(document.querySelectorAll('input[name="t-subject"]:checked')).map(el => el.value);
      const otherChecked = document.getElementById('t-subject-other-check')?.checked;
      const otherRaw = (document.getElementById('t-subject-other-text')?.value || '').trim();
      const customSubjects = (otherChecked && otherRaw)
        ? otherRaw.split(/[,、・\s]+/).map(s => s.trim()).filter(Boolean)
        : [];
      const subjects = Array.from(new Set([...baseSubjects, ...customSubjects]));
      const days = Array.from(document.querySelectorAll('input[name="t-day"]:checked')).map(el => el.value);
      const periods = Array.from(document.querySelectorAll('input[name="t-period"]:checked')).map(el => Number(el.value));

      if (grades.length === 0 || subjects.length === 0 || days.length === 0 || periods.length === 0) {
        showToast('担当可能学年・科目・出勤曜日・コマをそれぞれ1つ以上選択してください', 'warning');
        return;
      }

      const fixedSchedules = Array.from(document.querySelectorAll('#teacher-fixed-schedules-list > div')).map(row => {
        const mode = row.querySelector('.t-fs-mode').value;
        const day = row.querySelector('.t-fs-day').value;
        const dateStr = row.querySelector('.t-fs-date').value;
        const period = Number(row.querySelector('.t-fs-period').value);
        return { mode, day, dateStr, period };
      });

      const assignedStudentIds = [];
      const fixedStudentRules = {};
      document.querySelectorAll('#teacher-students-checklist > div').forEach(box => {
        const chk = box.querySelector('.t-assigned-st');
        if (chk && chk.checked) {
          const stId = chk.value;
          assignedStudentIds.push(stId);
          const dVal = box.querySelector('.t-st-day').value;
          const pVal = box.querySelector('.t-st-period').value;
          const sVal = box.querySelector('.t-st-subject').value;
          if (dVal || pVal || sVal) {
            fixedStudentRules[stId] = {
              day: dVal || '',
              period: pVal ? Number(pVal) : '',
              subject: sVal || ''
            };
          }
        }
      });

      const teacherData = {
        id: id || generateId('tc'),
        name,
        grades,
        subjects,
        days,
        periods,
        fixedSchedules,
        assignedStudentIds,
        fixedStudentRules
      };

      if (id) {
        const idx = appState.teachers.findIndex(t => t.id === id);
        if (idx >= 0) appState.teachers[idx] = teacherData;
        showToast(`${name} 先生の情報を更新しました`, 'success');
      } else {
        appState.teachers.push(teacherData);
        showToast(`${name} 先生を登録しました`, 'success');
      }

      saveState();
      resetTeacherForm();
      renderTeachersList();
      updateBadges();
      // 講師登録・更新内容を即座に時間割へ反映
      runWeeklyAutoSchedule();
      showToast(`${name} 先生の情報を時間割へ反映しました`, 'success');
    }

    function editTeacher(teacherId) {
      const t = appState.teachers.find(x => x.id === teacherId);
      if (!t) return;

      document.getElementById('teacher-id').value = t.id;
      document.getElementById('teacher-name').value = t.name;

      document.querySelectorAll('input[name="t-grade"]').forEach(el => {
        el.checked = (t.grades || []).includes(el.value);
      });
      document.querySelectorAll('input[name="t-subject"]').forEach(el => {
        el.checked = (t.subjects || []).includes(el.value);
      });

      const customSubs = (t.subjects || []).filter(s => !ALL_STANDARD_SUBJECTS.includes(s));
      const otherChk = document.getElementById('t-subject-other-check');
      const otherTxt = document.getElementById('t-subject-other-text');
      if (otherChk && otherTxt) {
        otherChk.checked = customSubs.length > 0;
        otherTxt.disabled = customSubs.length === 0;
        otherTxt.value = customSubs.join(', ');
      }

      document.querySelectorAll('input[name="t-day"]').forEach(el => {
        el.checked = (t.days || []).includes(el.value);
      });
      document.querySelectorAll('input[name="t-period"]').forEach(el => {
        el.checked = (t.periods || []).includes(Number(el.value));
      });

      const fsList = document.getElementById('teacher-fixed-schedules-list');
      if (fsList) {
        fsList.innerHTML = '';
        (t.fixedSchedules || []).forEach(fs => addTeacherFixedScheduleRow(fs));
      }

      renderTeacherStudentChecklist(t.assignedStudentIds || [], t.fixedStudentRules || {});

      document.getElementById('teacher-form-title').innerHTML = '<i class="fa-solid fa-pen-to-square text-blue-600"></i><span>講師情報の編集</span>';
      document.getElementById('teacher-submit-text').textContent = '変更を保存する';
      document.getElementById('teacher-cancel-edit').classList.remove('hidden');
    }

    function resetTeacherForm() {
      const formEl = document.getElementById('teacher-form');
      if (formEl) formEl.reset();
      const idEl = document.getElementById('teacher-id');
      if (idEl) idEl.value = '';
      const otherChk = document.getElementById('t-subject-other-check');
      const otherTxt = document.getElementById('t-subject-other-text');
      if (otherChk) otherChk.checked = false;
      if (otherTxt) {
        otherTxt.value = '';
        otherTxt.disabled = true;
      }
      const fsList = document.getElementById('teacher-fixed-schedules-list');
      if (fsList) fsList.innerHTML = '';
      const titleEl = document.getElementById('teacher-form-title');
      if (titleEl) titleEl.innerHTML = '<i class="fa-solid fa-user-plus text-blue-600"></i><span>新規講師の登録</span>';
      const subEl = document.getElementById('teacher-submit-text');
      if (subEl) subEl.textContent = '講師を登録・時間割へ反映';
      const cancelEl = document.getElementById('teacher-cancel-edit');
      if (cancelEl) cancelEl.classList.add('hidden');
      renderTeacherStudentChecklist();
    }

    function deleteTeacher(teacherId) {
      const t = appState.teachers.find(x => x.id === teacherId);
      if (!t) return;
      openConfirmModal('講師の削除', `${t.name} 先生を削除しますか？`, () => {
        appState.teachers = appState.teachers.filter(x => x.id !== teacherId);
        saveState();
        renderTeachersList();
        updateBadges();
        showToast(`${t.name} 先生を削除しました`, 'info');
      });
    }

    function renderTeachersList() {
      const container = document.getElementById('teacher-list-container');
      const countEl = document.getElementById('teacher-list-count');
      if (countEl) countEl.textContent = `${appState.teachers.length}名登録中`;
      if (!container) return;

      if (appState.teachers.length === 0) {
        container.innerHTML = `<div class="col-span-full text-center py-8 text-xs text-slate-400">登録されている講師がいません。左側のフォームから登録してください。</div>`;
        return;
      }

      container.innerHTML = appState.teachers.map(t => {
        const dayLabels = (t.days || []).map(dk => DAYS.find(d => d.key === dk)?.short || dk).join('・');
        const periodLabels = (t.periods || []).map(p => `${p}限`).join('・');
        return `
          <div class="border border-slate-200 rounded-xl p-3.5 bg-slate-50/50 space-y-2">
            <div class="flex items-start justify-between gap-2">
              <div>
                <div class="font-extrabold text-sm text-slate-900">${escapeHtml(t.name)} 先生</div>
                <div class="text-[11px] text-slate-500 mt-0.5">出勤: ${escapeHtml(dayLabels)} / ${escapeHtml(periodLabels)}</div>
              </div>
              <div class="flex gap-1">
                <button onclick="editTeacher('${t.id}')" class="px-2 py-1 rounded bg-white border border-slate-300 hover:bg-blue-50 text-blue-600 text-xs font-bold">編集</button>
                <button onclick="deleteTeacher('${t.id}')" class="px-2 py-1 rounded bg-white border border-slate-300 hover:bg-red-50 text-red-600 text-xs font-bold">削除</button>
              </div>
            </div>
            <div class="flex flex-wrap gap-1">
              ${(t.grades || []).map(g => `<span class="px-1.5 py-0.5 rounded bg-slate-200 text-slate-700 text-[10px] font-bold">${escapeHtml(g)}</span>`).join('')}
            </div>
            <div class="flex flex-wrap gap-1">
              ${(t.subjects || []).map(s => `<span class="px-1.5 py-0.5 rounded bg-blue-100 text-blue-800 text-[10px] font-bold">${escapeHtml(s)}</span>`).join('')}
            </div>
          </div>
        `;
      }).join('');
    }

    // ==========================================
    // 6. 生徒登録・管理
    // ==========================================
    function addStudentFixedSlotRow(data = {}) {
      const container = document.getElementById('student-fixed-slots-list');
      if (!container) return;
      const knownSubjects = getAllKnownSubjects();
      const row = document.createElement('div');
      row.className = 'flex flex-wrap items-center gap-1.5 bg-white p-1.5 rounded border border-emerald-200 text-xs';
      row.innerHTML = `
        <select class="s-fs-day px-1.5 py-1 rounded border border-slate-300 bg-white">
          <option value="">曜日</option>
          ${DAYS.slice(0, 6).map(d => `<option value="${d.key}" ${data.day === d.key ? 'selected' : ''}>${d.label}</option>`).join('')}
        </select>
        <select class="s-fs-period px-1.5 py-1 rounded border border-slate-300 bg-white">
          <option value="">時限</option>
          ${PERIODS.map(p => `<option value="${p.id}" ${Number(data.period) === p.id ? 'selected' : ''}>${p.label}</option>`).join('')}
        </select>
        <select class="s-fs-subject px-1.5 py-1 rounded border border-slate-300 bg-white flex-1 min-w-[90px]">
          ${knownSubjects.map(sub => `<option value="${escapeHtml(sub)}" ${(data.subject || '英語') === sub ? 'selected' : ''}>${escapeHtml(sub)}</option>`).join('')}
        </select>
        <button type="button" onclick="this.parentElement.remove()" class="text-slate-400 hover:text-red-500 px-1">
          <i class="fa-solid fa-xmark"></i>
        </button>
      `;
      container.appendChild(row);
    }

    function addStudentSubjectRow(defaultSub = '英語', defaultCount = 1) {
      const container = document.getElementById('student-subjects-list');
      if (!container) return;
      const knownSubjects = getAllKnownSubjects();
      const row = document.createElement('div');
      row.className = 'flex items-center gap-1.5 bg-white p-1.5 rounded border border-slate-200 text-xs';
      row.innerHTML = `
        <select class="s-sub-name px-2 py-1 rounded border border-slate-300 bg-white flex-1">
          ${knownSubjects.map(sub => `<option value="${escapeHtml(sub)}" ${defaultSub === sub ? 'selected' : ''}>${escapeHtml(sub)}</option>`).join('')}
        </select>
        <select class="s-sub-count px-2 py-1 rounded border border-slate-300 bg-white">
          ${[1, 2, 3, 4, 5].map(n => `<option value="${n}" ${Number(defaultCount) === n ? 'selected' : ''}>週${n}コマ</option>`).join('')}
        </select>
        <button type="button" onclick="this.parentElement.remove()" class="text-slate-400 hover:text-red-500 px-1">
          <i class="fa-solid fa-xmark"></i>
        </button>
      `;
      container.appendChild(row);
    }

    function saveStudent(event) {
      event.preventDefault();
      const id = document.getElementById('student-id').value;
      const name = document.getElementById('student-name').value.trim();
      const grade = document.getElementById('student-grade').value;
      if (!name) return;

      const fixedSlots = [];
      document.querySelectorAll('#student-fixed-slots-list > div').forEach(row => {
        const day = row.querySelector('.s-fs-day').value;
        const period = Number(row.querySelector('.s-fs-period').value);
        const subject = row.querySelector('.s-fs-subject').value;
        if (day && period && subject) {
          fixedSlots.push({ day, period, subject });
        }
      });

      const subjectEntries = [];
      document.querySelectorAll('#student-subjects-list > div').forEach(row => {
        const subject = row.querySelector('.s-sub-name').value;
        const count = Number(row.querySelector('.s-sub-count').value) || 1;
        if (subject) subjectEntries.push({ subject, count });
      });

      const days = Array.from(document.querySelectorAll('input[name="s-day"]:checked')).map(el => el.value);
      const periods = Array.from(document.querySelectorAll('input[name="s-period"]:checked')).map(el => Number(el.value));

      if (days.length === 0 || periods.length === 0) {
        showToast('通塾可能曜日・時間帯をそれぞれ1つ以上選択してください', 'warning');
        return;
      }

      const subjects = Array.from(new Set([
        ...fixedSlots.map(f => f.subject),
        ...subjectEntries.map(e => e.subject)
      ]));

      const studentData = {
        id: id || generateId('st'),
        name,
        grade,
        fixedSlots,
        subjectEntries,
        subjects,
        days,
        periods
      };

      if (id) {
        const idx = appState.students.findIndex(s => s.id === id);
        if (idx >= 0) appState.students[idx] = studentData;
        showToast(`${name} さんの情報を更新しました`, 'success');
      } else {
        appState.students.push(studentData);
        showToast(`${name} さんを登録しました`, 'success');
      }

      saveState();
      resetStudentForm();
      renderStudentsList();
      updateBadges();
    }

    function editStudent(studentId) {
      const s = appState.students.find(x => x.id === studentId);
      if (!s) return;

      document.getElementById('student-id').value = s.id;
      document.getElementById('student-name').value = s.name;
      document.getElementById('student-grade').value = s.grade;

      const fsList = document.getElementById('student-fixed-slots-list');
      if (fsList) {
        fsList.innerHTML = '';
        (s.fixedSlots || []).forEach(fs => addStudentFixedSlotRow(fs));
        if ((s.fixedSlots || []).length === 0) addStudentFixedSlotRow();
      }

      const subList = document.getElementById('student-subjects-list');
      if (subList) {
        subList.innerHTML = '';
        (s.subjectEntries || []).forEach(se => addStudentSubjectRow(se.subject, se.count));
      }

      document.querySelectorAll('input[name="s-day"]').forEach(el => {
        el.checked = (s.days || []).includes(el.value);
      });
      document.querySelectorAll('input[name="s-period"]').forEach(el => {
        el.checked = (s.periods || []).includes(Number(el.value));
      });

      document.getElementById('student-form-title').innerHTML = '<i class="fa-solid fa-pen-to-square text-emerald-600"></i><span>生徒情報の編集</span>';
      document.getElementById('student-submit-text').textContent = '変更を保存する';
      document.getElementById('student-cancel-edit').classList.remove('hidden');
    }

    function resetStudentForm() {
      const formEl = document.getElementById('student-form');
      if (formEl) formEl.reset();
      const idEl = document.getElementById('student-id');
      if (idEl) idEl.value = '';
      const fsList = document.getElementById('student-fixed-slots-list');
      if (fsList) {
        fsList.innerHTML = '';
        addStudentFixedSlotRow();
      }
      const subList = document.getElementById('student-subjects-list');
      if (subList) {
        subList.innerHTML = '';
        addStudentSubjectRow('英語', 1);
      }
      document.getElementById('student-form-title').innerHTML = '<i class="fa-solid fa-user-plus text-emerald-600"></i><span>新規生徒の登録</span>';
      document.getElementById('student-submit-text').textContent = '生徒を登録・固定枠を反映';
      document.getElementById('student-cancel-edit').classList.add('hidden');
    }

    function deleteStudent(studentId) {
      const s = appState.students.find(x => x.id === studentId);
      if (!s) return;
      openConfirmModal('生徒の削除', `${s.name} さんを削除しますか？`, () => {
        appState.students = appState.students.filter(x => x.id !== studentId);
        saveState();
        renderStudentsList();
        updateBadges();
        showToast(`${s.name} さんを削除しました`, 'info');
      });
    }

    function renderStudentsList() {
      const container = document.getElementById('student-list-container');
      const countEl = document.getElementById('student-list-count');
      if (countEl) countEl.textContent = `${appState.students.length}名登録中`;
      if (!container) return;

      if (appState.students.length === 0) {
        container.innerHTML = `<div class="col-span-full text-center py-8 text-xs text-slate-400">登録されている生徒がいません。左側のフォームから登録してください。</div>`;
        return;
      }

      container.innerHTML = appState.students.map(s => {
        const dayLabels = (s.days || []).map(dk => DAYS.find(d => d.key === dk)?.short || dk).join('・');
        const fixedText = (s.fixedSlots || []).map(f => {
          const dShort = DAYS.find(d => d.key === f.day)?.short || f.day;
          return `${dShort}${f.period}限(${f.subject})`;
        }).join(', ');
        const freeText = (s.subjectEntries || []).map(e => `${e.subject}×週${e.count}`).join(', ');
        return `
          <div class="border border-slate-200 rounded-xl p-3.5 bg-slate-50/50 space-y-2">
            <div class="flex items-start justify-between gap-2">
              <div>
                <div class="font-extrabold text-sm text-slate-900">${escapeHtml(s.name)} <span class="ml-1 px-1.5 py-0.5 rounded bg-emerald-100 text-emerald-800 text-[11px]">${escapeHtml(s.grade)}</span></div>
                <div class="text-[11px] text-slate-500 mt-0.5">通塾可能: ${escapeHtml(dayLabels)}</div>
              </div>
              <div class="flex gap-1">
                <button onclick="editStudent('${s.id}')" class="px-2 py-1 rounded bg-white border border-slate-300 hover:bg-emerald-50 text-emerald-600 text-xs font-bold">編集</button>
                <button onclick="deleteStudent('${s.id}')" class="px-2 py-1 rounded bg-white border border-slate-300 hover:bg-red-50 text-red-600 text-xs font-bold">削除</button>
              </div>
            </div>
            ${fixedText ? `<div class="text-[11px] font-bold text-red-700 bg-red-50 px-2 py-1 rounded border border-red-200">固定枠: ${escapeHtml(fixedText)}</div>` : ''}
            ${freeText ? `<div class="text-[11px] font-semibold text-slate-700">自由枠: ${escapeHtml(freeText)}</div>` : ''}
          </div>
        `;
      }).join('');
    }

    // ==========================================
    // 7. 講習・増コマ・振替登録
    // ==========================================
    function toggleExtraTypeUI() {
      const val = document.querySelector('input[name="extra-type"]:checked')?.value || 'extra';
      const courseBox = document.getElementById('extra-course-name-box');
      const courseInp = document.getElementById('extra-course-name');
      const originBox = document.getElementById('extra-makeup-origin-box');
      if (val === 'makeup') {
        if (courseBox) courseBox.classList.add('hidden');
        if (courseInp) courseInp.required = false;
        if (originBox) originBox.classList.remove('hidden');
      } else {
        if (courseBox) courseBox.classList.remove('hidden');
        if (courseInp) courseInp.required = true;
        if (originBox) originBox.classList.add('hidden');
      }
    }

    function refreshExtraSelectors() {
      const stSel = document.getElementById('extra-student');
      if (stSel) {
        stSel.innerHTML = appState.students.length === 0
          ? `<option value="">-- 先に生徒を登録してください --</option>`
          : appState.students.map(s => `<option value="${s.id}">${escapeHtml(s.name)}（${escapeHtml(s.grade)}）</option>`).join('');
      }
      const subSel = document.getElementById('extra-subject');
      if (subSel) {
        subSel.innerHTML = getAllKnownSubjects().map(sub => `<option value="${escapeHtml(sub)}">${escapeHtml(sub)}</option>`).join('');
      }
      const tSel = document.getElementById('extra-teacher');
      if (tSel) {
        tSel.innerHTML = `<option value="auto">自動（担当先生優先・空き枠自動探索）</option>` +
          appState.teachers.map(t => `<option value="${t.id}">${escapeHtml(t.name)} 先生</option>`).join('');
      }
      onExtraStudentChange();
    }

    function onExtraStudentChange() {
      const stId = document.getElementById('extra-student')?.value;
      const hint = document.getElementById('extra-dedicated-hint');
      if (!stId || !hint) return;
      const dedicated = appState.teachers.filter(t => (t.assignedStudentIds || []).includes(stId));
      if (dedicated.length > 0) {
        hint.textContent = `※ 優先担当講師: ${dedicated.map(t => t.name + '先生').join(', ')}`;
        hint.classList.remove('hidden');
      } else {
        hint.classList.add('hidden');
      }
    }

    function saveExtraLesson(event) {
      event.preventDefault();
      const id = document.getElementById('extra-id').value;
      const lessonType = document.querySelector('input[name="extra-type"]:checked')?.value || 'extra';
      const courseName = lessonType === 'makeup'
        ? '振替授業'
        : (document.getElementById('extra-course-name').value.trim() || '講習・増コマ');
      const studentId = document.getElementById('extra-student').value;
      const subject = document.getElementById('extra-subject').value;
      const count = Number(document.getElementById('extra-count').value) || 1;
      const preferredTeacherId = document.getElementById('extra-teacher').value;
      const originDay = document.getElementById('extra-origin-day')?.value || '';
      const originPeriod = document.getElementById('extra-origin-period')?.value ? Number(document.getElementById('extra-origin-period').value) : '';

      if (!studentId) {
        showToast('対象生徒を選択してください', 'warning');
        return;
      }

      const days = Array.from(document.querySelectorAll('input[name="extra-day"]:checked')).map(el => el.value);
      const periods = Array.from(document.querySelectorAll('input[name="extra-period"]:checked')).map(el => Number(el.value));

      if (days.length === 0 || periods.length === 0) {
        showToast('希望曜日・希望時間帯を1つ以上選択してください', 'warning');
        return;
      }

      const data = {
        id: id || generateId('ex'),
        lessonType,
        courseName,
        studentId,
        subject,
        count,
        preferredTeacherId,
        originDay,
        originPeriod,
        days,
        periods
      };

      if (id) {
        const idx = appState.extraLessons.findIndex(x => x.id === id);
        if (idx >= 0) appState.extraLessons[idx] = data;
      } else {
        appState.extraLessons.push(data);
      }

      saveState();
      resetExtraForm();
      renderExtraList();
      updateBadges();
      showToast(`${courseName}を登録しました`, 'success');
    }

    function resetExtraForm() {
      const f = document.getElementById('extra-form');
      if (f) f.reset();
      const idEl = document.getElementById('extra-id');
      if (idEl) idEl.value = '';
      toggleExtraTypeUI();
      const cancelEl = document.getElementById('extra-cancel-edit');
      if (cancelEl) cancelEl.classList.add('hidden');
    }

    function deleteExtraLesson(exId) {
      appState.extraLessons = appState.extraLessons.filter(x => x.id !== exId);
      saveState();
      renderExtraList();
      updateBadges();
      showToast('削除しました', 'info');
    }

    function renderExtraList() {
      const container = document.getElementById('extra-list-container');
      const countEl = document.getElementById('extra-list-count');
      if (countEl) countEl.textContent = `${appState.extraLessons.length}件登録中`;
      if (!container) return;

      if (appState.extraLessons.length === 0) {
        container.innerHTML = `<div class="text-center py-8 text-xs text-slate-400">登録されている講習・増コマ・振替はありません。</div>`;
        return;
      }

      container.innerHTML = appState.extraLessons.map(ex => {
        const st = appState.students.find(s => s.id === ex.studentId);
        const t = appState.teachers.find(x => x.id === ex.preferredTeacherId);
        const isMakeup = ex.lessonType === 'makeup';
        return `
          <div class="border ${isMakeup ? 'border-cyan-200 bg-cyan-50/40' : 'border-amber-200 bg-amber-50/40'} rounded-xl p-3 flex items-center justify-between gap-2 text-xs">
            <div>
              <div class="font-bold text-slate-900">
                <span class="px-1.5 py-0.5 rounded text-[10px] font-extrabold mr-1 ${isMakeup ? 'bg-cyan-600 text-white' : 'bg-amber-500 text-white'}">${escapeHtml(ex.courseName)}</span>
                ${escapeHtml(st ? st.name : '不明な生徒')}（${escapeHtml(ex.subject)} × ${ex.count}コマ）
              </div>
              <div class="text-[11px] text-slate-600 mt-0.5">
                担当希望: ${t ? escapeHtml(t.name) + ' 先生' : '自動振分'}
              </div>
            </div>
            <button onclick="deleteExtraLesson('${ex.id}')" class="px-2.5 py-1 rounded bg-white border border-slate-300 hover:bg-red-50 text-red-600 font-bold">削除</button>
          </div>
        `;
      }).join('');
    }

    // ==========================================
    // 8. 面談・研修・検定等登録
    // ==========================================
    function toggleEventSubtypeUI() {
      const subtype = document.querySelector('input[name="event-subtype"]:checked')?.value || 'interview';
      const famBox = document.getElementById('interview-family-box');
      const famInp = document.getElementById('interview-family');
      const trBox = document.getElementById('training-scope-box');
      const subTxt = document.getElementById('event-submit-text');
      const subBtn = document.getElementById('event-submit-btn');

      if (subtype === 'training') {
        if (famBox) famBox.classList.add('hidden');
        if (famInp) famInp.required = false;
        if (trBox) trBox.classList.remove('hidden');
        if (subTxt) subTxt.textContent = '研修を登録・時間割へ反映';
        if (subBtn) subBtn.className = 'w-full py-2.5 px-4 rounded-lg bg-indigo-600 hover:bg-indigo-500 text-white font-bold text-sm shadow transition flex items-center justify-center gap-2';
        toggleTrainingScopeUI();
      } else {
        if (famBox) famBox.classList.remove('hidden');
        if (famInp) famInp.required = true;
        if (trBox) trBox.classList.add('hidden');
        const tBox = document.getElementById('interview-teacher-input-box');
        const tNameInp = document.getElementById('interview-teacher-name');
        if (tBox) tBox.classList.remove('hidden');
        if (tNameInp) tNameInp.required = true;
        if (subTxt) subTxt.textContent = '面談を登録・時間割へ反映';
        if (subBtn) subBtn.className = 'w-full py-2.5 px-4 rounded-lg bg-purple-600 hover:bg-purple-500 text-white font-bold text-sm shadow transition flex items-center justify-center gap-2';
      }
    }

    function toggleTrainingScopeUI() {
      const scope = document.querySelector('input[name="training-scope"]:checked')?.value || 'teacher';
      const tBox = document.getElementById('interview-teacher-input-box');
      const tNameInp = document.getElementById('interview-teacher-name');
      if (scope === 'all') {
        if (tBox) tBox.classList.add('hidden');
        if (tNameInp) tNameInp.required = false;
      } else {
        if (tBox) tBox.classList.remove('hidden');
        if (tNameInp) tNameInp.required = true;
      }
    }

    function refreshEventSelectors() {
      const sel = document.getElementById('interview-teacher-select');
      if (sel) {
        sel.innerHTML = `<option value="">-- リストから選択 --</option>` +
          appState.teachers.map(t => `<option value="${t.id}">${escapeHtml(t.name)}</option>`).join('');
      }
    }

    function onInterviewTeacherSelect(teacherId) {
      const t = appState.teachers.find(x => x.id === teacherId);
      if (t) {
        document.getElementById('interview-teacher-name').value = t.name;
      }
    }

    function saveInterview(event) {
      event.preventDefault();
      const subtype = document.querySelector('input[name="event-subtype"]:checked')?.value || 'interview';
      const dateStr = document.getElementById('interview-date').value;
      const day = document.getElementById('interview-day').value;
      const period = Number(document.getElementById('interview-period').value);

      let label = '';
      let teacherId = document.getElementById('interview-teacher-select')?.value || '';
      let teacherName = (document.getElementById('interview-teacher-name')?.value || '').trim();
      let isAllTraining = false;
      let familyName = '';

      if (subtype === 'training') {
        const scope = document.querySelector('input[name="training-scope"]:checked')?.value || 'teacher';
        const note = (document.getElementById('training-note')?.value || '').trim();
        if (scope === 'all') {
          isAllTraining = true;
          teacherId = '';
          teacherName = '全員';
          label = note ? `全員研修（${note}）` : '全員研修';
        } else {
          if (!teacherName) {
            showToast('研修対象の先生の名前を入力してください', 'warning');
            return;
          }
          label = note ? `${teacherName}先生研修（${note}）` : `${teacherName}先生研修`;
        }
      } else {
        familyName = document.getElementById('interview-family').value.trim();
        if (!familyName || !teacherName) {
          showToast('ご家庭の名前と担当先生の名前を入力してください', 'warning');
          return;
        }
        label = familyName.endsWith('様面談') ? familyName : `${familyName}様面談`;
      }

      const item = {
        id: generateId('iv'),
        eventType: subtype,
        isAllTraining,
        familyName,
        label,
        dateStr,
        day,
        period,
        teacherId,
        teacherName
      };

      appState.interviews.push(item);
      applyInterviewToTimetable(item);
      saveState();
      document.getElementById('interview-form').reset();
      toggleEventSubtypeUI();
      renderInterviewsList();
      updateBadges();
      renderTimetable();
      showToast(`${label}を登録し、時間割の最下段へ反映しました`, 'success');
    }

    function applyInterviewToTimetable(iv) {
      if (!appState.schedule[iv.day]) appState.schedule[iv.day] = {};
      if (!appState.schedule[iv.day][iv.period]) appState.schedule[iv.day][iv.period] = [];
      const list = appState.schedule[iv.day][iv.period];
      if (!list.some(b => b.interviewId === iv.id)) {
        list.push({
          id: generateId('booth_iv'),
          interviewId: iv.id,
          eventType: iv.eventType || 'interview',
          isAllTraining: !!iv.isAllTraining,
          interviewLabel: iv.label,
          teacherId: iv.teacherId || '',
          teacherName: iv.teacherName,
          students: [null, null]
        });
      }
    }

    function deleteInterview(ivId) {
      openConfirmModal('面談・研修の削除', 'この面談・研修予定を時間割から削除しますか？', () => {
        appState.interviews = appState.interviews.filter(x => x.id !== ivId);
        DAYS.forEach(d => {
          PERIODS.forEach(p => {
            appState.schedule[d.key][p.id] = (appState.schedule[d.key][p.id] || []).filter(b => b.interviewId !== ivId);
          });
        });
        saveState();
        renderInterviewsList();
        updateBadges();
        renderTimetable();
        showToast('削除しました', 'info');
      });
    }

    function renderInterviewsList() {
      const container = document.getElementById('interview-list-container');
      if (!container) return;
      if (appState.interviews.length === 0) {
        container.innerHTML = `<div class="text-xs text-slate-400 py-2">登録されている面談・研修はありません。</div>`;
        return;
      }
      container.innerHTML = appState.interviews.map(iv => {
        const dLabel = DAYS.find(d => d.key === iv.day)?.label || iv.day;
        const isTr = iv.eventType === 'training';
        return `
          <div class="flex items-center justify-between p-2 rounded-lg border ${isTr ? 'border-indigo-200 bg-indigo-50/50' : 'border-purple-200 bg-purple-50/50'} text-xs">
            <div>
              <span class="font-bold text-slate-900">${escapeHtml(iv.label)}</span>
              <span class="text-slate-600 ml-1">（${iv.dateStr ? escapeHtml(iv.dateStr) + ' / ' : ''}${escapeHtml(dLabel)} ${iv.period}限 / 担当: ${escapeHtml(iv.teacherName)}）</span>
            </div>
            <button onclick="deleteInterview('${iv.id}')" class="px-2 py-0.5 rounded bg-white border border-slate-300 hover:bg-red-50 text-red-600 font-bold">削除</button>
          </div>
        `;
      }).join('');
    }

    function toggleExamCustomInput() {
      const val = document.getElementById('exam-type')?.value;
      const box = document.getElementById('exam-custom-box');
      if (box) box.classList.toggle('hidden', val !== 'その他');
    }

    function saveExam(event) {
      event.preventDefault();
      const typeVal = document.getElementById('exam-type').value;
      const customName = document.getElementById('exam-custom-name').value.trim();
      const title = typeVal === 'その他' ? (customName || '検定・行事') : typeVal;
      const note = document.getElementById('exam-note').value.trim();
      const dateStr = document.getElementById('exam-date').value;
      const day = document.getElementById('exam-day').value;
      let startPeriod = Number(document.getElementById('exam-start-period').value);
      let endPeriod = Number(document.getElementById('exam-end-period').value);

      if (startPeriod > endPeriod) {
        [startPeriod, endPeriod] = [endPeriod, startPeriod];
      }

      appState.exams.push({
        id: generateId('exm'),
        title,
        note,
        dateStr,
        day,
        startPeriod,
        endPeriod
      });

      saveState();
      document.getElementById('exam-form').reset();
      toggleExamCustomInput();
      renderExamsList();
      updateBadges();
      renderTimetable();
      showToast(`${title}（${startPeriod}限〜${endPeriod}限）を登録しました`, 'success');
    }

    function deleteExam(exId) {
      openConfirmModal('検定等の削除', 'この検定・イベント予定を削除しますか？', () => {
        appState.exams = appState.exams.filter(x => x.id !== exId);
        saveState();
        renderExamsList();
        updateBadges();
        renderTimetable();
        showToast('削除しました', 'info');
      });
    }

    function renderExamsList() {
      const container = document.getElementById('exam-list-container');
      if (!container) return;
      if (appState.exams.length === 0) {
        container.innerHTML = `<div class="text-xs text-slate-400 py-2">登録されている検定等はありません。</div>`;
        return;
      }
      container.innerHTML = appState.exams.map(ex => {
        const dLabel = DAYS.find(d => d.key === ex.day)?.label || ex.day;
        return `
          <div class="flex items-center justify-between p-2 rounded-lg border border-rose-200 bg-rose-50/50 text-xs">
            <div>
              <span class="font-bold text-rose-900">${escapeHtml(ex.title)}</span>
              <span class="text-slate-600 ml-1">（${ex.dateStr ? escapeHtml(ex.dateStr) + ' / ' : ''}${escapeHtml(dLabel)} ${ex.startPeriod}限〜${ex.endPeriod}限）</span>
            </div>
            <button onclick="deleteExam('${ex.id}')" class="px-2 py-0.5 rounded bg-white border border-slate-300 hover:bg-red-50 text-red-600 font-bold">削除</button>
          </div>
        `;
      }).join('');
    }

    // ==========================================
    // 9. 設定（講習期間登録・連動）
    // ==========================================
    function saveSeasonPeriod(event) {
      event.preventDefault();
      const name = document.getElementById('season-name').value.trim();
      let startDate = document.getElementById('season-start-date').value;
      let endDate = document.getElementById('season-end-date').value;
      if (!name || !startDate || !endDate) return;
      if (startDate > endDate) {
        [startDate, endDate] = [endDate, startDate];
      }

      appState.seasonPeriods.push({
        id: generateId('sp'),
        name,
        startDate,
        endDate
      });

      saveState();
      document.getElementById('season-form').reset();
      renderSeasonPeriodsList();
      updateBadges();
      updateCalendarHeaderUI();
      showToast(`講習期間「${name}」を登録しました`, 'success');
    }

    function jumpToSeasonWeek(startDate) {
      appState.baseDateStr = startDate;
      saveState();
      switchTab('timetable');
      showToast('講習期間の時間割（1〜5限・横3列・A3縦表示）へ移動しました', 'info');
    }

    function deleteSeasonPeriod(spId) {
      openConfirmModal('講習期間の削除', 'この講習期間設定を削除しますか？', () => {
        appState.seasonPeriods = appState.seasonPeriods.filter(x => x.id !== spId);
        saveState();
        renderSeasonPeriodsList();
        updateBadges();
        updateCalendarHeaderUI();
        showToast('削除しました', 'info');
      });
    }

    function renderSeasonPeriodsList() {
      const container = document.getElementById('season-list-container');
      const countEl = document.getElementById('season-list-count');
      if (countEl) countEl.textContent = `${appState.seasonPeriods.length}件登録中`;
      if (!container) return;

      if (appState.seasonPeriods.length === 0) {
        container.innerHTML = `<div class="text-center py-8 text-xs text-slate-400">登録されている講習期間はありません。左側から開始日・終了日を設定してください。</div>`;
        return;
      }

      container.innerHTML = appState.seasonPeriods.map(sp => `
        <div class="border border-amber-200 bg-amber-50/40 rounded-xl p-3.5 flex flex-wrap items-center justify-between gap-2 text-xs">
          <div>
            <div class="font-extrabold text-sm text-slate-900">${escapeHtml(sp.name)}</div>
            <div class="text-slate-600 mt-0.5 font-semibold">${escapeHtml(sp.startDate)} 〜 ${escapeHtml(sp.endDate)}</div>
          </div>
          <div class="flex gap-1.5">
            <button onclick="jumpToSeasonWeek('${sp.startDate}')" class="px-2.5 py-1 rounded bg-amber-500 hover:bg-amber-600 text-white font-bold">時間割表を開く</button>
            <button onclick="deleteSeasonPeriod('${sp.id}')" class="px-2.5 py-1 rounded bg-white border border-slate-300 hover:bg-red-50 text-red-600 font-bold">削除</button>
          </div>
        </div>
      `).join('');
    }

    // ==========================================
    // 10. 自動時間割振り分けアルゴリズム
    // ==========================================
    function runWeeklyAutoSchedule() {
      const newSchedule = createEmptySchedule();
      const unassigned = [];
      const info = getWeekDatesInfo(appState.baseDateStr);
      const weekDateMap = {};
      info.weekDays.forEach(wd => { weekDateMap[wd.key] = wd.iso; });

      // 1) 面談・研修の事前反映
      appState.interviews.forEach(iv => {
        if (iv.dateStr && weekDateMap[iv.day] !== iv.dateStr) return;
        newSchedule[iv.day][iv.period].push({
          id: generateId('booth_iv'),
          interviewId: iv.id,
          eventType: iv.eventType || 'interview',
          isAllTraining: !!iv.isAllTraining,
          interviewLabel: iv.label,
          teacherId: iv.teacherId || '',
          teacherName: iv.teacherName,
          students: [null, null]
        });
      });

      // 2) 出勤可能な講師ブースを生成（席番号1〜自動付与）
      DAYS.slice(0, 6).forEach(d => {
        PERIODS.forEach(p => {
          const hasAllTraining = newSchedule[d.key][p.id].some(b => b.isAllTraining);
          if (hasAllTraining) return;

          let seatSeq = 1;
          appState.teachers.forEach(t => {
            const isBusyInterview = newSchedule[d.key][p.id].some(b =>
              b.interviewId && (b.teacherId === t.id || b.teacherName === t.name)
            );
            if (isBusyInterview) return;

            const hasFixedDateMatch = (t.fixedSchedules || []).some(fs =>
              fs.mode === 'date' && fs.dateStr === weekDateMap[d.key] && Number(fs.period) === p.id
            );
            const hasFixedWeeklyMatch = (t.fixedSchedules || []).some(fs =>
              fs.mode === 'weekly' && fs.day === d.key && Number(fs.period) === p.id
            );
            const isRegularAvailable = (t.days || []).includes(d.key) && (t.periods || []).includes(p.id);

            if (hasFixedDateMatch || hasFixedWeeklyMatch || isRegularAvailable) {
              newSchedule[d.key][p.id].push({
                id: generateId('booth'),
                teacherId: t.id,
                teacherName: t.name,
                seatNumber: String(seatSeq++),
                students: [null, null]
              });
            }
          });
        });
      });

      // 振替元として休講になった通常枠を記録
      const cancelledNormalSet = new Set();
      appState.extraLessons.forEach(ex => {
        if (ex.lessonType === 'makeup' && ex.originDay && ex.originPeriod) {
          cancelledNormalSet.add(`${ex.studentId}_${ex.originDay}_${ex.originPeriod}`);
        }
      });

      const isStudentBookedAt = (stId, dayKey, periodId) => {
        return (newSchedule[dayKey]?.[periodId] || []).some(b =>
          !b.interviewId && b.students.some(s => s && s.studentId === stId)
        );
      };

      const placeIntoBooth = (dayKey, periodId, student, subject, tag, preferredTeacherId = null) => {
        const booths = (newSchedule[dayKey]?.[periodId] || []).filter(b => !b.interviewId);
        if (booths.length === 0) return false;

        const validBooths = booths.filter(b => {
          const t = appState.teachers.find(x => x.id === b.teacherId);
          if (!t) return true;
          const gradeOk = (t.grades || []).includes(student.grade);
          const subOk = (t.subjects || []).includes(subject);
          const hasSpace = b.students.some(s => s === null);
          return gradeOk && subOk && hasSpace;
        });

        if (validBooths.length === 0) return false;

        // 優先講師（指定または専任講師）を先頭にソート
        const dedicatedIds = appState.teachers
          .filter(t => (t.assignedStudentIds || []).includes(student.id))
          .map(t => t.id);

        validBooths.sort((a, b) => {
          const scoreA = (a.teacherId === preferredTeacherId ? 10 : 0) + (dedicatedIds.includes(a.teacherId) ? 5 : 0);
          const scoreB = (b.teacherId === preferredTeacherId ? 10 : 0) + (dedicatedIds.includes(b.teacherId) ? 5 : 0);
          return scoreB - scoreA;
        });

        const chosen = validBooths[0];
        const emptyIdx = chosen.students.findIndex(s => s === null);
        if (emptyIdx >= 0) {
          chosen.students[emptyIdx] = {
            studentId: student.id,
            studentName: student.name,
            grade: student.grade,
            subject,
            tag
          };
          return true;
        }
        return false;
      };

      // 3) 講師側の固定担当生徒ルールを配置
      appState.teachers.forEach(t => {
        const rules = t.fixedStudentRules || {};
        Object.keys(rules).forEach(stId => {
          const rule = rules[stId];
          const st = appState.students.find(s => s.id === stId);
          if (!st || !rule.day || !rule.period) return;
          if (cancelledNormalSet.has(`${st.id}_${rule.day}_${rule.period}`)) return;
          const sub = rule.subject || st.subjects?.[0] || '英語';
          if (!isStudentBookedAt(st.id, rule.day, rule.period)) {
            placeIntoBooth(rule.day, rule.period, st, sub, 'fixed', t.id);
          }
        });
      });

      // 4) 生徒側の通常固定枠を配置
      appState.students.forEach(st => {
        (st.fixedSlots || []).forEach(fs => {
          if (cancelledNormalSet.has(`${st.id}_${fs.day}_${fs.period}`)) return;
          if (isStudentBookedAt(st.id, fs.day, fs.period)) return;
          const ok = placeIntoBooth(fs.day, fs.period, st, fs.subject, 'fixed');
          if (!ok) {
            unassigned.push({
              studentName: st.name,
              grade: st.grade,
              subject: fs.subject,
              label: '固定枠',
              reason: `${DAYS.find(d => d.key === fs.day)?.label || fs.day}${fs.period}限に担当可能な空き講師枠がありません`
            });
          }
        });
      });

      // 5) 生徒側の自由曜日コマを配置
      appState.students.forEach(st => {
        (st.subjectEntries || []).forEach(entry => {
          for (let c = 0; c < entry.count; c++) {
            let placed = false;
            for (const dKey of (st.days || [])) {
              for (const pId of (st.periods || [])) {
                if (isStudentBookedAt(st.id, dKey, pId)) continue;
                if (placeIntoBooth(dKey, pId, st, entry.subject, 'normal')) {
                  placed = true;
                  break;
                }
              }
              if (placed) break;
            }
            if (!placed) {
              unassigned.push({
                studentName: st.name,
                grade: st.grade,
                subject: entry.subject,
                label: '通常自由枠',
                reason: '希望曜日・時間帯に条件の合う空きブースがありません'
              });
            }
          }
        });
      });

      // 6) 講習・増コマ・振替を配置
      appState.extraLessons.forEach(ex => {
        const st = appState.students.find(s => s.id === ex.studentId);
        if (!st) return;
        const tag = ex.lessonType === 'makeup' ? 'makeup' : 'extra';
        const prefT = ex.preferredTeacherId && ex.preferredTeacherId !== 'auto' ? ex.preferredTeacherId : null;

        for (let c = 0; c < ex.count; c++) {
          let placed = false;
          for (const dKey of (ex.days || [])) {
            for (const pId of (ex.periods || [])) {
              if (isStudentBookedAt(st.id, dKey, pId)) continue;
              if (placeIntoBooth(dKey, pId, st, ex.subject, tag, prefT)) {
                placed = true;
                break;
              }
            }
            if (placed) break;
          }
          if (!placed) {
            unassigned.push({
              studentName: st.name,
              grade: st.grade,
              subject: ex.subject,
              label: ex.courseName,
              reason: '希望曜日・時間帯に空きブースがありません'
            });
          }
        }
      });

      appState.schedule = newSchedule;
      appState.unassigned = unassigned;
      saveState();
      renderTimetable();
      showToast('週間自動時間割を作成しました', 'success');
    }

    function clearWeeklyTimetable() {
      openConfirmModal('時間割のクリア', '今週の時間割データ（面談・研修を除く授業枠）をすべてクリアしますか？', () => {
        appState.schedule = createEmptySchedule();
        appState.interviews.forEach(iv => applyInterviewToTimetable(iv));
        appState.unassigned = [];
        saveState();
        renderTimetable();
        showToast('時間割をクリアしました', 'info');
      });
    }

    // ==========================================
    // 11. 時間割表の描画（通常2列ブロック / 講習横3列・A3縦表示）
    // ==========================================
    function renderTimetable() {
      const container = document.getElementById('timetable-container');
      if (!container) return;

      const info = getWeekDatesInfo(appState.baseDateStr);
      const weekDateMap = {};
      info.weekDays.forEach(wd => { weekDateMap[wd.key] = wd.iso; });

      const activeExams = (appState.exams || []).filter(ex => !ex.dateStr || weekDateMap[ex.day] === ex.dateStr);
      const activeSeason = getActiveSeasonForWeek(info.weekDays);

      // --------------------------------------------------
      // A) 講習期間モード（1限〜5限・横3列・A3縦表示）
      // --------------------------------------------------
      if (activeSeason) {
        const groups = getSeasonThreeColumnGroups(info.weekDays, activeSeason);
        const currentGroup = groups.find(g => g.key === appState.seasonHalf) || groups[0];
        const seasonDays = currentGroup.days;
        const totalRowsPerPeriod = MIN_ROWS_PER_PERIOD * 2;

        let html = `
          <table class="classroom-table season-portrait-table bg-white text-slate-900 select-none w-full">
            <colgroup>
              <col style="width: 7%;">
              ${seasonDays.map(() => `
                <col style="width: 12%;">
                <col style="width: 4%;">
                <col style="width: 6%;">
                <col style="width: 9%;">
              `).join('')}
            </colgroup>
            <thead>
              <tr class="bg-slate-100 text-slate-900">
                <th rowspan="3" class="time-axis-col text-xs font-extrabold text-center border-b-2 border-slate-900">時限・時間</th>
                ${seasonDays.map(wd => `
                  <th colspan="4" class="py-1 text-center text-sm font-extrabold day-col-start day-col-end ${wd.key === 'sat' ? 'text-blue-700' : wd.key === 'sun' ? 'bg-slate-300 text-red-600' : ''}">
                    ${escapeHtml(wd.short)}
                    ${wd.isSupplementNormal ? `<span class="ml-1 px-1.5 py-0.2 rounded bg-slate-200 text-slate-700 text-[10px] font-bold">通常</span>` : `<span class="ml-1 px-1.5 py-0.2 rounded bg-amber-200 text-amber-950 text-[10px] font-bold">講習</span>`}
                  </th>
                `).join('')}
              </tr>
              <tr class="bg-slate-50 text-slate-900">
                ${seasonDays.map(wd => `
                  <th colspan="4" class="py-0.5 text-center text-sm font-extrabold day-col-start day-col-end ${wd.key === 'sun' ? 'bg-slate-200 text-red-600' : ''}">
                    ${escapeHtml(wd.displayDate)}
                  </th>
                `).join('')}
              </tr>
              <tr class="bg-slate-100 text-[11px] font-bold text-slate-700 border-b-2 border-slate-900">
                ${seasonDays.map(wd => `
                  <th class="py-0.5 text-center day-col-start ${wd.key === 'sun' ? 'bg-slate-200' : ''}">生徒氏名</th>
                  <th class="py-0.5 text-center ${wd.key === 'sun' ? 'bg-slate-200' : ''}">学年</th>
                  <th class="py-0.5 text-center ${wd.key === 'sun' ? 'bg-slate-200' : ''}">教科</th>
                  <th class="py-0.5 text-center day-col-end ${wd.key === 'sun' ? 'bg-slate-200' : ''}">講師</th>
                `).join('')}
              </tr>
            </thead>
            <tbody>
        `;

        PERIODS.forEach(p => {
          for (let r = 0; r < totalRowsPerPeriod; r++) {
            const boothIdx = Math.floor(r / 2);
            const slotIdx = r % 2;
            const isPeriodStart = (r === 0);
            const isPeriodEnd = (r === totalRowsPerPeriod - 1);
            const isBoothBottom = (slotIdx === 1 && !isPeriodEnd);

            let rowClass = '';
            if (isPeriodStart) rowClass += ' period-start-row';
            if (isPeriodEnd) rowClass += ' period-row-divider';
            if (isBoothBottom) rowClass += ' booth-bottom-divider';

            html += `<tr class="${rowClass.trim()}">`;

            if (r === 0) {
              html += `
                <td rowspan="${totalRowsPerPeriod}" class="time-axis-col text-center align-middle px-1 py-1 leading-tight">
                  <div class="text-xs font-extrabold text-slate-900 mb-1">${escapeHtml(p.label)}</div>
                  <div class="text-[11px] font-bold text-slate-900">${escapeHtml(p.start)}</div>
                  <div class="text-[10px] text-slate-600">〜</div>
                  <div class="text-[11px] font-bold text-slate-900">${escapeHtml(p.end)}</div>
                </td>
              `;
            }

            seasonDays.forEach(wd => {
              html += renderDayCellForRow(wd, p, boothIdx, slotIdx, MIN_ROWS_PER_PERIOD, activeExams, true);
            });

            html += `</tr>`;
          }
        });

        html += `</tbody></table>`;
        container.innerHTML = html;
        renderUnassignedPanel();
        return;
      }

      // --------------------------------------------------
      // B) 通常授業期間モード（左：月火水 ＋ 右：木金土日）
      // --------------------------------------------------
      const leftDays = info.weekDays.slice(0, 3);
      const rightDays = info.weekDays.slice(3, 7);
      const displayPeriods = PERIODS.filter(p => p.id >= 3);
      const totalRowsPerPeriod = MIN_ROWS_PER_PERIOD * 2;

      // 列幅計算：左(月・火・水)と右(木・金・土)の6曜日をすべて完全均一幅(各14.5%)に統一
      // 時間軸(2.6%×2 = 5.2%) + 月〜土(14.5%×6 = 87.0%) + 日(細幅7.8%) = 100.0%
      let html = `
        <table class="classroom-table bg-white text-slate-900 select-none w-full">
          <colgroup>
            <col style="width: 2.6%;">
            ${leftDays.map(() => `
              <col style="width: 5.5%;">
              <col style="width: 2.0%;">
              <col style="width: 3.0%;">
              <col style="width: 4.0%;">
            `).join('')}
            <col style="width: 2.6%;">
            ${rightDays.map(wd => wd.key === 'sun' ? `
              <col style="width: 2.8%;">
              <col style="width: 1.2%;">
              <col style="width: 1.6%;">
              <col style="width: 2.2%;">
            ` : `
              <col style="width: 5.5%;">
              <col style="width: 2.0%;">
              <col style="width: 3.0%;">
              <col style="width: 4.0%;">
            `).join('')}
          </colgroup>
          <thead>
            <tr class="bg-slate-100 text-slate-900">
              <th rowspan="3" class="time-axis-col text-[9px] font-bold text-center border-b-2 border-slate-900">時間</th>
              ${leftDays.map(wd => `
                <th colspan="4" class="py-0.5 text-center text-xs font-extrabold day-col-start day-col-end">
                  ${escapeHtml(wd.short)}
                </th>
              `).join('')}
              <th rowspan="3" class="time-axis-col text-[9px] font-bold text-center border-b-2 border-slate-900">時間</th>
              ${rightDays.map(wd => `
                <th colspan="4" class="py-0.5 text-center text-xs font-extrabold day-col-start day-col-end ${wd.key === 'sat' ? 'text-blue-700' : wd.key === 'sun' ? 'bg-slate-300 text-red-600' : ''}">
                  ${escapeHtml(wd.short)}
                </th>
              `).join('')}
            </tr>
            <tr class="bg-slate-50 text-slate-900">
              ${leftDays.map(wd => `
                <th colspan="4" class="py-0.5 text-center text-xs font-extrabold tracking-tight day-col-start day-col-end">
                  ${escapeHtml(wd.displayDate)}
                </th>
              `).join('')}
              ${rightDays.map(wd => `
                <th colspan="4" class="py-0.5 text-center ${wd.key === 'sun' ? 'text-[10px] bg-slate-200 text-red-600' : 'text-xs'} font-extrabold tracking-tight day-col-start day-col-end ${wd.key === 'sat' ? 'text-blue-700' : ''}">
                  ${escapeHtml(wd.displayDate)}
                </th>
              `).join('')}
            </tr>
            <tr class="bg-slate-100 text-[9px] font-bold text-slate-700 border-b-2 border-slate-900">
              ${leftDays.map(() => `
                <th class="py-0.5 text-center day-col-start">生徒氏名</th>
                <th class="py-0.5 text-center">学年</th>
                <th class="py-0.5 text-center">教科</th>
                <th class="py-0.5 text-center day-col-end">講師</th>
              `).join('')}
              ${rightDays.map(wd => wd.key === 'sun' ? `
                <th class="py-0.5 text-center day-col-start bg-slate-200 text-[7.5px] leading-tight px-0">氏名</th>
                <th class="py-0.5 text-center bg-slate-200 text-[7.5px] leading-tight px-0">学年</th>
                <th class="py-0.5 text-center bg-slate-200 text-[7.5px] leading-tight px-0">教科</th>
                <th class="py-0.5 text-center day-col-end bg-slate-200 text-[7.5px] leading-tight px-0">講師</th>
              ` : `
                <th class="py-0.5 text-center day-col-start">生徒氏名</th>
                <th class="py-0.5 text-center">学年</th>
                <th class="py-0.5 text-center">教科</th>
                <th class="py-0.5 text-center day-col-end">講師</th>
              `).join('')}
            </tr>
          </thead>
          <tbody>
      `;

      // 上部の昼間予定・備考行（2行分の自由欄）
      for (let memoR = 0; memoR < 2; memoR++) {
        html += `<tr class="${memoR === 1 ? 'period-row-divider' : ''}">`;
        if (memoR === 0) {
          html += `<td rowspan="2" class="time-axis-col text-center text-[8px] font-bold text-slate-600">備考</td>`;
        }
        leftDays.forEach(() => {
          html += `<td colspan="4" class="h-[16px] day-col-start day-col-end px-1 text-[9px] text-slate-600"></td>`;
        });
        if (memoR === 0) {
          html += `<td rowspan="2" class="time-axis-col text-center text-[8px] font-bold text-slate-600">備考</td>`;
        }
        rightDays.forEach(wd => {
          html += `<td colspan="4" class="h-[16px] day-col-start day-col-end px-1 text-[9px] text-slate-600 ${wd.key === 'sun' ? 'bg-slate-200/90' : ''}"></td>`;
        });
        html += `</tr>`;
      }

      displayPeriods.forEach(p => {
        for (let r = 0; r < totalRowsPerPeriod; r++) {
          const boothIdx = Math.floor(r / 2);
          const slotIdx = r % 2;
          const isPeriodStart = (r === 0);
          const isPeriodEnd = (r === totalRowsPerPeriod - 1);
          const isBoothBottom = (slotIdx === 1 && !isPeriodEnd);

          let rowClass = '';
          if (isPeriodStart) rowClass += ' period-start-row';
          if (isPeriodEnd) rowClass += ' period-row-divider';
          if (isBoothBottom) rowClass += ' booth-bottom-divider';

          html += `<tr class="${rowClass.trim()}">`;

          if (r === 0) {
            html += `
              <td rowspan="${totalRowsPerPeriod}" class="time-axis-col text-center align-middle px-0.5 py-1 leading-tight">
                <div class="text-[10px] font-extrabold text-slate-900">${escapeHtml(p.start)}</div>
                <div class="text-[9px] text-slate-600 my-0.5">〜</div>
                <div class="text-[10px] font-extrabold text-slate-900">${escapeHtml(p.end)}</div>
              </td>
            `;
          }

          leftDays.forEach(wd => {
            html += renderDayCellForRow(wd, p, boothIdx, slotIdx, MIN_ROWS_PER_PERIOD, activeExams, false);
          });

          if (r === 0) {
            html += `
              <td rowspan="${totalRowsPerPeriod}" class="time-axis-col text-center align-middle px-0.5 py-1 leading-tight">
                <div class="text-[10px] font-extrabold text-slate-900">${escapeHtml(p.start)}</div>
                <div class="text-[9px] text-slate-600 my-0.5">〜</div>
                <div class="text-[10px] font-extrabold text-slate-900">${escapeHtml(p.end)}</div>
              </td>
            `;
          }

          rightDays.forEach(wd => {
            html += renderDayCellForRow(wd, p, boothIdx, slotIdx, MIN_ROWS_PER_PERIOD, activeExams, false);
          });

          html += `</tr>`;
        }
      });

      html += `</tbody></table>`;
      container.innerHTML = html;
      renderUnassignedPanel();
    }

    // 1曜日・1行分のセル生成ヘルパー（面談・研修は最下段、検定は曜日列全体に展開）
    function renderDayCellForRow(wd, p, boothIdx, slotIdx, rowsPerPeriod, activeExams, isSeasonWide = false) {
      const r = boothIdx * 2 + slotIdx;
      const totalRows = rowsPerPeriod * 2;
      const exam = activeExams.find(ex => ex.day === wd.key && p.id >= ex.startPeriod && p.id <= ex.endPeriod);

      if (exam) {
        if (p.id === exam.startPeriod && r === 0) {
          const spanPeriods = (exam.endPeriod - exam.startPeriod + 1);
          const spanRows = spanPeriods * totalRows;
          return `
            <td colspan="4" rowspan="${spanRows}"
                onclick="deleteExam('${exam.id}')"
                title="クリックして検定・イベントを削除"
                class="day-col-start day-col-end bg-rose-100/90 hover:bg-rose-200/90 border-2 border-rose-500 text-center align-middle p-2 cursor-pointer transition">
              <div class="inline-block px-2 py-0.5 rounded-full bg-rose-600 text-white text-[10px] font-bold mb-1">
                ${exam.startPeriod}限〜${exam.endPeriod}限
              </div>
              <div class="text-sm sm:text-base font-extrabold text-rose-950 tracking-wider">${escapeHtml(exam.title)}</div>
              ${exam.note ? `<div class="text-[11px] font-bold text-rose-800 mt-1">${escapeHtml(exam.note)}</div>` : ''}
            </td>
          `;
        }
        return '';
      }

      const rawBooths = appState.schedule[wd.key]?.[p.id] || [];
      const regularBooths = rawBooths.filter(b => !b.interviewId);
      const interviewBooths = rawBooths.filter(b => !!b.interviewId);

      // 面談・研修は必ず該当時限の一番下（最下段）から配置
      const displayBooths = new Array(rowsPerPeriod).fill(null);
      regularBooths.forEach((b, idx) => {
        if (idx < rowsPerPeriod) displayBooths[idx] = b;
      });
      interviewBooths.forEach((ib, idx) => {
        const targetPos = rowsPerPeriod - 1 - idx;
        if (targetPos >= 0) displayBooths[targetPos] = ib;
      });

      const booth = displayBooths[boothIdx];
      const realBoothIdx = booth ? rawBooths.findIndex(x => x.id === booth.id) : -1;

      if (booth && booth.interviewId) {
        if (slotIdx === 0) {
          const isTr = booth.eventType === 'training';
          const bgCls = isTr ? 'bg-indigo-100/90 hover:bg-indigo-200/80 text-indigo-950' : 'bg-purple-100/90 hover:bg-purple-200/80 text-purple-950';
          return `
            <td colspan="3" rowspan="2"
                onclick="deleteInterview('${booth.interviewId}')"
                title="クリックして削除"
                class="day-col-start ${bgCls} text-center align-middle font-extrabold ${isSeasonWide ? 'text-xs' : 'text-[10px]'} px-1 cursor-pointer transition">
              ${escapeHtml(booth.interviewLabel)}
            </td>
            <td rowspan="2"
                onclick="deleteInterview('${booth.interviewId}')"
                class="day-col-end ${bgCls} text-center align-middle font-bold ${isSeasonWide ? 'text-xs' : 'text-[9px]'} px-0.5 cursor-pointer transition whitespace-nowrap overflow-hidden">
              ${escapeHtml(booth.teacherName)}
            </td>
          `;
        }
        return '';
      }

      const slot = booth ? booth.students[slotIdx] : null;
      const sName = slot ? slot.studentName : '';
      const sGrade = slot ? slot.grade : '';
      const sSub = slot ? slot.subject : '';
      const tag = slot ? slot.tag : '';
      const isSunday = (wd.key === 'sun');

      let cellBgClass = isSunday ? 'bg-slate-200/90' : '';
      let nameColorClass = 'text-slate-900';
      let prefixBadge = '';

      if (tag === 'fixed') {
        cellBgClass = isSunday ? 'bg-slate-300/80' : 'bg-red-50/40';
        nameColorClass = 'text-slate-900 font-bold';
      } else if (tag === 'extra') {
        cellBgClass = isSunday ? 'bg-amber-200/80' : 'bg-amber-100/80';
        nameColorClass = 'text-slate-900 font-bold';
        prefixBadge = '<span class="text-[8px] text-amber-800 font-extrabold mr-0.5">[講]</span>';
      } else if (tag === 'makeup') {
        cellBgClass = isSunday ? 'bg-cyan-200/70' : 'bg-cyan-50/80';
        nameColorClass = 'text-slate-900 font-bold';
        prefixBadge = '<span class="text-[8px] text-cyan-700 font-extrabold mr-0.5">[振]</span>';
      }

      let cellHtml = `
        <td onclick="openSlotModal('${wd.key}', ${p.id}, ${realBoothIdx}, ${slotIdx})"
            title="${escapeHtml(sName)}"
            class="day-col-start ${isSeasonWide ? 'h-[18px] px-1.5 text-xs' : 'h-[14px] px-0.5 text-[9px]'} text-left leading-none cursor-pointer hover:bg-blue-50 whitespace-nowrap overflow-hidden ${cellBgClass} ${nameColorClass}">
          ${prefixBadge}${escapeHtml(sName)}
        </td>
        <td onclick="openSlotModal('${wd.key}', ${p.id}, ${realBoothIdx}, ${slotIdx})"
            class="${isSeasonWide ? 'h-[18px] px-1 text-[11px]' : 'h-[14px] px-0.5 text-[8.5px]'} text-center leading-none text-slate-900 cursor-pointer hover:bg-blue-50 whitespace-nowrap ${cellBgClass}">
          ${escapeHtml(sGrade)}
        </td>
        <td onclick="openSlotModal('${wd.key}', ${p.id}, ${realBoothIdx}, ${slotIdx})"
            title="${escapeHtml(sSub)}"
            class="${isSeasonWide ? 'h-[18px] px-1 text-[11px]' : 'h-[14px] px-0.5 text-[8.5px]'} text-center leading-none font-semibold text-slate-900 cursor-pointer hover:bg-blue-50 whitespace-nowrap overflow-hidden ${cellBgClass}">
          ${escapeHtml(sSub)}
        </td>
      `;

      if (slotIdx === 0) {
        const tName = booth ? booth.teacherName : '';
        const seatNo = booth && booth.seatNumber ? booth.seatNumber : '';
        const teacherBg = isSunday
          ? 'bg-slate-200/90 hover:bg-slate-300/80 text-slate-900'
          : (tName || seatNo ? 'bg-slate-50/60 hover:bg-blue-100/70 text-slate-900' : 'hover:bg-slate-100 text-slate-300');
        cellHtml += `
          <td rowspan="2"
              onclick="openBoothModal('${wd.key}', ${p.id}, ${realBoothIdx})"
              title="${tName ? escapeHtml((seatNo ? `[席:${seatNo}] ` : '') + tName + ' 先生（クリックで変更）') : 'クリックして講師・席番号を追加'}"
              class="day-col-end ${isSeasonWide ? 'px-1.5 text-xs' : 'px-0.5 text-[9px]'} text-center align-middle font-bold text-slate-900 cursor-pointer transition whitespace-nowrap overflow-hidden leading-tight ${teacherBg}">
            ${seatNo ? `<div class="text-red-600 font-extrabold ${isSeasonWide ? 'text-[10px]' : 'text-[8px]'} leading-none mb-0.5">${escapeHtml(seatNo)}</div>` : ''}
            ${tName ? `<div class="text-slate-900 leading-tight">${escapeHtml(tName)}</div>` : (!seatNo ? `<span class="no-print text-[8px] ${isSunday ? 'text-slate-400' : ''}">+</span>` : '')}
          </td>
        `;
      }

      return cellHtml;
    }

    function renderUnassignedPanel() {
      const panel = document.getElementById('unassigned-panel');
      const list = document.getElementById('unassigned-list');
      if (!panel || !list) return;

      if (!appState.unassigned || appState.unassigned.length === 0) {
        panel.classList.add('hidden');
        return;
      }

      panel.classList.remove('hidden');
      list.innerHTML = appState.unassigned.map(u => `
        <div class="bg-white border border-amber-200 rounded-lg p-2.5 text-xs">
          <div class="font-bold text-slate-900">${escapeHtml(u.studentName)}（${escapeHtml(u.grade)}） - ${escapeHtml(u.subject)}</div>
          <div class="text-[11px] text-amber-800 mt-0.5">[${escapeHtml(u.label)}] ${escapeHtml(u.reason)}</div>
        </div>
      `).join('');
    }

    // ==========================================
    // 12. 講師・生徒セルの手動編集モーダル
    // ==========================================
    function openBoothModal(dayKey, periodId, boothIdx) {
      currentBoothModalContext = { dayKey, periodId, boothIdx };
      const dayObj = DAYS.find(d => d.key === dayKey);
      const periodObj = PERIODS.find(p => p.id === periodId);
      const booths = appState.schedule[dayKey]?.[periodId] || [];
      const booth = boothIdx >= 0 ? booths[boothIdx] : null;

      document.getElementById('booth-modal-info').textContent =
        `${dayObj?.label || dayKey} ${periodObj?.label || periodId + '限'}（${periodObj?.time || ''}）`;

      const seatInput = document.getElementById('booth-modal-seat-input');
      if (seatInput) {
        seatInput.value = booth && booth.seatNumber ? booth.seatNumber : '';
      }

      const sel = document.getElementById('booth-modal-teacher-select');
      sel.innerHTML = `<option value="">-- 講師未設定（席番号のみも可） --</option>` +
        appState.teachers.map(t => `<option value="${t.id}" ${booth && booth.teacherId === t.id ? 'selected' : ''}>${escapeHtml(t.name)} 先生</option>`).join('');

      document.getElementById('booth-modal-delete-btn').classList.toggle('hidden', !booth);
      document.getElementById('booth-modal').classList.remove('hidden');
    }

    function closeBoothModal() {
      document.getElementById('booth-modal').classList.add('hidden');
      currentBoothModalContext = null;
    }

    function saveBoothFromModal() {
      if (!currentBoothModalContext) return;
      const { dayKey, periodId, boothIdx } = currentBoothModalContext;
      const teacherId = document.getElementById('booth-modal-teacher-select').value;
      const seatNumber = (document.getElementById('booth-modal-seat-input')?.value || '').trim();
      const teacher = appState.teachers.find(t => t.id === teacherId);
      const teacherName = teacher ? teacher.name : '';

      if (!teacherId && !seatNumber) {
        showToast('席番号または担当講師を入力・選択してください', 'warning');
        return;
      }

      const booths = appState.schedule[dayKey][periodId];
      if (boothIdx >= 0 && booths[boothIdx]) {
        booths[boothIdx].teacherId = teacher ? teacher.id : '';
        booths[boothIdx].teacherName = teacherName;
        booths[boothIdx].seatNumber = seatNumber;
      } else {
        booths.push({
          id: generateId('booth'),
          teacherId: teacher ? teacher.id : '',
          teacherName,
          seatNumber,
          students: [null, null]
        });
      }

      saveState();
      closeBoothModal();
      renderTimetable();
      showToast('講師枠・席番号を更新しました', 'success');
    }

    function deleteBoothFromModal() {
      if (!currentBoothModalContext) return;
      const { dayKey, periodId, boothIdx } = currentBoothModalContext;
      if (boothIdx >= 0) {
        appState.schedule[dayKey][periodId].splice(boothIdx, 1);
        saveState();
      }
      closeBoothModal();
      renderTimetable();
      showToast('ブースを削除しました', 'info');
    }

    function openSlotModal(dayKey, periodId, boothIdx, slotIdx) {
      if (boothIdx < 0) {
        showToast('先に右側の講師欄（+）をクリックして担当講師を設定してください', 'warning');
        return;
      }
      currentSlotModalContext = { dayKey, periodId, boothIdx, slotIdx };
      const dayObj = DAYS.find(d => d.key === dayKey);
      const periodObj = PERIODS.find(p => p.id === periodId);
      const booth = appState.schedule[dayKey][periodId][boothIdx];
      const slot = booth ? booth.students[slotIdx] : null;

      document.getElementById('slot-modal-info').textContent =
        `${dayObj?.label} ${periodObj?.label} / 担当: ${booth?.teacherName || '未設定'} 先生（生徒枠 ${slotIdx + 1}）`;

      const stSel = document.getElementById('slot-modal-student-select');
      stSel.innerHTML = `<option value="">-- 空き枠 --</option>` +
        appState.students.map(s => `<option value="${s.id}" ${slot && slot.studentId === s.id ? 'selected' : ''}>${escapeHtml(s.name)}（${escapeHtml(s.grade)}）</option>`).join('');

      const subSel = document.getElementById('slot-modal-subject-select');
      subSel.innerHTML = getAllKnownSubjects().map(sub =>
        `<option value="${escapeHtml(sub)}" ${slot && slot.subject === sub ? 'selected' : ''}>${escapeHtml(sub)}</option>`
      ).join('');

      document.getElementById('slot-modal-tag-select').value = slot?.tag || 'normal';
      document.getElementById('slot-modal').classList.remove('hidden');
    }

    function onSlotModalStudentChange() {
      const stId = document.getElementById('slot-modal-student-select').value;
      const st = appState.students.find(s => s.id === stId);
      if (st && st.subjects && st.subjects.length > 0) {
        document.getElementById('slot-modal-subject-select').value = st.subjects[0];
      }
    }

    function closeSlotModal() {
      document.getElementById('slot-modal').classList.add('hidden');
      currentSlotModalContext = null;
    }

    function saveSlotFromModal() {
      if (!currentSlotModalContext) return;
      const { dayKey, periodId, boothIdx, slotIdx } = currentSlotModalContext;
      const stId = document.getElementById('slot-modal-student-select').value;
      const subject = document.getElementById('slot-modal-subject-select').value;
      const tag = document.getElementById('slot-modal-tag-select').value;
      const booth = appState.schedule[dayKey][periodId][boothIdx];

      if (!stId) {
        booth.students[slotIdx] = null;
      } else {
        const st = appState.students.find(s => s.id === stId);
        if (st) {
          booth.students[slotIdx] = {
            studentId: st.id,
            studentName: st.name,
            grade: st.grade,
            subject,
            tag
          };
        }
      }

      saveState();
      closeSlotModal();
      renderTimetable();
      showToast('生徒枠を更新しました', 'success');
    }

    function clearSlotFromModal() {
      if (!currentSlotModalContext) return;
      const { dayKey, periodId, boothIdx, slotIdx } = currentSlotModalContext;
      const booth = appState.schedule[dayKey][periodId][boothIdx];
      if (booth) booth.students[slotIdx] = null;
      saveState();
      closeSlotModal();
      renderTimetable();
      showToast('空き枠に戻しました', 'info');
    }

    // ==========================================
    // 13. CSVエクスポート & サンプルデータ読込
    // ==========================================
    function exportTimetableCSV() {
      const rows = [['曜日', '時限', '時間帯', '席番号', '担当講師', '生徒1', '学年1', '科目1', '生徒2', '学年2', '科目2']];
      DAYS.forEach(d => {
        PERIODS.forEach(p => {
          (appState.schedule[d.key]?.[p.id] || []).forEach(b => {
            if (b.interviewId) {
              rows.push([d.label, p.label, p.time, '', b.teacherName, b.interviewLabel, '', '', '', '', '']);
            } else {
              const s1 = b.students[0];
              const s2 = b.students[1];
              rows.push([
                d.label, p.label, p.time,
                b.seatNumber || '',
                b.teacherName || '',
                s1 ? s1.studentName : '', s1 ? s1.grade : '', s1 ? s1.subject : '',
                s2 ? s2.studentName : '', s2 ? s2.grade : '', s2 ? s2.subject : ''
              ]);
            }
          });
        });
      });

      const csvContent = '\uFEFF' + rows.map(r => r.map(v => `"${String(v).replace(/"/g, '""')}"`).join(',')).join('\n');
      const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `教室時間割表_${appState.baseDateStr}.csv`;
      a.click();
      URL.revokeObjectURL(url);
      showToast('CSVファイルをダウンロードしました', 'success');
    }

    function loadSampleData() {
      const t1 = {
        id: 'tc_sample_1',
        name: '高橋 圭佑',
        grades: ['中1', '中2', '中3', '高1', '高2', '高3'],
        subjects: ['英語', '数学', '数学I・A', '数学II・B・C'],
        days: ['mon', 'tue', 'wed', 'thu', 'fri', 'sat'],
        periods: [3, 4, 5],
        fixedSchedules: [],
        assignedStudentIds: ['st_sample_1'],
        fixedStudentRules: {
          st_sample_1: { day: 'mon', period: 3, subject: '数学' }
        }
      };
      const t2 = {
        id: 'tc_sample_2',
        name: '鈴木 美咲',
        grades: ['小4', '小5', '小6', '中1', '中2', '中3'],
        subjects: ['英語', '国語', '社会', '算数'],
        days: ['mon', 'wed', 'thu', 'fri', 'sat'],
        periods: [3, 4, 5],
        fixedSchedules: [],
        assignedStudentIds: ['st_sample_2'],
        fixedStudentRules: {}
      };
      const t3 = {
        id: 'tc_sample_3',
        name: '山本 健一',
        grades: ['中1', '中2', '中3', '高1', '高2'],
        subjects: ['数学', '理科', '物理基礎', '物理', '化学基礎', '化学'],
        days: ['tue', 'wed', 'fri', 'sat'],
        periods: [3, 4, 5],
        fixedSchedules: [],
        assignedStudentIds: [],
        fixedStudentRules: {}
      };

      const st1 = {
        id: 'st_sample_1',
        name: '田中 蓮',
        grade: '中3',
        fixedSlots: [{ day: 'mon', period: 3, subject: '数学' }],
        subjectEntries: [{ subject: '英語', count: 1 }],
        subjects: ['数学', '英語'],
        days: ['mon', 'wed', 'fri'],
        periods: [3, 4]
      };
      const st2 = {
        id: 'st_sample_2',
        name: '佐藤 結衣',
        grade: '中2',
        fixedSlots: [{ day: 'wed', period: 4, subject: '英語' }],
        subjectEntries: [{ subject: '国語', count: 1 }],
        subjects: ['英語', '国語'],
        days: ['tue', 'wed', 'thu'],
        periods: [3, 4]
      };
      const st3 = {
        id: 'st_sample_3',
        name: '伊藤 颯太',
        grade: '高1',
        fixedSlots: [],
        subjectEntries: [{ subject: '数学I・A', count: 1 }, { subject: '英語', count: 1 }],
        subjects: ['数学I・A', '英語'],
        days: ['mon', 'tue', 'thu', 'fri'],
        periods: [4, 5]
      };

      appState.teachers = [t1, t2, t3];
      appState.students = [st1, st2, st3];
      appState.extraLessons = [
        {
          id: 'ex_sample_1',
          lessonType: 'extra',
          courseName: '冬期講習',
          studentId: 'st_sample_1',
          subject: '数学',
          count: 1,
          preferredTeacherId: 'tc_sample_1',
          days: ['thu', 'fri'],
          periods: [4]
        }
      ];
      appState.interviews = [
        {
          id: 'iv_sample_1',
          eventType: 'interview',
          isAllTraining: false,
          familyName: '田中',
          label: '田中様面談',
          dateStr: '',
          day: 'tue',
          period: 3,
          teacherId: 'tc_sample_1',
          teacherName: '高橋 圭佑'
        }
      ];
      appState.exams = [
        {
          id: 'exm_sample_1',
          title: '英検',
          note: '準会場実施',
          dateStr: '',
          day: 'sat',
          startPeriod: 3,
          endPeriod: 3
        }
      ];

      saveState();
      runWeeklyAutoSchedule();
      updateBadges();
      showToast('サンプルデータを読み込み、時間割を作成しました', 'success');
    }

    // ==========================================
    // 14. 初期化処理
    // ==========================================
    window.addEventListener('DOMContentLoaded', () => {
      loadState();
      initSubjectSelectors();
      updateBadges();
      updateCalendarHeaderUI();
      renderTimetable();
    });
  </script>
</body>
</html>
