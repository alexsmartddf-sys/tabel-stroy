<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="theme-color" content="#0f172a">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="Табель Строй">
    <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Crect width='100' height='100' rx='22' fill='%230f172a'/%3E%3Crect x='20' y='24' width='60' height='52' rx='8' fill='%232563eb'/%3E%3Cpath d='M32 42h36M32 54h24M32 66h16' stroke='%23ffffff' stroke-width='6' stroke-linecap='round'/%3E%3Ccircle cx='70' cy='66' r='8' fill='%2310b981'/%3E%3C/svg%3E">
    <title>Табель Строй</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background-color: #e2e8f0;
            margin: 0;
            padding: 0;
            -webkit-tap-highlight-color: transparent;
        }
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
        .thin-scroll::-webkit-scrollbar { height: 6px; width: 6px; }
        .thin-scroll::-webkit-scrollbar-track { background: #f1f5f9; }
        .thin-scroll::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 4px; }
        .sticky-col-shadow { box-shadow: 2px 0 6px -2px rgba(15, 23, 42, 0.08); }
        @keyframes slideUp {
            from { transform: translateY(100%); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }
        .animate-slide-up { animation: slideUp 0.2s cubic-bezier(0.2, 0.8, 0.2, 1) forwards; }
        @media (min-width: 640px) {
            .phone-frame {
                width: 412px;
                height: 840px;
                border-radius: 36px;
                border: 10px solid #0f172a;
                box-shadow: 0 25px 50px -12px rgba(15, 23, 42, 0.35);
                overflow: hidden;
            }
        }
        @media (max-width: 639px) {
            .phone-frame {
                width: 100vw;
                height: 100dvh;
                border-radius: 0;
                border: none;
            }
        }
    </style>
</head>
<body class="flex items-center justify-center min-h-screen sm:p-4">
    <div class="phone-frame bg-slate-50 flex flex-col relative mx-auto overflow-hidden select-none">
        <main id="main-content" class="flex-1 overflow-y-auto no-scrollbar pb-20"></main>
        <nav id="bottom-nav" class="bg-white border-t border-slate-200 px-3 py-2 flex items-center justify-around shrink-0 z-20"></nav>
        <div id="toast" class="fixed sm:absolute bottom-20 left-1/2 -translate-x-1/2 bg-slate-900 text-white text-xs font-semibold px-4 py-2 rounded-full shadow-lg opacity-0 pointer-events-none transition-opacity duration-200 z-50 whitespace-nowrap"></div>
        <div id="modal-root" class="fixed sm:absolute inset-0 z-40 hidden"></div>
    </div>

    <script>
        const STORAGE_KEY = 'tabel_stroy_v3_offline';
        const MONTH_NAMES = ['Январь', 'Февраль', 'Март', 'Апрель', 'Май', 'Июнь', 'Июль', 'Август', 'Сентябрь', 'Октябрь', 'Ноябрь', 'Декабрь'];

        const DEFAULT_STATE = {
            activeTab: 'timesheet',
            selectedMonth: '2026-12',
            selectedSiteId: 'site-1',
            sites: [
                { id: 'site-1', name: 'ЖК Северный', startDate: '2026-12-01' },
                { id: 'site-2', name: 'Школа №14', startDate: '2026-12-15' },
                { id: 'site-3', name: 'Склад Юг', startDate: '2026-12-01' }
            ],
            siteEmployees: {
                'site-1': ['emp-1', 'emp-2', 'emp-3', 'emp-4', 'emp-5', 'emp-6'],
                'site-2': ['emp-2', 'emp-3', 'emp-5'],
                'site-3': ['emp-3', 'emp-6']
            },
            employees: [
                { id: 'emp-1', name: 'Иванов А.С.', role: 'Монолитчик' },
                { id: 'emp-2', name: 'Петров В.И.', role: 'Арматурщик' },
                { id: 'emp-3', name: 'Сидоров К.М.', role: 'Сварщик' },
                { id: 'emp-4', name: 'Смирнов Д.О.', role: 'Разнорабочий' },
                { id: 'emp-5', name: 'Козлов Н.П.', role: 'Электромонтажник' },
                { id: 'emp-6', name: 'Морозов Е.В.', role: 'Бетонщик' }
            ],
            marks: {},
            paid: {},
            notes: {},
            closedSites: {}
        };

        function cloneDefault() {
            return JSON.parse(JSON.stringify(DEFAULT_STATE));
        }

        let state = loadState();

        function loadState() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (!raw) return cloneDefault();
                const parsed = JSON.parse(raw);
                const base = cloneDefault();
                return {
                    ...base,
                    ...parsed,
                    activeTab: parsed.activeTab === 'people' ? 'people' : 'timesheet',
                    selectedMonth: typeof parsed.selectedMonth === 'string' && /^\d{4}-\d{2}$/.test(parsed.selectedMonth) ? parsed.selectedMonth : base.selectedMonth,
                    sites: Array.isArray(parsed.sites) && parsed.sites.length ? parsed.sites : base.sites,
                    employees: Array.isArray(parsed.employees) ? parsed.employees : base.employees,
                    siteEmployees: parsed.siteEmployees && typeof parsed.siteEmployees === 'object' ? parsed.siteEmployees : base.siteEmployees,
                    marks: parsed.marks && typeof parsed.marks === 'object' ? parsed.marks : {},
                    paid: parsed.paid && typeof parsed.paid === 'object' ? parsed.paid : {},
                    notes: parsed.notes && typeof parsed.notes === 'object' ? parsed.notes : {},
                    closedSites: parsed.closedSites && typeof parsed.closedSites === 'object' ? parsed.closedSites : {}
                };
            } catch {
                return cloneDefault();
            }
        }

        function saveState() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify({
                    activeTab: state.activeTab,
                    selectedMonth: state.selectedMonth,
                    selectedSiteId: state.selectedSiteId,
                    sites: state.sites,
                    siteEmployees: state.siteEmployees,
                    employees: state.employees,
                    marks: state.marks,
                    paid: state.paid,
                    notes: state.notes,
                    closedSites: state.closedSites
                }));
            } catch {}
        }

        function parseMonth() {
            const [yStr, mStr] = (state.selectedMonth || '2026-12').split('-');
            const year = Number(yStr) || 2026;
            const monthIndex = Math.min(11, Math.max(0, (Number(mStr) || 12) - 1));
            const daysInMonth = new Date(year, monthIndex + 1, 0).getDate();
            return { year, monthIndex, daysInMonth, keyPrefix: `${year}-${String(monthIndex + 1).padStart(2, '0')}` };
        }

        function isWeekend(year, monthIndex, day) {
            const dow = new Date(year, monthIndex, day).getDay();
            return dow === 0 || dow === 6;
        }

        function isDayBeforeSiteStart(site, year, monthIndex, day) {
            const start = site?.startDate;
            if (!start || !/^\d{4}-\d{2}-\d{2}$/.test(start)) return false;
            const cellDate = `${year}-${String(monthIndex + 1).padStart(2, '0')}-${String(day).padStart(2, '0')}`;
            return cellDate < start;
        }

        function cellKey(siteId, empId, day) {
            const { keyPrefix } = parseMonth();
            return `${keyPrefix}_${siteId}_${empId}_${day}`;
        }

        function getDayMetrics(siteId, empId, day, monthPrefix = null) {
            const prefix = monthPrefix || parseMonth().keyPrefix;
            const key = `${prefix}_${siteId}_${empId}_${day}`;
            const isPaid = state.paid[key] === true;
            const isWorked = state.marks[key] === true || isPaid;
            const note = (state.notes[key] || '').trim();
            return { key, isWorked, isPaid, note };
        }

        function formatCellText(isWorked, isPaid, note) {
            const base = isWorked ? 'Да' : '—';
            const parts = [];
            if (note) parts.push(note);
            if (isPaid) parts.push('вып.');
            return parts.length ? `${base} (${parts.join(', ')})` : base;
        }

        function collectSiteKeysForAllMonths(siteId) {
            const prefixes = new Set([parseMonth().keyPrefix]);
            const marker = `_${siteId}_`;
            [state.marks, state.paid, state.notes].forEach(map => {
                Object.keys(map || {}).forEach(key => {
                    const idx = key.indexOf(marker);
                    if (idx > 0) {
                        const prefix = key.slice(0, idx);
                        if (/^\d{4}-\d{2}$/.test(prefix)) prefixes.add(prefix);
                    }
                });
            });
            return Array.from(prefixes).sort();
        }

        function showToast(msg) {
            const el = document.getElementById('toast');
            el.textContent = msg;
            el.classList.remove('opacity-0');
            el.classList.add('opacity-100');
            clearTimeout(showToast._t);
            showToast._t = setTimeout(() => {
                el.classList.remove('opacity-100');
                el.classList.add('opacity-0');
            }, 1600);
        }

        function getSite() {
            return state.sites.find(s => s.id === state.selectedSiteId) || state.sites[0];
        }

        function getSiteEmployees(siteId) {
            const ids = state.siteEmployees[siteId] || [];
            return state.employees.filter(e => ids.includes(e.id));
        }

        function escapeHtml(str) {
            return String(str ?? '')
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;');
        }

        function openModal(html) {
            const root = document.getElementById('modal-root');
            root.innerHTML = `
                <div onclick="closeModal()" class="absolute inset-0 bg-slate-950/50 backdrop-blur-[1px]"></div>
                <div class="relative z-10 flex items-end sm:items-center justify-center h-full p-2 sm:p-4 pointer-events-none">
                    <div onclick="event.stopPropagation()" class="pointer-events-auto w-full max-w-md bg-white rounded-t-3xl sm:rounded-3xl p-4 shadow-2xl animate-slide-up">
                        ${html}
                    </div>
                </div>
            `;
            root.classList.remove('hidden');
        }

        function closeModal() {
            const root = document.getElementById('modal-root');
            root.classList.add('hidden');
            root.innerHTML = '';
        }

        function renderNav() {
            const tabs = [
                { id: 'timesheet', label: 'Табель', icon: '📋' },
                { id: 'people', label: 'Люди', icon: '👷' }
            ];
            document.getElementById('bottom-nav').innerHTML = tabs.map(t => {
                const active = state.activeTab === t.id;
                return `
                    <button onclick="state.activeTab='${t.id}'; saveState(); render();" class="flex-1 flex flex-col items-center py-1.5 rounded-xl transition ${active ? 'bg-blue-50 text-blue-700 font-bold' : 'text-slate-500 font-medium'}">
                        <span class="text-base leading-none">${t.icon}</span>
                        <span class="text-[11px] mt-1">${t.label}</span>
                    </button>
                `;
            }).join('');
        }

        function renderTimesheet() {
            const site = getSite();
            const roster = getSiteEmployees(site.id);
            const { year, monthIndex, daysInMonth } = parseMonth();
            const days = Array.from({ length: daysInMonth }, (_, i) => i + 1);
            const isClosed = state.closedSites[site.id] === true;

            return `
                <div class="flex flex-col h-full">
                    <div class="bg-white border-b border-slate-200 px-3.5 py-3 space-y-2.5 shrink-0">
                        <div class="flex items-center justify-between gap-2">
                            <div class="flex items-center gap-2 min-w-0">
                                <input type="month" value="${state.selectedMonth}" onchange="state.selectedMonth=this.value; saveState(); render();" class="bg-slate-100 border border-slate-200 rounded-lg px-2 py-1 text-xs font-extrabold text-slate-900 focus:outline-none focus:ring-2 focus:ring-blue-500">
                                ${isClosed ? '<span class="text-[10px] font-bold bg-amber-100 text-amber-800 px-2 py-0.5 rounded-full shrink-0">Закрыт</span>' : ''}
                            </div>
                            <div class="flex items-center gap-1.5 shrink-0">
                                <button onclick="openSiteSummaryModal('all')" class="bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs font-bold px-2.5 py-1.5 rounded-lg active:scale-95 transition">
                                    Итог объекта
                                </button>
                                <button onclick="exportExcel()" class="bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold px-3 py-1.5 rounded-lg active:scale-95 transition">
                                    Excel ⤓
                                </button>
                            </div>
                        </div>
                        <div class="flex items-center gap-2">
                            <select onchange="state.selectedSiteId=this.value; saveState(); render();" class="flex-1 min-w-0 bg-slate-100 border border-slate-200 rounded-xl px-3 py-2 text-sm font-bold text-slate-900 focus:outline-none focus:ring-2 focus:ring-blue-500">
                                ${state.sites.map(s => `<option value="${s.id}" ${s.id === site.id ? 'selected' : ''}>${escapeHtml(s.name)}</option>`).join('')}
                            </select>
                            <button onclick="openAddSiteModal()" class="bg-slate-900 hover:bg-slate-800 text-white text-xs font-bold px-3 py-2.5 rounded-xl shrink-0 active:scale-95 transition">
                                ＋
                            </button>
                            <button onclick="openRosterModal()" class="bg-blue-50 hover:bg-blue-100 text-blue-700 border border-blue-200 text-xs font-bold px-3 py-2.5 rounded-xl shrink-0 active:scale-95 transition">
                                Состав
                            </button>
                        </div>
                    </div>

                    <div class="flex-1 overflow-auto thin-scroll bg-white">
                        ${roster.length === 0 ? `
                            <div class="p-8 text-center space-y-3">
                                <div class="text-sm font-bold text-slate-700">На объекте «${escapeHtml(site.name)}» пока нет людей</div>
                                <button onclick="openRosterModal()" class="bg-blue-600 text-white text-xs font-bold px-4 py-2.5 rounded-xl">
                                    Выбрать состав
                                </button>
                            </div>
                        ` : `
                            <table class="border-collapse text-xs w-max min-w-full">
                                <thead class="sticky top-0 z-10 bg-slate-100 text-slate-700">
                                    <tr>
                                        <th class="sticky left-0 z-20 bg-slate-100 sticky-col-shadow text-left px-3 py-2.5 font-extrabold border-b border-r border-slate-200 min-w-[148px]">
                                            Сотрудник
                                        </th>
                                        ${days.map(d => {
                                            const wk = isWeekend(year, monthIndex, d);
                                            const locked = isDayBeforeSiteStart(site, year, monthIndex, d);
                                            return `<th class="px-1.5 py-2.5 font-bold border-b border-slate-200 min-w-[54px] text-center ${locked ? 'bg-slate-200/70 text-slate-400' : (wk ? 'text-rose-600 bg-rose-50/60' : '')}">${d}</th>`;
                                        }).join('')}
                                        <th class="px-2.5 py-2.5 font-extrabold border-b border-l border-slate-200 bg-slate-100 text-center">Дней</th>
                                        <th class="px-2.5 py-2.5 font-extrabold border-b border-slate-200 bg-emerald-50 text-emerald-800 text-center">Вып.</th>
                                    </tr>
                                </thead>
                                <tbody>
                                    ${roster.map(emp => {
                                        let count = 0;
                                        let paidCount = 0;
                                        const cellsHtml = days.map(d => {
                                            const locked = isDayBeforeSiteStart(site, year, monthIndex, d);
                                            if (locked) {
                                                return `<td class="border-b border-r border-slate-100 p-1 text-center bg-slate-100/70"><span class="inline-flex items-center justify-center w-full h-9 rounded-lg text-slate-300 font-bold">·</span></td>`;
                                            }
                                            const { isWorked: ok, isPaid: paid, note } = getDayMetrics(site.id, emp.id, d);
                                            if (ok) count++;
                                            if (paid) paidCount++;
                                            const label = formatCellText(ok, paid, note);
                                            const cls = paid
                                                ? 'bg-emerald-600 text-white font-extrabold'
                                                : (ok ? 'bg-blue-50 text-blue-700 font-extrabold' : 'bg-slate-50 text-slate-400 font-semibold');
                                            return `
                                                <td class="border-b border-r border-slate-100 p-1 text-center">
                                                    <button onclick="openMarkModal('${emp.id}', ${d})" class="w-full min-h-[36px] px-1 py-0.5 rounded-lg text-[10px] leading-tight flex items-center justify-center text-center transition active:scale-90 ${cls}" title="${escapeHtml(label)}">
                                                        <span class="line-clamp-2 break-words">${escapeHtml(label)}</span>
                                                    </button>
                                                </td>
                                            `;
                                        }).join('');
                                        return `
                                            <tr class="hover:bg-slate-50/60">
                                                <td class="sticky left-0 z-10 bg-white sticky-col-shadow px-3 py-2 border-b border-r border-slate-200">
                                                    <div class="font-bold text-slate-900 truncate max-w-[136px]">${escapeHtml(emp.name)}</div>
                                                    <div class="text-[10px] text-slate-400 truncate max-w-[136px]">${escapeHtml(emp.role || '')}</div>
                                                </td>
                                                ${cellsHtml}
                                                <td class="px-2.5 py-2 border-b border-l border-slate-200 font-extrabold text-slate-900 text-center bg-slate-50">${count}</td>
                                                <td class="px-2.5 py-2 border-b border-slate-200 font-extrabold text-emerald-700 text-center bg-emerald-50/70">${paidCount}</td>
                                            </tr>
                                        `;
                                    }).join('')}
                                </tbody>
                            </table>
                        `}
                    </div>
                </div>
            `;
        }

        function openMarkModal(empId, day) {
            const site = getSite();
            const { year, monthIndex, keyPrefix } = parseMonth();
            if (isDayBeforeSiteStart(site, year, monthIndex, day)) {
                showToast('День до начала объекта');
                return;
            }
            const emp = state.employees.find(e => e.id === empId);
            const key = cellKey(site.id, empId, day);
            const { isWorked: current, isPaid, note } = getDayMetrics(site.id, empId, day);
            const safeNote = escapeHtml(note);

            openModal(`
                <div class="space-y-3">
                    <div class="flex items-center justify-between">
                        <div>
                            <div class="font-extrabold text-slate-900 text-base">${escapeHtml(emp?.name || '')}</div>
                            <div class="text-xs text-slate-500">${escapeHtml(site.name)} · ${day} ${MONTH_NAMES[monthIndex]} ${year} (${keyPrefix})</div>
                        </div>
                        <button onclick="closeModal()" class="w-8 h-8 rounded-full bg-slate-100 text-slate-600 font-bold">✕</button>
                    </div>
                    <div class="grid grid-cols-2 gap-2.5 pt-1">
                        <button onclick="setMark('${key}', true)" class="py-4 rounded-2xl font-extrabold text-base border-2 transition ${current === true ? 'bg-emerald-600 text-white border-emerald-600' : 'bg-emerald-50 text-emerald-700 border-emerald-200 hover:bg-emerald-100'}">
                            ✓ Да
                        </button>
                        <button onclick="setMark('${key}', false)" class="py-4 rounded-2xl font-extrabold text-base border-2 transition ${current === false ? 'bg-slate-800 text-white border-slate-800' : 'bg-slate-100 text-slate-700 border-slate-200 hover:bg-slate-200'}">
                            — Прочерк
                        </button>
                    </div>
                    <button onclick="togglePaid('${key}')" class="w-full py-3 rounded-2xl font-extrabold text-sm border-2 transition ${isPaid ? 'bg-emerald-600 text-white border-emerald-600' : 'bg-emerald-50 text-emerald-700 border-emerald-200 hover:bg-emerald-100'}">
                        ${isPaid ? '₽ Выплачено (нажмите, чтобы снять)' : '₽ Отметить день как выплаченный'}
                    </button>
                    <div class="space-y-1.5 pt-1">
                        <div class="flex flex-wrap gap-1.5">
                            <button type="button" onclick="applyNotePreset('Переработка')" class="text-[11px] font-bold bg-amber-50 text-amber-800 border border-amber-200 px-2.5 py-1 rounded-lg">Переработка</button>
                            <button type="button" onclick="applyNotePreset('Ушёл раньше')" class="text-[11px] font-bold bg-slate-100 text-slate-700 border border-slate-200 px-2.5 py-1 rounded-lg">Ушёл раньше</button>
                            <button type="button" onclick="applyNotePreset('Отпросился')" class="text-[11px] font-bold bg-slate-100 text-slate-700 border border-slate-200 px-2.5 py-1 rounded-lg">Отпросился</button>
                        </div>
                        <div class="flex gap-2">
                            <input id="mark-note-input" type="text" value="${safeNote}" placeholder="Комментарий в скобки (необязательно)" class="flex-1 min-w-0 border border-slate-300 rounded-xl px-3 py-2 text-xs font-medium focus:outline-none focus:ring-2 focus:ring-blue-500">
                            <button onclick="saveNote('${key}')" class="bg-slate-900 text-white text-xs font-bold px-3.5 py-2 rounded-xl shrink-0">
                                Сохранить
                            </button>
                        </div>
                    </div>
                </div>
            `);
        }

        function setMark(key, value) {
            state.marks[key] = value;
            if (!value) state.paid[key] = false;
            saveState();
            closeModal();
            render();
            showToast(value ? 'Отмечено: Да' : 'Отмечено: — (выплата снята)');
        }

        function togglePaid(key) {
            const next = !(state.paid[key] === true);
            state.paid[key] = next;
            if (next) state.marks[key] = true;
            saveState();
            closeModal();
            render();
            showToast(next ? 'День закрыт по выплате' : 'Отметка выплаты снята');
        }

        function saveNote(key) {
            const input = document.getElementById('mark-note-input');
            const text = (input?.value || '').trim();
            if (text) state.notes[key] = text;
            else delete state.notes[key];
            saveState();
            closeModal();
            render();
            showToast(text ? 'Комментарий сохранён' : 'Комментарий удалён');
        }

        function applyNotePreset(tag) {
            const input = document.getElementById('mark-note-input');
            if (!input) return;
            const current = input.value.trim();
            const parts = current ? current.split(',').map(s => s.trim()).filter(Boolean) : [];
            if (!parts.includes(tag)) parts.push(tag);
            input.value = parts.join(', ');
            input.focus();
        }

        function openSiteSummaryModal(scope = 'all') {
            const site = getSite();
            const roster = getSiteEmployees(site.id);
            const { monthIndex, keyPrefix } = parseMonth();
            const isClosed = state.closedSites[site.id] === true;
            const prefixes = scope === 'month' ? [keyPrefix] : collectSiteKeysForAllMonths(site.id);

            let totalDays = 0;
            let totalPaid = 0;
            let totalNotes = 0;
            const rows = roster.map(emp => {
                let worked = 0;
                let paid = 0;
                const notes = [];
                prefixes.forEach(prefix => {
                    const [y, m] = prefix.split('-').map(Number);
                    const dim = new Date(y, m, 0).getDate();
                    for (let d = 1; d <= dim; d++) {
                        if (isDayBeforeSiteStart(site, y, m - 1, d)) continue;
                        const { isWorked, isPaid, note } = getDayMetrics(site.id, emp.id, d, prefix);
                        if (isWorked) worked++;
                        if (isPaid) paid++;
                        if (note) {
                            notes.push(`${prefix.slice(5)}-${String(d).padStart(2, '0')}: ${note}`);
                            totalNotes++;
                        }
                    }
                });
                totalDays += worked;
                totalPaid += paid;
                return { emp, worked, paid, unpaid: Math.max(0, worked - paid), notes };
            });

            openModal(`
                <div class="space-y-3">
                    <div class="flex items-center justify-between">
                        <div>
                            <div class="font-extrabold text-slate-900 text-base">Сводка по окончанию объекта</div>
                            <div class="text-xs text-slate-500">${escapeHtml(site.name)} · старт ${escapeHtml(site.startDate || 'не задан')} · ${isClosed ? 'Объект закрыт' : 'В работе'}</div>
                        </div>
                        <button onclick="closeModal()" class="w-8 h-8 rounded-full bg-slate-100 text-slate-600 font-bold">✕</button>
                    </div>
                    <div class="flex items-center gap-2 text-xs">
                        <span class="font-bold text-slate-600 shrink-0">Дата старта:</span>
                        <input type="date" value="${escapeHtml(site.startDate || '')}" onchange="updateSiteStartDate('${site.id}', this.value)" class="flex-1 bg-slate-100 border border-slate-200 rounded-lg px-2.5 py-1.5 font-bold text-slate-900">
                    </div>
                    <div class="grid grid-cols-2 gap-2 text-xs font-bold">
                        <button onclick="openSiteSummaryModal('all')" class="py-2 rounded-xl border ${scope === 'all' ? 'bg-slate-900 text-white border-slate-900' : 'bg-slate-100 text-slate-700 border-slate-200'}">За весь объект</button>
                        <button onclick="openSiteSummaryModal('month')" class="py-2 rounded-xl border ${scope === 'month' ? 'bg-slate-900 text-white border-slate-900' : 'bg-slate-100 text-slate-700 border-slate-200'}">Только ${MONTH_NAMES[monthIndex]}</button>
                    </div>
                    <div class="grid grid-cols-3 gap-2 text-center">
                        <div class="bg-slate-100 rounded-xl p-2.5">
                            <div class="text-[10px] text-slate-500 font-semibold">Отработано</div>
                            <div class="text-base font-extrabold text-slate-900">${totalDays} дн.</div>
                        </div>
                        <div class="bg-emerald-50 rounded-xl p-2.5">
                            <div class="text-[10px] text-emerald-700 font-semibold">Выплачено</div>
                            <div class="text-base font-extrabold text-emerald-700">${totalPaid} дн.</div>
                        </div>
                        <div class="bg-amber-50 rounded-xl p-2.5">
                            <div class="text-[10px] text-amber-700 font-semibold">К выплате</div>
                            <div class="text-base font-extrabold text-amber-800">${Math.max(0, totalDays - totalPaid)} дн.</div>
                        </div>
                    </div>
                    ${totalNotes ? `<div class="text-[11px] text-amber-900 bg-amber-50 border border-amber-200 rounded-xl px-3 py-1.5 font-semibold">Комментариев / уточнений: ${totalNotes}</div>` : ''}
                    <div class="space-y-2 max-h-60 overflow-y-auto thin-scroll">
                        ${rows.length === 0 ? '<div class="text-xs text-slate-500 text-center py-4">Нет сотрудников на объекте</div>' : rows.map(r => `
                            <div class="border border-slate-200 rounded-xl p-2.5 text-xs space-y-1">
                                <div class="flex items-center justify-between font-bold text-slate-900">
                                    <span>${escapeHtml(r.emp.name)}</span>
                                    <span>${r.worked} дн. · вып. ${r.paid} · ост. ${r.unpaid}</span>
                                </div>
                                ${r.notes.length ? `<div class="text-[11px] text-amber-800 bg-amber-50 rounded-lg px-2 py-1">${escapeHtml(r.notes.join(' | '))}</div>` : ''}
                            </div>
                        `).join('')}
                    </div>
                    <button onclick="toggleCloseSite('${site.id}')" class="w-full py-3 rounded-xl text-sm font-extrabold transition ${isClosed ? 'bg-slate-200 text-slate-800' : 'bg-slate-900 text-white'}">
                        ${isClosed ? 'Открыть объект снова' : 'Завершить и закрыть объект'}
                    </button>
                </div>
            `);
        }

        function toggleCloseSite(siteId) {
            const next = !(state.closedSites[siteId] === true);
            state.closedSites[siteId] = next;
            saveState();
            closeModal();
            render();
            showToast(next ? 'Объект закрыт, сводка зафиксирована' : 'Объект снова открыт');
        }

        function openRosterModal() {
            const site = getSite();
            const current = state.siteEmployees[site.id] || [];
            openModal(`
                <div class="space-y-3">
                    <div class="flex items-center justify-between">
                        <div>
                            <div class="font-extrabold text-slate-900 text-base">Состав объекта</div>
                            <div class="text-xs text-slate-500">${escapeHtml(site.name)}</div>
                        </div>
                        <button onclick="closeModal()" class="w-8 h-8 rounded-full bg-slate-100 text-slate-600 font-bold">✕</button>
                    </div>
                    <div class="bg-slate-50 border border-slate-200 rounded-2xl p-2.5 space-y-2">
                        <div class="text-[11px] font-bold text-slate-600">Новый рабочий на объект</div>
                        <div class="flex gap-1.5">
                            <input id="roster-new-name" type="text" placeholder="ФИО" class="flex-1 min-w-0 bg-white border border-slate-300 rounded-xl px-2.5 py-2 text-xs font-medium focus:outline-none focus:ring-2 focus:ring-blue-500">
                            <input id="roster-new-role" type="text" placeholder="Должность" class="w-28 bg-white border border-slate-300 rounded-xl px-2.5 py-2 text-xs font-medium focus:outline-none focus:ring-2 focus:ring-blue-500">
                            <button type="button" onclick="addEmployeeToCurrentSite()" class="bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold px-3 py-2 rounded-xl shrink-0">
                                ＋
                            </button>
                        </div>
                    </div>
                    <div class="space-y-2 max-h-60 overflow-y-auto thin-scroll">
                        ${state.employees.map(emp => {
                            const checked = current.includes(emp.id);
                            return `
                                <label class="flex items-center justify-between p-3 rounded-xl border ${checked ? 'bg-blue-50 border-blue-300' : 'bg-white border-slate-200'} cursor-pointer">
                                    <div>
                                        <div class="font-bold text-sm text-slate-900">${escapeHtml(emp.name)}</div>
                                        <div class="text-xs text-slate-500">${escapeHtml(emp.role || 'Рабочий')}</div>
                                    </div>
                                    <input type="checkbox" ${checked ? 'checked' : ''} onchange="toggleOnSite('${emp.id}')" class="w-5 h-5 accent-blue-600">
                                </label>
                            `;
                        }).join('')}
                    </div>
                    <button onclick="closeModal(); render();" class="w-full bg-blue-600 text-white font-bold text-sm py-3 rounded-xl">
                        Готово
                    </button>
                </div>
            `);
        }

        function addEmployeeToCurrentSite() {
            const nameInput = document.getElementById('roster-new-name');
            const roleInput = document.getElementById('roster-new-role');
            const name = (nameInput?.value || '').trim();
            const role = (roleInput?.value || '').trim() || 'Рабочий';
            if (!name) return;
            const site = getSite();
            const id = 'emp-' + Date.now();
            state.employees.push({ id, name, role });
            const list = new Set(state.siteEmployees[site.id] || []);
            list.add(id);
            state.siteEmployees[site.id] = Array.from(list);
            saveState();
            openRosterModal();
            showToast('Рабочий добавлен на объект');
        }

        function toggleOnSite(empId) {
            const site = getSite();
            const list = new Set(state.siteEmployees[site.id] || []);
            if (list.has(empId)) list.delete(empId);
            else list.add(empId);
            state.siteEmployees[site.id] = Array.from(list);
            saveState();
            showToast('Состав обновлён');
        }

        function updateSiteStartDate(siteId, startDate) {
            const site = state.sites.find(s => s.id === siteId);
            if (!site) return;
            site.startDate = startDate || '';
            saveState();
            render();
            showToast('Дата старта обновлена');
        }

        function openAddSiteModal() {
            openModal(`
                <div class="space-y-3">
                    <div class="flex items-center justify-between">
                        <div class="font-extrabold text-slate-900 text-base">Новый объект</div>
                        <button onclick="closeModal()" class="w-8 h-8 rounded-full bg-slate-100 text-slate-600 font-bold">✕</button>
                    </div>
                    <input id="new-site-name" type="text" placeholder="Например: ЖК Восточный" class="w-full border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm font-medium focus:outline-none focus:ring-2 focus:ring-blue-500">
                    <div class="space-y-1">
                        <label class="text-xs font-bold text-slate-600">Дата начала объекта</label>
                        <input id="new-site-start" type="date" value="${escapeHtml(state.selectedMonth)}-01" class="w-full border border-slate-300 rounded-xl px-3.5 py-2 text-sm font-medium focus:outline-none focus:ring-2 focus:ring-blue-500">
                    </div>
                    <button onclick="addSite()" class="w-full bg-slate-900 text-white font-bold text-sm py-3 rounded-xl">
                        Добавить объект
                    </button>
                </div>
            `);
        }

        function addSite() {
            const input = document.getElementById('new-site-name');
            const startInput = document.getElementById('new-site-start');
            const name = (input?.value || '').trim();
            if (!name) return;
            const startDate = (startInput?.value || '').trim();
            const id = 'site-' + Date.now();
            state.sites.push({ id, name, startDate });
            state.siteEmployees[id] = [];
            state.selectedSiteId = id;
            saveState();
            closeModal();
            render();
            showToast('Объект добавлен');
        }

        function renderPeople() {
            return `
                <div class="p-4 space-y-3">
                    <div class="flex items-center justify-between">
                        <div>
                            <h1 class="text-lg font-extrabold text-slate-900">Люди</h1>
                            <p class="text-xs text-slate-500">Общий список рабочих (${state.employees.length})</p>
                        </div>
                        <button onclick="openAddEmployeeModal()" class="bg-blue-600 hover:bg-blue-700 text-white text-xs font-bold px-3.5 py-2 rounded-xl active:scale-95 transition">
                            ＋ Добавить
                        </button>
                    </div>
                    <div class="space-y-2">
                        ${state.employees.length === 0 ? `
                            <div class="bg-white border border-slate-200 rounded-2xl p-6 text-center text-xs text-slate-500">
                                Список пуст. Нажмите «Добавить», чтобы внести сотрудника.
                            </div>
                        ` : state.employees.map(emp => `
                            <div class="bg-white border border-slate-200 rounded-2xl px-3.5 py-3 flex items-center justify-between gap-2">
                                <div class="min-w-0">
                                    <div class="font-bold text-sm text-slate-900 truncate">${escapeHtml(emp.name)}</div>
                                    <div class="text-xs text-slate-500 truncate">${escapeHtml(emp.role || 'Рабочий')}</div>
                                </div>
                                <button onclick="deleteEmployee('${emp.id}')" class="text-xs font-bold text-rose-600 bg-rose-50 hover:bg-rose-100 px-2.5 py-1.5 rounded-lg shrink-0">
                                    Удалить
                                </button>
                            </div>
                        `).join('')}
                    </div>
                </div>
            `;
        }

        function openAddEmployeeModal() {
            openModal(`
                <div class="space-y-3">
                    <div class="flex items-center justify-between">
                        <div class="font-extrabold text-slate-900 text-base">Новый сотрудник</div>
                        <button onclick="closeModal()" class="w-8 h-8 rounded-full bg-slate-100 text-slate-600 font-bold">✕</button>
                    </div>
                    <input id="new-emp-name" type="text" placeholder="ФИО, например: Волков А.П." class="w-full border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm font-medium focus:outline-none focus:ring-2 focus:ring-blue-500">
                    <input id="new-emp-role" type="text" placeholder="Должность (необязательно)" class="w-full border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm font-medium focus:outline-none focus:ring-2 focus:ring-blue-500">
                    <button onclick="addEmployee()" class="w-full bg-blue-600 text-white font-bold text-sm py-3 rounded-xl">
                        Сохранить
                    </button>
                </div>
            `);
        }

        function addEmployee() {
            const name = (document.getElementById('new-emp-name')?.value || '').trim();
            const role = (document.getElementById('new-emp-role')?.value || '').trim() || 'Рабочий';
            if (!name) return;
            const id = 'emp-' + Date.now();
            state.employees.push({ id, name, role });
            saveState();
            closeModal();
            render();
            showToast('Сотрудник добавлен');
        }

        function deleteEmployee(empId) {
            state.employees = state.employees.filter(e => e.id !== empId);
            Object.keys(state.siteEmployees).forEach(siteId => {
                state.siteEmployees[siteId] = (state.siteEmployees[siteId] || []).filter(id => id !== empId);
            });
            saveState();
            render();
            showToast('Удалено');
        }

        function exportExcel() {
            const site = getSite();
            const roster = getSiteEmployees(site.id);
            const { year, monthIndex, daysInMonth, keyPrefix } = parseMonth();
            const days = Array.from({ length: daysInMonth }, (_, i) => i + 1);

            const headerCells = [
                'Сотрудник',
                'Должность',
                ...days.map(d => String(d)),
                'Дней',
                'Выплачено дней',
                'Остаток дней',
                'Комментарии'
            ].map(h => `<th style="background:#0f172a;color:#ffffff;border:1px solid #cbd5e1;padding:6px 8px;">${escapeHtml(h)}</th>`).join('');

            const bodyRows = roster.map(emp => {
                let count = 0;
                let paidCount = 0;
                const notes = [];

                const dayCells = days.map(d => {
                    if (isDayBeforeSiteStart(site, year, monthIndex, d)) {
                        return `<td style="background:#f1f5f9;color:#94a3b8;border:1px solid #cbd5e1;text-align:center;">·</td>`;
                    }
                    const { isWorked: ok, isPaid: paid, note } = getDayMetrics(site.id, emp.id, d);
                    if (ok) count++;
                    if (paid) paidCount++;
                    if (note) notes.push(`${d} дн.: ${note}`);
                    const text = formatCellText(ok, paid, note);
                    const bg = paid ? '#ef4444' : (ok ? '#f0f9ff' : '#ffffff');
                    const color = paid ? '#ffffff' : (ok ? '#0369a1' : '#64748b');
                    return `<td bgcolor="${bg}" style="background:${bg};color:${color};border:1px solid #cbd5e1;text-align:center;font-weight:${paid ? '700' : '400'};">${escapeHtml(text)}</td>`;
                }).join('');

                const unpaidCount = Math.max(0, count - paidCount);
                return `
                    <tr>
                        <td style="border:1px solid #cbd5e1;padding:6px 8px;font-weight:700;">${escapeHtml(emp.name)}</td>
                        <td style="border:1px solid #cbd5e1;padding:6px 8px;">${escapeHtml(emp.role)}</td>
                        ${dayCells}
                        <td style="border:1px solid #cbd5e1;padding:6px 8px;text-align:right;font-weight:700;">${count}</td>
                        <td bgcolor="#ef4444" style="background:#ef4444;color:#ffffff;border:1px solid #cbd5e1;padding:6px 8px;text-align:right;font-weight:700;">${paidCount}</td>
                        <td style="border:1px solid #cbd5e1;padding:6px 8px;text-align:right;">${unpaidCount}</td>
                        <td style="border:1px solid #cbd5e1;padding:6px 8px;">${escapeHtml(notes.join(' | '))}</td>
                    </tr>
                `;
            }).join('');

            const html = `
                <html xmlns:o="urn:schemas-microsoft-com:office:office" xmlns:x="urn:schemas-microsoft-com:office:excel" xmlns="http://www.w3.org/TR/REC-html40">
                <head>
                    <meta charset="UTF-8">
                    <!--[if gte mso 9]><xml><x:ExcelWorkbook><x:ExcelWorksheets><x:ExcelWorksheet><x:Name>Табель</x:Name><x:WorksheetOptions><x:DisplayGridlines/></x:WorksheetOptions></x:ExcelWorksheet></x:ExcelWorksheets></x:ExcelWorkbook></xml><![endif]-->
                </head>
                <body>
                    <table>
                        <thead><tr>${headerCells}</tr></thead>
                        <tbody>${bodyRows}</tbody>
                    </table>
                </body>
                </html>
            `;

            const blob = new Blob(['\uFEFF' + html], { type: 'application/vnd.ms-excel;charset=utf-8;' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `tabel_${site.name.replace(/\s+/g, '_')}_${keyPrefix}.xls`;
            a.click();
            URL.revokeObjectURL(url);
            showToast('Excel (.xls) скачан');
        }

        function render() {
            renderNav();
            const main = document.getElementById('main-content');
            main.innerHTML = state.activeTab === 'people' ? renderPeople() : renderTimesheet();
        }

        render();
    </script>
</body>
</html>
