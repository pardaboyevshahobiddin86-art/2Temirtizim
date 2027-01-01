<!DOCTYPE html>
<html lang="uz" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Temir Tizim</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: { sans: ['Inter', 'sans-serif'] },
          colors: {
            iron: {
              950: '#0a0c10',
              900: '#0f1115',
              850: '#14171d',
              800: '#1b1f27',
              700: '#2a2f3a',
              600: '#3b4252',
            }
          }
        }
      }
    };
  </script>
  <style>
    body {
      background-color: #0f1115;
      color: #e2e8f0;
      font-family: 'Inter', sans-serif;
    }
    /* Custom scrollbar for dark metallic theme */
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: #0f1115; }
    ::-webkit-scrollbar-thumb { background: #2a2f3a; border-radius: 9999px; }
    ::-webkit-scrollbar-thumb:hover { background: #3b4252; }
    /* Smooth accordion transition */
    .accordion-content {
      transition: max-height 0.28s ease, opacity 0.22s ease;
    }
    /* Custom metallic checkbox */
    .iron-check {
      appearance: none;
      -webkit-appearance: none;
      width: 18px;
      height: 18px;
      min-width: 18px;
      border-radius: 5px;
      border: 1.5px solid #475569;
      background: #14171d;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      transition: all 0.15s ease;
    }
    .iron-check:checked {
      background: #10b981;
      border-color: #10b981;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 16 16' fill='white' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M12.207 4.793a1 1 0 010 1.414l-5 5a1 1 0 01-1.414 0l-2-2a1 1 0 011.414-1.414L6.5 9.086l4.293-4.293a1 1 0 011.414 0z'/%3E%3C/svg%3E");
      background-size: 13px 13px;
      background-position: center;
      background-repeat: no-repeat;
    }
    .iron-check-optional:checked {
      background: #38bdf8;
      border-color: #38bdf8;
    }
    .iron-check-danger:checked {
      background: #ef4444;
      border-color: #ef4444;
    }
    /* Toast animation */
    @keyframes toastIn {
      from { opacity: 0; transform: translate(-50%, 14px); }
      to { opacity: 1; transform: translate(-50%, 0); }
    }
    .toast-animate {
      animation: toastIn 0.22s ease forwards;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col selection:bg-sky-500/30 selection:text-sky-200">

  <!-- TOP HEADER -->
  <header class="sticky top-0 z-30 bg-iron-900/95 backdrop-blur border-b border-iron-700/80">
    <div class="max-w-5xl mx-auto px-4 sm:px-6 h-14 flex items-center justify-between gap-3">
      <!-- App Emblem & Title -->
      <div class="flex items-center gap-2.5 min-w-0">
        <div class="w-8 h-8 rounded-lg bg-gradient-to-br from-slate-200 via-slate-400 to-slate-600 p-[1.5px] shadow-md shrink-0">
          <div class="w-full h-full rounded-[6px] bg-iron-900 flex items-center justify-center">
            <svg class="w-4 h-4 text-sky-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>
              <path d="M12 8v8"/>
              <path d="M9 11h6"/>
            </svg>
          </div>
        </div>
        <h1 class="text-base sm:text-lg font-bold tracking-tight text-slate-100 truncate">Temir Tizim</h1>
      </div>

      <!-- Compact Undo Button -->
      <button
        id="undoBtn"
        onclick="undoLastAction()"
        title="Oxirgi amalni bekor qilish (Ctrl+Z)"
        class="flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg bg-iron-800 hover:bg-iron-700 border border-iron-700 text-slate-300 hover:text-white text-xs font-medium transition active:scale-95 disabled:opacity-40 disabled:cursor-not-allowed shrink-0"
      >
        <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <path d="M3 7v6h6"/>
          <path d="M21 17a9 9 0 0 0-9-9 9 9 0 0 0-6 2.3L3 13"/>
        </svg>
        <span class="hidden sm:inline">Orqaga</span>
        <span class="text-[10px] text-slate-400 font-normal">Ctrl+Z</span>
      </button>
    </div>

    <!-- Horizontal Navigation Bar (Icons ONLY before labels, NO letter prefixes) -->
    <nav class="border-t border-iron-700/60 bg-iron-950/60 overflow-x-auto">
      <div class="max-w-5xl mx-auto px-3 sm:px-6 flex items-center gap-1 py-1.5 min-w-max" id="navTabs">
        <!-- Rendered by JS -->
      </div>
    </nav>
  </header>

  <!-- MAIN CONTENT -->
  <main class="flex-1 max-w-5xl w-full mx-auto px-4 sm:px-6 py-5 pb-20">
    <div id="tabContent"></div>
  </main>

  <!-- COMPACT BOTTOM-CENTER TOAST NOTIFICATION -->
  <div id="toastContainer" class="fixed bottom-4 left-1/2 -translate-x-1/2 z-50 pointer-events-none flex flex-col items-center gap-1.5 w-max max-w-[92vw]"></div>

  <script>
    // =========================================================
    // 1. CONSTANTS & INITIAL STATE
    // =========================================================
    const STORAGE_KEY = 'temir_tizim_state_v1';
    const TIERS = [
      { id: 1, name: "1-pog'ona", days: 3 },
      { id: 2, name: "2-pog'ona", days: 5 },
      { id: 3, name: "3-pog'ona", days: 7 },
      { id: 4, name: "4-pog'ona", days: 10 },
      { id: 5, name: "5-pog'ona", days: 15 },
      { id: 6, name: "6-pog'ona", days: 20 },
      { id: 7, name: "7-pog'ona", days: 25 }
    ];

    const STAGE_META = {
      telefon: { label: "Telefon rejimi", color: "sky" },
      moliya:  { label: "Moliya", color: "emerald" },
      soglik:  { label: "Sog'lik", color: "amber" },
      vaqt:    { label: "Vaqt", color: "violet" }
    };

    function createDefaultState() {
      return {
        activeTab: 'asosiy',
        selectedTierId: 1,
        // All 4 stages start COLLAPSED (isExpanded: false)
        expanded: {
          telefon: false,
          moliya: false,
          soglik: false,
          vaqt: false
        },
        // Editable titles for 1.2, 1.3, 1.4
        telefonItems: [
          { id: 't1', code: '1.1', label: 'Ishxona yuzasidan', editable: false, checked: false },
          { id: 't2', code: '1.2', label: 'Veylmore', editable: true, checked: false },
          { id: 't3', code: '1.3', label: 'Kingpin Trap', editable: true, checked: false },
          { id: 't4', code: '1.4', label: 'Temir Tizim', editable: true, checked: false },
          { id: 't5', code: '1.5', label: 'Oila, qarindoshlar', editable: false, checked: false },
          { id: 't6', code: '1.6', label: "O'qish yuzasidan dars", editable: false, checked: false }
        ],
        moliya: {
          noCredit: false, // 2.1 REQUIRED
          // 2.2 OPTIONAL (ta'sirsiz)
          optional: {
            solver: { vaqt: false, soglik: false, oila: false, imon: false },
            comfort: { vaqt: false, oila: false, soglik: false, imon: false },
            aesthetic: { hid: false, korinish: false, bezak: false }
          }
        },
        soglik: {
          sendOtherPerson: false, // 3.1.1 REQUIRED
          foodRuleChecked: false, // 3.2 checklist
          foodLimitDays: 0        // 7-kunlik limit counter (0..7)
        },
        vaqt: {
          sleepBy2210: false,     // 4.1.1 REQUIRED
          phoneOtherRoom: false   // 4.1.2 REQUIRED
        },
        // Progress for each of the 4 stages along the 7-tier ladder
        progress: {
          telefon: { tier: 1, day: 0 },
          moliya:  { tier: 1, day: 0 },
          soglik:  { tier: 1, day: 0 },
          vaqt:    { tier: 1, day: 0 }
        },
        // Section: Tizim buzilish holati
        breakdowns: [],
        // Section: Pochta xabarlari
        messages: [],
        // Section: Ustuvor maqsad
        priorityGoal: {
          text: '',
          status: null // 'done' | 'missed' | null
        }
      };
    }

    let state = loadState();
    let historyStack = [];
    let editingTelefonId = null;

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return createDefaultState();
        const parsed = JSON.parse(raw);
        // Merge gently with defaults to avoid missing keys
        const def = createDefaultState();
        return {
          ...def,
          ...parsed,
          expanded: { ...def.expanded }, // always start collapsed on fresh load
          moliya: {
            ...def.moliya,
            ...(parsed.moliya || {}),
            optional: {
              ...def.moliya.optional,
              ...((parsed.moliya && parsed.moliya.optional) || {})
            }
          },
          soglik: { ...def.soglik, ...(parsed.soglik || {}) },
          vaqt: { ...def.vaqt, ...(parsed.vaqt || {}) },
          progress: { ...def.progress, ...(parsed.progress || {}) },
          priorityGoal: { ...def.priorityGoal, ...(parsed.priorityGoal || {}) }
        };
      } catch (e) {
        return createDefaultState();
      }
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (e) {
        console.error('Saqlashda xatolik:', e);
      }
      updateUndoButton();
    }

    function pushHistory() {
      historyStack.push(JSON.stringify(state));
      if (historyStack.length > 40) historyStack.shift();
      updateUndoButton();
    }

    function undoLastAction() {
      if (historyStack.length === 0) {
        showToast("Orqaga qaytish uchun amal yo'q", "info");
        return;
      }
      const prev = historyStack.pop();
      state = JSON.parse(prev);
      saveState();
      render();
      showToast("Oxirgi amal bekor qilindi", "info");
    }

    function updateUndoButton() {
      const btn = document.getElementById('undoBtn');
      if (btn) btn.disabled = historyStack.length === 0;
    }

    // Bind Ctrl+Z / Cmd+Z globally
    document.addEventListener('keydown', (e) => {
      if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === 'z') {
        const tag = (e.target.tagName || '').toLowerCase();
        if (tag === 'input' || tag === 'textarea') return;
        e.preventDefault();
        undoLastAction();
      }
    });

    // =========================================================
    // 2. HELPERS: TIME, MESSAGES, TOAST
    // =========================================================
    function formatNow() {
      const d = new Date();
      const pad = (n) => String(n).padStart(2, '0');
      return `${pad(d.getDate())}.${pad(d.getMonth() + 1)}.${d.getFullYear()} ${pad(d.getHours())}:${pad(d.getMinutes())}`;
    }

    function getThreeDaysLaterDate() {
      const d = new Date();
      d.setDate(d.getDate() + 3);
      return d.toISOString().split('T')[0];
    }

    function addMessage(title, body, type = 'warning') {
      state.messages.unshift({
        id: 'msg_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6),
        title,
        body,
        type, // 'warning' | 'danger' | 'success'
        time: formatNow(),
        read: false
      });
    }

    function showToast(text, type = 'info') {
      const container = document.getElementById('toastContainer');
      const el = document.createElement('div');
      const colorMap = {
        success: 'border-emerald-500/50 text-emerald-200 bg-iron-850/95',
        danger:  'border-red-500/50 text-red-200 bg-iron-850/95',
        warning: 'border-amber-500/50 text-amber-200 bg-iron-850/95',
        info:    'border-iron-600 text-slate-200 bg-iron-850/95'
      };
      el.className = `toast-animate px-3.5 py-1.5 rounded-full border shadow-lg text-xs font-medium backdrop-blur ${colorMap[type] || colorMap.info}`;
      el.textContent = text;
      container.innerHTML = '';
      container.appendChild(el);
      setTimeout(() => {
        if (el.parentNode) {
          el.style.opacity = '0';
          el.style.transition = 'opacity 0.25s ease';
          setTimeout(() => el.remove(), 260);
        }
      }, 3200);
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    // =========================================================
    // 3. NAVIGATION
    // =========================================================
    const NAV_ITEMS = [
      {
        id: 'asosiy',
        label: 'Asosiy',
        icon: `<svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 11l3 3L22 4"/><path d="M21 12v7a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11"/></svg>`
      },
      {
        id: 'statistika',
        label: 'Statistika',
        icon: `<svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="18" y1="20" x2="18" y2="10"/><line x1="12" y1="20" x2="12" y2="4"/><line x1="6" y1="20" x2="6" y2="14"/></svg>`
      },
      {
        id: 'buzilish',
        label: 'Tizim buzilishi',
        icon: `<svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M10.29 3.86L1.82 18a2 2 0 0 0 1.71 3h16.94a2 2 0 0 0 1.71-3L13.71 3.86a2 2 0 0 0-3.42 0z"/><line x1="12" y1="9" x2="12" y2="13"/><line x1="12" y1="17" x2="12.01" y2="17"/></svg>`
      },
      {
        id: 'pochta',
        label: 'Pochta xabarlari',
        icon: `<svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/><polyline points="22,6 12,13 2,6"/></svg>`
      },
      {
        id: 'maqsad',
        label: 'Ustuvor maqsad',
        icon: `<svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><circle cx="12" cy="12" r="6"/><circle cx="12" cy="12" r="2"/></svg>`
      }
    ];

    function setTab(tabId) {
      state.activeTab = tabId;
      saveState();
      render();
    }

    function renderNav() {
      const unreadCount = state.messages.filter(m => !m.read).length;
      const el = document.getElementById('navTabs');
      el.innerHTML = NAV_ITEMS.map(item => {
        const active = state.activeTab === item.id;
        return `
          <button
            onclick="setTab('${item.id}')"
            class="flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-xs sm:text-sm font-medium transition whitespace-nowrap ${
              active
                ? 'bg-sky-500/15 text-sky-300 border border-sky-500/40'
                : 'text-slate-400 hover:text-slate-200 hover:bg-iron-800/80 border border-transparent'
            }"
          >
            ${item.icon}
            <span>${item.label}</span>
            ${item.id === 'pochta' && unreadCount > 0 ? `<span class="ml-0.5 px-1.5 py-0.2 rounded-full bg-red-500 text-white text-[10px] font-bold leading-tight">${unreadCount}</span>` : ''}
          </button>
        `;
      }).join('');
    }

    // =========================================================
    // 4. RENDER DISPATCHER
    // =========================================================
    function render() {
      renderNav();
      const container = document.getElementById('tabContent');
      switch (state.activeTab) {
        case 'asosiy': container.innerHTML = renderAsosiy(); break;
        case 'statistika': container.innerHTML = renderStatistika(); break;
        case 'buzilish': container.innerHTML = renderBuzilish(); break;
        case 'pochta': container.innerHTML = renderPochta(); break;
        case 'maqsad': container.innerHTML = renderMaqsad(); break;
        default: container.innerHTML = renderAsosiy();
      }
      updateUndoButton();
    }

    // =========================================================
    // 5. SECTION 1: ASOSIY (4 COLLAPSIBLE STAGES)
    // =========================================================
    function toggleStage(key) {
      state.expanded[key] = !state.expanded[key];
      saveState();
      render();
    }

    function toggleTelefonItem(id) {
      pushHistory();
      const item = state.telefonItems.find(x => x.id === id);
      if (item) item.checked = !item.checked;
      saveState();
      render();
    }

    function startEditTelefon(id) {
      editingTelefonId = id;
      render();
      setTimeout(() => {
        const input = document.getElementById('edit_tel_' + id);
        if (input) { input.focus(); input.select(); }
      }, 20);
    }

    function saveEditTelefon(id) {
      const input = document.getElementById('edit_tel_' + id);
      if (!input) return;
      const val = input.value.trim();
      if (val) {
        pushHistory();
        const item = state.telefonItems.find(x => x.id === id);
        if (item) item.label = val;
        saveState();
        showToast("Nomi yangilandi", "success");
      }
      editingTelefonId = null;
      render();
    }

    function cancelEditTelefon() {
      editingTelefonId = null;
      render();
    }

    function toggleMoliyaNoCredit() {
      pushHistory();
      state.moliya.noCredit = !state.moliya.noCredit;
      saveState();
      render();
    }

    function toggleMoliyaOpt(group, key) {
      pushHistory();
      state.moliya.optional[group][key] = !state.moliya.optional[group][key];
      saveState();
      render();
    }

    function toggleSoglikField(field) {
      pushHistory();
      state.soglik[field] = !state.soglik[field];
      saveState();
      render();
    }

    function addFoodLimitDay() {
      pushHistory();
      if (state.soglik.foodLimitDays >= 7) {
        state.soglik.foodLimitDays = 0;
        showToast("7 kunlik limit sikli yangilandi (0/7)", "info");
      } else {
        state.soglik.foodLimitDays += 1;
        showToast(`Oziq-ovqat limiti: ${state.soglik.foodLimitDays}/7 kun`, "success");
      }
      saveState();
      render();
    }

    function toggleVaqtField(field) {
      pushHistory();
      state.vaqt[field] = !state.vaqt[field];
      saveState();
      render();
    }

    // Clear checkmarks inside a specific stage
    function clearStage(stageKey) {
      pushHistory();
      if (stageKey === 'telefon') {
        state.telefonItems.forEach(i => i.checked = false);
      } else if (stageKey === 'moliya') {
        state.moliya.noCredit = false;
        Object.keys(state.moliya.optional).forEach(g => {
          Object.keys(state.moliya.optional[g]).forEach(k => {
            state.moliya.optional[g][k] = false;
          });
        });
      } else if (stageKey === 'soglik') {
        state.soglik.sendOtherPerson = false;
        state.soglik.foodRuleChecked = false;
      } else if (stageKey === 'vaqt') {
        state.vaqt.sleepBy2210 = false;
        state.vaqt.phoneOtherRoom = false;
      }
      saveState();
      render();
      showToast(`${STAGE_META[stageKey].label}: belgilar tozalandi`, "info");
    }

    // Evaluate and save a specific stage's streak
    function evaluateStage(stageKey) {
      pushHistory();
      let passed = false;
      let missingText = '';

      if (stageKey === 'telefon') {
        const unchecked = state.telefonItems.filter(i => !i.checked);
        passed = unchecked.length === 0;
        if (!passed) missingText = unchecked.map(i => i.code + ') ' + i.label).join(', ');
      } else if (stageKey === 'moliya') {
        // ONLY 2.1 Kredit olmadim is required! 2.2 is TA'SIRSIZ (optional).
        passed = !!state.moliya.noCredit;
        if (!passed) missingText = '2.1) Kredit olmadim';
      } else if (stageKey === 'soglik') {
        const missing = [];
        if (!state.soglik.sendOtherPerson) missing.push('3.1.1) Boshqa odamni jo‘natish');
        if (!state.soglik.foodRuleChecked) missing.push('3.2) Oziq-ovqat rejimi');
        passed = missing.length === 0;
        if (!passed) missingText = missing.join(', ');
      } else if (stageKey === 'vaqt') {
        const missing = [];
        if (!state.vaqt.sleepBy2210) missing.push('4.1.1) 22:10 gacha uyquga yotish');
        if (!state.vaqt.phoneOtherRoom) missing.push('4.1.2) Telefonni boshqa xonaga chiqarish');
        passed = missing.length === 0;
        if (!passed) missingText = missing.join(', ');
      }

      const p = state.progress[stageKey];
      const tierInfo = TIERS.find(t => t.id === p.tier) || TIERS[0];

      if (passed) {
        p.day += 1;
        if (p.day >= tierInfo.days) {
          if (p.tier < 7) {
            const finishedTier = p.tier;
            p.tier += 1;
            p.day = 0;
            addMessage(
              `${STAGE_META[stageKey].label}: Yangi pog'ona!`,
              `Tabriklaymiz! ${finishedTier}-pog'ona (${tierInfo.days} kun) yakunlandi. Endi ${p.tier}-pog'onadasiz.`,
              'success'
            );
            showToast(`${STAGE_META[stageKey].label}: ${p.tier}-pog'onaga ko'tarildingiz!`, "success");
          } else {
            p.day = tierInfo.days;
            showToast(`${STAGE_META[stageKey].label}: 7-pog'ona maksimum!`, "success");
          }
        } else {
          showToast(`${STAGE_META[stageKey].label}: +1 kun (${p.day}/${tierInfo.days})`, "success");
        }
      } else {
        // Reset current tier progress to 0 and log to Pochta xabarlari
        p.day = 0;
        addMessage(
          `${STAGE_META[stageKey].label}: Jarayon 0 ga tushdi`,
          `Bajarilmagan band(lar): ${missingText}. ${p.tier}-pog'ona qaytadan (0-kundan) boshlandi.`,
          'danger'
        );
        showToast(`${STAGE_META[stageKey].label}: 0 ga tushdi (pochtaga yozildi)`, "danger");
      }

      saveState();
      render();
    }

    function renderStageCard(key, title, subtitle, badgeText, innerHtml) {
      const isOpen = state.expanded[key];
      const p = state.progress[key];
      const tierObj = TIERS.find(t => t.id === p.tier) || TIERS[0];

      return `
        <section class="rounded-xl bg-iron-850 border border-iron-700/80 overflow-hidden shadow-sm">
          <!-- Stage Header -->
          <button
            onclick="toggleStage('${key}')"
            class="w-full px-4 sm:px-5 py-3.5 flex items-center justify-between gap-3 text-left hover:bg-iron-800/70 transition"
          >
            <div class="min-w-0">
              <div class="flex items-center gap-2 flex-wrap">
                <h2 class="text-sm sm:text-base font-semibold text-slate-100">${title}</h2>
                <span class="px-2 py-0.5 rounded-md text-[11px] font-medium bg-iron-800 border border-iron-700 text-slate-300">
                  ${p.tier}-pog'ona · ${p.day}/${tierObj.days} kun
                </span>
              </div>
              <p class="text-xs text-slate-400 mt-0.5 truncate">${subtitle}</p>
            </div>
            <svg class="w-5 h-5 text-slate-400 shrink-0 transition-transform duration-200 ${isOpen ? 'rotate-180' : ''}" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <polyline points="6 9 12 15 18 9"/>
            </svg>
          </button>

          <!-- Stage Collapsible Content -->
          <div class="${isOpen ? 'block border-t border-iron-700/60' : 'hidden'}">
            <div class="px-4 sm:px-5 py-4 space-y-3">
              ${innerHtml}
            </div>
            <!-- Stage Action Footer -->
            <div class="px-4 sm:px-5 py-3 bg-iron-900/60 border-t border-iron-700/60 flex flex-wrap items-center justify-between gap-2">
              <button
                onclick="clearStage('${key}')"
                class="px-3 py-1.5 rounded-lg text-xs font-medium text-slate-300 hover:text-white bg-iron-800 hover:bg-iron-700 border border-iron-700 transition active:scale-95"
              >
                Tozalash
              </button>
              <button
                onclick="evaluateStage('${key}')"
                class="px-3.5 py-1.5 rounded-lg text-xs font-semibold text-white bg-sky-600 hover:bg-sky-500 shadow-sm transition active:scale-95"
              >
                Bosqichni yakunlash / Saqlash
              </button>
            </div>
          </div>
        </section>
      `;
    }

    function renderAsosiy() {
      // 1. Telefon rejimi HTML
      const telefonHtml = `
        <div class="space-y-2">
          ${state.telefonItems.map(item => `
            <div class="flex items-center justify-between gap-2 p-2.5 rounded-lg bg-iron-900/70 border border-iron-700/60 hover:border-iron-600 transition">
              <div class="flex items-center gap-3 min-w-0 flex-1">
                <input
                  type="checkbox"
                  class="iron-check"
                  ${item.checked ? 'checked' : ''}
                  onchange="toggleTelefonItem('${item.id}')"
                />
                ${editingTelefonId === item.id ? `
                  <div class="flex items-center gap-1.5 flex-1">
                    <input
                      id="edit_tel_${item.id}"
                      type="text"
                      value="${escapeHtml(item.label)}"
                      onkeydown="if(event.key==='Enter') saveEditTelefon('${item.id}'); if(event.key==='Escape') cancelEditTelefon();"
                      class="w-full px-2 py-1 text-sm rounded bg-iron-800 border border-sky-500/60 text-slate-100 focus:outline-none"
                    />
                    <button onclick="saveEditTelefon('${item.id}')" class="px-2 py-1 text-xs rounded bg-emerald-600 hover:bg-emerald-500 text-white">Saqlash</button>
                    <button onclick="cancelEditTelefon()" class="px-2 py-1 text-xs rounded bg-iron-700 text-slate-300">Bekor</button>
                  </div>
                ` : `
                  <label onclick="toggleTelefonItem('${item.id}')" class="text-sm cursor-pointer truncate ${item.checked ? 'text-slate-400 line-through' : 'text-slate-200'}">
                    <span class="text-slate-500 font-medium mr-1">${item.code})</span>${escapeHtml(item.label)}
                  </label>
                `}
              </div>
              ${item.editable && editingTelefonId !== item.id ? `
                <button
                  onclick="startEditTelefon('${item.id}')"
                  title="Tahrirlash"
                  class="p-1.5 rounded-md text-slate-400 hover:text-sky-300 hover:bg-iron-800 transition shrink-0"
                >
                  <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 20h9"/><path d="M16.5 3.5a2.121 2.121 0 0 1 3 3L7 19l-4 1 1-4L16.5 3.5z"/></svg>
                </button>
              ` : ''}
            </div>
          `).join('')}
        </div>
      `;

      // 2. Moliya HTML
      const mOpt = state.moliya.optional;
      const moliyaHtml = `
        <!-- 2.1 Required -->
        <label class="flex items-center gap-3 p-2.5 rounded-lg bg-iron-900/70 border border-iron-700/60 hover:border-emerald-500/40 cursor-pointer transition">
          <input type="checkbox" class="iron-check" ${state.moliya.noCredit ? 'checked' : ''} onchange="toggleMoliyaNoCredit()" />
          <span class="text-sm ${state.moliya.noCredit ? 'text-slate-400 line-through' : 'text-slate-200'}">
            <span class="text-slate-500 font-medium mr-1">2.1)</span>Kredit olmadim
          </span>
        </label>

        <!-- 2.2 Optional (ta'sirsiz) -->
        <div class="mt-3 p-3.5 rounded-xl bg-iron-900/40 border border-dashed border-iron-700 space-y-3">
          <div class="flex items-center justify-between gap-2 flex-wrap">
            <h3 class="text-sm font-medium text-slate-300">2.2) 100 mingdan katta tovarlar</h3>
            <span class="px-2 py-0.5 rounded text-[11px] bg-sky-500/10 text-sky-300 border border-sky-500/20">ta'sirsiz</span>
          </div>

          <!-- 2.2.1 -->
          <div class="p-3 rounded-lg bg-iron-850/90 border border-iron-700/50 space-y-2">
            <p class="text-xs font-semibold text-slate-200">2.2.1) Muammo hal qiluvchi</p>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2">
              ${[
                ['vaqt', 'Vaqt'],
                ['soglik', "Sog'lik"],
                ['oila', 'Oila'],
                ['imon', 'Imon va shaxsiy rivojlanish']
              ].map(([k, lbl]) => `
                <label class="flex items-center gap-2 text-xs text-slate-300 cursor-pointer">
                  <input type="checkbox" class="iron-check iron-check-optional" ${mOpt.solver[k] ? 'checked' : ''} onchange="toggleMoliyaOpt('solver','${k}')" />
                  <span>${lbl}</span>
                </label>
              `).join('')}
            </div>
            <p class="text-[11px] text-emerald-400/90 pt-1 border-t border-iron-700/50 italic">Xulosa: Olish mumkin. Lekin kreditga emas.</p>
          </div>

          <!-- 2.2.2 -->
          <div class="p-3 rounded-lg bg-iron-850/90 border border-iron-700/50 space-y-2">
            <p class="text-xs font-semibold text-slate-200">2.2.2) Qo'shimcha qulaylik beruvchi</p>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2">
              ${[
                ['vaqt', 'Vaqt'],
                ['oila', 'Oila'],
                ['soglik', "Sog'lik"],
                ['imon', 'Imon va shaxsiy rivojlanish']
              ].map(([k, lbl]) => `
                <label class="flex items-center gap-2 text-xs text-slate-300 cursor-pointer">
                  <input type="checkbox" class="iron-check iron-check-optional" ${mOpt.comfort[k] ? 'checked' : ''} onchange="toggleMoliyaOpt('comfort','${k}')" />
                  <span>${lbl}</span>
                </label>
              `).join('')}
            </div>
            <p class="text-[11px] text-amber-400/90 pt-1 border-t border-iron-700/50 italic">Xulosa: Olsa bo'ladi, lekin 2 kunlik muzlatish va qayta o'ylash va bu narsani faqat naqd pulga, kreditga emas.</p>
          </div>

          <!-- 2.2.3 -->
          <div class="p-3 rounded-lg bg-iron-850/90 border border-iron-700/50 space-y-2">
            <p class="text-xs font-semibold text-slate-200">2.2.3) Estetika</p>
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-2">
              ${[
                ['hid', 'Yoqimli hid'],
                ['korinish', "Chiroyli ko'rinish"],
                ['bezak', 'Bezak dekoratsiya']
              ].map(([k, lbl]) => `
                <label class="flex items-center gap-2 text-xs text-slate-300 cursor-pointer">
                  <input type="checkbox" class="iron-check iron-check-optional" ${mOpt.aesthetic[k] ? 'checked' : ''} onchange="toggleMoliyaOpt('aesthetic','${k}')" />
                  <span>${lbl}</span>
                </label>
              `).join('')}
            </div>
            <p class="text-[11px] text-sky-400/90 pt-1 border-t border-iron-700/50 italic">Xulosa: Bitta sikl to'liq tugatilgach ruxsat va ko'p marta foydalanish mumkin bo'lishi shart.</p>
          </div>
        </div>
      `;

      // 3. Sog'lik HTML
      const dotsHtml = Array.from({ length: 7 }, (_, i) => {
        const filled = i < state.soglik.foodLimitDays;
        return `<span class="w-5 h-5 rounded-full text-[10px] font-semibold flex items-center justify-center border ${
          filled
            ? 'bg-amber-500/25 border-amber-400 text-amber-200'
            : 'bg-iron-800 border-iron-700 text-slate-500'
        }">${i + 1}</span>`;
      }).join('');

      const soglikHtml = `
        <div class="p-3 rounded-lg bg-iron-900/70 border border-iron-700/60 space-y-2">
          <p class="text-xs font-semibold text-slate-300">3.1) Do'kon rejimi (ichuvchilar, chekuvchilar)</p>
          <label class="flex items-center gap-3 cursor-pointer">
            <input type="checkbox" class="iron-check" ${state.soglik.sendOtherPerson ? 'checked' : ''} onchange="toggleSoglikField('sendOtherPerson')" />
            <span class="text-sm ${state.soglik.sendOtherPerson ? 'text-slate-400 line-through' : 'text-slate-200'}">
              3.1.1) Ichish, chekish odati borlar uchun albatta boshqa odamni jo'natish
            </span>
          </label>
        </div>

        <div class="p-3 rounded-lg bg-iron-900/70 border border-iron-700/60 space-y-3">
          <label class="flex items-start gap-3 cursor-pointer">
            <input type="checkbox" class="iron-check mt-0.5" ${state.soglik.foodRuleChecked ? 'checked' : ''} onchange="toggleSoglikField('foodRuleChecked')" />
            <span class="text-sm ${state.soglik.foodRuleChecked ? 'text-slate-400 line-through' : 'text-slate-200'}">
              <span class="font-semibold">3.2) Oziq-ovqat rejimi:</span> Gazli ichimliklar va kolbasa mahsulotlari — haftada 1 marta, 50 ming so'mgacha
            </span>
          </label>
          <div class="pt-2 border-t border-iron-700/60 flex items-center justify-between flex-wrap gap-3">
            <div class="flex items-center gap-1.5">
              <span class="text-xs text-slate-400 mr-1">7-kunlik limit:</span>
              ${dotsHtml}
            </div>
            <button
              onclick="addFoodLimitDay()"
              class="px-2.5 py-1 rounded-md text-xs font-medium bg-amber-600/20 hover:bg-amber-600/35 text-amber-300 border border-amber-500/40 transition active:scale-95"
            >
              + Kun qo'shish
            </button>
          </div>
        </div>
      `;

      // 4. Vaqt HTML
      const vaqtHtml = `
        <div class="p-3 rounded-lg bg-iron-900/70 border border-iron-700/60 space-y-2.5">
          <p class="text-xs font-semibold text-slate-300">4.1) Tungi uyqu</p>
          <label class="flex items-center gap-3 cursor-pointer">
            <input type="checkbox" class="iron-check" ${state.vaqt.sleepBy2210 ? 'checked' : ''} onchange="toggleVaqtField('sleepBy2210')" />
            <span class="text-sm ${state.vaqt.sleepBy2210 ? 'text-slate-400 line-through' : 'text-slate-200'}">
              4.1.1) 22:10 gacha uyquga yotdim
            </span>
          </label>
          <label class="flex items-center gap-3 cursor-pointer">
            <input type="checkbox" class="iron-check" ${state.vaqt.phoneOtherRoom ? 'checked' : ''} onchange="toggleVaqtField('phoneOtherRoom')" />
            <span class="text-sm ${state.vaqt.phoneOtherRoom ? 'text-slate-400 line-through' : 'text-slate-200'}">
              4.1.2) Telefonni boshqa xonaga chiqardim
            </span>
          </label>
        </div>
      `;

      return `
        <div class="space-y-3.5">
          ${renderStageCard('telefon', '1) Telefon rejimi', '6 ta topshiriq (1.2, 1.3, 1.4 tahrirlanadi)', '', telefonHtml)}
          ${renderStageCard('moliya', '2) Moliya', 'Kredit nazorati va 100 mingdan katta tovarlar tahlili', '', moliyaHtml)}
          ${renderStageCard('soglik', "3) Sog'lik", "Do'kon rejimi va 7 kunlik oziq-ovqat limiti", '', soglikHtml)}
          ${renderStageCard('vaqt', '4) Vaqt', 'Tungi uyqu va telefonni uzoqlashtirish', '', vaqtHtml)}
        </div>
      `;
    }

    // =========================================================
    // 6. SECTION 2: STATISTIKA (7-TIER VISUAL LADDER)
    // =========================================================
    function selectTier(id) {
      state.selectedTierId = id;
      saveState();
      render();
    }

    function renderStatistika() {
      const selectedTier = TIERS.find(t => t.id === state.selectedTierId) || TIERS[0];

      return `
        <div class="space-y-5">
          <!-- 4 Stages Current Overview -->
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3">
            ${Object.keys(STAGE_META).map(key => {
              const p = state.progress[key];
              const tierObj = TIERS.find(t => t.id === p.tier) || TIERS[0];
              const pct = Math.min(100, Math.round((p.day / tierObj.days) * 100));
              return `
                <div class="p-3.5 rounded-xl bg-iron-850 border border-iron-700/80 space-y-2">
                  <div class="flex items-center justify-between gap-2">
                    <span class="text-sm font-semibold text-slate-100">${STAGE_META[key].label}</span>
                    <span class="text-[11px] font-medium px-2 py-0.5 rounded bg-iron-800 border border-iron-700 text-sky-300">${p.tier}-pog'ona</span>
                  </div>
                  <div class="flex items-baseline justify-between text-xs text-slate-400">
                    <span>${p.day}-kun / ${tierObj.days} kun</span>
                    <span class="font-medium text-slate-300">${pct}%</span>
                  </div>
                  <div class="h-2 rounded-full bg-iron-950 overflow-hidden border border-iron-700/60">
                    <div class="h-full bg-gradient-to-r from-sky-500 to-emerald-400 transition-all duration-300" style="width:${pct}%"></div>
                  </div>
                </div>
              `;
            }).join('')}
          </div>

          <!-- 7 Visual Tiers (Clickable) -->
          <div class="rounded-xl bg-iron-850 border border-iron-700/80 p-4 sm:p-5 space-y-4">
            <h2 class="text-sm sm:text-base font-semibold text-slate-100">7 Pog'onali Zinapoya</h2>
            <div class="grid grid-cols-2 sm:grid-cols-4 lg:grid-cols-7 gap-2">
              ${TIERS.map(t => {
                const active = state.selectedTierId === t.id;
                const countHere = Object.keys(STAGE_META).filter(k => state.progress[k].tier === t.id).length;
                return `
                  <button
                    onclick="selectTier(${t.id})"
                    class="p-3 rounded-xl border text-left transition active:scale-95 ${
                      active
                        ? 'bg-sky-500/15 border-sky-500/60 text-sky-200'
                        : 'bg-iron-900/70 border-iron-700/70 text-slate-300 hover:border-iron-500'
                    }"
                  >
                    <div class="text-xs font-bold">${t.name}</div>
                    <div class="text-[11px] text-slate-400 mt-0.5">${t.days} kun</div>
                    ${countHere > 0 ? `<div class="mt-2 inline-block px-1.5 py-0.5 rounded bg-emerald-500/20 text-emerald-300 text-[10px] font-medium">${countHere} ta bosqich</div>` : `<div class="mt-2 text-[10px] text-slate-600">—</div>`}
                  </button>
                `;
              }).join('')}
            </div>

            <!-- Selected Tier Detail Panel -->
            <div class="p-4 rounded-xl bg-iron-900/80 border border-iron-700/70 space-y-3">
              <div class="flex items-center justify-between flex-wrap gap-2">
                <h3 class="text-sm font-semibold text-sky-300">${selectedTier.name} — ${selectedTier.days} kun ketma-ket</h3>
                <span class="text-xs text-slate-400">Har bir bosqich holati</span>
              </div>
              <div class="space-y-2.5">
                ${Object.keys(STAGE_META).map(key => {
                  const p = state.progress[key];
                  let statusText = '';
                  let barPct = 0;
                  let barColor = 'bg-slate-600';
                  if (p.tier > selectedTier.id) {
                    statusText = 'Yakunlangan';
                    barPct = 100;
                    barColor = 'bg-emerald-500';
                  } else if (p.tier === selectedTier.id) {
                    statusText = `${p.day} / ${selectedTier.days} kun`;
                    barPct = Math.round((p.day / selectedTier.days) * 100);
                    barColor = 'bg-sky-500';
                  } else {
                    statusText = `Hali yetilmagan (${p.tier}-pog'onada)`;
                    barPct = 0;
                  }
                  return `
                    <div class="space-y-1">
                      <div class="flex items-center justify-between text-xs">
                        <span class="font-medium text-slate-200">${STAGE_META[key].label}</span>
                        <span class="text-slate-400">${statusText}</span>
                      </div>
                      <div class="h-1.5 rounded-full bg-iron-950 overflow-hidden">
                        <div class="h-full ${barColor} transition-all duration-300" style="width:${barPct}%"></div>
                      </div>
                    </div>
                  `;
                }).join('')}
              </div>
            </div>
          </div>
        </div>
      `;
    }

    // =========================================================
    // 7. SECTION 3: TIZIM BUZILISH HOLATI
    // =========================================================
    function saveBreakdown(e) {
      e.preventDefault();
      const reason = document.getElementById('brReason').value.trim();
      const solution = document.getElementById('brSolution').value.trim();
      const deadline = document.getElementById('brDeadline').value;

      if (!reason || !solution) {
        showToast("Sabab va taklif maydonlarini to'ldiring", "warning");
        return;
      }

      pushHistory();
      state.breakdowns.unshift({
        id: 'br_' + Date.now(),
        reason,
        solution,
        deadline: deadline || getThreeDaysLaterDate(),
        createdAt: formatNow(),
        done: false
      });
      saveState();
      render();
      showToast("Buzilish holati saqlandi", "success");
    }

    function toggleBreakdownDone(id) {
      pushHistory();
      const item = state.breakdowns.find(b => b.id === id);
      if (item) item.done = !item.done;
      saveState();
      render();
    }

    function deleteBreakdown(id) {
      pushHistory();
      state.breakdowns = state.breakdowns.filter(b => b.id !== id);
      saveState();
      render();
      showToast("Yozuv o'chirildi", "info");
    }

    function renderBuzilish() {
      const defaultDeadline = getThreeDaysLaterDate();
      return `
        <div class="space-y-5">
          <form onsubmit="saveBreakdown(event)" class="rounded-xl bg-iron-850 border border-iron-700/80 p-4 sm:p-5 space-y-4">
            <h2 class="text-sm sm:text-base font-semibold text-slate-100">Tizim buzilish holati</h2>

            <div class="space-y-1.5">
              <label class="text-xs font-medium text-slate-300">1) Nima sababdan buzildi?</label>
              <textarea
                id="brReason"
                rows="3"
                placeholder="Sababini batafsil yozing..."
                class="w-full px-3 py-2 rounded-lg bg-iron-900 border border-iron-700 text-sm text-slate-100 placeholder-slate-500 focus:outline-none focus:border-sky-500"
              ></textarea>
            </div>

            <div class="space-y-1.5">
              <label class="text-xs font-medium text-slate-300">2) Bartaraf etish bo'yicha taklif</label>
              <textarea
                id="brSolution"
                rows="3"
                placeholder="Qanday yechim va chora ko'riladi..."
                class="w-full px-3 py-2 rounded-lg bg-iron-900 border border-iron-700 text-sm text-slate-100 placeholder-slate-500 focus:outline-none focus:border-sky-500"
              ></textarea>
            </div>

            <div class="space-y-1.5">
              <label class="text-xs font-medium text-slate-300">3) 3 kun ichida amalga oshirish kerak (muddat)</label>
              <input
                id="brDeadline"
                type="date"
                value="${defaultDeadline}"
                class="px-3 py-2 rounded-lg bg-iron-900 border border-iron-700 text-sm text-slate-100 focus:outline-none focus:border-sky-500"
              />
            </div>

            <button
              type="submit"
              class="px-4 py-2 rounded-lg bg-sky-600 hover:bg-sky-500 text-white text-sm font-medium transition active:scale-95"
            >
              Saqlash
            </button>
          </form>

          <!-- Saved Entries -->
          <div class="space-y-3">
            ${state.breakdowns.length === 0 ? `
              <div class="p-6 rounded-xl bg-iron-850/60 border border-dashed border-iron-700 text-center text-sm text-slate-500">
                Hozircha saqlangan buzilish holatlari yo'q.
              </div>
            ` : state.breakdowns.map(b => `
              <div class="p-4 rounded-xl bg-iron-850 border ${b.done ? 'border-emerald-500/40' : 'border-iron-700/80'} space-y-2.5">
                <div class="flex items-start justify-between gap-2">
                  <div class="flex items-center gap-2.5">
                    <input type="checkbox" class="iron-check" ${b.done ? 'checked' : ''} onchange="toggleBreakdownDone('${b.id}')" />
                    <span class="text-xs text-slate-400">${b.createdAt}</span>
                    <span class="px-2 py-0.5 rounded text-[11px] font-medium ${b.done ? 'bg-emerald-500/15 text-emerald-300' : 'bg-amber-500/15 text-amber-300'}">
                      Muddat: ${b.deadline}
                    </span>
                  </div>
                  <button onclick="deleteBreakdown('${b.id}')" class="text-xs text-slate-500 hover:text-red-400 transition">O'chirish</button>
                </div>
                <div class="text-sm space-y-1 ${b.done ? 'opacity-60 line-through' : ''}">
                  <p class="text-slate-200"><span class="text-slate-400 font-medium">Sabab:</span> ${escapeHtml(b.reason)}</p>
                  <p class="text-slate-200"><span class="text-slate-400 font-medium">Taklif:</span> ${escapeHtml(b.solution)}</p>
                </div>
              </div>
            `).join('')}
          </div>
        </div>
      `;
    }

    // =========================================================
    // 8. SECTION 4: POCHTA XABARLARI
    // =========================================================
    function markAllRead() {
      pushHistory();
      state.messages.forEach(m => m.read = true);
      saveState();
      render();
      showToast("Barcha xabarlar o'qilgan deb belgilandi", "info");
    }

    function clearMessages() {
      if (state.messages.length === 0) return;
      pushHistory();
      state.messages = [];
      saveState();
      render();
      showToast("Pochta tarixi tozalandi", "info");
    }

    function renderPochta() {
      const badgeStyles = {
        danger:  'border-red-500/40 bg-red-500/5',
        warning: 'border-amber-500/40 bg-amber-500/5',
        success: 'border-emerald-500/40 bg-emerald-500/5'
      };
      return `
        <div class="space-y-4">
          <div class="flex items-center justify-between flex-wrap gap-2">
            <h2 class="text-sm sm:text-base font-semibold text-slate-100">Pochta xabarlari</h2>
            <div class="flex items-center gap-2">
              <button onclick="markAllRead()" class="px-3 py-1.5 rounded-lg text-xs font-medium bg-iron-800 hover:bg-iron-700 border border-iron-700 text-slate-300 transition">
                Hammasini o'qilgan qilish
              </button>
              <button onclick="clearMessages()" class="px-3 py-1.5 rounded-lg text-xs font-medium bg-iron-800 hover:bg-red-900/40 border border-iron-700 text-slate-300 hover:text-red-300 transition">
                Tarixni tozalash
              </button>
            </div>
          </div>

          ${state.messages.length === 0 ? `
            <div class="p-8 rounded-xl bg-iron-850/60 border border-dashed border-iron-700 text-center text-sm text-slate-500">
              Pochta qutisi bo'sh.
            </div>
          ` : `
            <div class="space-y-2.5">
              ${state.messages.map(m => `
                <div class="p-4 rounded-xl border ${badgeStyles[m.type] || 'border-iron-700 bg-iron-850'} space-y-1">
                  <div class="flex items-center justify-between gap-2">
                    <div class="flex items-center gap-2">
                      ${!m.read ? `<span class="w-2 h-2 rounded-full bg-sky-400"></span>` : ''}
                      <h3 class="text-sm font-semibold text-slate-100">${escapeHtml(m.title)}</h3>
                    </div>
                    <span class="text-[11px] text-slate-400 shrink-0">${m.time}</span>
                  </div>
                  <p class="text-xs sm:text-sm text-slate-300">${escapeHtml(m.body)}</p>
                </div>
              `).join('')}
            </div>
          `}
        </div>
      `;
    }

    // =========================================================
    // 9. SECTION 5: USTUVOR MAQSAD
    // =========================================================
    function updateGoalText(val) {
      state.priorityGoal.text = val;
      saveState();
    }

    function setGoalStatus(status) {
      pushHistory();
      state.priorityGoal.status = state.priorityGoal.status === status ? null : status;
      saveState();
      render();
    }

    function confirmPriorityGoal() {
      const status = state.priorityGoal.status;
      if (!status) {
        showToast("Bajardim yoki Bajarmadim bandini tanlang", "warning");
        return;
      }

      pushHistory();
      if (status === 'done') {
        showToast("Ustuvor maqsad bajarildi! Hech narsa o'zgarmadi.", "success");
      } else {
        // Pick ONE random stage out of the 4 and subtract 1 day (floor at 0)
        const keys = Object.keys(STAGE_META);
        const randomKey = keys[Math.floor(Math.random() * keys.length)];
        const p = state.progress[randomKey];
        const prevDay = p.day;
        p.day = Math.max(0, p.day - 1);

        const goalLabel = state.priorityGoal.text.trim() || "Ustuvor maqsad";
        addMessage(
          `Ustuvor maqsad bajarilmadi (-1 kun)`,
          `"${goalLabel}" bajarilmadi. Tasodifiy bosqich — "${STAGE_META[randomKey].label}" dan 1 kun ayrildi (${prevDay} -> ${p.day}-kun).`,
          'danger'
        );
        showToast(`${STAGE_META[randomKey].label}: -1 kun ayrildi!`, "danger");
      }
      state.priorityGoal.status = null;
      saveState();
      render();
    }

    function renderMaqsad() {
      const st = state.priorityGoal.status;
      return `
        <div class="rounded-xl bg-iron-850 border border-iron-700/80 p-4 sm:p-5 space-y-4 max-w-2xl">
          <h2 class="text-sm sm:text-base font-semibold text-slate-100">Ustuvor maqsad</h2>

          <div class="space-y-1.5">
            <label class="text-xs font-medium text-slate-300">Bugungi asosiy maqsadingiz</label>
            <textarea
              rows="3"
              oninput="updateGoalText(this.value)"
              placeholder="Ustuvor maqsadingizni yozing..."
              class="w-full px-3 py-2 rounded-lg bg-iron-900 border border-iron-700 text-sm text-slate-100 placeholder-slate-500 focus:outline-none focus:border-sky-500"
            >${escapeHtml(state.priorityGoal.text)}</textarea>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
            <label class="flex items-center gap-3 p-3 rounded-lg border cursor-pointer transition ${
              st === 'done'
                ? 'bg-emerald-500/15 border-emerald-500/50 text-emerald-200'
                : 'bg-iron-900/70 border-iron-700 text-slate-200 hover:border-iron-500'
            }">
              <input type="checkbox" class="iron-check" ${st === 'done' ? 'checked' : ''} onchange="setGoalStatus('done')" />
              <span class="text-sm font-medium">1) Bajardim</span>
            </label>

            <label class="flex items-center gap-3 p-3 rounded-lg border cursor-pointer transition ${
              st === 'missed'
                ? 'bg-red-500/15 border-red-500/50 text-red-200'
                : 'bg-iron-900/70 border-iron-700 text-slate-200 hover:border-iron-500'
            }">
              <input type="checkbox" class="iron-check iron-check-danger" ${st === 'missed' ? 'checked' : ''} onchange="setGoalStatus('missed')" />
              <span class="text-sm font-medium">2) Bajarmadim</span>
            </label>
          </div>

          <div class="pt-1 flex items-center justify-between flex-wrap gap-3">
            <p class="text-xs text-slate-400">Agar bajarilmasa, 4 bosqichning tasodifiy biridan -1 kun ayriladi.</p>
            <button
              onclick="confirmPriorityGoal()"
              class="px-4 py-2 rounded-lg bg-sky-600 hover:bg-sky-500 text-white text-sm font-medium transition active:scale-95"
            >
              Holatni tasdiqlash
            </button>
          </div>
        </div>
      `;
    }

    // Initial render
    render();
  </script>
</body>
</html>
