const types = [
    {id: 'sentence_ordering', n: 'Mise en ordre (Frasi)'},
    {id: 'dressing', n: 'Dressing Game (Mapper / Lavagna)'},
    {id: 'domino', n: 'Domino Chain'},
    {id: 'anagramme', n: 'Anagramme (Ordering)'},
    {id: 'autocollantes', n: 'Autocollantes (Stickers)'},
    {id: 'rebus', n: 'Texte à trous (Rebus)'},
    {id: 'crossword', n: 'Mots Croisés (Cruciverba)'},
    {id: 'phrase_rebus', n: 'Phrase-rébus (Glisser-déposer)'},
    {id: 'loto_directions', n: 'Loto (Tombola)'},
    {id: 'association', n: 'Association (Immagini / Etichette)'},
    {id: 'hourra_tense', n: 'Audio quiz'},
    {id: 'image_mystere', n: 'Image mystère (Immagine nascosta)'},
    {id: 'hourra_memory', n: 'Memory quiz'},
    {id: 'memory_cartes', n: 'Memory cartes'},
    {id: 'hourra_timeline', n: 'Ligne du temps (Linea del tempo)'},
    {id: 'quiz_simple', n: 'Quiz simple (Quiz semplice)'}
];

let items = [], dbImg = {}, dbAud = {}, curStep = 0, curLvl = 'facile', status = [], activeKey = "";
let errorTracker = [];
let mappedZones = []; let cwData = []; let cwClues = []; let rebusData = {}; 
let cwVerbLabel = ""; let cwShowClues = true;
let cwDisplayOptions = {}; let cwBuilderLevel = 'facile';
function getCWDisplayOptions(level = curLvl) {
    const saved = cwDisplayOptions[level] || {};
    return { numbers: saved.numbers !== false, pronouns: saved.pronouns !== false,
        clues: typeof saved.clues === 'boolean' ? saved.clues : cwShowClues };
}
let cwActiveEntryKey = ""; // parola/direzione attiva nel cruciverba
const CW_BUILDER_SIZE = 16; // area di creazione piu' ampia; il player mostra solo quanto serve

let autocollantesData = { facile: {}, difficile: {} };
let phraseRebusData = { facile: { mode: 'word', items: [] }, difficile: { mode: 'word', items: [] } };
let phraseBuilderLevel = 'facile';
let autoBuilderLevel = 'facile', autoBuilderKey = '', autoDrawMode = null, autoDraftCrop = null, autoPointerState = null;

let isMuted = false;
let dressingPlayback = {audio:null, utterance:null, paused:false, mode:''};
function getDressingReadingText(level=curLvl) {
    if (isPlayerMode()) return String(GAME_CONFIG.dressingFullText?.[level] || '').trim();
    return String(document.getElementById('dressing-full-' + (level==='facile'?'f':'d'))?.value || '').trim();
}
// Preserve the spacing around the Mapper placeholder across drag/drop,
// generated audio and the solutions. When no space was typed, add one after
// an independent French subject pronoun (TU..., NOUS...), but never after
// an apostrophe (J'...) or inside a stem (HABIT... + ONS).
function dressingInlineParts(label, word = '') {
    const raw = String(label || '');
    const marker = raw.indexOf('...');
    if (marker < 0) return { before: raw, after: '', spaceBefore: false, spaceAfter: false };
    const rawBefore = raw.slice(0, marker);
    const rawAfter = raw.slice(marker + 3);
    const before = rawBefore.replace(/\s+$/u, '');
    const after = rawAfter.replace(/^\s+/u, '');
    const standalonePronoun = /^(?:je|tu|il|elle|on|nous|vous|ils|elles)$/iu;
    const spaceBefore = /\s$/u.test(rawBefore) || standalonePronoun.test(before.trim());
    const spaceAfter = /^\s/u.test(rawAfter) ||
        (standalonePronoun.test(String(word || '').trim()) && /^[\p{L}\p{N}]/u.test(after));
    return { before, after, spaceBefore, spaceAfter };
}
function dressingCompletedText(label, word) {
    const parts = dressingInlineParts(label, word);
    return parts.before + (parts.spaceBefore ? ' ' : '') + String(word || '') +
        (parts.spaceAfter ? ' ' : '') + parts.after;
}
function fillDressingReadingFromMapper(level) {
    const id = 'dressing-full-' + (level === 'facile' ? 'f' : 'd');
    const input = document.getElementById(id);
    if (!input) return;
    const lines = mappedZones.filter(z => z.kind !== 'static' && z.label && z.label.includes('...'))
        .map(z => dressingCompletedText(z.label, z.word).trim()).filter(Boolean);
    if (!lines.length) { alert('Nel Mapper non ci sono frasi da completare. Scrivi le frasi manualmente.'); return; }
    const d=activityAudioFull(level);
    if ((activityAudioSettings[d.key]?.text||input.value).trim() && !confirm('Sostituire il testo esistente con le frasi del Mapper?')) return;
    input.value = lines.join('\n');
    activityAudioSetText(level,d.key,input.value);
    if(activityAudioResolved(d,level).mode==='none')activityAudioSetMode(level,d.key,'tts');
    else {renderActivityAudioPanel(level);if(level===curLvl&&getCurrentType()==='dressing')loadStep(curStep);}
}
function stopDressingAudio() {
    if (dressingPlayback.audio) { try {dressingPlayback.audio.pause(); dressingPlayback.audio.currentTime=0;} catch (_) {} }
    if (dressingPlayback.mode === 'tts' && window.speechSynthesis) window.speechSynthesis.cancel();
    dressingPlayback = {audio:null, utterance:null, paused:false, mode:''};
}
function updateDressingAudioUI() {
    const icon = document.querySelector('#dressing-audio-main .dressing-audio-icon');
    if (icon) icon.textContent = dressingPlayback.paused ? '▶' : (dressingPlayback.mode ? '⏸' : '▶');
}
function playDressingFullAudio(restart = false) {
    const a=activityAudioResolved(activityAudioFull());
    if(a.mode==='none')return;
    const text=a.text, src=a.mode==='file'?a.src:null;
    if(a.mode==='file'&&!src){alert('Audio indisponible.');return;}
    if(!src&&!text){alert('Inserisci le frasi complete nel configuratore.');return;}
    if(!dressingPlayback.mode)phraseStopMultiPlayback();
    if (!restart && dressingPlayback.mode === 'file' && dressingPlayback.audio) {
        if (dressingPlayback.audio.paused) dressingPlayback.audio.play().catch(()=>{});
        else dressingPlayback.audio.pause();
        dressingPlayback.paused = dressingPlayback.audio.paused;
        updateDressingAudioUI(); return;
    }
    if (!restart && dressingPlayback.mode === 'tts' && window.speechSynthesis) {
        if (dressingPlayback.paused) window.speechSynthesis.resume();
        else window.speechSynthesis.pause();
        dressingPlayback.paused = !dressingPlayback.paused;
        updateDressingAudioUI(); return;
    }
    stopDressingAudio();
    if (src) {
        const audio = new Audio(src);
        dressingPlayback = {audio,utterance:null,paused:false,mode:'file'};
        audio.onended = () => {dressingPlayback.mode='';updateDressingAudioUI();};
        audio.play().catch(()=>{});
    } else if ('speechSynthesis' in window) {
        const u = new SpeechSynthesisUtterance(text.replace(/\n+/g,' '));
        u.lang = 'fr-FR'; u.rate = .6;
        const voices = window.speechSynthesis.getVoices();
        const french = voices.filter(v => /^fr[-_]/i.test(v.lang));
        u.voice = french.find(v => /male|thomas|henri|nicolas|paul/i.test(v.name)) || french[0] || null;
        u.onend = u.onerror = () => {dressingPlayback.mode='';updateDressingAudioUI();};
        dressingPlayback = {audio:null,utterance:u,paused:false,mode:'tts'};
        window.speechSynthesis.speak(u);
    }
    updateDressingAudioUI();
}
function restartDressingFullAudio() {playDressingFullAudio(true);}
function fitDressingZones(board) {
    if (!board || !board.isConnected) return;
    board.querySelectorAll('.dressing-map-zone').forEach(zone => {
        zone.style.removeProperty('font-size');
        let size = Math.min(30, Math.max(8, board.clientWidth / 30));
        zone.style.fontSize = size + 'px';
        // Fit the whole authored label and drop zone INSIDE the mapped rectangle.
        while ((zone.scrollWidth > zone.clientWidth + 1 || zone.scrollHeight > zone.clientHeight + 1) && size > 7) {
            size = Math.max(7, size - .5); zone.style.fontSize = size + 'px';
        }
    });
}
function scheduleDressingFit() {
    const board = document.querySelector('#main-content .dressing-board');
    if (board) requestAnimationFrame(() => fitDressingZones(board));
}

// Dressing is a single board: the learner explicitly submits it after all
// interactive zones are solved. Fixed labels and unused distractors do not count.
function isDressingBoardComplete() {
    const targets = Array.from(document.querySelectorAll('#main-content .dressing-board [data-expected]'));
    return targets.length > 0 && targets.every(target => target.dataset.dressingSolved === 'true');
}
function updateDressingVerifyButton() {
    const button = document.getElementById('dressing-verify-btn');
    if (!button) return;
    const complete = isDressingBoardComplete();
    button.hidden = !complete;
    button.disabled = !complete;
    document.getElementById('pool')?.classList.toggle('dressing-pool-complete', complete);
    scheduleDressingFit();
}
function verifyDressing() {
    const button = document.getElementById('dressing-verify-btn');
    if (getCurrentType() !== 'dressing' || !button || button.disabled || !isDressingBoardComplete()) return;
    button.disabled = true;
    stopDressingAudio();
    showEndScreen();
}


// Stato condiviso del player audio del testo completo Phrase-rebus.
// Se esiste un audio caricato usa HTMLAudioElement; altrimenti usa lo stesso
// SpeechSynthesis delle consegne (fr-FR, rate 0.6).
let phraseMultiPlayback = { mode: '', audio: null, utterance: null, paused: false, text: '' };

// Mantiene una sola serie di istanze Sortable attive per schermata.
// Evita listener duplicati e rallentamenti quando l'anteprima viene ricaricata più volte.
let activeSortables = [];
function destroyActiveSortables() {
    activeSortables.forEach(instance => {
        try { instance.destroy(); } catch (_) {}
    });
    activeSortables = [];
}
function createSortable(el, options) {
    if (!el || typeof Sortable === 'undefined') return null;
    const instance = new Sortable(el, options);
    activeSortables.push(instance);
    return instance;
}

function isPlayerMode() { return typeof GAME_CONFIG !== 'undefined'; }
function getCurrentType() {
    if (isPlayerMode()) return GAME_CONFIG.levels?.[curLvl]?.type || 'sentence_ordering';
    const id = curLvl === 'facile' ? 'type-f' : 'type-d';
    return document.getElementById(id)?.value || 'sentence_ordering';
}
function getCurrentItems() {
    if (isPlayerMode()) return GAME_CONFIG.levels?.[curLvl]?.items || [];
    return items;
}

function isStepReadingEnabled() {
    if (isPlayerMode()) return GAME_CONFIG.levels?.[curLvl]?.readEachSentence !== false;
    const id = curLvl === 'facile' ? 'read-step-f' : 'read-step-d';
    const el = document.getElementById(id);
    return el ? el.checked : true;
}
function getDominoSettings() {
    if (isPlayerMode()) {
        const cfg = GAME_CONFIG.domino || {};
        return {
            fontSize: Math.max(12, Math.min(26, Number(cfg.fontSize) || 18)),
            autoFit: cfg.autoFit !== false,
            useUnitColor: cfg.useUnitColor !== false,
            color: cfg.color || GAME_CONFIG.uniteColor || '#E84C7B'
        };
    }
    const fontEl = document.getElementById('domino-font-size');
    const autoFitEl = document.getElementById('domino-autofit');
    const useUnitEl = document.getElementById('domino-use-unit-color');
    const colorEl = document.getElementById('domino-color');
    return {
        fontSize: Math.max(12, Math.min(26, Number(fontEl?.value) || 18)),
        autoFit: autoFitEl ? autoFitEl.checked : true,
        useUnitColor: useUnitEl ? useUnitEl.checked : true,
        color: (useUnitEl ? useUnitEl.checked : true) ? (document.getElementById('in-color')?.value || '#E84C7B') : (colorEl?.value || '#E84C7B')
    };
}


function escapeDominoHtml(value) {
    return String(value ?? '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
}

function dominoLabelHtml(value) {
    // Keep whole French words. Legacy syllable breaks (&shy; / soft hyphens)
    // are removed; editorial <br> is accepted only after a standalone article.
    let raw = String(value ?? '').trim().replace(/&shy;|\u00ad/gi, '');
    // A break within a word is not a word boundary: join the syllables.
    // A break after an article is allowed, e.g. LA<br>FENÊTRE.
    raw = raw.replace(/-<br\s*\/?\s*>/gi, '');
    raw = raw.replace(/<br\s*\/?\s*>/gi, (match, offset, text) => {
        const before = text.slice(0, offset).replace(/<br\s*\/?\s*>/gi, ' ').trim();
        if (/(?:^|\s)(?:LA|LE|LES|L[’']|UN|UNE|DES|DU|DE|D[’'])$/i.test(before)) return '\n';
        // If there is a space earlier in the label, this may be a word boundary.
        // Otherwise treat it as an illegal syllable break and join the pieces.
        return /\s/.test(before) ? ' ' : '';
    });
    const lines = raw.split('\n');
    const renderLine = line => line.split(/(\s+)/).map(part => {
        if (/^\s+$/.test(part)) return ' ';
        return `<span class="domino-word">${escapeDominoHtml(part)}</span>`;
    }).join('');
    return `<span class="domino-label" lang="fr">${lines.map(renderLine).join('<br>')}</span>`;
}

function fitDominoSolutionText(root = document) {
    root.querySelectorAll('.domino-solution-text:not(.domino-end-block)').forEach(el => {
        el.style.removeProperty('font-size');
        let font = parseFloat(getComputedStyle(el).fontSize) || 17;
        while ((el.scrollWidth > el.clientWidth + 1 || el.scrollHeight > el.clientHeight + 1) && font > 10) {
            font = Math.max(10, font - .5);
            el.style.fontSize = `${font}px`;
        }
    });
}

function fitDominoTileText(root = document) {
    const nodes = root.querySelectorAll('.domino-tile .tile-text:not(.domino-end-block)');
    nodes.forEach(el => {
        const tile = el.closest('.domino-tile');
        if (tile) {
            // Domino v40: la porzione immagine resta sempre della stessa dimensione,
            // indipendentemente dalla lunghezza del testo. Adattiamo SOLO il font.
            tile.classList.remove('domino-short-label', 'domino-medium-label', 'domino-wide-label', 'domino-long-label');
        }

        el.style.removeProperty('font-size');
        const base = parseFloat(getComputedStyle(el).fontSize) || 18;
        let size = base;
        const minSize = 8;
        // Riduce soltanto la singola tessera finche' ogni parola rimane intera.
        // Il ritorno a capo e' consentito esclusivamente tra parole (es. LA / COUVERTURE).
        while ((el.scrollWidth > el.clientWidth + 1 || el.scrollHeight > el.clientHeight + 1) && size > minSize) {
            size = Math.max(minSize, size - 0.5);
            el.style.fontSize = `${size}px`;
        }
        // Non allarghiamo la porzione di testo: il riquadro immagine non deve
        // mai restringersi, nemmeno quando l'etichetta e' particolarmente lunga.
    });
}

function dominoHexToRgba(hex, alpha) {
    let value = String(hex || '').trim().replace('#','');
    if (value.length === 3) value = value.split('').map(c => c+c).join('');
    if (!/^[0-9a-f]{6}$/i.test(value)) value = 'E84C7B';
    const n = parseInt(value, 16);
    const r = (n >> 16) & 255, g = (n >> 8) & 255, b = n & 255;
    return `rgba(${r}, ${g}, ${b}, ${alpha})`;
}

// Restituisce una tinta SOLIDA del colore scelto mescolata con il bianco.
// A differenza dell'rgba trasparente, nasconde davvero i connettori che passano dietro la tessera.
function dominoTintOnWhite(hex, strength = 0.12) {
    let value = String(hex || '').trim().replace('#','');
    if (value.length === 3) value = value.split('').map(c => c+c).join('');
    if (!/^[0-9a-f]{6}$/i.test(value)) value = 'E84C7B';
    const n = parseInt(value, 16);
    const rgb = [(n >> 16) & 255, (n >> 8) & 255, n & 255];
    const mixed = rgb.map(c => Math.round(255 + (c - 255) * strength));
    return `rgb(${mixed[0]}, ${mixed[1]}, ${mixed[2]})`;
}

function applyDominoTheme(root = document) {
    const settings = getDominoSettings();
    const color = settings.color || '#E84C7B';
    const target = root?.documentElement || document.documentElement;
    target.style.setProperty('--domino-accent', color);
    // Sfondi solidi ma molto chiari: il colore resta quello scelto e il percorso non traspare sotto le tessere.
    target.style.setProperty('--domino-tile-bg', dominoTintOnWhite(color, 0.12));
    target.style.setProperty('--domino-image-bg', dominoTintOnWhite(color, 0.055));
    target.style.setProperty('--domino-font-size', `${settings.fontSize}px`);
    const value = document.getElementById('domino-font-value');
    if (value) value.textContent = `${settings.fontSize} px`;
    const custom = document.getElementById('domino-color');
    if (custom) custom.disabled = settings.useUnitColor;
}

function changeDominoFont(delta) {
    const el = document.getElementById('domino-font-size');
    if (!el) return;
    el.value = String(Math.max(12, Math.min(26, Number(el.value || 18) + delta)));
    applyDominoTheme();
    if (getCurrentType() === 'domino') startGame();
}

function updateDominoOptions() {
    applyDominoTheme();
    if (getCurrentType() === 'domino') startGame();
}

// Header condiviso tra anteprima e output SCORM 2004.
// Il colore della fascetta e' indipendente dal colore del badge Unité.
function setLessonRibbonColor(color) {
    const ribbon = document.getElementById('res-lecon-wrapper');
    if (!ribbon) return;
    const valid = /^#[0-9a-f]{6}$/i.test(String(color || '')) ? color : '#EFA92C';
    ribbon.style.setProperty('--lesson-color', valid);
    const rgb = [1, 3, 5].map(i => parseInt(valid.slice(i, i + 2), 16) / 255);
    const luminance = rgb.map(v => v <= 0.04045 ? v / 12.92 : ((v + 0.055) / 1.055) ** 2.4)
        .reduce((sum, v, i) => sum + v * [0.2126, 0.7152, 0.0722][i], 0);
    ribbon.style.setProperty('--lesson-text-color', luminance > 0.55 ? '#1F2937' : '#FFFFFF');
}

let headerFitQueued = false;
function scheduleHeaderTitleFit() {
    if (headerFitQueued) return;
    headerFitQueued = true;
    requestAnimationFrame(() => {
        headerFitQueued = false;
        fitHeaderTitle();
    });
}

// Tenta di tenere il titolo su una riga, senza troncamenti o ellissi.
// Solo per titoli eccezionalmente lunghi usa due righe come fallback leggibile.
function fitHeaderTitle() {
    const title = document.getElementById('res-titre');
    if (!title || !title.parentElement) return;
    const width = title.parentElement.getBoundingClientRect().width;
    if (width < 24) return;
    const maxSize = Math.min(27, Math.max(19, 19 + (width - 280) * 0.018));
    const minSize = width < 430 ? 11 : 13;
    title.classList.remove('header-title-multiline');
    const setSize = n => title.style.setProperty('--header-title-size', `${n.toFixed(2)}px`);
    setSize(maxSize);
    if (title.scrollWidth <= title.clientWidth + 1) return;
    let lo = minSize, hi = maxSize;
    for (let i = 0; i < 12; i++) {
        const mid = (lo + hi) / 2;
        setSize(mid);
        if (title.scrollWidth <= title.clientWidth + 1) lo = mid;
        else hi = mid;
    }
    setSize(Math.max(minSize, lo - 0.2));
    if (title.scrollWidth > title.clientWidth + 1) {
        title.classList.add('header-title-multiline');
    }
}

// Osserva la colonna del titolo: funziona anche nel selettore Tablet/Mobile
// dell'editor e negli iframe LMS, senza cambiare le attivita'.
(function installHeaderTitleResize() {
    window.addEventListener('resize', scheduleHeaderTitleFit, {passive:true});
    window.addEventListener('orientationchange', scheduleHeaderTitleFit, {passive:true});
    if (document.fonts && document.fonts.ready) {
        document.fonts.ready.then(scheduleHeaderTitleFit).catch(() => {});
    }
    window.addEventListener('load', () => {
        const title = document.getElementById('res-titre');
        if (title && typeof ResizeObserver !== 'undefined') {
            new ResizeObserver(scheduleHeaderTitleFit).observe(title.parentElement);
        }
        scheduleHeaderTitleFit();
    });
})();

function syncPlayerConfig() {
    if (!isPlayerMode()) return;
    items = [...getCurrentItems()];
    mappedZones = GAME_CONFIG.mappedZones || [];
    cwData = GAME_CONFIG.cwData || [];
    cwClues = GAME_CONFIG.cwClues || [];
    rebusData = GAME_CONFIG.rebusData || {};
    cwVerbLabel = GAME_CONFIG.cwVerbLabel || '';
    cwShowClues = GAME_CONFIG.cwShowClues !== false;
    cwDisplayOptions = GAME_CONFIG.cwDisplayOptions || {};
    autocollantesData = GAME_CONFIG.autocollantesData || { facile: {}, difficile: {} };
    phraseRebusData = GAME_CONFIG.phraseRebusData || { facile: { mode: 'word', items: [] }, difficile: { mode: 'word', items: [] } };
    hourraData = GAME_CONFIG.hourraData || makeDefaultHourraData();
    associationMigrate(GAME_CONFIG);
    mysteryMigrate(GAME_CONFIG);
    memoryMigrate(GAME_CONFIG);
    timelineMigrate(GAME_CONFIG);
    hourraIsolateAssets(hourraData, GAME_CONFIG.images ||= {}, GAME_CONFIG.audio ||= {}, GAME_CONFIG.activityAudioSettings ||= {});

    const badge = document.getElementById('res-badge');
    if (badge) badge.style.setProperty('--theme-color', GAME_CONFIG.uniteColor || '#E84C7B');
    setLessonRibbonColor(GAME_CONFIG.leconColor || '#EFA92C');
    applyDominoTheme();
    const unite = String(GAME_CONFIG.unite ?? '1');
    const titre = GAME_CONFIG.titre || 'Jeu';
    document.getElementById('res-unite') && (document.getElementById('res-unite').innerText = unite);
    document.getElementById('start-unite') && (document.getElementById('start-unite').innerText = unite);
    document.getElementById('res-titre') && (document.getElementById('res-titre').innerText = titre);
    scheduleHeaderTitleFit();
    document.getElementById('start-titre') && (document.getElementById('start-titre').innerText = titre);
    const leconWrapper = document.getElementById('res-lecon-wrapper');
    if (leconWrapper) leconWrapper.classList.toggle('hidden', GAME_CONFIG.showLecon === false);
    document.getElementById('res-lecon') && (document.getElementById('res-lecon').innerText = GAME_CONFIG.lecon || '1');
}
function toggleMute() {
    isMuted = !isMuted;
    document.getElementById('mute-icon').innerText = isMuted ? '🔇' : '🔊';
    document.getElementById('mute-btn').classList.toggle('opacity-50', isMuted);
}

// Suoni bambini morbidi
function playSound(type) {
    if (isMuted) return;
    const audioSrc = (typeof GAME_CONFIG !== 'undefined') ? GAME_CONFIG.audio[type] : dbAud[type];
    if (audioSrc) { const a = new Audio(audioSrc); a.play().catch(e => console.warn(e)); return; }

    if (!window.audioCtx) {
        const AudioContext = window.AudioContext || window.webkitAudioContext;
        if (!AudioContext) return;
        window.audioCtx = new AudioContext();
    }
    if (window.audioCtx.state === 'suspended') window.audioCtx.resume();
    const ctx = window.audioCtx;
    const now = ctx.currentTime;

    const tone = (freq, start, dur, vol = 0.08, wave = 'sine', endFreq = null) => {
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = wave;
        osc.frequency.setValueAtTime(freq, start);
        if (endFreq) osc.frequency.exponentialRampToValueAtTime(endFreq, start + dur);
        gain.gain.setValueAtTime(0.0001, start);
        gain.gain.exponentialRampToValueAtTime(vol, start + Math.min(0.025, dur / 3));
        gain.gain.exponentialRampToValueAtTime(0.0001, start + dur);
        osc.connect(gain); gain.connect(ctx.destination);
        osc.start(start); osc.stop(start + dur + 0.02);
    };

    // Fallback sonori piu' morbidi e giocosi per la scuola primaria.
    // Un file personalizzato, se caricato nel configuratore, continua ad avere priorita'.
    if (type === 'drag') {
        tone(520, now, 0.075, 0.045, 'sine', 700); // piccolo pop di presa
    } else if (type === 'drop') {
        tone(330, now, 0.07, 0.04, 'sine', 270); // toc morbido
        tone(520, now + 0.045, 0.075, 0.025, 'sine');
    } else if (type === 'global_ok') {
        tone(523.25, now, 0.16, 0.075, 'sine');
        tone(659.25, now + 0.105, 0.18, 0.075, 'sine');
        tone(783.99, now + 0.215, 0.24, 0.065, 'sine');
    } else if (type === 'global_ko') {
        tone(330, now, 0.17, 0.055, 'triangle', 285);
        tone(285, now + 0.12, 0.20, 0.045, 'sine', 310); // errore non punitivo
    } else if (type === 'report_high') {
        tone(523.25, now, 0.16, 0.07, 'sine');
        tone(659.25, now + 0.10, 0.16, 0.07, 'sine');
        tone(783.99, now + 0.20, 0.18, 0.07, 'sine');
        tone(1046.50, now + 0.32, 0.36, 0.06, 'sine');
    } else if (type === 'report_medium') {
        tone(440, now, 0.17, 0.055, 'sine');
        tone(554.37, now + 0.13, 0.20, 0.055, 'sine');
        tone(659.25, now + 0.27, 0.27, 0.05, 'sine');
    } else if (type === 'report_low') {
        tone(392, now, 0.18, 0.045, 'sine');
        tone(440, now + 0.15, 0.20, 0.045, 'sine');
        tone(493.88, now + 0.31, 0.28, 0.04, 'sine'); // finale incoraggiante, sempre ascendente
    }
}

window.onload = () => {
    if (isPlayerMode()) {
        syncPlayerConfig();
        applyEnabledLevelsUI();
        startGame();
        return;
    }
    document.querySelectorAll('.type-sel').forEach(s => { s.innerHTML = types.map(t=>`<option value="${t.id}">${t.n}</option>`).join(''); });
    const btnF = document.getElementById('type-f'); if(btnF) btnF.value = 'sentence_ordering';
    const btnD = document.getElementById('type-d'); if(btnD) btnD.value = 'dressing';
    toggleToolBtns('f'); toggleToolBtns('d');
    applyEnabledLevelsUI();
    buildCWGrid(); initGame(); startGame();
};

function toggleToolBtns(l) {
    const btn = document.getElementById('type-' + l);
    if(!btn || !btn.value) return;
    const type = btn.value;
    const mBtn = document.getElementById('btn-map-' + l); if(mBtn) mBtn.classList.toggle('hidden', type !== 'dressing');
    const cBtn = document.getElementById('btn-cw-' + l); if(cBtn) cBtn.classList.toggle('hidden', type !== 'crossword');
    const rBtn = document.getElementById('btn-rebus-' + l); if(rBtn) rBtn.classList.toggle('hidden', type !== 'rebus'); 
    const aBtn = document.getElementById('btn-auto-' + l); if(aBtn) aBtn.classList.toggle('hidden', type !== 'autocollantes');
    const pBtn = document.getElementById('btn-phrase-' + l); if(pBtn) pBtn.classList.toggle('hidden', type !== 'phrase_rebus');
    const hBtn = document.getElementById('btn-hourra-' + l); if(hBtn) { hBtn.classList.toggle('hidden', !hourraIsType(type)); hBtn.textContent=type==='loto_directions'?'🧩 Costruttore Loto':type==='association'?'🧩 Costruttore Association':'🧩 Costruttore Hourra'; }
    const dressBox = document.getElementById('dressing-reading-' + l); if(dressBox) dressBox.classList.toggle('hidden', type !== 'dressing');
    const instruction=document.getElementById('con-'+l);
    if(instruction) {
        if(!instruction.dataset.originalPlaceholder) instruction.dataset.originalPlaceholder=instruction.placeholder;
        if(!instruction.value.trim()) instruction.placeholder=hourraIsType(type) ? hourraDefaultConsigne(type,l==='f'?'facile':'difficile') : instruction.dataset.originalPlaceholder;
    }
    const extra = document.getElementById('level-extra-' + l); if(extra) extra.classList.toggle('hidden', hourraIsType(type));
}

/* --- BUILDERS --- */
function openRebusBuilder() {
    if(items.length === 0) { alert("Inserisci prima le parole base nel campo Dati!"); return; }
    let html = '';
    items.forEach(word => {
        const prevSentence = rebusData[word] || `Oggi mangio la {${word}}`;
        html += `<div class="bg-white p-4 rounded shadow-sm border border-gray-200"><label class="font-bold text-green-800 uppercase block mb-1">Parola: ${word}</label><input type="text" class="rebus-input w-full border border-gray-300 p-2 rounded" data-word="${word.replace(/"/g, '&quot;')}" value="${prevSentence.replace(/"/g, '&quot;')}"></div>`;
    });
    document.getElementById('rebus-sentences-container').innerHTML = html; document.getElementById('rebus-modal').classList.remove('hidden');
}
function closeRebusBuilder() { document.querySelectorAll('.rebus-input').forEach(inp => { rebusData[inp.dataset.word] = inp.value; }); document.getElementById('rebus-modal').classList.add('hidden'); startGame(); }

function escapeMapperText(value) {
    return String(value ?? '').replace(/&/g,'&amp;').replace(/</g,'&lt;')
        .replace(/>/g,'&gt;').replace(/"/g,'&quot;').replace(/'/g,'&#39;');
}
function mapperZoneMarkup(z) {
    if (z.kind === 'static') {
        const size = Math.max(12,Math.min(48,Number(z.fontSize)||22));
        return `<div class="mapper-fixed-editor">
            <input class="mapper-static-text w-full rounded border border-blue-200 bg-white/95 px-1 text-center font-bold text-blue-900" type="text" aria-label="Testo etichetta fissa" placeholder="Scrivi etichetta fissa" value="${escapeMapperText(z.label||'')}" onmousedown="event.stopPropagation()" oninput="saveZones()">
            <label class="mapper-size-control">Font <input type="number" min="12" max="48" value="${size}" aria-label="Dimensione font etichetta" onmousedown="event.stopPropagation()" oninput="saveZones()"></label>
        </div><div class="resize-handle"></div>`;
    }
    return `<input class="w-full text-[10px] font-bold border-none bg-white/90 px-1 rounded placeholder-gray-500 shadow-sm" placeholder="Testo (es. TU ... oppure J'...)" value="${escapeMapperText(z.label||'')}" onmousedown="event.stopPropagation()" oninput="saveZones()">
        <input class="w-full text-[10px] font-bold border-none bg-orange-100 px-1 rounded text-orange-800 shadow-sm" placeholder="Parola attesa" value="${escapeMapperText(z.word||'')}" onmousedown="event.stopPropagation()" oninput="saveZones()">
        <div class="resize-handle"></div>`;
}
function appendMapperZone(z, persist = true) {
    const el=document.createElement('div');
    el.className='mapper-zone flex flex-col p-1 gap-1 justify-center rounded-md'+(z.kind==='static'?' mapper-zone-static':'');
    el.dataset.kind=z.kind==='static'?'static':'answer';
    el.style.left=z.left||'35%'; el.style.top=z.top||'40%';
    el.style.width=z.width||(z.kind==='static'?'28%':'25%');
    el.style.height=z.height||(z.kind==='static'?'13%':'12%');
    el.innerHTML=mapperZoneMarkup(z);
    document.getElementById('mapper-container').appendChild(el);
    makeDraggable(el);
    if(persist)saveZones();
    return el;
}
function openMapper() {
    const container=document.getElementById('mapper-container');
    container.querySelectorAll('.mapper-zone').forEach(z=>z.remove());
    (mappedZones||[]).forEach(z=>appendMapperZone(z,false));
    const src=dbImg.mapper_bg;
    const preview=document.getElementById('mapper-preview');
    const hint=document.getElementById('mapper-hint');
    if(src){preview.src=src;preview.classList.remove('hidden');hint.classList.add('hidden');}
    document.getElementById('mapper-modal').classList.remove('hidden');
}
function closeMapper() {
    saveZones();
    document.querySelectorAll('.selected-zone').forEach(el=>el.classList.remove('ring-4','ring-blue-500','selected-zone'));
    document.getElementById('mapper-modal').classList.add('hidden');
    startGame();
}
function clearSelection(e) {
    if (e.target.id === 'mapper-container' || e.target.id === 'mapper-preview' || e.target.id === 'mapper-hint') {
        document.querySelectorAll('.selected-zone').forEach(el=>el.classList.remove('ring-4','ring-blue-500','selected-zone'));
    }
}
function alignZones(prop) {
    const selected=Array.from(document.querySelectorAll('#mapper-container .mapper-zone.selected-zone'));
    if(selected.length<2){alert('Seleziona almeno due elementi prima di allinearli.');return;}
    const ref=selected[0];
    selected.slice(1).forEach(el=>el.style[prop]=ref.style[prop]);
    saveZones();
}
function deleteSelectedZones() {
    const selected=Array.from(document.querySelectorAll('#mapper-container .mapper-zone.selected-zone'));
    if(!selected.length){alert('Seleziona una o più tessere da eliminare.');return;}
    selected.forEach(z=>z.remove());saveZones();
}
function deleteMapperZone(zone,event) {
    if(event){event.preventDefault();event.stopPropagation();}
    zone.remove();saveZones();
}
function attachMapperDeleteButton(zone) {
    if(zone.querySelector('.mapper-delete'))return;
    const button=document.createElement('button');button.type='button';button.className='mapper-delete';
    button.title='Elimina questo elemento';button.setAttribute('aria-label','Elimina questo elemento');
    button.textContent='×';button.onclick=event=>deleteMapperZone(zone,event);
    button.onmousedown=event=>event.stopPropagation();zone.appendChild(button);
}
function addZone() {
    const answerCount=(mappedZones||[]).filter(z=>z.kind!=='static').length;
    const word=items[answerCount]||'verbo';
    appendMapperZone({kind:'answer',label:'',word,left:'35%',top:'40%',width:'25%',height:'12%'});
}
function addFixedMapperLabel() {
    appendMapperZone({kind:'static',label:'Nuova etichetta',fontSize:22,left:'35%',top:'40%',width:'28%',height:'13%'});
}
function makeDraggable(el) {
    const container=document.getElementById('mapper-container');
    attachMapperDeleteButton(el);
    el.onmousedown=e=>{
        if(e.target.closest('input,button,.resize-handle'))return;
        let sx=e.clientX,sy=e.clientY,moved=false;
        document.onmousemove=ev=>{
            moved=true;const dx=ev.clientX-sx,dy=ev.clientY-sy;sx=ev.clientX;sy=ev.clientY;
            const selected=el.classList.contains('selected-zone')?
                Array.from(document.querySelectorAll('#mapper-container .mapper-zone.selected-zone')):[el];
            selected.forEach(sel=>{
                sel.style.left=Math.max(0,Math.min(100-sel.offsetWidth/container.clientWidth*100,(sel.offsetLeft+dx)/container.clientWidth*100))+'%';
                sel.style.top=Math.max(0,Math.min(100-sel.offsetHeight/container.clientHeight*100,(sel.offsetTop+dy)/container.clientHeight*100))+'%';
            });
        };
        document.onmouseup=()=>{
            document.onmousemove=null;document.onmouseup=null;
            if(!moved)el.classList.toggle('selected-zone');
            el.classList.toggle('ring-4',el.classList.contains('selected-zone'));
            el.classList.toggle('ring-blue-500',el.classList.contains('selected-zone'));
            saveZones();
        };
    };
    el.querySelector('.resize-handle').onmousedown=e=>{
        e.stopPropagation();
        document.onmousemove=ev=>{
            el.style.width=Math.max(8,Math.min(100,(ev.clientX-el.getBoundingClientRect().left)/container.clientWidth*100))+'%';
            el.style.height=Math.max(7,Math.min(100,(ev.clientY-el.getBoundingClientRect().top)/container.clientHeight*100))+'%';
        };
        document.onmouseup=()=>{document.onmousemove=null;document.onmouseup=null;saveZones();};
    };
}
function saveZones() {
    mappedZones=Array.from(document.querySelectorAll('#mapper-container .mapper-zone')).map(z=>{
        const inputs=z.getElementsByTagName('input');
        const isStatic=z.dataset.kind==='static';
        return {kind:isStatic?'static':'answer',label:inputs[0]?.value||'',
            word:isStatic?'':(inputs[1]?.value||''),
            ...(isStatic?{fontSize:Math.max(12,Math.min(48,Number(inputs[1]?.value)||22))}:{}),
            left:z.style.left,top:z.style.top,width:z.style.width,height:z.style.height};
    });
}

/* --- PHRASE-REBUS BUILDER --- */
function phraseLevelData(level = phraseBuilderLevel) {
    if (!phraseRebusData[level]) phraseRebusData[level] = { mode: 'word', layout: 'single', items: [], pool: [] };
    if (!Array.isArray(phraseRebusData[level].items)) phraseRebusData[level].items = [];
    if (!Array.isArray(phraseRebusData[level].pool)) phraseRebusData[level].pool = [];
    if (!phraseRebusData[level].layout) phraseRebusData[level].layout = 'single';
    return phraseRebusData[level];
}
function phraseSafe(v) { return String(v ?? '').replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;'); }
function phraseNewId() { return `pr_${Date.now()}_${Math.random().toString(36).slice(2,7)}`; }
function phraseImageKey(itemId, slot) { return `phrase_${phraseBuilderLevel}_${itemId}_${slot}`; }
function phraseAudioKey(itemId) { return `phrase_${phraseBuilderLevel}_${itemId}_audio`; }
function phraseMultiAudioKey(level = phraseBuilderLevel) { return `phrase_${level}_multi_audio`; }
function openPhraseRebusBuilder(level) {
    phraseBuilderLevel = level || 'facile';
    const data = phraseLevelData();
    document.getElementById('phrase-builder-level-label').textContent = phraseBuilderLevel === 'facile' ? 'FACILE' : 'DIFFICILE';
    document.getElementById('phrase-mode').value = data.mode || 'word';
    data.layout = data.mode === 'image' ? 'multi' : 'single';
    if (data.mode === 'image' && !data.items.length) {
        const id = phraseNewId();
        data.items.push({ id, sentence:'', answers:[], audioKey:phraseAudioKey(id) });
    }
    document.getElementById('phrase-modal').classList.remove('hidden');
    renderPhraseRebusBuilder();
}
function closePhraseRebusBuilder() {
    phraseStopMultiPlayback();
    document.getElementById('phrase-modal').classList.add('hidden');
    refreshActivityAudioPanels();
    if (curLvl === phraseBuilderLevel && getCurrentType() === 'phrase_rebus') startGame();
}
function setPhraseMode(v) {
    const data = phraseLevelData();
    data.mode = v === 'image' ? 'image' : 'word';
    // Le due modalità hanno una struttura precisa: parole = step singoli; immagini = testo unico multi-drop.
    data.layout = data.mode === 'image' ? 'multi' : 'single';
    if (data.mode === 'image' && !data.items.length) {
        const id = phraseNewId();
        data.items.push({ id, sentence:'', answers:[], audioKey:phraseAudioKey(id) });
    }
    renderPhraseRebusBuilder();
    if (curLvl === phraseBuilderLevel && getCurrentType() === 'phrase_rebus') startGame();
}

function setPhraseLayout(v) {
    const data=phraseLevelData(); data.layout = v === 'multi' ? 'multi' : 'single';
    renderPhraseRebusBuilder();
    if (curLvl === phraseBuilderLevel && getCurrentType() === 'phrase_rebus') startGame();
}
function phraseEnsureMulti(item){
    const count=(String(item.sentence||'').match(/\.\.\./g)||[]).length;
    if(!Array.isArray(item.answers)) item.answers=[];
    while(item.answers.length<count) item.answers.push('');
    if(item.answers.length>count) item.answers=item.answers.slice(0,count);
    return count;
}
function updatePhraseMultiAnswer(id,i,value){ const it=phraseLevelData().items.find(x=>x.id===id); if(!it)return; phraseEnsureMulti(it); it.answers[i]=value; refreshPhraseRowAudioTexts(); if(curLvl===phraseBuilderLevel&&getCurrentType()==='phrase_rebus') startGame(); }
function addPhrasePoolChoice(){ const d=phraseLevelData(); d.pool=d.pool||[]; const id=phraseNewId(); d.pool.push({id,label:'',imageKey:phraseImageKey(id,'pool')}); renderPhraseRebusBuilder(); }
function removePhrasePoolChoice(id){ const d=phraseLevelData(); d.pool=(d.pool||[]).filter(x=>x.id!==id); renderPhraseRebusBuilder(); }
function updatePhrasePoolChoice(id,value){ const c=(phraseLevelData().pool||[]).find(x=>x.id===id); if(c)c.label=value; if(curLvl===phraseBuilderLevel&&getCurrentType()==='phrase_rebus') startGame(); }

function addPhraseRebusItem() {
    const data = phraseLevelData();
    const id = phraseNewId();
    data.items.push({ id, sentence:'Elle est ...', answer:'', distractors:['',''], mainImageKey:phraseImageKey(id,'main'), choices:[
        {id:'c1',label:'',imageKey:phraseImageKey(id,'choice_1'),correct:true},
        {id:'c2',label:'',imageKey:phraseImageKey(id,'choice_2'),correct:false},
        {id:'c3',label:'',imageKey:phraseImageKey(id,'choice_3'),correct:false}
    ], audioKey:phraseAudioKey(id) });
    renderPhraseRebusBuilder();
}
function removePhraseRebusItem(id) {
    const data = phraseLevelData();
    data.items = data.items.filter(it => it.id !== id);
    renderPhraseRebusBuilder();
}
function updatePhraseItem(id, field, value) {
    const item = phraseLevelData().items.find(it => it.id === id); if(!item) return;
    if (field.startsWith('distractor')) {
        const i = Number(field.split(':')[1]); item.distractors[i] = value;
    } else if (field.startsWith('choiceLabel')) {
        const i = Number(field.split(':')[1]); if(item.choices[i]) item.choices[i].label = value;
    } else item[field] = value;
    if (field === 'answer' && item.choices?.[0] && !item.choices[0].label) item.choices[0].label = value;
    if (curLvl === phraseBuilderLevel && getCurrentType() === 'phrase_rebus') startGame();
}
function phraseAssetPreview(key, kind='image') {
    const src = kind === 'audio' ? dbAud[key] : dbImg[key];
    if (!src) return '<span class="text-gray-400 text-[10px]">Non caricato</span>';
    if (kind === 'audio') return '<span class="text-emerald-700 font-bold text-[10px]">✓ Audio caricato</span>';
    return `<img src="${src}" class="w-16 h-12 object-contain rounded border bg-white">`;
}
function phraseMultiRows(data, level = curLvl) {
    return (data.items || []).flatMap((it, blockIndex) => {
        phraseEnsureMulti(it);
        const lines = String(it.sentence || '').replace(/\r\n?/g, '\n').split('\n');
        const numbered = lines.some(line => /^\s*\d+\s*[.)]/.test(line));
        const groups = [];
        lines.forEach(line => {
            const match = line.match(/^\s*(\d+)\s*[.)]/);
            if (!line.trim()) { if (numbered && groups.length) groups[groups.length-1].lines.push(line); return; }
            if (!numbered || match || !groups.length) groups.push({number:match?.[1] || '',lines:[line]});
            else groups[groups.length-1].lines.push(line);
        });
        let answerIndex = 0;
        const used = new Set();
        return groups.map((g, i) => {
            const sentence = g.lines.join('\n').trim();
            let rowId = g.number ? `n${g.number}` : `r${i+1}`;
            if (used.has(rowId)) rowId += `_r${i+1}`;
            used.add(rowId);
            const key = `phrase_${level}_${it.id || 'block'+blockIndex}_row_${rowId}_audio`;
            const answers = [];
            const complete = sentence.replace(/\.\.\./g, () => {
                const value = String(it.answers?.[answerIndex++] || '').trim();
                answers.push(value);
                return value || '...';
            });
            const text = complete.replace(/^\s*\d+\s*[.)]\s*/, '').replace(/\s*(['’])\s*/g, '$1').trim();
            return {key, sentence, answers, text, label:g.number || String(i+1), blockIndex};
        });
    });
}
function phraseBuildCompleteText(data = phraseLevelData()) {
    return (data.items || []).map(it => {
        phraseEnsureMulti(it);
        let i = 0;
        return String(it.sentence || '').replace(/\.\.\./g, () => String(it.answers?.[i++] || '').trim() || '...');
    }).join('\n').trim();
}
function phraseRowText(data, row) {
    return String(data.rowAudioText?.[row.key] || '').trim() || row.text;
}
function phraseShowFullAudio(data, level) {
    const d=activityAudioFull(level);
    return !!d && activityAudioResolved(d,level).mode!=='none';
}
function setPhraseFullAudioVisible(checked) {
    const data=phraseLevelData();
    data.showFullAudio=checked;
    const key=data.multiAudioKey||phraseMultiAudioKey(phraseBuilderLevel);
    const cfg=activityAudioSettings[key]||={};
    if(!checked&&cfg.mode&&cfg.mode!=='none')cfg.lastMode=cfg.mode;
    cfg.mode=checked?(cfg.lastMode|| (cfg.mode&&cfg.mode!=='none'?cfg.mode:'tts')):'none';
    refreshActivityAudioPanels();
    if (curLvl === phraseBuilderLevel && getCurrentType() === 'phrase_rebus') startGame();
}
function setPhraseRowAudioText(key, value) {
    const data = phraseLevelData();
    data.rowAudioText = data.rowAudioText || {};
    data.rowAudioText[key] = value;
}
// A saved choice takes precedence over the presence of a recording. Older
// projects keep their previous behavior: uploaded audio first, otherwise TTS.
function phraseRowAudioMode(data, key) {
    const saved = data.rowAudioMode?.[key];
    return ['file','tts','none'].includes(saved) ? saved : (phraseAsset(key, true) ? 'file' : 'tts');
}
function refreshPhraseAudioBuilder(key) {
    const wrap = document.getElementById('phrase-items-container');
    const scroll = wrap?.scrollTop || 0;
    renderPhraseRebusBuilder();
    if (wrap) wrap.scrollTop = scroll;
    if (key) Array.from(wrap?.querySelectorAll('[data-phrase-source]') || [])
        .find(el => el.dataset.phraseSource === key)?.focus({preventScroll:true});
}
function setPhraseRowAudioMode(key, mode) {
    const data = phraseLevelData();
    if (!['tts','file','none'].includes(mode) || !phraseMultiRows(data, phraseBuilderLevel).some(row => row.key === key)) return;
    phraseStopMultiPlayback();
    (data.rowAudioMode ||= {})[key] = mode;
    refreshPhraseAudioBuilder(key);
    refreshActivityAudioPanels();
}
function removePhraseRowAudio(key) {
    phraseStopMultiPlayback();
    delete dbAud[key];
    const data = phraseLevelData();
    (data.rowAudioMode ||= {})[key] = 'tts';
    refreshPhraseAudioBuilder(key);
    refreshActivityAudioPanels();
}

function phraseGetPlaybackData() {
    if (isPlayerMode()) return getPhraseLevelData(curLvl);
    const modal = document.getElementById('phrase-modal');
    if (modal && !modal.classList.contains('hidden')) return phraseLevelData(phraseBuilderLevel);
    return phraseLevelData(curLvl);
}

function updatePhraseMultiAudioUI() {
    document.querySelectorAll('#phrase-multi-audio-main, [data-phrase-row-audio]').forEach(btn => {
        const key = btn.dataset.phraseRowAudio || 'full';
        const active = phraseMultiPlayback.key === key && !!phraseMultiPlayback.mode;
        const playing = active && !phraseMultiPlayback.paused;
        const icon = btn.querySelector('.phrase-audio-icon');
        if (icon) icon.textContent = playing ? '❚❚' : '▶';
        btn.setAttribute('aria-pressed', String(playing));
        const label = btn.dataset.audioLabel || 'le texte complet';
        btn.setAttribute('aria-label', `${playing ? 'Mettre en pause' : active ? 'Reprendre' : 'Écouter'} ${label}`);
        btn.title = btn.getAttribute('aria-label');
    });
}
function phraseStopMultiPlayback(reset = true) {
    const old = phraseMultiPlayback;
    phraseMultiPlayback = { mode:'', audio:null, utterance:null, paused:false, text:'', key:'' };
    try {
        if (old.audio) { old.audio.pause(); if (reset) old.audio.currentTime = 0; }
        if (window.speechSynthesis) window.speechSynthesis.cancel();
    } catch (_) {}
    updatePhraseMultiAudioUI();
}
function phraseMultiAudioSource(data) {
    const modal = document.getElementById('phrase-modal');
    const level = !isPlayerMode() && modal && !modal.classList.contains('hidden') ? phraseBuilderLevel : curLvl;
    const key = data.multiAudioKey || phraseMultiAudioKey(level);
    return phraseAsset(key, true);
}
function playPhraseAudioSelection(key, src, text) {
    if (phraseMultiPlayback.key === key && phraseMultiPlayback.mode) { pausePhraseMultiAudio(); return; }
    phraseStopMultiPlayback();
    if (!src && (!text || text.includes('...'))) { alert('Compila i valori corretti dei drop o carica un audio.'); return; }
    // Cancel a previous spoken consigne before starting a new sentence.
    if (window.speechSynthesis) window.speechSynthesis.cancel();
    const playback = {key, mode:src?'file':'tts', audio:null, utterance:null, paused:false, text};
    const finish = () => {
        if (phraseMultiPlayback !== playback) return;
        phraseMultiPlayback = {mode:'',audio:null,utterance:null,paused:false,text:'',key:''};
        updatePhraseMultiAudioUI();
    };
    if (src) {
        const a = new Audio(src);
        playback.audio = a;
        a.onended = a.onerror = finish;
        phraseMultiPlayback = playback;
        a.play().catch(finish);
    } else {
        if (!window.speechSynthesis || typeof SpeechSynthesisUtterance === 'undefined') { alert('Sintesi vocale non disponibile. Carica un audio.'); return; }
        const u = new SpeechSynthesisUtterance(text.replace(/\n+/g, ' '));
        u.lang = 'fr-FR'; u.rate = 0.6;
        const voices = window.speechSynthesis.getVoices().filter(v => /^fr[-_]/i.test(v.lang));
        u.voice = voices.find(v => /thomas|henri|nicolas|paul|male/i.test(v.name) && !/female/i.test(v.name)) || voices[0] || null;
        u.onend = u.onerror = finish;
        playback.utterance = u;
        phraseMultiPlayback = playback;
        window.speechSynthesis.speak(u);
    }
    updatePhraseMultiAudioUI();
}
function playPhraseMultiAudio() {
    const data = phraseGetPlaybackData();
    const level=!isPlayerMode()&&!document.getElementById('phrase-modal')?.classList.contains('hidden')?phraseBuilderLevel:curLvl;
    const d=activityAudioFull(level); if(!d)return;
    const a=activityAudioResolved(d,level);
    if(a.mode==='none')return;
    if(a.mode==='file'&&!a.src){alert('Carica il file audio.');return;}
    playPhraseAudioSelection('full',a.mode==='file'?a.src:null,a.text);
}
function playPhraseRowAudio(key, builder = false) {
    const level = builder ? phraseBuilderLevel : curLvl;
    const data = builder ? phraseLevelData(level) : getPhraseLevelData(level);
    const row = phraseMultiRows(data, level).find(r => r.key === key);
    if (!row) return;
    const mode = phraseRowAudioMode(data, key);
    if(mode==='none')return;
    const src = mode === 'file' ? phraseAsset(key, true) : null;
    if (mode === 'file' && !src) {
        phraseStopMultiPlayback();
        alert(builder ? 'Carica un file audio per questo item oppure scegli il sintetizzatore.' : 'Audio indisponible pour cet item.');
        return;
    }
    playPhraseAudioSelection(key, src, phraseRowText(data, row));
}
function pausePhraseMultiAudio() {
    const p = phraseMultiPlayback;
    if (!p.mode) return;
    p.paused = !p.paused;
    if (p.mode === 'file' && p.audio) {
        if (p.paused) p.audio.pause();
        else p.audio.play().catch(()=>{ if (phraseMultiPlayback === p) phraseStopMultiPlayback(); });
    } else if (p.mode === 'tts' && window.speechSynthesis) {
        if (p.paused) window.speechSynthesis.pause(); else window.speechSynthesis.resume();
    }
    updatePhraseMultiAudioUI();
}
function togglePhraseMultiAudio() { playPhraseMultiAudio(); }
function restartPhraseMultiAudio() { phraseStopMultiPlayback(); playPhraseMultiAudio(); }
function previewPhraseMultiAudio() { playPhraseMultiAudio(); }
function refreshPhraseRowAudioTexts() {
    const rows = phraseMultiRows(phraseLevelData(), phraseBuilderLevel);
    document.querySelectorAll('[data-phrase-row-preview]').forEach(el => {
        const row = rows.find(r => r.key === el.dataset.phraseRowPreview);
        if (row) el.textContent = row.text;
    });
}
function renderPhraseRowAudioFields(data) {
    const rows = phraseMultiRows(data, phraseBuilderLevel);
    const fields = rows.map(row => {
        const key = phraseSafe(row.key);
        const mode = phraseRowAudioMode(data, row.key);
        const hasFile = !!dbAud[row.key];
        const missing = mode === 'file' && !hasFile;
        const sourceLabel = mode === 'none' ? 'Lettura disattivata' : mode === 'tts'
            ? (hasFile ? 'Sintetizzatore attivo · registrazione conservata ma non utilizzata' : 'Sintetizzatore attivo (fr-FR)')
            : (hasFile ? 'File audio attivo' : 'File audio da caricare');
        return `<div class="border rounded-lg p-3 mb-2 bg-slate-50">
            <b class="text-xs">Blocco ${row.blockIndex+1} · Item ${phraseSafe(row.label)}</b>
            <p class="text-xs text-gray-500 whitespace-pre-line mb-2" data-phrase-row-preview="${key}">${phraseSafe(row.text)}</p>
            <label class="block text-xs font-bold mb-2">Sorgente audio della frase
                <select class="w-full border rounded p-2 text-xs bg-white mt-1" data-phrase-source="${key}" onchange="setPhraseRowAudioMode(this.dataset.phraseSource,this.value)">
                    <option value="none" ${mode==='none'?'selected':''}>Nessuna lettura</option>
                    <option value="tts" ${mode==='tts'?'selected':''}>Sintetizzatore vocale (francese)</option>
                    <option value="file" ${mode==='file'?'selected':''}>File audio allegato</option>
                </select>
            </label>
            <div class="text-xs font-bold ${missing?'text-red-600':'text-emerald-700'} mb-2">${sourceLabel}</div>
            ${mode==='tts'?`<label class="text-xs block mt-1">Testo da leggere (opzionale)<textarea class="w-full border rounded p-2 text-xs" data-row-key="${key}" oninput="setPhraseRowAudioText(this.dataset.rowKey,this.value)" placeholder="Automatico dal testo e dalle risposte">${phraseSafe(data.rowAudioText?.[row.key]||'')}</textarea></label>`:''}
            <div class="flex flex-wrap items-center gap-2 mt-2">
                <button type="button" data-phrase-row-audio="${key}" onclick="playPhraseRowAudio(this.dataset.phraseRowAudio,true)" ${missing||mode==='none'?'disabled':''} class="bg-yellow-500 text-white rounded p-2 text-xs font-bold disabled:opacity-40"><span class="phrase-audio-icon">▶</span> Ascolta</button>
                <button type="button" data-row-key="${key}" onclick="pickAud(this.dataset.rowKey)" class="border border-blue-300 bg-white rounded p-2 text-xs font-bold">${hasFile?'Sostituisci audio':'Carica audio'}</button>
                ${hasFile?`<button type="button" data-row-key="${key}" onclick="removePhraseRowAudio(this.dataset.rowKey)" class="text-red-600 text-xs font-bold">Rimuovi audio</button>`:''}
            </div>
        </div>`;
    }).join('');
    return `<div id="phrase-row-audio-settings" class="bg-white border border-yellow-200 rounded-xl p-4"><h4 class="font-black text-yellow-900">Audio per frase / item</h4><p class="text-xs text-gray-500 mb-3">Scegli la sorgente per ogni item, anche alternando file audio e sintetizzatore nello stesso esercizio. Una riga = un item; se il testo è numerato (1., 2., …), le righe successive appartengono allo stesso numero fino al prossimo item. Dopo aver modificato l'ordine degli item, verifica gli audio associati.</p>${fields || '<p class="text-xs text-gray-500">Inserisci prima il testo.</p>'}</div>`;
}

function renderPhraseRebusBuilder() {
    const wrap = document.getElementById('phrase-items-container'); if(!wrap) return;
    const data = phraseLevelData();
    const addBtn = document.querySelector('#phrase-modal button[onclick="addPhraseRebusItem()"]');
    if (addBtn) addBtn.textContent = data.mode === 'image' ? '+ Aggiungi blocco testo' : '+ Aggiungi item';
    document.getElementById('phrase-mode-help').textContent = data.mode === 'word'
        ? 'Modalità 1: ogni frase è uno step. Lo studente trascina tessere di testo per completare la frase associata al visual.'
        : 'Modalità 2: un unico testo, audio per item e più zone di drop. Lo studente trascina nel testo le immagini caricate nel pool.';
    if (!data.items.length) {
        wrap.innerHTML = '<div class="p-8 text-center text-gray-400 font-bold">Nessun item. Premi “+ Aggiungi item”.</div>';
        return;
    }
    if(data.layout==='multi') {
        data.multiAudioKey = data.multiAudioKey || phraseMultiAudioKey();
        const cards=data.items.map((it,idx)=>{ const n=phraseEnsureMulti(it); return `<div class="bg-white border border-violet-200 rounded-xl p-4 shadow-sm"><div class="flex justify-between mb-3"><h4 class="font-black text-violet-900">Blocco di testo ${idx+1}</h4><button type="button" onclick="removePhraseRebusItem('${it.id}')" class="text-red-600 font-bold text-xs">Elimina</button></div><label class="text-[10px] font-bold text-gray-600 block">TESTO COMPLETO — Invio = nuova riga; usa ... in ogni punto in cui va inserita un'immagine<textarea oninput="updatePhraseItem('${it.id}','sentence',this.value)" onchange="renderPhraseRebusBuilder()" class="mt-1 w-full border rounded p-3 text-sm leading-relaxed min-h-[190px] font-mono" placeholder="Ma professeure de ... est ...\nMon professeur de ... est ...\nEt toi tu es comment Lupin ?\nOh moi, je suis ..., ..., ... et ...">${phraseSafe(it.sentence||'')}</textarea></label><p class="text-[10px] text-gray-500 mt-1">Puoi incollare tutto il testo in questo campo. Gli a-capo vengono mantenuti nell'esercizio.</p><div class="grid grid-cols-1 md:grid-cols-2 gap-2 mt-3">${Array.from({length:n},(_,i)=>`<label class="text-[10px] font-bold text-gray-600">VALORE CORRETTO DROP ${i+1}<input value="${phraseSafe(it.answers?.[i]||'')}" oninput="updatePhraseMultiAnswer('${it.id}',${i},this.value)" class="mt-1 w-full border rounded p-2 text-xs" placeholder="es. français"></label>`).join('')}</div>${n===0?'<div class="mt-3 text-xs text-amber-700 bg-amber-50 border border-amber-200 rounded p-2">Inserisci almeno un <b>...</b> nel testo per creare le zone di drop.</div>':''}</div>`; }).join('');
        const pool=(data.pool||[]).map((c,i)=>`<div class="border rounded-lg p-2 bg-slate-50"><div class="flex justify-between items-center mb-2"><b class="text-[10px] text-gray-600">VISUAL ${i+1}</b>${phraseAssetPreview(c.imageKey)}</div><input value="${phraseSafe(c.label||'')}" oninput="updatePhrasePoolChoice('${c.id}',this.value)" placeholder="Valore interno, es. français" class="w-full border rounded p-2 text-xs mb-2"><button type="button" onclick="pickImg('${c.imageKey}')" class="w-full bg-white border border-blue-200 rounded p-2 text-xs font-bold">📷 Carica / sostituisci immagine</button><button type="button" onclick="removePhrasePoolChoice('${c.id}')" class="mt-2 text-red-600 text-xs font-bold">Elimina visual</button></div>`).join('');
        wrap.innerHTML=`<div class="bg-amber-50 border border-amber-200 rounded-xl p-3 text-xs text-amber-900"><b>Modalità 2 — Trascina le immagini nel testo.</b> È un unico step: scrivi o incolla l'intero testo nel campo sotto. <b>Invio crea una nuova riga</b> e ogni <code>...</code> crea una zona di drop. Lo studente vede nel pool solo i visual caricati; il valore interno serve esclusivamente per associare ogni immagine al drop corretto.</div><div class="bg-white border border-yellow-200 rounded-xl p-4"><div class="flex items-center justify-between mb-2 gap-3"><div><h4 class="font-black text-yellow-900">Audio generale (opzionale)</h4><p class="text-[10px] text-gray-500 mt-1">Senza file audio usa automaticamente la stessa voce sintetica delle consegne (fr-FR). La sorgente si sceglie nel pannello Audio del livello.</p></div>${phraseAssetPreview(data.multiAudioKey,'audio')}</div><div class="grid grid-cols-2 md:grid-cols-4 gap-2"><button type="button" onclick="playPhraseMultiAudio()" class="bg-yellow-500 hover:bg-yellow-600 text-white rounded p-2 text-xs font-black">▶ Ascolta</button><button type="button" onclick="pausePhraseMultiAudio()" class="bg-white border border-yellow-300 rounded p-2 text-xs font-bold">⏸ Pausa / Riprendi</button><button type="button" onclick="restartPhraseMultiAudio()" class="bg-white border border-yellow-300 rounded p-2 text-xs font-bold">↺ Ricomincia</button><button type="button" onclick="pickAud('${data.multiAudioKey}')" class="bg-white border border-yellow-300 rounded p-2 text-xs font-bold">🎵 Carica audio</button></div><div class="mt-2 text-[10px] font-bold text-gray-500">${dbAud[data.multiAudioKey]?'✓ Audio manuale caricato. Sorgente configurabile nel pannello Audio.':'Voce automatica: SpeechSynthesis del browser, come per le consegne.'}</div><label class="flex items-center gap-2 mt-2 text-xs"><input type="checkbox" ${phraseShowFullAudio(data,phraseBuilderLevel)?'checked':''} onchange="setPhraseFullAudioVisible(this.checked)"> Mostra anche ÉCOUTE generale nel gioco</label></div><button type="button" onclick="document.getElementById('phrase-row-audio-settings')?.scrollIntoView({block:'start'})" class="bg-yellow-50 border border-yellow-400 rounded-lg p-2 text-xs font-bold text-yellow-900">↓ Configura audio per ogni frase</button>${cards}${renderPhraseRowAudioFields(data)}<div class="bg-white border border-blue-200 rounded-xl p-4"><div class="flex justify-between items-center mb-3"><h4 class="font-black text-blue-900">Pool comune di immagini</h4><button type="button" onclick="addPhrasePoolChoice()" class="bg-blue-600 text-white px-3 py-2 rounded-full text-xs font-bold">+ Aggiungi visual</button></div><p class="text-xs text-gray-500 mb-3">Per ogni immagine indica il valore interno corrispondente (es. <b>français</b> per la bandierina francese). Questo testo non sarà visibile allo studente.</p><div class="grid grid-cols-1 md:grid-cols-3 gap-3">${pool||'<p class="text-xs text-gray-400">Aggiungi le immagini da trascinare.</p>'}</div></div>`;
        return;
    }
    wrap.innerHTML = data.items.map((it,idx) => {
        const mainKey = it.mainImageKey || phraseImageKey(it.id,'main'); it.mainImageKey = mainKey;
        it.audioKey = it.audioKey || phraseAudioKey(it.id);
        if (!it.choices || it.choices.length < 3) it.choices = [
            {id:'c1',label:it.answer||'',imageKey:phraseImageKey(it.id,'choice_1'),correct:true},
            {id:'c2',label:'',imageKey:phraseImageKey(it.id,'choice_2'),correct:false},
            {id:'c3',label:'',imageKey:phraseImageKey(it.id,'choice_3'),correct:false}
        ];
        const wordFields = `<div class="grid grid-cols-1 md:grid-cols-3 gap-2 mt-3">
            <label class="text-[10px] font-bold text-gray-600">RISPOSTA CORRETTA<input value="${phraseSafe(it.answer)}" oninput="updatePhraseItem('${it.id}','answer',this.value)" class="mt-1 w-full border rounded p-2 text-xs"></label>
            <label class="text-[10px] font-bold text-gray-600">DISTRATTORE 1<input value="${phraseSafe(it.distractors?.[0]||'')}" oninput="updatePhraseItem('${it.id}','distractor:0',this.value)" class="mt-1 w-full border rounded p-2 text-xs"></label>
            <label class="text-[10px] font-bold text-gray-600">DISTRATTORE 2<input value="${phraseSafe(it.distractors?.[1]||'')}" oninput="updatePhraseItem('${it.id}','distractor:1',this.value)" class="mt-1 w-full border rounded p-2 text-xs"></label>
        </div>`;
        const imageFields = `<div class="grid grid-cols-1 md:grid-cols-3 gap-3 mt-3">${it.choices.slice(0,3).map((c,i)=>`
            <div class="border rounded-lg p-2 bg-slate-50">
                <div class="flex justify-between items-center mb-2"><b class="text-[10px] ${i===0?'text-emerald-700':'text-gray-600'}">${i===0?'CORRETTA':'DISTRATTORE '+i}</b>${phraseAssetPreview(c.imageKey)}</div>
                <input value="${phraseSafe(c.label||'')}" oninput="updatePhraseItem('${it.id}','choiceLabel:${i}',this.value)" placeholder="Testo della tessera (es. drôle)" class="w-full border rounded p-2 text-xs mb-2">
                <button type="button" onclick="pickImg('${c.imageKey}')" class="w-full bg-white border border-blue-200 rounded p-2 text-xs font-bold">📷 Visual opzionale: carica / sostituisci</button>
            </div>`).join('')}</div>`;
        return `<div class="bg-white border border-violet-200 rounded-xl p-4 shadow-sm">
            <div class="flex items-center justify-between gap-3 mb-3"><h4 class="font-black text-violet-900">Item ${idx+1}</h4><button type="button" onclick="removePhraseRebusItem('${it.id}')" class="text-red-600 font-bold text-xs">Elimina</button></div>
            <label class="text-[10px] font-bold text-gray-600 block">FRASE — usa ... per indicare la zona di drop
                <input value="${phraseSafe(it.sentence||'')}" oninput="updatePhraseItem('${it.id}','sentence',this.value)" class="mt-1 w-full border rounded p-2 text-xs" placeholder="Elle est ...">
            </label>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-3 mt-3">
                <div class="border rounded-lg p-2 bg-slate-50"><div class="flex items-center justify-between mb-2"><b class="text-[10px] text-gray-600">VISUAL PRINCIPALE</b>${phraseAssetPreview(mainKey)}</div><button type="button" onclick="pickImg('${mainKey}')" class="w-full bg-white border border-violet-200 rounded p-2 text-xs font-bold">📷 Carica / sostituisci</button></div>
                <div class="border rounded-lg p-2 bg-slate-50"><div class="flex items-center justify-between mb-2"><b class="text-[10px] text-gray-600">AUDIO ITEM</b>${phraseAssetPreview(it.audioKey,'audio')}</div><button type="button" onclick="pickAud('${it.audioKey}')" class="w-full bg-white border border-yellow-300 rounded p-2 text-xs font-bold">🎵 Carica / sostituisci</button></div>
            </div>
            ${data.mode === 'word' ? wordFields : imageFields}
        </div>`;
    }).join('');
}
function getPhraseLevelData(level = curLvl) {
    if (isPlayerMode()) return GAME_CONFIG.phraseRebusData?.[level] || {mode:'word',items:[]};
    return phraseRebusData[level] || {mode:'word',items:[]};
}
function getPhraseItem(index = curStep) { return getPhraseLevelData().items?.[index] || null; }
function phraseAsset(key, audio=false) { return isPlayerMode() ? (audio ? GAME_CONFIG.audio?.[key] : GAME_CONFIG.images?.[key]) : (audio ? dbAud[key] : dbImg[key]); }
function phraseCompletedSentence(item) {
    let sentence = String(item?.sentence || '...');
    const answer = String(item?.answer || item?.choices?.find(c=>c.correct)?.label || '').trim();
    sentence = sentence.includes('...') ? sentence.replace('...', answer) : `${sentence} ${answer}`;
    sentence = sentence.replace(/\s+([,.;:!?…])/g,'$1').replace(/\s{2,}/g,' ').trim();
    if (sentence && !/[.!?…:;]$/.test(sentence)) sentence += '.';
    return sentence;
}
function continuePhraseRebus() {
    const data = getPhraseLevelData();
    if (data.items.length && data.items.every((_,i)=>status[i] === 'completed')) { showEndScreen(); return; }
    let next=-1;
    for(let i=curStep+1;i<data.items.length;i++){ if(status[i] !== 'completed'){ next=i; break; } }
    if(next<0) for(let i=0;i<curStep;i++){ if(status[i] !== 'completed'){ next=i; break; } }
    if(next>=0) loadStep(next);
}
function playPhraseRebusAudio(itemId) {
    const data = getPhraseLevelData(); const item = data.items.find(it=>it.id===itemId); if(!item) return;
    const src = phraseAsset(item.audioKey, true);
    if(src){ new Audio(src).play().catch(()=>{}); return; }
    const utter = new SpeechSynthesisUtterance(phraseCompletedSentence(item)); utter.lang='fr-FR'; utter.rate=.72; window.speechSynthesis.speak(utter);
}
function solvePhraseRebus(item, choiceEl) {
    const target=document.getElementById('phrase-target'); if(!target) return;
    const value=choiceEl.dataset.value || '';
    const expected=String(item.answer || item.choices?.find(c=>c.correct)?.label || '').trim();
    if(value.toLowerCase() !== expected.toLowerCase()){
        choiceEl.classList.add('shake-error'); setTimeout(()=>choiceEl.classList.remove('shake-error'),450); validate(false); return false;
    }
    const mode=getPhraseLevelData().mode;
    target.innerHTML='';
    if(mode==='image'){
        const img=choiceEl.querySelector('img'); if(img) target.innerHTML=`<img src="${img.src}" alt="" class="phrase-rebus-target-img">`;
        else target.textContent=value;
    } else target.textContent=value;
    target.classList.add('phrase-rebus-target-solved');
    document.querySelectorAll('.phrase-rebus-choice').forEach(el=>{el.setAttribute('aria-disabled','true'); el.classList.add('phrase-rebus-choice-disabled');});
    status[curStep]='completed'; playSound('global_ok'); renderNav();
    const btn=document.getElementById('phrase-continue-btn'); if(btn) btn.classList.remove('hidden');
    if(isPlayerMode() && window.BSMART_SCORM) window.BSMART_SCORM.saveState({level:curLvl,step:curStep,status,errorTracker});
    return true;
}
function setupPhraseRebusDnD(item) {
    const pool=document.getElementById('pool'), target=document.getElementById('phrase-target'); if(!pool||!target) return;
    createSortable(pool,{group:{name:'phrase-rebus',pull:'clone',put:false},sort:false,animation:150,onStart:()=>playSound('drag')});
    createSortable(target,{group:{name:'phrase-rebus',put:true},sort:false,animation:150,onAdd:e=>{
        const original=e.item; const ok=solvePhraseRebus(item,original);
        if(!ok){ try{original.remove();}catch(_){} }
        else { try{original.remove();}catch(_){} }
    }});
    pool.querySelectorAll('.phrase-rebus-choice').forEach(el=>el.addEventListener('click',()=>{ if(!el.classList.contains('phrase-rebus-choice-disabled')) solvePhraseRebus(item,el); }));
}

/* --- AUTOCOLLANTES BUILDER --- */
function getAutoLevelBucket(level = autoBuilderLevel) {
    if (!autocollantesData[level]) autocollantesData[level] = {};
    return autocollantesData[level];
}
function getAutoBuilderItems(level = autoBuilderLevel) {
    return Object.keys(getAutoLevelBucket(level));
}
function autoSafeKey(v) { return String(v).replace(/[^a-z0-9_-]/gi, '_'); }
function makeAutoBoardKey(level = autoBuilderLevel) {
    const bucket = getAutoLevelBucket(level);
    let i = 1;
    while (bucket[`base_${i}`]) i++;
    return `base_${i}`;
}
function renderAutoBoardTabs() {
    const tabs = document.getElementById('auto-board-tabs');
    if (!tabs) return;
    const keys = getAutoBuilderItems(autoBuilderLevel);
    tabs.innerHTML = keys.map((k,i) => `<button type="button" onclick="selectAutoActivity('${k.replace(/'/g,"\\'")}')" class="px-3 py-2 rounded-full text-xs font-black border ${k===autoBuilderKey ? 'bg-pink-600 text-white border-pink-600' : 'bg-white text-pink-700 border-pink-200'}">Base ${i+1}</button>`).join('');
}
function addAutoActivity() {
    const key = makeAutoBoardKey();
    getAutoLevelBucket()[key] = { baseImageKey:'', sheetImageKey:'', baseWidth:0, baseHeight:0, sheetWidth:0, sheetHeight:0, stickers:[] };
    autoBuilderKey = key;
    renderAutocollantesBuilder();
}
function removeAutoActivity() {
    const bucket = getAutoLevelBucket();
    const keys = Object.keys(bucket);
    if (!autoBuilderKey || !bucket[autoBuilderKey]) return;
    if (keys.length <= 1) { alert('Deve rimanere almeno una base.'); return; }
    const idx = keys.indexOf(autoBuilderKey);
    delete bucket[autoBuilderKey];
    const remaining = Object.keys(bucket);
    autoBuilderKey = remaining[Math.min(Math.max(idx,0), remaining.length-1)];
    autoDrawMode = null; autoDraftCrop = null; autoPointerState = null;
    renderAutocollantesBuilder();
}
function openAutocollantesBuilder(level) {
    autoBuilderLevel = level || 'facile';
    const bucket = getAutoLevelBucket(autoBuilderLevel);
    let keys = Object.keys(bucket);
    if (!keys.length) {
        const firstKey = makeAutoBoardKey(autoBuilderLevel);
        bucket[firstKey] = { baseImageKey:'', sheetImageKey:'', baseWidth:0, baseHeight:0, sheetWidth:0, sheetHeight:0, stickers:[] };
        keys = [firstKey];
    }
    if (!autoBuilderKey || !bucket[autoBuilderKey]) autoBuilderKey = keys[0];
    document.getElementById('auto-builder-level-label').innerText = autoBuilderLevel === 'facile' ? 'FACILE' : 'DIFFICILE';
    document.getElementById('auto-modal').classList.remove('hidden');
    renderAutocollantesBuilder();
}
function closeAutocollantesBuilder() {
    autoDrawMode = null; autoDraftCrop = null; autoPointerState = null;
    document.getElementById('auto-modal').classList.add('hidden');
    if (curLvl === autoBuilderLevel) startGame();
}
function selectAutoActivity(v) { autoBuilderKey = v; autoDrawMode = null; autoDraftCrop = null; renderAutocollantesBuilder(); }
function getAutoActivity(level = autoBuilderLevel, key = autoBuilderKey) {
    const bucket = getAutoLevelBucket(level);
    if (!bucket[key]) bucket[key] = { baseImageKey:'', sheetImageKey:'', baseWidth:0, baseHeight:0, sheetWidth:0, sheetHeight:0, stickers:[] };
    return bucket[key];
}
function pickAutoFile(kind) {
    const inp = document.getElementById(kind === 'base' ? 'autoBaseInp' : 'autoSheetInp');
    inp.value = '';
    inp.click();
}
function handleAutoFile(e, kind) {
    const f = e.target.files && e.target.files[0]; if (!f) return;
    const r = new FileReader();
    r.onload = ev => {
        const src = ev.target.result;
        const img = new Image();
        img.onload = () => {
            const cfg = getAutoActivity();
            const imageKey = `auto_${autoBuilderLevel}_${autoSafeKey(autoBuilderKey)}_${kind}`;
            dbImg[imageKey] = src;
            if (kind === 'base') { cfg.baseImageKey = imageKey; cfg.baseWidth = img.naturalWidth; cfg.baseHeight = img.naturalHeight; }
            else { cfg.sheetImageKey = imageKey; cfg.sheetWidth = img.naturalWidth; cfg.sheetHeight = img.naturalHeight; }
            renderAutocollantesBuilder();
            if (curLvl === autoBuilderLevel && getCurrentType() === 'autocollantes') loadStep(curStep);
        };
        img.src = src;
    };
    r.readAsDataURL(f);
}
function startAutoStickerPair() {
    const cfg = getAutoActivity();
    if (!cfg.sheetImageKey || !cfg.baseImageKey) { alert('Carica prima sia la base sia la tavola autocollantes.'); return; }
    autoDraftCrop = null;
    autoDrawMode = 'crop';
    renderAutocollantesBuilder();
}
function cancelAutoDrawing() { autoDrawMode = null; autoDraftCrop = null; autoPointerState = null; renderAutocollantesBuilder(); }
function deleteAutoSticker(idx) { const cfg=getAutoActivity(); cfg.stickers.splice(idx,1); renderAutocollantesBuilder(); }
function clearAutoStickers() { if(confirm('Eliminare tutti gli sticker e le zone di questa base?')) { getAutoActivity().stickers=[]; cancelAutoDrawing(); } }
function autoImgSrc(imageKey) { return isPlayerMode() ? (GAME_CONFIG.images?.[imageKey] || '') : (dbImg[imageKey] || ''); }
function autoRectFromPointer(e, wrap) {
    const r = wrap.getBoundingClientRect();
    return { x: Math.max(0, Math.min(100, (e.clientX-r.left)/r.width*100)), y: Math.max(0, Math.min(100, (e.clientY-r.top)/r.height*100)) };
}
function autoPointerDown(e, kind) {
    if ((kind === 'sheet' && autoDrawMode !== 'crop') || (kind === 'base' && autoDrawMode !== 'zone')) return;
    e.preventDefault();
    const wrap = e.currentTarget;
    const p = autoRectFromPointer(e, wrap);
    autoPointerState = { kind, wrap, sx:p.x, sy:p.y, cx:p.x, cy:p.y };
    wrap.setPointerCapture && wrap.setPointerCapture(e.pointerId);
    renderAutoTempRect();
}
function autoPointerMove(e, kind) {
    if (!autoPointerState || autoPointerState.kind !== kind) return;
    const p = autoRectFromPointer(e, autoPointerState.wrap); autoPointerState.cx=p.x; autoPointerState.cy=p.y; renderAutoTempRect();
}
function autoPointerUp(e, kind) {
    if (!autoPointerState || autoPointerState.kind !== kind) return;
    const p = autoRectFromPointer(e, autoPointerState.wrap); autoPointerState.cx=p.x; autoPointerState.cy=p.y;
    const x=Math.min(autoPointerState.sx,p.x), y=Math.min(autoPointerState.sy,p.y), w=Math.abs(p.x-autoPointerState.sx), h=Math.abs(p.y-autoPointerState.sy);
    autoPointerState=null;
    if (w < 2 || h < 2) { renderAutocollantesBuilder(); return; }
    const rect={x:+x.toFixed(3), y:+y.toFixed(3), w:+w.toFixed(3), h:+h.toFixed(3)};
    if (kind === 'sheet') { autoDraftCrop=rect; autoDrawMode='zone'; renderAutocollantesBuilder(); }
    else {
        const cfg=getAutoActivity();
        cfg.stickers.push({ id:`s${Date.now()}_${cfg.stickers.length+1}`, crop:autoDraftCrop, zone:rect });
        autoDraftCrop=null; autoDrawMode=null; renderAutocollantesBuilder();
    }
}
function renderAutoTempRect() {
    document.querySelectorAll('.auto-temp-rect').forEach(el=>el.remove());
    if (!autoPointerState) return;
    const x=Math.min(autoPointerState.sx,autoPointerState.cx), y=Math.min(autoPointerState.sy,autoPointerState.cy), w=Math.abs(autoPointerState.cx-autoPointerState.sx), h=Math.abs(autoPointerState.cy-autoPointerState.sy);
    const el=document.createElement('div'); el.className='auto-temp-rect'; el.style.cssText=`left:${x}%;top:${y}%;width:${w}%;height:${h}%;`;
    autoPointerState.wrap.appendChild(el);
}
function autoOverlayRect(rect, label, extra='') { return `<div class="auto-builder-rect ${extra}" style="left:${rect.x}%;top:${rect.y}%;width:${rect.w}%;height:${rect.h}%"><span>${label}</span></div>`; }
function renderAutocollantesBuilder() {
    renderAutoBoardTabs();
    const cfg=getAutoActivity();
    const baseSrc=autoImgSrc(cfg.baseImageKey), sheetSrc=autoImgSrc(cfg.sheetImageKey);
    const baseWrap=document.getElementById('auto-base-wrap'), sheetWrap=document.getElementById('auto-sheet-wrap');
    const status=document.getElementById('auto-draw-status');
    if(status) status.innerText = autoDrawMode==='crop' ? '1/2 Disegna un rettangolo attorno a uno sticker nella tavola.' : autoDrawMode==='zone' ? '2/2 Disegna ora la zona di destinazione sulla base.' : 'Crea una coppia Sticker → Zona per ogni elemento trascinabile.';
    const baseOverlays=cfg.stickers.map((s,i)=>autoOverlayRect(s.zone,String(i+1),'auto-zone-rect')).join('');
    const cropOverlays=cfg.stickers.map((s,i)=>autoOverlayRect(s.crop,String(i+1),'auto-crop-rect')).join('') + (autoDraftCrop?autoOverlayRect(autoDraftCrop,'NUOVO','auto-crop-rect auto-draft-rect'):'');
    baseWrap.innerHTML = baseSrc ? `<div class="auto-img-stage"><img src="${baseSrc}" draggable="false">${baseOverlays}</div>` : `<div class="auto-empty-preview">Carica immagine base</div>`;
    sheetWrap.innerHTML = sheetSrc ? `<div class="auto-img-stage"><img src="${sheetSrc}" draggable="false">${cropOverlays}</div>` : `<div class="auto-empty-preview">Carica tavola autocollantes</div>`;
    const baseStage=baseWrap.querySelector('.auto-img-stage'), sheetStage=sheetWrap.querySelector('.auto-img-stage');
    if(baseStage){ baseStage.onpointerdown=e=>autoPointerDown(e,'base'); baseStage.onpointermove=e=>autoPointerMove(e,'base'); baseStage.onpointerup=e=>autoPointerUp(e,'base'); }
    if(sheetStage){ sheetStage.onpointerdown=e=>autoPointerDown(e,'sheet'); sheetStage.onpointermove=e=>autoPointerMove(e,'sheet'); sheetStage.onpointerup=e=>autoPointerUp(e,'sheet'); }
    const list=document.getElementById('auto-pairs-list');
    list.innerHTML = cfg.stickers.length ? cfg.stickers.map((s,i)=>`<div class="auto-pair-row"><b>Sticker ${i+1}</b><span>ritaglio + zona associata</span><button onclick="deleteAutoSticker(${i})">Elimina</button></div>`).join('') : '<div class="text-gray-400 italic">Nessuna coppia definita.</div>';
}
function autoCropSvg(sheetSrc, crop, cfg, fitMode = 'preview') {
    const sw=cfg.sheetWidth||1000, sh=cfg.sheetHeight||1000;
    const x=crop.x/100*sw, y=crop.y/100*sh, w=crop.w/100*sw, h=crop.h/100*sh;
    // Nel pool manteniamo le proporzioni originali; una volta posizionato lo sticker
    // viene adattato esattamente al rettangolo target per aderire alla base.
    const preserve = fitMode === 'target' ? 'none' : 'xMidYMid meet';
    return `<svg class="auto-crop-svg ${fitMode === 'target' ? 'auto-crop-target' : ''}" viewBox="${x} ${y} ${w} ${h}" preserveAspectRatio="${preserve}"><image href="${sheetSrc}" x="0" y="0" width="${sw}" height="${sh}" preserveAspectRatio="none"></image></svg>`;
}
function setupAutocollantesBoard(boardConfigs) {
    const pool=document.getElementById('pool'); if(!pool) return;
    createSortable(pool,{group:'autocollantes-game',sort:false,animation:150,onStart:()=>playSound('drag'),onEnd:()=>playSound('drop')});

    boardConfigs.forEach(({boardKey,cfg})=>{
        cfg.stickers.forEach(s=>{
            const targetId='auto-target-'+autoSafeKey(boardKey)+'-'+s.id;
            const tgt=document.getElementById(targetId); if(!tgt) return;
            createSortable(tgt,{group:'autocollantes-game',animation:150,onAdd:e=>{
                const ok=e.item.dataset.stickerId===s.id && e.item.dataset.boardKey===boardKey;
                if(ok){
                    const sheetSrc=autoImgSrc(cfg.sheetImageKey);
                    // Ricreiamo il ritaglio in modalita' target: riempie precisamente la zona
                    // definita nel builder invece di conservare un rapporto d'aspetto diverso.
                    e.item.innerHTML=autoCropSvg(sheetSrc,s.crop,cfg,'target');
                    e.target.innerHTML=''; e.target.appendChild(e.item); e.target.classList.add('auto-target-solved');
                    e.item.className='auto-sticker-piece auto-sticker-placed';
                    e.item.style.width='100%'; e.item.style.height='100%'; e.item.style.aspectRatio='auto'; e.item.style.cursor='default';
                    e.item.removeAttribute('draggable');
                    playSound('global_ok');
                    const left=Array.from(pool.children).filter(ch=>!ch.classList.contains('sortable-ghost'));
                    if(!left.length){
                        status = new Array(getCurrentItems().length).fill('completed');
                        renderNav();
                        setTimeout(()=>showEndScreen(),900);
                    }
                } else {
                    errorTracker[0]=(errorTracker[0]||0)+1; playSound('global_ko');
                    e.item.classList.add('shake-error'); setTimeout(()=>{ e.item.classList.remove('shake-error'); pool.appendChild(e.item); },450);
                }
            }});
        });
    });
}

function openCWBuilder(level = curLvl) {
    cwBuilderLevel = level === 'difficile' ? 'difficile' : 'facile';
    const options = getCWDisplayOptions(cwBuilderLevel);
    document.getElementById('cw-builder-level-label').textContent = cwBuilderLevel === 'facile' ? 'Facile' : 'Difficile';
    document.getElementById('cw-in-show-numbers').checked = options.numbers;
    document.getElementById('cw-in-show-pronouns').checked = options.pronouns;
    document.getElementById('cw-in-show-clues').checked = options.clues;
    document.getElementById('cw-modal').classList.remove('hidden');
}
function buildCWGrid() {
    const gridEl = document.getElementById('cw-builder-grid');
    if(!gridEl) return;
    gridEl.style.gridTemplateColumns = `repeat(${CW_BUILDER_SIZE}, 35px)`;
    let html = '';
    for(let y=0; y<CW_BUILDER_SIZE; y++) {
        for(let x=0; x<CW_BUILDER_SIZE; x++) {
            html += `<div class="cw-cell-wrapper"><input type="text" maxlength="1" class="cw-cell" data-x="${x}" data-y="${y}"></div>`;
        }
    }
    gridEl.innerHTML = html;
}
function findCWWords() {
    let grid = [];
    for(let y=0; y<CW_BUILDER_SIZE; y++) {
        grid[y] = [];
        for(let x=0; x<CW_BUILDER_SIZE; x++) {
            grid[y][x] = document.querySelector(`.cw-cell[data-x="${x}"][data-y="${y}"]`).value.trim().toUpperCase();
        }
    }
    let words = []; let counter = 1;
    for(let y=0; y<CW_BUILDER_SIZE; y++) {
        let currWord = ""; let startX = -1;
        for(let x=0; x<=CW_BUILDER_SIZE; x++) {
            if(x<CW_BUILDER_SIZE && grid[y][x]) { if(currWord === "") startX = x; currWord += grid[y][x]; }
            else { if(currWord.length > 1) words.push({ word: currWord, x: startX, y: y, dir: 'h' }); currWord = ""; }
        }
    }
    for(let x=0; x<CW_BUILDER_SIZE; x++) {
        let currWord = ""; let startY = -1;
        for(let y=0; y<=CW_BUILDER_SIZE; y++) {
            if(y<CW_BUILDER_SIZE && grid[y][x]) { if(currWord === "") startY = y; currWord += grid[y][x]; }
            else { if(currWord.length > 1) words.push({ word: currWord, x: x, y: startY, dir: 'v' }); currWord = ""; }
        }
    }
    if(words.length === 0) return;
    let starts = {}; words.forEach(w => { let key = `${w.x}-${w.y}`; if(!starts[key]) starts[key] = counter++; w.num = starts[key]; });
    document.querySelectorAll('#cw-builder-grid .cw-number').forEach(e => e.remove());
    Object.keys(starts).forEach(key => { let [x,y] = key.split('-'); let cellWrap = document.querySelector(`.cw-cell[data-x="${x}"][data-y="${y}"]`).parentElement; let span = document.createElement('span'); span.className = 'cw-number'; span.innerText = starts[key]; cellWrap.appendChild(span); });
    let cluesHtml = `<h4 class="font-bold text-blue-900 border-b pb-2 mb-3">Definizioni e pronomi</h4><div class="grid grid-cols-1 md:grid-cols-2 gap-4">`;
    words.sort((a,b) => a.num - b.num).forEach(w => {
        let label = w.dir === 'h' ? 'Orizzontale' : 'Verticale';
        let prev = cwClues.find(c => c.word === w.word && c.dir === w.dir) || {};
        let prevClue = prev.clue || "";
        let prevPronoun = prev.pronoun || "";
        cluesHtml += `<div class="bg-slate-50 border border-gray-200 rounded-lg p-3">
            <label class="text-xs font-bold text-gray-700 block mb-2">${w.num}. ${label} (${w.word})</label>
            <div class="grid grid-cols-[110px_1fr] gap-2">
                <input type="text" class="cw-pronoun-input w-full border border-gray-300 rounded p-2 text-xs font-bold text-blue-900" data-word="${w.word.replace(/"/g, '&quot;')}" data-num="${w.num}" data-dir="${w.dir}" data-x="${w.x}" data-y="${w.y}" placeholder="Pronom (Je, Tu...)" value="${prevPronoun.replace(/"/g, '&quot;')}">
                <input type="text" class="cw-clue-input w-full border border-gray-300 rounded p-2 text-xs" data-word="${w.word.replace(/"/g, '&quot;')}" data-num="${w.num}" data-dir="${w.dir}" data-x="${w.x}" data-y="${w.y}" placeholder="Définition" value="${prevClue.replace(/"/g, '&quot;')}">
            </div>
        </div>`;
    });
    cluesHtml += `</div>`; document.getElementById('cw-clues-container').innerHTML = cluesHtml; document.getElementById('cw-clues-container').classList.remove('hidden');
}
function closeCWBuilder() {
    cwData = []; cwClues = [];
    cwVerbLabel = document.getElementById('cw-in-verb') ? document.getElementById('cw-in-verb').value : "";
    cwDisplayOptions[cwBuilderLevel] = {
        numbers: document.getElementById('cw-in-show-numbers').checked,
        pronouns: document.getElementById('cw-in-show-pronouns').checked,
        clues: document.getElementById('cw-in-show-clues').checked
    };
    document.querySelectorAll('.cw-cell').forEach(inp => { if(inp.value.trim() !== '') { let numSpan = inp.parentElement.querySelector('.cw-number'); cwData.push({ x: parseInt(inp.dataset.x), y: parseInt(inp.dataset.y), char: inp.value.toUpperCase(), num: numSpan ? parseInt(numSpan.innerText) : null }); } });
    document.querySelectorAll('.cw-clue-input').forEach(inp => {
        const pronounInp = inp.parentElement.querySelector('.cw-pronoun-input');
        cwClues.push({
            num: parseInt(inp.dataset.num), dir: inp.dataset.dir, word: inp.dataset.word,
            x: parseInt(inp.dataset.x), y: parseInt(inp.dataset.y),
            clue: inp.value.trim(),
            pronoun: pronounInp ? pronounInp.value.trim() : ''
        });
    });
    document.getElementById('cw-modal').classList.add('hidden');
    if (cwBuilderLevel !== curLvl && getEnabledLevels()[cwBuilderLevel]) switchLvl(cwBuilderLevel);
    else startGame();
}

/* --- GAME LOGIC --- */
function initGame() {
    if (isPlayerMode()) { syncPlayerConfig(); return; }
    const listId = curLvl === 'facile' ? 'items-list-f' : 'items-list-d';
    const listEl = document.getElementById(listId);
    if(!listEl) return;
    const rawItems = listEl.value.trim() !== '' ? listEl.value : listEl.placeholder;
    items = rawItems.split(';').map(i=>i.trim()).filter(i=>i);
    
    let color = document.getElementById('in-color').value || '#E84C7B';
    document.getElementById('res-badge').style.setProperty('--theme-color', color);
    setLessonRibbonColor(document.getElementById('in-lecon-color')?.value || '#EFA92C');
    applyDominoTheme();
    
    let showLecon = document.getElementById('in-show-lecon').checked;
    let leconWrapper = document.getElementById('res-lecon-wrapper');
    if(showLecon) {
        leconWrapper.classList.remove('hidden');
        const inLecon = document.getElementById('in-lecon');
        document.getElementById('res-lecon').innerText = inLecon.value.trim() !== '' ? inLecon.value : inLecon.placeholder;
    } else {
        leconWrapper.classList.add('hidden');
    }

    const inUnite = document.getElementById('in-unite');
    const uniteText = inUnite.value.trim() !== '' ? inUnite.value : inUnite.placeholder;
    document.getElementById('res-unite').innerText = uniteText;
    document.getElementById('start-unite') && (document.getElementById('start-unite').innerText = uniteText);
    
    const inTitre = document.getElementById('in-titre');
    const titreText = inTitre.value.trim() !== '' ? inTitre.value : inTitre.placeholder;
    document.getElementById('res-titre').innerText = titreText;
    scheduleHeaderTitleFit();
    document.getElementById('start-titre') && (document.getElementById('start-titre').innerText = titreText);
    
    toggleToolBtns('f'); toggleToolBtns('d');
    refreshActivityAudioPanels();
}

function showStartScreen() {
    destroyActiveSortables();
    const startScreen = document.getElementById('start-screen');
    if (startScreen) startScreen.classList.remove('hidden');
    const endScreen = document.getElementById('end-screen');
    if (endScreen) endScreen.classList.add('hidden');
}

function replayGame() {
    // An explicit "Je rejoue" starts a fresh attempt, not a resumed LMS session.
    if (isPlayerMode() && window.BSMART_SCORM?.resetAttempt) window.BSMART_SCORM.resetAttempt();
    const solutions = document.getElementById('end-score');
    if (solutions) solutions.classList.add('hidden');
    document.getElementById('end-screen')?.classList.remove('solutions-visible');
    startGame(true);
}

function startGame(freshAttempt = false) {
    const startScreen = document.getElementById('start-screen');
    if (startScreen) startScreen.classList.add('hidden');
    const endScreen = document.getElementById('end-screen');
    if (endScreen) endScreen.classList.add('hidden');
    if (isPlayerMode()) syncPlayerConfig();
    const type = getCurrentType();
    items = [...getCurrentItems()];
    if (type === 'autocollantes') {
        const levelData = isPlayerMode() ? (GAME_CONFIG.autocollantesData?.[curLvl] || {}) : (autocollantesData[curLvl] || {});
        items = Object.keys(levelData);
    } else if (type === 'phrase_rebus') {
        const data = getPhraseLevelData();
        items = data.layout === 'multi' ? ['phrase_multi'] : (data.items || []).map(it => it.id);
    } else if (hourraIsType(type)) {
        items = hourraSteps(type,curLvl);
        hourraBoardState = {};
        hourraSelectedEvent='';
        hourraSelectedToken='';
    }
    status = new Array(items.length).fill('pending'); 
    if(type === 'domino' || type === 'dressing' || type === 'crossword') errorTracker = [0]; 
    else errorTracker = new Array(items.length).fill(0);

    let initialStep = 0;
    if (isPlayerMode() && window.BSMART_SCORM) {
        const saved = window.BSMART_SCORM.getState();
        if (!freshAttempt && saved && saved.level === curLvl) {
            if (Array.isArray(saved.status) && saved.status.length === status.length) status = saved.status.slice();
            if (Array.isArray(saved.errorTracker)) errorTracker = saved.errorTracker.slice();
            if (Number.isInteger(saved.step)) initialStep = Math.max(0, Math.min(saved.step, Math.max(0, items.length - 1)));
            if(hourraIsType(type) && (hourraIsBoard(type,curLvl)||lotoIsEasy(type,curLvl)||type==='image_mystere'||type==='hourra_memory') && saved.hourraBoard) {
                hourraBoardState=saved.hourraBoard;
                if(type==='memory_cartes') {hourraBoardState.open=[];hourraBoardState.locked=false;}
            }
        }
    }
    loadStep(initialStep);
}


// --- CROSSWORD HELPERS ---
function getCWClueStart(clue) {
    if (Number.isFinite(clue?.x) && Number.isFinite(clue?.y)) return { x: clue.x, y: clue.y };
    const candidates = cwData.filter(c => c.num === clue?.num);
    if (candidates.length) return { x: candidates[0].x, y: candidates[0].y };
    return null;
}

function getCWCellMeta() {
    const meta = new Map();
    cwClues.forEach(clue => {
        const start = getCWClueStart(clue);
        if (!start || !clue.word) return;
        const chars = String(clue.word).toUpperCase().split('');
        chars.forEach((_, i) => {
            const x = start.x + (clue.dir === 'h' ? i : 0);
            const y = start.y + (clue.dir === 'v' ? i : 0);
            const key = `${x}-${y}`;
            if (!meta.has(key)) meta.set(key, { entries: [] });
            meta.get(key).entries.push({ clue, index: i });
        });
    });
    return meta;
}

function getCWEntryKey(entry) {
    if (!entry || !entry.clue) return '';
    const start = getCWClueStart(entry.clue) || {x:'',y:''};
    return `${entry.clue.num || ''}|${entry.clue.dir || ''}|${start.x}|${start.y}|${entry.clue.word || ''}`;
}

function getCWEntriesAt(x, y) {
    return getCWCellMeta().get(`${x}-${y}`)?.entries || [];
}

function getCWGridDimensions() {
    let maxX = 11, maxY = 11; // compatibilita' visiva con i cruciverba 12x12 esistenti
    cwData.forEach(c => { maxX = Math.max(maxX, Number(c.x) || 0); maxY = Math.max(maxY, Number(c.y) || 0); });
    return { cols: Math.min(CW_BUILDER_SIZE, maxX + 1), rows: Math.min(CW_BUILDER_SIZE, maxY + 1) };
}

function clearCrosswordWordHighlight() {
    document.querySelectorAll('.cw-play-wrapper.cw-word-active').forEach(el => el.classList.remove('cw-word-active'));
    document.querySelectorAll('.cw-play-cell.cw-current-cell').forEach(el => el.classList.remove('cw-current-cell'));
}

function highlightCrosswordEntry(entry, currentInput = null) {
    clearCrosswordWordHighlight();
    if (!entry || !entry.clue) return;
    const start = getCWClueStart(entry.clue);
    if (!start) return;
    const len = String(entry.clue.word || '').length;
    for (let i = 0; i < len; i++) {
        const x = start.x + (entry.clue.dir === 'h' ? i : 0);
        const y = start.y + (entry.clue.dir === 'v' ? i : 0);
        const cell = document.getElementById(`cw-${x}-${y}`);
        if (cell) cell.closest('.cw-play-wrapper')?.classList.add('cw-word-active');
    }
    if (currentInput) currentInput.classList.add('cw-current-cell');
}

function chooseCrosswordEntry(inputEl, cycleAtIntersection = false) {
    if (!inputEl) return null;
    const x = parseInt(inputEl.dataset.x), y = parseInt(inputEl.dataset.y);
    const entries = getCWEntriesAt(x, y);
    if (!entries.length) return null;

    let chosen = entries.find(e => getCWEntryKey(e) === cwActiveEntryKey);
    if (cycleAtIntersection && entries.length > 1) {
        const currentIndex = Math.max(-1, entries.findIndex(e => getCWEntryKey(e) === cwActiveEntryKey));
        chosen = entries[(currentIndex + 1) % entries.length];
    } else if (!chosen) {
        // Se il clic e' sulla prima cella di una parola, privilegia quella parola.
        const starting = entries.filter(e => e.index === 0);
        chosen = starting[0] || entries[0];
    }

    cwActiveEntryKey = getCWEntryKey(chosen);
    highlightCrosswordEntry(chosen, inputEl);
    return chosen;
}

function handleCrosswordCellClick(inputEl) {
    const x = parseInt(inputEl.dataset.x), y = parseInt(inputEl.dataset.y);
    const entries = getCWEntriesAt(x, y);
    const activeIsHere = entries.some(e => getCWEntryKey(e) === cwActiveEntryKey);
    // Su un incrocio gia' appartenente alla parola attiva, un nuovo clic cambia asse.
    chooseCrosswordEntry(inputEl, entries.length > 1 && activeIsHere);
}

function activateCrosswordCell(inputEl) {
    if (!inputEl) return;
    const x = parseInt(inputEl.dataset.x), y = parseInt(inputEl.dataset.y);
    const entries = getCWEntriesAt(x, y);
    if (!entries.length) return;

    // Se arriviamo col focus seguendo una parola, conserviamo asse e highlight.
    const active = entries.find(e => getCWEntryKey(e) === cwActiveEntryKey);
    if (active) {
        highlightCrosswordEntry(active, inputEl);
        return;
    }
    chooseCrosswordEntry(inputEl, false);
}

function getCWActiveEntryForInput(inputEl) {
    if (!inputEl) return null;
    const x = parseInt(inputEl.dataset.x), y = parseInt(inputEl.dataset.y);
    const entries = getCWEntriesAt(x, y);
    if (!entries.length) return null;
    let entry = entries.find(e => getCWEntryKey(e) === cwActiveEntryKey);
    if (!entry) {
        activateCrosswordCell(inputEl);
        entry = entries.find(e => getCWEntryKey(e) === cwActiveEntryKey) || entries[0];
    }
    return entry;
}

function focusNextCrosswordCell(inputEl) {
    const entry = getCWActiveEntryForInput(inputEl);
    if (!entry) return false;
    const clue = entry.clue;
    const start = getCWClueStart(clue);
    if (!start) return false;
    const len = String(clue.word || '').length;

    // Continua lungo LA STESSA parola. Le intersezioni gia' corrette vengono saltate.
    for (let i = entry.index + 1; i < len; i++) {
        const nx = start.x + (clue.dir === 'h' ? i : 0);
        const ny = start.y + (clue.dir === 'v' ? i : 0);
        const next = document.getElementById(`cw-${nx}-${ny}`);
        if (!next) continue;
        if (next.classList.contains('correct') || next.value.toUpperCase() === next.dataset.ans) {
            if (next.value.toUpperCase() === next.dataset.ans) next.classList.add('correct');
            continue;
        }
        setTimeout(() => next.focus(), 80);
        return true;
    }
    return false;
}

function getCWPronounLabelsAt(x, y) {
    return cwClues.filter(c => {
        const start = getCWClueStart(c);
        return start && start.x === x && start.y === y && c.pronoun;
    });
}

function getCWPronounHtml(x, y, options = getCWDisplayOptions()) {
    if (!options.pronouns) return '';
    return getCWPronounLabelsAt(x, y).map(c =>
        `<span class="cw-pronoun-label ${c.dir === 'h' ? 'cw-pronoun-h' : 'cw-pronoun-v'}">${escapeMapperText(c.pronoun)}</span>`
    ).join('');
}
function getCWNumberHtml(cell, options = getCWDisplayOptions()) {
    return options.numbers && cell.num ? `<span class="cw-number">${escapeMapperText(cell.num)}</span>` : '';
}
function getCWVisibleClues(options = getCWDisplayOptions()) {
    return options.clues ? cwClues.filter(c => String(c.clue || '').trim()) : [];
}
function getCWClueHtml(c, options = getCWDisplayOptions()) {
    const num = options.numbers && c.num ? `${escapeMapperText(c.num)}. ` : '';
    const pronoun = options.pronouns && c.pronoun ? `${escapeMapperText(c.pronoun)} — ` : '';
    return `<div class="cw-clue"><b>${num}${pronoun}${c.dir === 'h' ? 'Horizontal' : 'Vertical'} :</b> ${escapeMapperText(c.clue)}</div>`;
}
function buildCrosswordSolutionHtml() {
    if (!cwData.length) return '';
    const options = getCWDisplayOptions();
    const cellMap = new Map(cwData.map(c => [`${c.x}-${c.y}`, c]));
    // Crop unused outer builder cells, preserving the relative positions and intersections.
    const minX = Math.min(...cwData.map(c => c.x)), maxX = Math.max(...cwData.map(c => c.x));
    const minY = Math.min(...cwData.map(c => c.y)), maxY = Math.max(...cwData.map(c => c.y));
    const cols = maxX - minX + 1, rows = maxY - minY + 1;
    const clues = getCWVisibleClues(options);
    let html = `<div class="cw-solution-complete${clues.length ? ' cw-solution-with-clues' : ''}"><div class="cw-solution-scroll"><div class="cw-solution-grid${options.pronouns ? ' cw-solution-with-pronouns' : ''}" style="--cw-cols:${cols};--cw-rows:${rows}">`;
    for (let y = minY; y <= maxY; y++) {
        for (let x = minX; x <= maxX; x++) {
            const cell = cellMap.get(`${x}-${y}`);
            if (cell) {
                html += `<div class="cw-play-wrapper">${getCWPronounHtml(x,y,options)}${getCWNumberHtml(cell,options)}<div class="cw-play-cell cw-solution-cell font-mont">${escapeMapperText(cell.char)}</div></div>`;
            } else html += '<div class="cw-solution-empty" aria-hidden="true"></div>';
        }
    }
    html += '</div></div>';
    if (clues.length) html += `<aside class="cw-solution-definitions" aria-label="Définitions"><h3>Définitions</h3>${clues.map(c => getCWClueHtml(c,options)).join('')}</aside>`;
    return html + '</div>';
}
function fitCrosswordSolution() {
    const end = document.getElementById('end-screen');
    if (!end?.classList.contains('solutions-visible') || end.classList.contains('hidden')) return;
    const grid = end.querySelector('.cw-solution-grid');
    if (!grid) return;
    const wrapper = grid.parentElement;
    const list = end.querySelector('.solutions-viewport-list');
    const top = end.querySelector('.report-top');
    const cols = Number(grid.style.getPropertyValue('--cw-cols')) || 1;
    const rows = Number(grid.style.getPropertyValue('--cw-rows')) || 1;
    const labels = grid.classList.contains('cw-solution-with-pronouns');
    const gap = wrapper.clientWidth < 500 ? 2 : 3;
    const left = labels ? 50 : 8, right = labels ? 14 : 8, topPad = labels ? 22 : 8;
    const availableW = wrapper.clientWidth - left - right;
    const heading = list?.parentElement.querySelector('h3');
    const endStyle = getComputedStyle(end);
    const listStyle = list ? getComputedStyle(list) : null;
    const listPadding = listStyle ? parseFloat(listStyle.paddingTop) + parseFloat(listStyle.paddingBottom) : 0;
    const endRoom = end.clientHeight - (top?.offsetHeight || 0) - (heading?.offsetHeight || 0)
        - parseFloat(endStyle.paddingTop) - parseFloat(endStyle.paddingBottom) - 30;
    const listLimit = listStyle ? parseFloat(listStyle.maxHeight) : NaN;
    const availableH = Math.min(endRoom, Number.isFinite(listLimit) ? listLimit : endRoom) - listPadding - 2;
    const size = Math.max(17, Math.min(48, Math.floor((availableW-gap*(cols-1))/cols),
        Math.floor((availableH-topPad-8-gap*(rows-1))/rows)));
    grid.style.setProperty('--cw-solution-size',size+'px');
    grid.style.setProperty('--cw-solution-gap',gap+'px');
    grid.style.setProperty('--cw-solution-left',left+'px');
    grid.style.setProperty('--cw-solution-right',right+'px');
    grid.style.setProperty('--cw-solution-top',topPad+'px');
}

function calculateScore(type) {
    const errs = errorTracker.reduce((a, b) => a + b, 0);
    if (type === 'phrase_rebus' && getPhraseLevelData().layout === 'multi') {
        return Math.max(0, Math.round((status[0] === 'completed' ? 100 : 0) - errs * 5));
    }
    const stepBasedTypes = ['sentence_ordering', 'anagramme', 'rebus', 'phrase_rebus'];
    if(hourraIsType(type)) {
        const total=Math.max(1,status.length),done=status.filter(s=>s==='completed').length;
        return Math.max(0,Math.round(done/total*100-errs*5));
    }

    if (stepBasedTypes.includes(type)) {
        const total = Math.max(1, getCurrentItems().length);
        const completed = status.filter(s => s === 'completed').length;
        const completionScore = (completed / total) * 100;
        // Prima conta quanto e' stato realmente completato; poi penalizza gli errori.
        // 5 punti per tentativo errato mantiene il feedback sensibile senza sovrastare
        // il peso principale degli step lasciati incompleti.
        return Math.max(0, Math.round(completionScore - (errs * 5)));
    }

    // I giochi a schermata unica arrivano al report solo quando sono completati.
    // In questi casi manteniamo una penalita' sui tentativi errati.
    return Math.max(0, Math.round(100 - (errs * 5)));
}

function showEndScreen() {
    clearTimeout(lotoAdvanceTimer);lotoAdvanceTimer=null;
    phraseStopMultiPlayback();
    stopDressingAudio();
    destroyActiveSortables();
    document.getElementById('end-screen').classList.remove('hidden');
    document.getElementById('end-screen').classList.remove('solutions-visible');
    document.getElementById('end-score')?.classList.add('hidden');
    const type = getCurrentType();
    const scorePerc = calculateScore(type);

    if (isPlayerMode() && window.BSMART_SCORM) {
        window.BSMART_SCORM.reportResult(scorePerc, {
            level: curLvl,
            step: curStep,
            status: status,
            errorTracker: errorTracker
        });
    }

    const solutionsMaxHeightClass = 'solutions-viewport-list';
    let answersHtml = `<div class="w-full mt-4"><h3 class="text-sm font-bold text-gray-500 uppercase tracking-wider mb-2">Les solutions</h3><ul class="text-left bg-white p-4 rounded-xl border border-gray-200 ${solutionsMaxHeightClass} overflow-y-auto custom-scrollbar">`;
    if (hourraIsType(type)) {
        answersHtml += `<li class="list-none"><div class="hourra-solutions">${hourraSolutions(type,curLvl)}</div></li>`;
    } else if (type === 'crossword') {
        answersHtml += `<li class="list-none">${buildCrosswordSolutionHtml()}</li>`;
    } else if (type === 'domino') {
        const getSolutionImg = (key) => (typeof GAME_CONFIG !== 'undefined') ? GAME_CONFIG.images[key] : dbImg[key];
        let dominoSolutions = '<div class="domino-solutions custom-scrollbar">';
        items.forEach((word, i) => {
            const solutionClass = String(word).replace(/<[^>]*>|&shy;/gi, '').replace(/\s/g,'').length > 12 ? ' domino-solution-long' : '';
            if (i === 0) {
                dominoSolutions += `<div class="domino-solution-tile${solutionClass}"><div class="domino-solution-img domino-start-block"></div><div class="domino-solution-text">${dominoLabelHtml(word)}</div></div>`;
                return;
            }
            const imgNeeded = items[i - 1];
            const imgSrc = getSolutionImg(imgNeeded);
            const visual = imgSrc
                ? `<img src="${imgSrc}" alt="" class="pointer-events-none solution-image-standard" loading="lazy" decoding="async">`
                : `<span class="domino-img-placeholder">📷<br>${imgNeeded}</span>`;
            dominoSolutions += `<div class="domino-solution-tile${solutionClass}"><div class="domino-solution-img">${visual}</div><div class="domino-solution-text">${dominoLabelHtml(word)}</div></div>`;
        });
        const lastWord = items[items.length - 1];
        const lastImg = getSolutionImg(lastWord);
        const lastVisual = lastImg ? `<img src="${lastImg}" alt="" class="pointer-events-none solution-image-standard" loading="lazy" decoding="async">` : `<span class="domino-img-placeholder">📷<br>${lastWord}</span>`;
        dominoSolutions += `<div class="domino-solution-tile"><div class="domino-solution-img">${lastVisual}</div><div class="domino-solution-text domino-end-block"></div></div>`;
        dominoSolutions += '</div>';
        answersHtml += `<li class="list-none">${dominoSolutions}</li>`;
    } else if (type === 'sentence_ordering') {
        answersHtml += '<li class="list-none"><div class="sentence-ordering-solutions">';
        items.forEach(it => {
            const correctSentence = formatSentenceOrderingText(it);
            const imgSrc = (typeof GAME_CONFIG !== 'undefined') ? GAME_CONFIG.images?.[it] : dbImg[it];
            const visual = imgSrc
                ? `<img src="${imgSrc}" alt="" class="sentence-ordering-solution-img" loading="lazy" decoding="async">`
                : `<div class="sentence-ordering-solution-placeholder">📷</div>`;
            answersHtml += `<div class="sentence-ordering-solution-card">
                <div class="sentence-ordering-solution-visual">${visual}</div>
                <div class="sentence-ordering-solution-text">${correctSentence}</div>
            </div>`;
        });
        answersHtml += '</div></li>';
    } else if (type === 'phrase_rebus') {
        const data = getPhraseLevelData();
        if (data.layout === 'multi') {
            // Ricostruisce TUTTI i blocchi, conservando righe e immagini dentro ogni spazio.
            answersHtml += '<li class="list-none"><div class="phrase-multi-solution-sheet">';
            (data.items || []).forEach(it => {
                phraseEnsureMulti(it);
                let answerIndex=0;
                const parts=phraseSafe(it.sentence||'').split('...');
                let row='';
                parts.forEach((part,i)=>{
                    row+=part;
                    if(i<parts.length-1){
                        const answer=String(it.answers?.[answerIndex++]||'').trim();
                        const choice=(data.pool||[]).find(c=>phraseMultiNormalize(c.label)===phraseMultiNormalize(answer));
                        const src=choice?phraseAsset(choice.imageKey):'';
                        row+=`<span class="phrase-multi-solution-answer">${src
                            ? `<img src="${phraseSafe(src)}" alt="${phraseSafe(answer)}" title="${phraseSafe(answer)}" class="phrase-multi-solution-img">`
                            : `<span class="phrase-multi-solution-label">${phraseSafe(answer||'—')}</span>`}</span>`;
                    }
                });
                answersHtml+=`<div class="phrase-multi-solution-row">${row}</div>`;
            });
            answersHtml+='</div></li>';
        } else {
            answersHtml += '<li class="list-none"><div class="phrase-rebus-solutions">';
            (data.items || []).forEach(it => {
                const main = phraseAsset(it.mainImageKey);
                const correctChoice = it.choices?.find(c=>c.correct) || it.choices?.[0];
                const answerImg = data.mode === 'image' && correctChoice ? phraseAsset(correctChoice.imageKey) : '';
                const visual = main ? `<img src="${main}" alt="" class="phrase-rebus-solution-main">` : (answerImg ? `<img src="${answerImg}" alt="" class="phrase-rebus-solution-main">` : '<div class="phrase-rebus-solution-placeholder">📷</div>');
                answersHtml += `<div class="phrase-rebus-solution-card"><div class="phrase-rebus-solution-visual">${visual}</div><div class="phrase-rebus-solution-text">${phraseSafe(phraseCompletedSentence(it))}</div>${answerImg && main ? `<img src="${answerImg}" alt="" class="phrase-rebus-solution-answer">` : ''}</div>`;
            });
            answersHtml += '</div></li>';
        }
    } else if (type === 'anagramme') {
        answersHtml += '<li class="list-none"><div class="anagram-solutions custom-scrollbar">';
        items.forEach(it => {
            const parsed = parseAnagramItem(it);
            const imgSrc = getAnagramImage(it);
            const visual = imgSrc
                ? `<img src="${imgSrc}" alt="" class="pointer-events-none solution-image-standard" loading="lazy" decoding="async">`
                : `<span class="anagram-solution-placeholder">📷</span>`;
            // Nelle sole soluzioni: un apostrofo francese unisce le due parti
            // (l’oreiller, l'armoire), mentre gli spazi fra parole restano
            // invariati (la table de nuit).
            const label = formatAnagramSolutionLabel(parsed);
            answersHtml += `<div class="anagram-solution-card"><div class="anagram-solution-image">${visual}</div><div class="anagram-solution-label">${label}</div></div>`;
        });
        answersHtml += '</div></li>';
    } else if (type === 'dressing') {
        const zoneList = (typeof GAME_CONFIG !== 'undefined') ? (GAME_CONFIG.mappedZones || []) : mappedZones;
        const completionZones = zoneList.filter(z => z.kind !== 'static' && z.label && z.label.includes('...'));
        if (completionZones.length > 0) {
            completionZones.forEach(z => {
                const completed = dressingCompletedText(z.label, z.word);
                answersHtml += `<li class="text-blue-800 border-b border-gray-50 py-2 text-lg font-black font-mont">${escapeMapperText(completed)}</li>`;
            });
        } else {
            items.forEach(it => {
                answersHtml += `<li class="text-blue-800 border-b border-gray-50 py-2 font-bold">${it}</li>`;
            });
        }
    } else if (type === 'rebus') {
        items.forEach(it => {
            let sentence = rebusData[it] || `{${it}}`;
            let solved = sentence.replace(/{([^}]+)}/g, '<span class="text-orange-500 font-bold">$1</span>');
            answersHtml += `<li class="text-blue-800 border-b border-gray-50 py-2 text-sm">${solved}</li>`;
        });
    } else {
        items.forEach(it => {
            answersHtml += `<li class="text-blue-800 border-b border-gray-50 py-2 font-bold">${it}</li>`;
        });
    }
    answersHtml += '</ul></div>';

    setTimeout(() => {
        const scoreBar = document.getElementById('score-bar');
        const scoreText = document.getElementById('score-text');
        if(scoreBar) scoreBar.style.width = scorePerc + '%';
        if(scoreText) scoreText.innerText = scorePerc + '%';
    }, 100);

    const imgHigh = (typeof GAME_CONFIG !== 'undefined') ? GAME_CONFIG.images['score_high'] : dbImg['score_high'];
    const imgLow = (typeof GAME_CONFIG !== 'undefined') ? GAME_CONFIG.images['score_low'] : dbImg['score_low'];
    const visualContainer = document.getElementById('visual-container');
    const scoreLevel = scorePerc >= 80 ? 'high' : (scorePerc >= 50 ? 'medium' : 'low');

    if (visualContainer) {
        // Le grafiche personalizzate restano prioritarie per risultato alto e basso.
        // Il livello intermedio usa sempre il nuovo fallback grafico del tool.
        if (scoreLevel === 'high' && imgHigh) {
            visualContainer.innerHTML = `<img src="${imgHigh}" class="score-custom-image" alt="">`;
        } else if (scoreLevel === 'low' && imgLow) {
            visualContainer.innerHTML = `<img src="${imgLow}" class="score-custom-image" alt="">`;
        } else {
            const text = scoreLevel === 'high' ? 'Bravo !' : (scoreLevel === 'medium' ? 'Bien joué !' : 'Essaie encore !');
            const sub = scoreLevel === 'high' ? 'Super travail !' : (scoreLevel === 'medium' ? 'Tu progresses !' : 'Tu peux y arriver !');
            const confetti = scoreLevel === 'high' ? `<span class="score-confetti c1"></span><span class="score-confetti c2"></span><span class="score-confetti c3"></span><span class="score-confetti c4"></span><span class="score-confetti c5"></span><span class="score-confetti c6"></span>` : '';
            visualContainer.innerHTML = `<div class="score-celebration score-${scoreLevel}">${confetti}<div class="score-rays"></div><div class="score-medal"><div class="score-star"></div></div><div class="score-message"><strong>${text}</strong><span>${sub}</span></div></div>`;
        }
    }

    if (scoreLevel === 'high') playSound('report_high');
    else if (scoreLevel === 'medium') playSound('report_medium');
    else playSound('report_low');
    document.getElementById('end-score').innerHTML = answersHtml;
}

function toggleSolutions() {
    const panel = document.getElementById('end-score');
    const end = document.getElementById('end-screen');
    if (!panel || !end) return;
    const show = panel.classList.contains('hidden');
    panel.classList.toggle('hidden', !show);
    end.classList.toggle('solutions-visible', show);
    if (show) requestAnimationFrame(() => { fitDominoSolutionText(panel); fitCrosswordSolution(); fitPairSolutions(); });
}

function checkCrossword(inputEl) {
    if (inputEl && inputEl.value.trim() !== '') {
        if (inputEl.value.toUpperCase() !== inputEl.dataset.ans) {
            errorTracker[0]++;
            playSound('global_ko');
            inputEl.classList.add('shake-error', 'text-red-500');
            setTimeout(() => {
                inputEl.classList.remove('shake-error', 'text-red-500');
                inputEl.value = '';
                inputEl.focus();
            }, 500);
        } else {
            inputEl.value = inputEl.dataset.ans;
            inputEl.classList.add('correct');
            inputEl.readOnly = true;
            playSound('drop');
            // Mantieni la direzione della parola attiva e salta eventuali incroci gia' compilati.
            focusNextCrosswordCell(inputEl);
        }
    }

    let allCorrect = true; let filledCount = 0; let inputs = document.querySelectorAll('#main-content input.cw-play-cell');
    inputs.forEach(inp => {
        if(inp.value.toUpperCase() !== inp.dataset.ans) { allCorrect = false; }
        if(inp.value.trim() !== '') filledCount++;
    });
    if(allCorrect && filledCount === inputs.length && inputs.length > 0) {
        playSound('global_ok');
        setTimeout(() => showEndScreen(), 1500);
    }
}

// Formatta soltanto le etichette delle soluzioni di Anagramme.
// Non altera il dato originale, il trascinamento o i confini fra parole.
function formatAnagramSolutionLabel(parsed) {
    const determiner = String(parsed.determiner || '');
    const lexical = String(parsed.lexical || '');
    const separator = determiner && !/[\u0027\u2019]$/.test(determiner) ? ' ' : '';
    return (determiner + separator + lexical)
        .replace(/\s*(['’])\s*/g, '$1')
        .replace(/\s+/g, ' ')
        .trim();
}

// ANAGRAMME: parsing isolato. Permette dati come "La poule", "Le cheval", "L\'ours".
// Il determinante resta gia' visibile; il bambino riordina solo le lettere del nome.
function parseAnagramItem(rawItem) {
    const raw = String(rawItem || '').trim();
    let determiner = '';
    let lexical = raw;

    const apostropheMatch = raw.match(/^(l['’])\s*(.+)$/i);
    const spacedMatch = raw.match(/^(le|la|les|un|une|des)\s+(.+)$/i);
    const match = apostropheMatch || spacedMatch;
    if (match) {
        determiner = match[1];
        lexical = match[2].trim();
    }

    // Conserva i confini fra le parole, ma non crea tessere-spazio da trascinare.
    // Es. "table de nuit" -> 11 lettere, separatori dopo la 5a e la 7a.
    lexical = lexical.replace(/\s+/g, ' ').trim();
    const words = lexical.split(' ').filter(Boolean);
    const wordBreaks = [];
    let letterCount = 0;
    words.slice(0, -1).forEach(part => {
        letterCount += Array.from(part).length;
        wordBreaks.push(letterCount);
    });

    return {
        raw,
        determiner,
        lexical,
        answer: words.join(''),
        words,
        wordBreaks
    };
}

// Mescola ogni parola separatamente; se possibile non partire dalla soluzione.
function shuffleAnagramWord(word) {
    const letters = Array.from(word);
    for (let i = letters.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [letters[i], letters[j]] = [letters[j], letters[i]];
    }
    if (letters.join('') === word && new Set(letters).size > 1) {
        const j = letters.findIndex(l => l !== letters[0]);
        [letters[0], letters[j]] = [letters[j], letters[0]];
    }
    return letters;
}

function getAnagramImage(key) {
    return (typeof GAME_CONFIG !== 'undefined') ? GAME_CONFIG.images[key] : dbImg[key];
}

function formatSentenceOrderingText(rawItem) {
    let text = String(rawItem || '')
        .split('/')
        .map(part => part.trim())
        .filter(Boolean)
        .join(' ')
        .replace(/\s+([,.;:!?…])/g, '$1')
        .replace(/(['’])\s+/g, '$1')
        .replace(/\s{2,}/g, ' ')
        .trim();

    if (text && !/[.!?…:;]$/.test(text)) text += '.';
    return text;
}

function renderSolvedSentence(target, rawItem) {
    const solved = document.createElement('div');
    solved.className = 'sentence-ordering-solved';
    solved.textContent = formatSentenceOrderingText(rawItem);
    target.innerHTML = '';
    target.appendChild(solved);
    target.classList.add('sentence-ordering-target-solved');
}

function areAllStepsCompleted() {
    const itemsArr = getCurrentItems();
    return itemsArr.length > 0 && itemsArr.every((_, i) => status[i] === 'completed');
}

function continueSentenceOrdering() {
    if (areAllStepsCompleted()) {
        showEndScreen();
        return;
    }

    const itemsArr = getCurrentItems();
    let nextIdx = -1;

    // Prima prova a proseguire in ordine dal punto corrente.
    for (let i = curStep + 1; i < itemsArr.length; i++) {
        if (status[i] !== 'completed') { nextIdx = i; break; }
    }
    // Se gli step successivi sono gia' completati, torna al primo rimasto incompleto.
    if (nextIdx === -1) {
        for (let i = 0; i < curStep; i++) {
            if (status[i] !== 'completed') { nextIdx = i; break; }
        }
    }

    if (nextIdx >= 0) loadStep(nextIdx);
}

function checkOrder(mode) {
    const target = document.getElementById('target');
    const targetWord = items[curStep];
    let isCorrect = false;

    if (mode === 'anagramme') {
        const parsed = parseAnagramItem(targetWord);
        const current = Array.from(target.querySelectorAll('.letter-tile')).map(el=>el.getAttribute('data-letter')).join('');
        isCorrect = (current.toLowerCase() === parsed.answer.toLowerCase());
    } else if (mode === 'sentence_ordering') {
        const expectedStr = targetWord.split('/').map(c=>c.trim()).join('');
        const currentStr = Array.from(target.children).map(el=>el.getAttribute('data-chunk')).join('');
        isCorrect = (currentStr === expectedStr);
    }

    if (isCorrect) {
        if (mode === 'sentence_ordering') {
            renderSolvedSentence(target, targetWord);
        } else {
            // Il risultato e' testo vero, con gli spazi originali fra le parole.
            const parsed = parseAnagramItem(targetWord);
            const solvedText = document.createElement('div');
            solvedText.className = 'anagram-solved-text';
            solvedText.textContent = parsed.lexical;
            target.replaceChildren(solvedText);
        }
        target.style.border = "none"; target.style.background = "transparent";
        if (mode === 'anagramme') target.classList.add('anagram-target-solved');
        document.getElementById('check-btn').classList.add('hidden');
        validate(true);
        if (mode === 'sentence_ordering') {
            const targetWrap = target.parentElement;
            if (targetWrap && !document.getElementById('sentence-next-btn')) {
                targetWrap.insertAdjacentHTML('beforeend', `
                    <button id="sentence-next-btn" onclick="continueSentenceOrdering()" class="mt-1 bg-blue-600 hover:bg-blue-700 text-white font-black py-3 px-8 rounded-full shadow-md transition transform hover:scale-105 font-mont uppercase">Continuer</button>
                `);
            }
        }
    } else {
        playSound('global_ko');
        target.classList.add('shake-error', 'border-red-500');
        setTimeout(() => target.classList.remove('shake-error', 'border-red-500'), 500);
        validate(false);
    }
}


function phraseMultiExpected(data){ return (data.items||[]).flatMap(it=>{phraseEnsureMulti(it); return it.answers||[];}).map(x=>String(x||'').trim()).filter(Boolean); }
// Una risposta corretta e' definitiva: non e' possibile rimuoverla o sostituirla.
function phraseMultiSetTargetVisual(target, value, src){
    if (target.dataset.done === '1') return false;
    target.innerHTML = src
        ? `<img src="${phraseSafe(src)}" alt="${phraseSafe(value)}" class="phrase-multi-drop-img">`
        : `<span class="phrase-multi-drop-label">${phraseSafe(value)}</span>`;
    target.dataset.value = value;
    target.dataset.done = '1';
    target.setAttribute('aria-label', `Réponse correcte : ${value}`);
    target.classList.add('phrase-rebus-target-solved');
    return true;
}
function phraseMultiNormalize(value){ return String(value || '').trim().toLocaleLowerCase('fr'); }
let phraseMultiFinishTimer = null;
function phraseMultiHandleChoice(target, value, src, data){
    if (!target || target.dataset.done === '1') return false;
    if (phraseMultiNormalize(value) !== phraseMultiNormalize(target.dataset.answer)) {
        playSound('global_ko');
        target.classList.add('shake-error');
        setTimeout(()=>target.classList.remove('shake-error'),450);
        if (errorTracker.length) errorTracker[0] = (errorTracker[0] || 0) + 1;
        return false;
    }
    phraseMultiSetTargetVisual(target, value, src);
    playSound('global_ok');
    phraseCheckMultiComplete(data);
    return true;
}
function setupPhraseMultiDnD(data){
    const pool=document.getElementById('pool'); if(!pool)return;
    createSortable(pool,{group:{name:'phrase-multi',pull:'clone',put:false},sort:false,animation:150,onStart:()=>playSound('drag')});
    document.querySelectorAll('.phrase-multi-target').forEach(t=>{
        createSortable(t,{
            group:{name:'phrase-multi',put:()=>t.dataset.done !== '1'},
            sort:false,animation:150,
            onAdd:e=>{
                const el=e.item;
                const value=el.dataset.value||'';
                const src=el.dataset.src||el.querySelector('img')?.src||'';
                // Rimuove solo il clone trascinato; la risposta corretta e' resa permanente.
                try{el.remove()}catch(_){}
                phraseMultiHandleChoice(t,value,src,data);
            }
        });
    });
    pool.querySelectorAll('.phrase-rebus-choice').forEach(el=>el.addEventListener('click',()=>{
        const empty=[...document.querySelectorAll('.phrase-multi-target')].find(t=>t.dataset.done!=='1');
        if(!empty)return;
        phraseMultiHandleChoice(empty,el.dataset.value||'',el.dataset.src||el.querySelector('img')?.src||'',data);
    }));
}
function phraseCheckMultiComplete(data){
    const targets=[...document.querySelectorAll('.phrase-multi-target')];
    if(!targets.length || !targets.every(t=>t.dataset.done==='1') || status[0]==='completed') return;
    status[0]='completed';
    renderNav();
    if(isPlayerMode()&&window.BSMART_SCORM)window.BSMART_SCORM.saveState({level:curLvl,step:0,status,errorTracker});
    // L'ultima tessera conclude l'esercizio: nessun pulsante di verifica o conferma.
    const completedLevel=curLvl;
    clearTimeout(phraseMultiFinishTimer);
    phraseMultiFinishTimer=setTimeout(()=>{
        phraseMultiFinishTimer=null;
        if(curLvl===completedLevel && getCurrentType()==='phrase_rebus' && getPhraseLevelData().layout==='multi' && status[0]==='completed') showEndScreen();
    },450);
}
function renderPhraseMulti(data,stage,pool){
    data.multiAudioKey=data.multiAudioKey||phraseMultiAudioKey(curLvl);
    const rows=phraseMultiRows(data,curLvl).map(row=>{
        let k=0;
        const parts=phraseSafe(row.sentence).split('...');
        let html='';
        parts.forEach((part,i)=>{
            html+=part;
            if(i<parts.length-1){
                const answer=String(row.answers[k++]||'').trim();
                html+=`<span class="phrase-rebus-target phrase-multi-target" data-answer="${phraseSafe(answer)}" aria-label="Zone de réponse"></span>`;
            }
        });
        return `<div class="phrase-multi-row ${phraseRowAudioMode(data,row.key)!=='none'?'phrase-multi-audio-row':''}">${phraseRowAudioMode(data,row.key)!=='none'?`<button type="button" class="phrase-row-audio-btn" data-phrase-row-audio="${phraseSafe(row.key)}" data-audio-label="l’item ${phraseSafe(row.label)}" aria-label="Écouter l’item ${phraseSafe(row.label)}" aria-pressed="false" onclick="playPhraseRowAudio(this.dataset.phraseRowAudio)"><span class="phrase-audio-icon" aria-hidden="true">▶</span></button>`:''}<div class="phrase-multi-row-text">${html}</div></div>`;
    }).join('');
    const audioControls=`<div class="phrase-multi-audio-controls"><button id="phrase-multi-audio-main" type="button" onclick="togglePhraseMultiAudio()" class="phrase-rebus-audio-btn phrase-multi-audio-main" aria-label="Écouter" title="Écouter"><span class="phrase-audio-icon">▶</span><span>ÉCOUTE</span></button><button type="button" onclick="restartPhraseMultiAudio()" class="phrase-rebus-audio-restart" title="Recommencer depuis le début" aria-label="Recommencer depuis le début">↺</button></div>`;
    stage.innerHTML=`<div class="phrase-rebus-stage phrase-multi-stage"><div class="phrase-multi-sheet">${rows}</div></div>`;
    if (phraseShowFullAudio(data,curLvl)) stage.insertAdjacentHTML('beforebegin',audioControls);
    updatePhraseMultiAudioUI();
    const choices=(data.pool||[]).filter(c=>String(c.label||'').trim()&&phraseAsset(c.imageKey)).map(c=>({value:String(c.label||'').trim(),src:phraseAsset(c.imageKey)})).sort(()=>Math.random()-.5);
    pool.innerHTML=choices.map(c=>`<button type="button" class="phrase-rebus-choice phrase-rebus-choice-image phrase-multi-visual-choice" data-value="${phraseSafe(c.value)}" data-src="${phraseSafe(c.src)}"><img src="${phraseSafe(c.src)}" alt="${phraseSafe(c.value)}" class="phrase-rebus-choice-img"></button>`).join('');
    if(!choices.length)pool.innerHTML='<p class="text-gray-400 text-sm font-bold">Carica i visual nel pool dal configuratore.</p>';
    if(status[0]==='completed'){
        document.querySelectorAll('.phrase-multi-target').forEach(t=>{
            const c=(data.pool||[]).find(x=>phraseMultiNormalize(x.label)===phraseMultiNormalize(t.dataset.answer));
            phraseMultiSetTargetVisual(t,t.dataset.answer||'',c?phraseAsset(c.imageKey):'');
        });
        // Se l'LMS ripristina una sessione completata, mostra il risultato senza richiedere un clic.
        setTimeout(()=>{if(status[0]==='completed' && getCurrentType()==='phrase_rebus' && getPhraseLevelData().layout==='multi')showEndScreen();},0);
    }else setupPhraseMultiDnD(data);
}

// Resize crossword cells to the actual game panel, including editor's Mobile preview.
function fitPhraseRebusToViewport() {
    const area=document.querySelector('.exercise-stage[data-activity-type="phrase_rebus"]');
    const main=document.getElementById('main-content');
    const pool=document.getElementById('pool');
    if(!area||!main||!pool||!main.querySelector('.phrase-rebus-stage'))return;
    const contentEl=main.querySelector('.phrase-rebus-stage');
    const multi=!!main.querySelector('.phrase-multi-stage');
    // Adjust real element dimensions, never zoom: drag-and-drop hitboxes remain correct.
    const sizes=multi?[100,92,84,76,68,62]:[116,104,94,84,74,66];
    const fonts=multi?[17,16,15,14,13,12]:[22,20,18,16,15,14];
    const instruction=area.querySelector('.exercise-instruction');
    const audio=area.querySelector('.phrase-multi-audio-controls, .activity-full-audio-controls');
    const available=Math.max(0,area.clientHeight-(instruction?.offsetHeight||0)-(audio?.offsetHeight||0)-30);
    area.style.overflowY='hidden';
    for(let i=0;i<sizes.length;i++){
        area.style.setProperty('--phrase-choice-w',sizes[i]+'px');
        area.style.setProperty('--phrase-choice-h',Math.round(sizes[i]*.86)+'px');
        area.style.setProperty('--phrase-img-w',Math.round(sizes[i]*.79)+'px');
        area.style.setProperty('--phrase-img-h',Math.round(sizes[i]*.58)+'px');
        area.style.setProperty('--phrase-font',fonts[i]+'px');
        area.style.setProperty('--phrase-gap',Math.max(3,10-i)+'px');
        area.style.setProperty('--phrase-drop-h',Math.max(34,52-i*4)+'px');
        area.style.setProperty('--phrase-drop-img-h',Math.max(28,48-i*3)+'px');
        area.style.setProperty('--phrase-single-main-h',Math.max(85,160-i*14)+'px');
        // Force layout measurement after CSS variables change.
        const contentHeight=contentEl?.getBoundingClientRect().height||0;
        const needed=pool.offsetHeight+contentHeight;
        if(needed<=available-8 && contentHeight<=main.clientHeight+2 && area.scrollHeight<=area.clientHeight+2)break;
    }
    const contentHeight=contentEl?.getBoundingClientRect().height||0;
    const required=pool.offsetHeight+contentHeight;
    area.style.overflowY=(required>available+2 || contentHeight>main.clientHeight+2 || area.scrollHeight>area.clientHeight+2)?'auto':'hidden';
}
let phraseFitScheduled=false;
function schedulePhraseFit() {
    if(phraseFitScheduled)return;
    phraseFitScheduled=true;
    requestAnimationFrame(()=>{phraseFitScheduled=false;fitPhraseRebusToViewport();});
}
let cwCluesPage=0;
let cwCluesPages=[];
function updateCrosswordCluesPagination() {
    const panel=document.querySelector('#main-content .cw-clues-panel');
    if(!panel)return;
    const clues=Array.from(panel.querySelectorAll('.cw-clue'));
    const nav=panel.querySelector('.cw-clues-nav');
    const title=panel.querySelector('h3');
    clues.forEach(el=>el.style.removeProperty('display'));
    // Fit entire clues, or paginate them without introducing a scrollbar.
    const room=Math.max(90,panel.clientHeight-(title?.offsetHeight||0)-(nav?.offsetHeight||0)-32);
    const gap=6;
    let pages=[],page=[],height=0;
    clues.forEach(el=>{
        const needed=el.offsetHeight+gap;
        if(page.length && height+needed>room){pages.push(page);page=[];height=0;}
        page.push(el);height+=needed;
    });
    if(page.length)pages.push(page);
    cwCluesPages=pages;
    cwCluesPage=Math.min(cwCluesPage,Math.max(0,pages.length-1));
    clues.forEach(el=>el.style.display='none');
    (pages[cwCluesPage]||[]).forEach(el=>el.style.removeProperty('display'));
    if(nav){nav.style.display=pages.length>1?'flex':'none';
      const counter=nav.querySelector('.cw-clues-counter');
      if(counter)counter.textContent=`${cwCluesPage+1} / ${pages.length}`;
      const buttons=nav.querySelectorAll('button');
      if(buttons[0])buttons[0].disabled=cwCluesPage===0;
      if(buttons[1])buttons[1].disabled=cwCluesPage>=pages.length-1;
    }
}
function changeCrosswordCluePage(direction) {
    cwCluesPage=Math.max(0,Math.min(cwCluesPages.length-1,cwCluesPage+direction));
    updateCrosswordCluesPagination();
}
function toggleCrosswordClues() {
    const layout=document.querySelector('#main-content .cw-play-layout');
    if(!layout)return;
    const expanded=layout.classList.toggle('cw-clues-open');
    layout.querySelector('.cw-clues-toggle')?.setAttribute('aria-expanded',String(expanded));
    if(expanded)requestAnimationFrame(updateCrosswordCluesPagination);
}
function updateCrosswordGridSize() {
    const grid=document.querySelector('#main-content .cw-play-grid');
    const stage=document.getElementById('main-content');
    if(!grid||!stage)return;
    const cols=Number(grid.style.getPropertyValue('--cw-cols'))||1;
    const rows=Number(grid.style.getPropertyValue('--cw-rows'))||1;
    const layout=grid.closest('.cw-play-layout');
    const board=grid.closest('.cw-play-board');
    if(!board||!layout)return;
    const wide=stage.clientWidth>=840 && layout.classList.contains('cw-with-clues');
    layout.classList.toggle('cw-side-clues',wide);
    const gap=stage.clientWidth<520?2:3;
    const pad=stage.clientWidth<520?5:9;
    const label=board.querySelector('.cw-verb-label');
    const toggle=board.querySelector('.cw-clues-toggle');
    const extra=(label?.offsetHeight||0)+(toggle&&getComputedStyle(toggle).display!=='none'?toggle.offsetHeight:0)+20;
    const width=Math.max(150,board.clientWidth-2*pad-24);
    const height=Math.max(150,stage.clientHeight-extra-2*pad-8);
    const maxW=Math.floor((width-gap*(cols-1))/cols);
    const maxH=Math.floor((height-gap*(rows-1))/rows);
    const size=Math.max(17,Math.min(52,maxW,maxH));
    grid.style.setProperty('--cw-cell-size',size+'px');
    grid.style.setProperty('--cw-gap',gap+'px');
    grid.style.setProperty('--cw-padding',pad+'px');
    requestAnimationFrame(updateCrosswordCluesPagination);
}

function loadStep(idx) {
    clearTimeout(lotoAdvanceTimer);lotoAdvanceTimer=null;
    lotoLayoutObserver?.disconnect();lotoLayoutObserver=null;
    clearTimeout(phraseMultiFinishTimer);
    phraseMultiFinishTimer = null;
    phraseStopMultiPlayback();
    stopDressingAudio();
    if(hourraAudio) { try{hourraAudio.pause();hourraAudio.currentTime=0;}catch(_){}hourraAudio=null; }
    destroyActiveSortables();
    curStep = idx; renderNav();
    refreshActivityAudioPanels();
    if (isPlayerMode() && window.BSMART_SCORM) {
        window.BSMART_SCORM.saveState({ level: curLvl, step: curStep, status: status, errorTracker: errorTracker, ...((lotoIsEasy()||getCurrentType()==='hourra_memory')?{hourraBoard:hourraBoardState}:{}) });
    }
    const stage = document.getElementById('main-content'); const pool = document.getElementById('pool');
    const type = getCurrentType();
    // All activities now share the same responsive player width.
    const exportedPlayer = stage.closest('.exercise-player');
    if (exportedPlayer) exportedPlayer.classList.remove('domino-player');
    
    const resConsigne = document.getElementById('res-consigne');
    if (isPlayerMode()) {
        if (resConsigne) resConsigne.innerText = GAME_CONFIG.levels?.[curLvl]?.consigne || '';
    } else {
        const conInput = document.getElementById(curLvl === 'facile' ? 'con-f' : 'con-d');
        if (resConsigne && conInput) resConsigne.innerText = conInput.value.trim() !== '' ? conInput.value : conInput.placeholder;
    }
    
    if(resConsigne)resConsigne.style.fontSize=type==='quiz_simple'?`min(${timelineSize(hourraLevelData().instructionSize,20)}px, 5vw)`:'';
    // Restore the pool to its permanent position BEFORE clearing the stage.
    // In Domino the pool is temporarily moved inside the stage; clearing first
    // detached it from the document and made the board and side tiles disappear.
    if (pool.closest('.domino-side-layout') || pool.parentElement !== stage.parentElement) {
        stage.parentElement.insertBefore(pool, stage.nextSibling);
    }
    // Remove audio controls from a previous Phrase-rebus render before rebuilding.
    document.querySelectorAll('.phrase-multi-audio-controls, .activity-full-audio-controls').forEach(el => el.remove());
    stage.innerHTML = '';
    pool.innerHTML = '';
    stage.classList.remove('domino-stage');
    const exerciseArea=stage.closest('.exercise-stage');
    if(exerciseArea){exerciseArea.dataset.activityType=type;exerciseArea.style.removeProperty('overflow-y');}
    pool.classList.remove('domino-pool', 'dressing-pool-complete');
    pool.style.removeProperty('--domino-scale');
    stage.classList.remove('hourra-stage');
    const fullAudio=activityAudioFull();
    if(type!=='dressing' && !(type==='phrase_rebus' && getPhraseLevelData().layout==='multi')) {
        const button=activityAudioButton(fullAudio);
        if(button)stage.insertAdjacentHTML('beforebegin',`<div class="activity-full-audio-controls">${button}</div>`);
    }
    if(hourraIsType(type)) { hourraRenderStep(stage,pool); return; }
   if(type === 'crossword') {
        cwActiveEntryKey = '';
        if(cwData.length === 0) { stage.innerHTML = "<p class='text-gray-400'>Usa il Costruttore Cruciverba (🧩).</p>"; return; }
        let labelHtml = cwVerbLabel ? `<div class="cw-verb-label">${escapeMapperText(cwVerbLabel)}</div>` : '';
        const options = getCWDisplayOptions();
        const dims = getCWGridDimensions();
        let gridHtml = `<div class="grid gap-1 p-6 bg-white rounded-2xl shadow-sm border border-gray-200 cw-play-grid" style="--cw-cols:${dims.cols}; --cw-rows:${dims.rows}; grid-template-columns:repeat(${dims.cols}, var(--cw-cell-size, 40px));">`;
        for(let y=0; y<dims.rows; y++) {
            for(let x=0; x<dims.cols; x++) {
                let cell = cwData.find(c => c.x === x && c.y === y);
                if(cell) {
                    gridHtml += `<div class="cw-play-wrapper">${getCWPronounHtml(x,y,options)}${getCWNumberHtml(cell,options)}<input id="cw-${x}-${y}" type="text" maxlength="1" class="cw-play-cell font-mont" data-x="${x}" data-y="${y}" data-ans="${cell.char}" onfocus="activateCrosswordCell(this)" onclick="handleCrosswordCellClick(this)" oninput="checkCrossword(this)"></div>`;
                } else gridHtml += `<div class="w-10 h-10"></div>`;
            }
        }
        gridHtml += '</div>';
        const visibleClues=getCWVisibleClues(options);
        const hasClues=visibleClues.length>0;
        let cluesHtml=hasClues?`<aside id="cw-clues-panel" class="cw-clues-panel" aria-label="Définitions"><h3>Définitions</h3><div class="cw-clues-list">`+
            visibleClues.map(c=>getCWClueHtml(c,options)).join('')+`</div><div class="cw-clues-nav"><button type="button" onclick="changeCrosswordCluePage(-1)" aria-label="Définitions précédentes">‹</button><span class="cw-clues-counter"></span><button type="button" onclick="changeCrosswordCluePage(1)" aria-label="Définitions suivantes">›</button></div></aside>`:'';
        stage.innerHTML=`<div class="cw-play-layout${hasClues?' cw-with-clues':''}"><div class="cw-play-board">${labelHtml}${hasClues?'<button type="button" class="cw-clues-toggle" onclick="toggleCrosswordClues()" aria-expanded="false">Définitions ▾</button>':''}${gridHtml}</div>${cluesHtml}</div>`;
        cwCluesPage=0;
        requestAnimationFrame(updateCrosswordGridSize);
        document.getElementById('nav-step').innerHTML = '';
        setTimeout(() => { const first = stage.querySelector('.cw-play-cell'); if (first) first.focus(); }, 0);
        return;
    }

    if(type === 'phrase_rebus') {
        const data = getPhraseLevelData();
        if(data.layout === 'multi') { renderPhraseMulti(data,stage,pool); document.getElementById('nav-step').innerHTML=''; schedulePhraseFit(); return; }
        const item = data.items?.[idx];
        if(!item) { stage.innerHTML = "<p class='text-gray-400'>Usa il Costruttore Phrase-rébus.</p>"; return; }
        const mainSrc = phraseAsset(item.mainImageKey);
        const mainClick = isPlayerMode() ? '' : ` onclick="pickImg('${item.mainImageKey}')"`;
        const mainHtml = mainSrc ? `<img src="${mainSrc}" alt="" class="phrase-rebus-main-img">` : '<div class="phrase-rebus-main-placeholder">📷<br>Visual principale</div>';
        const sentence = phraseSafe(item.sentence || '...');
        const parts = sentence.split('...');
        const sentenceHtml = `${parts[0] || ''}<span id="phrase-target" class="phrase-rebus-target" aria-label="Zone de réponse"></span>${parts.slice(1).join('...') || ''}`;
        const audioBtn = activityAudioButton(activityAudioStep(), 'phrase-rebus-audio-btn');
        stage.innerHTML = `<div class="phrase-rebus-stage">${audioBtn}<div class="phrase-rebus-main"${mainClick}>${mainHtml}</div><div class="phrase-rebus-sentence">${sentenceHtml}</div><button id="phrase-continue-btn" type="button" onclick="continuePhraseRebus()" class="hidden phrase-rebus-continue">Continuer</button></div>`;
        let choices=[];
        if(data.mode === 'word') {
            choices=[item.answer, ...(item.distractors||[])].filter(v=>String(v||'').trim()).map(v=>({value:String(v).trim(),html:phraseSafe(v)}));
        } else {
            choices=(item.choices||[]).map(c=>{
                const value=String(c.label||'').trim();
                const src=c.imageKey ? phraseAsset(c.imageKey) : '';
                if(!value && !src) return null;
                const labelHtml=value ? `<span>${phraseSafe(value)}</span>` : '';
                return {
                    value,
                    hasImage:!!src,
                    html:src ? `<img src="${src}" alt="${phraseSafe(value)}" class="phrase-rebus-choice-img">${labelHtml}` : labelHtml
                };
            }).filter(Boolean);
        }
        choices.sort(()=>Math.random()-.5);
        pool.innerHTML=choices.map(c=>`<button type="button" class="phrase-rebus-choice ${data.mode==='image' && c.hasImage ? 'phrase-rebus-choice-image' : 'phrase-rebus-choice-text'}" data-value="${phraseSafe(c.value)}">${c.html}</button>`).join('');
        if(status[idx] === 'completed') {
            const expected=String(item.answer || item.choices?.find(c=>c.correct)?.label || '').trim();
            const fake=document.createElement('div'); fake.dataset.value=expected;
            if(data.mode==='image') { const cc=item.choices?.find(c=>c.correct)||item.choices?.[0]; const src=cc?phraseAsset(cc.imageKey):''; if(src) fake.innerHTML=`<img src="${src}">`; }
            solvePhraseRebus(item,fake);
        } else setupPhraseRebusDnD(item);
        schedulePhraseFit();
        return;
    }

    if(items.length === 0) return;
    const word = items[idx];

    const stepAudioHtml = activityAudioButton(activityAudioStep());

    if(type === 'autocollantes') {
        // AUTOCOLLANTES e' un unico step: tutte le basi del livello vengono mostrate
        // contemporaneamente e tutti gli sticker condividono un solo pool.
        curStep = 0;
        const levelData = (isPlayerMode() ? (GAME_CONFIG.autocollantesData?.[curLvl] || {}) : (autocollantesData[curLvl] || {}));
        const boardConfigs = items.map(boardKey=>({boardKey,cfg:levelData[boardKey]}));
        const missing = boardConfigs.filter(({cfg})=>!cfg || !cfg.baseImageKey || !cfg.sheetImageKey || !cfg.stickers?.length);
        const ready = boardConfigs.filter(({cfg})=>cfg && cfg.baseImageKey && cfg.sheetImageKey && cfg.stickers?.length);

        let boardsHtml = '<div class="auto-activity-all">';
        ready.forEach(({boardKey,cfg})=>{
            const baseSrc=autoImgSrc(cfg.baseImageKey);
            const zones=cfg.stickers.map((s,i)=>`<div id="auto-target-${autoSafeKey(boardKey)}-${s.id}" class="auto-drop-zone" data-board-key="${boardKey.replace(/"/g,'&quot;')}" data-sticker-id="${s.id}" style="left:${s.zone.x}%;top:${s.zone.y}%;width:${s.zone.w}%;height:${s.zone.h}%"><span>${i+1}</span></div>`).join('');
            boardsHtml += `<div class="auto-game-card"><div class="auto-game-board"><img src="${baseSrc}" draggable="false">${zones}</div></div>`;
        });
        boardsHtml += '</div>';
        stage.innerHTML = boardsHtml;

        const allStickers=[];
        ready.forEach(({boardKey,cfg})=>{
            const sheetSrc=autoImgSrc(cfg.sheetImageKey);
            cfg.stickers.forEach(s=>allStickers.push({boardKey,cfg,s,sheetSrc}));
        });
        allStickers.sort(()=>Math.random()-0.5);
        pool.innerHTML=allStickers.map(({boardKey,cfg,s,sheetSrc})=>{
            const ratio=((s.crop.w*(cfg.sheetWidth||1))/(s.crop.h*(cfg.sheetHeight||1))) || 1;
            return `<div class="auto-sticker-piece" data-board-key="${boardKey.replace(/"/g,'&quot;')}" data-sticker-id="${s.id}" style="aspect-ratio:${ratio};">${autoCropSvg(sheetSrc,s.crop,cfg,'preview')}</div>`;
        }).join('');
        document.getElementById('nav-step').innerHTML='';
        setupAutocollantesBoard(ready);
    }
    else if(type === 'dressing') {
        const getImg = (key) => (typeof GAME_CONFIG !== 'undefined') ? GAME_CONFIG.images[key] : dbImg[key];
        const bgImage = getImg('mapper_bg');
        const bg = bgImage ? `<img src="${bgImage}" class="absolute inset-0 w-full h-full object-cover">` : `<div class="p-10 text-gray-400">Nessuno Sfondo</div>`;
        
        let zonesHtml = '';
        const zoneList = (typeof GAME_CONFIG !== 'undefined') ? GAME_CONFIG.mappedZones : mappedZones;
        
        zoneList.forEach(z => {
            if (z.kind === 'static') {
                const size = Math.max(12,Math.min(48,Number(z.fontSize)||22));
                zonesHtml += `<div class="mapper-static-display" style="left:${z.left};top:${z.top};width:${z.width};height:${z.height};--mapper-label-size:${size}"><span>${escapeMapperText(z.label||'')}</span></div>`;
                return;
            }
            const boxStyle = 'border-2 border-dashed border-orange-400 bg-orange-100/50 shadow-sm';
            const isInlineCompletion = !!(z.label && z.label.includes('...'));
            const inlineParts = isInlineCompletion ? dressingInlineParts(z.label, z.word) : null;
            const spacingClasses = inlineParts ?
                `${inlineParts.spaceBefore ? ' dressing-space-before' : ''}${inlineParts.spaceAfter ? ' dressing-space-after' : ''}` : '';
            let targetDiv = isInlineCompletion
                ? `<div id="target-${z.word}" data-expected="${z.word.replace(/"/g, '&quot;')}" class="dressing-inline-target${spacingClasses} rounded-md inline-flex items-center justify-center transition-all duration-300 ${boxStyle}"></div>`
                : `<div id="target-${z.word}" data-expected="${z.word.replace(/"/g, '&quot;')}" class="flex-grow h-full rounded-xl flex items-center justify-center transition-all duration-300 ${boxStyle}"></div>`;
            let labelHtml = '';
            let wrapperClass = 'dressing-map-zone absolute flex items-center gap-3';

            if (z.label) {
                if (isInlineCompletion) {
                    wrapperClass = 'dressing-map-zone dressing-map-inline absolute flex items-center gap-0';
                    labelHtml = `<span class="dressing-inline-text">${escapeMapperText(inlineParts.before)}</span>` +
                                targetDiv +
                                `<span class="dressing-inline-text">${escapeMapperText(inlineParts.after)}</span>`;
                } else {
                    labelHtml = `<span class="dressing-map-label font-black text-white drop-shadow-md whitespace-nowrap font-mont" style="text-shadow: 2px 2px 4px rgba(0,0,0,0.8);">${z.label.trim()}</span>` + targetDiv;
                }
            } else {
                labelHtml = targetDiv;
            }

            zonesHtml += `<div class="${wrapperClass}" style="left:${z.left}; top:${z.top}; width:${z.width}; height:${z.height}">${labelHtml}</div>`;
        });

        const reading = activityAudioResolved(activityAudioFull()).mode!=='none';
        const audioControls = reading ? `<div class="dressing-audio-controls"><button id="dressing-audio-main" type="button" onclick="playDressingFullAudio()" class="dressing-audio-main"><span class="dressing-audio-icon">▶</span> ÉCOUTE</button><button type="button" onclick="restartDressingFullAudio()" class="dressing-audio-restart" aria-label="Réécouter depuis le début" title="Réécouter depuis le début">↺</button></div>` : '';
        stage.insertAdjacentHTML('beforeend', `${audioControls}<div class="dressing-board relative w-full max-w-[900px] aspect-[9/5] bg-slate-50 border-4 border-gray-300 shadow-2xl rounded-2xl flex items-center justify-center overflow-hidden">${bg}${zonesHtml}</div><button id="dressing-verify-btn" type="button" onclick="verifyDressing()" class="dressing-verify-btn" hidden disabled>VÉRIFIER</button>`);
        scheduleDressingFit();
        
        const shuffled = [...items].sort(()=>Math.random()-0.5);
        pool.innerHTML = shuffled.map(it => {
            const stickerImg = getImg(it);
            if (stickerImg) { return `<div class="w-24 h-24 bg-white border-2 border-gray-200 rounded-xl shadow-md cursor-grab p-2 flex items-center justify-center transition-all hover:border-blue-400 shrink-0" data-word="${it.replace(/"/g, '&quot;')}" onclick="pickImg('${it.replace(/'/g, "\\'")}')"><img src="${stickerImg}" class="max-h-full object-contain pointer-events-none"></div>`; } 
            else { return `<div class="px-5 py-2.5 bg-orange-500 hover:bg-orange-600 text-white font-bold text-xl rounded-xl shadow-md cursor-grab transition-all flex items-center justify-center min-w-[100px] shrink-0 font-source uppercase" data-word="${it.replace(/"/g, '&quot;')}" onclick="pickImg('${it.replace(/'/g, "\\'")}')">${it}</div>`; }
        }).join('');
        document.getElementById('nav-step').innerHTML = ''; setupSortable('dressing', null);
    }
    else if(type === 'domino') {
        const getImg = (key) => (typeof GAME_CONFIG !== 'undefined') ? GAME_CONFIG.images[key] : dbImg[key];
        const dominoSettings = getDominoSettings();
        applyDominoTheme();
        let dominoScale = 1;

        // Serpentina APERTA: niente chiusura forzata verso la prima tessera.
        // Ogni nuova tessera viene posizionata a partire dal punto WORD della precedente
        // e dal punto IMAGE della successiva. In questo modo allineamento e connettore
        // usano esattamente la stessa geometria.
        function dominoTileSize(orientation, mobile = false, scale = dominoScale) {
            const base = mobile
                ? (orientation === 'h' ? {w:140, h:76} : {w:88, h:122})
                : (orientation === 'h' ? {w:205, h:94} : {w:108, h:140});
            return { w: base.w * scale, h: base.h * scale };
        }

        function dominoHalfCenter(orientation, flow, kind, mobile = false, scale = dominoScale) {
            let p;
            if (mobile) {
                if (orientation === 'h') {
                    p = flow === 'left' ? (kind === 'image' ? {x:37.8,y:0} : {x:-32.2,y:0}) : (kind === 'image' ? {x:-37.8,y:0} : {x:32.2,y:0});
                } else {
                    p = flow === 'up' ? (kind === 'image' ? {x:0,y:28.06} : {x:0,y:-32.94}) : (kind === 'image' ? {x:0,y:-28.06} : {x:0,y:32.94});
                }
            } else if (orientation === 'h') {
                p = flow === 'left' ? (kind === 'image' ? {x:53.3,y:0} : {x:-49.2,y:0}) : (kind === 'image' ? {x:-53.3,y:0} : {x:49.2,y:0});
            } else {
                p = flow === 'up' ? (kind === 'image' ? {x:0,y:31.5} : {x:0,y:-38.5}) : (kind === 'image' ? {x:0,y:-31.5} : {x:0,y:38.5});
            }
            return { x:p.x * scale, y:p.y * scale };
        }

        function portOffset(tile, kind, direction, mobile=false, scale=dominoScale) {
            const sz = dominoTileSize(tile.o, mobile, scale);
            const hc = dominoHalfCenter(tile.o, tile.flow, kind, mobile, scale);
            if (direction === 'right') return {x: sz.w/2, y: hc.y};
            if (direction === 'left')  return {x:-sz.w/2, y: hc.y};
            if (direction === 'down')  return {x: hc.x, y: sz.h/2};
            return {x: hc.x, y:-sz.h/2};
        }

        function vecForDirection(direction, distance) {
            if (direction === 'right') return {x:distance,y:0};
            if (direction === 'left') return {x:-distance,y:0};
            if (direction === 'down') return {x:0,y:distance};
            return {x:0,y:-distance};
        }

        function oppositeDirection(dir) {
            return {right:'left',left:'right',down:'up',up:'down'}[dir];
        }

        // Pattern adattivo: riga -> discesa -> riga inversa -> discesa -> ...
        // La lunghezza delle righe dipende dallo spazio disponibile: piu' colonne su desktop,
        // meno colonne su mobile. Questo riduce lo sviluppo verticale della catena.
        function buildDominoOpenSnake(count, mobile=false, scale=dominoScale, horizontalRun=null, verticalRun=null) {
            if (!count) return {path:[], positions:[], width:1, height:1};
            horizontalRun = horizontalRun || (mobile ? 2 : 4);
            verticalRun = verticalRun || (mobile ? 1 : 1);
            const gap = (mobile ? 12 : 16) * scale;
            const pad = (mobile ? 10 : 18) * scale;
            const path = [];
            const positions = [];

            let horizontalFlow = 'right';
            let phase = 'horizontal';
            let phaseRemaining = horizontalRun;

            for (let i=0; i<count; i++) {
                let flow, o;
                if (phase === 'horizontal') {
                    flow = horizontalFlow;
                    o = 'h';
                } else {
                    flow = 'down';
                    o = 'v';
                }

                let entryDir = null;
                if (i > 0) {
                    const prev = path[i-1];
                    if (prev.o === 'h' && o === 'v') entryDir = 'down';
                    else if (prev.o === 'v' && o === 'h') entryDir = 'down';
                    else entryDir = flow;
                }
                path.push({o, flow, entryDir});

                if (i === 0) {
                    const sz = dominoTileSize(o,mobile,scale);
                    positions.push({x:pad+sz.w/2, y:pad+sz.h/2});
                } else {
                    const prev = path[i-1];
                    const prevPos = positions[i-1];
                    const dir = entryDir;
                    const prevPort = portOffset(prev,'word',dir,mobile,scale);
                    const currPort = portOffset(path[i],'image',oppositeDirection(dir),mobile,scale);
                    const dv = vecForDirection(dir,gap);
                    positions.push({
                        x: prevPos.x + prevPort.x + dv.x - currPort.x,
                        y: prevPos.y + prevPort.y + dv.y - currPort.y
                    });
                }

                phaseRemaining--;
                if (phaseRemaining === 0 && i < count-1) {
                    if (phase === 'horizontal') {
                        phase = 'vertical';
                        phaseRemaining = verticalRun;
                    } else {
                        phase = 'horizontal';
                        horizontalFlow = horizontalFlow === 'right' ? 'left' : 'right';
                        phaseRemaining = horizontalRun;
                    }
                }
            }

            let minX=Infinity,minY=Infinity,maxX=-Infinity,maxY=-Infinity;
            path.forEach((tile,i)=>{
                const sz=dominoTileSize(tile.o,mobile,scale), c=positions[i];
                minX=Math.min(minX,c.x-sz.w/2); minY=Math.min(minY,c.y-sz.h/2);
                maxX=Math.max(maxX,c.x+sz.w/2); maxY=Math.max(maxY,c.y+sz.h/2);
            });
            const shiftX=pad-minX, shiftY=pad-minY;
            const shifted=positions.map(c=>({x:c.x+shiftX,y:c.y+shiftY}));
            return {path,positions:shifted,width:Math.ceil(maxX-minX+pad*2),height:Math.ceil(maxY-minY+pad*2)};
        }

        const dominoTileCount = items.length + 1; // starter + collegamenti + tessera finale
        // Misura il VERO contenitore che ospitera' il gioco, anche dentro un iframe LMS.
        // Non legare la scala al numero di tessere del pool: i due lati utilizzano
        // dimensioni proprie e non devono rimpicciolire il percorso centrale.
        const stageWidth = Math.max(260, Math.floor(stage.getBoundingClientRect().width || stage.clientWidth || 800));
        const gameArea = stage.closest('.exercise-stage');
        const gameRect = stage.getBoundingClientRect();
        const stageMeasuredHeight = Math.floor(gameRect.height);
        const fallbackHeight = Math.floor((gameArea?.clientHeight || window.innerHeight || 760)
            - (gameArea?.querySelector('.exercise-instruction')?.offsetHeight || 0) - 32);
        const availableHeight = Math.max(240, stageMeasuredHeight > 180 ? stageMeasuredHeight - 10 : fallbackHeight);
        const mobileNow = stageWidth <= 700;
        const lateral = stageWidth >= 850;
        const lateralGap = lateral ? 12 : 0;
        // 14-18% per lato, ma mai lasciare colonne larghissime vuote.
        const sideColumnWidth = lateral ? Math.max(145, Math.min(195, Math.round(stageWidth * .175))) : 0;
        const centerBudgetW = lateral ? stageWidth - 2 * sideColumnWidth - 2 * lateralGap : stageWidth - 12;
        const centerBudgetH = Math.max(240, availableHeight - (lateral ? 6 : 0));
        const sideTileHeight = lateral ? Math.max(72, Math.min(96, Math.round(availableHeight / Math.max(5, Math.ceil(dominoTileCount / 2)) - 8))) : 0;
        const minReadable = mobileNow ? .76 : .84;
        const maxScale = dominoSettings.autoFit ? 1.85 : 1;
        let bestRun = mobileNow ? 1 : 3;
        let bestScale = minReadable;
        let bestScore = -Infinity;
        const maxRun = Math.min(dominoTileCount, mobileNow ? 3 : 6);
        for (let run=(mobileNow ? 1 : 2); run<=maxRun; run++) {
            const base = buildDominoOpenSnake(dominoTileCount, mobileNow, 1, run, 1);
            const fitScale = Math.min(maxScale, centerBudgetW / base.width, centerBudgetH / base.height);
            // La leggibilita' prevale sul vincolo "no scroll" su schermi piccoli.
            const candidate = Math.max(minReadable, fitScale);
            const fitsWidth = base.width * minReadable <= centerBudgetW;
            const fit = fitScale >= minReadable;
            const score = (fit ? 200 : 0) + (fitsWidth ? 100 : 0) + Math.min(fitScale, maxScale)
                + (base.width * Math.min(fitScale, maxScale) / centerBudgetW) * .03;
            if (score > bestScore) { bestScore=score; bestRun=run; bestScale=candidate; }
        }
        dominoScale = bestScale;
        const desktopRun = mobileNow ? 3 : bestRun;
        const mobileRun = mobileNow ? bestRun : 2;
        // Le tessere nel pool hanno una dimensione indipendente dalla scala
        // della serpentina; altrimenti diventano minuscole sulle colonne laterali.
        const poolTileWidth = lateral ? sideColumnWidth - 12 : Math.min(190, Math.max(128, Math.round(stageWidth * .39)));
        const poolTileHeight = lateral ? sideTileHeight : Math.max(68, Math.min(90, Math.round(poolTileWidth * .49)));
        const poolFontSize = Math.max(11, Math.min(16, Math.round(poolTileWidth / 11)));
        // Una tessera destinata a una casella verticale e' gia' verticale nel pool.
        // Manteniamo proporzioni leggibili anche nelle colonne laterali.
        const poolVerticalWidth = Math.min(poolTileWidth, Math.round(poolTileHeight * 1.12));
        const poolVerticalHeight = Math.round(poolVerticalWidth * (mobileNow ? 122 / 88 : 140 / 108));
        const desktopCircuit = buildDominoOpenSnake(dominoTileCount, false, dominoScale, desktopRun, 1);
        const mobileCircuit = buildDominoOpenSnake(dominoTileCount, true, dominoScale, mobileRun, 1);
        const desktopPath = desktopCircuit.path;
        const mobilePath = mobileCircuit.path;
        const desktopGeo = {positions:desktopCircuit.positions,width:desktopCircuit.width,height:desktopCircuit.height};
        const mobileGeo = {positions:mobileCircuit.positions,width:mobileCircuit.width,height:mobileCircuit.height};
        const desktopFlows = desktopPath.map(p=>p.flow);
        const mobileFlows = mobilePath.map(p=>p.flow);

        function absolutePort(path, geo, index, kind, direction, mobile=false) {
            const off=portOffset(path[index],kind,direction,mobile);
            const c=geo.positions[index];
            return {x:c.x+off.x,y:c.y+off.y};
        }

        function buildConnectorSvg(path, geo, mobile=false) {
            if (path.length<2) return '';
            const klass=mobile ? 'domino-connectors domino-connectors-mobile' : 'domino-connectors domino-connectors-desktop';
            const segments=[];
            for (let i=0;i<path.length-1;i++) {
                const dir=path[i+1].entryDir;
                const a=absolutePort(path,geo,i,'word',dir,mobile);
                const b=absolutePort(path,geo,i+1,'image',oppositeDirection(dir),mobile);
                segments.push(`<polyline points="${a.x.toFixed(1)},${a.y.toFixed(1)} ${b.x.toFixed(1)},${b.y.toFixed(1)}" />`);
            }
            return `<svg class="${klass}" viewBox="0 0 ${geo.width} ${geo.height}" aria-hidden="true">${segments.join('')}</svg>`;
        }

        const desktopConnectorSvg = buildConnectorSvg(desktopPath, desktopGeo, false);
        const mobileConnectorSvg = buildConnectorSvg(mobilePath, mobileGeo, true);
        const dominoEffectiveFont = Math.max(10, dominoSettings.fontSize * dominoScale);
        let dominoChainHtml = `<div class="domino-chain${mobileNow ? ' domino-mobile' : ''}" id="domino-board" style="--domino-scale:${dominoScale}; --domino-effective-font:${dominoEffectiveFont}px; --d-h-w:${205*dominoScale}px; --d-h-h:${94*dominoScale}px; --d-v-w:${108*dominoScale}px; --d-v-h:${140*dominoScale}px; --m-h-w:${140*dominoScale}px; --m-h-h:${76*dominoScale}px; --m-v-w:${88*dominoScale}px; --m-v-h:${122*dominoScale}px; --d-board-w:${desktopGeo.width}px; --d-board-h:${desktopGeo.height}px; --m-board-w:${mobileGeo.width}px; --m-board-h:${mobileGeo.height}px;">${desktopConnectorSvg}${mobileConnectorSvg}`;

        for (let i = 0; i < dominoTileCount; i++) {
            const d = desktopPath[i];
            const m = mobilePath[i];
            const dFlow = desktopFlows[i] || (d.o === 'v' ? 'down' : 'right');
            const mFlow = mobileFlows[i] || (m.o === 'v' ? 'down' : 'right');
            const ds = dominoTileSize(d.o, false), ms = dominoTileSize(m.o, true);
            const dp = desktopGeo.positions[i], mp = mobileGeo.positions[i];
            const slotClasses = `domino-slot orient-d-${d.o} orient-m-${m.o} flow-d-${dFlow} flow-m-${mFlow}`;
            const slotStyle = `--d-left:${(dp.x-ds.w/2).toFixed(1)}px; --d-top:${(dp.y-ds.h/2).toFixed(1)}px; --d-w:${ds.w}px; --d-h:${ds.h}px; --m-left:${(mp.x-ms.w/2).toFixed(1)}px; --m-top:${(mp.y-ms.h/2).toFixed(1)}px; --m-w:${ms.w}px; --m-h:${ms.h}px;`;

            if (i === 0) {
                // La catena e' lineare: il primo mezzo-domino e' un blocco START, non l'immagine dell'ultima parola.
                const w = items[0];
                dominoChainHtml += `<div class="${slotClasses}" style="${slotStyle}"><div class="domino-tile domino-starter cursor-default"><div class="tile-img domino-start-block" aria-label="Début"></div><div class="tile-text">${dominoLabelHtml(w)}</div></div></div>`;
            } else if (i === items.length) {
                // Ultima posizione: immagine dell'ultima parola + blocco END.
                dominoChainHtml += `<div class="${slotClasses}" style="${slotStyle}"><div id="target-__DOMINO_END__" class="drop-target" data-expected="__DOMINO_END__"></div></div>`;
            } else {
                const w = items[i];
                dominoChainHtml += `<div class="${slotClasses}" style="${slotStyle}"><div id="target-${w}" class="drop-target" data-expected="${w.replace(/"/g, '&quot;')}"></div></div>`;
            }
        }

        dominoChainHtml += `</div>`;
        stage.classList.add('domino-stage');
        stage.insertAdjacentHTML('beforeend', `<div class="domino-board-wrap w-full flex justify-center px-1 md:px-4">${dominoChainHtml}</div>`);
        pool.classList.add('domino-pool');
        pool.style.setProperty('--domino-scale', dominoScale);
        pool.style.setProperty('--domino-effective-font', `${poolFontSize}px`);
        pool.style.setProperty('--pool-domino-w', `${poolTileWidth}px`);
        pool.style.setProperty('--pool-domino-h', `${poolTileHeight}px`);
        pool.style.setProperty('--pool-domino-v-w', `${poolVerticalWidth}px`);
        pool.style.setProperty('--pool-domino-v-h', `${poolVerticalHeight}px`);

        // Nel pool ciascuna tessera conosce la propria posizione nella serpentina:
        // la disposizione immagine/testo e' corretta PRIMA del trascinamento.
        const activePath = mobileNow ? mobilePath : desktopPath;
        const poolEntries = items.slice(1).map((it, i) => ({kind:'word', word:it, imageKey:items[i], targetIndex:i + 1}));
        poolEntries.push({kind:'end', word:'__DOMINO_END__', imageKey:items[items.length - 1], targetIndex:items.length});
        poolEntries.sort(()=>Math.random()-0.5);
        pool.innerHTML = poolEntries.map((entry) => {
            const imgNeeded = entry.imageKey;
            const imgSrc = getImg(imgNeeded);
            const imgContent = imgSrc ? `<img src="${imgSrc}" class="object-contain w-full h-full pointer-events-none">` : `<span class="domino-img-placeholder">📷<br>${imgNeeded}</span>`;
            const imgClick = isPlayerMode() ? '' : ` onclick="pickImg('${imgNeeded.replace(/'/g, "\\'")}')"`;
            const destination = activePath[entry.targetIndex] || {o:'h', flow:'right'};
            const tileDirection = `data-domino-orientation="${destination.o}" data-domino-flow="${destination.flow}"`;
            if (entry.kind === 'end') {
                return `<div class="domino-tile domino-pool-tile domino-finish-tile shadow-lg hover:shadow-xl transition cursor-grab" data-word="__DOMINO_END__" ${tileDirection}><div class="tile-img"${imgClick}>${imgContent}</div><div class="tile-text domino-end-block" aria-label="Fin"></div></div>`;
            }
            return `<div class="domino-tile domino-pool-tile shadow-lg hover:shadow-xl transition cursor-grab" data-word="${entry.word.replace(/"/g, '&quot;')}" ${tileDirection}><div class="tile-img"${imgClick}>${imgContent}</div><div class="tile-text">${dominoLabelHtml(entry.word)}</div></div>`;
        }).join('');

        // Il pool rimane un unico contenitore Sortable: cambia solo la disposizione visiva.
        const boardWrap = stage.querySelector('.domino-board-wrap');
        if (boardWrap && pool.parentElement !== boardWrap.parentElement) {
            const layout = document.createElement('div');
            layout.className = 'domino-side-layout';
            layout.style.setProperty('--domino-center-width', `${Math.ceil(mobileNow ? mobileGeo.width : desktopGeo.width)}px`);
            layout.classList.toggle('domino-narrow', !lateral);
            boardWrap.parentNode.insertBefore(layout, boardWrap);
            layout.appendChild(boardWrap);
            layout.appendChild(pool);
        }
        document.getElementById('nav-step').innerHTML = '';
        requestAnimationFrame(() => {
            fitDominoTileText(document);
            // Le immagini possono cambiare di qualche pixel il layout; un secondo passaggio stabilizza le etichette.
            requestAnimationFrame(() => fitDominoTileText(document));
        });
        setupSortable('domino', null);
    }
    else if(type === 'anagramme') {
        // Consigne editoriale richiesta per l'Anagramme, usata solo se non e' stata compilata una consigne custom.
        const anagramDefaultConsigne = 'Regarde les dessins et mets les lettres dans le bon ordre.';
        if (resConsigne) {
            const configured = isPlayerMode()
                ? (GAME_CONFIG.levels?.[curLvl]?.consigne || '').trim()
                : (document.getElementById(curLvl === 'facile' ? 'con-f' : 'con-d')?.value || '').trim();
            if (!configured) resConsigne.innerText = anagramDefaultConsigne;
        }

        const parsed = parseAnagramItem(word);
        const shuffled = parsed.words.map(shuffleAnagramWord);
        const imgSrc = getAnagramImage(word);
        const imgContent = imgSrc ? `<img src="${imgSrc}" class="h-full w-full object-contain pointer-events-none">` : '📷 Foto';
        const imgClick = isPlayerMode() ? '' : ` onclick="pickImg('${word.replace(/'/g, "\\'")}')"`;
        const determinerHtml = parsed.determiner ? `<div class="anagram-determiner">${parsed.determiner}</div>` : '';

        stage.insertAdjacentHTML('beforeend', `<div class="anagram-play-layout flex flex-col items-center gap-6 w-full">
            <div class="anagram-play-image border-4 border-white rounded-2xl overflow-hidden bg-white shadow-lg flex justify-center items-center cursor-pointer"${imgClick}>${imgContent}</div>
            <div class="anagram-answer-wrap">
                ${determinerHtml}
                <div id="target" class="anagram-target">`
                    + shuffled.map((letters, i) => `<div class="anagram-word-group" role="group" aria-label="Mot ${i+1}">${letters.map(l => `<div class="letter-tile text-xl shadow-md cursor-grab" data-letter="${phraseSafe(l)}">${phraseSafe(l.toLowerCase())}</div>`).join('')}</div>`).join('') +
                `</div>
            </div>
            <button id="check-btn" onclick="checkOrder('anagramme')" class="bg-blue-500 hover:bg-blue-600 text-white font-bold py-3 px-8 rounded-full shadow-md transition transform hover:scale-105 font-mont uppercase">Vérifier</button>
        </div>`);
        pool.innerHTML = '';
        setupSortable('anagramme', parsed.answer);
    }
    else if(type === 'sentence_ordering') {
        const chunks = word.split('/').map(c => c.trim());
        const sentenceImg = (typeof GAME_CONFIG !== 'undefined') ? GAME_CONFIG.images?.[word] : dbImg[word];
        const imgContent = sentenceImg ? `<img src="${sentenceImg}" class="h-full w-full object-contain pointer-events-none">` : '📷 Foto';
        const shuffled = [...chunks].sort(()=>Math.random()-0.5);
        stage.insertAdjacentHTML('beforeend', `<div class="flex flex-col items-center gap-8 w-full"><div class="w-48 h-32 border-4 border-white rounded-2xl overflow-hidden bg-white shadow-lg flex justify-center items-center cursor-pointer" onclick="pickImg('${word.replace(/'/g, "\\'")}')">${imgContent}</div>
            <div id="target" class="flex flex-wrap gap-2 min-h-[60px] w-full max-w-3xl items-center justify-center p-4 bg-white rounded-xl shadow-inner border-2 border-gray-200">` 
                + shuffled.map(c => `<div class="px-4 py-2 bg-orange-500 text-white rounded-xl shadow-md cursor-grab font-bold text-lg font-source uppercase" data-chunk="${c.replace(/"/g, '&quot;')}">${c}</div>`).join('') + 
            `</div>
            <button id="check-btn" onclick="checkOrder('sentence_ordering')" class="bg-blue-500 hover:bg-blue-600 text-white font-bold py-3 px-8 rounded-full shadow-md transition transform hover:scale-105 font-mont uppercase">Vérifier</button>
        </div>`);
        pool.innerHTML = '';
        setupSortable('sentence_ordering', word);
    }
    else if(type === 'rebus') {
        const sentence = rebusData[word] || `{${word}}`;
        const text = sentence.replace(/{([^}]+)}/g, `<div id="target" class="rebus-gap overflow-hidden inline-flex items-center justify-center px-4 shadow-inner" data-ans="$1"></div>`);
        const rebusImg = (typeof GAME_CONFIG !== 'undefined') ? GAME_CONFIG.images?.[word] : dbImg[word];
        const imgContent = rebusImg ? `<img src="${rebusImg}" class="h-full w-full object-contain pointer-events-none">` : '<span class="text-[10px] text-gray-500 font-bold uppercase text-center">📷 Immagine<br>(Opzionale)</span>';
        stage.insertAdjacentHTML('beforeend', `<div class="flex flex-col items-center w-full max-w-3xl gap-6"><div class="w-40 h-40 border-4 border-white rounded-2xl overflow-hidden bg-white shadow-lg flex justify-center items-center cursor-pointer hover:scale-105 transition" onclick="pickImg('${word.replace(/'/g, "\\'")}')">${imgContent}</div><div class="text-2xl md:text-4xl font-black text-blue-900 leading-relaxed text-center font-mont bg-white p-6 rounded-2xl shadow-sm border border-gray-100 w-full">${text}</div></div>`);
        const shuffledItems = [...items].sort(() => Math.random() - 0.5);
        pool.innerHTML = shuffledItems.map(it => `<div class="px-6 py-3 bg-white border-2 border-gray-200 rounded-xl shadow-md cursor-grab font-bold text-lg flex items-center justify-center hover:border-blue-400 transition font-source uppercase" data-word="${it.replace(/"/g, '&quot;')}">${it}</div>`).join('');
        setupSortable('rebus', word);
    }

    if (stepAudioHtml !== '') { stage.insertAdjacentHTML('afterbegin', stepAudioHtml); }
}

function playStepAudio(btn) {
    const wordStr = btn.getAttribute('data-word');
    const stepAudioKey = wordStr + '_audio';
    const audioSrc = (typeof GAME_CONFIG !== 'undefined') ? GAME_CONFIG.audio[stepAudioKey] : dbAud[stepAudioKey];
    
    if (audioSrc) {
        new Audio(audioSrc).play();
    } else {
        let textToSpeak = wordStr;
        const type = (typeof GAME_CONFIG !== 'undefined') ? GAME_CONFIG.levels[curLvl].type : document.getElementById(curLvl === 'facile' ? 'type-f' : 'type-d').value;
        
        if (type === 'sentence_ordering') {
            textToSpeak = wordStr.replace(/\//g, ' ');
        } else if (type === 'rebus') {
            const rData = (typeof GAME_CONFIG !== 'undefined') ? GAME_CONFIG.rebusData : rebusData;
            const sentence = rData[wordStr] || wordStr;
            textToSpeak = sentence.replace(/[{}]/g, '');
        }
        
        const m = new SpeechSynthesisUtterance(textToSpeak);
        m.lang = 'fr-FR';
        m.rate = 0.6;
        window.speechSynthesis.speak(m);
    }
}

function setupSortable(mode, targetWord) {
    const pool = document.getElementById('pool'); 
    
    if (mode === 'autocollantes' || mode === 'dressing' || mode === 'domino') {
        if(!pool) return;
        createSortable(pool, { group: 'game', sort: false, animation: 150, onStart: () => playSound('drag'), onEnd: () => playSound('drop') });
        
        const itemArray = getCurrentItems();
        const zoneList = (typeof GAME_CONFIG !== 'undefined') ? GAME_CONFIG.mappedZones : mappedZones;
        const targetWords = mode === 'domino' ? itemArray.slice(1).concat('__DOMINO_END__') : (mode === 'autocollantes' ? itemArray : zoneList.filter(z => z.kind !== 'static').map(z => z.word));

        const targets = mode === 'dressing'
            ? Array.from(document.querySelectorAll('#main-content .dressing-board [data-expected]'))
            : targetWords.map(w => document.getElementById('target-' + w));
        targets.forEach(tgt => {
            if (tgt) {
                createSortable(tgt, {
                    group: mode === 'dressing' ? {name:'game', pull:false, put: () => tgt.dataset.dressingSolved !== 'true' && tgt.dataset.dressingReturning !== 'true'} : 'game',
                    sort: mode !== 'dressing', animation: 150, onStart: () => playSound('drag'),
                    onAdd: (e) => {
                        const dropped = e.item.getAttribute('data-word');
                        const expectedWord = e.target.getAttribute('data-expected');
                        if(dropped.toLowerCase() === expectedWord.toLowerCase()) {
                            if (mode === 'dressing') {
                                if (e.target.classList.contains('dressing-inline-target')) {
                                    e.item.className = "dressing-inline-answer";
                                    e.target.classList.add('dressing-inline-target-solved');
                                } else {
                                    e.item.className = "w-full h-full flex items-center justify-center p-0 m-0 border-0 bg-transparent shadow-none font-black text-2xl md:text-3xl text-white drop-shadow-md font-mont uppercase";
                                }
                            } else if (mode === 'domino') {
                                // Manteniamo le classi di auto-fit del testo (short/medium/wide/long)
                                // e rimuoviamo soltanto gli effetti specifici della tessera nel pool.
                                e.item.classList.remove('domino-pool-tile', 'domino-finish-tile', 'shadow-lg', 'hover:shadow-xl', 'transition', 'cursor-grab');
                                e.item.classList.add('domino-placed');
                                // Anche il bordo inferiore/ombra deve usare SEMPRE il colore Domino scelto.
                                e.item.style.setProperty('box-shadow', '0 4px 0 var(--domino-accent, var(--hfle-blue)), 0 8px 14px rgba(0,0,0,0.10)', 'important');
                                e.item.style.setProperty('transform', 'none', 'important');
                                e.item.style.cursor = 'default';
                            } else {
                                e.item.className = "w-full h-full flex items-center justify-center p-0 m-0 border-0 bg-transparent shadow-none";
                            }
                            const img = e.item.querySelector('img'); if(img) img.className = "w-full h-full object-contain pointer-events-none";
                            e.item.removeAttribute('draggable');
                            e.target.innerHTML = '';
                            e.target.appendChild(e.item);
                            if (mode === 'dressing') scheduleDressingFit();
                            e.target.style.border = "none";
                            e.target.style.backgroundColor = "transparent";
                            if (mode === 'domino') {
                                // La tessera puo' passare da orizzontale a verticale: ricalcoliamo il font
                                // dopo che il browser ha applicato dimensioni e orientamento dello slot.
                                requestAnimationFrame(() => fitDominoTileText(e.target));
                            }
                            playSound('global_ok');

                            if (mode === 'dressing') {
                                e.target.dataset.dressingSolved = 'true';
                                updateDressingVerifyButton();
                            } else {
                                const hasRemaining = Array.from(pool.children).some(child => !child.classList.contains('sortable-ghost'));
                                if (!hasRemaining) {
                                    setTimeout(() => showEndScreen(), 1500);
                                }
                            }
                        } else {
                            errorTracker[0]++; 
                            playSound('global_ko');
                            e.item.classList.add('shake-error');
                            if (mode === 'dressing') e.target.dataset.dressingReturning = 'true';
                            setTimeout(() => {
                                // A delayed wrong drop must not leak into a newly loaded board.
                                if (mode === 'dressing' && !e.target.isConnected) return;
                                e.item.classList.remove('shake-error');
                                pool.appendChild(e.item);
                                if (mode === 'dressing') delete e.target.dataset.dressingReturning;
                            }, 500);
                        }
                    }
                });
            }
        });
        return;
    }

    const target = document.getElementById('target');
    if(!target) return;
    
    if (mode === 'anagramme') {
        target.querySelectorAll('.anagram-word-group').forEach((word, i) => {
            createSortable(word, {
                group: {name: `anagram-word-${i}`, pull: false, put: false},
                animation: 150, ghostClass: 'opacity-50', draggable: '.letter-tile',
                onStart: () => playSound('drag'), onEnd: () => playSound('drop')
            });
        });
        return;
    }
    if (mode === 'sentence_ordering') {
        createSortable(target, { animation: 150, ghostClass: 'opacity-50', onStart: () => playSound('drag'), onEnd: () => playSound('drop') });
        return;
    }

    if(!pool) return;
    createSortable(pool, { group: 'game', sort: false, animation: 150, onStart: () => playSound('drag'), onEnd: () => playSound('drop') });
    createSortable(target, { 
        group: 'game', animation: 150, onStart: () => playSound('drag'),
        onAdd: (e) => {
            const dropped = e.item.getAttribute('data-word') || e.item.getAttribute('data-letter') || e.item.getAttribute('data-chunk');
            
            if(mode === 'rebus') {
                const targetAns = e.target.getAttribute('data-ans');
                if(dropped.toLowerCase() === targetAns.toLowerCase()) {
                    e.item.className = "w-full h-full flex items-center justify-center text-xl font-black bg-transparent border-none shadow-none text-blue-800 m-0 p-0 font-mont uppercase";
                    e.target.style.border = "none"; e.target.style.background = "transparent"; validate(true);
                } else {
                    e.item.classList.add('shake-error');
                    setTimeout(() => { e.item.classList.remove('shake-error'); pool.appendChild(e.item); }, 500);
                    validate(false);
                }
            } else { e.item.remove(); validate(false); }
        }
    });
}

function validate(correct) {
    const type = getCurrentType();
    const itemsArr = getCurrentItems();
    
    if(correct) { 
        status[curStep]='completed'; playSound('global_ok'); 

        // Mise en ordre: la frase corretta rimane a video finche' l'utente non preme Continuer.
        if (type !== 'sentence_ordering') {
            setTimeout(() => {
                const allCompleted = itemsArr.length > 0 && itemsArr.every((_, i) => status[i] === 'completed');
                if (['domino','autocollantes','crossword','dressing'].includes(type) || allCompleted) showEndScreen();
                else {
                    let nextIdx = -1;
                    for (let i = curStep + 1; i < itemsArr.length; i++) {
                        if (status[i] !== 'completed') { nextIdx = i; break; }
                    }
                    if (nextIdx === -1) {
                        for (let i = 0; i < curStep; i++) {
                            if (status[i] !== 'completed') { nextIdx = i; break; }
                        }
                    }
                    if (nextIdx >= 0) loadStep(nextIdx);
                }
            }, 1500);
        }
    } else { 
        status[curStep]='error'; 
        if(!['domino','autocollantes','dressing'].includes(type)) errorTracker[curStep]++; 
        playSound('global_ko'); 
    } 
    renderNav();
    if (isPlayerMode() && window.BSMART_SCORM) {
        window.BSMART_SCORM.saveState({ level: curLvl, step: curStep, status: status, errorTracker: errorTracker });
    }
}

function renderNav() { 
    const type = getCurrentType();
    const itemsArr = getCurrentItems();
    if(['crossword','domino','dressing'].includes(type) || (hourraIsType(type) && hourraIsBoard(type,curLvl))) { document.getElementById('nav-step').innerHTML = ''; return; }
    if(hourraIsType(type)) {
        const dots=itemsArr.map((_,i)=>`<button type="button" class="nav-square ${i===curStep?'active':''} ${status[i]||''}" onclick="loadStep(${i})" aria-label="Item ${i+1}">${i+1}</button>`).join('');
        document.getElementById('nav-step').innerHTML=`<div class="hourra-step-dots">${dots}</div><div class="hourra-step-nav"><button type="button" onclick="hourraGoStep(-1)" aria-label="Item précédent" ${curStep===0?'disabled':''}>‹</button><span>${curStep+1} / ${itemsArr.length}</span><button type="button" onclick="hourraGoStep(1)" aria-label="Item suivant" ${curStep>=itemsArr.length-1?'disabled':''}>›</button></div>`;
        return;
    }
    document.getElementById('nav-step').innerHTML = itemsArr.map((_, i) => `<div class="nav-square ${i===curStep?'active':''} ${status[i] || ''}" onclick="loadStep(${i})">${i+1}</div>`).join(''); 
}

function getEnabledLevels() {
    if (isPlayerMode()) {
        const cfg = GAME_CONFIG.enabledLevels || { facile:true, difficile:true };
        return { facile: cfg.facile !== false, difficile: cfg.difficile !== false };
    }
    const f = document.getElementById('enable-f');
    const d = document.getElementById('enable-d');
    return { facile: !f || f.checked, difficile: !d || d.checked };
}
function applyEnabledLevelsUI() {
    const enabled = getEnabledLevels();
    const bf = document.getElementById('btn-f-view');
    const bd = document.getElementById('btn-d-view');
    if (bf) bf.classList.toggle('hidden', !enabled.facile);
    if (bd) bd.classList.toggle('hidden', !enabled.difficile);
    if (!enabled[curLvl]) curLvl = enabled.facile ? 'facile' : 'difficile';
}
function updateEnabledLevels() {
    const f = document.getElementById('enable-f'), d = document.getElementById('enable-d');
    if (f && d && !f.checked && !d.checked) {
        // Deve rimanere almeno un livello disponibile.
        if (curLvl === 'difficile') d.checked = true; else f.checked = true;
        alert('Deve rimanere disponibile almeno un livello.');
    }
    applyEnabledLevelsUI();
    initGame(); startGame();
}

function switchLvl(l) { 
    const enabled = getEnabledLevels();
    if (!enabled[l]) return;
    curLvl = l; 
    document.getElementById('btn-f-view').className = l==='facile' ? 'px-5 py-2 rounded-full text-xs font-black bg-[#2753F4] text-white shadow-sm transition uppercase tracking-wide' : 'px-5 py-2 rounded-full text-xs font-black text-[#2753F4] hover:bg-blue-100 transition uppercase tracking-wide bg-transparent';
    document.getElementById('btn-d-view').className = l==='difficile' ? 'px-5 py-2 rounded-full text-xs font-black bg-[#2753F4] text-white shadow-sm transition uppercase tracking-wide' : 'px-5 py-2 rounded-full text-xs font-black text-[#2753F4] hover:bg-blue-100 transition uppercase tracking-wide bg-transparent';
    if (isPlayerMode()) syncPlayerConfig(); else initGame();
    startGame();
}

function pickImg(k) { activeKey = k; document.getElementById('imgInp').click(); }
function pickAud(k) { activeKey = k; document.getElementById('audInp').click(); }
function handleImg(e) { if(!e.target.files[0]) return; const key = activeKey; const r = new FileReader(); r.onload=(ev)=>{ dbImg[key]=ev.target.result; if(key==='mapper_bg'){ const p = document.getElementById('mapper-preview'); if(p) { p.src=ev.target.result; p.classList.remove('hidden'); } const h = document.getElementById('mapper-hint'); if(h) h.classList.add('hidden'); } if(String(key).startsWith('phrase_') && !document.getElementById('phrase-modal')?.classList.contains('hidden')) renderPhraseRebusBuilder(); if(String(key).startsWith('hourra_') && !document.getElementById('hourra-modal')?.classList.contains('hidden')) hourraRenderBuilder(); loadStep(curStep); }; r.readAsDataURL(e.target.files[0]); e.target.value = ''; }
function handleAud(e) {
    const file = e.target.files[0];
    if (!file) return;
    const key = activeKey;
    const match=['facile','difficile'].map(level=>({level,d:activityAudioFind(level,key)})).find(x=>x.d);
    const phraseLevel = match?.level || phraseBuilderLevel;
    const phraseData = String(key).startsWith('phrase_') ? phraseLevelData(phraseLevel) : null;
    const isRow = phraseData?.layout === 'multi' && phraseMultiRows(phraseData, phraseLevel).some(row => row.key === key);
    const r = new FileReader();
    r.onload = ev => {
        dbAud[key] = ev.target.result;
        if(match && !match.d.row){(activityAudioSettings[key]||={}).mode='file';activityAudioSettings[key].noLegacy=false;}
        if (phraseData) {
            if (key === (phraseData.multiAudioKey || phraseMultiAudioKey(phraseLevel))) {
                phraseData.multiAudioSource = 'uploaded'; phraseData.multiTtsSource = '';
            }
            if (isRow) (phraseData.rowAudioMode ||= {})[key] = 'file';
            if (phraseBuilderLevel === phraseLevel && !document.getElementById('phrase-modal')?.classList.contains('hidden')) refreshPhraseAudioBuilder(isRow ? key : null);
        }
        if (String(key).startsWith('hourra_') && !document.getElementById('hourra-modal')?.classList.contains('hidden')) hourraRenderBuilder();
        refreshActivityAudioPanels();
        loadStep(curStep);
    };
    r.onerror = () => alert('Impossibile leggere il file audio. Riprova.');
    r.readAsDataURL(file);
    e.target.value = '';
}

function playConsigne() { 
    phraseStopMultiPlayback();
    stopDressingAudio();
    const key = curLvl === 'facile' ? 'aud-f' : 'aud-d'; 
    const audioSrc = (typeof GAME_CONFIG !== 'undefined') ? GAME_CONFIG.audio[key] : dbAud[key];
    if(audioSrc) new Audio(audioSrc).play(); 
    else { 
        const consigneText = (typeof GAME_CONFIG !== 'undefined') ? GAME_CONFIG.levels[curLvl].consigne : (document.getElementById(curLvl === 'facile' ? 'con-f' : 'con-d').value.trim() !== '' ? document.getElementById(curLvl === 'facile' ? 'con-f' : 'con-d').value : document.getElementById(curLvl === 'facile' ? 'con-f' : 'con-d').placeholder);
        const m = new SpeechSynthesisUtterance(consigneText); m.lang='fr-FR'; m.rate=0.6; window.speechSynthesis.speak(m); 
    } 
}
const RESPONSIVE_PLAYER_SCRIPT = String.raw`(function(){
  'use strict';
  // One viewport-fitting policy for EVERY exercise, including Domino.
  // Never zoom the content: zoom made non-Domino exercises unreadably small
  // and changed the hitboxes used by drag-and-drop libraries.
  const stage = document.querySelector('.exercise-player .exercise-stage');
  if (!stage) return;
  const content = document.getElementById('main-content');
  const pool = document.getElementById('pool');
  let queued = false;
  function fit(){
    queued = false;
    if (!content || !pool) return;
    content.style.removeProperty('zoom');
    pool.style.removeProperty('zoom');
    const width = stage.clientWidth;
    const height = stage.clientHeight;
    stage.classList.toggle('activity-compact', width < 720 || height < 540);
    const domino = content.classList.contains('domino-stage');
    // Domino has its own geometry and dedicated overflow rules.
    if (domino) return;
    // Preserve readable text: allow scrolling only when actual content cannot fit.
    if (stage.dataset.activityType === 'phrase_rebus') { if(typeof fitPhraseRebusToViewport === 'function') fitPhraseRebusToViewport(); return; }
    if (stage.dataset.activityType === 'crossword') { if(typeof updateCrosswordGridSize === 'function') updateCrosswordGridSize(); return; }
    stage.style.overflowY = stage.scrollHeight > height + 5 ? 'auto' : 'hidden';
  }
  function schedule(){ if(queued) return; queued=true; requestAnimationFrame(fit); }
  if(typeof ResizeObserver !== 'undefined') {
    new ResizeObserver(schedule).observe(stage);
    if (content) new ResizeObserver(schedule).observe(content);
  }
  new MutationObserver(schedule).observe(stage,{childList:true,subtree:true});
  window.addEventListener('resize',schedule,{passive:true});
  window.addEventListener('orientationchange',schedule,{passive:true});
  schedule();
})();`;

/* --- EXPORT SCORM 2004 --- */
function xmlEscape(value) {
    return String(value ?? '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&apos;');
}

function makeScormManifest(title, passingScore = 80, assetFiles = []) {
    const safeTitle = xmlEscape(title || 'bSmart Interactive Exercise');
    const scaled = Math.max(0, Math.min(100, Number(passingScore) || 80)) / 100;
    return `<?xml version="1.0" encoding="UTF-8"?>
<manifest identifier="BSMART-SCORM-${Date.now()}" version="1.0"
 xmlns="http://www.imsglobal.org/xsd/imscp_v1p1"
 xmlns:adlcp="http://www.adlnet.org/xsd/adlcp_v1p3"
 xmlns:adlseq="http://www.adlnet.org/xsd/adlseq_v1p3"
 xmlns:adlnav="http://www.adlnet.org/xsd/adlnav_v1p3"
 xmlns:imsss="http://www.imsglobal.org/xsd/imsss"
 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xsi:schemaLocation="http://www.imsglobal.org/xsd/imscp_v1p1 imscp_v1p1.xsd
 http://www.adlnet.org/xsd/adlcp_v1p3 adlcp_v1p3.xsd
 http://www.adlnet.org/xsd/adlseq_v1p3 adlseq_v1p3.xsd
 http://www.adlnet.org/xsd/adlnav_v1p3 adlnav_v1p3.xsd
 http://www.imsglobal.org/xsd/imsss imsss_v1p0.xsd">
  <metadata>
    <schema>ADL SCORM</schema>
    <schemaversion>2004 4th Edition</schemaversion>
  </metadata>
  <organizations default="ORG-BSMART">
    <organization identifier="ORG-BSMART">
      <title>${safeTitle}</title>
      <item identifier="ITEM-BSMART" identifierref="RES-BSMART" isvisible="true">
        <title>${safeTitle}</title>
        <imsss:sequencing>
          <imsss:objectives>
            <imsss:primaryObjective objectiveID="BSMART_OBJECTIVE" satisfiedByMeasure="true">
              <imsss:minNormalizedMeasure>${scaled.toFixed(2)}</imsss:minNormalizedMeasure>
            </imsss:primaryObjective>
          </imsss:objectives>
        </imsss:sequencing>
      </item>
    </organization>
  </organizations>
  <resources>
    <resource identifier="RES-BSMART" type="webcontent" adlcp:scormType="sco" href="index.html">
      <file href="index.html"/>
      <file href="style.css"/>
      <file href="js/core.js"/>
      <file href="js/config.js"/>
      <file href="js/scorm.js"/>
      <file href="js/responsive.js"/>
      ${assetFiles.map(path => `<file href="${xmlEscape(path)}"/>`).join("\n      ")}
    </resource>
  </resources>
</manifest>`;
}

function makeScormMetadata(title) {
    return `<?xml version="1.0" encoding="UTF-8"?>\n<metadata><title>${xmlEscape(title || 'bSmart Interactive Exercise')}</title><format>SCORM 2004 4th Edition</format><generator>bSmart Interactive Configurator</generator></metadata>`;
}

function makeScormBridge(passingScore = 80) {
    return `(() => {
  'use strict';
  const PASSING_SCORE = ${Math.max(0, Math.min(100, Number(passingScore) || 80))};
  let api = null;
  let version = null;
  let initialized = false;
  let terminated = false;
  let localState = null;
  const startedAt = Date.now();

  function findAPI(win) {
    let hops = 0;
    try {
      while (win && hops < 20) {
        if (win.API_1484_11) return { api: win.API_1484_11, version: '2004' };
        if (win.API) return { api: win.API, version: '1.2' };
        if (!win.parent || win.parent === win) break;
        win = win.parent; hops++;
      }
    } catch (_) {}
    try {
      if (window.opener) {
        if (window.opener.API_1484_11) return { api: window.opener.API_1484_11, version: '2004' };
        if (window.opener.API) return { api: window.opener.API, version: '1.2' };
      }
    } catch (_) {}
    return null;
  }

  function call(name2004, name12, ...args) {
    if (!api) return null;
    try {
      const fn = api[version === '2004' ? name2004 : name12];
      return typeof fn === 'function' ? fn.apply(api, args) : null;
    } catch (e) { console.warn('[SCORM]', e); return null; }
  }
  function get(key2004, key12) { return call('GetValue', 'LMSGetValue', version === '2004' ? key2004 : key12); }
  function set(key2004, key12, value) { return call('SetValue', 'LMSSetValue', version === '2004' ? key2004 : key12, String(value)); }
  function commit() { return call('Commit', 'LMSCommit', ''); }

  function init() {
    if (initialized) return true;
    const found = findAPI(window);
    if (!found) { console.info('[SCORM] API non trovata: esecuzione standalone.'); return false; }
    api = found.api; version = found.version;
    const ok = call('Initialize', 'LMSInitialize', '');
    initialized = String(ok).toLowerCase() === 'true' || ok === true;
    if (!initialized) return false;

    if (version === '2004') {
      set('cmi.score.min', 'cmi.core.score.min', 0);
      set('cmi.score.max', 'cmi.core.score.max', 100);
      const completion = get('cmi.completion_status', 'cmi.core.lesson_status');
      if (!completion || completion === 'unknown') set('cmi.completion_status', 'cmi.core.lesson_status', 'incomplete');
    } else {
      const status = get('cmi.completion_status', 'cmi.core.lesson_status');
      if (!status || status === 'not attempted') set('cmi.completion_status', 'cmi.core.lesson_status', 'incomplete');
    }

    const raw = get('cmi.suspend_data', 'cmi.suspend_data');
    if (raw) { try { localState = JSON.parse(raw); } catch (_) {} }
    commit();
    return true;
  }

  function saveState(state) {
    localState = Object.assign({}, localState || {}, state || {});
    if (!initialized) return;
    try {
      set('cmi.suspend_data', 'cmi.suspend_data', JSON.stringify(localState));
      if (localState.level != null || localState.step != null) {
        const loc = String(localState.level || '') + ':' + String(localState.step || 0);
        set('cmi.location', 'cmi.core.lesson_location', loc);
      }
      set('cmi.exit', 'cmi.core.exit', version === '2004' ? 'suspend' : 'suspend');
      commit();
    } catch (_) {}
  }

  function resetAttempt() {
    localState = null;
    if (!initialized) return;
    try {
      set('cmi.suspend_data', 'cmi.suspend_data', '');
      set('cmi.location', 'cmi.core.lesson_location', '');
      if (version === '2004') {
        set('cmi.completion_status', 'cmi.core.lesson_status', 'incomplete');
        set('cmi.success_status', 'cmi.core.lesson_status', 'unknown');
        set('cmi.score.scaled', 'cmi.core.score.raw', '0');
      } else set('cmi.completion_status', 'cmi.core.lesson_status', 'incomplete');
      set('cmi.score.raw', 'cmi.core.score.raw', '0');
      commit();
    } catch (_) {}
  }

  function reportResult(score, state) {
    const n = Math.max(0, Math.min(100, Math.round(Number(score) || 0)));
    const previous = initialized ? Number(get('cmi.score.raw', 'cmi.core.score.raw')) : NaN;
    const reported = Number.isFinite(previous) ? Math.max(previous, n) : n;
    if (initialized) {
      set('cmi.score.raw', 'cmi.core.score.raw', reported);
      if (version === '2004') {
        set('cmi.score.scaled', 'cmi.core.score.raw', (reported / 100).toFixed(4));
        set('cmi.completion_status', 'cmi.core.lesson_status', 'completed');
        set('cmi.success_status', 'cmi.core.lesson_status', reported >= PASSING_SCORE ? 'passed' : 'failed');
      } else {
        set('cmi.completion_status', 'cmi.core.lesson_status', reported >= PASSING_SCORE ? 'passed' : 'failed');
      }
    }
    saveState(Object.assign({}, state || {}, { lastScore: n, bestScore: reported, completed: true }));
    if (initialized) commit();
  }

  function formatDuration(ms) {
    const total = Math.max(0, Math.floor(ms / 1000));
    const h = Math.floor(total / 3600); const m = Math.floor((total % 3600) / 60); const s = total % 60;
    if (version === '2004') return 'PT' + h + 'H' + m + 'M' + s + 'S';
    return String(h).padStart(2,'0') + ':' + String(m).padStart(2,'0') + ':' + String(s).padStart(2,'0');
  }

  function finish() {
    if (!initialized || terminated) return;
    set('cmi.session_time', 'cmi.core.session_time', formatDuration(Date.now() - startedAt));
    set('cmi.exit', 'cmi.core.exit', 'suspend');
    commit();
    call('Terminate', 'LMSFinish', '');
    terminated = true;
  }

  window.BSMART_SCORM = { init, saveState, resetAttempt, reportResult, finish, getState: () => localState, getVersion: () => version };
  init();
  window.addEventListener('pagehide', finish);
  window.addEventListener('beforeunload', finish);
})();`;
}

async function exportToZIP() {
    const typeF = document.getElementById('type-f').value;
    const typeD = document.getElementById('type-d').value;
    const listF = document.getElementById('items-list-f');
    const listD = document.getElementById('items-list-d');
    const itemsFRaw = listF.value.trim() !== '' ? listF.value : listF.placeholder;
    const itemsDRaw = listD.value.trim() !== '' ? listD.value : listD.placeholder;
    const itemsF = itemsFRaw.split(';').map(i=>i.trim()).filter(Boolean);
    const itemsD = itemsDRaw.split(';').map(i=>i.trim()).filter(Boolean);

    if(itemsF.length === 0 && !['crossword','autocollantes','phrase_rebus',...HOURRA_TYPES].includes(typeF) && typeD !== 'crossword') { alert('Dati mancanti!'); return; }

    for (const [level,type,suffix] of [['facile',typeF,'f'],['difficile',typeD,'d']]) {
        if(!document.getElementById('enable-'+suffix)?.checked)continue;
        if(lotoIsEasy(type,level)){const problem=lotoValidate(hourraLevelData(type,level));if(problem){alert('Loto — '+problem);return;}}
        if(type==='image_mystere'){const problem=mysteryValidate(hourraLevelData(type,level));if(problem){alert(problem);return;}}
        if(type==='association'){const problem=associationValidate(hourraLevelData(type,level));if(problem){alert('Association — '+problem);return;}}
        for(const d of activityAudioDescriptors(level,type)) {
            const a=activityAudioResolved(d,level,type);
            if(a.mode==='file'&&!a.src){alert(`${level} — ${d.label}: carica il file audio oppure scegli il sintetizzatore.`);return;}
            if(a.mode==='tts'&&!String(a.text||'').trim()&&(activityAudioSettings[d.key]?.mode==='tts')){alert(`${level} — ${d.label}: inserisci il testo da leggere.`);return;}
        }
    }

    const zip = new JSZip();
    const assetsFolder = zip.folder('assets');
    const jsFolder = zip.folder('js');

    let exportedCore, exportedStyle;
    try {
        const [coreResp, styleResp] = await Promise.all([fetch(document.querySelector('script[src^="core.js"]')?.getAttribute('src')||'core.js', {cache:'no-cache'}), fetch(document.querySelector('link[href^="style.css"]')?.getAttribute('href')||'style.css', {cache:'no-cache'})]);
        if (!coreResp.ok || !styleResp.ok) throw new Error('Impossibile leggere core.js o style.css');
        exportedCore = await coreResp.text();
        exportedStyle = await styleResp.text();
    } catch (err) {
        console.error(err);
        alert('Export interrotto: avvia il configuratore tramite un web server (http/https), non direttamente con file://.');
        return;
    }

    function dataURLtoBlob(url) {
        const arr = url.split(','), mime = (arr[0].match(/:(.*?);/) || [,'application/octet-stream'])[1];
        const bstr = atob(arr[1]), u8arr = new Uint8Array(bstr.length);
        for (let n = bstr.length - 1; n >= 0; n--) u8arr[n] = bstr.charCodeAt(n);
        return new Blob([u8arr], {type:mime});
    }

    const expImg = {};
    for (const k in dbImg) {
        if(!dbImg[k]) continue;
        const m = dbImg[k].match(/data:image\/([^;]+);base64/);
        const ext = m ? m[1].replace('svg+xml','svg').replace('jpeg','jpg') : 'png';
        const name = `${k.replace(/[^a-z0-9_]/gi,'_')}.${ext}`;
        assetsFolder.file(name, dataURLtoBlob(dbImg[k]));
        expImg[k] = `assets/${name}`;
    }

    const expAud = {};
    for (const k in dbAud) {
        if(!dbAud[k]) continue;
        const mime = (dbAud[k].match(/^data:audio\/([^;]+)/) || [,'mpeg'])[1];
        const ext = mime.includes('mpeg') ? 'mp3' : mime.includes('ogg') ? 'ogg' : mime.includes('wav') ? 'wav' : mime.replace(/[^a-z0-9]/gi,'') || 'mp3';
        const name = `${k.replace(/[^a-z0-9_]/gi,'_')}.${ext}`;
        assetsFolder.file(name, dataURLtoBlob(dbAud[k]));
        expAud[k] = `assets/${name}`;
    }

    const exportItemsF = hourraIsType(typeF) ? hourraSteps(typeF,'facile') : typeF === 'autocollantes' ? Object.keys(autocollantesData.facile || {}) : (typeF === 'phrase_rebus' ? (phraseRebusData.facile?.items || []).map(it=>it.id) : itemsF);
    const exportItemsD = hourraIsType(typeD) ? hourraSteps(typeD,'difficile') : typeD === 'autocollantes' ? Object.keys(autocollantesData.difficile || {}) : (typeD === 'phrase_rebus' ? (phraseRebusData.difficile?.items || []).map(it=>it.id) : itemsD);
    const passingScore = 80;
    const gameConfig = {
        unite: document.getElementById('in-unite').value || '1',
        uniteColor: document.getElementById('in-color').value || '#E84C7B',
        leconColor: document.getElementById('in-lecon-color')?.value || '#EFA92C',
        showLecon: document.getElementById('in-show-lecon').checked,
        lecon: document.getElementById('in-lecon').value || '1',
        titre: document.getElementById('in-titre').value || 'Jeu',
        scorm: { version: '2004 4th Edition', passingScore },
        domino: getDominoSettings(),
        cwVerbLabel, cwShowClues, cwDisplayOptions: {facile:getCWDisplayOptions('facile'), difficile:getCWDisplayOptions('difficile')}, mappedZones, cwData, cwClues, rebusData, autocollantesData, phraseRebusData, hourraData,
        dressingFullText: {facile: getDressingReadingText('facile'), difficile: getDressingReadingText('difficile')},
        images: expImg, audio: expAud, activityAudioSettings,
        enabledLevels: { facile: document.getElementById('enable-f').checked, difficile: document.getElementById('enable-d').checked },
        levels: {
            facile: { type: typeF, consigne: document.getElementById('con-f').value || (hourraIsType(typeF) ? hourraDefaultConsigne(typeF,'facile') : ''), items: exportItemsF, readEachSentence: document.getElementById('read-step-f') ? document.getElementById('read-step-f').checked : true },
            difficile: { type: typeD, consigne: document.getElementById('con-d').value || (hourraIsType(typeD) ? hourraDefaultConsigne(typeD,'difficile') : ''), items: exportItemsD, readEachSentence: document.getElementById('read-step-d') ? document.getElementById('read-step-d').checked : true }
        }
    };

    jsFolder.file('core.js', exportedCore);
    zip.file('style.css', exportedStyle);
    jsFolder.file('config.js', `const GAME_CONFIG = ${JSON.stringify(gameConfig, null, 2)};`);
    jsFolder.file('scorm.js', makeScormBridge(passingScore));
    jsFolder.file('responsive.js', RESPONSIVE_PLAYER_SCRIPT);

    const playerHTML = `<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<title>bSmart | ${String(gameConfig.titre).replace(/[<>]/g,'')}</title>
<script src="https://cdn.tailwindcss.com"></script>
<script src="https://cdn.jsdelivr.net/npm/sortablejs@1.15.0/Sortable.min.js"></script>
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@700;900&family=Source+Sans+Pro:wght@400;600;700&display=swap" rel="stylesheet">
<link rel="stylesheet" href="style.css">
<script src="js/config.js"></script>
<script src="js/scorm.js"></script>
<script src="js/core.js" defer></script>
<script src="js/responsive.js" defer></script>
</head>
<body class="p-2 md:p-4 flex justify-center items-center min-h-screen">
<div class="w-full exercise-player bg-white rounded-2xl shadow-2xl overflow-hidden flex flex-col relative border border-gray-200">
    <div id="end-screen" class="absolute inset-0 bg-white flex flex-col items-center justify-center z-50 hidden p-6 text-center overflow-y-auto">
        <div class="report-top flex flex-col md:flex-row items-center justify-center gap-10 mb-8 w-full max-w-3xl">
            <div class="report-visual relative flex items-center justify-center w-48 h-48 md:w-64 md:h-64" id="visual-container"></div>
            <div class="flex flex-col items-center md:items-start w-full max-w-sm">
                <h1 class="text-2xl font-black text-[#EFA92C] mb-3 uppercase font-mont tracking-wide">Mon score est...</h1>
                <div class="flex items-center gap-4 w-full mb-8"><div class="w-full h-8 bg-white border-2 border-[#EFA92C] rounded-full overflow-hidden shadow-inner p-1"><div id="score-bar" class="h-full bg-[#EFA92C] rounded-full transition-all duration-1000 ease-out w-0"></div></div><span id="score-text" class="text-xl font-bold text-gray-800 w-12 text-left">0%</span></div>
                <div class="flex flex-col sm:flex-row gap-6"><button onclick="replayGame()" class="font-bold text-gray-800">↺ Je rejoue</button><button onclick="toggleSolutions()" class="font-bold text-gray-800">💡 Les solutions</button></div>
            </div>
        </div>
        <div id="end-score" class="w-full max-w-4xl flex flex-col items-center hidden mt-2"></div>
    </div>
    <div class="header-wrapper flex flex-col md:flex-row items-center justify-between p-4 md:px-8 border-b border-gray-100 relative gap-4">
        <div class="flex flex-col items-center md:items-start z-10 shrink-0"><div class="unit-badge" id="res-badge"><span class="unit-badge-text">Unité</span><span id="res-unite" class="unit-badge-num"></span></div><div id="res-lecon-wrapper" class="lecon-ribbon">LEÇON <span id="res-lecon">1</span></div></div>
        <div class="flex-grow flex justify-center z-10 px-2 md:px-6"><h1 id="res-titre" class="h-titre text-2xl md:text-3xl lg:text-4xl text-center leading-tight break-words"></h1></div>
        <div class="flex items-center gap-3 z-10 shrink-0"><div class="flex bg-[#E6F0FD] rounded-full p-1 shadow-inner border border-blue-100"><button id="btn-f-view" onclick="switchLvl('facile')" class="px-5 py-2 rounded-full text-xs font-black bg-[#2753F4] text-white shadow-sm transition uppercase tracking-wide">FACILE</button><button id="btn-d-view" onclick="switchLvl('difficile')" class="px-5 py-2 rounded-full text-xs font-black text-[#2753F4] hover:bg-blue-100 transition uppercase tracking-wide bg-transparent">DIFFICILE</button></div><button id="mute-btn" onclick="toggleMute()" class="w-10 h-10 min-w-[40px] bg-white rounded-full flex items-center justify-center shadow-md border border-gray-200"><span id="mute-icon">🔊</span></button></div>
    </div>
    <div class="exercise-stage p-6 md:p-10 flex-grow flex flex-col items-center w-full bg-slate-50"><div class="exercise-instruction flex items-center gap-4 mb-8 bg-white px-8 py-3 rounded-full shadow-sm border border-gray-100 w-fit max-w-full"><button onclick="playConsigne()" class="w-12 h-12 flex items-center justify-center rounded-full bg-pink-500 text-white text-2xl pl-1 border-b-[5px] border-pink-700 hover:bg-pink-400 active:border-b-0 active:translate-y-[5px] transition-all shrink-0 outline-none shadow-sm">▶</button><p id="res-consigne" class="text-gray-800 font-bold text-lg md:text-xl font-mont"></p></div><div id="main-content" class="w-full flex flex-col items-center gap-10 overflow-hidden text-center"></div><div id="pool" class="w-full flex flex-wrap justify-center gap-2"></div></div>
    <div id="nav-step" class="striped-footer flex justify-center gap-3 flex-wrap mt-auto"></div>
</div>
</body>
</html>`;

    zip.file('index.html', playerHTML);
    zip.file('imsmanifest.xml', makeScormManifest(gameConfig.titre, passingScore, [...Object.values(expImg),...Object.values(expAud)]));
    zip.file('metadata.xml', makeScormMetadata(gameConfig.titre));

    const rawName = document.getElementById('in-filename')?.value.trim() || gameConfig.titre || 'esercizio';
    const safeName = rawName.replace(/[\\/:*?"<>|]+/g, '-').replace(/\s+/g, '_');
    const blob = await zip.generateAsync({type:'blob', compression:'DEFLATE', compressionOptions:{level:6}});
    saveAs(blob, `${safeName}_SCORM2004.zip`);
}

// Il selettore agisce soltanto nell'editor; non viene incluso nel player SCORM.
function setPreviewMode(mode) {
    if (isPlayerMode()) return;
    if (!['desktop','tablet','mobile'].includes(mode)) return;
    const panel = document.getElementById('exercise-preview');
    if (!panel) return;
    panel.dataset.previewMode = mode;
    document.querySelectorAll('[data-preview-mode]').forEach(btn => {
        btn.classList.toggle('active', btn.dataset.previewMode === mode);
        btn.setAttribute('aria-pressed', String(btn.dataset.previewMode === mode));
    });
    if (getCurrentType() === 'domino') loadStep(curStep);
    if (getCurrentType() === 'crossword') requestAnimationFrame(updateCrosswordGridSize);
    scheduleHeaderTitleFit();
}

// Keep Phrase-rébus in the available height when possible (editor and SCORM).
(() => {
    window.addEventListener('resize',schedulePhraseFit,{passive:true});
    window.addEventListener('orientationchange',schedulePhraseFit,{passive:true});
    if(typeof ResizeObserver!=='undefined') {
        const area=document.querySelector('.exercise-stage');
        if(area)new ResizeObserver(schedulePhraseFit).observe(area);
    }
})();

// Crossword dimensions are visual-only: resizing does not reset answers.
(() => {
  let queued = false;
  function schedule() {
    if (queued) return;
    queued = true;
    requestAnimationFrame(() => { queued = false; updateCrosswordGridSize(); fitCrosswordSolution(); });
  }
  window.addEventListener('resize', schedule, {passive:true});
  window.addEventListener('orientationchange', schedule, {passive:true});
  if (typeof ResizeObserver !== 'undefined') {
    const stage = document.getElementById('main-content');
    if (stage) new ResizeObserver(schedule).observe(stage);
  }
})();

// Rebuild Domino only when the usable container size changes, keeping completed drops.
(() => {
  let lastKey = '', scheduled = false;
  function refresh() {
    scheduled = false;
    const stage = document.getElementById('main-content');
    if (!stage || !stage.querySelector('.domino-side-layout') || getCurrentType() !== 'domino') return;
    const rect = stage.getBoundingClientRect();
    const key = `${Math.round(rect.width / 8)}:${Math.round(rect.height / 30)}`;
    if (!lastKey) { lastKey = key; return; }
    if (key === lastKey) return;
    lastKey = key;
    const solved = Array.from(stage.querySelectorAll('.drop-target')).filter(t =>
      t.querySelector('.domino-tile')).map(t => t.dataset.expected);
    loadStep(curStep);
    const pool = document.getElementById('pool');
    solved.forEach(word => {
      const target = Array.from(stage.querySelectorAll('.drop-target')).find(t => t.dataset.expected === word);
      const tile = Array.from(pool?.children || []).find(t => t.dataset.word === word);
      if (!target || !tile) return;
      tile.classList.remove('domino-pool-tile','domino-finish-tile','shadow-lg','hover:shadow-xl','transition','cursor-grab');
      tile.classList.add('domino-placed');
      tile.style.setProperty('box-shadow','0 4px 0 var(--domino-accent, var(--hfle-blue)), 0 8px 14px rgba(0,0,0,.10)','important');
      tile.style.cursor='default';
      target.appendChild(tile);
      target.style.border='none';
      target.style.backgroundColor='transparent';
    });
    requestAnimationFrame(() => fitDominoTileText(stage));
  }
  const schedule = () => { if (!scheduled) { scheduled=true; requestAnimationFrame(refresh); } };
  window.addEventListener('resize',schedule,{passive:true});
  window.addEventListener('orientationchange',schedule,{passive:true});
  if (typeof ResizeObserver !== 'undefined') {
    const stage = document.getElementById('main-content');
    if (stage) new ResizeObserver(schedule).observe(stage);
  }
})();

/* =============================================================
   HOURRA 3 — FOUR REUSABLE ACTIVITY ENGINES (UNITÉS 3 & 4)
   All editorial images/audio are uploaded in the builder.
   This module runs unchanged in the editor preview and SCORM 2004.
   ============================================================= */
const HOURRA_TYPES = ['loto_directions', 'association', 'image_mystere', 'hourra_tense', 'hourra_memory', 'memory_cartes', 'hourra_timeline', 'quiz_simple'];
const hourraIsType = type => HOURRA_TYPES.includes(type);
let hourraData = makeDefaultHourraData();
memoryMigrate();
hourraIsolateAssets(hourraData, dbImg, dbAud);
let hourraEditorType = 'loto_directions';
let hourraEditorLevel = 'facile';
let hourraSelectedToken = '';
let hourraSelectedEvent = '';
let hourraBoardState = {};
let hourraAudio = null;
let hourraBusy = false;

function makeDefaultHourraData() {
    const signs = ['Tout droit', 'À gauche', 'Devant le magasin', 'Traverser la rue', 'Ici', 'À droite', 'Autre panneau']
        .map((label,i) => ({label,imageKey:`hourra_loto_sign_${i}`}));
    const tokens = [{id:'solo',label:'Lupin',imageKey:'hourra_loto_token_solo'}, {id:'duo',label:'Lupin + Rose',imageKey:'hourra_loto_token_duo'}];
    const easyLoto = [
        ['Continue tout droit.',0,'solo'],['Tournez à gauche.',1,'duo'],['Passe devant le magasin.',2,'solo'],
        ['Traverse la rue.',3,'solo'],['Vous êtes ici.',4,'duo'],['Tourne à droite.',5,'solo'],
        ['Passez devant le magasin.',2,'duo'],['Continuez tout droit.',0,'duo'],['Traversez la rue.',3,'duo'],['Tu es ici.',4,'solo']
    ].map(([text,sign,token],i)=>({id:`lf${i}`,text,sign,token,audioKey:`hourra_loto_f_audio_${i}`}));
    const hardLoto = [
        ['Continue tout droit.','solo',0],['Passez devant le magasin.','duo',2],['Tu es ici.','solo',4],
        ['Traversez la rue.','duo',3],['Tourne à gauche.','solo',1],['Continuez tout droit !','duo',0],
        ['Vous êtes ici !','duo',4],['Tournez à gauche.','duo',1],['Passe devant le magasin.','solo',2],['Tourne à droite !','solo',5]
    ].map(([answer,token,sign],i)=>({id:`ld${i}`,text:answer,answer,token,sign,audioKey:`hourra_loto_d_audio_${i}`}));
    const tenseEasy = [
        ['Je vais visiter l’Atomium.','future'],['Nous goûtons des pralines.','present'],
        ['On va jouer dans le parc.','future'],['Il va acheter des billets.','future'],
        ['Elle joue dans le parc.','present'],['Vous mangez des frites.','present'],
        ['Nous visitons le musée.','present'],['Ils vont manger des gaufres.','future']
    ].map(([text,answer],i)=>({id:`tf${i}`,text,answer,imageKey:`hourra_tense_item_${i}`,audioKey:`hourra_tense_f_audio_${i}`}));
    const tensePairs = [
        ['Nous','allons visiter l’Atomium.'],['Tu','vas acheter des billets au guichet.'],
        ['Vous','allez goûter des pralines.'],['Il','va manger des frites.'],
        ['Elles','vont faire des gaufres.'],['Je','vais jouer dans le parc.']
    ].map(([left,right],i)=>({id:`tp${i}`,left,right}));
    const symptoms = ['Attraper un virus','Avoir un rhume','Avoir une allergie','Avoir mal au coude',
        'Glisser','Tousser','Avoir de la fièvre','Avoir mal à la gorge'];
    const memoryEasy = symptoms.map((text,i)=>({id:`mf${i}`,text,imageKey:`hourra_memory_image_${i}`,audioKey:`hourra_memory_audio_${i}`}));
    const memoryPairs = symptoms.map((text,i)=>({id:`mp${i}`,text,imageKey:`hourra_memory_image_${i}`}));
    const events = [
        'La semaine dernière, j’ai eu de la fièvre.',
        'Le week-end dernier, je suis tombé de la poutre.',
        'Hier, j’ai glissé dans le parc.',
        'Aujourd’hui, j’ai eu des allergies.'
    ].map((text,i)=>({id:`ev${i}`,text,imageKey:`hourra_timeline_event_${i}`}));
    const hardTimeline = [
        ['La semaine dernière, je suis tombé de la poutre.','La semaine dernière, je vais tomber de la poutre.','La semaine dernière, je tombe de la poutre.',0],
        ['Hier, j’ai de la fièvre.','Hier, je suis de la fièvre.','Hier j’ai eu de la fièvre.',2],
        ['Le week-end dernier, je visite l’Atomium.','Le week-end dernier, j’ai visité l’Atomium.','Le week-end dernier, je vais visiter l’Atomium.',1],
        ['Hier, tu as toussé.','Hier, tu tousses.','Hier, tu vas tousser.',0],
        ['Hier, nous allons au vestiaire.','Hier, nous sommes allés au vestiaire.','Hier, nous avons allé au vestiaire.',1],
        ['La semaine dernière, il monte tout en haut de la corde.','La semaine dernière, il va monter tout en haut de la corde.','La semaine dernière, il est monté tout en haut de la corde.',2]
    ].map(([a,b,c,correct],i)=>({id:`th${i}`,imageKey:`hourra_timeline_question_${i}`,options:[a,b,c],correct}));
    return {
        loto_directions: {
            facile:{signs:structuredClone(signs),tokens:structuredClone(tokens),items:easyLoto},
            difficile:{signs:signs.map(v=>({...v,imageKey:v.imageKey+'_d'})),tokens:tokens.map(v=>({...v,imageKey:v.imageKey+'_d'})),items:easyLoto.map(v=>({...v,audioKey:v.audioKey+'_d'}))}
        },
        association:{facile:associationEmpty(),difficile:{signs:structuredClone(signs),tokens:structuredClone(tokens),items:hardLoto,
                labels:['Continue tout droit.','Tourne à gauche.','Continuez tout droit !','Tournez à gauche.','Tourne à droite !','Passe devant le magasin.','Traverse la rue.','Vous êtes ici !']}
        },
        hourra_tense: {
            facile:{signs:[{id:'present',label:'PRÉSENT',imageKey:'hourra_tense_present'},
                {id:'future',label:'FUTUR',imageKey:'hourra_tense_future'}],items:tenseEasy},
            difficile:{signs:[{id:'present',label:'PRÉSENT',imageKey:'hourra_tense_present_d'},{id:'future',label:'FUTUR',imageKey:'hourra_tense_future_d'}],items:structuredClone(tenseEasy)}
        },
        image_mystere:{facile:{items:[mysteryNew('facile',tensePairs)]},difficile:{items:[mysteryNew('difficile',tensePairs)]}},
        hourra_memory: {facile:{items:memoryEasy},difficile:{items:structuredClone(memoryEasy)}},
        memory_cartes: {facile:{pairs:structuredClone(memoryPairs)},difficile:{pairs:memoryPairs}},
        hourra_timeline: {facile:{events},difficile:{events:structuredClone(events)}},
        quiz_simple:{facile:{items:structuredClone(hardTimeline)},difficile:{items:hardTimeline}}
    };
}
function hourraLevelData(type=getCurrentType(), level=curLvl) { return hourraData[type]?.[level] || {}; }
function hourraSteps(type=getCurrentType(),level=curLvl) {
    const d=hourraLevelData(type,level);
    if(false ||
       (type==='memory_cartes') ||
       (type==='hourra_timeline')) return ['board'];
    return (d.items||[]).map((it,i)=>String(it.id ?? `step_${i}`));
}
function hourraIsBoard(type=getCurrentType(),level=curLvl) {return hourraSteps(type,level).length===1 && hourraSteps(type,level)[0]==='board';}
function hourraEsc(s) {return String(s??'').replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;').replace(/'/g,'&#39;');}
function hourraAsset(key,audio=false) {return isPlayerMode() ? (audio?GAME_CONFIG.audio?.[key]:GAME_CONFIG.images?.[key]) : (audio?dbAud[key]:dbImg[key]);}
function hourraImage(key,label,klass='') {const src=hourraAsset(key);return src
    ? `<img src="${hourraEsc(src)}" class="${klass}" alt="${hourraEsc(label)}" draggable="false" loading="lazy">`
    : `<span class="hourra-image-placeholder" role="img" aria-label="Visuel da caricare">${hourraEsc(label||'📷 Image')}</span>`;}
function hourraShuffle(a) {const b=[...a];for(let i=b.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[b[i],b[j]]=[b[j],b[i]];}return b;}
function hourraSpeak(text) {
    if(!('speechSynthesis' in window))return;
    window.speechSynthesis.cancel();
    const u=new SpeechSynthesisUtterance(String(text||''));u.lang='fr-FR';u.rate=.6;
    const voices=window.speechSynthesis.getVoices();
    const voice=voices.find(v=>/^fr[-_]/i.test(v.lang)&&/male|thomas|henri|nicolas/i.test(v.name))||voices.find(v=>/^fr[-_]/i.test(v.lang));
    if(voice)u.voice=voice;
    window.speechSynthesis.speak(u);
}
function hourraPlayAudio() {
    const d=hourraLevelData(),it=(d.items||[])[curStep];if(!it)return;
    if(hourraAudio){hourraAudio.pause();hourraAudio=null;}
    const src=hourraAsset(it.audioKey,true);
    if(src){hourraAudio=new Audio(src);hourraAudio.play().catch(()=>{});}else hourraSpeak(it.text);
}
function hourraSaveProgress() {
    if(isPlayerMode() && window.BSMART_SCORM) window.BSMART_SCORM.saveState({level:curLvl,step:curStep,status,errorTracker,
        hourraBoard:(hourraIsBoard()||lotoIsEasy()||getCurrentType()==='image_mystere'||getCurrentType()==='hourra_memory')?JSON.parse(JSON.stringify(hourraBoardState)):null});
}
function hourraRecordError() {
    errorTracker[Math.min(curStep,errorTracker.length-1)]=(errorTracker[Math.min(curStep,errorTracker.length-1)]||0)+1;
    playSound('global_ko');hourraSaveProgress();
}
function hourraCorrectStep() {
    if(status[curStep]==='completed')return;
    hourraBusy=true;status[curStep]='completed';playSound('global_ok');renderNav();hourraSaveProgress();
    document.querySelectorAll('.hourra-answer,.hourra-sign,.hourra-token,.hourra-card').forEach(el=>el.disabled=true);
    const advance=()=>{
        hourraBusy=false;
        if(!hourraIsType(getCurrentType()))return;
        const next=status.findIndex((s,i)=>s!=='completed' && i>curStep);
        const earlier=status.findIndex(s=>s!=='completed');
        if(next>=0)loadStep(next);else if(earlier>=0)loadStep(earlier);else showEndScreen();
    };
    if(lotoIsEasy())lotoAdvanceTimer=setTimeout(advance,850);else setTimeout(advance,850);
}
function hourraCompleteBoard() {
    if(status[0]==='completed')return;
    status[0]='completed';playSound('global_ok');renderNav();hourraSaveProgress();
    setTimeout(()=>{if(hourraIsType(getCurrentType())&&status[0]==='completed')showEndScreen();},700);
}
function hourraFeedback(ok,element) {
    const fb=document.getElementById('hourra-feedback');if(fb)fb.textContent=ok?'Bravo !':'Essaie encore.';
    if(element){element.classList.add(ok?'hourra-right':'hourra-wrong');if(!ok)setTimeout(()=>element.classList.remove('hourra-wrong'),550);}
}
function hourraSelectAnswer(value,el) {
    if(hourraBusy||status[curStep]==='completed')return;
    const type=getCurrentType(), d=hourraLevelData(),it=(d.items||[])[curStep];if(!it)return;
    let correct=false;
    if(type==='hourra_tense') correct=String(quizMode(d,it)==='hotspot'?it.hotAnswer:it.answer)===String(value);
    else if(type==='hourra_memory')correct=String(it.id)===String(value);
    else if(type==='quiz_simple')correct=Number(it.correct)===Number(value);
    else if(type==='association')correct=associationCorrect(d,it)===value;
    else if(type==='loto_directions')correct=String(it.answer).trim()===String(value).trim();
    hourraFeedback(correct,el);
    if(correct)hourraCorrectStep();else hourraRecordError();
}
function hourraChooseToken(id) {
    if(hourraBusy||status[curStep]==='completed')return;
    hourraSelectedToken=id;
    document.querySelectorAll('.hourra-token').forEach(el=>el.classList.toggle('hourra-selected',el.dataset.token===id));
}
function hourraDropToken(sign,el) {
    if(hourraBusy||status[curStep]==='completed'||!hourraSelectedToken)return;
    const it=(hourraLevelData().items||[])[curStep];if(!it)return;
    const correct=Number(it.sign)===Number(sign)&&it.token===hourraSelectedToken;
    hourraFeedback(correct,el);hourraSelectedToken='';
    document.querySelectorAll('.hourra-token').forEach(el=>el.classList.remove('hourra-selected'));
    if(correct)hourraCorrectStep();else hourraRecordError();
}
// Pointer dragging works with touch and mouse; click-then-click is a keyboard-friendly fallback.
function hourraTokenPointer(event,id) {
    if(event.button!==0 && event.pointerType==='mouse')return;
    hourraChooseToken(id);
    const source=event.currentTarget, startX=event.clientX,startY=event.clientY;
    let ghost=null;
    const move=e=>{
        if(!ghost && Math.hypot(e.clientX-startX,e.clientY-startY)>9){
            ghost=source.cloneNode(true);ghost.classList.add('hourra-drag-ghost');ghost.style.width=`${source.getBoundingClientRect().width}px`;
            document.body.appendChild(ghost);
        }
        if(ghost){ghost.style.left=`${e.clientX+10}px`;ghost.style.top=`${e.clientY+10}px`;}
    };
    const stop=e=>{
        window.removeEventListener('pointermove',move);window.removeEventListener('pointerup',stop);window.removeEventListener('pointercancel',cancel);
        if(ghost){ghost.remove();const target=document.elementFromPoint(e.clientX,e.clientY)?.closest('.hourra-sign');
            if(target)hourraDropToken(Number(target.dataset.sign),target);}
    };
    const cancel=()=>{window.removeEventListener('pointermove',move);window.removeEventListener('pointerup',stop);window.removeEventListener('pointercancel',cancel);ghost?.remove();};
    window.addEventListener('pointermove',move);window.addEventListener('pointerup',stop,{once:true});window.addEventListener('pointercancel',cancel,{once:true});
}
function hourraRenderStep(stage,pool) {
    const type=getCurrentType(),d=hourraLevelData(),it=(d.items||[])[curStep];
    stage.classList.add('hourra-stage');pool.innerHTML='';hourraBusy=false;hourraSelectedToken='';
    const progress=hourraIsBoard()?'' : `<span class="hourra-progress">${curStep+1} / ${items.length}</span>`;
    const play=activityAudioButton(activityAudioStep(),'hourra-audio');
    let html='';
    if(type==='loto_directions'){
        if(!it){stage.innerHTML='<p>Apri il Costruttore Hourra e inserisci gli item.</p>';return;}
        if(true){
            html=`<div class="hourra-toolbar">${play}${progress}</div>${lotoGameMarkup(d,it)}`;
        }else{
            const sign=d.signs?.[Number(it.sign)],tok=d.tokens?.find(t=>t.id===it.token);
            const all=[...new Set([it.answer,...(d.labels||[]),...(d.items||[]).map(x=>x.answer)].map(x=>String(x||'').trim()).filter(Boolean))];
            const opts=hourraShuffle([String(it.answer||''),...hourraShuffle(all.filter(x=>x!==it.answer)).slice(0,7)]);
            html=`<div class="hourra-toolbar">${play}${progress}</div><div class="hourra-loto-prompt">${hourraImage(tok?.imageKey,tok?.label,'hourra-prompt-image')}${hourraImage(sign?.imageKey,sign?.label,'hourra-prompt-image')}</div><div class="hourra-choice-grid">${opts.map(v=>`<button class="hourra-answer" type="button" onclick="hourraSelectAnswer(this.dataset.value,this)" data-value="${hourraEsc(v)}">${hourraEsc(v)}</button>`).join('')}</div>`;
        }
    }else if(type==='association'){
        html=it?`<div class="hourra-toolbar">${play}${progress}</div>${associationPrompt(d,it)}<div class="hourra-choice-grid">${associationOptions(d,it).map(o=>`<button class="hourra-answer" data-value="${hourraEsc(o.id)}" onclick="hourraSelectAnswer(this.dataset.value,this)">${associationAnswer(o)}</button>`).join('')}</div>`:'<p>Inserisci gli item nel costruttore.</p>';
    }else if(type==='image_mystere'){
        html=`<div class="hourra-toolbar">${progress}</div>${mysteryMarkup(it)}<div id="mystery-finish"></div>`;
    }else if(type==='hourra_tense'){
            const itemImage=hourraAsset(it?.imageKey)?`<div class="hourra-tense-item-visual">${hourraImage(it.imageKey,it.text,'hourra-tense-item-image')}</div>`:'';
            html=`<div class="hourra-toolbar">${play}${progress}</div>${quizMode(d,it)==='hotspot'?quizHotMarkup(d,it):itemImage+`<div class="hourra-tense-choices">${quizSigns(d,it).map(s=>`<button class="hourra-answer hourra-tense-sign" onclick="hourraSelectAnswer('${hourraEsc(s.id)}',this)">${hourraImage(s.imageKey,s.label,'hourra-prompt-image')}<strong>${hourraEsc(s.label)}</strong></button>`).join('')}</div>`}`;
    }else if(type==='hourra_memory'||type==='memory_cartes'){
        if(type==='hourra_memory'){
            const options=memoryQuizOptions(d);
            html=`<div class="hourra-toolbar">${play}${progress}</div><div class="hourra-image-choice-grid">${options.map(p=>`<button type="button" class="hourra-answer hourra-image-answer" onclick="hourraSelectAnswer('${hourraEsc(p.id)}',this)">${hourraImage(p.imageKey,p.text,'hourra-choice-image')}</button>`).join('')}</div>`;
        }else{
            const pairs=d.pairs||[];
            if(!Array.isArray(hourraBoardState.cards))hourraBoardState={cards:hourraShuffle(pairs.flatMap(p=>[{id:p.id,kind:'left'},{id:p.id,kind:'right'}])),matched:[],open:[],locked:false};
            html=`<div class="hourra-memory-grid" style="--memory-rows:${Math.max(1,Math.ceil(hourraBoardState.cards.length/4))}" data-memory-shape="${memoryShape(d)}">${hourraBoardState.cards.map((c,i)=>{
                const p=pairs.find(p=>p.id===c.id)||{};
                const shown=hourraBoardState.open.includes(i)||hourraBoardState.matched.includes(c.id);
                return `<button type="button" class="hourra-card hourra-card-type-${c.kind} ${shown?'hourra-flipped':''} ${hourraBoardState.matched.includes(c.id)?'hourra-card-matched':''}" style="--memory-card-color:${memoryCardColor(d,c.kind)};--memory-card-ink:${memoryCardInk(memoryCardColor(d,c.kind))}" data-card="${i}" onclick="hourraFlipCard(${i})" ${hourraBoardState.matched.includes(c.id)?'disabled':''}>${shown?memoryFace(p,c.kind):memoryBack(d,c.kind)}</button>`;
            }).join('')}</div>`;
        }
    }else if(type==='hourra_timeline'||type==='quiz_simple'){
        if(type==='hourra_timeline'){
            if(!Array.isArray(hourraBoardState.placements))hourraBoardState={placements:Array((d.events||[]).length).fill(null)};
            const events=d.events||[],placed=new Set(hourraBoardState.placements.filter(Boolean));
            const bank=hourraShuffle(events.filter(e=>!placed.has(e.id)));
            html=`<p class="hourra-hint">Glisse les images sur la ligne du temps, ou choisis une image puis une case.</p><div id="hourra-event-bank" class="hourra-event-bank">${bank.map(e=>`<button type="button" class="hourra-event-tile" data-event="${hourraEsc(e.id)}" onclick="hourraChooseEvent('${hourraEsc(e.id)}')">${hourraImage(e.imageKey,e.text,'hourra-event-image')}<small>${hourraEsc(e.text)}</small></button>`).join('')}</div><div class="hourra-timeline" style="--timeline-count:${Math.max(1,events.length)};${timelineStyle(d)}"><div class="hourra-timeline-line"></div>${hourraBoardState.placements.map((id,i)=>{
                const e=events.find(e=>e.id===id);
                return `<div class="timeline-position"><button type="button" class="hourra-timeline-slot" data-slot="${i}" onclick="hourraPlaceEvent(${i})">${e?hourraImage(e.imageKey,e.text,'hourra-event-image')+`<small>${hourraEsc(e.text)}</small>`:'<span>+</span>'}</button><span class="hourra-slot-number">${i+1}</span><span class="timeline-label">${hourraEsc(events[i]?.timelineLabel||'')}</span></div>`;
            }).join('')}</div><button type="button" class="hourra-verify" onclick="hourraVerifyTimeline()">VÉRIFIER</button>`;
        }else{
            if(!it){stage.innerHTML='<p>Ajoute des questions dans le constructeur.</p>';return;}
            html=`<div class="hourra-toolbar">${play}${progress}</div><div class="hourra-timeline-question">${hourraImage(it.imageKey,'Image de la question','hourra-timeline-main-image')}${it.text?`<div class="simple-question">${hourraEsc(it.text)}</div>`:''}</div><div class="hourra-phrase-options">${(it.options||[]).map((opt,i)=>`<button class="hourra-answer" type="button" onclick="hourraSelectAnswer(${i},this)">${hourraEsc(opt)}</button>`).join('')}</div>`;
        }
    }
    stage.innerHTML=`<div class="hourra-activity hourra-${type} hourra-${curLvl}" style="${timelineStyle(d)}">${html}<p id="hourra-feedback" class="hourra-feedback" aria-live="polite"></p></div>`;
    if(type==='image_mystere'&&it?.pairs?.length&&status[curStep]!=='completed'&&mysteryState(it).matched.length===it.pairs.length)mysteryFinish(it);
    if(type==='memory_cartes')memoryFit(stage);
    if(lotoIsEasy())lotoFitLayout(stage);
    if(type==='hourra_tense'&&curLvl==='difficile'&&hourraBoardState.selected){
        stage.querySelector(`.hourra-pair-left[data-id="${CSS.escape(hourraBoardState.selected)}"]`)?.classList.add('hourra-selected');
    }
    if(type==='hourra_timeline')hourraInitTimelineDrag();
}
function hourraChoosePair(id) {
    if(hourraBoardState.matched?.includes(id))return;
    hourraBoardState.selected=id;
    document.querySelectorAll('.hourra-pair-left').forEach(el=>el.classList.toggle('hourra-selected',el.dataset.id===id));
}
function hourraMatchPair(id) {
    const selected=hourraBoardState.selected;
    if(!selected||hourraBoardState.matched?.includes(id))return;
    if(selected===id){
        hourraBoardState.matched.push(id);hourraBoardState.selected=null;playSound('global_ok');
        hourraSaveProgress();hourraRenderStep(document.getElementById('main-content'),document.getElementById('pool'));
        if(hourraBoardState.matched.length===(hourraLevelData().pairs||[]).length)hourraCompleteBoard();
    }else{hourraRecordError();hourraFeedback(false);}
}
function hourraFlipCard(index) {
    const s=hourraBoardState,c=s.cards?.[index];
    if(!c||s.locked||s.matched.includes(c.id)||s.open.includes(index))return;
    s.open.push(index);memoryPlay((hourraLevelData().pairs||[]).find(p=>p.id===c.id),c.kind);hourraRenderStep(document.getElementById('main-content'),document.getElementById('pool'));
    if(s.open.length===2){
        const [a,b]=s.open.map(i=>s.cards[i]);
        if(a.id===b.id&&a.kind!==b.kind){
            s.matched.push(a.id);s.open=[];s.locked=true;playSound('global_ok');hourraSaveProgress();
            setTimeout(()=>{
                if(getCurrentType()!=='memory_cartes'||hourraBoardState!==s)return;
                s.locked=false;hourraRenderStep(document.getElementById('main-content'),document.getElementById('pool'));
                if(s.matched.length===(hourraLevelData().pairs||[]).length)hourraCompleteBoard();
            },450);
        }else{
            s.locked=true;hourraRecordError();
            setTimeout(()=>{
                if(getCurrentType()!=='memory_cartes'||hourraBoardState!==s)return;
                s.open=[];s.locked=false;hourraRenderStep(document.getElementById('main-content'),document.getElementById('pool'));
            },850);
        }
    }
}
function hourraChooseEvent(id) {
    hourraSelectedEvent=id;
    document.querySelectorAll('.hourra-event-tile').forEach(el=>el.classList.toggle('hourra-selected',el.dataset.event===id));
}
function hourraPlaceEvent(slot) {
    const s=hourraBoardState,events=hourraLevelData().events||[];
    if(!s.placements||slot<0||slot>=s.placements.length)return;
    const previous=s.placements[slot];
    if(!hourraSelectedEvent){if(previous){s.placements[slot]=null;hourraRenderStep(document.getElementById('main-content'),document.getElementById('pool'));}return;}
    if(!events.some(e=>e.id===hourraSelectedEvent))return;
    s.placements=s.placements.map(id=>id===hourraSelectedEvent?null:id);
    s.placements[slot]=hourraSelectedEvent;hourraSelectedEvent='';
    hourraSaveProgress();hourraRenderStep(document.getElementById('main-content'),document.getElementById('pool'));
}
function hourraInitTimelineDrag() {
    const bank=document.getElementById('hourra-event-bank');if(!bank||typeof Sortable==='undefined')return;
    createSortable(bank,{group:{name:'hourra-events',pull:'clone',put:false},sort:false,animation:120,onStart:e=>hourraChooseEvent(e.item.dataset.event)});
    document.querySelectorAll('.hourra-timeline-slot').forEach(slot=>{
        createSortable(slot,{group:{name:'hourra-events',put:true},sort:false,animation:120,onAdd:e=>{
            const id=e.item.dataset.event,position=Number(e.to.dataset.slot);
            e.item.remove();hourraSelectedEvent=id;
            setTimeout(()=>hourraPlaceEvent(position),0);
        }});
    });
}
function hourraVerifyTimeline() {
    const expected=(hourraLevelData().events||[]).map(e=>e.id),actual=hourraBoardState.placements||[];
    if(actual.length!==expected.length||actual.some(x=>!x)){
        const fb=document.getElementById('hourra-feedback');if(fb)fb.textContent='Place toutes les images avant de vérifier.';return;
    }
    const ok=expected.every((id,i)=>id===actual[i]);
    if(ok){hourraFeedback(true);hourraCompleteBoard();}
    else{hourraRecordError();hourraFeedback(false);document.querySelectorAll('.hourra-timeline-slot').forEach((el,i)=>el.classList.toggle('hourra-wrong',actual[i]!==expected[i]));}
}
function hourraSolutions(type=getCurrentType(),level=curLvl) {
    const d=hourraLevelData(type,level);
    const line=(label,visual='')=>`<div class="hourra-solution-row">${visual}<span>${hourraEsc(label)}</span></div>`;
    if(lotoIsEasy(type,level)||type==='association')return `<div class="pair-solutions-grid" style="--pair-count:${Math.max(1,d.items?.length||0)}">${(d.items||[]).map((it,i)=>{
        const visual=type==='association'?`<div class="pair-link">${associationPrompt(d,it)}<span class="pair-arrow" aria-hidden="true">&#8594;</span><div class="pair-answer">${associationAnswer(associationChoices(d).find(o=>o.id===associationCorrect(d,it))||{})}</div></div>`:lotoAssignments(it).map(p=>{const sign=d.signs?.[Number(p.sign)];return `<div class="pair-link"><div class="pair-answer">${lotoCharacter(d,p.token,'pair-image')}</div><span class="pair-arrow" aria-hidden="true">&#8594;</span><div class="pair-answer">${hourraImage(sign?.imageKey,sign?.label,'pair-image')}</div></div>`;}).join('');
        return `<div class="pair-solution-card"><div class="pair-caption"><b>${i+1}.</b> ${type==='loto_directions'?hourraEsc(it.text):''}</div><div class="pair-links">${visual}</div></div>`;
    }).join('')}</div>`;
    if(type==='loto_directions')return (d.items||[]).map(it=>{
        const sign=d.signs?.[Number(it.sign)],token=d.tokens?.find(t=>t.id===it.token);
        return line(level==='facile'?it.text:it.answer,`${hourraImage(token?.imageKey,token?.label,'hourra-solution-image')}${hourraImage(sign?.imageKey,sign?.label,'hourra-solution-image')}`);
    }).join('');
    if(type==='hourra_tense')return `<div class="pair-solutions-grid">${(d.items||[]).map(it=>{const sign=quizSigns(d,it).find(v=>v.id===it.answer);return `<div class="pair-solution-card"><div class="pair-link"><div class="pair-answer">${quizMode(d,it)==='hotspot'?quizHotMarkup(d,it,true):hourraImage(sign?.imageKey,sign?.label,'pair-image')}</div><div class="pair-answer">${hourraEsc(it.text)}</div></div></div>`;}).join('')}</div>`;
    if(type==='image_mystere')return `<div class="pair-solutions-grid">${(d.items||[]).flatMap(it=>it.pairs.map(p=>`<div class="pair-solution-card"><div class="pair-link"><div class="mystery-solution" style="background:${mysteryColor(it.leftColor,'#FF9B38')}">${mysteryFace(p,'left')}</div><div class="mystery-solution" style="background:${mysteryColor(it.rightColor,'#E966B7')}">${mysteryFace(p,'right')}</div></div></div>`)).join('')}</div>`;
    if(type==='hourra_memory'||type==='memory_cartes')return `<div class="memory-solutions">${(type==='hourra_memory'?d.items||[]:d.pairs||[]).map(p=>`<div class="memory-solution">${type==='hourra_memory'?hourraImage(p.imageKey,p.text,'hourra-memory-image')+`<span>${hourraEsc(p.text)}</span>`:memoryFace(p,'left')+memoryFace(p,'right')}</div>`).join('')}</div>`;
    if(type==='hourra_timeline'||type==='quiz_simple')return `<div class="timeline-solutions ${type==='quiz_simple'?'simple-solutions':''}" style="${timelineStyle(d)}">${(type==='hourra_timeline'?d.events||[]:d.items||[]).map((e,i)=>`<div class="timeline-solution"><b class="timeline-solution-number">${i+1}</b>${hourraImage(e.imageKey,e.text||'','timeline-solution-image')}${type==='quiz_simple'&&e.text?`<strong>${hourraEsc(e.text)}</strong>`:''}<span>${hourraEsc(type==='quiz_simple'?e.options?.[e.correct]||'':e.text)}</span></div>`).join('')}</div>`;
    return '';
}

/* ---- Configurator: independent data and media for each Hourra level ---- */
function hourraOpenBuilder(level) {
    hourraEditorLevel=level;hourraEditorType=document.getElementById(level==='facile'?'type-f':'type-d').value;
    const modal=document.getElementById('hourra-modal');if(!modal)return;
    modal.classList.remove('hidden');hourraRenderBuilder();
}
function hourraCloseBuilder() {
    document.getElementById('hourra-modal')?.classList.add('hidden');
    refreshActivityAudioPanels();
    if(curLvl===hourraEditorLevel && getCurrentType()===hourraEditorType)startGame();
}
function hourraUpdate(group,index,field,value) {
    const d=hourraLevelData(hourraEditorType,hourraEditorLevel),row=d[group]?.[index];if(!row)return;
    if(field==='sign'||field==='correct')value=Number(value);
    if(field.startsWith('options.')){const j=Number(field.split('.')[1]);row.options[j]=value;}
    else row[field]=value;
}
function hourraUpdateLabels(value) {hourraLevelData(hourraEditorType,hourraEditorLevel).labels=value.split('\n').map(s=>s.trim()).filter(Boolean);}
function hourraAdd(group) {
    const d=hourraLevelData(hourraEditorType,hourraEditorLevel),n=d[group]?.length||0;
    if(!d[group])d[group]=[];
    const id=`h${Date.now()}_${n}`;
    const type=hourraEditorType,level=hourraEditorLevel;
    let row={id,text:'',imageKey:`hourra_${type}_${level}__${id}`,audioKey:`hourra_${type}_${level}__${id}_audio`};
    if(type==='loto_directions')Object.assign(row,{sign:0,token:d.tokens?.[0]?.id||'',answer:''});
    if(type==='association')Object.assign(row,{visuals:[],answerId:'',choiceMode:'all',choiceCount:4,manual:[]});
    if(type==='hourra_tense')row.answer=d.signs?.[0]?.id||'present';
    if(type==='image_mystere')row=mysteryNew(level,[]);
    if(group==='pairs')row=memoryNormalize({id,text:'',imageKey:`hourra_${type}_${level}__${id}`});
    if(type==='quiz_simple')Object.assign(row,{options:['','',''],correct:0});
    d[group].push(row);hourraRenderBuilder();
}
function hourraRemove(group,i) {hourraLevelData(hourraEditorType,hourraEditorLevel)[group]?.splice(i,1);hourraRenderBuilder();}
function hourraMove(group,i,dir) {const a=hourraLevelData(hourraEditorType,hourraEditorLevel)[group];const j=i+dir;if(!a||j<0||j>=a.length)return;[a[i],a[j]]=[a[j],a[i]];hourraRenderBuilder();}
function hourraInput(label,group,i,field,value,extra='') {
    return `<label class="hourra-editor-field"><span>${hourraEsc(label)}</span><input ${extra} value="${hourraEsc(value)}" oninput="hourraUpdate('${group}',${i},'${field}',this.value)"></label>`;
}
function hourraSelect(label,group,i,field,choices,value) {
    return `<label class="hourra-editor-field"><span>${hourraEsc(label)}</span><select onchange="hourraUpdate('${group}',${i},'${field}',this.value)">${choices.map(([v,t])=>`<option value="${hourraEsc(v)}" ${String(v)===String(value)?'selected':''}>${hourraEsc(t)}</option>`).join('')}</select></label>`;
}
function hourraAssetEditor(key,label,audio=false) {
    const src=hourraAsset(key,audio);
    return `<div class="hourra-editor-asset">${audio?'🎵':hourraImage(key,label,'hourra-editor-thumb')}<button type="button" onclick="${audio?'pickAud':'pickImg'}('${hourraEsc(key)}')">${src?'✓ Cambia':'＋ Carica'} ${audio?'audio':'immagine'}</button></div>`;
}
function hourraRowHeader(group,i,label) {return `<div class="hourra-editor-row-head"><b>${hourraEsc(label)} ${i+1}</b><div><button onclick="hourraMove('${group}',${i},-1)" title="Sposta sopra">↑</button><button onclick="hourraMove('${group}',${i},1)" title="Sposta sotto">↓</button><button onclick="hourraRemove('${group}',${i})" title="Elimina">✕</button></div></div>`;}
function hourraRenderBuilder() {
    const type=hourraEditorType,level=hourraEditorLevel,d=hourraLevelData(type,level);
    const title={association:'Association (Immagini / Etichette)',loto_directions:'Loto (Tombola)',hourra_tense:'Audio quiz',image_mystere:'Image mystère (Immagine nascosta)',
        hourra_memory:'Memory quiz',memory_cartes:'Memory cartes',hourra_timeline:'Ligne du temps (Linea del tempo)',quiz_simple:'Quiz simple (Quiz semplice)'}[type]||type;
    document.getElementById('hourra-builder-title').textContent=`${title} — ${level.toUpperCase()}`;
    let html='<p class="hourra-editor-note">I testi del documento sono precaricati. Carica i visual editoriali e, se disponibili, gli audio registrati. In mancanza di audio per un item viene utilizzata la voce francese del browser.</p>';
    if(lotoIsEasy(type,level)){
        html=lotoBuilderBoard(d);
    }else if(type==='association'){html=associationBuilder(d);
    }else if(type==='loto_directions'){
        html+='<h4>Pannelli di segnalazione (7)</h4><div class="hourra-editor-media-grid">'+(d.signs||[]).map((s,i)=>`<div class="hourra-editor-media">${hourraAssetEditor(s.imageKey,s.label)}${hourraInput('Nome pannello','signs',i,'label',s.label)}</div>`).join('')+'</div>';
        html+='<h4>Gettoni</h4><div class="hourra-editor-media-grid">'+(d.tokens||[]).map((t,i)=>`<div class="hourra-editor-media">${hourraAssetEditor(t.imageKey,t.label)}${hourraInput('Etichetta','tokens',i,'label',t.label)}</div>`).join('')+'</div>';
        if(level==='difficile')html+=`<h4>Etichette disponibili (una per riga)</h4><textarea class="hourra-editor-labels" oninput="hourraUpdateLabels(this.value)">${hourraEsc((d.labels||[]).join('\n'))}</textarea>`;
    }
    if(type==='hourra_tense')html+=quizGeneralEditor(d);
    if(type==='hourra_memory')html+=memoryQuizOrderEditor(d);
    if(type==='memory_cartes')html+=memoryColorEditor(d)+memoryBackEditor(d);
    if(false)html+=`<h4>Immagine di fondo da svelare</h4>${hourraAssetEditor(d.backgroundKey,'Immagine di fondo')}`;
    if(type==='hourra_timeline'||type==='quiz_simple')html+=timelineEditor(d,type);
    const group=(type==='memory_cartes')?'pairs':(type==='hourra_timeline'?'events':'items');
    html+=`<h4>${group==='pairs'?'Coppie':group==='events'?'Eventi in ordine cronologico':'Item'} (${d[group]?.length||0})</h4><div class="hourra-editor-rows">`;
    (d[group]||[]).forEach((it,i)=>{
        html+=`<div class="hourra-editor-item">${hourraRowHeader(group,i,group==='pairs'?'Coppia':group==='events'?'Evento':'Item')}<div class="hourra-editor-item-grid">`;
        if(lotoIsEasy(type,level)){
            html+=lotoBuilderItem(d,it,i);
        }else if(type==='image_mystere'){html+=mysteryEditor(it,i);
        }else if(type==='association'){html+=associationItem(d,it,i);
        }else if(type==='loto_directions'){
            html+=hourraInput('Testo / audio',group,i,'text',it.text);
            html+=hourraSelect('Pannello corretto',group,i,'sign',(d.signs||[]).map((s,j)=>[j,s.label]),it.sign);
            html+=hourraSelect('Gettone',group,i,'token',(d.tokens||[]).map(t=>[t.id,t.label]),it.token);
            if(level==='difficile')html+=hourraInput('Etichetta corretta',group,i,'answer',it.answer);
            html+=hourraAssetEditor(it.audioKey,'Audio item',true);
        }else if(type==='hourra_tense'){
            if(true){
                html+=hourraInput('Frase da ascoltare',group,i,'text',it.text);
                html+=quizHotEditor(d,it,i);if(quizMode(d,it)!=='hotspot')html+=hourraSelect('Risposta',group,i,'answer',quizSigns(d,it).map(v=>[v.id,v.label]),it.answer);
                html+=hourraAssetEditor(it.audioKey,'Audio item',true);
                if(quizMode(d,it)!=='hotspot')html+=hourraAssetEditor(it.imageKey,'Visual item (opzionale)');
            }else{
                html+=hourraInput('Colonna arancione',group,i,'left',it.left);
                html+=hourraInput('Colonna rosa',group,i,'right',it.right);
            }
        }else if(type==='hourra_memory'){
            html+=hourraInput('Testo / sintomo',group,i,'text',it.text);
            html+=hourraAssetEditor(it.imageKey,it.text);
            html+=hourraAssetEditor(it.audioKey,'Audio item',true);
        }else if(type==='memory_cartes'){html+=memoryEditor(it,i);
        }else if(type==='hourra_timeline'||type==='quiz_simple'){
            if(type==='hourra_timeline'){
                html+=hourraInput('Evento (ordine cronologico)',group,i,'text',it.text);
                html+=hourraInput('Etichetta temporale (facoltativa)',group,i,'timelineLabel',it.timelineLabel);
                html+=hourraAssetEditor(it.imageKey,it.text);
            }else{
                html+=hourraInput('Domanda (facoltativa)',group,i,'text',it.text);
                html+=hourraAssetEditor(it.imageKey,'Immagine della domanda');
                for(let j=0;j<3;j++)html+=hourraInput(`Frase ${j+1}`,group,i,`options.${j}`,it.options?.[j]||'');
                html+=hourraSelect('Risposta corretta',group,i,'correct',[[0,'Frase 1'],[1,'Frase 2'],[2,'Frase 3']],it.correct);
            }
        }
        html+='</div></div>';
    });
    html+=`</div><button class="hourra-editor-add" type="button" onclick="hourraAdd('${group}')">+ Aggiungi ${group==='pairs'?'coppia':group==='events'?'evento':'item'}</button>`;
    document.getElementById('hourra-builder-body').innerHTML=html;
}

function hourraDefaultConsigne(type,level) {
 const c={association:['Regarde et choisis la bonne réponse.','Regarde et choisis la bonne réponse.'],loto_directions:['Écoute et place le bon jeton sous la bonne image.','Écoute et place le bon jeton sous la bonne image.'],hourra_tense:['Écoute et choisis la bonne pancarte.','Écoute et choisis la bonne pancarte.'],image_mystere:['Choisis une carte orange et trouve la carte rose qui correspond.','Choisis une carte orange et trouve la carte rose qui correspond.'],hourra_memory:['Écoute et trouve l’image qui correspond.','Écoute et trouve l’image qui correspond.'],memory_cartes:['Retourne deux cartes et trouve les paires.','Retourne deux cartes et trouve les paires.'],hourra_timeline:['Regarde la ligne du temps et classe les événements du plus ancien au plus récent.','Regarde la ligne du temps et classe les événements du plus ancien au plus récent.'],quiz_simple:['Regarde l’image et choisis la bonne phrase.','Regarde l’image et choisis la bonne phrase.']};
 return (c[type]||['',''])[level==='facile'?0:1];
}

function hourraGoStep(direction){const i=curStep+direction;if(hourraIsType(getCurrentType())&&i>=0&&i<items.length)loadStep(i);}

// Mapper: proportional text fitting on actual resize, without rebuilding drag/drop state.
(() => {
    window.addEventListener('resize', scheduleDressingFit, {passive:true});
    window.addEventListener('orientationchange', scheduleDressingFit, {passive:true});
    if (typeof ResizeObserver !== 'undefined') {
        const main = document.getElementById('main-content');
        if (main) new ResizeObserver(scheduleDressingFit).observe(main);
    }
})();

// v46: shared audio configuration, independent by level, activity and item.
let activityAudioSettings = {};
const activityAudioSelection = {};
function activityAudioType(level) {
    return isPlayerMode() ? GAME_CONFIG.levels?.[level]?.type : document.getElementById('type-'+(level==='facile'?'f':'d'))?.value;
}
function activityAudioRawItems(level) {
    if (isPlayerMode()) return GAME_CONFIG.levels?.[level]?.items || [];
    const el = document.getElementById('items-list-'+(level==='facile'?'f':'d'));
    return String(el?.value.trim() || el?.placeholder || '').split(';').map(x=>x.trim()).filter(Boolean);
}
function activityAudioHash(text) {
    let h=2166136261;
    for (const c of String(text)) {h^=c.codePointAt(0);h=Math.imul(h,16777619);}
    return (h>>>0).toString(36);
}
function activityAudioFile(key) { return key ? (isPlayerMode() ? GAME_CONFIG.audio?.[key] : dbAud[key]) : ''; }
function activityAudioDescriptors(level=curLvl,type=activityAudioType(level)) {
    if (!type) return [];
    const prefix=`activity_${level}_${type}_`;
    const raw=activityAudioRawItems(level);
    const suffix=level==='facile'?'f':'d';
    const read=isPlayerMode()?GAME_CONFIG.levels?.[level]?.readEachSentence!==false:document.getElementById('read-step-'+suffix)?.checked!==false;
    const data=type==='phrase_rebus'?getPhraseLevelData(level):null;
    const full={key:prefix+'full',label:'Testo completo / audio generale',text:'',defaultMode:'none',full:true};
    let rows=[];
    if(type==='phrase_rebus') {
        if(data.layout==='multi') {
            full.key=data.multiAudioKey||phraseMultiAudioKey(level);
            full.text=phraseBuildCompleteText(data);
            full.defaultMode=(data.showFullAudio??!!activityAudioFile(full.key))?(activityAudioFile(full.key)?'file':'tts'):'none';
            rows=phraseMultiRows(data,level).map(r=>({key:r.key,label:`Blocco ${r.blockIndex+1} · Item ${r.label}`,text:r.text,row:true,defaultMode:phraseRowAudioMode(data,r.key)}));
        } else {
            rows=(data.items||[]).map((it,i)=>({key:it.audioKey||`phrase_${level}_${it.id}_audio`,label:`Item ${i+1}`,text:phraseCompletedSentence(it),defaultMode:activityAudioFile(it.audioKey)?'file':data.mode==='image'?'tts':'none',step:i}));
            full.text=rows.map(r=>r.text).join('\n');
        }
    } else if(type==='dressing') {
        full.key='dressing_full_audio_'+suffix;
        full.text=getDressingReadingText(level);
        full.defaultMode=activityAudioFile(full.key)?'file':full.text?'tts':'none';
    } else if(hourraIsType(type)) {
        const d=hourraLevelData(type,level);
        if(!hourraIsBoard(type,level)) {
            rows=(d.items||[]).map((it,i)=>({key:it.audioKey||prefix+'item_'+activityAudioHash(it.id||i),label:`Item ${i+1}`,text:String(it.text||''),defaultMode:activityAudioFile(it.audioKey)?'file':it.text?'tts':'none',step:i}));
            full.text=rows.map(r=>r.text).filter(Boolean).join('\n');
        }
    } else if(type==='crossword') {
        full.text=(cwClues||[]).map(c=>String(c.clue||c.definition||'').trim()).filter(Boolean).join('\n');
    } else if(type==='domino') {
        full.text=raw.join('. '); full.defaultMode=read?'tts':'none';
        full.legacyKey=raw[0]?raw[0]+'_audio':'';
        if(read&&activityAudioFile(full.legacyKey))full.defaultMode='file';
    } else if(type==='autocollantes') {
        // All boards are presented together: one optional reading for the activity.
        full.text='';
        const keys=Object.keys(autocollantesData[level]||{});
        full.legacyKey=keys[0]?keys[0]+'_audio':'';
        if(read&&activityAudioFile(full.legacyKey))full.defaultMode='file';
    } else {
        const seen={};
        rows=raw.map((word,i)=>{
            const hash=activityAudioHash(word), n=seen[hash]=(seen[hash]||0)+1;
            const text=type==='sentence_ordering'?word.split('/').map(x=>x.trim()).join(' '):type==='rebus'?String(rebusData[word]||word).replace(/[{}]/g,''):type==='anagramme'?word.replace(/\s*(['’])\s*/g,'$1'):word;
            const legacyKey=word+'_audio';
            return {key:prefix+'item_'+hash+'_'+n,legacyKey,label:`Item ${i+1}`,text,defaultMode:read?(activityAudioFile(legacyKey)?'file':'tts'):'none',step:i};
        });
        full.text=rows.map(r=>r.text).join('\n');
    }
    return [full,...rows];
}
function activityAudioResolved(d,level=curLvl,type=activityAudioType(level)) {
    if(!d)return {mode:'none',text:'',src:''};
    const all=isPlayerMode()?GAME_CONFIG.activityAudioSettings||{}:activityAudioSettings;
    const cfg=all[d.key]||{};
    const phrase=type==='phrase_rebus'?getPhraseLevelData(level):null;
    const mode=d.row?phraseRowAudioMode(phrase,d.key):(cfg.mode||d.defaultMode||'none');
    const text=d.row?String(phrase.rowAudioText?.[d.key]||'').trim()||d.text:String(cfg.text||'').trim()||d.text;
    const src=activityAudioFile(d.key)||(!cfg.noLegacy&&activityAudioFile(d.legacyKey))||'';
    return {mode,text,src};
}
function activityAudioFind(level,key) {return activityAudioDescriptors(level).find(d=>d.key===key);}
function activityAudioSetMode(level,key,mode) {
    const d=activityAudioFind(level,key);if(!d||!['none','tts','file'].includes(mode))return;
    phraseStopMultiPlayback();stopDressingAudio();
    if(d.row) (getPhraseLevelData(level).rowAudioMode||={})[key]=mode;
    else {const cfg=activityAudioSettings[key]||={};if(mode==='none'&&cfg.mode&&cfg.mode!=='none')cfg.lastMode=cfg.mode;cfg.mode=mode;}
    if(d.full&&activityAudioType(level)==='phrase_rebus'&&getPhraseLevelData(level).layout==='multi')getPhraseLevelData(level).showFullAudio=mode!=='none';
    renderActivityAudioPanel(level);
    if(level===curLvl)loadStep(curStep);
}
function activityAudioSetAllItems(level,mode) {
    if(!['none','tts'].includes(mode))return;
    phraseStopMultiPlayback();stopDressingAudio();
    for(const d of activityAudioDescriptors(level).slice(1)) {
        if(d.row)(getPhraseLevelData(level).rowAudioMode||={})[d.key]=mode;
        else (activityAudioSettings[d.key]||={}).mode=mode;
    }
    renderActivityAudioPanel(level);if(level===curLvl)loadStep(curStep);
}
function activityAudioSetText(level,key,text) {
    const d=activityAudioFind(level,key);if(!d)return;
    if(d.row)(getPhraseLevelData(level).rowAudioText||={})[key]=text;
    else (activityAudioSettings[key]||={}).text=text;
}
function activityAudioRemove(level,key) {
    const d=activityAudioFind(level,key);if(!d)return;
    delete dbAud[key];
    (activityAudioSettings[key]||={}).noLegacy=true;
    activityAudioSetMode(level,key,'tts');
}
function activityAudioPick(level,key) {
    if(!activityAudioFind(level,key))return;
    pickAud(key);
}
function activityAudioPreview(level,key) {
    const d=activityAudioFind(level,key);if(d)activityAudioPlay(d,level);
}
function activityAudioPlay(d,level=curLvl) {
    const a=activityAudioResolved(d,level);
    if(a.mode==='none')return;
    if(a.mode==='file'&&!a.src){alert('Audio indisponible.');return;}
    if(a.mode==='tts'&&!String(a.text||'').trim()){alert('Inserisci il testo da leggere nel configuratore.');return;}
    stopDressingAudio();
    if(hourraAudio){hourraAudio.pause();hourraAudio=null;}
    playPhraseAudioSelection(d.key,a.mode==='file'?a.src:null,a.text);
}
function activityAudioPlayKey(key) {const d=activityAudioFind(curLvl,key);if(d)activityAudioPlay(d);}
function activityAudioButton(d,klass='activity-audio-button') {
    if(!d||activityAudioResolved(d).mode==='none')return '';
    return `<button type="button" class="${klass}" data-phrase-row-audio="${phraseSafe(d.key)}" data-audio-label="${d.full?'le texte complet':'l’item'}" onclick="activityAudioPlayKey(this.dataset.phraseRowAudio)"><span class="phrase-audio-icon">▶</span> ÉCOUTE${d.full&&activityAudioDescriptors().length>1?' (texte)':''}</button>`;
}
function activityAudioStep(level=curLvl,idx=curStep) {return activityAudioDescriptors(level).find(d=>d.step===idx);}
function activityAudioFull(level=curLvl) {return activityAudioDescriptors(level)[0];}
function renderActivityAudioPanel(level) {
    if(isPlayerMode())return;
    const suffix=level==='facile'?'f':'d', host=document.getElementById('activity-audio-'+suffix);
    if(!host)return;
    const descriptors=activityAudioDescriptors(level), type=activityAudioType(level);
    if(!descriptors.length){host.innerHTML='';return;}
    // Do not replace a focused text editor while it is being typed into.
    if(host.contains(document.activeElement)&&document.activeElement.matches('textarea'))return;
    const rows=descriptors.slice(1);
    const chosen=rows.find(d=>d.key===activityAudioSelection[level])||rows[0];
    if(chosen)activityAudioSelection[level]=chosen.key;
    const card=d=>{
        const a=activityAudioResolved(d,level,type),key=phraseSafe(d.key);
        const missing=a.mode==='file'&&!a.src;
        return `<div class="activity-audio-card" data-audio-card="${key}"><strong>${phraseSafe(d.label)}</strong><label>Sorgente audio<select data-audio-mode="${key}" onchange="activityAudioSetMode('${level}',this.dataset.audioMode,this.value)"><option value="none" ${a.mode==='none'?'selected':''}>Nessuna lettura</option><option value="tts" ${a.mode==='tts'?'selected':''}>Sintetizzatore vocale (francese)</option><option value="file" ${a.mode==='file'?'selected':''}>File audio allegato</option></select></label><label>Testo da leggere (opzionale)<textarea rows="2" data-audio-text="${key}" oninput="activityAudioSetText('${level}',this.dataset.audioText,this.value)" placeholder="${phraseSafe(d.text||'Scrivi il testo da leggere')}">${phraseSafe(d.row?getPhraseLevelData(level).rowAudioText?.[d.key]||'':activityAudioSettings[d.key]?.text||'')}</textarea></label><div class="activity-audio-actions">${d.full&&type==='dressing'?`<button type="button" onclick="fillDressingReadingFromMapper('${level}')">Genera dal Mapper</button>`:''}<button type="button" data-audio-upload="${key}" onclick="activityAudioPick('${level}',this.dataset.audioUpload)">${a.src?'Sostituisci audio':'Carica audio'}</button><button type="button" data-phrase-row-audio="${key}" onclick="activityAudioPreview('${level}',this.dataset.phraseRowAudio)" ${a.mode==='none'||missing?'disabled':''}><span class="phrase-audio-icon">▶</span> Ascolta</button>${a.src?`<button type="button" data-audio-remove="${key}" onclick="activityAudioRemove('${level}',this.dataset.audioRemove)">Rimuovi</button>`:''}</div><small class="${missing?'activity-audio-warning':''}">${missing?'File audio da caricare':a.src?(a.mode==='file'?'File audio attivo':'File conservato, non utilizzato'):'Nessun file allegato'}</small></div>`;
    };
    host.innerHTML=card(descriptors[0])+(chosen?`<div class="activity-audio-actions"><button type="button" onclick="activityAudioSetAllItems('${level}','tts')">Sintetizzatore per tutti gli item</button><button type="button" onclick="activityAudioSetAllItems('${level}','none')">Disattiva tutti gli item</button></div><label class="activity-audio-item-label">Audio per singolo item (${rows.length})<select onchange="activityAudioSelection['${level}']=this.value;renderActivityAudioPanel('${level}')">${rows.map(d=>`<option value="${phraseSafe(d.key)}" ${d.key===chosen.key?'selected':''}>${phraseSafe(d.label+' — '+d.text.slice(0,65))}</option>`).join('')}</select></label>${card(chosen)}`:'<small>Attività a schermata unica: usa l’audio generale.</small>');
}
function refreshActivityAudioPanels(){if(!isPlayerMode()){renderActivityAudioPanel('facile');renderActivityAudioPanel('difficile');}}


/* v48 — Loto (Tombola), Facile: independent visible bank and required placements. */
let lotoAdvanceTimer=null, lotoLayoutObserver=null, lotoSelected=-1;
function lotoIsEasy(type=getCurrentType(),level=curLvl){return type==='loto_directions';}
function lotoAssignments(it){
    if(!it)return [];
    const a=Array.isArray(it.placements)&&it.placements.length?it.placements:[{token:it.token,sign:Number(it.sign)}];
    return it.lotoMode==='multi'?a:a.slice(0,1);
}
function lotoEnsureAssignments(it){
    if(!Array.isArray(it.placements)||!it.placements.length)it.placements=[{token:it.token||'',sign:Number(it.sign)||0}];
    return it.placements;
}
function lotoValidate(d){
    if(!d.signs?.length||!d.tokens?.length||!d.items?.length)return 'Inserisci almeno un’immagine, un personaggio e un item.';
    for(let i=0;i<d.items.length;i++){
        const it=d.items[i],a=lotoAssignments(it);
        if(!a.length||a.some(p=>!d.tokens.some(t=>t.id===p.token)||!Number.isInteger(Number(p.sign))||Number(p.sign)<0||Number(p.sign)>=d.signs.length))return `Item ${i+1}: associa ogni personaggio a una casella valida.`;
        if(new Set(a.map(p=>p.token)).size!==a.length)return `Item ${i+1}: scegli personaggi distinti.`;
        if(it.lotoMode==='multi'&&a.length<2)return `Item ${i+1}: aggiungi almeno due personaggi o scegli la modalità singola.`;
    }
    return '';
}
function lotoDone(it){
    const a=lotoAssignments(it);
    if(status[curStep]==='completed')return a.map((_,i)=>i);
    return (hourraBoardState.loto?.[String(curStep)]||[]).filter(i=>Number.isInteger(i)&&i>=0&&i<a.length);
}
function lotoCharacter(d,id,klass){
    const t=d.tokens?.find(t=>t.id===id);
    return hourraImage(t?.imageKey,t?.label||'Personnage',klass);
}
function lotoBoardMarkup(d,it,done,solution=false){
    const a=lotoAssignments(it);
    const cards=(d.signs||[]).map((s,i)=>{
        const placed=done.filter(j=>Number(a[j]?.sign)===i);
        const inside=placed.map(j=>`<div class="loto-placed-character">${lotoCharacter(d,a[j].token,'loto-placed-image')}</div>`).join('');
        const cls=`loto-drop${placed.length?' hourra-right':''}`;
        const drop=solution?`<div class="${cls}">${inside}</div>`:`<button type="button" class="${cls}" data-loto-sign="${i}" aria-label="Placer sous ${hourraEsc(s.label||i+1)}" onclick="lotoDrop(${i},this)" ${status[curStep]==='completed'?'disabled':''}>${inside}</button>`;
        return `<div class="loto-card"><div class="loto-visual">${hourraImage(s.imageKey,s.label,'loto-board-image')}</div>${drop}</div>`;
    }).join('');
    return `<div class="loto-board" style="--loto-cols:${Math.min(6,Math.max(1,(d.signs||[]).length))};--loto-rows:${Math.max(1,Math.ceil((d.signs||[]).length/6))}">${cards}</div>`;
}
// Bank indices refer to the common character list; saved progress still uses assignment indices.
function lotoAvailable(d,it,done=lotoDone(it)){
    const a=lotoAssignments(it);
    return (d.tokens||[]).map((t,i)=>({t,i,assignment:a.findIndex(p=>p.token===t.id)}))
        .filter(({assignment})=>(it?.lotoVisibility==='all'||assignment>=0)&&!done.includes(assignment));
}
function lotoGameMarkup(d,it){
    lotoSelected=-1;
    const done=lotoDone(it),pending=lotoAvailable(d,it,done);
    const bank=pending.map(({t,i})=>{
        return `<button type="button" class="hourra-token loto-character" data-loto-token="${i}" aria-label="${hourraEsc(t.label||'Personnage')}" aria-pressed="false" onclick="lotoChoose(${i})" onpointerdown="lotoPointer(event,${i})" ${status[curStep]==='completed'?'disabled':''}>${lotoCharacter(d,t.id,'loto-character-image')}</button>`;
    }).join('');
    return `<div class="loto-layout"><div class="loto-bank" style="--loto-pending:${Math.max(1,pending.length)}">${bank||'<span class="loto-complete-mark" aria-label="Terminé">✓</span>'}</div>${lotoBoardMarkup(d,it,done)}</div>`;
}
function lotoChoose(i){
    const d=hourraLevelData(),it=d.items?.[curStep];
    if(!lotoIsEasy()||hourraBusy||status[curStep]==='completed'||!lotoAvailable(d,it).some(p=>p.i===i))return;
    lotoSelected=i;
    document.querySelectorAll('.loto-character').forEach(el=>{const selected=Number(el.dataset.lotoToken)===i;el.classList.toggle('hourra-selected',selected);el.setAttribute('aria-pressed',String(selected));});
}
function lotoDrop(sign,el){
    if(!lotoIsEasy()||hourraBusy||status[curStep]==='completed'||lotoSelected<0)return;
    const d=hourraLevelData(),it=d.items?.[curStep],a=lotoAssignments(it),done=lotoDone(it);
    const chosen=lotoAvailable(d,it,done).find(p=>p.i===lotoSelected);
    if(!chosen)return;
    const i=chosen.assignment;
    lotoSelected=-1;
    document.querySelectorAll('.loto-character').forEach(b=>{b.classList.remove('hourra-selected');b.setAttribute('aria-pressed','false');});
    if(i<0||Number(a[i].sign)!==Number(sign)) {hourraFeedback(false,el);hourraRecordError();return;}
    done.push(i);(hourraBoardState.loto||={})[String(curStep)]=done;
    const layout=document.querySelector('.loto-layout');
    if(layout){layout.outerHTML=lotoGameMarkup(d,it);lotoFitLayout(document.getElementById('main-content'));}
    hourraFeedback(true);hourraSaveProgress();
    if(done.length===a.length){document.querySelectorAll('.loto-layout .loto-drop').forEach(b=>b.disabled=true);hourraCorrectStep();}else playSound('global_ok');
}
function lotoPointer(event,i){
    if(event.pointerType==='mouse'&&event.button!==0)return;
    if(hourraBusy||status[curStep]==='completed')return;
    lotoChoose(i);
    if(lotoSelected!==i)return;
    const source=event.currentTarget, x=event.clientX,y=event.clientY,pid=event.pointerId,step=curStep;
    let ghost=null;
    function move(e){
        if(e.pointerId!==pid)return;
        if(!ghost&&Math.hypot(e.clientX-x,e.clientY-y)>6){ghost=source.cloneNode(true);ghost.classList.add('loto-ghost');ghost.style.width=source.offsetWidth+'px';ghost.style.height=source.offsetHeight+'px';document.body.appendChild(ghost);}
        if(ghost){ghost.style.left=e.clientX+'px';ghost.style.top=e.clientY+'px';}
    }
    function cleanup(){window.removeEventListener('pointermove',move);window.removeEventListener('pointerup',up);window.removeEventListener('pointercancel',cancel);ghost?.remove();}
    function up(e){if(e.pointerId!==pid)return;const dragged=!!ghost;cleanup();if(!dragged||step!==curStep||!source.isConnected)return;
        const target=document.elementFromPoint(e.clientX,e.clientY)?.closest('.loto-drop[data-loto-sign]');
        if(target)lotoDrop(Number(target.dataset.lotoSign),target);
    }
    function cancel(e){if(e.pointerId===pid)cleanup();}
    window.addEventListener('pointermove',move);window.addEventListener('pointerup',up);window.addEventListener('pointercancel',cancel);
}
function lotoFitLayout(stage){
    lotoLayoutObserver?.disconnect();
    const layout=stage?.querySelector('.loto-layout'),board=layout?.querySelector('.loto-board');if(!board)return;
    function fit(){
        const n=board.children.length;if(!n)return;
        const w=board.clientWidth,h=board.clientHeight;if(!w||!h)return;
        const max=Math.min(n,w>=600?6:w>=480?5:w>=320?4:3);
        let cols=1,best=-1;
        for(let c=1;c<=max;c++){
            const rows=Math.ceil(n/c),cw=(w-(c-1)*6)/c,ch=(h-(rows-1)*6)/rows;
            const score=Math.min(cw,ch*.8);if(score>best){best=score;cols=c;}
        }
        if(stage.clientHeight<220)cols=max;
        board.style.setProperty('--loto-cols',cols);board.style.setProperty('--loto-rows',Math.ceil(n/cols));
        layout.style.setProperty('--loto-min-height',Math.ceil(n/cols)*76+(layout.clientWidth<=700?42:0)+'px');
    }
    fit();if(typeof ResizeObserver!=='undefined'){lotoLayoutObserver=new ResizeObserver(fit);lotoLayoutObserver.observe(board);lotoLayoutObserver.observe(stage);}
}
function lotoSolutionMarkup(d,index){
    const n=d.items?.length||0;if(!n)return '';
    const i=Math.max(0,Math.min(n-1,index)),it=d.items[i],a=lotoAssignments(it);
    return `<div class="loto-solution-nav"><button type="button" onclick="lotoSolutionStep(${i-1})" ${i===0?'disabled':''} aria-label="Solution précédente">‹</button><strong>Item ${i+1} / ${n}</strong><button type="button" onclick="lotoSolutionStep(${i+1})" ${i===n-1?'disabled':''} aria-label="Solution suivante">›</button></div><p class="loto-solution-text">${hourraEsc(it.text)}</p>${lotoBoardMarkup(d,it,a.map((_,j)=>j),true)}`;
}
function lotoSolutionStep(i){const host=document.getElementById('loto-solutions-board');if(host)host.innerHTML=lotoSolutionMarkup(hourraLevelData(),i);}
function lotoBuilderBoard(d){
    return '<p class="hourra-editor-note">Il tabellone è comune a tutti gli item del livello selezionato. Carica le immagini e i personaggi; per ogni item scegli quali personaggi mostrare e, separatamente, quali devono essere collocati nelle caselle corrette.</p>'+['signs','tokens'].map(group=>{
        const isSign=group==='signs',name=isSign?'immagine':'personaggio';
        return `<h4>${isSign?'Immagini del tabellone':'Personaggi da trascinare'} (${d[group]?.length||0})</h4><div class="hourra-editor-media-grid">${(d[group]||[]).map((v,i)=>`<div class="hourra-editor-media">${hourraAssetEditor(v.imageKey,v.label)}${hourraInput('Nome '+name,group,i,'label',v.label,'onchange="hourraRenderBuilder()"')}<button type="button" class="loto-editor-delete" onclick="lotoRemoveMedia('${group}',${i})">Elimina ${name}</button></div>`).join('')}</div><button type="button" class="hourra-editor-add" onclick="lotoAddMedia('${group}')">+ Aggiungi ${name}</button>`;
    }).join('');
}
function lotoBuilderItem(d,it,i){
    const multi=it.lotoMode==='multi',a=lotoAssignments(it);
    return `${hourraInput('Testo / audio','items',i,'text',it.text)}${hourraAssetEditor(it.audioKey,'Audio item',true)}<div class="loto-editor-assignments"><label class="hourra-editor-field"><span>Personaggi visibili</span><select onchange="lotoSetVisibility(${i},this.value)"><option value="required" ${it.lotoVisibility!=='all'?'selected':''}>Solo quelli richiesti (uno o più)</option><option value="all" ${it.lotoVisibility==='all'?'selected':''}>Tutti i personaggi</option></select></label><p class="hourra-editor-note">Con tutti i personaggi visibili, quelli non associati sono distrattori e non devono essere trascinati.</p><label class="hourra-editor-field"><span>Risposte richieste</span><select onchange="lotoSetMode(${i},this.value)"><option value="single" ${!multi?'selected':''}>Un personaggio</option><option value="multi" ${multi?'selected':''}>Più personaggi</option></select></label>${a.map((p,j)=>`<div class="loto-editor-assignment"><label class="hourra-editor-field"><span>Personaggio corretto ${j+1}</span><select onchange="lotoUpdateAssignment(${i},${j},'token',this.value)">${(d.tokens||[]).map(t=>`<option value="${hourraEsc(t.id)}" ${t.id===p.token?'selected':''} ${a.some((q,k)=>k!==j&&q.token===t.id)?'disabled':''}>${hourraEsc(t.label)}</option>`).join('')}</select></label><label class="hourra-editor-field"><span>Casella corretta</span><select onchange="lotoUpdateAssignment(${i},${j},'sign',this.value)">${(d.signs||[]).map((v,k)=>`<option value="${k}" ${Number(p.sign)===k?'selected':''}>${hourraEsc(v.label)}</option>`).join('')}</select></label>${multi&&a.length>1?`<button type="button" class="loto-editor-delete" onclick="lotoRemoveAssignment(${i},${j})" aria-label="Elimina associazione">✕</button>`:''}</div>`).join('')}${multi?`<button type="button" class="hourra-editor-add" onclick="lotoAddAssignment(${i})" ${a.length>=(d.tokens||[]).length?'disabled':''}>+ Aggiungi risposta richiesta</button>`:''}</div>`;
}
function lotoEditorData(){return hourraLevelData('loto_directions',hourraEditorLevel);}
function lotoAddMedia(group){
    const d=lotoEditorData(),id='loto_'+Date.now()+'_'+Math.random().toString(36).slice(2,7);
    (d[group]||=[]).push({id,label:(group==='signs'?'Immagine ':'Personaggio ')+(d[group].length+1),imageKey:`hourra_${hourraEditorType}_${hourraEditorLevel}__${id}`});hourraRenderBuilder();
}
function lotoRemoveMedia(group,i){
    const d=lotoEditorData(),v=d[group]?.[i];if(!v)return;
    if(d[group].length<=1){alert('Mantieni almeno un elemento.');return;}
    const all=(d.items||[]).flatMap(it=>lotoEnsureAssignments(it));
    if(all.some(p=>group==='signs'?Number(p.sign)===i:p.token===v.id)){alert('Elemento utilizzato in uno step. Modifica prima le associazioni.');return;}
    d[group].splice(i,1);if(group==='signs')all.forEach(p=>{if(Number(p.sign)>i)p.sign=Number(p.sign)-1;});
    hourraRenderBuilder();
}
function lotoSetVisibility(i,value){const it=lotoEditorData().items[i];if(it)it.lotoVisibility=value==='all'?'all':'required';hourraRenderBuilder();}
function lotoSetMode(i,mode){
    const d=lotoEditorData(),it=d.items[i],a=lotoEnsureAssignments(it);it.lotoMode=mode;
    if(mode==='multi'&&a.length<2){const next=d.tokens.find(t=>!a.some(p=>p.token===t.id));if(next)a.push({token:next.id,sign:0});}
    hourraRenderBuilder();
}
function lotoUpdateAssignment(i,j,field,value){const a=lotoEnsureAssignments(lotoEditorData().items[i]);if(a[j]){if(field==='token'){const other=a.findIndex((p,k)=>k!==j&&p.token===value);if(other>=0)a[other].token=a[j].token;}a[j][field]=field==='sign'?Number(value):value;}if(field==='token')hourraRenderBuilder();}
function lotoAddAssignment(i){const d=lotoEditorData(),a=lotoEnsureAssignments(d.items[i]),t=d.tokens.find(t=>!a.some(p=>p.token===t.id));if(t){a.push({token:t.id,sign:0});hourraRenderBuilder();}}
function lotoRemoveAssignment(i,j){const a=lotoEnsureAssignments(lotoEditorData().items[i]);if(a.length>1){a.splice(j,1);hourraRenderBuilder();}}

// Each activity/level owns its media keys. Copy legacy assets without deleting originals.
function hourraIsolateAssets(data, images, audio, settings={}) {
    for (const type of ['loto_directions','association','hourra_tense','image_mystere','hourra_memory','memory_cartes','hourra_timeline','quiz_simple']) {
        for (const level of ['facile','difficile']) {
            const d=data[type]?.[level]; if(!d) continue;
            if(type==='association') associationNormalize(d);
            const prefix=`hourra_${type}_${level}__`;
            const visit=(node)=>{
                if(!node || typeof node!=='object') return;
                for(const [field,value] of Object.entries(node)) {
                    if((/(?:imageKey|backgroundKey|audioKey)$/i.test(field)) && typeof value==='string' && value && !value.startsWith(prefix)) {
                        const key=prefix+value;
                        const store=/audioKey$/i.test(field)?audio:images;
                        if(store[key]===undefined && store[value]!==undefined) store[key]=store[value];
                        if(field==='audioKey' && settings[key]===undefined && settings[value]!==undefined) settings[key]=structuredClone(settings[value]);
                        node[field]=key;
                    } else if(value && typeof value==='object') visit(value);
                }
            };
            visit(d);
        }
    }
}
function associationEmpty(){return {visuals:[],choices:[],items:[]};}
function associationNormalize(d){
 if(!d.visuals){d.visuals=[...(d.tokens||[]),...(d.signs||[])].map((v,i)=>({...v,id:'visual_'+i}));
 (d.items||[]).forEach(it=>{it.visuals=[];const t=(d.tokens||[]).findIndex(v=>v.id===it.token);if(t>=0)it.visuals.push('visual_'+t);if(d.signs?.[Number(it.sign)])it.visuals.push('visual_'+((d.tokens||[]).length+Number(it.sign)));});}
 if(!d.choices){d.choices=[...new Set([...(d.labels||[]),...(d.items||[]).map(it=>it.answer)].filter(Boolean))].map((label,i)=>({id:'answer_'+i,label,kind:'text'}));}
 (d.items||[]).forEach(it=>{if(it.answerId===undefined)it.answerId=d.choices.find(o=>o.label===it.answer)?.id||'';});return d;
}
function associationMigrate(cfg){if(!hourraData.association){hourraData.association={facile:associationEmpty(),difficile:associationNormalize(structuredClone(hourraData.loto_directions?.difficile||associationEmpty()))};if(cfg.levels?.difficile?.type==='loto_directions')cfg.levels.difficile.type='association';}}
function associationChoices(d){return associationNormalize(d).choices;}
function associationCorrect(d,it){associationNormalize(d);return it.answerId;}
function associationPrompt(d,it){associationNormalize(d);return `<div class="hourra-loto-prompt association-prompt">${(it.visuals||[]).map(id=>d.visuals.find(v=>v.id===id)).filter(Boolean).map(v=>hourraImage(v.imageKey,v.label,'hourra-prompt-image')).join('')}</div>`;}
function associationAnswer(o){return o.kind==='image'?hourraImage(o.imageKey,o.label,'hourra-choice-image'):hourraEsc(o.label);}
function associationOptions(d,it){const all=associationChoices(d),correct=all.find(o=>o.id===it.answerId),others=all.filter(o=>o!==correct);let list=it.choiceMode==='manual'?others.filter(o=>(it.manual||[]).includes(o.id)):it.choiceMode==='random'?hourraShuffle(others).slice(0,Math.max(1,Number(it.choiceCount)||4)-1):others;return hourraShuffle([...(correct?[correct]:[]),...list]);}
function associationData(){return associationNormalize(hourraLevelData('association',hourraEditorLevel));}
function associationAdd(group){const d=associationData(),id='a'+Date.now()+'_'+Math.random().toString(36).slice(2,7);d[group].push({id,label:'',kind:'text',imageKey:`hourra_${hourraEditorType}_${hourraEditorLevel}__${id}`});hourraRenderBuilder();}
function associationRemove(group,i){const d=associationData(),id=d[group][i].id;d[group].splice(i,1);d.items.forEach(it=>{it.visuals=(it.visuals||[]).filter(v=>v!==id);it.manual=(it.manual||[]).filter(v=>v!==id);if(it.answerId===id)it.answerId='';});hourraRenderBuilder();}
function associationSet(i,field,value){associationData().items[i][field]=value;hourraRenderBuilder();}
function associationToggle(i,field,id,checked){const it=associationData().items[i],a=new Set(it[field]||[]);checked?a.add(id):a.delete(id);it[field]=[...a];}
function associationBuilder(d){associationNormalize(d);return ['visuals','choices'].map(group=>`<h4>${group==='visuals'?'Immagini disponibili':'Risposte disponibili'}</h4><div class="hourra-editor-media-grid">${d[group].map((v,i)=>`<div class="hourra-editor-media">${hourraInput('Etichetta',group,i,'label',v.label,'onchange="hourraRenderBuilder()"')}${group==='choices'?`<select onchange="hourraUpdate('choices',${i},'kind',this.value);hourraRenderBuilder()"><option value="text" ${v.kind!=='image'?'selected':''}>Testo</option><option value="image" ${v.kind==='image'?'selected':''}>Immagine</option></select>`:''}${group==='visuals'||v.kind==='image'?hourraAssetEditor(v.imageKey,v.label):''}<button class="loto-editor-delete" onclick="associationRemove('${group}',${i})">Elimina</button></div>`).join('')}</div><button class="hourra-editor-add" onclick="associationAdd('${group}')">+ Aggiungi ${group==='visuals'?'immagine':'risposta'}</button>`).join('');}
function associationItem(d,it,i){associationNormalize(d);const checks=(group,field)=>d[group].map(v=>`<label><input type="checkbox" ${(it[field]||[]).includes(v.id)?'checked':''} onchange="associationToggle(${i},'${field}','${hourraEsc(v.id)}',this.checked)"> ${hourraEsc(v.label||v.id)}</label>`).join('');return `${hourraInput('Testo / audio','items',i,'text',it.text)}${hourraAssetEditor(it.audioKey,'Audio',true)}<div class="association-editor-checks"><b>Immagini dello step</b>${checks('visuals','visuals')}</div>${hourraSelect('Risposta corretta','items',i,'answerId',[['','Seleziona'],...d.choices.map(v=>[v.id,v.label||v.id])],it.answerId)}<label>Risposte visibili<select onchange="associationSet(${i},'choiceMode',this.value)">${[['all','Tutte'],['random','Casuali'],['manual','Manuali']].map(([v,t])=>`<option value="${v}" ${(it.choiceMode||'all')===v?'selected':''}>${t}</option>`).join('')}</select></label>${it.choiceMode==='random'?`<label>Numero risposte<input type="number" min="2" value="${Number(it.choiceCount)||4}" onchange="associationSet(${i},'choiceCount',this.value)"></label>`:''}${it.choiceMode==='manual'?`<div class="association-editor-checks"><b>Distrattori (la risposta corretta è sempre inclusa)</b>${checks('choices','manual')}</div>`:''}`;}
function associationValidate(d){associationNormalize(d);if(!d.items.length)return 'Aggiungi almeno un item.';for(const [i,it] of d.items.entries()){if(!it.visuals?.length||it.visuals.some(id=>!hourraAsset(d.visuals.find(v=>v.id===id)?.imageKey)))return `Item ${i+1}: carica e seleziona almeno una immagine.`;if(!d.choices.some(o=>o.id===it.answerId))return `Item ${i+1}: seleziona la risposta corretta.`;const opts=associationOptions(d,it);if(opts.length<2)return `Item ${i+1}: servono almeno due risposte.`;if(opts.some(o=>o.kind==='image'?!hourraAsset(o.imageKey):!o.label.trim()))return `Item ${i+1}: completa le risposte.`;}return '';}

function fitPairSolutions(){
 const grid=document.querySelector('#end-screen.solutions-visible .pair-solutions-grid');if(!grid)return;
 const n=grid.children.length;if(!n)return;
 const w=grid.clientWidth,h=grid.clientHeight;if(!w||!h)return;
 let best=-1,cols=1;
 for(let c=1;c<=n;c++){const r=Math.ceil(n/c),cw=(w-6*(c-1))/c,ch=(h-6*(r-1))/r;const score=Math.min(cw/1.5,ch)*(r>2?.88:1);if(score>best){best=score;cols=c;}}
 grid.style.setProperty('--pair-cols',cols);grid.style.setProperty('--pair-rows',Math.ceil(n/cols));
}
window.addEventListener('resize',fitPairSolutions);
if(typeof ResizeObserver!=='undefined')window.addEventListener('load',()=>{const el=document.getElementById('exercise-preview')||document.getElementById('end-screen');if(el)new ResizeObserver(fitPairSolutions).observe(el);});
function mysteryNew(level,pairs){const id='m'+Date.now()+'_'+Math.random().toString(36).slice(2,8);return {id,backgroundKey:`hourra_image_mystere_${level}__${id}_bg`,leftColor:'#FF9B38',rightColor:'#E966B7',fontSize:18,leftOrder:'manual',rightOrder:'random',pairs:structuredClone(pairs).map((p,i)=>({...p,id:'p'+i,leftKind:'text',rightKind:'text',leftImageKey:`hourra_image_mystere_${level}__${id}_l${i}`,rightImageKey:`hourra_image_mystere_${level}__${id}_r${i}`}))};}
function mysteryMigrate(cfg){if(hourraData.image_mystere)return;const defaults=makeDefaultHourraData();hourraData.image_mystere=defaults.image_mystere;const old=hourraData.hourra_tense?.difficile;if(old?.pairs){const it=mysteryNew('difficile',old.pairs);it.backgroundKey=old.backgroundKey||it.backgroundKey;hourraData.image_mystere.difficile.items=[it];hourraData.hourra_tense.difficile=structuredClone(hourraData.hourra_tense.facile);if(cfg.levels?.difficile?.type==='hourra_tense')cfg.levels.difficile.type='image_mystere';}}
function mysteryColor(v,f){return /^#[0-9a-f]{6}$/i.test(v||'')?v:f;}
function mysteryFace(p,side){return p[side+'Kind']==='image'?hourraImage(p[side+'ImageKey'],p[side],'mystery-image'):hourraEsc(p[side]);}
function mysteryState(it){const all=hourraBoardState.mystery||={};return all[it.id]||=( {left:it.leftOrder==='random'?hourraShuffle(it.pairs.map(p=>p.id)):it.pairs.map(p=>p.id),right:it.rightOrder==='random'?hourraShuffle(it.pairs.map(p=>p.id)):it.pairs.map(p=>p.id),matched:[],selected:null});}
function mysteryMarkup(it){if(!it?.pairs?.length)return '<p>Configura le coppie.</p>';const st=mysteryState(it),bg=hourraAsset(it.backgroundKey);return `<div class="mystery-board" style="--mystery-rows:${it.pairs.length};--mystery-font:${Math.max(10,Math.min(40,Number(it.fontSize)||18))}px;--mystery-left:${mysteryColor(it.leftColor,'#FF9B38')};--mystery-right:${mysteryColor(it.rightColor,'#E966B7')}">${bg?`<img class="mystery-bg" src="${hourraEsc(bg)}" alt="">`:''}${['left','right'].map(side=>`<div class="mystery-column">${st[side].map(id=>{const p=it.pairs.find(p=>p.id===id);if(!p)return '';const done=st.matched.includes(id)||status[curStep]==='completed';return `<button data-pair="${hourraEsc(id)}" class="mystery-card mystery-${side} ${done?'mystery-done':''} ${side==='left'&&st.selected===id?'hourra-selected':''}" ${done?'disabled':''} onclick="mysteryClick('${side}','${hourraEsc(id)}',this)">${mysteryFace(p,side)}</button>`;}).join('')}</div>`).join('')}</div>`;}
function mysteryClick(side,id,el){if(hourraBusy||status[curStep]==='completed')return;const it=hourraLevelData().items[curStep],st=mysteryState(it);if(st.matched.includes(id))return;if(side==='left'){const fb=document.getElementById('hourra-feedback');if(fb)fb.textContent='';st.selected=id;document.querySelectorAll('.mystery-left').forEach(b=>b.classList.remove('hourra-selected'));el.classList.add('hourra-selected');return;}if(!st.selected)return;if(st.selected!==id){hourraRecordError();hourraFeedback(false,el);st.selected=null;document.querySelectorAll('.mystery-left').forEach(b=>b.classList.remove('hourra-selected'));return;}st.matched.push(id);st.selected=null;const fb=document.getElementById('hourra-feedback');if(fb)fb.textContent='';document.querySelectorAll('.mystery-card').forEach(b=>{b.classList.remove('hourra-selected');if(b.dataset.pair===id){b.disabled=true;b.classList.add('mystery-done');}});hourraSaveProgress();if(st.matched.length===it.pairs.length)mysteryFinish(it);else playSound('global_ok');}
function mysteryEdit(i,j,k,v,refresh=false){const it=hourraLevelData(hourraEditorType,hourraEditorLevel).items[i];(j<0?it:it.pairs[j])[k]=v;if(refresh)hourraRenderBuilder();}
function mysteryPair(i,j,dir){const it=hourraLevelData(hourraEditorType,hourraEditorLevel).items[i];if(j<0){const p=mysteryNew(hourraEditorLevel,[{left:'',right:''}]).pairs[0];p.id='p'+Date.now();it.pairs.push(p);}else if(dir===0)it.pairs.splice(j,1);else if(it.pairs[j+dir])[it.pairs[j],it.pairs[j+dir]]=[it.pairs[j+dir],it.pairs[j]];hourraRenderBuilder();}
function mysteryClear(key){delete dbImg[key];hourraRenderBuilder();}
function mysteryEditor(it,i){return `<div class="mystery-editor"><b>Immagine di fondo</b>${hourraAssetEditor(it.backgroundKey,'Sfondo')}<button onclick="mysteryClear('${it.backgroundKey}')">Elimina immagine</button><label>Dimensione testo <input type="number" min="10" max="40" value="${it.fontSize}" onchange="mysteryEdit(${i},-1,'fontSize',this.value)"></label>${['left','right'].map(side=>`<label>Colonna ${side==='left'?'sinistra':'destra'} <input type="color" value="${mysteryColor(it[side+'Color'],side==='left'?'#FF9B38':'#E966B7')}" onchange="mysteryEdit(${i},-1,'${side}Color',this.value)"><select onchange="mysteryEdit(${i},-1,'${side}Order',this.value)"><option value="manual" ${it[side+'Order']==='manual'?'selected':''}>Ordine manuale</option><option value="random" ${it[side+'Order']==='random'?'selected':''}>Casuale</option></select></label>`).join('')}${it.pairs.map((p,j)=>`<div class="mystery-editor-pair"><b>Coppia ${j+1}</b><button onclick="mysteryPair(${i},${j},-1)">↑</button><button onclick="mysteryPair(${i},${j},1)">↓</button><button onclick="mysteryPair(${i},${j},0)">✕</button>${['left','right'].map(side=>`<label>${side==='left'?'Sinistra':'Destra'}<select onchange="mysteryEdit(${i},${j},'${side}Kind',this.value,true)"><option value="text" ${p[side+'Kind']!=='image'?'selected':''}>Testo</option><option value="image" ${p[side+'Kind']==='image'?'selected':''}>Immagine</option></select><input value="${hourraEsc(p[side])}" oninput="mysteryEdit(${i},${j},'${side}',this.value)">${p[side+'Kind']==='image'?hourraAssetEditor(p[side+'ImageKey'],p[side]):''}</label>`).join('')}</div>`).join('')}<button class="hourra-editor-add" onclick="mysteryPair(${i},-1,0)">+ Aggiungi coppia</button></div>`;}
function mysteryValidate(d){if(!d.items?.length)return 'Image mystère: aggiungi uno step.';for(const it of d.items){if(!hourraAsset(it.backgroundKey)||!it.pairs.length)return 'Image mystère: carica lo sfondo e aggiungi coppie.';for(const p of it.pairs)for(const side of ['left','right'])if(p[side+'Kind']==='image'?!hourraAsset(p[side+'ImageKey']):!p[side]?.trim())return 'Image mystère: completa tutte le tessere.';}return '';}

function mysteryFinish(it){
 hourraBusy=true;playSound('global_ok');const step=curStep,level=curLvl,host=document.getElementById('mystery-finish');if(!host)return;
 const fb=document.getElementById('hourra-feedback');if(fb)fb.textContent='';host.innerHTML='<button type="button" class="hourra-verify">Continuer</button>';
 const next=()=>{if(curStep!==step||curLvl!==level||getCurrentType()!=='image_mystere'||!host.isConnected)return;host.remove();hourraCorrectStep();};
 host.querySelector('button').onclick=next;
}
function quizHotData(d,it){const owner=!it||quizInherited(it)||it.hotScope==='common'?d:it;owner.hotAreas||=[];owner.hotImageKey||=`hourra_hourra_tense_${hourraEditorLevel||curLvl}__hot_${owner===d?'common':it?.id||Math.random().toString(36).slice(2)}`;return owner;}
function quizHotMarkup(d,it,solution=false){const o=quizHotData(d,it),src=hourraAsset(o.hotImageKey);if(!src)return '<p>Carica una immagine interattiva.</p>';return `<div class="quiz-hot-frame"><img src="${hourraEsc(src)}" alt="Illustration">${o.hotAreas.filter(a=>!solution||a.id===it.hotAnswer).map(a=>`<button type="button" aria-label="${hourraEsc(a.label||a.id)}" class="quiz-hot-area ${solution?'quiz-hot-solution':(quizInherited(it)?d.hotVisible:it.hotVisible)?'quiz-hot-visible':''}" style="left:${a.x}%;top:${a.y}%;width:${a.w}%;height:${a.h}%;border-radius:${a.shape==='circle'?'50%':'4px'}" ${solution?'disabled':`onclick="hourraSelectAnswer('${a.id}',this)"`}></button>`).join('')}</div>`;}
function quizHotEdit(i,k,v){const d=hourraLevelData(hourraEditorType,hourraEditorLevel),it=d.items[i];it[k]=v;hourraRenderBuilder();}
function quizHotArea(i,j,k,v){const d=hourraLevelData(hourraEditorType,hourraEditorLevel),it=d.items[i],o=quizHotData(d,it);if(j<0)o.hotAreas.push({id:'h'+Date.now(),label:'Area '+(o.hotAreas.length+1),x:10,y:10,w:25,h:25,shape:'rect'});else if(k==='remove')o.hotAreas.splice(j,1);else o.hotAreas[j][k]=['x','y','w','h'].includes(k)?Math.max(0,Math.min(100,Number(v)||0)):v;hourraRenderBuilder();}
function quizInherited(it){return !it?.quizMode||it.quizMode==='inherit';}
function quizMode(d,it){return quizInherited(it)?(d.quizMode||'separate'):it.quizMode;}
function quizSigns(d,it){return it?.quizMode==='separate'&&it.quizSigns?it.quizSigns:(d.signs||[]);}
function quizGeneralMode(v){const d=hourraLevelData(hourraEditorType,hourraEditorLevel);d.quizMode=v;for(const it of d.items||[])if(!it.quizMode||it.quizMode==='separate'&&!it.quizSigns)it.quizMode='inherit';hourraRenderBuilder();}
function quizOwnerEdit(i,k,v){const d=hourraLevelData(hourraEditorType,hourraEditorLevel);quizHotData(d,d.items[i])[k]=v;hourraRenderBuilder();}
function quizSignEdit(i,j,k,v){const d=hourraLevelData(hourraEditorType,hourraEditorLevel),it=d.items[i],arr=i<0?d.signs:it.quizSigns;if(j<0){const id='s'+Date.now();arr.push({id,label:'',imageKey:`hourra_hourra_tense_${hourraEditorLevel}__${i<0?'general':it.id}_${id}`});}else if(k==='remove'){arr.splice(j,1);}else arr[j][k]=v;hourraRenderBuilder();}
function quizSignEditor(d,it,i){const arr=quizSigns(d,it);return `<div class="hourra-editor-media-grid">${arr.map((a,j)=>`<div class="hourra-editor-media">${hourraAssetEditor(a.imageKey,a.label)}<label>Testo <input value="${hourraEsc(a.label)}" onchange="quizSignEdit(${i},${j},'label',this.value)"></label><button onclick="quizSignEdit(${i},${j},'remove')">Elimina</button></div>`).join('')}</div><button onclick="quizSignEdit(${i},-1)">+ Aggiungi immagine</button>`;}
function quizGeneralEditor(d){return `<h4>Immagine interattiva</h4><div class="quiz-general"><label>Modalità generale <select onchange="quizGeneralMode(this.value)"><option value="separate">Immagini separate</option><option value="hotspot" ${d.quizMode==='hotspot'?'selected':''}>Immagine unica con aree cliccabili</option></select></label>${d.quizMode==='hotspot'?quizAreaEditor(d,null,-1):quizSignEditor(d,null,-1)}</div>`;}
function quizItemMode(i,v){const d=hourraLevelData(hourraEditorType,hourraEditorLevel),it=d.items[i];it.quizMode=v;if(v==='hotspot')it.hotScope='item';if(v==='separate'&&!it.quizSigns){it.quizSigns=structuredClone(d.signs||[]);for(const a of it.quizSigns){const key=`hourra_hourra_tense_${hourraEditorLevel}__${it.id}_${a.id}`;if(dbImg[a.imageKey])dbImg[key]=dbImg[a.imageKey];a.imageKey=key;}}hourraRenderBuilder();}
function quizHotEditor(d,it,i){const inherited=quizInherited(it),mode=quizMode(d,it);let html=`<label>Modalità <select onchange="quizItemMode(${i},this.value)"><option value="inherit" ${inherited?'selected':''}>Usa impostazione generale</option><option value="separate" ${!inherited&&mode==='separate'?'selected':''}>Immagini separate</option><option value="hotspot" ${!inherited&&mode==='hotspot'?'selected':''}>Immagine interattiva personalizzata</option></select></label>`;if(mode==='separate')return html+(!inherited&&it.quizSigns?quizSignEditor(d,it,i):'');const o=quizHotData(d,it);return html+(!inherited?quizAreaEditor(d,it,i):'')+`<label>Area corretta <select onchange="quizHotEdit(${i},'hotAnswer',this.value)"><option value="">Seleziona</option>${o.hotAreas.map(a=>`<option value="${a.id}" ${a.id===it.hotAnswer?'selected':''}>${hourraEsc(a.label)}</option>`).join('')}</select></label>`;}
function quizAreaEditor(d,it,i){const o=quizHotData(d,it);return `<div class="quiz-hot-editor">${hourraAssetEditor(o.hotImageKey,'Immagine interattiva')}<label><input type="checkbox" ${o.hotVisible?'checked':''} onchange="quizOwnerEdit(${i},'hotVisible',this.checked)"> Aree visibili</label>${hourraAsset(o.hotImageKey)?`<div class="quiz-hot-frame quiz-hot-edit-frame"><img src="${hourraEsc(hourraAsset(o.hotImageKey))}" alt="">${o.hotAreas.map((a,j)=>`<div class="quiz-hot-edit-area" style="left:${a.x}%;top:${a.y}%;width:${a.w}%;height:${a.h}%;border-radius:${a.shape==='circle'?'50%':'4px'}" onpointerdown="quizHotDrag(event,${i},${j})">${hourraEsc(a.label)}<span class="quiz-hot-handle"></span></div>`).join('')}</div>`:''}<button onclick="quizHotArea(${i},-1)">+ Aggiungi area</button>${o.hotAreas.map((a,j)=>`<div><input value="${hourraEsc(a.label)}" onchange="quizHotArea(${i},${j},'label',this.value)"><select onchange="quizHotArea(${i},${j},'shape',this.value)"><option value="rect">Rettangolo</option><option value="circle" ${a.shape==='circle'?'selected':''}>Cerchio</option></select><button onclick="quizHotArea(${i},${j},'remove')">×</button></div>`).join('')}</div>`;}
function quizHotDrag(e,i,j){e.preventDefault();const el=e.currentTarget,box=el.parentElement.getBoundingClientRect(),d=hourraLevelData(hourraEditorType,hourraEditorLevel),a=quizHotData(d,d.items[i]).hotAreas[j],start={...a},x=e.clientX,y=e.clientY,resize=e.target.classList.contains('quiz-hot-handle');el.setPointerCapture(e.pointerId);el.onpointermove=ev=>{const dx=(ev.clientX-x)/box.width*100,dy=(ev.clientY-y)/box.height*100;if(resize){a.w=Math.max(3,Math.min(100-a.x,start.w+dx));a.h=Math.max(3,Math.min(100-a.y,start.h+dy));}else{a.x=Math.max(0,Math.min(100-a.w,start.x+dx));a.y=Math.max(0,Math.min(100-a.h,start.y+dy));}Object.assign(el.style,{left:a.x+'%',top:a.y+'%',width:a.w+'%',height:a.h+'%'});};el.onpointerup=el.onpointercancel=()=>{el.onpointermove=null;};}

function memoryNormalize(p){p.leftKind??='image';p.rightKind??='text';p.leftText??=p.text||'';p.rightText??=p.text||'';p.leftImageKey??=p.imageKey||`memory_${p.id}_left`;p.rightImageKey??=`${p.leftImageKey}_right`;p.leftAudioKey??=`${p.leftImageKey}_audio`;p.rightAudioKey??=`${p.rightImageKey}_audio`;return p;}
function memoryMigrate(cfg){const old=hourraData.hourra_memory||{};if(!hourraData.memory_cartes){const pairs=old.difficile?.pairs||[];hourraData.memory_cartes={facile:{pairs:structuredClone(pairs)},difficile:{pairs:structuredClone(pairs)}};if(cfg?.levels?.difficile?.type==='hourra_memory')cfg.levels.difficile.type='memory_cartes';}if(!old.difficile?.items)old.difficile={items:structuredClone(old.facile?.items||[])};for(const l of ['facile','difficile'])for(const p of hourraData.memory_cartes[l].pairs||[])memoryNormalize(p);}
function memoryFace(p,side){memoryNormalize(p);return p[side+'Kind']==='image'?hourraImage(p[side+'ImageKey'],p[side+'Text'],'hourra-memory-image'):`<span>${hourraEsc(p[side+'Text'])}</span>`;}
function memoryPlay(p,side){if(!p)return;const src=hourraAsset(p[side+'AudioKey'],true);if(hourraAudio){hourraAudio.pause();hourraAudio=null;}if(src){hourraAudio=new Audio(src);hourraAudio.play().catch(()=>{});}}
function memoryEditor(p,i){memoryNormalize(p);return ['left','right'].map((side,j)=>`<div><b>Carta ${j+1}</b><select onchange="hourraUpdate('pairs',${i},'${side}Kind',this.value);hourraRenderBuilder()"><option value="image" ${p[side+'Kind']==='image'?'selected':''}>Immagine</option><option value="text" ${p[side+'Kind']==='text'?'selected':''}>Testo</option></select>${hourraInput('Testo / descrizione','pairs',i,side+'Text',p[side+'Text'])}${p[side+'Kind']==='image'?hourraAssetEditor(p[side+'ImageKey'],'Immagine'):''}${hourraAssetEditor(p[side+'AudioKey'],'Audio facoltativo',true)}</div>`).join('');}

function memoryQuizIds(d){const ids=(d.items||[]).map(p=>p.id);return [...new Set([...(d.tileOrder||[]).filter(id=>ids.includes(id)),...ids])];}
function memoryQuizOptions(d){
    const items=d.items||[],ids=items.map(p=>p.id),mode=d.tileOrderMode||'random';
    const desired=mode==='custom'?memoryQuizIds(d):ids;
    const signature=JSON.stringify([curLvl,mode,desired]);
    const old=hourraBoardState.quizOrder;
    if(mode!=='random'){
        hourraBoardState.quizOrder=[...desired];
    }else if(hourraBoardState.quizOrderSignature!==signature||!Array.isArray(old)||old.length!==ids.length||new Set(old).size!==ids.length||old.some(id=>!ids.includes(id))){
        const shuffled=hourraShuffle(ids);
        if(shuffled.length>1&&shuffled.every((id,i)=>id===ids[i]))shuffled.push(shuffled.shift());
        hourraBoardState.quizOrder=shuffled;
    }
    hourraBoardState.quizOrderSignature=signature;
    return hourraBoardState.quizOrder.map(id=>items.find(p=>p.id===id)).filter(Boolean);
}
function memoryQuizInvalidate(){delete hourraBoardState.quizOrder;delete hourraBoardState.quizOrderSignature;}
function memoryQuizOrderMode(v){const d=hourraLevelData(hourraEditorType,hourraEditorLevel);d.tileOrderMode=v;memoryQuizInvalidate();hourraRenderBuilder();}
function memoryQuizMove(from,to){const d=hourraLevelData(hourraEditorType,hourraEditorLevel),a=memoryQuizIds(d);if(!Number.isInteger(from)||!Number.isInteger(to)||from<0||to<0||from>=a.length||to>=a.length)return; a.splice(to,0,a.splice(from,1)[0]);d.tileOrder=a;memoryQuizInvalidate();hourraRenderBuilder();}
function memoryQuizOrderEditor(d){const mode=d.tileOrderMode||'random';return `<h4>Ordine di visualizzazione delle tessere</h4><label class="hourra-editor-field"><select onchange="memoryQuizOrderMode(this.value)">${[['insertion','Ordine di inserimento'],['random','Ordine casuale'],['custom','Ordine personalizzato']].map(([v,t])=>`<option value="${v}" ${mode===v?'selected':''}>${t}</option>`).join('')}</select></label><p class="hourra-editor-note">L'ordine degli audio non cambia.</p>${mode==='custom'?`<div class="memory-quiz-order">${memoryQuizIds(d).map((id,i)=>{const p=d.items.find(x=>x.id===id);return `<div class="memory-quiz-order-tile" draggable="true" ondragstart="event.dataTransfer.setData('text/plain', '${i}');event.dataTransfer.effectAllowed='move'" ondragover="event.preventDefault()" ondrop="event.preventDefault();memoryQuizMove(Number(event.dataTransfer.getData('text/plain')),${i})">${hourraImage(p.imageKey,p.text,'hourra-editor-thumb')}<span>${i+1}. ${hourraEsc(p.text)}</span><div><button type="button" onclick="memoryQuizMove(${i},${i-1})" ${i===0?'disabled':''}>↑</button><button type="button" onclick="memoryQuizMove(${i},${i+1})" ${i===memoryQuizIds(d).length-1?'disabled':''}>↓</button></div></div>`;}).join('')}</div>`:''}`;}

function memoryCardColor(d,side){const v=d[side==='left'?'card1Color':'card2Color'];return /^#[0-9a-f]{6}$/i.test(v||'')?v:(side==='left'?'#ffcb86':'#ffffff');}
function memoryCardInk(c){const rgb=[1,3,5].map(i=>parseInt(c.slice(i,i+2),16)/255).map(v=>v<=.04045?v/12.92:((v+.055)/1.055)**2.4);return .2126*rgb[0]+.7152*rgb[1]+.0722*rgb[2]>.179?'#172b45':'#ffffff';}
function memoryColorSet(side,value){if(!/^#[0-9a-f]{6}$/i.test(value))return;hourraLevelData(hourraEditorType,hourraEditorLevel)[side==='left'?'card1Color':'card2Color']=value;}
function memoryColorEditor(d){return `<h4>Colori delle carte</h4><div class="memory-color-editor">${['left','right'].map((side,i)=>`<label>Colore carte ${i+1} <input type="color" value="${memoryCardColor(d,side)}" oninput="memoryColorSet('${side}',this.value)"></label>`).join('')}</div>`;}

function memoryShape(d){return ['square','portrait','landscape'].includes(d.cardShape)?d.cardShape:'square';}
function memoryBackData(d,side){const key=side+'Back';return d[key]||={mode:'default',text:'',imageKey:`hourra_memory_cartes_${hourraEditorLevel}__back_${side}`};}
function memoryBack(d,side){const b=d[side+'Back']||{};if(b.mode==='none')return '';if(b.mode==='image')return hourraImage(b.imageKey,'','hourra-memory-image');return `<span class="hourra-card-back">${hourraEsc(b.mode==='text'?b.text||'':'?')}</span>`;}
function memoryBackSet(side,field,value){const d=hourraLevelData(hourraEditorType,hourraEditorLevel);memoryBackData(d,side)[field]=value;if(field==='mode')hourraRenderBuilder();}
function memoryShapeSet(value){hourraLevelData(hourraEditorType,hourraEditorLevel).cardShape=value;}
function memoryBackEditor(d){return `<h4>Forma e dorso delle carte</h4><label>Forma <select onchange="memoryShapeSet(this.value)">${[['square','Quadrate (1:1)'],['portrait','Verticali (3:4)'],['landscape','Orizzontali (4:3)']].map(([v,t])=>`<option value="${v}" ${memoryShape(d)===v?'selected':''}>${t}</option>`).join('')}</select></label><div class="memory-back-editor">${['left','right'].map((side,i)=>{const b=memoryBackData(d,side);return `<div><b>Dorso carte ${i+1}</b><select onchange="memoryBackSet('${side}','mode',this.value)">${[['default','Punto interrogativo'],['none','Nessun contenuto'],['text','Testo personalizzato'],['image','Immagine personalizzata']].map(([v,t])=>`<option value="${v}" ${b.mode===v?'selected':''}>${t}</option>`).join('')}</select>${b.mode==='text'?`<input type="text" value="${hourraEsc(b.text||'')}" oninput="memoryBackSet('${side}','text',this.value)">`:b.mode==='image'?hourraAssetEditor(b.imageKey,'Dorso'):''}</div>`;}).join('')}</div>`;}
function memoryFit(stage){const grid=stage.querySelector('.hourra-memory-grid');if(!grid)return;const activity=grid.parentElement;const fit=()=>{if(!grid.isConnected)return;const n=grid.children.length;if(!n)return;const ratio={square:1,portrait:.75,landscape:4/3}[grid.dataset.memoryShape]||1;const w=Math.min(820,activity.clientWidth-8),h=Math.max(40,activity.clientHeight-42),gap=6;let best={size:0,cols:1};for(let cols=1;cols<=Math.min(n,12);cols++){const rows=Math.ceil(n/cols);const size=Math.min((w-gap*(cols-1))/cols,(h-gap*(rows-1))/rows*ratio);if(size>best.size)best={size,cols};}const cw=Math.max(1,Math.floor(best.size)),ch=Math.max(1,Math.floor(cw/ratio));grid.style.setProperty('--memory-w',cw+'px');grid.style.setProperty('--memory-h',ch+'px');grid.style.setProperty('--memory-cols',best.cols);grid.style.setProperty('--memory-rows',Math.ceil(n/best.cols));};fit();if(typeof ResizeObserver!=='undefined'){if(stage._memoryObserver)stage._memoryObserver.disconnect();stage._memoryObserver=new ResizeObserver(fit);stage._memoryObserver.observe(activity);}}

function timelineMigrate(cfg){
 const old=hourraData.hourra_timeline||{};const defaults=makeDefaultHourraData();
 if(!hourraData.quiz_simple){const items=old.difficile?.items||defaults.quiz_simple.difficile.items;hourraData.quiz_simple={facile:{items:structuredClone(items)},difficile:{items:structuredClone(items)}};if(cfg?.levels?.difficile?.type==='hourra_timeline')cfg.levels.difficile.type='quiz_simple';}
 if(!old.facile?.events)old.facile=defaults.hourra_timeline.facile;
 if(!old.difficile?.events)old.difficile=structuredClone(old.facile);hourraData.hourra_timeline=old;
}
function timelineSize(v,f){return Math.max(12,Math.min(48,Number(v)||f));}
function timelineStyle(d){return `--timeline-text:${timelineSize(d.tileSize,22)}px;--timeline-label:${timelineSize(d.labelSize,18)}px;--timeline-solution:${timelineSize(d.solutionSize,22)}px;--simple-question:${timelineSize(d.questionSize,24)}px;--simple-answer:${timelineSize(d.answerSize,22)}px;`;}
function timelineEditor(d,type){const fields=type==='hourra_timeline'?[['tileSize','Testo tessere',22],['labelSize','Etichette temporali',18],['solutionSize','Testo soluzioni',22]]:[['questionSize','Testo domanda',24],['answerSize','Testo risposte',22],['solutionSize','Testo soluzioni',22],['instructionSize','Testo consegna',20]];return '<h4>Dimensioni del testo (px)</h4><div class="hourra-editor-item-grid">'+fields.map(([k,l,f])=>`<label class="hourra-editor-field"><span>${l}</span><input type="number" min="12" max="48" value="${timelineSize(d[k],f)}" onchange="hourraLevelData(hourraEditorType,hourraEditorLevel)['${k}']=timelineSize(this.value,${f});this.value=hourraLevelData(hourraEditorType,hourraEditorLevel)['${k}']"></label>`).join('')+'</div>';}
