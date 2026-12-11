[fontaine-rpg-telegram-miniapp.html](https://github.com/user-attachments/files/36240086/fontaine-rpg-telegram-miniapp.html)
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<title>Арлекино и Фурина — Фонтейн RPG (Telegram)</title>
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no, viewport-fit=cover, shrink-to-fit=no">
<meta name="color-scheme" content="dark">
<meta name="theme-color" content="#071326">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="format-detection" content="telephone=no">
<!-- Telegram Mini App SDK -->
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;800&family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<style>
/* ============================================================================
   ЧАСТЬ 1: СОХРАНЁННЫЕ СТИЛИ ОРИГИНАЛЬНОЙ АНИМАЦИИ ПОГОНИ
   ============================================================================ */
*{box-sizing:border-box;user-select:none;-webkit-tap-highlight-color:transparent}
html,body{margin:0;height:100%;overflow:hidden;overscroll-behavior:none;background:#0f172a;font-family:system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
canvas#c{display:block;width:100vw;height:100vh;height:100dvh;touch-action:none}
#bar{position:fixed;left:50%;transform:translateX(-50%);bottom:calc(10px + env(safe-area-inset-bottom,0px));width:min(96%,900px);display:flex;flex-wrap:wrap;gap:10px;align-items:center;justify-content:center;padding:10px 14px;border-radius:22px;background:rgba(255,255,255,.75);backdrop-filter:blur(16px);-webkit-backdrop-filter:blur(16px);border:1px solid rgba(255,255,255,.85);box-shadow:0 12px 30px rgba(15,23,42,.25);color:#1e293b;transition:background .6s,color .6s;z-index:30}
#bar.dk{background:rgba(28,18,40,.75);color:#ffedd5;border-color:rgba(251,191,146,.3)}
#bar button{font:inherit;font-weight:800;font-size:13px;border:0;border-radius:14px;padding:8px 14px;cursor:pointer;transition:transform .15s}
#bar button:active{transform:scale(.95)}
#play{background:#0f172a;color:#fff}
#theme{background:#fbbf24;color:#1e293b}
.d{background:rgba(15,23,42,.1);color:inherit;padding:6px 10px}
.d.on{background:#fff;color:#0f172a}
.sp{display:flex;align-items:center;gap:8px;font-weight:800;font-size:12px}
#val{min-width:44px;font-size:18px;font-variant-numeric:tabular-nums}
#bar input[type=range]{width:160px;accent-color:#e11d48}
@media(max-width:700px){#bar{gap:8px;padding:10px;border-radius:20px}#bar button{min-height:40px;font-size:14px}.sp{flex:1 1 100%}#bar input[type=range]{flex:1;width:auto;min-width:0;height:28px}#ds{display:flex;gap:4px}.d{padding:6px 9px}}

/* ============================================================================
   ЧАСТЬ 2: СТИЛИ RPG-РЕЖИМА (СТИЛЬ ФОНТЕЙНА — СИНЕ-ГОЛУБАЯ И ЗОЛОТАЯ ГАММА)
   ============================================================================ */
#rpg-root{
  position:fixed;
  inset:0;
  z-index:50;
  display:flex;
  flex-direction:column;
  font-family:'Inter',system-ui,-apple-system,sans-serif;
  color:#e6f6ff;
  background:
    radial-gradient(circle at 18% 12%, rgba(56,189,248,.22), transparent 42%),
    radial-gradient(circle at 82% 18%, rgba(251,191,36,.16), transparent 40%),
    linear-gradient(155deg, #071326 0%, #0d2240 48%, #071122 100%);
  overflow:hidden;
  user-select:text;
}
#rpg-root.hidden-mode{display:none!important}
#rpg-root button{user-select:none;cursor:pointer;font-family:inherit;transition:all .18s ease}
#rpg-root button:active:not(:disabled){transform:scale(.97)}
#rpg-root button:disabled{opacity:.45;cursor:not-allowed}

.f-title{font-family:'Cinzel','Inter',serif;letter-spacing:.04em}

.f-glass{
  background:rgba(10,27,54,.76);
  backdrop-filter:blur(16px);
  -webkit-backdrop-filter:blur(16px);
  border:1px solid rgba(125,211,252,.24);
  box-shadow:0 16px 40px rgba(2,8,20,.55), inset 0 1px 0 rgba(255,255,255,.12);
  border-radius:20px;
}

.f-gold-border{
  border:1px solid rgba(251,191,36,.42);
  box-shadow:0 12px 32px rgba(2,8,20,.5), 0 0 24px rgba(251,191,36,.08);
}

.f-btn{
  background:linear-gradient(135deg, rgba(14,116,144,.65), rgba(30,64,175,.65));
  border:1px solid rgba(125,211,252,.45);
  color:#f0f9ff;
  border-radius:14px;
  padding:10px 16px;
  font-weight:700;
  font-size:13.5px;
  display:inline-flex;
  align-items:center;
  justify-content:center;
  gap:8px;
}
.f-btn:hover:not(:disabled){
  background:linear-gradient(135deg, rgba(2,132,199,.85), rgba(37,99,235,.85));
  border-color:rgba(251,191,36,.75);
  box-shadow:0 0 18px rgba(56,189,248,.35);
}

.f-btn-gold{
  background:linear-gradient(135deg, #d97706 0%, #f59e0b 50%, #fbbf24 100%);
  border:1px solid rgba(254,243,199,.7);
  color:#091528;
  font-weight:800;
  border-radius:14px;
  padding:11px 18px;
}
.f-btn-gold:hover:not(:disabled){
  filter:brightness(1.08);
  box-shadow:0 0 22px rgba(251,191,36,.45);
}

.f-btn-crimson{
  background:linear-gradient(135deg, rgba(153,27,27,.75), rgba(190,18,60,.75));
  border:1px solid rgba(251,113,133,.5);
  color:#ffe4e6;
  font-weight:700;
  border-radius:14px;
  padding:10px 16px;
}
.f-btn-crimson:hover:not(:disabled){
  background:linear-gradient(135deg, rgba(185,28,28,.92), rgba(225,29,72,.92));
}

/* Верхняя панель RPG */
#rpg-topbar{
  display:flex;
  flex-wrap:wrap;
  align-items:center;
  justify-content:space-between;
  gap:10px;
  padding:10px 16px;
  background:rgba(6,18,38,.88);
  border-bottom:1px solid rgba(125,211,252,.22);
  z-index:20;
}
#rpg-topbar.hidden-bar{display:none}

.f-badge{
  display:inline-flex;
  align-items:center;
  gap:6px;
  padding:5px 11px;
  border-radius:999px;
  font-size:12.5px;
  font-weight:700;
  background:rgba(15,40,76,.85);
  border:1px solid rgba(125,211,252,.28);
}

/* Навигация в игре */
#rpg-nav{
  display:flex;
  flex-wrap:nowrap;
  overflow-x:auto;
  gap:6px;
  padding:8px 14px;
  background:rgba(8,22,46,.72);
  border-bottom:1px solid rgba(125,211,252,.16);
  scrollbar-width:thin;
}
#rpg-nav.hidden-bar{display:none}
.rpg-tab{
  white-space:nowrap;
  padding:8px 13px;
  border-radius:12px;
  font-size:13px;
  font-weight:700;
  background:rgba(15,38,72,.55);
  color:#bae6fd;
  border:1px solid rgba(125,211,252,.18);
}
.rpg-tab:hover{background:rgba(21,55,102,.8);color:#fff}
.rpg-tab.active{
  background:linear-gradient(135deg, rgba(2,132,199,.85), rgba(217,119,6,.55));
  color:#fff;
  border-color:rgba(251,191,36,.75);
  box-shadow:0 0 14px rgba(56,189,248,.28);
}

/* Основной контейнер контента RPG */
#rpg-main{
  flex:1;
  overflow-y:auto;
  padding:16px;
  scroll-behavior:smooth;
}

@keyframes rpgFadeIn{
  from{opacity:0;transform:translateY(10px) scale(.99)}
  to{opacity:1;transform:translateY(0) scale(1)}
}
.rpg-anim{animation:rpgFadeIn .28s cubic-bezier(.22,1,.36,1) both}

/* Боевая анимация и плавающий урон */
@keyframes hitShake{
  0%,100%{transform:translateX(0)}
  20%{transform:translateX(-10px) rotate(-1.5deg)}
  45%{transform:translateX(10px) rotate(1.5deg)}
  70%{transform:translateX(-6px)}
  85%{transform:translateX(5px)}
}
.hit-shake{animation:hitShake .38s ease}

@keyframes floatUp{
  0%{opacity:0;transform:translate(-50%, 6px) scale(.85)}
  20%{opacity:1;transform:translate(-50%, -8px) scale(1.08)}
  80%{opacity:1;transform:translate(-50%, -32px) scale(1)}
  100%{opacity:0;transform:translate(-50%, -44px) scale(.92)}
}
.dmg-popup{
  position:absolute;
  left:50%;
  top:10%;
  pointer-events:none;
  font-weight:900;
  text-shadow:0 2px 10px rgba(0,0,0,.85);
  animation:floatUp 1.05s ease-out forwards;
  z-index:15;
  white-space:nowrap;
}

/* Плавающая кнопка возврата в главное меню из режима анимации */
#return-to-menu-btn{
  position:fixed;
  top:calc(12px + env(safe-area-inset-top,0px));
  right:14px;
  z-index:40;
  display:none;
  align-items:center;
  gap:8px;
  padding:9px 15px;
  border-radius:16px;
  font-family:'Inter',sans-serif;
  font-weight:800;
  font-size:13px;
  color:#f0f9ff;
  background:rgba(8,24,48,.82);
  backdrop-filter:blur(12px);
  border:1px solid rgba(125,211,252,.5);
  box-shadow:0 8px 24px rgba(2,8,23,.45);
  cursor:pointer;
}
#return-to-menu-btn:hover{
  border-color:rgba(251,191,36,.85);
  background:rgba(14,40,78,.92);
}
#return-to-menu-btn.visible{display:inline-flex}

/* Тост-уведомления */
#rpg-toast-box{
  position:fixed;
  bottom:18px;
  right:18px;
  z-index:120;
  display:flex;
  flex-direction:column;
  gap:8px;
  max-width:min(92vw, 380px);
  pointer-events:none;
}
.rpg-toast{
  background:rgba(8,25,52,.94);
  border:1px solid rgba(251,191,36,.6);
  color:#f8fafc;
  padding:11px 15px;
  border-radius:14px;
  font-size:13px;
  font-weight:600;
  box-shadow:0 12px 28px rgba(0,0,0,.55);
  animation:rpgFadeIn .25s ease;
}

/* Модальное окно подтверждения */
#rpg-modal-backdrop{
  position:fixed;
  inset:0;
  z-index:130;
  background:rgba(2,8,20,.72);
  backdrop-filter:blur(6px);
  display:none;
  align-items:center;
  justify-content:center;
  padding:16px;
}
#rpg-modal-backdrop.open{display:flex}

/* Кастомный скроллбар внутри RPG */
#rpg-main::-webkit-scrollbar,
.rpg-scroll::-webkit-scrollbar{width:7px;height:7px}
#rpg-main::-webkit-scrollbar-thumb,
.rpg-scroll::-webkit-scrollbar-thumb{background:rgba(125,211,252,.28);border-radius:999px}
#rpg-main::-webkit-scrollbar-track,
.rpg-scroll::-webkit-scrollbar-track{background:transparent}

@media(max-width:640px){
  #rpg-main{padding:11px}
  .f-btn,.f-btn-gold,.f-btn-crimson{padding:10px 13px;font-size:13px}
}


/* ==========================================================================
   АДАПТАЦИЯ ПОД ТЕЛЕФОН / ПЛАНШЕТ / ПК
   Полный экран, portrait + landscape, safe-area, удобные touch-зоны.
   Игровая логика и Canvas-анимация не меняются.
   ========================================================================== */
html, body {
  width: 100%;
  min-width: 0;
  height: 100%;
  min-height: 100%;
  margin: 0;
  padding: 0;
  overflow: hidden;
  overscroll-behavior: none;
  -webkit-text-size-adjust: 100%;
  -webkit-tap-highlight-color: transparent;
}

body {
  min-height: 100vh;
  min-height: 100dvh;
}

#c {
  width: 100%;
  height: 100vh;
  height: 100dvh;
  display: block;
}

#rpg-root {
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100vh;
  height: 100dvh;
  min-height: 0;
  min-width: 0;
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

#rpg-topbar,
#rpg-nav {
  flex: 0 0 auto;
  min-width: 0;
}

#rpg-main {
  flex: 1 1 auto;
  min-height: 0;
  min-width: 0;
  overscroll-behavior: contain;
  -webkit-overflow-scrolling: touch;
  overflow-x: hidden;
  overflow-y: auto;
  padding-bottom: max(16px, env(safe-area-inset-bottom, 0px));
}

#rpg-main > * {
  min-width: 0;
  max-width: 100%;
}

/* Универсальные удобства для сенсорных экранов */
#rpg-root button,
#bar button,
#return-to-menu-btn {
  touch-action: manipulation;
  -webkit-tap-highlight-color: transparent;
  min-height: 40px;
}

#rpg-modal-backdrop {
  padding:
    max(12px, env(safe-area-inset-top, 0px))
    max(12px, env(safe-area-inset-right, 0px))
    max(12px, env(safe-area-inset-bottom, 0px))
    max(12px, env(safe-area-inset-left, 0px));
  overflow-y: auto;
}

#rpg-toast-box {
  bottom: max(12px, env(safe-area-inset-bottom, 0px));
  right: max(12px, env(safe-area-inset-right, 0px));
  max-width: min(92vw, 380px);
}

/* ---------- ПК и большие экраны (≥1101px) ---------- */
@media screen and (min-width: 1101px) {
  #rpg-main {
    padding: 20px 24px max(20px, env(safe-area-inset-bottom, 0px));
  }
  #rpg-topbar {
    padding: 12px 22px;
  }
  #rpg-nav {
    padding: 10px 18px;
    gap: 8px;
  }
  .rpg-tab {
    padding: 9px 16px;
    font-size: 13.5px;
  }
  #bar {
    width: min(96%, 960px);
  }
}

/* ---------- Планшеты и средние окна (761px – 1100px) ---------- */
@media screen and (min-width: 761px) and (max-width: 1100px) {
  #rpg-main {
    padding: 14px 16px max(16px, env(safe-area-inset-bottom, 0px));
  }
  #rpg-nav {
    overflow-x: auto;
    scrollbar-width: thin;
    gap: 6px;
    padding: 8px 12px;
  }
  .rpg-tab {
    flex: 0 0 auto;
    padding: 8px 12px;
    font-size: 12.5px;
    min-height: 36px;
  }
  #rpg-topbar .f-title {
    font-size: 14px !important;
  }
  /* Главное меню и сюжет: две колонки, но компактнее */
  #rpg-main .rpg-anim[style*="grid-template-columns"] {
    gap: 14px !important;
  }
  #bar {
    width: min(96%, 860px);
    padding: 9px 12px;
  }
}

/* ---------- Телефон: вертикальное положение (portrait ≤760px) ---------- */
@media screen and (max-width: 760px) and (orientation: portrait) {
  #rpg-topbar {
    padding:
      max(6px, env(safe-area-inset-top, 0px))
      10px 6px;
    gap: 6px;
  }

  #rpg-topbar > div:first-child {
    gap: 6px !important;
    width: 100%;
  }

  #rpg-topbar .f-title {
    font-size: 11.5px !important;
    line-height: 1.25;
    letter-spacing: 0.02em;
  }

  #rpg-btn-mainmenu {
    min-height: 36px;
    padding: 6px 10px !important;
    font-size: 12px !important;
  }

  #rpg-chapter-pill {
    font-size: 10px;
    padding: 3px 8px;
  }

  #rpg-currencies {
    width: 100%;
    gap: 5px !important;
    flex-wrap: wrap;
  }

  #rpg-currencies .f-badge {
    font-size: 10px;
    padding: 4px 7px;
  }

  #rpg-nav {
    gap: 5px;
    padding: 6px 8px;
    overflow-x: auto;
    overflow-y: hidden;
    scrollbar-width: none;
    -webkit-overflow-scrolling: touch;
  }

  #rpg-nav::-webkit-scrollbar {
    display: none;
  }

  .rpg-tab {
    flex: 0 0 auto;
    min-height: 38px;
    padding: 7px 11px;
    font-size: 11px;
  }

  #rpg-main {
    padding: 10px 9px max(18px, env(safe-area-inset-bottom, 0px));
  }

  /* Все сетки → одна колонка */
  #rpg-main .rpg-anim[style*="grid-template-columns"] {
    grid-template-columns: minmax(0, 1fr) !important;
    gap: 10px !important;
  }

  #rpg-main .rpg-anim > section,
  #rpg-main .f-glass {
    min-width: 0;
    max-width: 100%;
  }

  #rpg-main .rpg-anim > section {
    padding: 15px !important;
    border-radius: 16px;
  }

  #rpg-main button {
    min-height: 42px;
    max-width: 100%;
    white-space: normal;
    line-height: 1.3;
  }

  /* Панель анимации погони */
  #bar {
    left: max(6px, env(safe-area-inset-left, 0px));
    right: max(6px, env(safe-area-inset-right, 0px));
    bottom: max(6px, env(safe-area-inset-bottom, 0px));
    transform: none;
    width: auto;
    max-width: none;
    gap: 6px;
    padding: 8px;
    border-radius: 16px;
  }

  #bar button {
    min-height: 38px;
    padding: 7px 10px;
    font-size: 12px;
  }

  #bar .sp {
    flex: 1 1 100%;
    min-width: 0;
    gap: 7px;
    font-size: 11px;
  }

  #bar input[type="range"] {
    flex: 1 1 auto;
    min-width: 40px;
    width: auto;
    height: 28px;
  }

  #ds {
    flex: 1 1 auto;
    min-width: 0;
    justify-content: center;
    display: flex;
    gap: 4px;
  }

  #ds .d {
    flex: 1 1 0;
    min-width: 0;
    padding: 7px 5px;
    font-size: 11px;
  }

  #return-to-menu-btn {
    top: max(6px, env(safe-area-inset-top, 0px));
    right: max(6px, env(safe-area-inset-right, 0px));
    min-height: 38px;
    padding: 7px 11px;
    font-size: 12px;
  }

  /* Сюжет: боковая панель глав становится сверху */
  #rpg-main .rpg-anim > aside {
    max-height: 180px !important;
    order: -1;
  }
}

/* ---------- Телефон / небольшой планшет: горизонталь (landscape ≤960px) ---------- */
@media screen and (max-width: 960px) and (orientation: landscape) {
  #rpg-topbar {
    padding:
      max(3px, env(safe-area-inset-top, 0px))
      max(8px, env(safe-area-inset-left, 0px))
      3px
      max(8px, env(safe-area-inset-right, 0px));
    gap: 5px;
  }

  #rpg-topbar > div:first-child {
    gap: 6px !important;
  }

  #rpg-topbar .f-title {
    font-size: 11px !important;
  }

  #rpg-btn-mainmenu {
    min-height: 30px;
    padding: 4px 9px !important;
    font-size: 11px !important;
  }

  #rpg-currencies {
    gap: 4px !important;
  }

  #rpg-currencies .f-badge {
    font-size: 9.5px;
    padding: 3px 6px;
  }

  #rpg-nav {
    gap: 4px;
    padding: 3px 8px;
    overflow-x: auto;
    overflow-y: hidden;
    scrollbar-width: none;
  }

  #rpg-nav::-webkit-scrollbar {
    display: none;
  }

  .rpg-tab {
    min-height: 30px;
    padding: 5px 9px;
    font-size: 10.5px;
  }

  #rpg-main {
    padding: 7px 10px max(8px, env(safe-area-inset-bottom, 0px));
  }

  /* В landscape оставляем 2 колонки, если хватает ширины */
  #rpg-main .rpg-anim[style*="grid-template-columns"] {
    grid-template-columns: minmax(0, 1.2fr) minmax(0, 0.9fr) !important;
    gap: 10px !important;
  }

  #rpg-main .rpg-anim > section {
    min-width: 0;
    padding: 12px !important;
  }

  #bar {
    left: max(6px, env(safe-area-inset-left, 0px));
    right: max(6px, env(safe-area-inset-right, 0px));
    bottom: max(4px, env(safe-area-inset-bottom, 0px));
    transform: none;
    width: auto;
    max-width: none;
    flex-wrap: nowrap;
    gap: 5px;
    padding: 5px 8px;
    border-radius: 13px;
  }

  #bar button {
    min-height: 30px;
    padding: 4px 9px;
    font-size: 11px;
  }

  #bar .sp {
    flex: 1 1 auto;
    min-width: 90px;
    font-size: 10px;
    gap: 5px;
  }

  #bar input[type="range"] {
    width: 70px;
    min-width: 40px;
    height: 22px;
  }

  #ds {
    display: flex;
    gap: 3px;
  }

  #ds .d {
    padding: 4px 7px;
    font-size: 10px;
  }

  #return-to-menu-btn {
    top: max(4px, env(safe-area-inset-top, 0px));
    right: max(6px, env(safe-area-inset-right, 0px));
    min-height: 30px;
    padding: 4px 9px;
    font-size: 11px;
  }
}

/* ---------- Очень низкий экран (альбом + высота ≤430px) ---------- */
@media screen and (orientation: landscape) and (max-height: 430px) {
  #rpg-topbar {
    padding-top: max(2px, env(safe-area-inset-top, 0px));
    padding-bottom: 2px;
  }

  #rpg-nav {
    padding-top: 2px;
    padding-bottom: 2px;
  }

  .rpg-tab {
    min-height: 26px;
    padding: 3px 7px;
    font-size: 10px;
  }

  #rpg-main {
    padding-top: 5px;
  }

  #rpg-modal-card {
    max-height: 90dvh;
    overflow-y: auto;
    padding: 12px !important;
  }

  #bar {
    padding: 4px 7px;
  }
}

/* ---------- Дополнительные улучшения для очень узких экранов (≤380px) ---------- */
@media screen and (max-width: 380px) {
  #rpg-topbar .f-title {
    font-size: 10.5px !important;
  }
  .rpg-tab {
    padding: 6px 8px;
    font-size: 10px;
  }
  #rpg-currencies .f-badge {
    font-size: 9px;
    padding: 3px 5px;
  }
  #rpg-main {
    padding-left: 7px;
    padding-right: 7px;
  }
  .f-btn, .f-btn-gold, .f-btn-crimson {
    padding: 9px 11px;
    font-size: 12.5px;
  }
}

/* ---------- Улучшения боевого интерфейса и карточек на мобильных ---------- */
@media screen and (max-width: 760px) {
  /* Карточки персонажей / навыков / квестов не должны разъезжаться */
  #rpg-main .f-glass {
    border-radius: 14px;
  }
  /* Лог боя и кнопки действий */
  #rpg-main .rpg-scroll {
    max-height: 120px;
  }
}



/* ==========================================================================
   TELEGRAM MINI APP — viewport, safe areas, theme
   ========================================================================== */
:root {
  --tg-bg: var(--tg-theme-bg-color, #071326);
  --tg-text: var(--tg-theme-text-color, #e6f6ff);
  --tg-hint: var(--tg-theme-hint-color, #93c5fd);
  --tg-link: var(--tg-theme-link-color, #38bdf8);
  --tg-btn: var(--tg-theme-button-color, #0284c7);
  --tg-btn-text: var(--tg-theme-button-text-color, #f0f9ff);
  --tg-secondary-bg: var(--tg-theme-secondary-bg-color, #0d2240);
  --tg-header-bg: var(--tg-theme-header-bg-color, #071326);
  --tg-section-bg: var(--tg-theme-section-bg-color, rgba(10,27,54,.76));
  --tg-safe-top: env(safe-area-inset-top, 0px);
  --tg-safe-bottom: env(safe-area-inset-bottom, 0px);
  --tg-safe-left: env(safe-area-inset-left, 0px);
  --tg-safe-right: env(safe-area-inset-right, 0px);
  --tg-content-safe-top: var(--tg-content-safe-area-inset-top, 0px);
  --tg-content-safe-bottom: var(--tg-content-safe-area-inset-bottom, 0px);
}

html, body {
  background: var(--tg-bg) !important;
  color: var(--tg-text);
}

/* Telegram injects CSS variables; use tg-viewport when available */
html.tg-mobile body,
body.tg-viewport {
  height: var(--tg-viewport-stable-height, 100dvh);
  min-height: var(--tg-viewport-stable-height, 100dvh);
}

#rpg-root {
  height: var(--tg-viewport-stable-height, 100dvh) !important;
  max-height: var(--tg-viewport-stable-height, 100dvh);
  background:
    radial-gradient(circle at 18% 12%, rgba(56,189,248,.22), transparent 42%),
    radial-gradient(circle at 82% 18%, rgba(251,191,36,.16), transparent 40%),
    linear-gradient(155deg, #071326 0%, #0d2240 48%, #071122 100%);
}

#c {
  height: var(--tg-viewport-stable-height, 100dvh) !important;
}

/* Top padding for Telegram header / content safe area */
#rpg-topbar {
  padding-top: max(8px, calc(var(--tg-safe-top) + var(--tg-content-safe-top))) !important;
}

#return-to-menu-btn {
  top: max(10px, calc(var(--tg-safe-top) + var(--tg-content-safe-top) + 4px)) !important;
}

#bar {
  bottom: max(10px, calc(var(--tg-safe-bottom) + var(--tg-content-safe-bottom) + 6px)) !important;
}

#rpg-toast-box {
  bottom: max(14px, calc(var(--tg-safe-bottom) + var(--tg-content-safe-bottom) + 8px)) !important;
}

#rpg-main {
  padding-bottom: max(16px, calc(var(--tg-safe-bottom) + var(--tg-content-safe-bottom) + 12px)) !important;
}

/* Slightly denser UI inside Telegram */
body.tg-app #rpg-nav {
  padding-top: 6px;
  padding-bottom: 6px;
}

/* Hide native scroll bounce overscroll glitches */
body.tg-app {
  overscroll-behavior-y: none;
  -webkit-overflow-scrolling: touch;
}

/* MainButton space reservation (Telegram bottom button) */
body.tg-mainbutton-visible #rpg-main {
  padding-bottom: max(72px, calc(var(--tg-safe-bottom) + 64px)) !important;
}
body.tg-mainbutton-visible #bar {
  bottom: max(64px, calc(var(--tg-safe-bottom) + 56px)) !important;
}


</style>
</head>
<body>
<!-- ==========================================================================
     СОХРАНЁННЫЙ CANVAS И ПАНЕЛЬ УПРАВЛЕНИЯ АНИМАЦИИ
     ========================================================================== -->
<canvas id="c"></canvas>
<div id="bar">
  <button id="play">Пауза</button>
  <div class="sp">Ускорение <input id="rng" type="range" min="0" max="25" value="1"><span id="val">1x</span></div>
  <div id="ds"></div>
  <button id="theme">День Фонтейна</button>
</div>
<button id="return-to-menu-btn" type="button" title="Вернуться в главное меню">✦ Главное меню</button>

<!-- ==========================================================================
     КОНТЕЙНЕР RPG-ИГРЫ
     ========================================================================== -->
<div id="rpg-root">
  <header id="rpg-topbar" class="hidden-bar">
    <div style="display:flex;align-items:center;gap:10px;flex-wrap:wrap">
      <button id="rpg-btn-mainmenu" class="f-btn" type="button" style="padding:7px 12px;font-size:12.5px">☰ Меню</button>
      <span class="f-title" style="font-weight:800;font-size:15px;color:#fbbf24">ФОНТЕЙН: ХРОНИКИ КРОВИ И РОСЫ</span>
      <span id="rpg-chapter-pill" class="f-badge" style="color:#7dd3fc">Пролог</span>
    </div>
    <div id="rpg-currencies" style="display:flex;align-items:center;gap:8px;flex-wrap:wrap"></div>
  </header>

  <nav id="rpg-nav" class="hidden-bar" aria-label="Навигация по игре">
    <button class="rpg-tab active" data-tab="story" type="button">📖 Сюжет</button>
    <button class="rpg-tab" data-tab="characters" type="button">⚔️ Персонажи</button>
    <button class="rpg-tab" data-tab="skills" type="button">✨ Способности</button>
    <button class="rpg-tab" data-tab="quests" type="button">📜 Задания</button>
    <button class="rpg-tab" data-tab="map" type="button">🗺️ Карта</button>
    <button class="rpg-tab" data-tab="inventory" type="button">🎒 Инвентарь</button>
    <button class="rpg-tab" data-tab="shop" type="button">💎 Магазин</button>
    <button class="rpg-tab" data-tab="relationships" type="button">💞 Отношения</button>
    <button class="rpg-tab" data-tab="achievements" type="button">🏆 Достижения</button>
    <button class="rpg-tab" data-tab="save" type="button">💾 Сохранение</button>
  </nav>

  <main id="rpg-main"></main>
</div>

<div id="rpg-toast-box" aria-live="polite"></div>

<div id="rpg-modal-backdrop" role="dialog" aria-modal="true">
  <div id="rpg-modal-card" class="f-glass f-gold-border rpg-anim" style="max-width:440px;width:100%;padding:22px">
    <h3 id="rpg-modal-title" class="f-title" style="margin:0 0 10px;font-size:18px;color:#fbbf24">Подтверждение</h3>
    <p id="rpg-modal-text" style="margin:0 0 18px;line-height:1.55;color:#e0f2fe;font-size:14px"></p>
    <div style="display:flex;justify-content:flex-end;gap:10px;flex-wrap:wrap">
      <button id="rpg-modal-cancel" class="f-btn" type="button">Отмена</button>
      <button id="rpg-modal-confirm" class="f-btn-crimson" type="button">Подтвердить</button>
    </div>
  </div>
</div>

<!-- ==========================================================================
     ЧАСТЬ 3: ОРИГИНАЛЬНЫЙ СКРИПТ АНИМАЦИИ ПОГОНИ (БЕЗ ИЗМЕНЕНИЯ МЕХАНИКИ)
     ========================================================================== -->
<script>
(()=>{
const cv=document.getElementById('c');let ctx=cv.getContext('2d');const MAIN=ctx;
const VW=1600,VH=900;let dpr=1,sc=1,ox=0,oy=0;
let PT=false,SKY0=0,GK=1,HS=1;
function rs(){dpr=Math.min(devicePixelRatio||1,2);const w=innerWidth,h=innerHeight;cv.width=w*dpr;cv.height=h*dpr;PT=h>w*1.05;
  if(PT){sc=w/900;ox=-350*sc;oy=h*.58-722*sc;SKY0=-900;GK=.5;HS=1.8}
  else{sc=Math.max(w/VW,h/VH);ox=(w-VW*sc)/2;oy=(h-VH*sc)/2;SKY0=0;GK=1;HS=1}}
addEventListener('resize',rs);rs();
const cl=(v,a,b)=>Math.max(a,Math.min(b,v)),lp=(a,b,t)=>a+(b-a)*t;
function mix(a,b,t){const x=parseInt(a.slice(1),16),y=parseInt(b.slice(1),16);const f=s=>Math.round(lp((x>>s)&255,(y>>s)&255,t));return`rgb(${f(16)},${f(8)},${f(0)})`}
class Sp{constructor(k=120,d=11){this.v=0;this.w=0;this.k=k;this.d=d}s(t,dt){this.w+=((t-this.v)*this.k-this.w*this.d)*dt;this.v+=this.w*dt;return this.v}}
const sp={ft:new Sp(110,10),fh:new Sp(160,13),fa:new Sp(190,10),fc:new Sp(130,12),ap:new Sp(100,9),ac:new Sp(125,12)};

/* ---------- состояние ---------- */
let play=true,sunset=false,sb=0,last=null,T=0,cat=0,idx=1,speed=1,base=4,dist=4,aP=.2,fP=1.6,aStep=-1,fStep=-1;
const SPD=[.5,1,2,3,4,5,10,15,20,25,30,35,40,45,50,55,60,65,70,75,80,85,90,95,99,100];
const scr={c:0,m:0,h:0,p:0};
const parts=[];
function spawn(o){if(parts.length<80)parts.push(Object.assign({l:0,r:Math.random()*6},o))}

/* ---------- палитра ---------- */
const COL={sT:['#4a90e8','#2a1b54'],sM:['#8fd3fb','#c24e63'],sL:['#e6f6ff','#fdba74'],sun:['#fffbe6','#ff8e53'],mt:['#8fb4dc','#5c4473'],st:['#e3ecf6','#a07a8c'],sh:['#a3b8d0','#694e66'],h1:['#62bf8f','#3b4e63'],h2:['#3f9d72','#293a4a'],g1:['#2a7350','#1c3633'],g2:['#44ab70','#2f574a'],r1:['#f4ebd8','#c99679'],r2:['#dfd1b8','#a67258'],rl:['#b8a586','#7a4e3b'],au:['#eab308','#f59e0b']};
function pal(){const o={};for(const k in COL)o[k]=mix(COL[k][0],COL[k][1],sb);return o}

/* ---------- фон ---------- */
function bg(p){
  let g=ctx.createLinearGradient(0,SKY0,0,680);g.addColorStop(0,p.sT);g.addColorStop(.55,p.sM);g.addColorStop(1,p.sL);
  ctx.fillStyle=g;ctx.fillRect(0,SKY0,VW,VH-SKY0);
  const sx=1240,sy=lp(175,290,sb);
  g=ctx.createRadialGradient(sx,sy,10,sx,sy,330);g.addColorStop(0,p.sun);g.addColorStop(1,'rgba(255,255,255,0)');
  ctx.fillStyle=g;ctx.beginPath();ctx.arc(sx,sy,330,0,7);ctx.fill();
  ctx.fillStyle=p.sun;ctx.beginPath();ctx.arc(sx,sy,56,0,7);ctx.fill();
  // облака
  ctx.fillStyle=sb>.5?'rgba(255,224,200,.75)':'rgba(255,255,255,.85)';
  [[180,135,1],[640,95,1.3],[1030,210,.85],[1460,125,1.1]].forEach(c=>{
    const x=((c[0]-scr.c)%1960+1960)%1960-180;ctx.save();ctx.translate(x,c[1]);ctx.scale(c[2],c[2]);
    ctx.beginPath();ctx.moveTo(-70,22);ctx.bezierCurveTo(-70,-5,-35,-8,-22,4);ctx.bezierCurveTo(-12,-26,34,-26,44,2);ctx.bezierCurveTo(68,-4,92,8,86,22);ctx.fill();ctx.restore()});
  // горы + акведук
  for(let r=0;r<2;r++){ctx.save();ctx.translate(-(scr.m%1600)+r*1600,0);
    ctx.fillStyle=p.mt;ctx.beginPath();ctx.moveTo(0,560);ctx.lineTo(0,420);ctx.quadraticCurveTo(180,280,380,405);ctx.quadraticCurveTo(610,245,860,395);ctx.quadraticCurveTo(1120,265,1360,385);ctx.quadraticCurveTo(1490,330,1600,420);ctx.lineTo(1600,560);ctx.fill();
    ctx.fillStyle=p.st;ctx.fillRect(240,365,540,22);
    for(let i=0;i<=6;i++){ctx.fillRect(240+i*90-9,385,18,165)}
    ctx.fillStyle=p.sh;for(let i=0;i<6;i++){ctx.beginPath();ctx.arc(285+i*90,440,32,Math.PI,0);ctx.lineTo(317+i*90,550);ctx.lineTo(253+i*90,550);ctx.fill()}
    ctx.fillStyle='rgba(200,235,255,.8)';ctx.fillRect(776,357,18,200);
    ctx.fillStyle=p.st;ctx.fillRect(1110,375,120,175);ctx.beginPath();ctx.arc(1170,375,44,Math.PI,0);ctx.fill();
    ctx.fillStyle=p.au;ctx.fillRect(1168,300,4,34);
    ctx.restore()}
  // холмы
  for(let r=0;r<2;r++){ctx.save();ctx.translate(-(scr.h%1600)+r*1600,0);
    ctx.fillStyle=p.h1;ctx.beginPath();ctx.moveTo(0,620);ctx.lineTo(0,495);ctx.quadraticCurveTo(260,415,540,500);ctx.quadraticCurveTo(840,405,1140,495);ctx.quadraticCurveTo(1390,425,1600,495);ctx.lineTo(1600,620);ctx.fill();
    ctx.fillStyle=p.h2;ctx.beginPath();ctx.moveTo(0,640);ctx.lineTo(0,535);ctx.quadraticCurveTo(340,465,680,545);ctx.quadraticCurveTo(1020,475,1360,545);ctx.quadraticCurveTo(1490,515,1600,535);ctx.lineTo(1600,640);ctx.fill();
    [[120,125],[520,118],[965,130],[1445,120]].forEach(t=>{ctx.fillStyle=p.g1;ctx.beginPath();ctx.moveTo(t[0],548-t[1]);ctx.quadraticCurveTo(t[0]-24,548-t[1]*.4,t[0]-16,540);ctx.lineTo(t[0]+16,540);ctx.quadraticCurveTo(t[0]+24,548-t[1]*.4,t[0],548-t[1]);ctx.fill()});
    ctx.restore()}
  // изгородь, фонари
  ctx.fillStyle=p.g1;ctx.fillRect(0,588,VW,55);
  for(let r=0;r<2;r++){ctx.save();ctx.translate(-(scr.p%1600)+r*1600,0);
    for(let x=40;x<1600;x+=160){ctx.fillStyle=p.g2;ctx.beginPath();ctx.arc(x,608,34,0,7);ctx.arc(x+45,602,38,0,7);ctx.arc(x+92,610,32,0,7);ctx.fill();ctx.fillStyle='#93c5fd';ctx.beginPath();ctx.arc(x+22,596,4.5,0,7);ctx.arc(x+58,590,5,0,7);ctx.arc(x+74,604,4,0,7);ctx.fill()}
    [280,820,1360].forEach(x=>{ctx.fillStyle='#1e293b';ctx.fillRect(x-3,495,6,145);
      const gl=ctx.createRadialGradient(x,482,2,x,482,36);gl.addColorStop(0,sb>.35?'rgba(253,224,71,.5)':'rgba(147,197,253,.4)');gl.addColorStop(1,'rgba(255,255,255,0)');ctx.fillStyle=gl;ctx.beginPath();ctx.arc(x,482,36,0,7);ctx.fill();
      ctx.fillStyle=sb>.35?'#fef08a':'#e0f2fe';ctx.fillRect(x-10,472,20,22);ctx.fillStyle='#1e293b';ctx.beginPath();ctx.moveTo(x-15,472);ctx.lineTo(x+15,472);ctx.lineTo(x,458);ctx.fill()});
    ctx.restore()}
  // дорога
  ctx.fillStyle=p.r2;ctx.fillRect(0,636,VW,16);ctx.fillStyle=p.au;ctx.fillRect(0,650,VW,4);
  g=ctx.createLinearGradient(0,654,0,786);g.addColorStop(0,p.r1);g.addColorStop(1,p.r2);ctx.fillStyle=g;ctx.fillRect(0,654,VW,132);
  ctx.strokeStyle=p.rl;ctx.lineWidth=2;ctx.globalAlpha=.4;const off=-(scr.p%200);
  for(let x=off;x<VW+200;x+=200){ctx.beginPath();ctx.moveTo(x,654);ctx.lineTo(x-36,786);ctx.stroke();ctx.fillStyle=p.au;ctx.beginPath();ctx.moveTo(x+80,718);ctx.lineTo(x+92,712);ctx.lineTo(x+104,718);ctx.lineTo(x+92,724);ctx.fill()}
  ctx.globalAlpha=1;ctx.fillStyle=p.au;ctx.fillRect(0,784,VW,5);
  g=ctx.createLinearGradient(0,789,0,VH);g.addColorStop(0,p.g2);g.addColorStop(1,p.g1);ctx.fillStyle=g;ctx.fillRect(0,789,VW,VH);
}

/* ---------- рисовальные помощники ---------- */
const OUT='#2a2440';
function cap(x0,y0,x1,y1,w0,w1,fill,st){
  const a=Math.atan2(y1-y0,x1-x0),nx=-Math.sin(a),ny=Math.cos(a);
  ctx.beginPath();ctx.moveTo(x0+nx*w0,y0+ny*w0);ctx.lineTo(x1+nx*w1,y1+ny*w1);
  ctx.arc(x1,y1,w1,a+Math.PI/2,a-Math.PI/2,true);ctx.lineTo(x0-nx*w0,y0-ny*w0);ctx.arc(x0,y0,w0,a-Math.PI/2,a+Math.PI/2,true);ctx.closePath();
  ctx.fillStyle=fill;ctx.fill();{const g=ctx.createLinearGradient(x0-nx*w0,y0-ny*w0,x0+nx*w0,y0+ny*w0);g.addColorStop(0,'rgba(255,255,255,.2)');g.addColorStop(.45,'rgba(255,255,255,0)');g.addColorStop(1,'rgba(30,15,70,.3)');ctx.fillStyle=g;ctx.fill()}ctx.strokeStyle=st||OUT;ctx.lineWidth=1.2;ctx.stroke()}
function limb(x,y,l1,a1,l2,a2,w0,w1,w2,c1,c2){
  const x1=x+Math.sin(a1)*l1,y1=y+Math.cos(a1)*l1,x2=x1+Math.sin(a2)*l2,y2=y1+Math.cos(a2)*l2;
  cap(x,y,x1,y1,w0,w1,c1);cap(x1,y1,x2,y2,w1,w2,c2);return[x1,y1,x2,y2,a2]}
function ell(x,y,rx,ry,rot){ctx.beginPath();ctx.ellipse(x,y,rx,ry,rot||0,0,7)}
function legPose(ph,o,A){const s=Math.sin(ph+o),c=Math.cos(ph+o);const th=s*A;return[th,th-(.15+Math.max(0,c)*1.3)]}
function lin(x0,y0,x1,y1,s){const g=ctx.createLinearGradient(x0,y0,x1,y1);s.forEach((c,i)=>g.addColorStop(i/(s.length-1),c));return g}
function eye(x,y,w,h,c1,c2,pup){
  ctx.save();ctx.translate(x,y);
  ctx.fillStyle='#fff';ell(0,0,w,h);ctx.fill();
  ctx.save();ell(0,0,w,h);ctx.clip();
  ctx.fillStyle=lin(0,-h,0,h,[c1,c2]);ell(w*.12,h*.05,w*.78,h);ctx.fill();
  ctx.strokeStyle='rgba(8,8,20,.75)';ctx.lineWidth=1.3;ctx.stroke();
  ctx.fillStyle='rgba(255,255,255,.38)';ctx.beginPath();ctx.ellipse(w*.12,h*.66,w*.5,h*.26,0,0,7);ctx.fill();
  pup(w,h);
  const g=ctx.createLinearGradient(0,-h,0,h*.1);g.addColorStop(0,'rgba(35,15,35,.6)');g.addColorStop(1,'rgba(35,15,35,0)');ctx.fillStyle=g;ctx.fillRect(-w,-h,w*2,h*1.1);
  ctx.restore();
  ctx.fillStyle='#fff';ell(-w*.28,-h*.4,w*.27,w*.27);ctx.fill();ell(w*.38,h*.48,w*.13,w*.13);ctx.fill();
  ctx.strokeStyle='#14141b';ctx.lineCap='round';ctx.lineWidth=3;
  ctx.beginPath();ctx.moveTo(-w-1.5,h*.25);ctx.quadraticCurveTo(-w*.2,-h*1.55,w+3,-h*.35);ctx.stroke();
  ctx.lineWidth=1.3;ctx.beginPath();ctx.moveTo(w+3,-h*.35);ctx.lineTo(w+6,-h*.6);ctx.stroke();
  ctx.strokeStyle='rgba(60,30,40,.5)';ctx.lineWidth=1;ctx.beginPath();ctx.moveTo(-w*.8,-h*1.15);ctx.quadraticCurveTo(0,-h*1.85,w*.9,-h*1.05);ctx.stroke();
  ctx.strokeStyle='#14141b';ctx.lineWidth=1.2;ctx.beginPath();ctx.moveTo(-w*.6,h*.82);ctx.quadraticCurveTo(0,h*1.12,w*.6,h*.82);ctx.stroke();
  ctx.restore()}
function face(skin,g1){
  const P=()=>{ctx.beginPath();ctx.moveTo(-16,-14);ctx.bezierCurveTo(-18,-31,21,-31,23,-10);ctx.bezierCurveTo(24,3,20,14,12,20);ctx.quadraticCurveTo(4,26,-4,22);ctx.bezierCurveTo(-14,16,-17,4,-16,-14)};
  P();ctx.fillStyle=lin(0,-26,0,24,[skin,g1]);ctx.fill();
  ctx.save();P();ctx.clip();
  ctx.fillStyle=lin(0,-30,0,-4,['rgba(120,60,85,.4)','rgba(120,60,85,0)']);ctx.fillRect(-30,-32,60,30);
  ctx.fillStyle=lin(0,8,0,26,['rgba(120,60,85,0)','rgba(120,60,85,.28)']);ctx.fillRect(-30,8,60,20);
  ctx.fillStyle=lin(-18,0,4,0,['rgba(120,60,95,.3)','rgba(120,60,95,0)']);ctx.fillRect(-30,-32,40,60);
  ctx.restore();
  P();ctx.strokeStyle='rgba(120,70,85,.75)';ctx.lineWidth=1.1;ctx.stroke()}
function strands(a,col){ctx.save();ctx.strokeStyle=col;ctx.lineWidth=1;ctx.lineCap='round';a.forEach(q=>{ctx.beginPath();ctx.moveTo(q[0],q[1]);ctx.quadraticCurveTo(q[2],q[3],q[4],q[5]);ctx.stroke()});ctx.restore()}
/* 3D-подсветка: персонаж рисуется в буфер, на него ложатся тень и контровой свет */
const oc=document.createElement('canvas'),octx=oc.getContext('2d'),rc=document.createElement('canvas'),rctx=rc.getContext('2d');
function lit(x,y,w,h,fn){
  const k=dpr*sc,W=Math.max(1,Math.ceil(w*k)),H=Math.max(1,Math.ceil(h*k));
  if(oc.width!==W||oc.height!==H){oc.width=W;oc.height=H;rc.width=W;rc.height=H}
  ctx=octx;octx.globalCompositeOperation='source-over';octx.globalAlpha=1;octx.setTransform(1,0,0,1,0,0);octx.clearRect(0,0,W,H);
  octx.setTransform(k,0,0,k,-x*k,-y*k);fn();ctx=MAIN;
  octx.setTransform(1,0,0,1,0,0);octx.globalCompositeOperation='source-atop';
  const c=sb>.5?'60,25,85':'30,28,95';
  let g=octx.createLinearGradient(0,0,W,0);g.addColorStop(0,`rgba(${c},.36)`);g.addColorStop(.6,`rgba(${c},0)`);octx.fillStyle=g;octx.fillRect(0,0,W,H);
  g=octx.createLinearGradient(0,H*.5,0,H);g.addColorStop(0,`rgba(${c},0)`);g.addColorStop(1,`rgba(${c},.28)`);octx.fillStyle=g;octx.fillRect(0,0,W,H);
  rctx.globalCompositeOperation='source-over';rctx.setTransform(1,0,0,1,0,0);rctx.clearRect(0,0,W,H);rctx.drawImage(oc,0,0);
  rctx.globalCompositeOperation='source-in';rctx.fillStyle=sb>.5?'#ffc08a':'#ffffff';rctx.fillRect(0,0,W,H);
  rctx.globalCompositeOperation='destination-out';rctx.drawImage(oc,-2.6*k,2.6*k);
  octx.globalAlpha=.9;octx.drawImage(rc,0,0);octx.globalAlpha=1;octx.globalCompositeOperation='source-over';
  ctx.drawImage(oc,x,y,w,h)}

/* ---------- АРЛЕКИНО ---------- */
function boot(x,y,a,col,trim){
  ctx.save();ctx.translate(x,y);ctx.rotate(-a*.45);
  ctx.fillStyle=col;ctx.strokeStyle=OUT;ctx.lineWidth=1.4;
  ctx.beginPath();ctx.moveTo(-7,-5);ctx.lineTo(14,-3);ctx.quadraticCurveTo(25,0,27,7);ctx.lineTo(6,8);ctx.lineTo(5,3);ctx.lineTo(-3,3);ctx.lineTo(-4,14);ctx.lineTo(-8,14);ctx.closePath();ctx.fill();ctx.stroke();
  ctx.strokeStyle=trim;ctx.lineWidth=1.8;ctx.beginPath();ctx.moveTo(-6,-5);ctx.lineTo(7,-4);ctx.stroke();ctx.restore()}

function drawArle(x,ph,urg,cb,dt){
  const S=1.35,bob=-Math.abs(Math.sin(ph))*9;
  ctx.save();ctx.globalAlpha=.3;ctx.fillStyle='#0f172a';ell(x,732,62-Math.abs(bob)*1.2,13);ctx.fill();ctx.restore();
  if(urg>.1){const g=ctx.createRadialGradient(x,540,10,x,540,190);g.addColorStop(0,`rgba(220,38,38,${urg*.45})`);g.addColorStop(1,'rgba(127,29,29,0)');ctx.fillStyle=g;ctx.beginPath();ctx.arc(x,540,190,0,7);ctx.fill()}
  ctx.save();ctx.translate(x,720+bob);ctx.scale(S,S);ctx.translate(0,-110);
  const lean=(10+urg*9+Math.sin(ph*2)*1.5)*Math.PI/180;
  ctx.rotate(lp(lean,.1,cb));
  const sw=Math.sin(ph);
  const arm=(front)=>{
    const o=front?Math.PI:0,s=Math.sin(ph+o);
    const a1=lp(-s*.8-urg*.35,front?1.05:.8,cb),a2=lp(a1+1.05+urg*.3,front?1.6:1.5,cb);
    limb(front?-1:3,-64,30,a1,29,a2,6.6,5.4,4.4,'#f1f5f9','#16161b');
    const hx=(front?-1:3)+Math.sin(a1)*30+Math.sin(a2)*29,hy=-64+Math.cos(a1)*30+Math.cos(a2)*29;
    ctx.fillStyle='#16161b';ell(hx,hy,5.4,5.4);ctx.fill();
    ctx.strokeStyle='#ef4444';ctx.lineWidth=2;ctx.lineCap='round';
    for(let i=-1;i<=1;i++){ctx.beginPath();ctx.moveTo(hx+Math.sin(a2)*3+i*2.2,hy+Math.cos(a2)*3);ctx.lineTo(hx+Math.sin(a2+i*.18)*13,hy+Math.cos(a2+i*.18)*13);ctx.stroke()}};
  const leg=(o,front)=>{const[a1,a2]=legPose(ph,o,.78);
    const r=limb(front?5:-3,0,54,a1,54,a2,9.5,7.6,5.6,front?'#2b2d38':'#1b1c24',front?'#17181e':'#0e0e12');
    boot(r[2],r[3],r[4],front?'#0c0c10':'#08080b','#dc2626')};
  const pt=sp.ap.v;
  ctx.save();ctx.translate(-14,-108);ctx.rotate(pt*Math.PI/180);
  ctx.fillStyle=lin(0,0,-100,70,['#ffffff','#dde3ea','#8f99a8']);ctx.strokeStyle='#3b4455';ctx.lineWidth=1.4;
  ctx.beginPath();ctx.moveTo(2,-2);ctx.bezierCurveTo(-36,-18,-80,6,-104,50);ctx.bezierCurveTo(-78,48,-48,28,-12,22);ctx.bezierCurveTo(-40,46,-60,70,-76,94);ctx.bezierCurveTo(-44,84,-14,52,4,18);ctx.closePath();ctx.fill();ctx.stroke();
  ctx.fillStyle='#17171c';ctx.beginPath();ctx.moveTo(-34,6);ctx.bezierCurveTo(-62,14,-86,32,-104,50);ctx.bezierCurveTo(-80,44,-56,26,-34,6);ctx.fill();
  ctx.beginPath();ctx.moveTo(-26,34);ctx.bezierCurveTo(-46,54,-62,72,-76,94);ctx.bezierCurveTo(-52,80,-34,58,-26,34);ctx.fill();
  ctx.restore();
  arm(false);leg(Math.PI,false);
  ctx.save();ctx.translate(-8,-4);ctx.rotate(sp.ac.v*Math.PI/180);
  ctx.fillStyle=lin(0,0,-50,60,['#ffffff','#cdd5df']);ctx.strokeStyle=OUT;ctx.lineWidth=1.5;
  ctx.beginPath();ctx.moveTo(4,0);ctx.lineTo(-16,2);ctx.quadraticCurveTo(-46,28,-62,66);ctx.lineTo(-34,70);ctx.quadraticCurveTo(-18,40,10,16);ctx.closePath();ctx.fill();ctx.stroke();
  ctx.fillStyle='#b91c1c';ctx.beginPath();ctx.moveTo(-32,32);ctx.quadraticCurveTo(-48,46,-62,66);ctx.lineTo(-46,69);ctx.quadraticCurveTo(-36,52,-22,40);ctx.closePath();ctx.fill();
  ctx.fillStyle='#17171c';ctx.beginPath();ctx.moveTo(-46,69);ctx.lineTo(-34,70);ctx.lineTo(-27,52);ctx.lineTo(-38,58);ctx.closePath();ctx.fill();
  ctx.restore();
  leg(0,true);
  ctx.fillStyle='#1d1e27';ctx.strokeStyle=OUT;ctx.lineWidth=1.4;ctx.beginPath();ctx.roundRect(-13,-10,28,24,9);ctx.fill();ctx.stroke();
  ctx.fillStyle=lin(-16,-70,18,4,['#ffffff','#d5dce6']);ctx.beginPath();ctx.moveTo(-17,-70);ctx.lineTo(18,-70);ctx.quadraticCurveTo(14,-32,15,-4);ctx.lineTo(-15,-4);ctx.quadraticCurveTo(-12,-34,-17,-70);ctx.closePath();ctx.fill();ctx.stroke();
  ctx.fillStyle='#17171c';ctx.beginPath();ctx.moveTo(-6,-68);ctx.lineTo(10,-68);ctx.lineTo(11,-4);ctx.lineTo(-7,-4);ctx.closePath();ctx.fill();
  ctx.strokeStyle='#d97706';ctx.lineWidth=1.2;ctx.beginPath();ctx.moveTo(-6,-68);ctx.lineTo(-7,-4);ctx.moveTo(10,-68);ctx.lineTo(11,-4);ctx.stroke();
  ctx.fillStyle='#dc2626';ctx.beginPath();ctx.moveTo(2,-62);ctx.lineTo(8,-54);ctx.lineTo(3,-22);ctx.lineTo(-3,-54);ctx.closePath();ctx.fill();
  ctx.fillStyle='#fbbf24';ell(2,-58,4,4);ctx.fill();ctx.fillStyle='#ef4444';ell(2,-58,2,2);ctx.fill();
  ctx.fillStyle='#17171c';ctx.fillRect(-16,-8,32,5);ctx.fillStyle='#fbbf24';ctx.fillRect(-2,-9,5,7);
  cap(1,-72,4,-90,5,4.6,'#fde7d8');
  ctx.fillStyle='#17171c';ctx.strokeStyle='#ef4444';ctx.lineWidth=1.4;ctx.beginPath();ctx.moveTo(-14,-68);ctx.lineTo(-10,-80);ctx.lineTo(12,-80);ctx.lineTo(16,-68);ctx.closePath();ctx.fill();ctx.stroke();
  ctx.save();ctx.translate(5,-108);ctx.scale(1.03,1.03);ctx.rotate(Math.sin(ph*2)*.03+.04);
  ctx.fillStyle=lin(-30,-30,10,24,['#ffffff','#c5ccd8']);ctx.strokeStyle='#3b4455';ctx.lineWidth=1.4;
  ctx.beginPath();ctx.moveTo(-4,-35);ctx.bezierCurveTo(-44,-34,-50,10,-38,48);ctx.lineTo(-22,40);ctx.lineTo(-10,24);ctx.lineTo(10,-8);ctx.closePath();ctx.fill();ctx.stroke();
  strands([[-34,-22,-44,10,-36,40],[-26,-30,-38,0,-28,32],[-16,-33,-24,0,-18,20]],'rgba(90,100,130,.5)');face('#fff4ec','#f2cfbd');
  const X=(w,h)=>{ctx.strokeStyle='#ef2b2b';ctx.lineWidth=1.9;ctx.lineCap='round';ctx.beginPath();ctx.moveTo(-w*.45,-h*.45);ctx.lineTo(w*.55,h*.5);ctx.moveTo(w*.55,-h*.45);ctx.lineTo(-w*.45,h*.5);ctx.stroke()};
  eye(-2,-4,5.4,7.8,'#1a0508','#8a1c1c',X);
  eye(12.5,-4,6.8,9.2,'#1a0508','#a32020',X);
  ctx.strokeStyle='#16161b';ctx.lineWidth=2.6;ctx.lineCap='round';
  ctx.beginPath();ctx.moveTo(-8,-13);ctx.lineTo(3,-11);ctx.moveTo(6,-14);ctx.lineTo(19,-9);ctx.stroke();
  ctx.fillStyle='rgba(239,68,68,.2)';ell(17,6,4,2.4);ctx.fill();
  ctx.strokeStyle='#9b1c1c';ctx.lineWidth=1.8;ctx.beginPath();ctx.moveTo(10,13);ctx.quadraticCurveTo(15,15.5,19,11);ctx.stroke();
  ctx.fillStyle=lin(0,-40,0,0,['#ffffff','#e5e9f0']);ctx.strokeStyle='#3b4455';ctx.lineWidth=1.4;
  ctx.beginPath();ctx.moveTo(-24,-10);ctx.bezierCurveTo(-30,-42,18,-44,27,-12);ctx.lineTo(19,-19);ctx.lineTo(15,-6);ctx.lineTo(8,-21);ctx.lineTo(1,-3);ctx.lineTo(-5,-22);ctx.lineTo(-13,-2);ctx.lineTo(-19,-14);ctx.closePath();ctx.fill();ctx.stroke();
  ctx.fillStyle='#17171c';ctx.beginPath();ctx.moveTo(-8,-35);ctx.bezierCurveTo(2,-30,10,-20,13,-9);ctx.bezierCurveTo(4,-17,-4,-24,-12,-27);ctx.fill();
  ctx.beginPath();ctx.moveTo(-18,-12);ctx.quadraticCurveTo(-24,10,-14,28);ctx.quadraticCurveTo(-14,10,-10,-6);ctx.fill();
  ctx.strokeStyle='#fff';ctx.lineWidth=2;ctx.beginPath();ctx.moveTo(-16,-28);ctx.quadraticCurveTo(-4,-35,8,-32);ctx.stroke();
  ctx.fillStyle='#17171c';ctx.strokeStyle='#ef4444';ctx.lineWidth=1.6;ctx.beginPath();ctx.moveTo(-22,-24);ctx.lineTo(-15,-19);ctx.lineTo(-22,-14);ctx.lineTo(-28,-19);ctx.closePath();ctx.fill();ctx.stroke();
  ctx.restore();
  arm(true);
  ctx.restore();
}

/* ---------- ФУРИНА ---------- */
function drawFurina(x,hipY,ph,cb,urg){
  const S=1.35;
  ctx.save();ctx.translate(x,hipY);ctx.scale(S,S);
  ctx.rotate(lp((9+Math.sin(ph*2)*2)*Math.PI/180,-1.35,cb));
  const skin='#ffe6d8',OL='#1d2a52';
  const arm=(front)=>{
    const o=front?Math.PI:0,s=Math.sin(ph+o);
    const a1=lp(-s*.9-urg*.3,front?2.3:2.0,cb),a2=lp(a1+1.0,front?2.7:2.4,cb);
    const sx=front?-2:4;
    limb(sx,-44,23,a1,21,a2,6.2,4.8,4,'#ffffff','#1e40af');
    const hx=sx+Math.sin(a1)*23+Math.sin(a2)*21,hy=-44+Math.cos(a1)*23+Math.cos(a2)*21;
    ctx.fillStyle='#fff';ctx.strokeStyle=OUT;ctx.lineWidth=1.3;ell(hx,hy,4.6,4.6);ctx.fill();ctx.stroke()};
  const leg=(o,front)=>{
    let a1,a2;const p=legPose(ph,o,.78);
    a1=lp(p[0],front?-.35:-.55,cb);a2=lp(p[1],front?-1.0:-1.3,cb);
    const r=limb(front?4:-3,10,36,a1,35,a2,7.4,6,4.6,skin,front?'#1e3a8a':'#f1f5f9');
    ctx.save();ctx.translate(r[0],r[1]);ctx.rotate(-a2);ctx.fillStyle='#fbbf24';ctx.fillRect(-6,2,12,2);ctx.restore();
    boot2(r[2],r[3],r[4],front?'#1d4ed8':'#3b82f6')};
  function boot2(x,y,a,c){ctx.save();ctx.translate(x,y);ctx.rotate(-a*.45);ctx.fillStyle=c;ctx.strokeStyle=OL;ctx.lineWidth=1.3;
    ctx.beginPath();ctx.moveTo(-6,-4);ctx.lineTo(13,-3);ctx.quadraticCurveTo(22,0,23,7);ctx.lineTo(-7,8);ctx.closePath();ctx.fill();ctx.stroke();
    ctx.fillStyle='#fff';ctx.fillRect(-7,5,30,3);ctx.fillStyle='#fbbf24';ell(4,-1,2.4,2.4);ctx.fill();ctx.restore()}
  ctx.save();ctx.translate(-12,-82);
  [[sp.ft.v,1],[sp.ft.v*.7-6,.8]].forEach((q,i)=>{ctx.save();ctx.rotate(q[0]*Math.PI/180);
    ctx.fillStyle=lin(0,0,-100,60,['#ffffff','#bae6fd','#2563eb']);ctx.strokeStyle='#1d4ed8';ctx.lineWidth=1.4;
    ctx.beginPath();ctx.moveTo(0,i*8);ctx.bezierCurveTo(-40,6+i*14,-80,26+i*20,-112*q[1],58+i*30);ctx.bezierCurveTo(-90,70+i*24,-50,50+i*20,-12,20+i*8);ctx.closePath();ctx.fill();ctx.stroke();ctx.restore()});
  ctx.restore();
  arm(false);leg(Math.PI,false);
  ctx.save();ctx.translate(-8,2);ctx.rotate(sp.fc.v*Math.PI/180);
  ctx.fillStyle=lin(0,0,-40,50,['#1e3a8a','#172554']);ctx.strokeStyle=OUT;ctx.lineWidth=1.4;
  ctx.beginPath();ctx.moveTo(2,0);ctx.lineTo(-12,2);ctx.quadraticCurveTo(-34,22,-46,50);ctx.lineTo(-22,52);ctx.quadraticCurveTo(-12,30,8,12);ctx.closePath();ctx.fill();ctx.stroke();
  ctx.fillStyle='#fbbf24';ctx.beginPath();ctx.moveTo(-24,26);ctx.lineTo(-34,38);ctx.lineTo(-28,44);ctx.lineTo(-18,32);ctx.closePath();ctx.fill();
  ctx.restore();
  leg(0,true);
  ctx.fillStyle='#1e3a8a';ctx.strokeStyle=OL;ctx.lineWidth=1.3;
  ctx.beginPath();ctx.moveTo(-14,6);ctx.lineTo(14,6);ctx.lineTo(20,24);ctx.lineTo(-20,24);ctx.closePath();ctx.fill();ctx.stroke();
  ctx.fillStyle='#fff';ctx.beginPath();ctx.moveTo(-16,14);ctx.lineTo(16,14);ctx.lineTo(18,18);ctx.lineTo(-18,18);ctx.closePath();ctx.fill();
  ctx.fillStyle=lin(-12,-48,12,8,['#ffffff','#dbeafe']);ctx.strokeStyle=OL;ctx.lineWidth=1.3;
  ctx.beginPath();ctx.moveTo(-12,-48);ctx.lineTo(12,-48);ctx.lineTo(14,8);ctx.lineTo(-14,8);ctx.closePath();ctx.fill();ctx.stroke();
  ctx.fillStyle='#1d4ed8';ctx.beginPath();ctx.moveTo(0,-42);ctx.lineTo(7,-24);ctx.lineTo(0,-4);ctx.lineTo(-7,-24);ctx.closePath();ctx.fill();
  ctx.fillStyle='#38bdf8';ell(0,-24,3.5,5);ctx.fill();
  cap(0,-50,2,-66,4.2,3.8,skin);
  ctx.save();ctx.translate(4,-82);ctx.rotate(Math.sin(ph*2)*.03+.03);
  ctx.fillStyle=lin(-24,-26,12,22,['#e0f2fe','#38bdf8','#1d4ed8']);ctx.strokeStyle=OL;ctx.lineWidth=1.3;
  ctx.beginPath();ctx.moveTo(-4,-28);ctx.bezierCurveTo(-34,-26,-38,8,-28,36);ctx.lineTo(-14,28);ctx.lineTo(8,-6);ctx.closePath();ctx.fill();ctx.stroke();
  face(skin,'#fbcfe8');
  const F=(w,h)=>{ctx.fillStyle='#1e3a8a';ell(w*.12,h*.05,w*.45,h*.65);ctx.fillStyle='#7dd3fc';ell(w*.18,-h*.15,w*.2,h*.22)};
  eye(-2,-3,4.8,6.8,'#38bdf8','#1d4ed8',F);
  eye(11.5,-3,5.8,7.8,'#7dd3fc','#1e40af',F);
  ctx.strokeStyle='#1e293b';ctx.lineWidth=2.2;ctx.lineCap='round';
  ctx.beginPath();ctx.moveTo(-7,-11);ctx.lineTo(3,-10);ctx.moveTo(6,-12);ctx.lineTo(17,-9);ctx.stroke();
  ctx.fillStyle='rgba(244,114,182,.25)';ell(15,5,3.5,2);ctx.fill();
  ctx.strokeStyle='#be185d';ctx.lineWidth=1.5;ctx.beginPath();ctx.moveTo(9,11);ctx.quadraticCurveTo(13,13,16,10);ctx.stroke();
  ctx.fillStyle=lin(0,-32,0,4,['#f0f9ff','#bae6fd','#38bdf8']);ctx.strokeStyle=OL;ctx.lineWidth=1.3;
  ctx.beginPath();ctx.moveTo(-20,-8);ctx.bezierCurveTo(-24,-34,16,-36,22,-10);ctx.lineTo(15,-15);ctx.lineTo(11,-4);ctx.lineTo(5,-16);ctx.lineTo(0,-2);ctx.lineTo(-6,-16);ctx.lineTo(-12,-2);ctx.lineTo(-17,-11);ctx.closePath();ctx.fill();ctx.stroke();
  ctx.fillStyle='#1e3a8a';ctx.beginPath();ctx.moveTo(-14,-10);ctx.quadraticCurveTo(-18,8,-11,22);ctx.quadraticCurveTo(-11,8,-8,-5);ctx.fill();
  ctx.save();ctx.translate(2,-32);ctx.rotate(-.12);
  ctx.fillStyle='#1e3a8a';ctx.strokeStyle='#fbbf24';ctx.lineWidth=1.4;
  ctx.beginPath();ctx.ellipse(0,0,18,7,0,0,7);ctx.fill();ctx.stroke();
  ctx.fillStyle='#38bdf8';ell(0,-1,6,4);ctx.fill();
  ctx.restore();
  ctx.restore();
  arm(true);
  ctx.restore();
}

function drawScene(xA,xF,phA,phF,urg,cb,dt){
  const p=pal();
  bg(p);
  for(let i=parts.length-1;i>=0;i--){
    const pt=parts[i];pt.l+=dt;
    if(pt.l>pt.max){parts.splice(i,1);continue}
    const al=1-pt.l/pt.max;
    ctx.save();ctx.globalAlpha=al*(pt.a||.75);
    ctx.fillStyle=pt.c||'#fff';
    ctx.beginPath();ctx.arc(pt.x+pt.vx*pt.l,pt.y+pt.vy*pt.l,pt.s*(1-pt.l/pt.max*.4),0,7);ctx.fill();
    ctx.restore();
  }
  const fHipY=lp(640,562,cb)-Math.abs(Math.sin(phF))*(1-cb)*8;
  ctx.save();ctx.globalAlpha=.28*(1-cb*.5);ctx.fillStyle='#0f172a';ell(xF,730,52,11);ctx.fill();ctx.restore();
  lit(xF-120,380,240,360,()=>drawFurina(xF,fHipY,phF,cb,urg));
  lit(xA-135,340,270,410,()=>drawArle(xA,phA,urg,cb,dt));
}

/* ---------- UI и цикл анимации ---------- */
const playBtn=document.getElementById('play'),rng=document.getElementById('rng'),val=document.getElementById('val'),ds=document.getElementById('ds'),thm=document.getElementById('theme'),bar=document.getElementById('bar');
const DIST=[{l:'Близко',d:2.2},{l:'Средне',d:4},{l:'Далеко',d:6.2}];
DIST.forEach((o,i)=>{const b=document.createElement('button');b.className='d'+(i===1?' on':'');b.textContent=o.l;b.onclick=()=>{idx=i;dist=o.d;[...ds.children].forEach((k,j)=>k.classList.toggle('on',j===i))};ds.appendChild(b)});
playBtn.onclick=()=>{play=!play;playBtn.textContent=play?'Пауза':'Старт'};
rng.oninput=()=>{speed=SPD[+rng.value];val.textContent=speed+'x'};
thm.onclick=()=>{sunset=!sunset;thm.textContent=sunset?'Закат':'День Фонтейна';bar.classList.toggle('dk',sunset)};

let animRunning=false;
function loop(now){
  if(!animRunning)return;
  if(last===null)last=now;
  const rawDt=Math.min((now-last)/1000,.05);last=now;
  const dt=play?rawDt:0;
  T+=dt;
  sb=lp(sb,sunset?1:0,Math.min(1,rawDt*3));
  const eff=speed*dt;
  const urg=cl((speed-5)/60,0,1);
  if(play&&speed>=1){
    const targetGap=cl(dist*(1-urg*.65),.45,8);
    const curGap=fP-aP;
    if(curGap>targetGap+.05||speed>=99){
      const catchRate=(speed>=99?4.5:1.1+urg*2.2)*dt;
      fP=Math.max(aP+.25,fP-catchRate);
    }else if(curGap<targetGap-.05){
      fP=Math.min(8.5,fP+.8*dt);
    }
  }
  const caught=(fP-aP)<=.42||(speed>=99&&fP-aP<=.65);
  cat=lp(cat,caught?1:0,Math.min(1,rawDt*7));
  const stepRate=base*cl(speed,.4,18)*GK;
  aP+=stepRate*dt*.22;
  fP+=(stepRate*(caught?0:1.02))*dt*.22;
  const aSt=Math.floor(aP/Math.PI),fSt=Math.floor(fP/Math.PI);
  if(aSt!==aStep&&dt>0){aStep=aSt;spawn({x:520,y:726,vx:-40,vy:-15,s:4,max:.45,c:'#e2e8f0',a:.4})}
  if(fSt!==fStep&&dt>0&&!caught){fStep=fSt;spawn({x:780,y:726,vx:-50,vy:-12,s:3.5,max:.4,c:'#bae6fd',a:.35})}
  const scrollSpd=base*cl(speed,.5,24)*95*dt;
  scr.c+=scrollSpd*.12;scr.m+=scrollSpd*.28;scr.h+=scrollSpd*.55;scr.p+=scrollSpd*1.15;
  sp.ap.s(cl(-Math.sin(aP)*24-urg*16,-48,18),rawDt);
  sp.ac.s(cl(-Math.cos(aP)*18-urg*14,-42,14),rawDt);
  sp.ft.s(cl(-Math.sin(fP)*26-urg*12,-46,20),rawDt);
  sp.fh.s(cl(Math.cos(fP)*10,-18,18),rawDt);
  sp.fa.s(cl(Math.sin(fP)*15,-22,22),rawDt);
  sp.fc.s(cl(-Math.cos(fP)*16,-32,12),rawDt);

  ctx=MAIN;
  ctx.setTransform(1,0,0,1,0,0);
  ctx.clearRect(0,0,cv.width,cv.height);
  ctx.setTransform(dpr*sc,0,0,dpr*sc,ox,oy);

  const gapPx=cl((fP-aP)*155*HS,55,780);
  const xA=520;
  const xF=lp(xA+gapPx,xA+22,cat);
  drawScene(xA,xF,aP,fP,urg,cat,rawDt);

  if(cat>.65){
    ctx.save();ctx.globalAlpha=(cat-.65)/.35;
    ctx.fillStyle='rgba(15,23,42,.72)';ctx.beginPath();ctx.roundRect(VW/2-230,52,460,44,14);ctx.fill();
    ctx.strokeStyle='rgba(251,113,133,.7)';ctx.lineWidth=1.5;ctx.stroke();
    ctx.fillStyle='#ffe4e6';ctx.font='800 18px system-ui,sans-serif';ctx.textAlign='center';ctx.textBaseline='middle';
    ctx.fillText('Арлекино догнала и подхватила Фурину!',VW/2,74);
    ctx.restore();
  }
  requestAnimationFrame(loop);
}

window.__CHASE_BRIDGE__={
  start:function(){
    if(animRunning)return;
    animRunning=true;last=null;
    requestAnimationFrame(loop);
  },
  stop:function(){
    animRunning=false;
  }
};
})();
</script>

<!-- ==========================================================================
     ЧАСТЬ 4: МОДУЛЬНАЯ RPG-СИСТЕМА (КЛАССЫ И УПРАВЛЕНИЕ СОСТОЯНИЕМ)
     ========================================================================== -->
<script>
(function(){
'use strict';

/* --------------------------------------------------------------------------
   1. СПРАВОЧНИКИ ДАННЫХ: ПЕРСОНАЖИ, СПОСОБНОСТИ, ПРЕДМЕТЫ, ЛОКАЦИИ, КВЕСТЫ
   -------------------------------------------------------------------------- */
const RPG_DATA = {
  characters: {
    arlecchino: {
      id: 'arlecchino',
      name: 'Арлекино',
      title: 'Слуга · Предвестница Фатуи',
      element: 'Пиро (Кровавый долг)',
      accent: '#f43f5e',
      accentSoft: 'rgba(244,63,94,.18)',
      avatarEmoji: '🕷️',
      bio: 'Четвёртая из Предвестников Фатуи и глава Дома очага. Холодна и расчётлива, но под маской безжалостности скрывает сложные мотивы и неожиданную преданность тем, кого признаёт равными.',
      baseStats: {
        hp: 1420,
        atk: 148,
        def: 86,
        spd: 118,
        critRate: 18,
        critDmg: 75,
        maxEnergy: 100
      },
      growthPerLevel: {
        hp: 68,
        atk: 9.2,
        def: 4.5,
        spd: 1.15,
        critRate: 0.25,
        critDmg: 0.9
      },
      ascensionBonus: {
        hp: 260,
        atk: 34,
        def: 18,
        critRate: 4,
        critDmg: 14
      },
      skills: [
        {
          id: 'arle_basic',
          slot: 'basic',
          name: 'Обычная атака: Острая жатва',
          icon: '🗡️',
          type: 'Физический / Пиро урон',
          energyCost: 0,
          energyGain: 18,
          cooldown: 0,
          unlockLevel: 1,
          desc: 'Серия стремительных выпадов. Наносит 115% силы атаки одной цели и накладывает 1 стак «Алого отблеска» (+8% к следующему удару по цели).'
        },
        {
          id: 'arle_skill',
          slot: 'skill',
          name: 'Элементальный навык: Приговор пепла',
          icon: '🔥',
          type: 'Пиро-урон · Дебафф',
          energyCost: 20,
          energyGain: 28,
          cooldown: 2,
          unlockLevel: 1,
          desc: 'Рассекает пространство багровым пламенем, нанося 165% силы атаки и накладывая «Метку расплаты» (цель получает +15% урона 2 хода).'
        },
        {
          id: 'arle_burst',
          slot: 'burst',
          name: 'Взрыв стихии: Восход багряной луны',
          icon: '🌙',
          type: 'Массовый Пиро-урон · Самолечение',
          energyCost: 55,
          energyGain: 0,
          cooldown: 3,
          unlockLevel: 1,
          desc: 'Обрушивает затмение на всех врагов (195% силы атаки) и восстанавливает Арлекино 28% макс. HP.'
        },
        {
          id: 'arle_passive',
          slot: 'passive',
          name: 'Пассивная способность: Долг чести',
          icon: '🩸',
          type: 'Пассивно',
          energyCost: 0,
          energyGain: 0,
          cooldown: 0,
          unlockLevel: 1,
          desc: 'Когда HP Арлекино ниже 60%, её сила атаки возрастает на 18%, а крит. урон — на 22%.'
        },
        {
          id: 'arle_special',
          slot: 'special',
          name: 'Особый навык: Кровавый эдикт Предвестника',
          icon: '⚜️',
          type: 'Коронный удар · Казнь',
          energyCost: 75,
          energyGain: 0,
          cooldown: 4,
          unlockLevel: 15,
          desc: 'Открывается на 15 уровне. Наносит сокрушительный удар 260% силы атаки (дополнительно +50% урона, если у цели меньше 45% HP) и даёт щит прочности 22% HP.'
        }
      ]
    },
    furina: {
      id: 'furina',
      name: 'Фурина',
      title: 'Примадонна Фонтейна · Дух вод',
      element: 'Гидро (Сцена и Овации)',
      accent: '#38bdf8',
      accentSoft: 'rgba(56,189,248,.18)',
      avatarEmoji: '💧',
      bio: 'Бывшая правительница Фонтейна, ныне блистающая постановщица и душа столицы. За театральной драмой и гордостью скрывает глубокую эмпатию, острый ум и готовность защищать близких.',
      baseStats: {
        hp: 1560,
        atk: 122,
        def: 94,
        spd: 124,
        critRate: 16,
        critDmg: 68,
        maxEnergy: 100
      },
      growthPerLevel: {
        hp: 76,
        atk: 7.8,
        def: 5.1,
        spd: 1.25,
        critRate: 0.22,
        critDmg: 0.8
      },
      ascensionBonus: {
        hp: 310,
        atk: 26,
        def: 22,
        critRate: 3.5,
        critDmg: 12
      },
      skills: [
        {
          id: 'furina_basic',
          slot: 'basic',
          name: 'Обычная атака: Соло в ритме волн',
          icon: '🎭',
          type: 'Гидро-урон',
          energyCost: 0,
          energyGain: 20,
          cooldown: 0,
          unlockLevel: 1,
          desc: 'Изящный танец с клинком, наносящий 105% силы атаки и повышающий шкалу «Оваций» (+8% к урону команды на 2 хода).'
        },
        {
          id: 'furina_skill',
          slot: 'skill',
          name: 'Элементальный навык: Салон уединения',
          icon: '🫧',
          type: 'Гидро-урон · Исцеление отряда',
          energyCost: 20,
          energyGain: 26,
          cooldown: 2,
          unlockLevel: 1,
          desc: 'Призывает водную свиту: наносит 140% силы атаки выбранному врагу и лечит обоих союзников на 18% их макс. HP.'
        },
        {
          id: 'furina_burst',
          slot: 'burst',
          name: 'Взрыв стихии: Да возрадуются люди!',
          icon: '🌊',
          type: 'Усиление отряда · Гидро-волна',
          energyCost: 50,
          energyGain: 0,
          cooldown: 3,
          unlockLevel: 1,
          desc: 'Поднимает грандиозную сцену: наносит всем врагам 155% силы атаки и дарует отряду +25% к урону и +15% к шансу крита на 3 хода.'
        },
        {
          id: 'furina_passive',
          slot: 'passive',
          name: 'Пассивная способность: Бис на сцене',
          icon: '✨',
          type: 'Пассивно',
          energyCost: 0,
          energyGain: 0,
          cooldown: 0,
          unlockLevel: 1,
          desc: 'В конце каждого хода Фурина восстанавливает 6 ед. энергии и повышает защиту отряда на 12%.'
        },
        {
          id: 'furina_special',
          slot: 'special',
          name: 'Особый навык: Апофеоз Лазурного Занавеса',
          icon: '👑',
          type: 'Гранд-финал · Исцеление и урон',
          energyCost: 70,
          energyGain: 0,
          cooldown: 4,
          unlockLevel: 15,
          desc: 'Открывается на 15 уровне. Наносит 215% Гидро-урона всем врагам, снимает ослабления с союзников и лечит отряд на 26% макс. HP.'
        }
      ]
    }
  },

  ascensionStages: [
    { rank: 0, name: 'Этап I · Начало пути', reqLevel: 1, moraCost: 0, matId: 'mat_dew', matCount: 0 },
    { rank: 1, name: 'Этап II · Роса Фонтейна', reqLevel: 10, moraCost: 1500, matId: 'mat_dew', matCount: 3 },
    { rank: 2, name: 'Этап III · Алый отблеск', reqLevel: 25, moraCost: 4000, matId: 'mat_ember', matCount: 5 },
    { rank: 3, name: 'Этап IV · Приговор приливов', reqLevel: 45, moraCost: 9000, matId: 'mat_core', matCount: 6 },
    { rank: 4, name: 'Этап V · Суверенитет сцены', reqLevel: 70, moraCost: 18000, matId: 'mat_core', matCount: 10 }
  ],

  /* Категории инвентаря:
     weapon (Оружие), artifact (Артефакты), material (Материалы),
     food (Еда), potion (Зелья), story (Сюжетные предметы) */
  items: {
    // ОРУЖИЕ
    wpn_iron_blade: {
      id: 'wpn_iron_blade', name: 'Клинок Набережной', category: 'weapon', rarity: 2,
      desc: 'Простой стальной клинок стражей Фонтейна. Надёжен в первых стычках.',
      stats: { atk: 24, critRate: 4 }, maxLevel: 40, priceMora: 600
    },
    wpn_crimson_scythe: {
      id: 'wpn_crimson_scythe', name: 'Багровая жатва Теней', category: 'weapon', rarity: 5,
      desc: 'Древковое оружие с алым лезвием, откликающееся на волю Арлекино.',
      stats: { atk: 78, critDmg: 28, critRate: 10 }, maxLevel: 90, priceMora: 0
    },
    wpn_splendor_dew: {
      id: 'wpn_splendor_dew', name: 'Блеск Тихих Вод', category: 'weapon', rarity: 5,
      desc: 'Изящный клинок с лазурным эфесом, подчёркивающий грацию Фурины.',
      stats: { atk: 64, hp: 320, critDmg: 24 }, maxLevel: 90, priceMora: 0
    },
    wpn_opera_rapier: {
      id: 'wpn_opera_rapier', name: 'Рапира Эпиклеза', category: 'weapon', rarity: 4,
      desc: 'Лёгкий дуэльный клинок артистов и защитников Оперы.',
      stats: { atk: 46, critRate: 9, spd: 6 }, maxLevel: 70, priceMora: 3200
    },

    // АРТЕФАКТЫ
    art_troupe_rose: {
      id: 'art_troupe_rose', name: 'Роза Золотой Труппы', category: 'artifact', rarity: 4,
      desc: 'Алый цветок из театральной гримёрной. Усиливает атаку и критический урон.',
      stats: { atk: 28, critDmg: 14, hp: 140 }, maxLevel: 40, priceMora: 2200
    },
    art_hunter_hourglass: {
      id: 'art_hunter_hourglass', name: 'Песочные часы Охотника', category: 'artifact', rarity: 5,
      desc: 'Хронометр из глубин Фонтейна, хранящий ритм решающего удара.',
      stats: { atk: 38, critRate: 11, critDmg: 18 }, maxLevel: 60, priceMora: 0
    },
    art_marechaussee_locket: {
      id: 'art_marechaussee_locket', name: 'Медальон Мареchaussee', category: 'artifact', rarity: 5,
      desc: 'Реликвия с чистой каплей ключевой воды. Увеличивает HP и скорость.',
      stats: { hp: 420, spd: 9, critDmg: 16 }, maxLevel: 60, priceMora: 0
    },
    art_traveler_compass: {
      id: 'art_traveler_compass', name: 'Компас Странника', category: 'artifact', rarity: 3,
      desc: 'Старинный компас, указывающий на скрытые течения Тейвата.',
      stats: { hp: 180, def: 18, critRate: 6 }, maxLevel: 30, priceMora: 1100
    },

    // МАТЕРИАЛЫ ПРОКАЧКИ
    mat_dew: {
      id: 'mat_dew', name: 'Чистая роса Фонтейна', category: 'material', rarity: 3,
      desc: 'Концентрированная эссенция вод Фонтейна для возвышения и навыков.',
      priceMora: 450, pricePrimos: 0
    },
    mat_ember: {
      id: 'mat_ember', name: 'Уголь Затмения', category: 'material', rarity: 4,
      desc: 'Тёмный тлеющий материал, связанный с силой Арлекино и древними печатями.',
      priceMora: 1200, pricePrimos: 0
    },
    mat_core: {
      id: 'mat_core', name: 'Ядро Бездны и Света', category: 'material', rarity: 5,
      desc: 'Редкий резонирующий кристалл для высоких рангов и улучшения способностей.',
      priceMora: 0, pricePrimos: 40
    },
    mat_exp_crystal: {
      id: 'mat_exp_crystal', name: 'Кристалл Опыта Тейвата', category: 'material', rarity: 3,
      desc: 'Наполняет персонажа опытом (+250 XP при использовании в меню персонажей).',
      xpValue: 250, priceMora: 500, pricePrimos: 0
    },
    mat_scrap: {
      id: 'mat_scrap', name: 'Трофейный механизм', category: 'material', rarity: 1,
      desc: 'Деталь автоматонов Фонтейна. Можно продать или использовать для усиления.',
      priceMora: 180, pricePrimos: 0
    },

    // ЕДА
    food_macaron: {
      id: 'food_macaron', name: 'Макарон «Фонта»', category: 'food', rarity: 3,
      desc: 'Воздушное лакомство с ноткой мяты. Восстанавливает 35% HP выбранному союзнику.',
      healPct: 0.35, priceMora: 320, pricePrimos: 0
    },
    food_tart: {
      id: 'food_tart', name: 'Фруктовый тарт Эпиклеза', category: 'food', rarity: 4,
      desc: 'Изысканный десерт со сцены Оперы. Восстанавливает 55% HP и даёт +15 энергии.',
      healPct: 0.55, energyRestore: 15, priceMora: 750, pricePrimos: 0
    },

    // ЗЕЛЬЯ
    potion_vitality: {
      id: 'potion_vitality', name: 'Эликсир Лазурного Потока', category: 'potion', rarity: 4,
      desc: 'Восстанавливает 65% HP и +25 энергии. Применяется в бою или в инвентаре.',
      healPct: 0.65, energyRestore: 25, priceMora: 950, pricePrimos: 0
    },
    potion_prismo: {
      id: 'potion_prismo', name: 'Звёздный настой Примо', category: 'potion', rarity: 5,
      desc: 'Редкий настой, полностью восстанавливающий HP (100%) и +40 энергии.',
      healPct: 1.0, energyRestore: 40, priceMora: 0, pricePrimos: 30
    },

    // СЮЖЕТНЫЕ ПРЕДМЕТЫ
    story_invitation: {
      id: 'story_invitation', name: 'Печать Полуночного Салона', category: 'story', rarity: 5,
      desc: 'Запечатанное послание, с которого началось пересечение путей Арлекино и Фурины.'
    },
    story_key_archive: {
      id: 'story_key_archive', name: 'Ключ Глубинного Архива', category: 'story', rarity: 4,
      desc: 'Открывает доступ к скрытым записям о прошлом Фонтейна и таинственной организации.'
    },
    story_memory_ribbon: {
      id: 'story_memory_ribbon', name: 'Лента Оваций', category: 'story', rarity: 5,
      desc: 'Памятный символ доверия между Фуриной и Арлекино.'
    }
  },

  /* Локации мира (часть открывается по мере глав) */
  locations: [
    {
      id: 'loc_fontaine_region',
      name: 'Фонтейн · Водные просторы',
      region: 'Фонтейн',
      unlockChapter: 0,
      desc: 'Живописные акведуки, чистые потоки и приподнятые над водой пути, где слышен шелест волн.',
      npc: 'Инспектор Мелюзин Аэлия',
      npcLine: '«Вода помнит каждый шаг, даже тот, что пытались скрыть под звуками аплодисментов».'
    },
    {
      id: 'loc_fontaine_city',
      name: 'Город Фонтейн',
      region: 'Фонтейн',
      unlockChapter: 1,
      desc: 'Сияющая столица справедливости и искусства с лифтами, фонтанами и шумными бульварами.',
      npc: 'Торговец антиквариатом Люсьен',
      npcLine: '«В последнее время по ночам у фонтанов мелькают странные эмблемы с тёмным пламенем».'
    },
    {
      id: 'loc_promenade',
      name: 'Набережная Вазари',
      region: 'Фонтейн',
      unlockChapter: 0,
      desc: 'Знаменитая набережная, где Фурина любит прогуливаться, а ветер приносит свежесть прибоя.',
      npc: 'Уличный скрипач Тео',
      npcLine: '«Госпожа Фурина сегодня шла так быстро, будто за ней гналась сама тень заката!»'
    },
    {
      id: 'loc_epiclese',
      name: 'Опера Эпиклез',
      region: 'Фонтейн',
      unlockChapter: 1,
      desc: 'Величественный оперный театр, где каждое слово звучит как приговор или триумф.',
      npc: 'Помощник режиссёра Клара',
      npcLine: '«Сцена готова, но кто-то подменил реквизит в тайной ложе».'
    },
    {
      id: 'loc_palace',
      name: 'Дворец Мермония',
      region: 'Фонтейн',
      unlockChapter: 2,
      desc: 'Строгие залы администрации и архивов, хранящие хроники решений и тайных сделок.',
      npc: 'Архивариус Рене',
      npcLine: '«Часть документов о Доме очага и старых договорах была изъята до рассвета».'
    },
    {
      id: 'loc_dungeon_abyssal',
      name: 'Подземелье: Затопленный Свод',
      region: 'Особое подземелье',
      unlockChapter: 3,
      desc: 'Древние руины под водой, где искажённая энергия смешивается с эхом прошлого.',
      npc: 'Страж Печати',
      npcLine: '«Впереди — врата, охраняемые многофазным конструктом».'
    },
    {
      id: 'loc_beyond_chenyu',
      name: 'Туманные Террасы Чэнью (За пределами Фонтейна)',
      region: 'За пределами Фонтейна',
      unlockChapter: 5,
      desc: 'Горные тропы на границе регионов, окутанные чайным туманом и древними легендами.',
      npc: 'Путеводный монах Линь',
      npcLine: '«Гости из Фонтейна принесли с собой запах пепла и чистой воды».'
    },
    {
      id: 'loc_sanctum_eclipse',
      name: 'Святилище Багряного Прилива',
      region: 'Новая локация',
      unlockChapter: 6,
      desc: 'Скрытый зал на стыке стихий, где переплетаются нити заговора «Ордена Сумерек».',
      npc: 'Голос Хранилища',
      npcLine: '«Здесь решается, станет ли доверие их главным оружием или слабым местом».'
    }
  ],

  /* Враги и боссы (включая многофазных боссов) */
  enemies: {
    mek_warden: {
      id: 'mek_warden',
      name: 'Патрульный Механизм «Страж Волн»',
      isBoss: false,
      icon: '🤖',
      hp: 540, atk: 68, def: 35, spd: 95,
      moraReward: 420, primoReward: 15, xpReward: 160,
      drops: ['mat_scrap', 'mat_dew']
    },
    shadow_agent: {
      id: 'shadow_agent',
      name: 'Агент «Ордена Сумерек»',
      isBoss: false,
      icon: '🕶️',
      hp: 690, atk: 84, def: 45, spd: 112,
      moraReward: 580, primoReward: 20, xpReward: 210,
      drops: ['mat_ember', 'mat_exp_crystal']
    },
    boss_archon_construct: {
      id: 'boss_archon_construct',
      name: 'Колосс Суда и Прилива (Босс)',
      isBoss: true,
      icon: '⚙️',
      hp: 1550, atk: 108, def: 62, spd: 105,
      phases: 2,
      moraReward: 1800, primoReward: 60, xpReward: 480,
      drops: ['mat_core', 'mat_ember', 'art_troupe_rose']
    },
    boss_eclipse_sovereign: {
      id: 'boss_eclipse_sovereign',
      name: 'Владыка Затмения и Зеркал (Босс)',
      isBoss: true,
      icon: '🌑',
      hp: 2450, atk: 138, def: 82, spd: 120,
      phases: 3,
      moraReward: 3400, primoReward: 100, xpReward: 780,
      drops: ['mat_core', 'art_hunter_hourglass', 'art_marechaussee_locket']
    }
  },

  /* Сюжетная кампания из 9 этапов (Пролог + Главы 1..8) */
  chapters: [
    {
      index: 0,
      code: 'Пролог',
      title: 'Неожиданная встреча',
      locationId: 'loc_promenade',
      steps: [
        {
          speaker: 'Фурина',
          role: 'Примадонна Фонтейна',
          text: 'На набережной снова неспокойно! Вода у фонтана вдруг потемнела, а по крышам скользнула тень с алым отблеском... Стоп! Арлекино?! Что тебе нужно в такой час?',
          choices: [
            {
              label: '«Не беги, Фурина — я пришла не за представлением» (Отношения +4)',
              relDelta: 4,
              mora: 200,
              nextText: 'Арлекино останавливается в шаге от края набережной. В её взгляде нет насмешки — лишь холодная сосредоточенность: кто-то похитил архивный свиток из Оперы Эпиклез и подбросил след в сторону Дома очага.'
            },
            {
              label: '«Если это новая постановка, госпожа Фурина, занавес поднят» (Отношения +5, +20 Примогемов)',
              relDelta: 5,
              primos: 20,
              nextText: 'Фурина приподнимает подбородок с театральным достоинством, но её голос выдаёт тревогу: «Подделка! Кто-то пытается столкнуть нас лбами!»'
            }
          ]
        },
        {
          speaker: 'Арлекино',
          role: 'Предвестница Фатуи',
          text: 'Неизвестная группа «Орден Сумерек» собирает резонаторы древней энергии. Если они нарушат баланс в Фонтейне, пострадают все — включая твой любимый театр.',
          enemyId: 'mek_warden',
          reward: { mora: 500, primos: 30, xp: 140, items: { mat_dew: 2, food_macaron: 2 } }
        }
      ]
    },
    {
      index: 1,
      code: 'Глава 1',
      title: 'Тайна Фонтейна',
      locationId: 'loc_fontaine_city',
      steps: [
        {
          speaker: 'Фурина',
          role: 'Примадонна Фонтейна',
          text: 'В Городе Фонтейне и Опере Эпиклез заметили странные автоматоны, которые не подчиняются ни одному известному протоколу. Давай разделим улики!',
          choices: [
            {
              label: 'Проверить ложу Оперы Эпиклез вместе с Фуриной (Отношения +5)',
              relDelta: 5,
              mora: 350,
              nextText: 'За кулисами Фурина находит обрывок шифра с водяным знаком и признаётся, что давно замечала скрытые ходы под сценой.'
            },
            {
              label: 'Допросить информаторов на бульваре жёстко и прямо (Отношения +2, +300 Моры)',
              relDelta: 2,
              mora: 650,
              nextText: 'Арлекино быстро добывает координаты склада, а Фурина лишь вздыхает: «Как всегда, без лишних реверансов...»'
            }
          ]
        },
        {
          speaker: 'Арлекино',
          role: 'Предвестница Фатуи',
          text: 'Нас уже ждут. Выбирай позицию — спина к спине мы разберёмся с ними быстрее.',
          enemyId: 'shadow_agent',
          reward: { mora: 750, primos: 40, xp: 200, items: { mat_dew: 3, mat_exp_crystal: 2 } }
        }
      ]
    },
    {
      index: 2,
      code: 'Глава 2',
      title: 'Следы прошлого',
      locationId: 'loc_palace',
      steps: [
        {
          speaker: 'Арлекино',
          role: 'Предвестница Фатуи',
          text: 'В архивах Дворца Мермония найдены записи многолетней давности. В них упоминается твоё имя, Фурина, и эксперимент с очисткой первозданных вод.',
          choices: [
            {
              label: 'Поддержать Фурину и прочесть страницы вместе (Отношения +6)',
              relDelta: 6,
              primos: 25,
              nextText: 'Фурина сжимает ладонь в кулак, но не отводит взгляд: «Прошлое не должно пугать нас больше, чем настоящее».'
            },
            {
              label: 'Скрыть часть отчёта, чтобы уберечь её от лишней боли (Отношения +4)',
              relDelta: 4,
              mora: 450,
              nextText: 'Фурина замечает паузу Арлекино: «Ты пытаешься меня прикрыть... Любопытно».'
            }
          ]
        },
        {
          speaker: 'Фурина',
          role: 'Примадонна Фонтейна',
          text: 'Смотри! Охранный конструкт активировался, чтобы стереть архив! В бой!',
          enemyId: 'boss_archon_construct',
          reward: { mora: 1200, primos: 50, xp: 280, items: { mat_ember: 2, wpn_opera_rapier: 1 } }
        }
      ]
    },
    {
      index: 3,
      code: 'Глава 3',
      title: 'Незваные гости',
      locationId: 'loc_dungeon_abyssal',
      steps: [
        {
          speaker: 'Фурина',
          role: 'Примадонна Фонтейна',
          text: 'В Затопленном Своде «Орден Сумерек» развернул передовой лагерь. Они явно ищут нечто древнее под самым дном.',
          choices: [
            {
              label: 'Предложить Фурине возглавить скрытую разведку (Отношения +5)',
              relDelta: 5,
              mora: 500,
              nextText: 'Фурина сияет: «Наконец-то главная роль в шпионском триллере!»'
            },
            {
              label: 'Действовать стремительным ударом из тени (Отношения +3)',
              relDelta: 3,
              primos: 25,
              nextText: 'Алый клинок и вспышка Гидро-света застают часовых врасплох.'
            }
          ]
        },
        {
          speaker: 'Арлекино',
          role: 'Предвестница Фатуи',
          text: 'Их командир уже здесь. Не сдерживай силу.',
          enemyId: 'shadow_agent',
          reward: { mora: 1400, primos: 55, xp: 340, items: { mat_ember: 3, potion_vitality: 2 } }
        }
      ]
    },
    {
      index: 4,
      code: 'Глава 4',
      title: 'Цена доверия',
      locationId: 'loc_epiclese',
      steps: [
        {
          speaker: 'Арлекино',
          role: 'Предвестница Фатуи',
          text: 'Нам передали ультиматум: отдать ключ от хранилища или позволить «Ордену Сумерек» устроить диверсию во время вечернего приёма в Опере.',
          choices: [
            {
              label: 'Довериться Фурине и разыграть обманный манёвр на сцене (Отношения +8)',
              relDelta: 8,
              primos: 35,
              nextText: 'План Фурины оказывается безупречным: враги попадают в ловушку, а доверие между героинями выходит на новый уровень.'
            },
            {
              label: 'Взять удар на себя и защитить гостей силой (Отношения +3)',
              relDelta: 3,
              mora: 800,
              nextText: 'Фурина лечит раненых и прикрывает отступление, но задумывается о цене такой самоотверженности.'
            }
          ]
        },
        {
          speaker: 'Фурина',
          role: 'Примадонна Фонтейна',
          text: 'Мы не отдадим им ни ноты, ни тайны Фонтейна! К бою!',
          enemyId: 'mek_warden',
          reward: { mora: 1650, primos: 60, xp: 400, items: { mat_core: 2, food_tart: 2 } }
        }
      ]
    },
    {
      index: 5,
      code: 'Глава 5',
      title: 'За пределами Фонтейна',
      locationId: 'loc_beyond_chenyu',
      steps: [
        {
          speaker: 'Фурина',
          role: 'Примадонна Фонтейна',
          text: 'След привёл нас в Туманные Террасы Чэнью за пределами Фонтейна! Здесь другой воздух, но нити заговора тянутся прямо сюда.',
          choices: [
            {
              label: 'Устроить привал у источника и поговорить по душам (Отношения +7)',
              relDelta: 7,
              primos: 30,
              nextText: 'Под шум горного ручья Фурина и Арлекино впервые говорят без пафоса и масок.'
            },
            {
              label: 'Сразу исследовать древние каменные врата (Отношения +3)',
              relDelta: 3,
              mora: 950,
              nextText: 'На вратах обнаружены знаки, связывающие Фонтейн с далёким прошлым Тейвата.'
            }
          ]
        },
        {
          speaker: 'Арлекино',
          role: 'Предвестница Фатуи',
          text: 'Враги преследовали нас даже за границей. Пора поставить точку.',
          enemyId: 'boss_archon_construct',
          reward: { mora: 2100, primos: 70, xp: 490, items: { mat_core: 3, mat_exp_crystal: 4 } }
        }
      ]
    },
    {
      index: 6,
      code: 'Глава 6',
      title: 'Сломанные обещания',
      locationId: 'loc_sanctum_eclipse',
      steps: [
        {
          speaker: 'Арлекино',
          role: 'Предвестница Фатуи',
          text: 'В Святилище раскрывается правда: один из союзников «Ордена Сумерек» нарушил давнее обещание, и теперь печать грозит обрушиться.',
          choices: [
            {
              label: 'Сохранить верность слову и спасти тех, кто ошибся (Отношения +8)',
              relDelta: 8,
              primos: 40,
              nextText: 'Фурина смотрит на Арлекино с искренним уважением: «Значит, у тебя всё-таки есть сердце».'
            },
            {
              label: 'Поставить цель выше старых обещаний (Отношения +1)',
              relDelta: 1,
              mora: 1200,
              nextText: 'Холодный расчёт приносит трофеи, но оставляет осадок между союзницами.'
            }
          ]
        },
        {
          speaker: 'Фурина',
          role: 'Примадонна Фонтейна',
          text: 'Мы не позволим переписать историю силой! Вперёд!',
          enemyId: 'shadow_agent',
          reward: { mora: 2500, primos: 75, xp: 580, items: { mat_core: 4, potion_prismo: 1 } }
        }
      ]
    },
    {
      index: 7,
      code: 'Глава 7',
      title: 'Последняя тайна',
      locationId: 'loc_sanctum_eclipse',
      steps: [
        {
          speaker: 'Фурина',
          role: 'Примадонна Фонтейна',
          text: 'Главная загадка раскрыта: резонаторы «Ордена Сумерек» питались отражённой памятью самих героев, чтобы создать искусственный приговор.',
          choices: [
            {
              label: 'Объединить силу Пламени и Вод для разрушения ядра (Отношения +7)',
              relDelta: 7,
              primos: 45,
              nextText: 'Багровое пламя и лазурные волны вступают в резонанс, обращая ловушку врага против него самого.'
            },
            {
              label: 'Запечатать тайну в архиве, чтобы защитить мирных жителей (Отношения +5)',
              relDelta: 5,
              mora: 1400,
              nextText: 'Истина сохранена в надёжном месте, а путь к финальному противостоянию открыт.'
            }
          ]
        },
        {
          speaker: 'Арлекино',
          role: 'Предвестница Фатуи',
          text: 'Владыка Затмения пробудился в трёх фазах. Будь готова к полной мощи.',
          enemyId: 'boss_eclipse_sovereign',
          reward: { mora: 3200, primos: 90, xp: 700, items: { mat_core: 5, art_hunter_hourglass: 1 } }
        }
      ]
    },
    {
      index: 8,
      code: 'Глава 8',
      title: 'Финал',
      locationId: 'loc_epiclese',
      steps: [
        {
          speaker: 'Арлекино',
          role: 'Предвестница Фатуи',
          text: 'Буря утихла, а над Фонтейном снова сияет небо. Время подвести итог нашему пути.',
          choices: [
            {
              label: 'Принять финальное решение вместе с Фуриной',
              relDelta: 5,
              primos: 100,
              mora: 2500,
              isEndingTrigger: true
            }
          ]
        }
      ]
    }
  ],

  /* Квесты (основные, побочные, ежедневные, скрытые, персонажей, босс-задания) */
  quests: [
    {
      id: 'q_main_1', category: 'main', title: 'Тень над набережной',
      desc: 'Пройдите Пролог и Главу 1 сюжетной кампании.',
      target: 2, progressKey: 'chaptersDone', minVal: 2,
      rewardText: '1200 Моры, 60 Примогемов, 3 Чистые росы',
      reward: { mora: 1200, primos: 60, items: { mat_dew: 3 } }
    },
    {
      id: 'q_main_2', category: 'main', title: 'Хроники за пределами волн',
      desc: 'Продвиньтесь до Главы 5 или выше.',
      target: 6, progressKey: 'chaptersDone', minVal: 6,
      rewardText: '2500 Моры, 100 Примогемов, 3 Ядра Бездны',
      reward: { mora: 2500, primos: 100, items: { mat_core: 3 } }
    },
    {
      id: 'q_side_1', category: 'side', title: 'Восстановление декораций Оперы',
      desc: 'Исследуйте локации мира (совершите 3 действия на карте).',
      target: 3, progressKey: 'mapActions', minVal: 3,
      rewardText: '900 Моры, 40 Примогемов, 2 Тарта Эпиклеза',
      reward: { mora: 900, primos: 40, items: { food_tart: 2 } }
    },
    {
      id: 'q_daily_1', category: 'daily', title: 'Ежедневный патруль Фонтейна',
      desc: 'Одержите 2 победы в боях.',
      target: 2, progressKey: 'battlesWon', minVal: 2,
      rewardText: '800 Моры, 40 Примогемов, 2 Кристалла Опыта',
      reward: { mora: 800, primos: 40, items: { mat_exp_crystal: 2 } }
    },
    {
      id: 'q_hidden_1', category: 'hidden', title: 'Шёпот скрытых архивов',
      desc: 'Откройте 5 локаций или исследуйте подземелья/святилища.',
      target: 5, progressKey: 'mapActions', minVal: 5,
      rewardText: '1500 Моры, 80 Примогемов, 2 Угля Затмения',
      reward: { mora: 1500, primos: 80, items: { mat_ember: 2 } }
    },
    {
      id: 'q_char_1', category: 'character', title: 'Гармония Пламени и Вод',
      desc: 'Доведите уровень отношений Арлекино и Фурины до 30 и выше.',
      target: 30, progressKey: 'relationship', minVal: 30,
      rewardText: '1600 Моры, 75 Примогемов, Лента Оваций',
      reward: { mora: 1600, primos: 75, items: { story_memory_ribbon: 1 } }
    },
    {
      id: 'q_boss_1', category: 'boss', title: 'Испытание многофазного колосса',
      desc: 'Победите любого босса (в бою или по сюжету).',
      target: 1, progressKey: 'bossesDefeated', minVal: 1,
      rewardText: '2200 Моры, 90 Примогемов, 3 Ядра Бездны',
      reward: { mora: 2200, primos: 90, items: { mat_core: 3 } }
    }
  ],

  achievements: [
    { id: 'ach_first_battle', title: 'Первая проба сил', desc: 'Одержите первую победу в пошаговом бою.', check: s => s.stats.battlesWon >= 1, reward: { primos: 30, mora: 500 } },
    { id: 'ach_boss_slayer', title: 'Разрушитель фаз', desc: 'Победите босса с несколькими фазами.', check: s => s.stats.bossesDefeated >= 1, reward: { primos: 60, mora: 1200 } },
    { id: 'ach_bond_50', title: 'Незримая нить', desc: 'Достигните 50 очков отношений между Арлекино и Фуриной.', check: s => s.relationship >= 50, reward: { primos: 70, mora: 1400 } },
    { id: 'ach_bond_80', title: 'Союз за гранью слов', desc: 'Достигните 80 очков отношений.', check: s => s.relationship >= 80, reward: { primos: 120, mora: 2500 } },
    { id: 'ach_lvl_15', title: 'Восходящая звезда', desc: 'Прокачайте любого персонажа до 15 уровня.', check: s => Math.max(s.characters.arlecchino.level, s.characters.furina.level) >= 15, reward: { primos: 65, mora: 1000 } },
    { id: 'ach_campaign_end', title: 'Хроникёр Фонтейна', desc: 'Завершите финальную 8-ю главу кампании.', check: s => s.completedChapters.includes(8), reward: { primos: 150, mora: 3000 } }
  ]
};

/* --------------------------------------------------------------------------
   2. МОДУЛЬ СОХРАНЕНИЯ (SaveManager)
   -------------------------------------------------------------------------- */
class SaveManager {
  constructor(storageKey = 'fontaine_arle_furina_rpg_save_v1') {
    this.storageKey = storageKey;
  }

  getDefaultState() {
    return {
      version: 1,
      mora: 2500,
      primos: 120,
      relationship: 15,
      currentChapter: 0,
      currentStep: 0,
      completedChapters: [],
      endingReached: null,
      lastDailyLogin: '',
      claimedQuests: [],
      claimedAchievements: [],
      unlockedLocations: ['loc_fontaine_region', 'loc_promenade'],
      openedChests: [],
      settings: {
        hintsEnabled: true,
        compactCards: false
      },
      stats: {
        battlesWon: 0,
        bossesDefeated: 0,
        mapActions: 0
      },
      characters: {
        arlecchino: {
          level: 1,
          xp: 0,
          ascension: 0,
          skillLevels: { basic: 1, skill: 1, burst: 1, passive: 1, special: 1 },
          equipped: { weapon: 'wpn_crimson_scythe', artifact: 'art_troupe_rose' }
        },
        furina: {
          level: 1,
          xp: 0,
          ascension: 0,
          skillLevels: { basic: 1, skill: 1, burst: 1, passive: 1, special: 1 },
          equipped: { weapon: 'wpn_splendor_dew', artifact: 'art_marechaussee_locket' }
        }
      },
      inventory: {
        wpn_crimson_scythe: { count: 1, level: 1 },
        wpn_splendor_dew: { count: 1, level: 1 },
        wpn_iron_blade: { count: 1, level: 1 },
        art_troupe_rose: { count: 1, level: 1 },
        art_marechaussee_locket: { count: 1, level: 1 },
        art_traveler_compass: { count: 1, level: 1 },
        mat_dew: { count: 4, level: 1 },
        mat_ember: { count: 2, level: 1 },
        mat_core: { count: 1, level: 1 },
        mat_exp_crystal: { count: 3, level: 1 },
        mat_scrap: { count: 3, level: 1 },
        food_macaron: { count: 3, level: 1 },
        food_tart: { count: 1, level: 1 },
        potion_vitality: { count: 2, level: 1 },
        story_invitation: { count: 1, level: 1 }
      }
    };
  }

  hasSave() {
    try {
      return Boolean(localStorage.getItem(this.storageKey));
    } catch (_) {
      return false;
    }
  }

  save(state) {
    try {
      localStorage.setItem(this.storageKey, JSON.stringify(state));
      return true;
    } catch (err) {
      console.error('Ошибка сохранения:', err);
      return false;
    }
  }

  load() {
    try {
      const raw = localStorage.getItem(this.storageKey);
      if (!raw) return null;
      const parsed = JSON.parse(raw);
      const base = this.getDefaultState();
      return {
        ...base,
        ...parsed,
        settings: { ...base.settings, ...(parsed.settings || {}) },
        stats: { ...base.stats, ...(parsed.stats || {}) },
        characters: {
          arlecchino: {
            ...base.characters.arlecchino,
            ...((parsed.characters && parsed.characters.arlecchino) || {}),
            skillLevels: {
              ...base.characters.arlecchino.skillLevels,
              ...(((parsed.characters && parsed.characters.arlecchino) || {}).skillLevels || {})
            },
            equipped: {
              ...base.characters.arlecchino.equipped,
              ...(((parsed.characters && parsed.characters.arlecchino) || {}).equipped || {})
            }
          },
          furina: {
            ...base.characters.furina,
            ...((parsed.characters && parsed.characters.furina) || {}),
            skillLevels: {
              ...base.characters.furina.skillLevels,
              ...(((parsed.characters && parsed.characters.furina) || {}).skillLevels || {})
            },
            equipped: {
              ...base.characters.furina.equipped,
              ...(((parsed.characters && parsed.characters.furina) || {}).equipped || {})
            }
          }
        },
        inventory: { ...base.inventory, ...(parsed.inventory || {}) }
      };
    } catch (err) {
      console.error('Ошибка загрузки сохранения:', err);
      return null;
    }
  }

  reset() {
    try {
      localStorage.removeItem(this.storageKey);
      return true;
    } catch (_) {
      return false;
    }
  }
}

/* --------------------------------------------------------------------------
   3. МОДУЛЬ ИНВЕНТАРЯ И СНАРЯЖЕНИЯ (InventoryManager)
   -------------------------------------------------------------------------- */
class InventoryManager {
  constructor(game) {
    this.game = game;
  }

  addItem(itemId, qty = 1) {
    if (!RPG_DATA.items[itemId] || qty <= 0) return;
    const inv = this.game.state.inventory;
    if (!inv[itemId]) {
      inv[itemId] = { count: 0, level: 1 };
    }
    inv[itemId].count += qty;
  }

  removeItem(itemId, qty = 1) {
    const inv = this.game.state.inventory;
    if (!inv[itemId] || inv[itemId].count < qty) return false;
    inv[itemId].count -= qty;
    if (inv[itemId].count <= 0 && !['wpn_iron_blade', 'art_traveler_compass'].includes(itemId)) {
      // сохраняем базовые предметы, если они были экипированы, иначе удаляем
      const eq = this.game.state.characters;
      const isEq =
        eq.arlecchino.equipped.weapon === itemId ||
        eq.arlecchino.equipped.artifact === itemId ||
        eq.furina.equipped.weapon === itemId ||
        eq.furina.equipped.artifact === itemId;
      if (!isEq) delete inv[itemId];
    }
    return true;
  }

  getCount(itemId) {
    return (this.game.state.inventory[itemId] && this.game.state.inventory[itemId].count) || 0;
  }

  getItemLevel(itemId) {
    return (this.game.state.inventory[itemId] && this.game.state.inventory[itemId].level) || 1;
  }

  getItemStats(itemId, level = null) {
    const meta = RPG_DATA.items[itemId];
    if (!meta || !meta.stats) return {};
    const lvl = level || this.getItemLevel(itemId);
    const mult = 1 + (lvl - 1) * 0.08;
    const out = {};
    for (const [k, v] of Object.entries(meta.stats)) {
      out[k] = Math.round(v * mult * 10) / 10;
    }
    return out;
  }

  upgradeGear(itemId) {
    const meta = RPG_DATA.items[itemId];
    const entry = this.game.state.inventory[itemId];
    if (!meta || !entry || !['weapon', 'artifact'].includes(meta.category)) {
      return { ok: false, msg: 'Этот предмет нельзя улучшить как снаряжение.' };
    }
    const maxLvl = meta.maxLevel || 40;
    if (entry.level >= maxLvl) {
      return { ok: false, msg: 'Достигнут максимальный уровень улучшения.' };
    }
    const moraCost = entry.level * 220;
    const matCost = Math.max(1, Math.floor(entry.level / 5) + 1);
    if (this.game.state.mora < moraCost) {
      return { ok: false, msg: `Недостаточно Моры (нужно ${moraCost}).` };
    }
    if (this.getCount('mat_dew') < matCost) {
      return { ok: false, msg: `Недостаточно материала «Чистая роса Фонтейна» (нужно ${matCost}).` };
    }
    this.game.state.mora -= moraCost;
    this.removeItem('mat_dew', matCost);
    entry.level += 1;
    this.game.autoSave();
    return { ok: true, msg: `${meta.name} улучшен до ур. ${entry.level}!` };
  }

  equipItem(charId, itemId) {
    const meta = RPG_DATA.items[itemId];
    const charState = this.game.state.characters[charId];
    if (!meta || !charState) return { ok: false, msg: 'Ошибка экипировки.' };
    if (meta.category === 'weapon') {
      charState.equipped.weapon = itemId;
    } else if (meta.category === 'artifact') {
      charState.equipped.artifact = itemId;
    } else {
      return { ok: false, msg: 'Экипировать можно только оружие и артефакты.' };
    }
    this.game.autoSave();
    return { ok: true, msg: `${RPG_DATA.characters[charId].name} экипировал «${meta.name}»!` };
  }

  useConsumable(itemId, targetCharId) {
    const meta = RPG_DATA.items[itemId];
    if (!meta || !['food', 'potion'].includes(meta.category)) {
      return { ok: false, msg: 'Предмет нельзя применить так.' };
    }
    if (this.getCount(itemId) <= 0) {
      return { ok: false, msg: 'Предмет закончился.' };
    }
    const stats = this.game.characterManager.getComputedStats(targetCharId);
    const healAmount = Math.round(stats.hp * (meta.healPct || 0.25));
    const energyGain = meta.energyRestore || 0;
    this.removeItem(itemId, 1);

    // Если активен бой — лечим боевого союзника
    if (this.game.battleManager.activeBattle) {
      const ally = this.game.battleManager.activeBattle.allies.find(a => a.id === targetCharId);
      if (ally) {
        ally.hp = Math.min(ally.maxHp, ally.hp + healAmount);
        ally.energy = Math.min(ally.maxEnergy, ally.energy + energyGain);
        this.game.battleManager.pushLog(`${meta.name}: ${ally.name} восстанавливает ${healAmount} HP${energyGain ? ` и +${energyGain} энергии` : ''}.`);
      }
    } else {
      this.game.addBonusHpPool(targetCharId, healAmount);
    }
    this.game.autoSave();
    return {
      ok: true,
      msg: `${RPG_DATA.characters[targetCharId].name} получил «${meta.name}» (+${healAmount} HP${energyGain ? `, +${energyGain} энергии` : ''}).`
    };
  }

  useExpCrystal(charId) {
    if (this.getCount('mat_exp_crystal') <= 0) {
      return { ok: false, msg: 'Нет Кристаллов Опыта Тейвата.' };
    }
    this.removeItem('mat_exp_crystal', 1);
    this.game.characterManager.addXp(charId, 250);
    this.game.autoSave();
    return { ok: true, msg: `${RPG_DATA.characters[charId].name} получил +250 XP!` };
  }

  buyFromShop(itemId, currency = 'mora') {
    const meta = RPG_DATA.items[itemId];
    if (!meta) return { ok: false, msg: 'Товар не найден.' };
    if (currency === 'mora') {
      const cost = meta.priceMora || 0;
      if (cost <= 0) return { ok: false, msg: 'Этот предмет не продаётся за Мору.' };
      if (this.game.state.mora < cost) return { ok: false, msg: 'Недостаточно Моры.' };
      this.game.state.mora -= cost;
      this.addItem(itemId, 1);
      this.game.autoSave();
      return { ok: true, msg: `Куплено: ${meta.name} за ${cost} Моры.` };
    } else {
      const cost = meta.pricePrimos || 0;
      if (cost <= 0) return { ok: false, msg: 'Этот предмет не продаётся за Примогемы.' };
      if (this.game.state.primos < cost) return { ok: false, msg: 'Недостаточно Примогемов.' };
      this.game.state.primos -= cost;
      this.addItem(itemId, 1);
      this.game.autoSave();
      return { ok: true, msg: `Куплено: ${meta.name} за ${cost} Примогемов.` };
    }
  }
}

/* --------------------------------------------------------------------------
   4. МОДУЛЬ ПЕРСОНАЖЕЙ И ПРОКАЧКИ (CharacterManager)
   -------------------------------------------------------------------------- */
class CharacterManager {
  constructor(game) {
    this.game = game;
  }

  xpNeededForLevel(level) {
    return Math.round(120 + level * 45 + Math.pow(level, 1.45) * 12);
  }

  addXp(charId, amount) {
    const cState = this.game.state.characters[charId];
    if (!cState || amount <= 0) return;
    if (cState.level >= 90) return;
    cState.xp += amount;
    let leveled = false;
    while (cState.level < 90 && cState.xp >= this.xpNeededForLevel(cState.level)) {
      cState.xp -= this.xpNeededForLevel(cState.level);
      cState.level += 1;
      leveled = true;
    }
    if (cState.level >= 90) {
      cState.level = 90;
      cState.xp = 0;
    }
    if (leveled) {
      this.game.toast(`✨ ${RPG_DATA.characters[charId].name} достигла ${cState.level} уровня!`);
    }
    this.game.questManager.evaluateAll();
  }

  ascendCharacter(charId) {
    const cState = this.game.state.characters[charId];
    const nextRank = cState.ascension + 1;
    const stage = RPG_DATA.ascensionStages[nextRank];
    if (!stage) return { ok: false, msg: 'Достигнут максимальный ранг возвышения.' };
    if (cState.level < stage.reqLevel) {
      return { ok: false, msg: `Нужен уровень персонажа не ниже ${stage.reqLevel} (сейчас ${cState.level}).` };
    }
    if (this.game.state.mora < stage.moraCost) {
      return { ok: false, msg: `Недостаточно Моры (нужно ${stage.moraCost}).` };
    }
    if (this.game.inventoryManager.getCount(stage.matId) < stage.matCount) {
      const matName = RPG_DATA.items[stage.matId].name;
      return { ok: false, msg: `Недостаточно «${matName}» (нужно ${stage.matCount}).` };
    }
    this.game.state.mora -= stage.moraCost;
    this.game.inventoryManager.removeItem(stage.matId, stage.matCount);
    cState.ascension = nextRank;
    this.game.autoSave();
    return { ok: true, msg: `${RPG_DATA.characters[charId].name} перешла на ${stage.name}!` };
  }

  upgradeSkill(charId, slot) {
    const cState = this.game.state.characters[charId];
    const meta = RPG_DATA.characters[charId];
    const skill = meta.skills.find(s => s.slot === slot);
    if (!skill || !cState) return { ok: false, msg: 'Навык не найден.' };
    if (cState.level < skill.unlockLevel) {
      return { ok: false, msg: `Навык откроется на ${skill.unlockLevel} уровне.` };
    }
    const curLvl = cState.skillLevels[slot] || 1;
    if (curLvl >= 10) return { ok: false, msg: 'Максимальный уровень навыка (10).' };
    const moraCost = curLvl * 450;
    const dewCost = Math.max(1, Math.floor(curLvl / 2) + 1);
    if (this.game.state.mora < moraCost) return { ok: false, msg: `Недостаточно Моры (${moraCost}).` };
    if (this.game.inventoryManager.getCount('mat_dew') < dewCost) {
      return { ok: false, msg: `Нужно «Чистая роса Фонтейна» (${dewCost}).` };
    }
    this.game.state.mora -= moraCost;
    this.game.inventoryManager.removeItem('mat_dew', dewCost);
    cState.skillLevels[slot] = curLvl + 1;
    this.game.autoSave();
    return { ok: true, msg: `Навык «${skill.name}» улучшен до ур. ${curLvl + 1}!` };
  }

  getComputedStats(charId, previewEquip = null) {
    const meta = RPG_DATA.characters[charId];
    const cState = this.game.state.characters[charId];
    const lvlOffset = Math.max(0, cState.level - 1);
    const asc = cState.ascension || 0;
    const relBonus = this.game.relationshipManager.getCombatBonus();

    let hp = meta.baseStats.hp + lvlOffset * meta.growthPerLevel.hp + asc * meta.ascensionBonus.hp;
    let atk = meta.baseStats.atk + lvlOffset * meta.growthPerLevel.atk + asc * meta.ascensionBonus.atk;
    let def = meta.baseStats.def + lvlOffset * meta.growthPerLevel.def + asc * meta.ascensionBonus.def;
    let spd = meta.baseStats.spd + lvlOffset * meta.growthPerLevel.spd;
    let critRate = meta.baseStats.critRate + lvlOffset * meta.growthPerLevel.critRate + asc * meta.ascensionBonus.critRate;
    let critDmg = meta.baseStats.critDmg + lvlOffset * meta.growthPerLevel.critDmg + asc * meta.ascensionBonus.critDmg;

    const eq = previewEquip || cState.equipped;
    [eq.weapon, eq.artifact].forEach(itemId => {
      if (!itemId) return;
      const st = this.game.inventoryManager.getItemStats(itemId);
      hp += st.hp || 0;
      atk += st.atk || 0;
      def += st.def || 0;
      spd += st.spd || 0;
      critRate += st.critRate || 0;
      critDmg += st.critDmg || 0;
    });

    // Бонус отношений (от 0 до ~18% к атаке и HP)
    atk *= (1 + relBonus.atkPct);
    hp *= (1 + relBonus.hpPct);
    critRate += relBonus.critPct;

    return {
      hp: Math.round(hp),
      atk: Math.round(atk),
      def: Math.round(def),
      spd: Math.round(spd),
      critRate: Math.round(critRate * 10) / 10,
      critDmg: Math.round(critDmg * 10) / 10,
      maxEnergy: meta.baseStats.maxEnergy
    };
  }
}

/* --------------------------------------------------------------------------
   5. МОДУЛЬ ОТНОШЕНИЙ (RelationshipManager)
   -------------------------------------------------------------------------- */
class RelationshipManager {
  constructor(game) {
    this.game = game;
  }

  getScore() {
    return Math.max(0, Math.min(100, this.game.state.relationship || 0));
  }

  changeScore(delta, reason = '') {
    if (!delta) return;
    const prev = this.getScore();
    const next = Math.max(0, Math.min(100, prev + delta));
    this.game.state.relationship = next;
    const diff = next - prev;
    if (diff !== 0) {
      const sign = diff > 0 ? `+${diff}` : `${diff}`;
      this.game.toast(`💞 Отношения Арлекино и Фурины: ${sign} (итого ${next}/100)${reason ? ` — ${reason}` : ''}`);
    }
    this.game.questManager.evaluateAll();
  }

  getTier() {
    const s = this.getScore();
    if (s < 20) return { title: 'Настороженный нейтралитет', desc: 'Героини присматриваются друг к другу, сохраняя дистанцию.' };
    if (s < 45) return { title: 'Вынужденное доверие', desc: 'Совместные дела в Фонтейне сближают их быстрее, чем они готовы признать.' };
    if (s < 70) return { title: 'Взаимное уважение', desc: 'Арлекино ценит стойкость Фурины, а Фурина видит за холодным взглядом опору.' };
    if (s < 90) return { title: 'Глубокая связь', desc: 'Их действия слажены без лишних слов — в бою и в сложных решениях.' };
    return { title: 'Неразрывный союз', desc: 'Высшая степень доверия между Пламенем Дома очага и Водами сцены.' };
  }

  getCombatBonus() {
    const s = this.getScore();
    return {
      atkPct: (s / 100) * 0.16,
      hpPct: (s / 100) * 0.16,
      critPct: (s / 100) * 10
    };
  }

  getUnlockedMemories() {
    const s = this.getScore();
    return [
      { req: 15, title: 'Воспоминание I: Встреча у фонтана', text: 'Первый разговор после погони: Фурина поправила шляпу и впервые не стала спорить с Арлекино о деталях плана.' },
      { req: 35, title: 'Воспоминание II: Чай после репетиции', text: 'Тихий вечер за кулисами. Арлекино принесла крепкий чай, а Фурина поделилась мыслями о том, каково нести ответственность за чужие улыбки.' },
      { req: 60, title: 'Воспоминание III: Под дождём Фонтейна', text: 'Укрывшись под аркой акведука, обе поняли: «Орден Сумерек» боится именно их союза.' },
      { req: 80, title: 'Воспоминание IV: Клятва за пределами сценария', text: 'Никаких ролей и приказов — только два сильных союзника, готовых изменить ход судьбы.' }
    ].map(m => ({ ...m, unlocked: s >= m.req }));
  }
}

/* --------------------------------------------------------------------------
   6. МОДУЛЬ КВЕСТОВ И ДОСТИЖЕНИЙ (QuestManager)
   -------------------------------------------------------------------------- */
class QuestManager {
  constructor(game) {
    this.game = game;
  }

  getProgressValue(key) {
    const st = this.game.state;
    if (key === 'chaptersDone') return st.completedChapters.length;
    if (key === 'mapActions') return st.stats.mapActions;
    if (key === 'battlesWon') return st.stats.battlesWon;
    if (key === 'relationship') return st.relationship;
    if (key === 'bossesDefeated') return st.stats.bossesDefeated;
    return 0;
  }

  isQuestComplete(quest) {
    return this.getProgressValue(quest.progressKey) >= quest.minVal;
  }

  claimQuest(questId) {
    const st = this.game.state;
    if (st.claimedQuests.includes(questId)) return { ok: false, msg: 'Награда уже получена.' };
    const q = RPG_DATA.quests.find(item => item.id === questId);
    if (!q || !this.isQuestComplete(q)) return { ok: false, msg: 'Задание ещё не выполнено.' };

    st.claimedQuests.push(questId);
    if (q.reward.mora) st.mora += q.reward.mora;
    if (q.reward.primos) st.primos += q.reward.primos;
    if (q.reward.items) {
      for (const [itemId, cnt] of Object.entries(q.reward.items)) {
        this.game.inventoryManager.addItem(itemId, cnt);
      }
    }
    this.game.autoSave();
    return { ok: true, msg: `Получена награда за задание «${q.title}»!` };
  }

  claimAchievement(achId) {
    const st = this.game.state;
    if (st.claimedAchievements.includes(achId)) return { ok: false, msg: 'Награда уже получена.' };
    const ach = RPG_DATA.achievements.find(a => a.id === achId);
    if (!ach || !ach.check(st)) return { ok: false, msg: 'Достижение ещё не разблокировано.' };
    st.claimedAchievements.push(achId);
    if (ach.reward.mora) st.mora += ach.reward.mora;
    if (ach.reward.primos) st.primos += ach.reward.primos;
    this.game.autoSave();
    return { ok: true, msg: `Достижение «${ach.title}»: +${ach.reward.primos} Примогемов!` };
  }

  evaluateAll() {
    // Проверяет новые достижения и уведомляет игрока
    const st = this.game.state;
    RPG_DATA.achievements.forEach(ach => {
      if (ach.check(st) && !st.claimedAchievements.includes(ach.id)) {
        // Не спамим тостом каждую секунду, только обновляем интерфейс
      }
    });
  }
}

/* --------------------------------------------------------------------------
   7. МОДУЛЬ СЮЖЕТА (StoryManager)
   -------------------------------------------------------------------------- */
class StoryManager {
  constructor(game) {
    this.game = game;
  }

  getCurrentChapter() {
    const idx = Math.max(0, Math.min(RPG_DATA.chapters.length - 1, this.game.state.currentChapter || 0));
    return RPG_DATA.chapters[idx];
  }

  getCurrentStep() {
    const ch = this.getCurrentChapter();
    const sIdx = Math.max(0, Math.min(ch.steps.length - 1, this.game.state.currentStep || 0));
    return ch.steps[sIdx];
  }

  selectChapter(index) {
    if (index < 0 || index >= RPG_DATA.chapters.length) return;
    if (index > this.game.state.currentChapter && !this.game.state.completedChapters.includes(index - 1)) {
      this.game.toast('Эта глава откроется после прохождения предыдущей.');
      return;
    }
    this.game.state.currentChapter = index;
    this.game.state.currentStep = 0;
    const ch = RPG_DATA.chapters[index];
    if (ch.locationId && !this.game.state.unlockedLocations.includes(ch.locationId)) {
      this.game.state.unlockedLocations.push(ch.locationId);
    }
    this.game.autoSave();
    this.game.uiManager.render();
  }

  chooseOption(choiceIndex) {
    const step = this.getCurrentStep();
    if (!step.choices || !step.choices[choiceIndex]) return;
    const chOpt = step.choices[choiceIndex];
    const st = this.game.state;

    if (chOpt.relDelta) {
      this.game.relationshipManager.changeScore(chOpt.relDelta, 'решение в сюжете');
    }
    if (chOpt.mora) st.mora += chOpt.mora;
    if (chOpt.primos) st.primos += chOpt.primos;

    if (chOpt.isEndingTrigger) {
      this.finishCampaign();
      return;
    }

    st._lastChoiceNarrative = chOpt.nextText || '';
    this.game.autoSave();
    this.game.uiManager.render();
  }

  advanceStep() {
    const ch = this.getCurrentChapter();
    const st = this.game.state;
    st._lastChoiceNarrative = '';

    if (st.currentStep + 1 < ch.steps.length) {
      st.currentStep += 1;
      this.game.autoSave();
      this.game.uiManager.render();
      return;
    }

    // Завершение текущей главы
    if (!st.completedChapters.includes(ch.index)) {
      st.completedChapters.push(ch.index);
    }
    const step = this.getCurrentStep();
    if (step.reward) {
      if (step.reward.mora) st.mora += step.reward.mora;
      if (step.reward.primos) st.primos += step.reward.primos;
      if (step.reward.xp) {
        this.game.characterManager.addXp('arlecchino', step.reward.xp);
        this.game.characterManager.addXp('furina', step.reward.xp);
      }
      if (step.reward.items) {
        for (const [itemId, cnt] of Object.entries(step.reward.items)) {
          this.game.inventoryManager.addItem(itemId, cnt);
        }
      }
    }

    if (ch.index === 8) {
      this.finishCampaign();
      return;
    }

    const nextIdx = Math.min(RPG_DATA.chapters.length - 1, ch.index + 1);
    st.currentChapter = nextIdx;
    st.currentStep = 0;
    const nextCh = RPG_DATA.chapters[nextIdx];
    if (nextCh.locationId && !st.unlockedLocations.includes(nextCh.locationId)) {
      st.unlockedLocations.push(nextCh.locationId);
    }
    this.game.questManager.evaluateAll();
    this.game.autoSave();
    this.game.toast(`📖 Открыта глава: ${nextCh.code} — ${nextCh.title}`);
    this.game.uiManager.render();
  }

  finishCampaign() {
    const st = this.game.state;
    if (!st.completedChapters.includes(8)) {
      st.completedChapters.push(8);
    }
    const rel = this.game.relationshipManager.getScore();
    const questsDone = st.claimedQuests.length;

    let ending = {
      id: 'ending_dawn',
      title: 'Концовка I: Рассвет над Новым Фонтейном',
      subtitle: 'Союз доверия и света',
      text: 'Сплочённость Арлекино и Фурины, а также внимание к жителям и тайнам Тейвата позволили не только остановить «Орден Сумерек», но и открыть новую эпоху взаимопонимания между Фатуи и Фонтейном. На сцене Оперы Эпиклез звучит финальный аккорд, а за кулисами звучит искренний смех двух союзниц.'
    };

    if (rel < 35) {
      ending = {
        id: 'ending_cold_truce',
        title: 'Концовка II: Холодное перемирие',
        subtitle: 'Сдержанный расчёт',
        text: 'Угроза устранена, но между Арлекино и Фуриной сохраняется осторожная дистанция. Каждая возвращается к своим делам, зная, что при необходимости они снова смогут пересечься — но сдержанность остаётся их главной броней.'
      };
    } else if (questsDone < 3) {
      ending = {
        id: 'ending_unfinished_encore',
        title: 'Концовка III: Недописанный бис',
        subtitle: 'Тайны ждут продолжения',
        text: 'Главная буря отступила, а отношения героинь стали крепче, однако в глубинах Фонтейна и за его пределами ещё осталось немало нераскрытых поручений и забытых секретов.'
      };
    }

    st.endingReached = ending;
    this.game.questManager.evaluateAll();
    this.game.autoSave();
    this.game.uiManager.render();
  }
}

/* --------------------------------------------------------------------------
   8. МОДУЛЬ ПОШАГОВОГО БОЯ (BattleManager)
   -------------------------------------------------------------------------- */
class BattleManager {
  constructor(game) {
    this.game = game;
    this.activeBattle = null;
  }

  startBattle(enemyId, fromStoryStep = false) {
    const tpl = RPG_DATA.enemies[enemyId] || RPG_DATA.enemies.mek_warden;
    const arleStats = this.game.characterManager.getComputedStats('arlecchino');
    const furinaStats = this.game.characterManager.getComputedStats('furina');
    const arleLvl = this.game.state.characters.arlecchino.level;
    const furinaLvl = this.game.state.characters.furina.level;
    const avgLvl = Math.max(1, Math.round((arleLvl + furinaLvl) / 2));
    const scale = 1 + (avgLvl - 1) * 0.09;

    const totalPhases = tpl.phases || 1;
    const maxHp = Math.round(tpl.hp * scale);

    this.activeBattle = {
      enemyId: tpl.id,
      enemyName: tpl.name,
      enemyIcon: tpl.icon,
      isBoss: Boolean(tpl.isBoss),
      fromStoryStep,
      phase: 1,
      totalPhases,
      phaseThresholds: totalPhases === 3 ? [0.66, 0.33] : totalPhases === 2 ? [0.5] : [],
      enemyMaxHp: maxHp,
      enemyHp: maxHp,
      enemyAtk: Math.round(tpl.atk * scale),
      enemyDef: Math.round(tpl.def * scale),
      moraReward: Math.round(tpl.moraReward * scale),
      primoReward: tpl.primoReward,
      xpReward: Math.round(tpl.xpReward * scale),
      drops: tpl.drops || [],
      enemyMarkedTurns: 0,
      teamDmgBuffTurns: 0,
      teamCritBuffTurns: 0,
      turnOrder: ['arlecchino', 'furina'],
      activeActorIndex: 0,
      cooldowns: {
        arlecchino: { skill: 0, burst: 0, special: 0 },
        furina: { skill: 0, burst: 0, special: 0 }
      },
      allies: [
        {
          id: 'arlecchino',
          name: 'Арлекино',
          level: arleLvl,
          maxHp: arleStats.hp,
          hp: arleStats.hp,
          atk: arleStats.atk,
          def: arleStats.def,
          critRate: arleStats.critRate,
          critDmg: arleStats.critDmg,
          energy: 35,
          maxEnergy: arleStats.maxEnergy,
          shield: 0,
          defending: false,
          lastAnim: ''
        },
        {
          id: 'furina',
          name: 'Фурина',
          level: furinaLvl,
          maxHp: furinaStats.hp,
          hp: furinaStats.hp,
          atk: furinaStats.atk,
          def: furinaStats.def,
          critRate: furinaStats.critRate,
          critDmg: furinaStats.critDmg,
          energy: 35,
          maxEnergy: furinaStats.maxEnergy,
          shield: 0,
          defending: false,
          lastAnim: ''
        }
      ],
      log: [`Бой начался! Противник: ${tpl.name}${tpl.isBoss ? ` (Фаз: ${totalPhases})` : ''}.`],
      popups: [],
      finished: false,
      victory: false
    };

    this.game.uiManager.setActiveTab('battle');
    this.game.uiManager.render();
  }

  getCurrentActor() {
    const b = this.activeBattle;
    if (!b || b.finished) return null;
    for (let i = 0; i < b.allies.length; i++) {
      const idx = (b.activeActorIndex + i) % b.allies.length;
      if (b.allies[idx].hp > 0) {
        b.activeActorIndex = idx;
        return b.allies[idx];
      }
    }
    return null;
  }

  pushLog(msg) {
    if (!this.activeBattle) return;
    this.activeBattle.log.unshift(msg);
    if (this.activeBattle.log.length > 14) this.activeBattle.log.length = 14;
  }

  addPopup(target, text, color = '#fbbf24', size = '18px') {
    if (!this.activeBattle) return;
    this.activeBattle.popups.push({
      id: Date.now() + Math.random(),
      target,
      text,
      color,
      size
    });
  }

  calcDamage(rawPower, attacker, isAoe = false) {
    const b = this.activeBattle;
    let mult = 1;
    if (attacker.id === 'arlecchino') {
      const passive = RPG_DATA.characters.arlecchino.skills.find(s => s.slot === 'passive');
      if (passive && attacker.hp / attacker.maxHp < 0.6) {
        mult += 0.18;
      }
      if (b.enemyMarkedTurns > 0) mult += 0.15;
    }
    if (b.teamDmgBuffTurns > 0) mult += 0.25;
    if (isAoe) mult *= 0.85;

    const defenseFactor = 100 / (100 + b.enemyDef * 0.65);
    let dmg = rawPower * mult * defenseFactor;

    const critChance = Math.min(95, attacker.critRate + (b.teamCritBuffTurns > 0 ? 15 : 0));
    const isCrit = Math.random() * 100 < critChance;
    if (isCrit) {
      dmg *= 1 + attacker.critDmg / 100;
    }
    return { amount: Math.max(12, Math.round(dmg)), isCrit };
  }

  applyEnemyDamage(amount, isCrit) {
    const b = this.activeBattle;
    b.enemyHp = Math.max(0, b.enemyHp - amount);
    b.enemyHp = Math.max(0, b.enemyHp);
    this.addPopup(
      'enemy',
      `${isCrit ? 'КРИТ! ' : ''}-${amount}`,
      isCrit ? '#f43f5e' : '#fef08a',
      isCrit ? '22px' : '18px'
    );

    // Проверка перехода фаз босса
    if (b.isBoss && b.enemyHp > 0 && b.phase < b.totalPhases) {
      const ratio = b.enemyHp / b.enemyMaxHp;
      const nextThreshold = b.phaseThresholds[b.phase - 1];
      if (nextThreshold !== undefined && ratio <= nextThreshold) {
        b.phase += 1;
        b.enemyAtk = Math.round(b.enemyAtk * 1.18);
        this.pushLog(`⚡ ВНИМАНИЕ! ${b.enemyName} переходит в ФАЗУ ${b.phase}! Атака противника усилена!`);
        this.addPopup('enemy', `ФАЗА ${b.phase}!`, '#38bdf8', '20px');
      }
    }
  }

  performAction(actionType, slot = null) {
    const b = this.activeBattle;
    if (!b || b.finished) return;
    const actor = this.getCurrentActor();
    if (!actor) return;

    actor.defending = false;
    actor.lastAnim = 'hit-shake';
    setTimeout(() => { if (actor) actor.lastAnim = ''; }, 400);

    const charMeta = RPG_DATA.characters[actor.id];
    const skillLvl = (slot && this.game.state.characters[actor.id].skillLevels[slot]) || 1;
    const skillMultBonus = 1 + (skillLvl - 1) * 0.07;

    if (actionType === 'basic') {
      const { amount, isCrit } = this.calcDamage(actor.atk * 1.15 * skillMultBonus, actor, false);
      actor.energy = Math.min(actor.maxEnergy, actor.energy + 20);
      this.applyEnemyDamage(amount, isCrit);
      this.pushLog(`${actor.name} наносит обычную атаку: ${amount} урона${isCrit ? ' (крит!)' : ''}.`);
    } else if (actionType === 'skill') {
      const sk = charMeta.skills.find(s => s.slot === slot);
      if (!sk) return;
      const cd = b.cooldowns[actor.id][slot] || 0;
      if (cd > 0 || actor.energy < sk.energyCost || this.game.state.characters[actor.id].level < sk.unlockLevel) {
        this.game.toast('Навык пока недоступен.');
        return;
      }
      actor.energy = Math.max(0, actor.energy - sk.energyCost);
      b.cooldowns[actor.id][slot] = sk.cooldown;

      if (actor.id === 'arlecchino') {
        if (slot === 'skill') {
          const { amount, isCrit } = this.calcDamage(actor.atk * 1.65 * skillMultBonus, actor, false);
          b.enemyMarkedTurns = 2;
          this.applyEnemyDamage(amount, isCrit);
          this.pushLog(`Арлекино применяет «Приговор пепла»: ${amount} урона и накладывает «Метку расплаты»!`);
        } else if (slot === 'burst') {
          const { amount, isCrit } = this.calcDamage(actor.atk * 1.95 * skillMultBonus, actor, true);
          const heal = Math.round(actor.maxHp * 0.28);
          actor.hp = Math.min(actor.maxHp, actor.hp + heal);
          this.addPopup(actor.id, `+${heal} HP`, '#4ade80', '17px');
          this.applyEnemyDamage(amount, isCrit);
          this.pushLog(`Арлекино проводит «Восход багряной луны»: ${amount} урона и +${heal} HP!`);
        } else if (slot === 'special') {
          const extra = b.enemyHp / b.enemyMaxHp < 0.45 ? 1.5 : 1.0;
          const { amount, isCrit } = this.calcDamage(actor.atk * 2.6 * extra * skillMultBonus, actor, false);
          const shieldVal = Math.round(actor.maxHp * 0.22);
          actor.shield += shieldVal;
          this.applyEnemyDamage(amount, isCrit);
          this.pushLog(`Арлекино обрушивает «Кровавый эдикт Предвестника»: ${amount} урона и щит ${shieldVal} ед.!`);
        }
      } else if (actor.id === 'furina') {
        if (slot === 'skill') {
          const { amount, isCrit } = this.calcDamage(actor.atk * 1.4 * skillMultBonus, actor, false);
          const heal = Math.round(actor.maxHp * 0.18);
          b.allies.forEach(a => {
            if (a.hp > 0) {
              a.hp = Math.min(a.maxHp, a.hp + heal);
              this.addPopup(a.id, `+${heal} HP`, '#4ade80', '16px');
            }
          });
          this.applyEnemyDamage(amount, isCrit);
          this.pushLog(`Фурина призывает «Салон уединения»: ${amount} урона и лечение отряда на ${heal} HP!`);
        } else if (slot === 'burst') {
          const { amount, isCrit } = this.calcDamage(actor.atk * 1.55 * skillMultBonus, actor, true);
          b.teamDmgBuffTurns = 3;
          b.teamCritBuffTurns = 3;
          this.applyEnemyDamage(amount, isCrit);
          this.pushLog(`Фурина устраивает «Да возрадуются люди!»: ${amount} урона и усиление отряда на 3 хода!`);
        } else if (slot === 'special') {
          const { amount, isCrit } = this.calcDamage(actor.atk * 2.15 * skillMultBonus, actor, true);
          const heal = Math.round(actor.maxHp * 0.26);
          b.allies.forEach(a => {
            if (a.hp > 0) {
              a.hp = Math.min(a.maxHp, a.hp + heal);
              this.addPopup(a.id, `+${heal} HP`, '#4ade80', '17px');
            }
          });
          this.applyEnemyDamage(amount, isCrit);
          this.pushLog(`Фурина исполняет «Апофеоз Лазурного Занавеса»: ${amount} урона и +${heal} HP отряду!`);
        }
      }
    } else if (actionType === 'defend') {
      actor.defending = true;
      actor.energy = Math.min(actor.maxEnergy, actor.energy + 15);
      this.pushLog(`${actor.name} занимает оборонительную стойку (снижение получаемого урона и +15 энергии).`);
    } else if (actionType === 'item') {
      const res = this.game.inventoryManager.useConsumable('food_macaron', actor.id);
      if (!res.ok) {
        const res2 = this.game.inventoryManager.useConsumable('potion_vitality', actor.id);
        if (!res2.ok) {
          this.game.toast('Нет расходников лечения в инвентаре.');
          return;
        }
      }
      this.pushLog(`${actor.name} использует предмет лечения.`);
    } else if (actionType === 'flee') {
      if (b.isBoss) {
        this.game.toast('Нельзя сбежать из боя с боссом!');
        return;
      }
      this.pushLog('Отряд успешно отступил из боя.');
      this.activeBattle = null;
      this.game.uiManager.setActiveTab('map');
      this.game.uiManager.render();
      return;
    }

    if (b.enemyHp <= 0) {
      this.handleVictory();
      return;
    }

    // Передаём ход следующему союзнику или врагу
    b.activeActorIndex = (b.activeActorIndex + 1) % b.allies.length;
    if (b.activeActorIndex === 0) {
      this.enemyTurn();
    } else {
      this.game.uiManager.render();
    }
  }

  enemyTurn() {
    const b = this.activeBattle;
    if (!b || b.finished) return;

    // Тикают перезарядки и эффекты конца раунда
    ['arlecchino', 'furina'].forEach(cid => {
      for (const k of Object.keys(b.cooldowns[cid])) {
        if (b.cooldowns[cid][k] > 0) b.cooldowns[cid][k] -= 1;
      }
    });
    if (b.enemyMarkedTurns > 0) b.enemyMarkedTurns -= 1;
    if (b.teamDmgBuffTurns > 0) b.teamDmgBuffTurns -= 1;
    if (b.teamCritBuffTurns > 0) b.teamCritBuffTurns -= 1;

    // Пассивная способность Фурины: +6 энергии и +12% защиты
    const furinaAlly = b.allies.find(a => a.id === 'furina');
    if (furinaAlly && furinaAlly.hp > 0) {
      furinaAlly.energy = Math.min(furinaAlly.maxEnergy, furinaAlly.energy + 6);
    }

    const aliveAllies = b.allies.filter(a => a.hp > 0);
    if (aliveAllies.length === 0) {
      this.handleDefeat();
      return;
    }

    const target = aliveAllies[Math.floor(Math.random() * aliveAllies.length)];
    const phaseMult = 1 + (b.phase - 1) * 0.22;
    const defMit = 100 / (100 + target.def * 0.75 + (furinaAlly && furinaAlly.hp > 0 ? 18 : 0));
    const guardMult = target.defending ? 0.35 : 1.0;
    let dmg = Math.max(8, Math.round(b.enemyAtk * phaseMult * defMit * guardMult));

    if (target.shield > 0) {
      const absorbed = Math.min(target.shield, dmg);
      target.shield -= absorbed;
      dmg -= absorbed;
    }
    target.hp = Math.max(0, target.hp - dmg);
    target.lastAnim = 'hit-shake';
    setTimeout(() => { if (target) target.lastAnim = ''; }, 400);

    this.addPopup(target.id, `-${dmg}`, '#fb7185', '18px');
    this.pushLog(`${b.enemyName} атакует ${target.name} на ${dmg} ед. урона.`);

    if (b.allies.every(a => a.hp <= 0)) {
      this.handleDefeat();
      return;
    }
    this.game.uiManager.render();
  }

  handleVictory() {
    const b = this.activeBattle;
    b.finished = true;
    b.victory = true;
    const st = this.game.state;
    st.stats.battlesWon += 1;
    if (b.isBoss) st.stats.bossesDefeated += 1;

    st.mora += b.moraReward;
    st.primos += b.primoReward;
    this.game.characterManager.addXp('arlecchino', b.xpReward);
    this.game.characterManager.addXp('furina', b.xpReward);

    const droppedNames = [];
    b.drops.forEach(itemId => {
      if (this.game.isBoss || Math.random() < 0.75) {
        this.game.inventoryManager.addItem(itemId, 1);
        if (RPG_DATA.items[itemId]) droppedNames.push(RPG_DATA.items[itemId].name);
      }
    });
    b.lastDropSummary = droppedNames.length ? droppedNames.join(', ') : 'Материалы не выпали';

    this.game.questManager.evaluateAll();
    this.game.autoSave();
    this.game.uiManager.render();
  }

  handleDefeat() {
    const b = this.activeBattle;
    b.finished = true;
    b.victory = false;
    this.pushLog('Отряд пал... Но вы можете перегруппироваться и повторить бой.');
    this.game.uiManager.render();
  }

  finishAndLeaveBattle() {
    const wasStory = this.activeBattle && this.activeBattle.fromStoryStep && this.activeBattle.victory;
    this.activeBattle = null;
    if (wasStory) {
      this.game.uiManager.setActiveTab('story');
      this.game.storyManager.advanceStep();
      return;
    }
    this.game.uiManager.setActiveTab('map');
    this.game.uiManager.render();
  }
}

/* --------------------------------------------------------------------------
   9. МОДУЛЬ ИНТЕРФЕЙСА (UIManager)
   -------------------------------------------------------------------------- */
class UIManager {
  constructor(game) {
    this.game = game;
    this.activeScreen = 'menu'; // 'menu' | 'play'
    this.activeTab = 'story';
    this.selectedChar = 'arlecchino';
    this.questFilter = 'all';
    this.invFilter = 'all';
    this.selectedGearToEquip = null;

    this.rootEl = document.getElementById('rpg-root');
    this.topbarEl = document.getElementById('rpg-topbar');
    this.navEl = document.getElementById('rpg-nav');
    this.mainEl = document.getElementById('rpg-main');
    this.currenciesEl = document.getElementById('rpg-currencies');
    this.chapterPillEl = document.getElementById('rpg-chapter-pill');
    this.returnBtn = document.getElementById('return-to-menu-btn');

    this.bindEvents();
  }

  bindEvents() {
    document.getElementById('rpg-btn-mainmenu').addEventListener('click', () => {
      this.showMainMenu();
    });

    this.returnBtn.addEventListener('click', () => {
      this.game.switchToMainMenuFromAnimation();
    });

    this.navEl.querySelectorAll('.rpg-tab').forEach(btn => {
      btn.addEventListener('click', () => {
        this.setActiveTab(btn.dataset.tab);
        this.render();
      });
    });
  }

  setActiveTab(tab) {
    this.activeTab = tab;
    this.navEl.querySelectorAll('.rpg-tab').forEach(b => {
      b.classList.toggle('active', b.dataset.tab === tab);
    });
  }

  showMainMenu() {
    this.activeScreen = 'menu';
    this.rootEl.classList.remove('hidden-mode');
    this.returnBtn.classList.remove('visible');
    this.topbarEl.classList.add('hidden-bar');
    this.navEl.classList.add('hidden-bar');
    this.render();
  }

  showGamePlay(tab = null) {
    this.activeScreen = 'play';
    this.rootEl.classList.remove('hidden-mode');
    this.returnBtn.classList.remove('visible');
    this.topbarEl.classList.remove('hidden-bar');
    this.navEl.classList.remove('hidden-bar');
    if (tab) this.setActiveTab(tab);
    this.render();
  }

  hideRpgForAnimation() {
    this.rootEl.classList.add('hidden-mode');
    this.returnBtn.classList.add('visible');
  }

  render() {
    if (this.rootEl.classList.contains('hidden-mode')) return;
    const st = this.game.state;
    const ch = this.game.storyManager.getCurrentChapter();

    this.chapterPillEl.textContent = `${ch.code}: ${ch.title}`;
    this.currenciesEl.innerHTML = `
      <span class="f-badge" style="color:#fbbf24">🪙 Мора: ${st.mora.toLocaleString('ru-RU')}</span>
      <span class="f-badge" style="color:#7dd3fc">✦ Примогемы: ${st.primos}</span>
      <span class="f-badge" style="color:#fda4af">💞 Отношения: ${this.game.relationshipManager.getScore()}/100</span>
    `;

    if (this.activeScreen === 'menu') {
      this.mainEl.innerHTML = this.renderMainMenu();
      this.bindMainMenuEvents();
      return;
    }

    switch (this.activeTab) {
      case 'story':
        this.mainEl.innerHTML = this.renderStoryTab();
        this.bindStoryEvents();
        break;
      case 'battle':
        this.mainEl.innerHTML = this.renderBattleTab();
        this.bindBattleEvents();
        break;
      case 'characters':
        this.mainEl.innerHTML = this.renderCharactersTab();
        this.bindCharactersEvents();
        break;
      case 'skills':
        this.mainEl.innerHTML = this.renderSkillsTab();
        this.bindSkillsEvents();
        break;
      case 'quests':
        this.mainEl.innerHTML = this.renderQuestsTab();
        this.bindQuestsEvents();
        break;
      case 'map':
        this.mainEl.innerHTML = this.renderMapTab();
        this.bindMapEvents();
        break;
      case 'inventory':
        this.mainEl.innerHTML = this.renderInventoryTab();
        this.bindInventoryEvents();
        break;
      case 'shop':
        this.mainEl.innerHTML = this.renderShopTab();
        this.bindShopEvents();
        break;
      case 'relationships':
        this.mainEl.innerHTML = this.renderRelationshipsTab();
        break;
      case 'achievements':
        this.mainEl.innerHTML = this.renderAchievementsTab();
        this.bindAchievementsEvents();
        break;
      case 'save':
        this.mainEl.innerHTML = this.renderSaveTab();
        this.bindSaveEvents();
        break;
      default:
        this.mainEl.innerHTML = this.renderStoryTab();
        this.bindStoryEvents();
    }
  }

  /* --- Главное меню --- */
  renderMainMenu() {
    const hasSave = this.game.saveManager.hasSave();
    const st = this.game.state;
    const ch = this.game.storyManager.getCurrentChapter();
    return `
      <div class="rpg-anim" style="max-width:980px;margin:0 auto;display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:18px;align-items:start">
        <section class="f-glass f-gold-border" style="padding:26px">
          <div style="font-size:12px;font-weight:700;letter-spacing:.12em;text-transform:uppercase;color:#7dd3fc;margin-bottom:6px">
            ТЕЙВАТ · ФОНТЕЙН И ДАЛЕЕ
          </div>
          <h1 class="f-title" style="margin:0 0 10px;font-size:clamp(24px,3.6vw,34px);color:#fff;line-height:1.18">
            Арлекино и Фурина
          </h1>
          <p style="margin:0 0 20px;color:#bae6fd;line-height:1.6;font-size:14.5px">
            Сюжетная RPG с 8 главами и прологом, пошаговыми многофазными боями, системой отношений (0–100), прокачкой до 90 уровня, заданиями, инвентарём, картой мира и сохранением в браузере — рядом с сохранённой анимацией погони.
          </p>

          <div style="display:flex;flex-direction:column;gap:11px">
            <button id="mm-new-adventure" class="f-btn-gold" type="button" style="font-size:15px;padding:13px 18px">
              ⚔️ Начать приключение
            </button>
            <button id="mm-continue" class="f-btn" type="button" ${!hasSave ? 'disabled' : ''}>
              ▶ Продолжить игру ${hasSave ? `(${ch.code})` : '(нет сохранения)'}
            </button>
            <button id="mm-animation" class="f-btn" type="button" style="border-color:rgba(251,113,133,.55);background:linear-gradient(135deg,rgba(190,24,93,.45),rgba(30,64,175,.65))">
              🎬 Анимация (Погоня в Фонтейне)
            </button>
            <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-top:4px">
              <button id="mm-chars" class="f-btn" type="button" style="padding:9px 10px;font-size:12.5px">👥 Персонажи</button>
              <button id="mm-settings" class="f-btn" type="button" style="padding:9px 10px;font-size:12.5px">⚙️ Настройки</button>
              <button id="mm-about" class="f-btn" type="button" style="padding:9px 10px;font-size:12.5px">ℹ️ Об игре</button>
            </div>
          </div>
        </section>

        <section id="mm-side-panel" class="f-glass" style="padding:22px">
          <h2 class="f-title" style="margin:0 0 12px;font-size:18px;color:#fbbf24">Состояние хроник</h2>
          <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:16px">
            <div style="padding:12px;border-radius:14px;background:rgba(15,40,76,.75);border:1px solid rgba(125,211,252,.2)">
              <div style="font-size:11.5px;color:#93c5fd">Арлекино</div>
              <div style="font-size:18px;font-weight:800;color:#fda4af">Ур. ${st.characters.arlecchino.level}</div>
            </div>
            <div style="padding:12px;border-radius:14px;background:rgba(15,40,76,.75);border:1px solid rgba(125,211,252,.2)">
              <div style="font-size:11.5px;color:#93c5fd">Фурина</div>
              <div style="font-size:18px;font-weight:800;color:#7dd3fc">Ур. ${st.characters.furina.level}</div>
            </div>
            <div style="padding:12px;border-radius:14px;background:rgba(15,40,76,.75);border:1px solid rgba(125,211,252,.2)">
              <div style="font-size:11.5px;color:#93c5fd">Пройдено глав</div>
              <div style="font-size:18px;font-weight:800;color:#fbbf24">${st.completedChapters.length} / 9</div>
            </div>
            <div style="padding:12px;border-radius:14px;background:rgba(15,40,76,.75);border:1px solid rgba(125,211,252,.2)">
              <div style="font-size:11.5px;color:#93c5fd">Отношения</div>
              <div style="font-size:18px;font-weight:800;color:#f9a8d4">${this.game.relationshipManager.getScore()} / 100</div>
            </div>
          </div>

          <div style="padding:14px;border-radius:14px;background:rgba(7,20,42,.7);border:1px solid rgba(125,211,252,.18);font-size:13.5px;line-height:1.55;color:#cbd5e1">
            <strong style="color:#7dd3fc">Текущая глава:</strong> ${ch.code} — ${ch.title}<br>
            <strong style="color:#fbbf24">Статус отношений:</strong> ${this.game.relationshipManager.getTier().title}
          </div>
        </section>
      </div>
    `;
  }

  bindMainMenuEvents() {
    document.getElementById('mm-new-adventure').addEventListener('click', () => {
      this.game.startNewAdventure();
    });
    const contBtn = document.getElementById('mm-continue');
    if (contBtn) {
      contBtn.addEventListener('click', () => {
        this.game.continueAdventure();
      });
    }
    document.getElementById('mm-animation').addEventListener('click', () => {
      this.game.switchToAnimation();
    });
    document.getElementById('mm-chars').addEventListener('click', () => {
      document.getElementById('mm-side-panel').innerHTML = `
        <h3 class="f-title" style="margin:0 0 12px;font-size:18px;color:#fbbf24">Главные героини</h3>
        <div style="display:flex;flex-direction:column;gap:12px">
          ${['arlecchino', 'furina'].map(id => {
            const m = RPG_DATA.characters[id];
            const st = this.game.characterManager.getComputedStats(id);
            return `<div style="padding:12px;border-radius:14px;background:rgba(15,40,76,.75);border:1px solid rgba(125,211,252,.22)">
              <div style="font-weight:800;font-size:15px;color:${m.accent}">${m.avatarEmoji} ${m.name} — ${m.element}</div>
              <div style="font-size:12.5px;color:#cbd5e1;margin:4px 0 8px">${m.bio}</div>
              <div style="font-size:12px;color:#7dd3fc">HP: ${st.hp} · АТК: ${st.atk} · ЗАЩ: ${st.def} · Крит: ${st.critRate}% / ${st.critDmg}%</div>
            </div>`;
          }).join('')}
        </div>
      `;
    });
    document.getElementById('mm-settings').addEventListener('click', () => {
      const hints = this.game.state.settings.hintsEnabled;
      document.getElementById('mm-side-panel').innerHTML = `
        <h3 class="f-title" style="margin:0 0 12px;font-size:18px;color:#fbbf24">Настройки</h3>
        <label style="display:flex;align-items:center;gap:10px;font-size:14px;margin-bottom:14px;cursor:pointer">
          <input id="mm-opt-hints" type="checkbox" ${hints ? 'checked' : ''} style="width:18px;height:18px;accent-color:#38bdf8">
          Показывать подсказки о влиянии выборов на отношения
        </label>
        <button id="mm-opt-save" class="f-btn" type="button">Сохранить настройки</button>
      `;
      document.getElementById('mm-opt-save').addEventListener('click', () => {
        this.game.state.settings.hintsEnabled = document.getElementById('mm-opt-hints').checked;
        this.game.autoSave();
        this.game.toast('Настройки сохранены.');
      });
    });
    document.getElementById('mm-about').addEventListener('click', () => {
      document.getElementById('mm-side-panel').innerHTML = `
        <h3 class="f-title" style="margin:0 0 12px;font-size:18px;color:#fbbf24">Об игре</h3>
        <p style="margin:0 0 10px;font-size:13.5px;line-height:1.6;color:#e0f2fe">
          Проект объединяет оригинальную Canvas-анимацию погони Арлекино и Фурины в Фонтейне и самостоятельную браузерную сюжетную RPG.
        </p>
        <p style="margin:0;font-size:13px;line-height:1.55;color:#93c5fd">
          Весь прогресс (уровни до 90, навыки, экипировка, квесты, отношения 0–100, открытые главы и локации) сохраняется локально в <code>localStorage</code>.
        </p>
      `;
    });
  }

  /* --- Вкладка Сюжет --- */
  renderStoryTab() {
    const st = this.game.state;
    const ch = this.game.storyManager.getCurrentChapter();
    const step = this.game.storyManager.getCurrentStep();
    const isLastStep = st.currentStep >= ch.steps.length - 1;

    if (st.endingReached && ch.index === 8) {
      return `
        <div class="rpg-anim f-glass f-gold-border" style="max-width:860px;margin:0 auto;padding:26px">
          <div style="font-size:12px;font-weight:800;color:#fbbf24;text-transform:uppercase;letter-spacing:.1em">ФИНАЛЬНЫЙ ЭПИЛОГ</div>
          <h2 class="f-title" style="margin:8px 0 6px;font-size:24px;color:#fff">${st.endingReached.title}</h2>
          <div style="font-size:13.5px;color:#7dd3fc;margin-bottom:16px">${st.endingReached.subtitle} · Отношения: ${this.game.relationshipManager.getScore()}/100</div>
          <p style="margin:0 0 22px;font-size:15px;line-height:1.7;color:#e2e8f0">${st.endingReached.text}</p>
          <div style="display:flex;gap:12px;flex-wrap:wrap">
            <button id="story-replay-chapters" class="f-btn" type="button">Выбрать главу для перепрохождения</button>
            <button id="story-to-map" class="f-btn-gold" type="button">Исследовать мир (Карта)</button>
          </div>
        </div>
      `;
    }

    return `
      <div class="rpg-anim" style="max-width:1080px;margin:0 auto;display:grid;grid-template-columns:minmax(220px,280px) 1fr;gap:16px">
        <aside class="f-glass rpg-scroll" style="padding:14px;max-height:74vh;overflow-y:auto">
          <div class="f-title" style="font-size:14px;font-weight:800;color:#fbbf24;margin-bottom:10px">Главы кампании</div>
          <div style="display:flex;flex-direction:column;gap:6px">
            ${RPG_DATA.chapters.map(c => {
              const unlocked = c.index <= st.currentChapter || st.completedChapters.includes(c.index - 1) || st.completedChapters.includes(c.index);
              const done = st.completedChapters.includes(c.index);
              const active = c.index === ch.index;
              return `
                <button class="story-ch-btn f-btn" data-ch="${c.index}" type="button" ${!unlocked ? 'disabled' : ''}
                  style="justify-content:flex-start;text-align:left;padding:9px 11px;font-size:12.5px;${active ? 'border-color:#fbbf24;background:rgba(2,132,199,.45)' : ''}">
                  <span>${done ? '✅' : unlocked ? '🔹' : '🔒'} ${c.code}: ${c.title}</span>
                </button>
              `;
            }).join('')}
          </div>
        </aside>

        <section class="f-glass f-gold-border" style="padding:22px;display:flex;flex-direction:column;gap:16px">
          <div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:8px;border-bottom:1px solid rgba(125,211,252,.2);padding-bottom:12px">
            <div>
              <div style="font-size:12px;color:#7dd3fc;font-weight:700">${ch.code} · Сцена ${st.currentStep + 1} из ${ch.steps.length}</div>
              <h2 class="f-title" style="margin:2px 0 0;font-size:21px;color:#fff">${ch.title}</h2>
            </div>
            <span class="f-badge" style="color:#fbbf24">Локация: ${RPG_DATA.locations.find(l => l.id === ch.locationId)?.name || 'Фонтейн'}</span>
          </div>

          <div style="padding:16px;border-radius:16px;background:rgba(7,22,46,.72);border:1px solid rgba(125,211,252,.2)">
            <div style="font-weight:800;font-size:14px;color:${step.speaker === 'Арлекино' ? '#fda4af' : '#7dd3fc'};margin-bottom:6px">
              ${step.speaker} <span style="font-weight:500;font-size:12px;color:#94a3b8">(${step.role})</span>
            </div>
            <p style="margin:0;font-size:15px;line-height:1.68;color:#f1f5f9">${step.text}</p>
            ${st._lastChoiceNarrative ? `
              <div style="margin-top:12px;padding-top:12px;border-top:1px dashed rgba(251,191,36,.35);color:#fde68a;font-size:14px;line-height:1.6">
                ${st._lastChoiceNarrative}
              </div>
            ` : ''}
          </div>

          ${step.choices && step.choices.length ? `
            <div style="display:flex;flex-direction:column;gap:9px">
              <div style="font-size:12.5px;font-weight:700;color:#fbbf24">Выберите реплику и действие:</div>
              ${step.choices.map((c, idx) => `
                <button class="story-choice-btn f-btn" data-cidx="${idx}" type="button" style="justify-content:flex-start;text-align:left;padding:12px 14px">
                  💬 ${c.label}
                </button>
              `).join('')}
            </div>
          ` : ''}

          <div style="display:flex;flex-wrap:wrap;gap:10px;margin-top:auto;padding-top:6px">
            ${step.enemyId ? `
              <button id="story-fight-btn" class="f-btn-crimson" type="button">
                ⚔️ Вступить в бой (${RPG_DATA.enemies[step.enemyId]?.name || 'Противник'})
              </button>
            ` : ''}
            <button id="story-next-btn" class="f-btn-gold" type="button">
              ${isLastStep && ch.index === 8 ? 'Завершить историю' : isLastStep ? 'Завершить главу и получить награду →' : 'Продолжить сцену →'}
            </button>
          </div>
        </section>
      </div>
    `;
  }

  bindStoryEvents() {
    this.mainEl.querySelectorAll('.story-ch-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        this.game.storyManager.selectChapter(Number(btn.dataset.ch));
      });
    });
    this.mainEl.querySelectorAll('.story-choice-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        this.game.storyManager.chooseOption(Number(btn.dataset.cidx));
      });
    });
    const fightBtn = document.getElementById('story-fight-btn');
    if (fightBtn) {
      fightBtn.addEventListener('click', () => {
        const step = this.game.storyManager.getCurrentStep();
        if (step.enemyId) {
          this.game.battleManager.startBattle(step.enemyId, true);
        }
      });
    }
    const nextBtn = document.getElementById('story-next-btn');
    if (nextBtn) {
      nextBtn.addEventListener('click', () => {
        this.game.storyManager.advanceStep();
      });
    }
    const replayBtn = document.getElementById('story-replay-chapters');
    if (replayBtn) {
      replayBtn.addEventListener('click', () => {
        this.game.state.endingReached = null;
        this.game.state.currentChapter = 0;
        this.game.state.currentStep = 0;
        this.game.autoSave();
        this.render();
      });
    }
    const toMapBtn = document.getElementById('story-to-map');
    if (toMapBtn) {
      toMapBtn.addEventListener('click', () => {
        this.setActiveTab('map');
        this.render();
      });
    }
  }

  /* --- Вкладка Пошагового боя --- */
  renderBattleTab() {
    const b = this.game.battleManager.activeBattle;
    if (!b) {
      return `
        <div class="rpg-anim f-glass" style="max-width:720px;margin:0 auto;padding:24px;text-align:center">
          <h2 class="f-title" style="margin:0 0 10px;color:#fbbf24">Боевая арена Фонтейна</h2>
          <p style="margin:0 0 18px;color:#cbd5e1">Сейчас активного боя нет. Выберите противника на карте или начните тренировочный бой.</p>
          <div style="display:flex;justify-content:center;gap:12px;flex-wrap:wrap">
            <button id="battle-quick-normal" class="f-btn" type="button">⚔️ Бой: Страж Волн</button>
            <button id="battle-quick-boss" class="f-btn-gold" type="button">👑 Босс (2 фазы): Колосс Суда</button>
          </div>
        </div>
      `;
    }

    const actor = this.game.battleManager.getCurrentActor();
    const enemyHpPct = Math.max(0, Math.min(100, (b.enemyHp / b.enemyMaxHp) * 100));
    const enemyPopups = b.popups.filter(p => p.target === 'enemy');
    const popupsHtml = (list) => list.map(p => `<div class="dmg-popup" style="color:${p.color};font-size:${p.size}">${p.text}</div>`).join('');

    // Очищаем всплывающие числа после рендера
    setTimeout(() => { if (this.game.battleManager.activeBattle) this.game.battleManager.activeBattle.popups = []; }, 60);

    return `
      <div class="rpg-anim" style="max-width:1040px;margin:0 auto;display:flex;flex-direction:column;gap:16px">
        <div class="f-glass f-gold-border" style="padding:20px;position:relative">
          <div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:8px;margin-bottom:14px">
            <div>
              <span class="f-badge" style="color:#fda4af">${b.isBoss ? `БОСС · ФАЗА ${b.phase}/${b.totalPhases}` : 'ПРОТИВНИК'}</span>
              <h2 class="f-title" style="margin:6px 0 0;font-size:20px;color:#fff">${b.enemyIcon} ${b.enemyName}</h2>
            </div>
            <div style="font-size:13px;font-weight:700;color:#7dd3fc">
              ${b.enemyMarkedTurns > 0 ? `🎯 Метка расплаты (${b.enemyMarkedTurns}х) · ` : ''}
              ${b.teamDmgBuffTurns > 0 ? `✨ Овации +25% АТК (${b.teamDmgBuffTurns}х)` : ''}
            </div>
          </div>

          <div style="position:relative;margin-bottom:18px">
            ${popupsHtml(enemyPopups)}
            <div style="display:flex;justify-content:space-between;font-size:13px;font-weight:700;margin-bottom:6px">
              <span>HP противника</span>
              <span>${b.enemyHp} / ${b.enemyMaxHp}</span>
            </div>
            <div style="height:14px;border-radius:999px;background:rgba(15,23,42,.85);overflow:hidden;border:1px solid rgba(251,113,133,.35)">
              <div style="width:${enemyHpPct}%;height:100%;background:linear-gradient(90deg,#e11d48,#fb7185);transition:width .25s ease"></div>
            </div>
          </div>

          <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:14px">
            ${b.allies.map(a => {
              const hpPct = Math.max(0, Math.min(100, (a.hp / a.maxHp) * 100));
              const enPct = Math.max(0, Math.min(100, (a.energy / a.maxEnergy) * 100));
              const isTurn = actor && actor.id === a.id && !b.finished;
              const aPopups = b.popups.filter(p => p.target === a.id);
              return `
                <div class="${a.lastAnim}" style="position:relative;padding:14px;border-radius:16px;background:rgba(12,33,64,.82);border:1.5px solid ${isTurn ? '#fbbf24' : 'rgba(125,211,252,.22)'}">
                  ${popupsHtml(aPopups)}
                  <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px">
                    <strong style="font-size:15px;color:${a.id === 'arlecchino' ? '#fda4af' : '#7dd3fc'}">${a.name} <span style="font-size:12px;color:#cbd5e1">Ур. ${a.level}</span></strong>
                    ${isTurn ? '<span class="f-badge" style="padding:2px 8px;font-size:11px;color:#fbbf24">ХОД</span>' : ''}
                    ${a.shield > 0 ? `<span class="f-badge" style="padding:2px 8px;font-size:11px;color:#fde68a">🛡️ Щит ${a.shield}</span>` : ''}
                  </div>
                  <div style="font-size:12px;margin-bottom:4px">HP: ${a.hp} / ${a.maxHp}</div>
                  <div style="height:10px;border-radius:999px;background:rgba(2,6,23,.8);overflow:hidden;margin-bottom:8px">
                    <div style="width:${hpPct}%;height:100%;background:linear-gradient(90deg,#10b981,#4ade80);transition:width .25s ease"></div>
                  </div>
                  <div style="font-size:11.5px;color:#93c5fd;margin-bottom:3px">Энергия: ${a.energy} / ${a.maxEnergy}</div>
                  <div style="height:7px;border-radius:999px;background:rgba(2,6,23,.8);overflow:hidden">
                    <div style="width:${enPct}%;height:100%;background:linear-gradient(90deg,#0284c7,#38bdf8);transition:width .25s ease"></div>
                  </div>
                </div>
              `;
            }).join('')}
          </div>
        </div>

        ${b.finished ? `
          <div class="f-glass f-gold-border" style="padding:22px;text-align:center">
            <h3 class="f-title" style="margin:0 0 8px;font-size:22px;color:${b.victory ? '#fbbf24' : '#fda4af'}">
              ${b.victory ? '🎉 Победа!' : '💔 Поражение'}
            </h3>
            ${b.victory ? `
              <p style="margin:0 0 16px;font-size:14px;color:#e2e8f0">
                Награды: <strong>+${b.xpReward} XP</strong> обоим героям · <strong>+${b.moraReward} Моры</strong> · <strong>+${b.primoReward} Примогемов</strong><br>
                Трофеи: ${b.lastDropSummary}
              </p>
            ` : `
              <p style="margin:0 0 16px;font-size:14px;color:#cbd5e1">Улучшите уровни, снаряжение или используйте зелья перед повторной попыткой.</p>
            `}
            <button id="battle-finish-btn" class="f-btn-gold" type="button">Продолжить</button>
          </div>
        ` : actor ? `
          <div class="f-glass" style="padding:18px">
            <div style="font-size:13.5px;font-weight:800;color:#fbbf24;margin-bottom:10px">
              Выберите действие для ${actor.name}:
            </div>
            <div style="display:flex;flex-wrap:wrap;gap:9px;margin-bottom:12px">
              <button class="b-act-btn f-btn" data-act="basic" type="button">🗡️ Обычная атака</button>
              ${['skill', 'burst', 'special'].map(slot => {
                const sk = RPG_DATA.characters[actor.id].skills.find(s => s.slot === slot);
                const locked = this.game.state.characters[actor.id].level < sk.unlockLevel;
                const cd = b.cooldowns[actor.id][slot] || 0;
                const noEn = actor.energy < sk.energyCost;
                return `
                  <button class="b-act-btn f-btn" data-act="skill" data-slot="${slot}" type="button" ${locked || cd > 0 || noEn ? 'disabled' : ''}>
                    ${sk.icon} ${sk.name.split(':')[0]} (${sk.energyCost}⚡${cd > 0 ? `, КД ${cd}` : ''}${locked ? `, Ур.${sk.unlockLevel}` : ''})
                  </button>
                `;
              }).join('')}
              <button class="b-act-btn f-btn" data-act="item" type="button">🧪 Предметы (Лечение)</button>
              <button class="b-act-btn f-btn" data-act="defend" type="button">🛡️ Защита</button>
              <button class="b-act-btn f-btn-crimson" data-act="flee" type="button">🏃 Побег</button>
            </div>
            <div class="rpg-scroll" style="max-height:130px;overflow-y:auto;padding:10px;border-radius:12px;background:rgba(5,15,32,.75);font-size:12.5px;line-height:1.5;color:#cbd5e1">
              ${b.log.map(line => `<div>• ${line}</div>`).join('')}
            </div>
          </div>
        ` : ''}
      </div>
    `;
  }

  bindBattleEvents() {
    const qNorm = document.getElementById('battle-quick-normal');
    if (qNorm) qNorm.addEventListener('click', () => this.game.battleManager.startBattle('mek_warden', false));
    const qBoss = document.getElementById('battle-quick-boss');
    if (qBoss) qBoss.addEventListener('click', () => this.game.battleManager.startBattle('boss_archon_construct', false));

    this.mainEl.querySelectorAll('.b-act-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        this.game.battleManager.performAction(btn.dataset.act, btn.dataset.slot || null);
      });
    });

    const finBtn = document.getElementById('battle-finish-btn');
    if (finBtn) {
      finBtn.addEventListener('click', () => {
        this.game.battleManager.finishAndLeaveBattle();
      });
    }
  }

  /* --- Вкладка Персонажи и Прокачка --- */
  renderCharactersTab() {
    const cid = this.selectedChar;
    const meta = RPG_DATA.characters[cid];
    const cState = this.game.state.characters[cid];
    const stats = this.game.characterManager.getComputedStats(cid);
    const neededXp = this.game.characterManager.xpNeededForLevel(cState.level);
    const xpPct = cState.level >= 90 ? 100 : Math.min(100, Math.round((cState.xp / neededXp) * 100));
    const ascStage = RPG_DATA.ascensionStages[cState.ascension] || RPG_DATA.ascensionStages[0];
    const nextAsc = RPG_DATA.ascensionStages[cState.ascension + 1];

    const wpnName = RPG_DATA.items[cState.equipped.weapon]?.name || 'Нет';
    const artName = RPG_DATA.items[cState.equipped.artifact]?.name || 'Нет';

    return `
      <div class="rpg-anim" style="max-width:1040px;margin:0 auto;display:flex;flex-direction:column;gap:16px">
        <div style="display:flex;gap:10px;flex-wrap:wrap">
          ${['arlecchino', 'furina'].map(id => {
            const m = RPG_DATA.characters[id];
            const active = id === cid;
            return `<button class="char-pick-btn ${active ? 'f-btn-gold' : 'f-btn'}" data-cid="${id}" type="button">${m.avatarEmoji} ${m.name} (Ур. ${this.game.state.characters[id].level})</button>`;
          }).join('')}
        </div>

        <div class="f-glass f-gold-border" style="padding:22px;display:grid;grid-template-columns:repeat(auto-fit,minmax(290px,1fr));gap:20px">
          <div>
            <div style="font-size:12px;color:#7dd3fc;font-weight:700">${meta.title} · ${meta.element}</div>
            <h2 class="f-title" style="margin:4px 0 6px;font-size:24px;color:${meta.accent}">${meta.avatarEmoji} ${meta.name}</h2>
            <p style="margin:0 0 14px;font-size:13.5px;line-height:1.55;color:#cbd5e1">${meta.bio}</p>

            <div style="padding:12px;border-radius:14px;background:rgba(8,22,46,.72);margin-bottom:14px">
              <div style="display:flex;justify-content:space-between;font-size:13px;font-weight:700;margin-bottom:6px">
                <span>Уровень ${cState.level} / 90</span>
                <span>${cState.level >= 90 ? 'МАКС.' : `${cState.xp} / ${neededXp} XP`}</span>
              </div>
              <div style="height:10px;border-radius:999px;background:rgba(2,6,23,.8);overflow:hidden;margin-bottom:10px">
                <div style="width:${xpPct}%;height:100%;background:linear-gradient(90deg,#38bdf8,#fbbf24)"></div>
              </div>
              <div style="display:flex;gap:8px;flex-wrap:wrap">
                <button id="char-use-xp" class="f-btn" type="button" ${this.game.inventoryManager.getCount('mat_exp_crystal') <= 0 || cState.level >= 90 ? 'disabled' : ''}>
                  💎 Кристалл опыта (+250 XP, в наличии: ${this.game.inventoryManager.getCount('mat_exp_crystal')})
                </button>
              </div>
            </div>

            <div style="padding:12px;border-radius:14px;background:rgba(8,22,46,.72);font-size:13px">
              <div style="font-weight:700;color:#fbbf24;margin-bottom:4px">Ранг развития: ${ascStage.name}</div>
              ${nextAsc ? `
                <div style="color:#cbd5e1;margin-bottom:8px;font-size:12.5px">
                  Следующий этап требует Ур. ${nextAsc.reqLevel}, ${nextAsc.moraCost} Моры и ${nextAsc.matCount}× «${RPG_DATA.items[nextAsc.matId]?.name}».
                </div>
                <button id="char-ascend" class="f-btn-gold" type="button">⬆ Возвысить персонажа</button>
              ` : '<div style="color:#4ade80">Максимальный ранг развития достигнут!</div>'}
            </div>
          </div>

          <div>
            <h3 class="f-title" style="margin:0 0 10px;font-size:17px;color:#fbbf24">Характеристики</h3>
            <div style="display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-bottom:14px;font-size:13.5px">
              <div style="padding:10px;border-radius:12px;background:rgba(15,40,76,.75)">❤️ Здоровье (HP): <strong>${stats.hp}</strong></div>
              <div style="padding:10px;border-radius:12px;background:rgba(15,40,76,.75)">⚔️ Сила атаки: <strong>${stats.atk}</strong></div>
              <div style="padding:10px;border-radius:12px;background:rgba(15,40,76,.75)">🛡️ Защита: <strong>${stats.def}</strong></div>
              <div style="padding:10px;border-radius:12px;background:rgba(15,40,76,.75)">💨 Скорость: <strong>${stats.spd}</strong></div>
              <div style="padding:10px;border-radius:12px;background:rgba(15,40,76,.75)">🎯 Крит. шанс: <strong>${stats.critRate}%</strong></div>
              <div style="padding:10px;border-radius:12px;background:rgba(15,40,76,.75)">💥 Крит. урон: <strong>${stats.critDmg}%</strong></div>
            </div>
            <div style="padding:12px;border-radius:14px;background:rgba(8,22,46,.72);font-size:13px;line-height:1.6">
              <div><strong style="color:#7dd3fc">Оружие:</strong> ${wpnName} (Ур. ${this.game.inventoryManager.getItemLevel(cState.equipped.weapon)})</div>
              <div><strong style="color:#fbbf24">Артефакт:</strong> ${artName} (Ур. ${this.game.inventoryManager.getItemLevel(cState.equipped.artifact)})</div>
            </div>
          </div>
        </div>
      </div>
    `;
  }

  bindCharactersEvents() {
    this.mainEl.querySelectorAll('.char-pick-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        this.selectedChar = btn.dataset.cid;
        this.render();
      });
    });
    const xpBtn = document.getElementById('char-use-xp');
    if (xpBtn) {
      xpBtn.addEventListener('click', () => {
        const res = this.game.inventoryManager.useExpCrystal(this.selectedChar);
        this.game.toast(res.msg);
        this.render();
      });
    }
    const ascBtn = document.getElementById('char-ascend');
    if (ascBtn) {
      ascBtn.addEventListener('click', () => {
        const res = this.game.characterManager.ascendCharacter(this.selectedChar);
        this.game.toast(res.msg);
        this.render();
      });
    }
  }

  /* --- Вкладка Способности --- */
  renderSkillsTab() {
    const cid = this.selectedChar;
    const meta = RPG_DATA.characters[cid];
    const cState = this.game.state.characters[cid];

    return `
      <div class="rpg-anim" style="max-width:1020px;margin:0 auto;display:flex;flex-direction:column;gap:16px">
        <div style="display:flex;gap:10px;flex-wrap:wrap">
          ${['arlecchino', 'furina'].map(id => {
            const m = RPG_DATA.characters[id];
            return `<button class="skill-char-btn ${id === cid ? 'f-btn-gold' : 'f-btn'}" data-cid="${id}" type="button">${m.avatarEmoji} ${m.name}</button>`;
          }).join('')}
        </div>

        <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(290px,1fr));gap:14px">
          ${meta.skills.map(sk => {
            const lvl = cState.skillLevels[sk.slot] || 1;
            const unlocked = cState.level >= sk.unlockLevel;
            const moraCost = lvl * 450;
            const dewCost = Math.max(1, Math.floor(lvl / 2) + 1);
            return `
              <div class="f-glass" style="padding:18px;display:flex;flex-direction:column;gap:10px;border-color:${unlocked ? 'rgba(125,211,252,.28)' : 'rgba(148,163,184,.2)'}">
                <div style="display:flex;justify-content:space-between;align-items:center;gap:8px">
                  <span style="font-size:15px;font-weight:800;color:#fff">${sk.icon} ${sk.name}</span>
                  <span class="f-badge" style="color:#fbbf24">Ур. ${lvl}/10</span>
                </div>
                <div style="font-size:12px;color:#7dd3fc;font-weight:600">
                  ${sk.type} · Энергия: ${sk.energyCost} · КД: ${sk.cooldown}х · Откр. с ${sk.unlockLevel} ур.
                </div>
                <p style="margin:0;font-size:13.5px;line-height:1.55;color:#cbd5e1">${sk.desc}</p>
                <div style="margin-top:auto;padding-top:8px">
                  ${!unlocked ? `
                    <div style="font-size:12.5px;color:#fda4af">Требуется ${sk.unlockLevel} уровень персонажа</div>
                  ` : `
                    <button class="skill-up-btn f-btn" data-slot="${sk.slot}" type="button" ${lvl >= 10 ? 'disabled' : ''}>
                      ⬆ Улучшить (${moraCost} Моры, ${dewCost} Росы)
                    </button>
                  `}
                </div>
              </div>
            `;
          }).join('')}
        </div>
      </div>
    `;
  }

  bindSkillsEvents() {
    this.mainEl.querySelectorAll('.skill-char-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        this.selectedChar = btn.dataset.cid;
        this.render();
      });
    });
    this.mainEl.querySelectorAll('.skill-up-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        const res = this.game.characterManager.upgradeSkill(this.selectedChar, btn.dataset.slot);
        this.game.toast(res.msg);
        this.render();
      });
    });
  }

  /* --- Вкладка Задания --- */
  renderQuestsTab() {
    const categories = [
      { id: 'all', label: 'Все' },
      { id: 'main', label: 'Сюжетные' },
      { id: 'side', label: 'Побочные' },
      { id: 'daily', label: 'Ежедневные' },
      { id: 'hidden', label: 'Скрытые' },
      { id: 'character', label: 'Персонажей' },
      { id: 'boss', label: 'Босс-задания' }
    ];
    const filtered = RPG_DATA.quests.filter(q => this.questFilter === 'all' || q.category === this.questFilter);

    return `
      <div class="rpg-anim" style="max-width:980px;margin:0 auto;display:flex;flex-direction:column;gap:14px">
        <div style="display:flex;gap:7px;flex-wrap:wrap">
          ${categories.map(c => `<button class="q-filter-btn ${this.questFilter === c.id ? 'f-btn-gold' : 'f-btn'}" data-cat="${c.id}" type="button">${c.label}</button>`).join('')}
        </div>

        <div style="display:flex;flex-direction:column;gap:10px">
          ${filtered.map(q => {
            const cur = Math.min(q.target, this.game.questManager.getProgressValue(q.progressKey));
            const done = this.game.questManager.isQuestComplete(q);
            const claimed = this.game.state.claimedQuests.includes(q.id);
            return `
              <div class="f-glass" style="padding:16px;display:flex;justify-content:space-between;align-items:center;gap:14px;flex-wrap:wrap">
                <div style="max-width:640px">
                  <div style="font-size:15.5px;font-weight:800;color:#fff">${q.title} <span style="font-size:12px;color:#7dd3fc">(${cur}/${q.target})</span></div>
                  <div style="font-size:13px;color:#cbd5e1;margin:4px 0">${q.desc}</div>
                  <div style="font-size:12.5px;color:#fbbf24">Награда: ${q.rewardText}</div>
                </div>
                <div>
                  ${claimed ? '<span class="f-badge" style="color:#4ade80">✔ Получено</span>' :
                    `<button class="q-claim-btn f-btn-gold" data-qid="${q.id}" type="button" ${!done ? 'disabled' : ''}>Забрать награду</button>`}
                </div>
              </div>
            `;
          }).join('')}
        </div>
      </div>
    `;
  }

  bindQuestsEvents() {
    this.mainEl.querySelectorAll('.q-filter-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        this.questFilter = btn.dataset.cat;
        this.render();
      });
    });
    this.mainEl.querySelectorAll('.q-claim-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        const res = this.game.questManager.claimQuest(btn.dataset.qid);
        this.game.toast(res.msg);
        this.render();
      });
    });
  }

  /* --- Вкладка Карта и Исследование мира --- */
  renderMapTab() {
    const st = this.game.state;
    return `
      <div class="rpg-anim" style="max-width:1080px;margin:0 auto;display:grid;grid-template-columns:repeat(auto-fit,minmax(290px,1fr));gap:14px">
        ${RPG_DATA.locations.map(loc => {
          const unlocked = st.unlockedLocations.includes(loc.id) || st.currentChapter >= loc.unlockChapter;
          const chestId = `chest_${loc.id}`;
          const chestOpened = st.openedChests.includes(chestId);
          return `
            <div class="f-glass" style="padding:18px;display:flex;flex-direction:column;gap:10px;opacity:${unlocked ? '1' : '.62'}">
              <div style="display:flex;justify-content:space-between;align-items:center;gap:6px">
                <span class="f-badge" style="color:#7dd3fc">${loc.region}</span>
                <span style="font-size:11.5px;color:#fbbf24">${unlocked ? 'Открыто' : `Откр. в Гл. ${loc.unlockChapter}`}</span>
              </div>
              <h3 class="f-title" style="margin:0;font-size:17px;color:#fff">${loc.name}</h3>
              <p style="margin:0;font-size:13px;line-height:1.55;color:#cbd5e1">${loc.desc}</p>
              <div style="padding:10px;border-radius:12px;background:rgba(7,20,42,.7);font-size:12.5px;color:#bae6fd">
                <strong>${loc.npc}:</strong> ${loc.npcLine}
              </div>
              <div style="display:flex;flex-wrap:wrap;gap:8px;margin-top:auto;padding-top:6px">
                <button class="map-talk-btn f-btn" data-loc="${loc.id}" type="button" ${!unlocked ? 'disabled' : ''}>💬 Поговорить и осмотреться</button>
                <button class="map-chest-btn f-btn" data-chest="${chestId}" type="button" ${!unlocked || chestOpened ? 'disabled' : ''}>
                  ${chestOpened ? '📦 Сундук открыт' : '🎁 Открыть сундук'}
                </button>
                <button class="map-hunt-btn f-btn-crimson" data-boss="${loc.id.includes('sanctum') || loc.id.includes('dungeon') ? 'boss_eclipse_sovereign' : 'shadow_agent'}" type="button" ${!unlocked ? 'disabled' : ''}>
                  ⚔️ Сразиться
                </button>
              </div>
            </div>
          `;
        }).join('')}
      </div>
    `;
  }

  bindMapEvents() {
    this.mainEl.querySelectorAll('.map-talk-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        const loc = RPG_DATA.locations.find(l => l.id === btn.dataset.loc);
        this.game.state.stats.mapActions += 1;
        this.game.state.mora += 120;
        this.game.questManager.evaluateAll();
        this.game.autoSave();
        this.game.toast(`${loc.npc}: получена подсказка и +120 Моры.`);
        this.render();
      });
    });
    this.mainEl.querySelectorAll('.map-chest-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        const cid = btn.dataset.chest;
        if (this.game.state.openedChests.includes(cid)) return;
        this.game.state.openedChests.push(cid);
        this.game.state.stats.mapActions += 1;
        this.game.state.mora += 450;
        this.game.state.primos += 25;
        this.game.inventoryManager.addItem('mat_dew', 2);
        this.game.questManager.evaluateAll();
        this.game.autoSave();
        this.game.toast('🎁 Сундук открыт! +450 Моры, +25 Примогемов, 2× Чистая роса.');
        this.render();
      });
    });
    this.mainEl.querySelectorAll('.map-hunt-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        this.game.battleManager.startBattle(btn.dataset.boss, false);
      });
    });
  }

  /* --- Вкладка Инвентарь --- */
  renderInventoryTab() {
    const cats = [
      { id: 'all', label: 'Всё' },
      { id: 'weapon', label: 'Оружие' },
      { id: 'artifact', label: 'Артефакты' },
      { id: 'material', label: 'Материалы' },
      { id: 'food', label: 'Еда' },
      { id: 'potion', label: 'Зелья' },
      { id: 'story', label: 'Сюжетные' }
    ];
    const entries = Object.entries(this.game.state.inventory).filter(([id, info]) => {
      if (!info || info.count <= 0 || !RPG_DATA.items[id]) return false;
      return this.invFilter === 'all' || RPG_DATA.items[id].category === this.invFilter;
    });

    return `
      <div class="rpg-anim" style="max-width:1040px;margin:0 auto;display:flex;flex-direction:column;gap:14px">
        <div style="display:flex;gap:7px;flex-wrap:wrap">
          ${cats.map(c => `<button class="inv-cat-btn ${this.invFilter === c.id ? 'f-btn-gold' : 'f-btn'}" data-cat="${c.id}" type="button">${c.label}</button>`).join('')}
        </div>

        ${entries.length === 0 ? `<div class="f-glass" style="padding:20px;color:#cbd5e1">В этой категории пока пусто.</div>` : `
          <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:12px">
            ${entries.map(([id, info]) => {
              const item = RPG_DATA.items[id];
              const stars = '★'.repeat(item.rarity || 1);
              const isGear = ['weapon', 'artifact'].includes(item.category);
              const isConsumable = ['food', 'potion'].includes(item.category);
              return `
                <div class="f-glass" style="padding:16px;display:flex;flex-direction:column;gap:8px">
                  <div style="display:flex;justify-content:space-between;align-items:center">
                    <strong style="font-size:15px;color:#fff">${item.name}</strong>
                    <span style="color:#fbbf24;font-size:12.5px">${stars}</span>
                  </div>
                  <div style="font-size:12px;color:#7dd3fc">Количество: ${info.count}${isGear ? ` · Ур. ${info.level}` : ''}</div>
                  <p style="margin:0;font-size:13px;line-height:1.5;color:#cbd5e1">${item.desc}</p>
                  <div style="display:flex;flex-wrap:wrap;gap:7px;margin-top:auto;padding-top:6px">
                    ${isGear ? `
                      <button class="inv-equip-btn f-btn" data-id="${id}" data-char="arlecchino" type="button">Надеть: Арлекино</button>
                      <button class="inv-equip-btn f-btn" data-id="${id}" data-char="furina" type="button">Надеть: Фурина</button>
                      <button class="inv-up-btn f-btn-gold" data-id="${id}" type="button">⬆ Улучшить</button>
                    ` : ''}
                    ${isConsumable ? `
                      <button class="inv-use-btn f-btn-gold" data-id="${id}" data-char="arlecchino" type="button">Съесть/Выпить: Арлекино</button>
                      <button class="inv-use-btn f-btn" data-id="${id}" data-char="furina" type="button">Съесть/Выпить: Фурина</button>
                    ` : ''}
                  </div>
                </div>
              `;
            }).join('')}
          </div>
        `}
      </div>
    `;
  }

  bindInventoryEvents() {
    this.mainEl.querySelectorAll('.inv-cat-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        this.invFilter = btn.dataset.cat;
        this.render();
      });
    });
    this.mainEl.querySelectorAll('.inv-equip-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        const res = this.game.inventoryManager.equipItem(btn.dataset.char, btn.dataset.id);
        this.game.toast(res.msg);
        this.render();
      });
    });
    this.mainEl.querySelectorAll('.inv-up-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        const res = this.game.inventoryManager.upgradeGear(btn.dataset.id);
        this.game.toast(res.msg);
        this.render();
      });
    });
    this.mainEl.querySelectorAll('.inv-use-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        const res = this.game.inventoryManager.useConsumable(btn.dataset.id, btn.dataset.char);
        this.game.toast(res.msg);
        this.render();
      });
    });
  }

  /* --- Вкладка Магазин --- */
  renderShopTab() {
    const shopIds = Object.keys(RPG_DATA.items).filter(id => {
      const it = RPG_DATA.items[id];
      return (it.priceMora && it.priceMora > 0) || (it.pricePrimos && it.pricePrimos > 0);
    });

    return `
      <div class="rpg-anim" style="max-width:1020px;margin:0 auto">
        <div class="f-glass" style="padding:16px 20px;margin-bottom:14px;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:10px">
          <div>
            <h2 class="f-title" style="margin:0;font-size:19px;color:#fbbf24">Лавка Фонтейна</h2>
            <div style="font-size:13px;color:#cbd5e1">Припасы, снаряжение и материалы за игровую валюту (без реальных платежей).</div>
          </div>
          <button id="shop-daily-login" class="f-btn-gold" type="button">🎁 Ежедневная награда за вход</button>
        </div>

        <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(270px,1fr));gap:12px">
          ${shopIds.map(id => {
            const it = RPG_DATA.items[id];
            return `
              <div class="f-glass" style="padding:16px;display:flex;flex-direction:column;gap:8px">
                <div style="font-weight:800;font-size:15px;color:#fff">${it.name} <span style="font-size:12px;color:#fbbf24">${'★'.repeat(it.rarity || 1)}</span></div>
                <p style="margin:0;font-size:13px;color:#cbd5e1;line-height:1.5">${it.desc}</p>
                <div style="display:flex;gap:8px;flex-wrap:wrap;margin-top:auto;padding-top:6px">
                  ${it.priceMora > 0 ? `<button class="shop-buy-btn f-btn" data-id="${id}" data-curr="mora" type="button">Купить (${it.priceMora} Моры)</button>` : ''}
                  ${it.pricePrimos > 0 ? `<button class="shop-buy-btn f-btn-gold" data-id="${id}" data-curr="primos" type="button">Купить (${it.pricePrimos} Примогемов)</button>` : ''}
                </div>
              </div>
            `;
          }).join('')}
        </div>
      </div>
    `;
  }

  bindShopEvents() {
    this.mainEl.querySelectorAll('.shop-buy-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        const res = this.game.inventoryManager.buyFromShop(btn.dataset.id, btn.dataset.curr);
        this.game.toast(res.msg);
        this.render();
      });
    });
    const loginBtn = document.getElementById('shop-daily-login');
    if (loginBtn) {
      loginBtn.addEventListener('click', () => {
        const today = new Date().toISOString().slice(0, 10);
        if (this.game.state.lastDailyLogin === today) {
          this.game.toast('Награда за вход сегодня уже получена.');
          return;
        }
        this.game.state.lastDailyLogin = today;
        this.game.state.mora += 600;
        this.game.state.primos += 35;
        this.game.inventoryManager.addItem('mat_exp_crystal', 2);
        this.game.autoSave();
        this.game.toast('🎁 Получена ежедневная награда: +600 Моры, +35 Примогемов, 2× Кристалла опыта!');
        this.render();
      });
    }
  }

  /* --- Вкладка Отношения --- */
  renderRelationshipsTab() {
    const score = this.game.relationshipManager.getScore();
    const tier = this.game.relationshipManager.getTier();
    const bonus = this.game.relationshipManager.getCombatBonus();
    const memories = this.game.relationshipManager.getUnlockedMemories();

    return `
      <div class="rpg-anim" style="max-width:940px;margin:0 auto;display:flex;flex-direction:column;gap:16px">
        <div class="f-glass f-gold-border" style="padding:22px">
          <div style="display:flex;justify-content:space-between;align-items:baseline;flex-wrap:wrap;gap:8px;margin-bottom:8px">
            <h2 class="f-title" style="margin:0;font-size:21px;color:#fff">💞 Отношения: Арлекино и Фурина</h2>
            <span style="font-size:18px;font-weight:800;color:#f9a8d4">${score} / 100</span>
          </div>
          <div style="font-size:14px;font-weight:700;color:#fbbf24;margin-bottom:8px">${tier.title}</div>
          <p style="margin:0 0 14px;font-size:13.5px;color:#cbd5e1">${tier.desc}</p>
          <div style="height:14px;border-radius:999px;background:rgba(2,6,23,.85);overflow:hidden;margin-bottom:14px">
            <div style="width:${score}%;height:100%;background:linear-gradient(90deg,#f43f5e,#38bdf8);transition:width .35s ease"></div>
          </div>
          <div style="font-size:13px;color:#7dd3fc">
            Бонусы в бою от уровня отношений: <strong>+${Math.round(bonus.atkPct * 100)}% АТК</strong>, <strong>+${Math.round(bonus.hpPct * 100)}% HP</strong>, <strong>+${bonus.critPct.toFixed(1)}% Крит. шанс</strong>.
          </div>
        </div>

        <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:12px">
          ${memories.map(m => `
            <div class="f-glass" style="padding:16px;opacity:${m.unlocked ? '1' : '.55'}">
              <div style="font-weight:800;font-size:14.5px;color:${m.unlocked ? '#fbbf24' : '#94a3b8'};margin-bottom:6px">
                ${m.unlocked ? '🔓' : '🔒'} ${m.title} <span style="font-size:11.5px">(${m.req} очков)</span>
              </div>
              <p style="margin:0;font-size:13px;line-height:1.55;color:#e2e8f0">
                ${m.unlocked ? m.text : 'Откроется по мере развития отношений в сюжете и заданиях.'}
              </p>
            </div>
          `).join('')}
        </div>
      </div>
    `;
  }

  /* --- Вкладка Достижения --- */
  renderAchievementsTab() {
    const st = this.game.state;
    return `
      <div class="rpg-anim" style="max-width:940px;margin:0 auto;display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:12px">
        ${RPG_DATA.achievements.map(a => {
          const unlocked = a.check(st);
          const claimed = st.claimedAchievements.includes(a.id);
          return `
            <div class="f-glass" style="padding:16px;display:flex;flex-direction:column;gap:8px">
              <div style="font-weight:800;font-size:15px;color:${unlocked ? '#fbbf24' : '#cbd5e1'}">
                ${claimed ? '🏆' : unlocked ? '✨' : '🔒'} ${a.title}
              </div>
              <div style="font-size:13px;color:#cbd5e1">${a.desc}</div>
              <div style="font-size:12.5px;color:#7dd3fc">Награда: +${a.reward.primos} Примогемов, +${a.reward.mora} Моры</div>
              <div style="margin-top:auto;padding-top:6px">
                ${claimed ? '<span class="f-badge" style="color:#4ade80">✔ Получено</span>' :
                  `<button class="ach-claim-btn f-btn-gold" data-aid="${a.id}" type="button" ${!unlocked ? 'disabled' : ''}>Забрать награду</button>`}
              </div>
            </div>
          `;
        }).join('')}
      </div>
    `;
  }

  bindAchievementsEvents() {
    this.mainEl.querySelectorAll('.ach-claim-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        const res = this.game.questManager.claimAchievement(btn.dataset.aid);
        this.game.toast(res.msg);
        this.render();
      });
    });
  }

  /* --- Вкладка Сохранение --- */
  renderSaveTab() {
    return `
      <div class="rpg-anim f-glass f-gold-border" style="max-width:680px;margin:0 auto;padding:24px">
        <h2 class="f-title" style="margin:0 0 8px;font-size:21px;color:#fbbf24">Управление сохранением</h2>
        <p style="margin:0 0 18px;font-size:13.5px;line-height:1.6;color:#cbd5e1">
          Прогресс автоматически сохраняется при важных действиях, а также вы можете сохранить или загрузить его вручную в любое время.
        </p>
        <div style="display:flex;flex-wrap:wrap;gap:10px">
          <button id="sv-manual-save" class="f-btn-gold" type="button">💾 Сохранить игру</button>
          <button id="sv-manual-load" class="f-btn" type="button">📂 Загрузить игру</button>
          <button id="sv-new-game" class="f-btn" type="button">✨ Новая игра</button>
          <button id="sv-reset" class="f-btn-crimson" type="button">🗑️ Сбросить прогресс</button>
        </div>
      </div>
    `;
  }

  bindSaveEvents() {
    document.getElementById('sv-manual-save').addEventListener('click', () => {
      const ok = this.game.saveManager.save(this.game.state);
      this.game.toast(ok ? '💾 Игра сохранена в localStorage!' : 'Ошибка при сохранении.');
    });
    document.getElementById('sv-manual-load').addEventListener('click', () => {
      const loaded = this.game.saveManager.load();
      if (!loaded) {
        this.game.toast('Сохранённый файл не найден.');
        return;
      }
      this.game.state = loaded;
      this.game.toast('📂 Прогресс успешно загружен!');
      this.render();
    });
    document.getElementById('sv-new-game').addEventListener('click', () => {
      this.game.startNewAdventure();
    });
    document.getElementById('sv-reset').addEventListener('click', () => {
      this.game.confirmModal(
        'Сбросить весь прогресс?',
        'Все уровни, предметы, отношения, открытые главы и достижения будут удалены без возможности восстановления.',
        () => {
          this.game.saveManager.reset();
          this.game.state = this.game.saveManager.getDefaultState();
          this.game.toast('Прогресс сброшен.');
          this.render();
        }
      );
    });
  }
}

/* --------------------------------------------------------------------------
   10. ГЛАВНЫЙ КООРДИНАТОР ИГРЫ (GameManager)
   -------------------------------------------------------------------------- */
class GameManager {
  constructor() {
    this.saveManager = new SaveManager();
    this.state = this.saveManager.load() || this.saveManager.getDefaultState();

    this.inventoryManager = new InventoryManager(this);
    this.characterManager = new CharacterManager(this);
    this.relationshipManager = new RelationshipManager(this);
    this.questManager = new QuestManager(this);
    this.storyManager = new StoryManager(this);
    this.battleManager = new BattleManager(this);
    this.uiManager = new UIManager(this);
  }

  init() {
    // По умолчанию при открытии страницы показываем главное меню поверх скрытого режима анимации
    if (window.__CHASE_BRIDGE__) {
      window.__CHASE_BRIDGE__.stop();
    }
    this.uiManager.showMainMenu();
  }

  autoSave() {
    this.saveManager.save(this.state);
  }

  addBonusHpPool(charId, amount) {
    // Бонусное лечение в мирном режиме (дополнительно усиливает старт боя)
    const c = this.state.characters[charId];
    if (c && c.level < 90) {
      c.xp += Math.min(25, Math.round(amount * 0.05));
    }
  }

  startNewAdventure() {
    this.state = this.saveManager.getDefaultState();
    this.saveManager.save(this.state);
    this.uiManager.showGamePlay('story');
    this.toast('⚔️ Новое приключение началось! Пролог — Неожиданная встреча.');
  }

  continueAdventure() {
    const loaded = this.saveManager.load();
    if (loaded) {
      this.state = loaded;
    }
    this.uiManager.showGamePlay('story');
    this.toast('▶ Приключение продолжено.');
  }

  switchToAnimation() {
    this.uiManager.hideRpgForAnimation();
    if (window.__CHASE_BRIDGE__) {
      window.__CHASE_BRIDGE__.start();
    }
  }

  switchToMainMenuFromAnimation() {
    if (window.__CHASE_BRIDGE__) {
      window.__CHASE_BRIDGE__.stop();
    }
    this.uiManager.showMainMenu();
  }

  toast(message) {
    const box = document.getElementById('rpg-toast-box');
    if (!box) return;
    const el = document.createElement('div');
    el.className = 'rpg-toast';
    el.textContent = message;
    box.appendChild(el);
    setTimeout(() => {
      el.style.opacity = '0';
      el.style.transition = 'opacity .25s ease';
      setTimeout(() => el.remove(), 260);
    }, 3200);
  }

  confirmModal(title, text, onConfirm) {
    const backdrop = document.getElementById('rpg-modal-backdrop');
    const titleEl = document.getElementById('rpg-modal-title');
    const textEl = document.getElementById('rpg-modal-text');
    const cancelBtn = document.getElementById('rpg-modal-cancel');
    const confirmBtn = document.getElementById('rpg-modal-confirm');

    titleEl.textContent = title;
    textEl.textContent = text;
    backdrop.classList.add('open');

    const cleanup = () => {
      backdrop.classList.remove('open');
      cancelBtn.removeEventListener('click', onCancel);
      confirmBtn.removeEventListener('click', onOk);
    };
    const onCancel = () => cleanup();
    const onOk = () => {
      cleanup();
      if (typeof onConfirm === 'function') onConfirm();
    };

    cancelBtn.addEventListener('click', onCancel);
    confirmBtn.addEventListener('click', onOk);
  }
}

/* --------------------------------------------------------------------------
   TELEGRAM MINI APP BOOTSTRAP
   -------------------------------------------------------------------------- */
(function initTelegramMiniApp() {
  const tg = window.Telegram && window.Telegram.WebApp ? window.Telegram.WebApp : null;

  function applyTelegramTheme() {
    if (!tg) return;
    try {
      const tp = tg.themeParams || {};
      const root = document.documentElement;
      // Ensure CSS vars exist even if Telegram didn't inject them yet
      if (tp.bg_color) root.style.setProperty('--tg-theme-bg-color', tp.bg_color);
      if (tp.text_color) root.style.setProperty('--tg-theme-text-color', tp.text_color);
      if (tp.hint_color) root.style.setProperty('--tg-theme-hint-color', tp.hint_color);
      if (tp.link_color) root.style.setProperty('--tg-theme-link-color', tp.link_color);
      if (tp.button_color) root.style.setProperty('--tg-theme-button-color', tp.button_color);
      if (tp.button_text_color) root.style.setProperty('--tg-theme-button-text-color', tp.button_text_color);
      if (tp.secondary_bg_color) root.style.setProperty('--tg-theme-secondary-bg-color', tp.secondary_bg_color);
      if (tp.header_bg_color) root.style.setProperty('--tg-theme-header-bg-color', tp.header_bg_color);

      // Dark game aesthetic fits Telegram dark better
      document.body.style.backgroundColor = tp.bg_color || '#071326';
      if (typeof tg.setHeaderColor === 'function') {
        try { tg.setHeaderColor(tp.header_bg_color || tp.bg_color || '#071326'); } catch (_) {}
      }
      if (typeof tg.setBackgroundColor === 'function') {
        try { tg.setBackgroundColor(tp.bg_color || '#071326'); } catch (_) {}
      }
    } catch (e) {
      console.warn('TG theme apply failed', e);
    }
  }

  function setupMainButton(game) {
    if (!tg || !tg.MainButton) return;
    const mb = tg.MainButton;
    // Default: hide; show contextually when useful
    try {
      mb.hide();
      mb.setParams({
        text: 'Продолжить',
        color: '#0284c7',
        text_color: '#f0f9ff',
        is_active: true,
        is_visible: false
      });
    } catch (_) {}

    // Optional helper for story progression
    window.__TG_MAIN_BUTTON__ = {
      show: function(text, onClick) {
        try {
          mb.offClick(window.__tgMbHandler);
        } catch (_) {}
        window.__tgMbHandler = function() {
          if (typeof onClick === 'function') onClick();
          try { tg.HapticFeedback && tg.HapticFeedback.impactOccurred('light'); } catch (_) {}
        };
        mb.setText(text || 'Продолжить');
        mb.onClick(window.__tgMbHandler);
        mb.show();
        document.body.classList.add('tg-mainbutton-visible');
      },
      hide: function() {
        try { mb.hide(); } catch (_) {}
        document.body.classList.remove('tg-mainbutton-visible');
      }
    };
  }

  function setupBackButton(game) {
    if (!tg || !tg.BackButton) return;
    const bb = tg.BackButton;
    try {
      bb.show();
      bb.onClick(function() {
        // Prefer returning to main menu of the game; if already there — close Mini App
        try {
          if (game && game.uiManager) {
            const screen = game.uiManager.activeScreen;
            if (screen === 'play') {
              game.uiManager.showMainMenu();
              try { tg.HapticFeedback && tg.HapticFeedback.impactOccurred('light'); } catch (_) {}
              return;
            }
          }
        } catch (_) {}
        try { tg.close(); } catch (_) {}
      });
    } catch (_) {}
  }

  function bootGame() {
    const rpgGame = new GameManager();
    window.__FONTAINE_RPG__ = rpgGame;
    rpgGame.init();

    if (tg) {
      document.body.classList.add('tg-app');
      document.documentElement.classList.add('tg-mobile');
      applyTelegramTheme();
      setupMainButton(rpgGame);
      setupBackButton(rpgGame);

      try {
        tg.ready();
        // expand() is supported from early WebApp versions (incl. 6.0)
        if (typeof tg.expand === 'function') {
          tg.expand();
        }
        // requestFullscreen / disableVerticalSwipes require newer clients —
        // call only when version supports them to avoid console errors on 6.0
        var verOk = typeof tg.isVersionAtLeast === 'function';
        if (verOk && tg.isVersionAtLeast('8.0') && typeof tg.requestFullscreen === 'function') {
          try { tg.requestFullscreen(); } catch (_) {}
        }
        if (verOk && tg.isVersionAtLeast('7.7') && typeof tg.disableVerticalSwipes === 'function') {
          try { tg.disableVerticalSwipes(); } catch (_) {}
        }
        // Keep viewport stable on keyboard / orientation
        if (typeof tg.onEvent === 'function') {
          tg.onEvent('viewportChanged', function() {
            try {
              window.dispatchEvent(new Event('resize'));
            } catch (_) {}
          });
          tg.onEvent('themeChanged', applyTelegramTheme);
        }
      } catch (e) {
        console.warn('TG expand/ready failed', e);
      }

      // Small haptic on first interaction is nice-to-have
      document.addEventListener('click', function onceHaptic() {
        try { tg.HapticFeedback && tg.HapticFeedback.selectionChanged(); } catch (_) {}
        document.removeEventListener('click', onceHaptic);
      }, { once: true });
    }
  }

  if (document.readyState === 'loading') {
    window.addEventListener('DOMContentLoaded', bootGame);
  } else {
    bootGame();
  }
})();
})();
</script>
</body>
</html>
