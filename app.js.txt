"use strict";
/* QTrail Explorer — static GitHub Pages app.
   Live data: QMSScan Blockscout API v2 (public, CORS-enabled).
   Watchlist + preferences live only in the visitor's localStorage. */
const API = "https://testnet.qmsscan.io/api/v2";
const QWAP_ROUTER = "0x59Ca63b6C1e0B42377edB27d93AA9c1a211f1cb1";
const LS = { lang: "qtrail.lang", watch: "qtrail.watchlist", recent: "qtrail.recent", baseline: "qtrail.baseline" };

/* ---------------- i18n ---------------- */
const STR = {
  tagline: ["Ikuti jejak aktivitas wallet di QMS Testnet", "Follow the trail of wallet activity on QMS Testnet"],
  footerNote: ["Data live dari QMSScan (API Blockscout). Bukan explorer resmi QMS. Watchlist hanya tersimpan di browser kamu.",
               "Live data from QMSScan (Blockscout API). Not an official QMS explorer. Watchlist is stored only in your browser."],
  heroTitle: ["Ikuti jejak <span class='hl'>aktivitas wallet</span> di QMS", "Follow the <span class='hl'>wallet activity</span> trail on QMS"],
  heroSub: ["Pantau wallet, blok, dan transaksi QMS Testnet dengan peta aktivitas 12 minggu. Semua waktu UTC.",
            "Track QMS Testnet wallets, blocks, and transactions with a 12-week activity map. All times UTC."],
  searchPh: ["Alamat wallet, hash transaksi, atau nomor blok…", "Wallet address, transaction hash, or block number…"],
  searchBtn: ["Cari", "Search"],
  searchHint: ["Tekan / untuk fokus ke pencarian. Contoh blok: 93215", "Press / to focus search. Example block: 93215"],
  searchBad: ["Format tidak dikenal. Masukkan alamat 0x… (42 karakter), hash 0x… (66 karakter), atau nomor blok.",
              "Unrecognized format. Enter a 0x… address (42 chars), a 0x… hash (66 chars), or a block number."],
  latestBlock: ["Blok terakhir", "Latest block"],
  txToday: ["tx hari ini (UTC)", "tx today (UTC)"],
  network: ["Statistik jaringan", "Network stats"],
  totalBlocks: ["Total blok", "Total blocks"],
  totalTx: ["Total transaksi", "Total transactions"],
  addresses: ["Alamat", "Addresses"],
  avgBlock: ["Rata-rata blok", "Avg block time"],
  gas: ["Gas (nanoQMS)", "Gas (nanoQMS)"],
  finalized: ["Blok final", "Finalized block"],
  updated: ["Terakhir diperbarui", "Last updated"],
  latestBlocks: ["Blok terbaru", "Latest blocks"],
  latestTx: ["Transaksi terbaru", "Latest transactions"],
  txs: ["transaksi", "transactions"],
  watchlist: ["Wallet terpantau", "Tracked wallets"],
  addWallet: ["Tambah wallet", "Add wallet"],
  walletAddr: ["Alamat wallet", "Wallet address"],
  labelOpt: ["Nama (opsional)", "Label (optional)"],
  add: ["+ Pantau", "+ Track"],
  alreadyTracked: ["Wallet itu sudah terpantau.", "That wallet is already tracked."],
  badAddr: ["Alamat tidak valid. Harus 0x diikuti 40 karakter hex.", "Invalid address. Must be 0x followed by 40 hex characters."],
  guideTitle: ["Baru di sini? Begini cara pakainya", "New here? Here's how it works"],
  guide1: ["Tempel alamat wallet QMS, hash transaksi, atau nomor blok di pencarian.", "Paste a QMS wallet address, transaction hash, or block number into search."],
  guide2: ["Ketuk “Pantau wallet ini” untuk menyimpannya di watchlist browser kamu.", "Tap “Track this wallet” to save it in your browser watchlist."],
  guide3: ["Lihat peta aktivitas, aliran dana, dan perubahan sejak kunjungan terakhir.", "See the activity map, fund flow, and what changed since your last visit."],
  tryExample: ["Coba wallet aktif terbaru", "Try a recently active wallet"],
  tryRouter: ["Coba QwapRouter (sangat padat)", "Try QwapRouter (very busy)"],
  sinceTitle: ["Sejak kunjungan terakhir", "Since your last visit"],
  sinceNone: ["Tidak ada perubahan pada wallet terpantau.", "No changes on tracked wallets."],
  newTx: ["transaksi baru", "new transactions"],
  balanceChange: ["saldo berubah", "balance changed"],
  today: ["Hari ini (UTC)", "Today (UTC)"],
  lastActive: ["Terakhir aktif", "Last active"],
  never: ["belum pernah", "never"],
  open: ["Buka", "Open"],
  pin: ["Sematkan", "Pin"], unpin: ["Lepas sematan", "Unpin"],
  rename: ["Ganti nama", "Rename"], remove: ["Hapus", "Remove"],
  refresh: ["Refresh", "Refresh"],
  renamePrompt: ["Nama baru untuk wallet ini:", "New label for this wallet:"],
  removeConfirm: ["Hapus wallet ini dari watchlist?", "Remove this wallet from the watchlist?"],
  totalBalance: ["Total saldo terpantau", "Total tracked balance"],
  recentSearches: ["Pencarian terakhir", "Recent searches"],
  clear: ["Bersihkan", "Clear"],
  back: ["← Kembali", "← Back"],
  trackThis: ["+ Pantau wallet ini", "+ Track this wallet"],
  tracked: ["★ Terpantau", "★ Tracked"],
  stopTracking: ["Berhenti memantau", "Stop tracking"],
  copy: ["Salin", "Copy"], copyLink: ["Salin link", "Copy link"],
  copied: ["Tersalin!", "Copied!"],
  balance: ["Saldo", "Balance"],
  contract: ["Kontrak", "Contract"],
  wallet: ["Wallet", "Wallet"],
  totalTxCount: ["Total transaksi", "Total transactions"],
  tokenTransfers: ["Transfer token", "Token transfers"],
  gasUsedTotal: ["Total gas terpakai", "Total gas used"],
  tokens: ["Token ERC-20", "ERC-20 tokens"],
  noTokens: ["Tidak ada token ERC-20.", "No ERC-20 tokens."],
  activityMap: ["Peta aktivitas 12 minggu (UTC)", "12-week activity map (UTC)"],
  less: ["Sedikit", "Less"], more: ["Banyak", "More"],
  activeDays: ["Hari aktif", "Active days"],
  streak: ["Streak hari", "Day streak"],
  busiestDay: ["Hari tersibuk", "Busiest day"],
  thisWeek: ["Minggu ini", "This week"],
  lastWeek: ["Minggu lalu", "Last week"],
  truncatedNote: ["Data terpotong: hanya transaksi terbaru yang dihitung karena wallet ini sangat padat.",
                  "Truncated data: only the latest transactions are counted because this wallet is very busy."],
  insight: ["Insight wallet", "Wallet insight"],
  walletAge: ["Umur wallet", "Wallet age"],
  days: ["hari", "days"],
  uniqueCounterparties: ["Lawan unik", "Unique counterparties"],
  topContract: ["Kontrak tersering", "Most-used contract"],
  mostActiveHour: ["Jam paling aktif (UTC)", "Most active hour (UTC)"],
  activityTypes: ["Jenis aktivitas", "Activity types"],
  fundFlow: ["Aliran dana 12 minggu (QMS)", "12-week fund flow (QMS)"],
  inflow: ["Masuk", "In"], outflow: ["Keluar", "Out"], net: ["Selisih", "Net"],
  topCounterparties: ["Lawan transaksi teratas", "Top counterparties"],
  transactions: ["Transaksi", "Transactions"],
  all: ["Semua", "All"], inF: ["Masuk", "In"], outF: ["Keluar", "Out"], contractF: ["Kontrak", "Contract"],
  loadOlder: ["Muat transaksi lebih lama", "Load older transactions"],
  showMore: ["Tampilkan lebih banyak", "Show more"],
  exportCsv: ["Ekspor CSV", "Export CSV"],
  dayFilter: ["Transaksi pada", "Transactions on"],
  clearDay: ["Hapus filter hari", "Clear day filter"],
  showingLatest: ["menampilkan yang terbaru", "showing the latest"],
  noTx: ["Tidak ada transaksi.", "No transactions."],
  txDetail: ["Detail transaksi", "Transaction detail"],
  hash: ["Hash", "Hash"], status: ["Status", "Status"], success: ["Berhasil", "Success"], failed: ["Gagal", "Failed"],
  block: ["Blok", "Block"], timeUtc: ["Waktu (UTC)", "Time (UTC)"],
  from: ["Dari", "From"], to: ["Ke", "To"], value: ["Nilai", "Value"], fee: ["Biaya", "Fee"],
  method: ["Metode", "Method"], activity: ["Aktivitas", "Activity"],
  tokenMoves: ["Perpindahan token", "Token movements"],
  internalTx: ["Transaksi internal", "Internal transactions"],
  createdContract: ["Kontrak dibuat", "Created contract"],
  blockDetail: ["Detail blok", "Block detail"],
  miner: ["Validator/miner", "Validator/miner"],
  gasUsed: ["Gas terpakai", "Gas used"], gasLimit: ["Batas gas", "Gas limit"],
  finality: ["Finalitas", "Finality"],
  checkOtherBlock: ["Cek blok lain", "Check another block"],
  go: ["Buka", "Go"],
  trackedInBlock: ["wallet terpantau ada di blok ini", "tracked wallet is in this block"],
  noTrackedInBlock: ["Tidak ada wallet terpantau di blok ini", "No tracked wallet in this block"],
  checkedTx: ["transaksi dicek", "transactions checked"],
  sent: ["kirim", "sent"], received: ["terima", "received"],
  loading: ["Memuat data live…", "Loading live data…"],
  apiError: ["Gagal mengambil data dari QMSScan", "Failed to fetch data from QMSScan"],
  apiErrorSub: ["API mungkin sedang lambat atau tidak terjangkau. Datanya tidak hilang — coba lagi sebentar lagi.",
                "The API may be slow or unreachable. Nothing is lost — try again in a moment."],
  retry: ["Coba lagi", "Retry"],
  notFound: ["Tidak ditemukan", "Not found"],
  notFoundSub: ["Data itu tidak ada di QMS Testnet, atau belum terindeks QMSScan.",
                "That data does not exist on QMS Testnet, or is not indexed by QMSScan yet."],
  ago: ["lalu", "ago"], justNow: ["baru saja", "just now"],
  sec: ["dtk", "s"], min: ["mnt", "m"], hour: ["jam", "h"], day: ["hari", "d"],
  swap: ["Swap", "Swap"], transfer: ["Transfer", "Transfer"], liquidity: ["Likuiditas", "Liquidity"],
  approve: ["Approve", "Approve"], deploy: ["Deploy", "Deploy"], claim: ["Klaim", "Claim"],
  mint: ["Mint", "Mint"], contractAct: ["Kontrak", "Contract"],
};
let lang = localStorage.getItem(LS.lang) || ((navigator.language || "en").toLowerCase().startsWith("id") ? "id" : "en");
const t = (k) => (STR[k] ? STR[k][lang === "id" ? 0 : 1] : k);
const locale = () => (lang === "id" ? "id-ID" : "en-US");

/* ---------------- utils ---------------- */
const $ = (s, el) => (el || document).querySelector(s);
const esc = (s) => String(s ?? "").replace(/[&<>"']/g, (c) => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[c]));
const isAddr = (s) => /^0x[0-9a-fA-F]{40}$/.test(s || "");
const isHash = (s) => /^0x[0-9a-fA-F]{64}$/.test(s || "");
const short = (a) => (a ? a.slice(0, 6) + "…" + a.slice(-4) : "—");
const lc = (a) => (a || "").toLowerCase();
function fmtNum(n, maxFrac = 0) {
  return Number(n).toLocaleString(locale(), { maximumFractionDigits: maxFrac });
}
function fmtWei(wei, maxFrac = 6) {
  if (wei === null || wei === undefined) return "—";
  const neg = String(wei).startsWith("-");
  let v = BigInt(wei); if (v < 0n) v = -v;
  const whole = v / 10n ** 18n, frac = v % 10n ** 18n;
  let fracStr = frac.toString().padStart(18, "0").slice(0, maxFrac).replace(/0+$/, "");
  const sep = lang === "id" ? "," : ".";
  return (neg ? "-" : "") + fmtNum(whole.toString()) + (fracStr ? sep + fracStr : "");
}
function fmtToken(raw, decimals, maxFrac = 6) {
  const d = Number(decimals || 0);
  if (d === 0) return fmtNum(raw);
  const v = BigInt(raw || "0");
  const base = 10n ** BigInt(d);
  const whole = v / base, frac = v % base;
  let fracStr = frac.toString().padStart(d, "0").slice(0, maxFrac).replace(/0+$/, "");
  const sep = lang === "id" ? "," : ".";
  return fmtNum(whole.toString()) + (fracStr ? sep + fracStr : "");
}
function fmtDateTimeUTC(iso) {
  if (!iso) return "—";
  const d = new Date(iso);
  return d.toLocaleString(locale(), { timeZone: "UTC", day: "2-digit", month: "short", year: "numeric", hour: "2-digit", minute: "2-digit", second: "2-digit", hour12: false }) + " UTC";
}
function fmtDateUTC(iso) {
  if (!iso) return "—";
  return new Date(iso).toLocaleDateString(locale(), { timeZone: "UTC", day: "2-digit", month: "short", year: "numeric" });
}
function ago(iso) {
  if (!iso) return "—";
  const s = Math.max(0, Math.floor((Date.now() - new Date(iso).getTime()) / 1000));
  if (s < 5) return t("justNow");
  if (s < 60) return s + " " + t("sec") + " " + t("ago");
  if (s < 3600) return Math.floor(s / 60) + " " + t("min") + " " + t("ago");
  if (s < 86400) return Math.floor(s / 3600) + " " + t("hour") + " " + t("ago");
  return Math.floor(s / 86400) + " " + t("day") + " " + t("ago");
}
const utcDayKey = (d) => d.toISOString().slice(0, 10);
function toast(msg) {
  const el = $("#toast"); el.textContent = msg; el.classList.add("show");
  clearTimeout(toast._h); toast._h = setTimeout(() => el.classList.remove("show"), 2200);
}
async function copyText(text) {
  try { await navigator.clipboard.writeText(text); }
  catch {
    const ta = document.createElement("textarea");
    ta.value = text; ta.style.position = "fixed"; ta.style.opacity = "0";
    document.body.appendChild(ta); ta.select();
    try { document.execCommand("copy"); } catch { /* noop */ }
    ta.remove();
  }
  toast(t("copied"));
}
function avatarSvg(address, size = 44) {
  let h = 0; const a = lc(address);
  for (let i = 2; i < a.length; i++) h = (h * 31 + a.charCodeAt(i)) >>> 0;
  const colors = ["#b8e62e", "#ff7eb6", "#9b7bff", "#ffd23e", "#7ee0d2"];
  let cells = "";
  for (let y = 0; y < 4; y++) for (let x = 0; x < 4; x++) {
    h = (h * 1103515245 + 12345) >>> 0;
    if (h % 3) cells += `<rect x="${x * 12}" y="${y * 12}" width="12" height="12" fill="${colors[h % colors.length]}"/>`;
  }
  return `<svg class="avatar" width="${size}" height="${size}" viewBox="0 0 48 48" aria-hidden="true"><rect width="48" height="48" fill="#fffdf6"/>${cells}</svg>`;
}

/* ---------------- API ---------------- */
async function api(path) {
  const ctrl = new AbortController();
  const timer = setTimeout(() => ctrl.abort(), 20000);
  try {
    const res = await fetch(API + path, { signal: ctrl.signal, headers: { Accept: "application/json" } });
    if (res.status === 404) { const e = new Error("notfound"); e.code = 404; throw e; }
    if (!res.ok) throw new Error("http " + res.status);
    return await res.json();
  } finally { clearTimeout(timer); }
}
const pageQs = (params) => params ? "?" + new URLSearchParams(params).toString() : "";
async function fetchTxPages(address, maxPages, stopBeforeIso) {
  let items = [], params = null, truncated = false;
  for (let p = 0; p < maxPages; p++) {
    const d = await api(`/addresses/${address}/transactions${pageQs(params)}`);
    items = items.concat(d.items || []);
    params = d.next_page_params;
    if (!params) break;
    if (stopBeforeIso && items.length && items[items.length - 1].timestamp < stopBeforeIso) break;
    if (p === maxPages - 1) truncated = true;
  }
  const seen = new Set();
  items = items.filter((x) => !seen.has(x.hash) && seen.add(x.hash));
  return { items, truncated, nextParams: params };
}

/* ---------------- storage ---------------- */
const loadJson = (k, fb) => { try { return JSON.parse(localStorage.getItem(k)) ?? fb; } catch { return fb; } };
const saveJson = (k, v) => localStorage.setItem(k, JSON.stringify(v));
const getWatchlist = () => loadJson(LS.watch, []);
const isTracked = (a) => getWatchlist().some((w) => lc(w.address) === lc(a));
function addWatch(address, label) {
  const list = getWatchlist();
  if (list.some((w) => lc(w.address) === lc(address))) return false;
  list.push({ address, label: label || "", pinned: false, addedAt: Date.now() });
  saveJson(LS.watch, list); return true;
}
function recordRecent(kind, value) {
  let r = loadJson(LS.recent, []).filter((x) => !(x.kind === kind && lc(x.value) === lc(value)));
  r.unshift({ kind, value, at: Date.now() });
  saveJson(LS.recent, r.slice(0, 8));
}

/* ---------------- activity classification ---------------- */
function classify(tx) {
  const m = (tx.method || "").toLowerCase();
  if (tx.created_contract) return "deploy";
  if (m.includes("swap")) return "swap";
  if (m.includes("liquidity")) return "liquidity";
  if (m === "approve") return "approve";
  if (m.includes("claim")) return "claim";
  if (m.includes("mint")) return "mint";
  if (!m && (tx.transaction_types || []).includes("coin_transfer")) return "transfer";
  if (m === "transfer" || m === "transferfrom") return "transfer";
  return "contractAct";
}
const actLabel = (tx) => t(classify(tx));
const actClass = (tx) => ({ swap: "swap", transfer: "transfer", liquidity: "liquidity", approve: "approve", deploy: "deploy", claim: "claim", mint: "mint", contractAct: "contract" }[classify(tx)]);

/* ---------------- shared fragments ---------------- */
function loadingHtml() {
  return `<div class="panel"><div class="loading">${t("loading")}</div><div class="skeleton"></div><div class="skeleton"></div><div class="skeleton"></div></div>`;
}
function errorHtml(err) {
  if (err && err.code === 404)
    return `<div class="error-box"><h2>${t("notFound")}</h2><p>${t("notFoundSub")}</p><a class="btn primary" href="#/">${t("back")}</a></div>`;
  return `<div class="error-box"><h2>${t("apiError")}</h2><p>${t("apiErrorSub")}</p><button class="btn primary" onclick="render()">${t("retry")}</button></div>`;
}
function addrLink(a, name) {
  if (!a) return "—";
  return `<a href="#/wallet/${a.hash}">${esc(name || a.name || short(a.hash))}</a>${a.is_contract ? ` <span class="badge contract">${t("contract")}</span>` : ""}`;
}
function txRow(tx, selfAddr, tokenMap) {
  const act = classify(tx);
  let amt = "", dir = "";
  if (selfAddr) {
    const fromMe = lc(tx.from?.hash) === lc(selfAddr), toMe = lc(tx.to?.hash) === lc(selfAddr);
    const v = BigInt(tx.value || "0");
    if (v > 0n && toMe && !fromMe) { dir = t("inF"); amt = `<span class="pos">+${fmtWei(tx.value)} QMS</span>`; }
    else if (v > 0n && fromMe) { dir = t("outF"); amt = `<span class="neg">-${fmtWei(tx.value)} QMS</span>`; }
    else if (tx.method) dir = t("contractF");
    else dir = toMe ? t("inF") : t("outF");
  } else if (BigInt(tx.value || "0") > 0n) amt = `${fmtWei(tx.value)} QMS`;
  const moves = (tokenMap && tokenMap[lc(tx.hash)]) || [];
  const movesHtml = moves.length ? `<div class="tx-moves">${moves.map((mv) => {
    const mine = selfAddr && lc(mv.to?.hash) === lc(selfAddr);
    const sign = selfAddr ? (mine ? "+" : "-") : "";
    return `<span>${sign}${fmtToken(mv.total?.value, mv.total?.decimals ?? mv.token?.decimals)} ${esc(mv.token?.symbol || "?")}</span>`;
  }).join("")}</div>` : "";
  const counter = selfAddr
    ? (lc(tx.from?.hash) === lc(selfAddr) ? tx.to : tx.from)
    : null;
  return `<a class="row" href="#/tx/${tx.hash}">
    <span class="badge ${actClass(tx)}">${actLabel(tx)}</span>
    <span class="grow">
      <span class="title">${dir ? esc(dir) + " · " : ""}${esc(tx.method || t("transfer"))}${tx.status === "error" ? ` <span class="badge fail">${t("failed")}</span>` : ""}</span>
      <span class="sub">${selfAddr && counter ? esc(counter.name || short(counter.hash)) + " · " : `${esc(tx.from ? short(tx.from.hash) : "—")} → ${esc(tx.to ? short(tx.to.hash) : "—")} · `}${ago(tx.timestamp)} · ${t("block")} ${fmtNum(tx.block_number)}</span>
      ${movesHtml}
    </span>
    <span class="amt">${amt}</span>
  </a>`;
}
function tokenMapFrom(transfers) {
  const map = {};
  (transfers || []).forEach((mv) => {
    const k = lc(mv.transaction_hash);
    (map[k] = map[k] || []).push(mv);
  });
  return map;
}

/* ---------------- home ---------------- */
let homeTimer = null;
async function walletToday(w) {
  const todayKey = utcDayKey(new Date());
  const [addr, counters, page] = await Promise.all([
    api(`/addresses/${w.address}`),
    api(`/addresses/${w.address}/counters`).catch(() => ({})),
    fetchTxPages(w.address, 4, todayKey + "T00:00:00.000000Z").catch(() => ({ items: [], truncated: false })),
  ]);
  let count = 0, inWei = 0n, outWei = 0n, last = null;
  for (const tx of page.items) {
    if (!last) last = tx.timestamp;
    if (utcDayKey(new Date(tx.timestamp)) !== todayKey) continue;
    count++;
    const v = BigInt(tx.value || "0");
    if (lc(tx.to?.hash) === lc(w.address) && lc(tx.from?.hash) !== lc(w.address)) inWei += v;
    if (lc(tx.from?.hash) === lc(w.address)) outWei += v;
  }
  const truncToday = page.truncated && page.items.length && utcDayKey(new Date(page.items[page.items.length - 1].timestamp)) === todayKey;
  return { w, balance: addr.coin_balance, name: addr.name, isContract: addr.is_contract,
           txCount: Number(counters.transactions_count || 0), todayCount: count, inWei, outWei, last, truncToday };
}
async function renderHome(app) {
  app.innerHTML = `
  <section class="hero">
    <h1>${t("heroTitle")}</h1>
    <p>${t("heroSub")}</p>
    <form class="searchbar" id="searchForm">
      <input id="searchInput" type="search" placeholder="${t("searchPh")}" autocomplete="off" spellcheck="false" aria-label="${t("searchBtn")}">
      <button type="submit">${t("searchBtn")}</button>
    </form>
    <div class="search-hint">${t("searchHint")}</div>
    <div class="search-error" id="searchError"></div>
    <div class="chips" id="heroChips"></div>
  </section>
  <div id="sinceSlot"></div>
  <div class="grid">
    <div>
      <div id="watchSlot">${loadingHtml()}</div>
      <section class="panel">
        <div class="panel-head pink"><h2>${t("latestTx")}</h2></div>
        <div class="rows" id="latestTxRows"><div class="skeleton"></div><div class="skeleton"></div></div>
      </section>
      <section class="panel">
        <div class="panel-head yellow"><h2>${t("latestBlocks")}</h2></div>
        <div class="rows" id="latestBlockRows"><div class="skeleton"></div><div class="skeleton"></div></div>
      </section>
    </div>
    <aside class="side">
      <section class="panel">
        <div class="panel-head black"><h2>${t("network")}</h2></div>
        <div class="panel-body" id="statsBody"><div class="skeleton"></div><div class="skeleton"></div></div>
      </section>
      <section class="panel">
        <div class="panel-head purple"><h2>${t("addWallet")}</h2></div>
        <div class="panel-body">
          <label for="addAddr">${t("walletAddr")}</label>
          <input type="text" id="addAddr" placeholder="0x…" spellcheck="false">
          <label for="addLabel">${t("labelOpt")}</label>
          <input type="text" id="addLabel" maxlength="40">
          <p><button class="btn primary" id="addBtn">${t("add")}</button></p>
          <div class="search-error" id="addError"></div>
        </div>
      </section>
      <div id="recentSlot"></div>
    </aside>
  </div>`;

  $("#searchForm").addEventListener("submit", (e) => {
    e.preventDefault();
    const q = $("#searchInput").value.trim();
    if (isAddr(q)) location.hash = "#/wallet/" + q;
    else if (isHash(q)) location.hash = "#/tx/" + q;
    else if (/^\d+$/.test(q)) location.hash = "#/block/" + q;
    else $("#searchError").textContent = t("searchBad");
  });
  $("#addBtn").addEventListener("click", () => {
    const a = $("#addAddr").value.trim(), label = $("#addLabel").value.trim();
    if (!isAddr(a)) { $("#addError").textContent = t("badAddr"); return; }
    if (!addWatch(a, label)) { $("#addError").textContent = t("alreadyTracked"); return; }
    render();
  });

  renderRecent();
  await Promise.allSettled([loadStatsAndLatest(), loadWatchlist()]);
  clearInterval(homeTimer);
  homeTimer = setInterval(() => { if (location.hash === "#/" || location.hash === "") loadStatsAndLatest(true); }, 30000);
}
function renderRecent() {
  const r = loadJson(LS.recent, []);
  const slot = $("#recentSlot"); if (!slot) return;
  if (!r.length) { slot.innerHTML = ""; return; }
  slot.innerHTML = `<section class="panel"><div class="panel-head"><h2>${t("recentSearches")}</h2>
    <button class="btn small" id="clearRecent">${t("clear")}</button></div>
    <div class="rows">${r.map((x) => {
      const href = x.kind === "wallet" ? `#/wallet/${x.value}` : x.kind === "block" ? `#/block/${x.value}` : `#/tx/${x.value}`;
      const label = x.kind === "block" ? `${t("block")} ${fmtNum(x.value)}` : short(x.value);
      return `<a class="row" href="${href}"><span class="badge">${esc(x.kind)}</span><span class="grow"><span class="title mono">${esc(label)}</span></span></a>`;
    }).join("")}</div></section>`;
  $("#clearRecent").addEventListener("click", () => { saveJson(LS.recent, []); renderRecent(); });
}
async function loadStatsAndLatest(silent) {
  try {
    const [stats, blocks, txs] = await Promise.all([
      api("/stats"), api("/main-page/blocks"), api("/main-page/transactions"),
    ]);
    const chips = $("#heroChips");
    if (chips && blocks[0]) chips.innerHTML = `
      <a class="chip lime" href="#/block/${blocks[0].height}">⛓ ${t("latestBlock")} ${fmtNum(blocks[0].height)}</a>
      <span class="chip pink">${fmtNum(stats.transactions_today)} ${t("txToday")}</span>
      <span class="chip purple">QMS Testnet · Chain ID 19480</span>`;
    const sb = $("#statsBody");
    if (sb) sb.innerHTML = `<div class="stat-tiles">
      <div class="tile lime"><div class="v">${fmtNum(stats.total_blocks)}</div><div class="k">${t("totalBlocks")}</div></div>
      <div class="tile pink"><div class="v">${fmtNum(stats.total_transactions)}</div><div class="k">${t("totalTx")}</div></div>
      <div class="tile yellow"><div class="v">${fmtNum(stats.total_addresses)}</div><div class="k">${t("addresses")}</div></div>
      <div class="tile purple"><div class="v">${(Number(stats.average_block_time) / 1000).toLocaleString(locale(), { maximumFractionDigits: 1 })}s</div><div class="k">${t("avgBlock")}</div></div>
      <div class="tile"><div class="v">${stats.gas_prices ? stats.gas_prices.average : "—"}</div><div class="k">${t("gas")}</div></div>
      <div class="tile"><div class="v">${fmtNum(stats.finalized_block_number)}</div><div class="k">${t("finalized")}</div></div>
    </div><p class="small muted">${t("updated")}: ${fmtDateTimeUTC(new Date().toISOString())}</p>`;
    const br = $("#latestBlockRows");
    if (br) br.innerHTML = blocks.slice(0, 8).map((b) => `<a class="row" href="#/block/${b.height}">
      <span class="badge swap">#${fmtNum(b.height)}</span>
      <span class="grow"><span class="title mono">${short(b.hash)}</span>
      <span class="sub">${ago(b.timestamp)} · ${fmtNum(b.transactions_count ?? 0)} ${t("txs")}</span></span></a>`).join("");
    const tr = $("#latestTxRows");
    if (tr) tr.innerHTML = txs.slice(0, 8).map((tx) => txRow(tx)).join("");
    const tick = $("#tickerTrack");
    if (tick && blocks[0]) {
      const items = [`QTRAIL EXPLORER`, `${t("latestBlock")} ${fmtNum(blocks[0].height)}`,
        `${fmtNum(stats.transactions_today)} ${t("txToday")}`, `CHAIN ID 19480`, `EN / ID · UTC`,
        t("tagline").toUpperCase()];
      const seq = items.map((x) => `<span>★ ${esc(x)}</span>`).join("");
      tick.innerHTML = seq + seq;
    }
  } catch (e) {
    if (!silent) {
      const sb = $("#statsBody"); if (sb) sb.innerHTML = errorHtml(e);
      const tr = $("#latestTxRows"); if (tr) tr.innerHTML = "";
      const br = $("#latestBlockRows"); if (br) br.innerHTML = "";
    }
  }
}
async function loadWatchlist() {
  const slot = $("#watchSlot"); if (!slot) return;
  const list = getWatchlist().slice().sort((a, b) => (b.pinned - a.pinned) || (a.addedAt - b.addedAt));
  if (!list.length) {
    slot.innerHTML = `<section class="panel"><div class="panel-head"><h2>${t("guideTitle")}</h2></div>
      <div class="panel-body">
        <div class="guide-steps">
          <div class="step"><b>1</b><div>${t("guide1")}</div></div>
          <div class="step"><b>2</b><div>${t("guide2")}</div></div>
          <div class="step"><b>3</b><div>${t("guide3")}</div></div>
        </div>
        <div class="toolbar">
          <button class="btn primary" id="tryExample">${t("tryExample")}</button>
          <a class="btn pink" href="#/wallet/${QWAP_ROUTER}">${t("tryRouter")}</a>
        </div>
      </div></section>`;
    $("#tryExample").addEventListener("click", async (e) => {
      e.target.disabled = true;
      try {
        const txs = await api("/main-page/transactions");
        const found = txs.find((x) => x.from && !x.from.is_contract);
        if (found) location.hash = "#/wallet/" + found.from.hash;
      } catch { toast(t("apiError")); e.target.disabled = false; }
    });
    return;
  }
  let infos;
  try { infos = await Promise.all(list.map(walletToday)); }
  catch (e) { slot.innerHTML = errorHtml(e); return; }

  /* since last visit */
  const baseline = loadJson(LS.baseline, null);
  const changes = [];
  if (baseline && baseline.wallets) {
    for (const info of infos) {
      const prev = baseline.wallets[lc(info.w.address)];
      if (!prev) continue;
      const dTx = info.txCount - prev.txCount;
      const dBal = BigInt(info.balance || "0") - BigInt(prev.balance || "0");
      if (dTx > 0 || dBal !== 0n)
        changes.push(`<li><strong>${esc(info.w.label || info.name || short(info.w.address))}</strong>: ${dTx > 0 ? `+${fmtNum(dTx)} ${t("newTx")}` : ""}${dTx > 0 && dBal !== 0n ? " · " : ""}${dBal !== 0n ? `${t("balanceChange")} ${dBal > 0n ? "+" : ""}${fmtWei(dBal.toString())} QMS` : ""}</li>`);
    }
  }
  const since = $("#sinceSlot");
  if (since && baseline) since.innerHTML = `<div class="banner lime"><h2>★ ${t("sinceTitle")}</h2>
    ${changes.length ? `<ul>${changes.join("")}</ul>` : `<p>${t("sinceNone")}</p>`}</div>`;
  const newBaseline = { at: Date.now(), wallets: {} };
  infos.forEach((i) => { newBaseline.wallets[lc(i.w.address)] = { txCount: i.txCount, balance: i.balance }; });
  saveJson(LS.baseline, newBaseline);

  const totalBal = infos.reduce((s, i) => s + BigInt(i.balance || "0"), 0n);
  slot.innerHTML = `
    <div class="banner"><h2>${t("totalBalance")}: ${fmtWei(totalBal.toString())} QMS</h2>
    <span class="small">${list.length} ${t("watchlist").toLowerCase()} · UTC</span></div>
    <section class="panel"><div class="panel-head"><h2>${t("watchlist")}</h2>
      <button class="btn small" onclick="render()">${t("refresh")}</button></div>
    <div class="panel-body">
    ${infos.map((info) => {
      const w = info.w;
      const stripColors = ["#b8e62e", "#ff7eb6", "#9b7bff", "#ffd23e"];
      let h = 0; for (const c of lc(w.address)) h = (h * 31 + c.charCodeAt(0)) >>> 0;
      return `<article class="wallet-card">
        <div class="strip" style="background:${stripColors[h % 4]}"></div>
        <div class="wc-body">
          <div class="wc-top">${avatarSvg(w.address)}
            <div class="grow" style="flex:1;min-width:0">
              <div style="font-weight:900;font-size:1.1rem">${w.pinned ? "📌 " : ""}${esc(w.label || info.name || t("wallet"))}
                ${info.isContract ? `<span class="badge contract">${t("contract")}</span>` : ""}</div>
              <div class="mono muted">${esc(w.address)}</div>
            </div>
            <div style="text-align:right"><div style="font-weight:900;font-size:1.15rem">${fmtWei(info.balance)} QMS</div>
            <div class="small muted">${fmtNum(info.txCount)} ${t("txs")}</div></div>
          </div>
          <div class="today-line"><strong>${t("today")}:</strong> ${info.truncToday ? "≥" : ""}${fmtNum(info.todayCount)} ${t("txs")}
            · <span class="pos">+${fmtWei(info.inWei.toString())}</span> / <span class="neg">-${fmtWei(info.outWei.toString())}</span> QMS
            · ${t("lastActive")}: ${info.last ? ago(info.last) : t("never")}</div>
          <div class="wc-actions">
            <a class="btn primary small" href="#/wallet/${w.address}">${t("open")}</a>
            <button class="btn small" data-pin="${w.address}">${w.pinned ? t("unpin") : t("pin")}</button>
            <button class="btn small" data-rename="${w.address}">${t("rename")}</button>
            <button class="btn small" data-copy="${w.address}">${t("copy")}</button>
            <button class="btn small pink" data-remove="${w.address}">${t("remove")}</button>
          </div>
        </div></article>`;
    }).join("")}
    </div></section>`;
  slot.querySelectorAll("[data-pin]").forEach((b) => b.addEventListener("click", () => {
    const l = getWatchlist(); const w = l.find((x) => lc(x.address) === lc(b.dataset.pin));
    if (w) { w.pinned = !w.pinned; saveJson(LS.watch, l); render(); }
  }));
  slot.querySelectorAll("[data-rename]").forEach((b) => b.addEventListener("click", () => {
    const l = getWatchlist(); const w = l.find((x) => lc(x.address) === lc(b.dataset.rename));
    if (!w) return;
    const name = prompt(t("renamePrompt"), w.label || "");
    if (name !== null) { w.label = name.trim().slice(0, 40); saveJson(LS.watch, l); render(); }
  }));
  slot.querySelectorAll("[data-copy]").forEach((b) => b.addEventListener("click", () => copyText(b.dataset.copy)));
  slot.querySelectorAll("[data-remove]").forEach((b) => b.addEventListener("click", () => {
    if (!confirm(t("removeConfirm"))) return;
    saveJson(LS.watch, getWatchlist().filter((x) => lc(x.address) !== lc(b.dataset.remove)));
    render();
  }));
}

/* ---------------- wallet detail ---------------- */
async function renderWallet(app, address) {
  recordRecent("wallet", address);
  app.innerHTML = `<a class="back-link" href="#/">${t("back")}</a>` + loadingHtml();
  let addr, counters, tokens, firstPage, transfers;
  const windowStart = new Date(); windowStart.setUTCHours(0, 0, 0, 0);
  windowStart.setUTCDate(windowStart.getUTCDate() - 83);
  try {
    [addr, counters, tokens, firstPage, transfers] = await Promise.all([
      api(`/addresses/${address}`),
      api(`/addresses/${address}/counters`).catch(() => ({})),
      api(`/addresses/${address}/token-balances`).catch(() => []),
      fetchTxPages(address, 12, windowStart.toISOString()),
      api(`/addresses/${address}/token-transfers`).catch(() => ({ items: [], next_page_params: null })),
    ]);
  } catch (e) { app.innerHTML = `<a class="back-link" href="#/">${t("back")}</a>` + errorHtml(e); return; }

  const activityTxs = firstPage.items;
  let listTxs = activityTxs.slice(0, 50);
  let nextParams = firstPage.nextParams;
  let transferParams = transfers.next_page_params;
  let tokenMap = tokenMapFrom(transfers.items);
  let filter = "all", dayFilter = null, renderLimit = 50;

  /* heatmap data: 12 weeks Mon-Sun UTC */
  const today = new Date(); today.setUTCHours(0, 0, 0, 0);
  const dow = (today.getUTCDay() + 6) % 7; // Mon=0
  const gridStart = new Date(today); gridStart.setUTCDate(today.getUTCDate() - dow - 11 * 7);
  const dayCounts = {};
  activityTxs.forEach((tx) => {
    const k = utcDayKey(new Date(tx.timestamp));
    dayCounts[k] = (dayCounts[k] || 0) + 1;
  });
  const maxDay = Math.max(1, ...Object.values(dayCounts));
  let cells = "";
  for (let i = 0; i < 84; i++) {
    const d = new Date(gridStart); d.setUTCDate(gridStart.getUTCDate() + i);
    const k = utcDayKey(d), c = dayCounts[k] || 0;
    const lvl = c === 0 ? 0 : Math.min(4, Math.ceil((c / maxDay) * 4));
    const future = d > today;
    cells += `<button type="button" class="heat-cell l${lvl}${k === utcDayKey(today) ? " today" : ""}" data-day="${k}"
      ${future ? "disabled style='opacity:.25'" : ""} title="${k} UTC · ${c} ${t("txs")}" aria-label="${k}: ${c}"></button>`;
  }
  const dayNames = lang === "id" ? ["Sen", "Sel", "Rab", "Kam", "Jum", "Sab", "Min"] : ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"];
  const activeDays = Object.keys(dayCounts).filter((k) => k >= utcDayKey(gridStart)).length;
  let streak = 0; { const d = new Date(today); if (!dayCounts[utcDayKey(d)]) d.setUTCDate(d.getUTCDate() - 1);
    while (dayCounts[utcDayKey(d)]) { streak++; d.setUTCDate(d.getUTCDate() - 1); } }
  const busiest = Object.entries(dayCounts).sort((a, b) => b[1] - a[1])[0];
  const weekStart = new Date(today); weekStart.setUTCDate(today.getUTCDate() - dow);
  const lastWeekStart = new Date(weekStart); lastWeekStart.setUTCDate(weekStart.getUTCDate() - 7);
  const countRange = (from, to) => activityTxs.filter((tx) => { const ts = new Date(tx.timestamp); return ts >= from && ts < to; }).length;
  const thisWeek = countRange(weekStart, new Date(today.getTime() + 86400000));
  const lastWeek = countRange(lastWeekStart, weekStart);

  /* insight + flow + counterparties (from loaded activity window) */
  let inWei = 0n, outWei = 0n;
  const counterMap = {}, contractMap = {}, typeMap = {}, hourMap = {};
  activityTxs.forEach((tx) => {
    const v = BigInt(tx.value || "0");
    const fromMe = lc(tx.from?.hash) === lc(address), toMe = lc(tx.to?.hash) === lc(address);
    if (toMe && !fromMe) inWei += v;
    if (fromMe) outWei += v;
    const other = fromMe ? tx.to : tx.from;
    if (other && lc(other.hash) !== lc(address)) {
      const e = counterMap[lc(other.hash)] = counterMap[lc(other.hash)] || { hash: other.hash, name: other.name, count: 0, vol: 0n };
      e.count++; e.vol += v;
    }
    if (tx.to?.is_contract) {
      const e = contractMap[lc(tx.to.hash)] = contractMap[lc(tx.to.hash)] || { hash: tx.to.hash, name: tx.to.name, count: 0 };
      e.count++;
    }
    typeMap[classify(tx)] = (typeMap[classify(tx)] || 0) + 1;
    const hr = new Date(tx.timestamp).getUTCHours();
    hourMap[hr] = (hourMap[hr] || 0) + 1;
  });
  const topCounter = Object.values(counterMap).sort((a, b) => b.count - a.count).slice(0, 5);
  const topContract = Object.values(contractMap).sort((a, b) => b.count - a.count)[0];
  const topHour = Object.entries(hourMap).sort((a, b) => b[1] - a[1])[0];
  const oldest = activityTxs.length ? activityTxs[activityTxs.length - 1].timestamp : null;
  const ageDays = oldest ? Math.floor((Date.now() - new Date(oldest).getTime()) / 86400000) : null;
  const tracked = isTracked(address);
  const watchEntry = getWatchlist().find((w) => lc(w.address) === lc(address));

  app.innerHTML = `
  <a class="back-link" href="#/">${t("back")}</a>
  <h1 class="page-title">${esc(watchEntry?.label || addr.name || t("wallet"))}
    ${addr.is_contract ? `<span class="badge contract">${t("contract")}</span>` : ""}
    ${tracked ? `<span class="badge tracked">${t("tracked")}</span>` : ""}</h1>
  <div class="toolbar">
    ${tracked
      ? `<button class="btn pink" id="untrackBtn">${t("stopTracking")}</button>`
      : `<button class="btn primary" id="trackBtn">${t("trackThis")}</button>`}
    <button class="btn" id="copyAddr">${t("copy")} ${t("wallet")}</button>
    <button class="btn" id="copyLink">${t("copyLink")}</button>
    <span class="spacer"></span>
    <button class="btn dark" id="csvBtn">${t("exportCsv")}</button>
  </div>
  <section class="balance-panel">
    <div class="small" style="text-transform:uppercase;font-weight:900;letter-spacing:.1em">${t("balance")}</div>
    <div class="bal">${fmtWei(addr.coin_balance)} QMS</div>
    <div class="addr mono">${esc(address)}</div>
  </section>
  <div class="kv" style="margin-bottom:22px">
    <div class="tile lime"><div class="v">${fmtNum(counters.transactions_count || 0)}</div><div class="k">${t("totalTxCount")}</div></div>
    <div class="tile pink"><div class="v">${fmtNum(counters.token_transfers_count || 0)}</div><div class="k">${t("tokenTransfers")}</div></div>
    <div class="tile yellow"><div class="v">${fmtNum(counters.gas_usage_count || 0)}</div><div class="k">${t("gasUsedTotal")}</div></div>
    <div class="tile purple"><div class="v">${activityTxs.length ? ago(activityTxs[0].timestamp) : t("never")}</div><div class="k">${t("lastActive")}</div></div>
  </div>
  <section class="panel"><div class="panel-head"><h2>${t("activityMap")}</h2></div>
    <div class="panel-body">
      <div class="heat-flex"><div class="day-labels">${dayNames.map((d) => `<span>${d}</span>`).join("")}</div>
      <div class="heatmap-wrap"><div class="heatmap" id="heatmap">${cells}</div></div></div>
      <div class="heat-legend">${t("less")}
        <span class="heat-cell"></span><span class="heat-cell l1"></span><span class="heat-cell l2"></span><span class="heat-cell l3"></span><span class="heat-cell l4"></span>
        ${t("more")} · UTC</div>
      ${firstPage.truncated ? `<p class="small"><strong>⚠ ${t("truncatedNote")}</strong> (${fmtNum(activityTxs.length)} ${t("txs")})</p>` : ""}
      <div class="kv" style="margin-top:14px">
        <div class="tile"><div class="v">${fmtNum(activeDays)}</div><div class="k">${t("activeDays")}</div></div>
        <div class="tile"><div class="v">${fmtNum(streak)}</div><div class="k">${t("streak")}</div></div>
        <div class="tile"><div class="v">${busiest ? fmtNum(busiest[1]) : 0}</div><div class="k">${t("busiestDay")}${busiest ? " · " + busiest[0] : ""}</div></div>
        <div class="tile"><div class="v">${fmtNum(thisWeek)} / ${fmtNum(lastWeek)}</div><div class="k">${t("thisWeek")} / ${t("lastWeek")}</div></div>
      </div>
    </div></section>
  <div class="grid">
    <div>
      <section class="panel"><div class="panel-head pink"><h2>${t("insight")}</h2></div>
        <div class="panel-body"><div class="kv">
          <div class="tile"><div class="v">${ageDays === null ? "—" : (firstPage.truncated ? "≥" : "") + fmtNum(ageDays) + " " + t("days")}</div><div class="k">${t("walletAge")}</div></div>
          <div class="tile"><div class="v">${fmtNum(Object.keys(counterMap).length)}</div><div class="k">${t("uniqueCounterparties")}</div></div>
          <div class="tile"><div class="v">${topHour ? String(topHour[0]).padStart(2, "0") + ":00" : "—"}</div><div class="k">${t("mostActiveHour")}</div></div>
          <div class="tile"><div class="v" style="font-size:1rem">${topContract ? esc(topContract.name || short(topContract.hash)) : "—"}</div><div class="k">${t("topContract")}${topContract ? " · " + fmtNum(topContract.count) + "×" : ""}</div></div>
        </div>
        <p>${Object.entries(typeMap).sort((a, b) => b[1] - a[1]).map(([k, v]) => `<span class="badge ${{swap:"swap",transfer:"transfer",liquidity:"liquidity",approve:"approve",deploy:"deploy",claim:"claim",mint:"mint",contractAct:"contract"}[k]}">${t(k)} ${fmtNum(v)}</span>`).join(" ")}</p>
        </div></section>
      <section class="panel"><div class="panel-head yellow"><h2>${t("fundFlow")}</h2></div>
        <div class="panel-body"><div class="kv">
          <div class="tile lime"><div class="v">+${fmtWei(inWei.toString())}</div><div class="k">${t("inflow")}</div></div>
          <div class="tile pink"><div class="v">-${fmtWei(outWei.toString())}</div><div class="k">${t("outflow")}</div></div>
          <div class="tile"><div class="v">${inWei - outWei >= 0n ? "+" : ""}${fmtWei((inWei - outWei).toString())}</div><div class="k">${t("net")}</div></div>
        </div></div></section>
      <section class="panel"><div class="panel-head purple"><h2>${t("topCounterparties")}</h2></div>
        <div class="rows">${topCounter.length ? topCounter.map((c) => `<a class="row" href="#/wallet/${c.hash}">
          ${avatarSvg(c.hash, 32)}<span class="grow"><span class="title">${esc(c.name || short(c.hash))}</span>
          <span class="sub mono">${esc(c.hash)}</span></span>
          <span class="amt">${fmtNum(c.count)}×<div class="small muted">${fmtWei(c.vol.toString())} QMS</div></span></a>`).join("")
          : `<div class="empty">${t("noTx")}</div>`}</div></section>
    </div>
    <aside class="side">
      <section class="panel"><div class="panel-head black"><h2>${t("tokens")}</h2></div>
        <div class="panel-body">
        ${tokens.length ? `<div class="token-grid">${tokens.slice(0, 24).map((tk) => {
          const sym = tk.token?.symbol || "?";
          const colors = ["#b8e62e", "#ff7eb6", "#9b7bff", "#ffd23e"];
          let h = 0; for (const c of sym) h = (h * 31 + c.charCodeAt(0)) >>> 0;
          return `<div class="token-card"><span class="token-ava" style="background:${colors[h % 4]}">${esc(sym.slice(0, 2).toUpperCase())}</span>
            <span><strong>${fmtToken(tk.value, tk.token?.decimals)} ${esc(sym)}</strong>
            <div class="small muted">${esc(tk.token?.name || "")}</div></span></div>`;
        }).join("")}</div>` : `<div class="empty">${t("noTokens")}</div>`}
        </div></section>
    </aside>
  </div>
  <section class="panel"><div class="panel-head"><h2>${t("transactions")}</h2></div>
    <div class="panel-body" style="padding-bottom:0">
      <div id="dayBanner"></div>
      <div class="filters" id="txFilters">
        ${["all", "inF", "outF", "contractF"].map((f) => `<button class="filter-chip${f === "all" ? " active" : ""}" data-filter="${f}">${t(f)}</button>`).join("")}
      </div>
    </div>
    <div class="rows" id="txRows"></div>
    <div class="panel-body toolbar">
      <button class="btn" id="showMoreBtn">${t("showMore")}</button>
      <button class="btn primary" id="loadOlderBtn">${t("loadOlder")}</button>
    </div>
  </section>`;

  const trackBtn = $("#trackBtn"), untrackBtn = $("#untrackBtn");
  if (trackBtn) trackBtn.addEventListener("click", () => { addWatch(address, addr.name || ""); render(); });
  if (untrackBtn) untrackBtn.addEventListener("click", () => {
    saveJson(LS.watch, getWatchlist().filter((w) => lc(w.address) !== lc(address))); render();
  });
  $("#copyAddr").addEventListener("click", () => copyText(address));
  $("#copyLink").addEventListener("click", () => copyText(location.href));

  function visibleTxs() {
    let src = dayFilter ? activityTxs.filter((tx) => utcDayKey(new Date(tx.timestamp)) === dayFilter) : listTxs;
    if (filter !== "all") src = src.filter((tx) => {
      const fromMe = lc(tx.from?.hash) === lc(address), toMe = lc(tx.to?.hash) === lc(address);
      const v = BigInt(tx.value || "0");
      if (filter === "inF") return toMe && !fromMe;
      if (filter === "outF") return fromMe && v > 0n;
      return !!tx.method && v === 0n;
    });
    return src;
  }
  function drawTxs() {
    const vis = visibleTxs();
    const shown = vis.slice(0, Math.min(renderLimit, 300));
    $("#txRows").innerHTML = shown.length ? shown.map((tx) => txRow(tx, address, tokenMap)).join("") : `<div class="empty">${t("noTx")}</div>`;
    $("#showMoreBtn").style.display = vis.length > shown.length && renderLimit < 300 ? "" : "none";
    $("#loadOlderBtn").style.display = !dayFilter && nextParams ? "" : "none";
    const db = $("#dayBanner");
    if (dayFilter) db.innerHTML = `<div class="banner lime" style="margin-bottom:12px"><strong>${t("dayFilter")} ${dayFilter} UTC</strong>
      · ${fmtNum(vis.length)} ${t("txs")}${vis.length > 300 ? ` · ${t("showingLatest")} 300` : ""}
      <button class="btn small" id="clearDayBtn">${t("clearDay")}</button></div>`;
    else db.innerHTML = "";
    const cd = $("#clearDayBtn");
    if (cd) cd.addEventListener("click", () => {
      dayFilter = null; renderLimit = 50;
      document.querySelectorAll(".heat-cell.selected").forEach((c) => c.classList.remove("selected"));
      drawTxs();
    });
  }
  drawTxs();
  $("#txFilters").addEventListener("click", (e) => {
    const b = e.target.closest("[data-filter]"); if (!b) return;
    filter = b.dataset.filter; renderLimit = 50;
    document.querySelectorAll("#txFilters .filter-chip").forEach((c) => c.classList.toggle("active", c === b));
    drawTxs();
  });
  $("#heatmap").addEventListener("click", (e) => {
    const c = e.target.closest("[data-day]"); if (!c || c.disabled) return;
    document.querySelectorAll(".heat-cell.selected").forEach((x) => x.classList.remove("selected"));
    c.classList.add("selected");
    dayFilter = c.dataset.day; renderLimit = 300;
    drawTxs();
    $("#txRows").scrollIntoView({ behavior: "smooth", block: "start" });
  });
  $("#showMoreBtn").addEventListener("click", () => { renderLimit += 100; drawTxs(); });
  $("#loadOlderBtn").addEventListener("click", async (e) => {
    e.target.disabled = true;
    try {
      const d = await api(`/addresses/${address}/transactions${pageQs(nextParams)}`);
      const seen = new Set(listTxs.map((x) => x.hash));
      listTxs = listTxs.concat((d.items || []).filter((x) => !seen.has(x.hash)));
      nextParams = d.next_page_params;
      if (transferParams) {
        const td = await api(`/addresses/${address}/token-transfers${pageQs(transferParams)}`).catch(() => null);
        if (td) { tokenMap = Object.assign(tokenMap, tokenMapFrom(td.items)); transferParams = td.next_page_params; }
      }
      renderLimit += 50; drawTxs();
    } catch { toast(t("apiError")); }
    e.target.disabled = false;
  });
  $("#csvBtn").addEventListener("click", () => {
    const rows = [["hash", "block", "timestamp_utc", "activity", "method", "from", "to", "value_qms_wei", "fee_wei", "status"]];
    visibleTxs().forEach((tx) => rows.push([tx.hash, tx.block_number, tx.timestamp, classify(tx), tx.method || "",
      tx.from?.hash || "", tx.to?.hash || "", tx.value, tx.fee?.value || "", tx.status || ""]));
    const csv = rows.map((r) => r.map((c) => `"${String(c).replace(/"/g, '""')}"`).join(",")).join("\n");
    const a = document.createElement("a");
    a.href = URL.createObjectURL(new Blob([csv], { type: "text/csv" }));
    a.download = `qtrail-${address.slice(0, 10)}-transactions.csv`;
    a.click(); URL.revokeObjectURL(a.href);
  });
}

/* ---------------- tx detail ---------------- */
async function renderTx(app, hash) {
  app.innerHTML = `<a class="back-link" href="#/">${t("back")}</a>` + loadingHtml();
  let tx, moves, internal;
  try {
    [tx, moves, internal] = await Promise.all([
      api(`/transactions/${hash}`),
      api(`/transactions/${hash}/token-transfers`).catch(() => ({ items: [] })),
      api(`/transactions/${hash}/internal-transactions`).catch(() => ({ items: [] })),
    ]);
  } catch (e) {
    if (e.code === 404) { /* maybe a block hash */
      try { const b = await api(`/blocks/${hash}`); location.hash = "#/block/" + b.height; return; } catch { /* fallthrough */ }
    }
    app.innerHTML = `<a class="back-link" href="#/">${t("back")}</a>` + errorHtml(e); return;
  }
  recordRecent("tx", hash);
  const trackedSet = new Set(getWatchlist().map((w) => lc(w.address)));
  const party = (a) => a ? `${addrLink(a)} <span class="mono muted">${esc(a.hash)}</span>${trackedSet.has(lc(a.hash)) ? ` <span class="badge tracked">${t("tracked")}</span>` : ""}` : "—";
  app.innerHTML = `
  <a class="back-link" href="#/">${t("back")}</a>
  <h1 class="page-title">${t("txDetail")} <span class="badge ${actClass(tx)}">${actLabel(tx)}</span></h1>
  <div class="toolbar">
    <button class="btn" id="copyHash">${t("copy")} hash</button>
    <button class="btn" id="copyLink">${t("copyLink")}</button>
    <a class="btn primary" href="#/block/${tx.block_number}">${t("block")} ${fmtNum(tx.block_number)}</a>
  </div>
  <section class="panel"><table class="detail-table">
    <tr><th>${t("hash")}</th><td class="mono">${esc(tx.hash)}</td></tr>
    <tr><th>${t("status")}</th><td>${tx.status === "error" ? `<span class="badge fail">${t("failed")}</span>` : `<span class="badge swap">${t("success")}</span>`}</td></tr>
    <tr><th>${t("block")}</th><td><a href="#/block/${tx.block_number}">${fmtNum(tx.block_number)}</a></td></tr>
    <tr><th>${t("timeUtc")}</th><td>${fmtDateTimeUTC(tx.timestamp)} <span class="muted">(${ago(tx.timestamp)})</span></td></tr>
    <tr><th>${t("from")}</th><td>${party(tx.from)}</td></tr>
    <tr><th>${t("to")}</th><td>${tx.created_contract ? `${t("createdContract")}: ${party(tx.created_contract)}` : party(tx.to)}</td></tr>
    <tr><th>${t("value")}</th><td><strong>${fmtWei(tx.value)} QMS</strong></td></tr>
    <tr><th>${t("fee")}</th><td>${tx.fee ? fmtWei(tx.fee.value, 9) + " QMS" : "—"}</td></tr>
    <tr><th>${t("method")}</th><td class="mono">${esc(tx.method || "—")}</td></tr>
    <tr><th>${t("gasUsed")}</th><td>${fmtNum(tx.gas_used || 0)}</td></tr>
  </table></section>
  ${moves.items?.length ? `<section class="panel"><div class="panel-head pink"><h2>${t("tokenMoves")}</h2></div>
    <div class="rows">${moves.items.map((mv) => `<div class="row">
      <span class="badge transfer">${esc(mv.token?.symbol || "?")}</span>
      <span class="grow"><span class="title">${fmtToken(mv.total?.value, mv.total?.decimals ?? mv.token?.decimals)} ${esc(mv.token?.symbol || "")}</span>
      <span class="sub">${esc(mv.from?.name || short(mv.from?.hash))} → ${esc(mv.to?.name || short(mv.to?.hash))}</span></span>
    </div>`).join("")}</div></section>` : ""}
  ${internal.items?.length ? `<section class="panel"><div class="panel-head yellow"><h2>${t("internalTx")}</h2></div>
    <div class="rows">${internal.items.map((it) => `<div class="row">
      <span class="badge contract">${esc(it.type || "call")}</span>
      <span class="grow"><span class="title">${fmtWei(it.value)} QMS</span>
      <span class="sub">${esc(short(it.from?.hash))} → ${esc(short(it.to?.hash))}</span></span>
    </div>`).join("")}</div></section>` : ""}`;
  $("#copyHash").addEventListener("click", () => copyText(tx.hash));
  $("#copyLink").addEventListener("click", () => copyText(location.href));
}

/* ---------------- block detail ---------------- */
async function renderBlock(app, id) {
  app.innerHTML = `<a class="back-link" href="#/">${t("back")}</a>` + loadingHtml();
  let block, txs = [], params = null, truncated = false;
  try {
    block = await api(`/blocks/${id}`);
    for (let p = 0; p < 20; p++) {
      const d = await api(`/blocks/${block.height}/transactions${pageQs(params)}`);
      txs = txs.concat(d.items || []);
      params = d.next_page_params;
      if (!params) break;
      if (p === 19) truncated = true;
    }
  } catch (e) { app.innerHTML = `<a class="back-link" href="#/">${t("back")}</a>` + errorHtml(e); return; }
  recordRecent("block", String(block.height));
  const seen = new Set();
  txs = txs.filter((x) => !seen.has(x.hash) && seen.add(x.hash));

  const watch = getWatchlist();
  const trackedSet = new Set(watch.map((w) => lc(w.address)));
  const trackedTxs = txs.filter((tx) => trackedSet.has(lc(tx.from?.hash)) || trackedSet.has(lc(tx.to?.hash)));
  /* attach token moves for tracked txs (few requests) */
  const tokenMap = {};
  await Promise.allSettled(trackedTxs.slice(0, 10).map(async (tx) => {
    const d = await api(`/transactions/${tx.hash}/token-transfers`);
    tokenMap[lc(tx.hash)] = d.items || [];
  }));
  const counts = {};
  txs.forEach((tx) => { counts[classify(tx)] = (counts[classify(tx)] || 0) + 1; });
  let filter = "all", renderLimit = 100;

  const trackedSummary = trackedTxs.map((tx) => {
    const mine = watch.find((w) => lc(w.address) === lc(tx.from?.hash) || lc(w.address) === lc(tx.to?.hash));
    const moves = tokenMap[lc(tx.hash)] || [];
    const recv = moves.filter((m) => lc(m.to?.hash) === lc(mine.address))
      .map((m) => `${fmtToken(m.total?.value, m.total?.decimals ?? m.token?.decimals)} ${m.token?.symbol || ""}`).join(", ");
    const sentQms = lc(tx.from?.hash) === lc(mine.address) && BigInt(tx.value || "0") > 0n
      ? `${fmtWei(tx.value)} QMS` : "";
    return `<li><strong>${esc(mine.label || short(mine.address))}</strong> · ${actLabel(tx)}${sentQms ? ` — ${t("sent")} ${sentQms}` : ""}${recv ? `, ${t("received")} ${esc(recv)}` : ""}
      · <a href="#/tx/${tx.hash}">${short(tx.hash)}</a></li>`;
  }).join("");

  app.innerHTML = `
  <a class="back-link" href="#/">${t("back")}</a>
  <h1 class="page-title">${t("block")} #${fmtNum(block.height)}</h1>
  <div class="toolbar">
    <form id="otherBlock" style="display:flex;gap:8px">
      <input type="text" id="otherBlockInput" inputmode="numeric" placeholder="${t("checkOtherBlock")}…" style="width:190px" aria-label="${t("checkOtherBlock")}">
      <button class="btn primary" type="submit">${t("go")}</button>
    </form>
    <span class="spacer"></span>
    <button class="btn" id="copyLink">${t("copyLink")}</button>
  </div>
  ${trackedTxs.length
    ? `<div class="banner lime"><h2>★ ${trackedTxs.length}× — ${t("trackedInBlock")}</h2><ul>${trackedSummary}</ul></div>`
    : `<div class="banner"><h2>${t("noTrackedInBlock")}</h2><p>${fmtNum(txs.length)} ${t("checkedTx")}${truncated ? " ⚠" : ""}</p></div>`}
  <section class="panel"><table class="detail-table">
    <tr><th>${t("hash")}</th><td class="mono">${esc(block.hash)}</td></tr>
    <tr><th>${t("timeUtc")}</th><td>${fmtDateTimeUTC(block.timestamp)} <span class="muted">(${ago(block.timestamp)})</span></td></tr>
    <tr><th>${t("transactions")}</th><td>${fmtNum(block.transactions_count ?? txs.length)}</td></tr>
    <tr><th>${t("miner")}</th><td>${block.miner ? addrLink(block.miner) + ` <span class="mono muted">${esc(block.miner.hash)}</span>` : "—"}</td></tr>
    <tr><th>${t("gasUsed")}</th><td>${fmtNum(block.gas_used)} / ${fmtNum(block.gas_limit)}</td></tr>
    <tr><th>${t("finality")}</th><td>${esc(block.finality || "—")}</td></tr>
  </table></section>
  <section class="panel"><div class="panel-head"><h2>${t("transactions")} (${fmtNum(txs.length)}${truncated ? "+" : ""})</h2></div>
    <div class="panel-body" style="padding-bottom:0"><div class="filters" id="blockFilters">
      <button class="filter-chip active" data-filter="all">${t("all")} ${fmtNum(txs.length)}</button>
      ${trackedTxs.length ? `<button class="filter-chip" data-filter="tracked">★ ${t("tracked")} ${fmtNum(trackedTxs.length)}</button>` : ""}
      ${Object.entries(counts).sort((a, b) => b[1] - a[1]).map(([k, v]) =>
        `<button class="filter-chip" data-filter="${k}">${t(k)} ${fmtNum(v)}</button>`).join("")}
    </div>
    ${truncated ? `<p class="small"><strong>⚠ ${t("truncatedNote")}</strong></p>` : ""}
    </div>
    <div class="rows" id="blockTxRows"></div>
    <div class="panel-body"><button class="btn" id="blockMore">${t("showMore")}</button></div>
  </section>`;

  $("#otherBlock").addEventListener("submit", (e) => {
    e.preventDefault();
    const v = $("#otherBlockInput").value.trim();
    if (/^\d+$/.test(v)) location.hash = "#/block/" + v;
    else if (isHash(v)) location.hash = "#/tx/" + v;
  });
  $("#copyLink").addEventListener("click", () => copyText(location.href));
  function drawBlockTxs() {
    let vis = txs;
    if (filter === "tracked") vis = trackedTxs;
    else if (filter !== "all") vis = txs.filter((tx) => classify(tx) === filter);
    const shown = vis.slice(0, renderLimit);
    $("#blockTxRows").innerHTML = shown.length ? shown.map((tx) => {
      const self = watch.find((w) => lc(w.address) === lc(tx.from?.hash) || lc(w.address) === lc(tx.to?.hash));
      return txRow(tx, self ? self.address : null, tokenMap);
    }).join("") : `<div class="empty">${t("noTx")}</div>`;
    $("#blockMore").style.display = vis.length > shown.length ? "" : "none";
  }
  drawBlockTxs();
  $("#blockFilters").addEventListener("click", (e) => {
    const b = e.target.closest("[data-filter]"); if (!b) return;
    filter = b.dataset.filter; renderLimit = 100;
    document.querySelectorAll("#blockFilters .filter-chip").forEach((c) => c.classList.toggle("active", c === b));
    drawBlockTxs();
  });
  $("#blockMore").addEventListener("click", () => { renderLimit += 100; drawBlockTxs(); });
}

/* ---------------- router / chrome ---------------- */
function render() {
  clearInterval(homeTimer);
  const app = $("#app");
  const hash = location.hash || "#/";
  const parts = hash.replace(/^#\//, "").split("/");
  window.scrollTo(0, 0);
  if (parts[0] === "wallet" && isAddr(parts[1] || "")) renderWallet(app, parts[1]);
  else if (parts[0] === "block" && /^\d+$/.test(parts[1] || "")) renderBlock(app, parts[1]);
  else if (parts[0] === "tx" && isHash(parts[1] || "")) renderTx(app, parts[1]);
  else renderHome(app);
}
function applyLang() {
  document.documentElement.lang = lang;
  $("#langId").classList.toggle("active", lang === "id");
  $("#langEn").classList.toggle("active", lang === "en");
  $("#footerTagline").textContent = t("tagline");
  $("#footerNote").textContent = t("footerNote");
}
$("#langId").addEventListener("click", () => { lang = "id"; localStorage.setItem(LS.lang, lang); applyLang(); render(); });
$("#langEn").addEventListener("click", () => { lang = "en"; localStorage.setItem(LS.lang, lang); applyLang(); render(); });
document.addEventListener("keydown", (e) => {
  if (e.key === "/" && !/INPUT|TEXTAREA/.test(document.activeElement.tagName)) {
    const s = $("#searchInput"); if (s) { e.preventDefault(); s.focus(); }
  }
});
setInterval(() => {
  const d = new Date();
  $("#utcClock").textContent =
    [d.getUTCHours(), d.getUTCMinutes(), d.getUTCSeconds()].map((n) => String(n).padStart(2, "0")).join(":") + " UTC";
}, 1000);
window.addEventListener("hashchange", render);
applyLang();
render();
