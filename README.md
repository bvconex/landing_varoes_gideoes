[Uploading index.html…]()
# landing_varoes_gideoes<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Homens de Fé</title>
<meta name="description" content="Grupo de homens da igreja: palavra do dia, próximos eventos, agenda, cadastro e pedidos de oração.">
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Ctext y='.9em' font-size='90'%3E✝️%3C/text%3E%3C/svg%3E">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bitter:wght@500;700;800&family=Public+Sans:wght@400;500;600&display=swap" rel="stylesheet">

<style>
  :root {
    --pine-900: #0e1f1b;
    --pine-800: #132a24;
    --pine-700: #1a3830;
    --pine-600: #24493f;
    --brass: #dba843;
    --brass-dark: #b8862a;
    --bone: #efece2;
    --sage: #9db3a7;
    --ink: #0e1f1b;
    --radius: 6px;
    --serif: "Bitter", Georgia, "Times New Roman", serif;
    --sans: "Public Sans", system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
    color-scheme: dark;
  }

  *, *::before, *::after { box-sizing: border-box; }
  html { scroll-behavior: smooth; scroll-padding-top: 72px; }
  body {
    margin: 0;
    background: var(--pine-900);
    color: var(--bone);
    font-family: var(--sans);
    font-size: 1.0625rem;
    line-height: 1.6;
    -webkit-font-smoothing: antialiased;
  }
  img, svg { max-width: 100%; display: block; }
  a { color: inherit; }
  :focus-visible { outline: 3px solid var(--brass); outline-offset: 3px; }

  .wrap { width: min(1080px, 100% - 2.5rem); margin-inline: auto; }

  /* ---------- Header ---------- */
  .topbar {
    position: sticky; top: 0; z-index: 20;
    background: rgba(14, 31, 27, .92);
    backdrop-filter: blur(8px);
    border-bottom: 1px solid rgba(239, 236, 226, .1);
  }
  .topbar .wrap { display: flex; align-items: center; justify-content: space-between; height: 64px; gap: 1rem; }
  .brand { font-family: var(--serif); font-weight: 800; font-size: 1.2rem; text-decoration: none; letter-spacing: .01em; }
  .brand span { color: var(--brass); }
  .nav { display: flex; gap: 1.5rem; font-weight: 500; font-size: .98rem; }
  .nav a { text-decoration: none; color: var(--sage); padding: .25rem 0; border-bottom: 2px solid transparent; }
  .nav a:hover { color: var(--bone); border-color: var(--brass); }

  /* ---------- Buttons ---------- */
  .btn {
    display: inline-flex; align-items: center; justify-content: center; gap: .55rem;
    font: 600 1rem/1 var(--sans);
    padding: .95rem 1.4rem;
    border-radius: var(--radius);
    border: 2px solid var(--brass);
    cursor: pointer; text-decoration: none;
    transition: background .15s, color .15s, border-color .15s;
  }
  .btn-primary { background: var(--brass); color: var(--ink); }
  .btn-primary:hover { background: #e8b958; border-color: #e8b958; }
  .btn-ghost { background: transparent; color: var(--bone); border-color: rgba(239, 236, 226, .35); }
  .btn-ghost:hover { border-color: var(--brass); color: var(--brass); }
  .btn svg { width: 20px; height: 20px; flex: none; }

  /* ---------- Hero / Palavra do dia ---------- */
  .hero {
    padding: clamp(3rem, 8vw, 6rem) 0 clamp(3rem, 7vw, 5rem);
    background:
      linear-gradient(90deg, var(--brass) 0 6px, transparent 6px),
      var(--pine-900);
    background-repeat: no-repeat;
  }
  .hero .wrap { padding-left: clamp(1rem, 4vw, 3rem); }
  .hero-kicker { color: var(--sage); font-size: 1rem; margin: 0 0 1.25rem; }
  .hero-kicker strong { color: var(--brass); font-weight: 600; }
  .verse {
    font-family: var(--serif);
    font-weight: 700;
    font-size: clamp(1.75rem, 4.6vw, 3.1rem);
    line-height: 1.2;
    letter-spacing: -.01em;
    margin: 0;
    max-width: 24ch;
    text-wrap: balance;
  }
  .verse-ref { margin: 1.5rem 0 0; font-size: 1.1rem; color: var(--brass); font-weight: 600; }
  .hero-intro { margin: 2.75rem 0 1.25rem; max-width: 52ch; color: var(--sage); }
  .hero-intro b { color: var(--bone); font-weight: 600; }
  .actions { display: flex; flex-wrap: wrap; gap: .85rem; }

  /* ---------- Sections ---------- */
  section.block { padding: clamp(3rem, 7vw, 5rem) 0; }
  section.block.alt { background: var(--pine-800); }
  .section-head { margin-bottom: 2rem; max-width: 60ch; }
  .section-head h2 {
    font-family: var(--serif); font-weight: 800;
    font-size: clamp(1.6rem, 3.4vw, 2.25rem);
    line-height: 1.15; margin: 0 0 .5rem;
  }
  .section-head p { margin: 0; color: var(--sage); }

  /* ---------- Carousel ---------- */
  .carousel { position: relative; }
  .viewport { overflow: hidden; border-radius: var(--radius); border: 1px solid rgba(239, 236, 226, .12); background: var(--pine-700); }
  .track { display: flex; transition: transform .6s cubic-bezier(.65, 0, .25, 1); }
  .slide { flex: 0 0 100%; display: grid; grid-template-columns: 190px 1fr; min-height: 270px; }
  .slide-date {
    background: var(--brass); color: var(--ink);
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    padding: 1.5rem 1rem; text-align: center;
  }
  .slide-date .day { font-family: var(--serif); font-weight: 800; font-size: 4.5rem; line-height: 1; }
  .slide-date .month { font-weight: 600; font-size: 1.15rem; margin-top: .25rem; }
  .slide-date .weekday { font-size: .95rem; margin-top: .15rem; opacity: .8; }
  .slide-body { padding: clamp(1.5rem, 4vw, 2.5rem); display: flex; flex-direction: column; justify-content: center; gap: .75rem; }
  .chip {
    align-self: flex-start;
    background: rgba(219, 168, 67, .16); color: var(--brass);
    font-weight: 600; font-size: .9rem;
    padding: .25rem .7rem; border-radius: 999px;
  }
  .slide-body h3 { font-family: var(--serif); font-weight: 700; font-size: clamp(1.4rem, 3vw, 2rem); line-height: 1.2; margin: 0; }
  .slide-meta { margin: 0; color: var(--sage); font-weight: 500; }
  .slide-desc { margin: 0; max-width: 56ch; }

  .controls { display: flex; align-items: center; justify-content: space-between; margin-top: 1rem; gap: 1rem; }
  .dots { display: flex; gap: .5rem; flex-wrap: wrap; }
  .dot {
    width: 34px; height: 8px; border-radius: 4px; border: 0; padding: 0; cursor: pointer;
    background: rgba(239, 236, 226, .25); transition: background .2s, width .2s;
  }
  .dot[aria-current="true"] { background: var(--brass); width: 54px; }
  .arrows { display: flex; gap: .5rem; }
  .arrow {
    width: 44px; height: 44px; border-radius: var(--radius);
    border: 2px solid rgba(239, 236, 226, .3); background: transparent; color: var(--bone);
    cursor: pointer; display: grid; place-items: center;
  }
  .arrow:hover { border-color: var(--brass); color: var(--brass); }
  .arrow svg { width: 20px; height: 20px; }
  .empty {
    border: 2px dashed rgba(239, 236, 226, .25); border-radius: var(--radius);
    padding: 2rem; color: var(--sage);
  }

  /* ---------- Agenda ---------- */
  .years { display: flex; gap: .5rem; margin-bottom: 2rem; flex-wrap: wrap; }
  .year-btn {
    font: 600 1rem var(--sans); padding: .55rem 1.1rem; border-radius: var(--radius);
    border: 2px solid rgba(239, 236, 226, .25); background: transparent; color: var(--bone); cursor: pointer;
  }
  .year-btn[aria-pressed="true"] { background: var(--brass); color: var(--ink); border-color: var(--brass); }
  .month { margin-bottom: 2.25rem; }
  .month h3 {
    font-family: var(--serif); font-weight: 700; font-size: 1.35rem; margin: 0 0 .75rem;
    padding-bottom: .5rem; border-bottom: 1px solid rgba(239, 236, 226, .15);
    text-transform: capitalize;
  }
  .event { display: grid; grid-template-columns: 84px 1fr; gap: 1.25rem; padding: 1rem 0; }
  .event + .event { border-top: 1px solid rgba(239, 236, 226, .08); }
  .event-date { text-align: center; }
  .event-date .d { font-family: var(--serif); font-weight: 800; font-size: 2.1rem; line-height: 1; color: var(--brass); }
  .event-date .w { font-size: .9rem; color: var(--sage); }
  .event h4 { font-family: var(--serif); font-weight: 700; font-size: 1.2rem; margin: 0 0 .15rem; }
  .event p { margin: 0; }
  .event .meta { color: var(--sage); font-size: .98rem; }
  .event .desc { margin-top: .35rem; max-width: 62ch; }
  .event.past { opacity: .5; }
  .event.next h4::after {
    content: "Próximo"; margin-left: .6rem; font: 600 .8rem var(--sans);
    background: var(--brass); color: var(--ink); padding: .15rem .55rem; border-radius: 999px; vertical-align: middle;
  }

  /* ---------- Footer ---------- */
  footer { background: var(--pine-800); padding: 3rem 0 2.5rem; border-top: 1px solid rgba(239, 236, 226, .1); }
  .foot-grid { display: flex; flex-wrap: wrap; gap: 2rem; justify-content: space-between; align-items: center; }
  .foot-grid h2 { font-family: var(--serif); font-size: 1.5rem; margin: 0 0 .25rem; }
  .foot-grid p { margin: 0; color: var(--sage); }
  .copy { margin-top: 2rem; font-size: .9rem; color: var(--sage); }

  /* ---------- Prayer dialog ---------- */
  dialog {
    width: min(560px, calc(100% - 2rem));
    background: var(--pine-700); color: var(--bone);
    border: 1px solid rgba(239, 236, 226, .2); border-radius: 10px; padding: 0;
  }
  dialog::backdrop { background: rgba(5, 14, 12, .75); }
  .dlg { padding: 1.75rem; }
  .dlg-head { display: flex; justify-content: space-between; align-items: start; gap: 1rem; margin-bottom: 1rem; }
  .dlg h2 { font-family: var(--serif); font-size: 1.5rem; line-height: 1.2; margin: 0; }
  .close { background: none; border: 0; color: var(--sage); cursor: pointer; padding: .25rem; font-size: 1.6rem; line-height: 1; }
  .close:hover { color: var(--bone); }
  .dlg p.lead { margin: 0 0 1.25rem; color: var(--sage); }
  label { display: block; font-weight: 600; margin-bottom: .35rem; }
  input[type="text"], textarea {
    width: 100%; font: inherit; color: var(--bone);
    background: var(--pine-900); border: 2px solid rgba(239, 236, 226, .2);
    border-radius: var(--radius); padding: .8rem .9rem;
  }
  textarea { min-height: 170px; resize: vertical; }
  input[type="text"]:focus, textarea:focus { border-color: var(--brass); outline: none; }
  .field { margin-bottom: 1.1rem; }
  .hint { display: flex; justify-content: space-between; font-size: .88rem; color: var(--sage); margin-top: .3rem; }
  .status { margin: .9rem 0 0; font-weight: 500; min-height: 1.5em; }
  .status.error { color: #ff9b8a; }
  .dlg-actions { display: flex; gap: .75rem; flex-wrap: wrap; }
  .thanks { text-align: center; padding: 1rem 0 .5rem; }
  .thanks h3 { font-family: var(--serif); font-size: 1.5rem; margin: 0 0 .5rem; color: var(--brass); }
  .thanks p { margin: 0 0 1.5rem; color: var(--sage); }

  /* ---------- Responsive ---------- */
  @media (max-width: 640px) {
    .nav { gap: 1rem; font-size: .92rem; }
    .slide { grid-template-columns: 1fr; }
    .slide-date { flex-direction: row; gap: .75rem; padding: 1rem; }
    .slide-date .day { font-size: 2.6rem; }
    .slide-date .month, .slide-date .weekday { margin: 0; }
    .event { grid-template-columns: 62px 1fr; gap: .9rem; }
    .actions .btn { width: 100%; }
    .dot { width: 22px; } .dot[aria-current="true"] { width: 36px; }
  }

  @media (prefers-reduced-motion: reduce) {
    html { scroll-behavior: auto; }
    .track, .dot, .btn { transition: none; }
  }
</style>
</head>

<body>

<header class="topbar">
  <div class="wrap">
    <a class="brand" href="#inicio" id="brandName">Homens de <span>Fé</span></a>
    <nav class="nav" aria-label="Principal">
      <a href="#eventos">Próximos eventos</a>
      <a href="#agenda">Agenda</a>
    </nav>
  </div>
</header>

<main id="inicio">

  <!-- PALAVRA DO DIA + AÇÕES -->
  <section class="hero" aria-labelledby="verseText">
    <div class="wrap">
      <p class="hero-kicker">Palavra do dia, <strong id="verseDate"></strong></p>
      <blockquote style="margin:0">
        <p class="verse" id="verseText"></p>
        <p class="verse-ref" id="verseRef"></p>
      </blockquote>

      <p class="hero-intro" id="heroIntro"></p>

      <div class="actions">
        <a class="btn btn-primary" id="btnSignup" href="#" target="_blank" rel="noopener">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M19 8v6M22 11h-6"/></svg>
          Quero fazer parte do grupo
        </a>
        <button class="btn btn-ghost" id="btnPrayer" type="button">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 21s-7-4.5-9.5-9A5.5 5.5 0 0 1 12 6a5.5 5.5 0 0 1 9.5 6c-2.5 4.5-9.5 9-9.5 9z"/></svg>
          Pedir oração
        </button>
        <a class="btn btn-ghost" id="btnContact" href="#" target="_blank" rel="noopener">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M21 11.5a8.4 8.4 0 0 1-12.4 7.4L3 20.5l1.7-5.4A8.5 8.5 0 1 1 21 11.5z"/></svg>
          Fale conosco
        </a>
      </div>
    </div>
  </section>

  <!-- PRÓXIMOS EVENTOS (BANNER) -->
  <section class="block alt" id="eventos" aria-labelledby="eventosTitulo">
    <div class="wrap">
      <div class="section-head">
        <h2 id="eventosTitulo">Próximos eventos</h2>
        <p>Anote na agenda e convide um amigo.</p>
      </div>
      <div class="carousel" id="carousel" role="region" aria-roledescription="carrossel" aria-label="Próximos eventos">
        <div class="viewport"><div class="track" id="track" aria-live="off"></div></div>
        <div class="controls">
          <div class="dots" id="dots"></div>
          <div class="arrows">
            <button class="arrow" id="prev" type="button" aria-label="Evento anterior">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M15 18l-6-6 6-6"/></svg>
            </button>
            <button class="arrow" id="next" type="button" aria-label="Próximo evento">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M9 6l6 6-6 6"/></svg>
            </button>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- AGENDA DO ANO -->
  <section class="block" id="agenda" aria-labelledby="agendaTitulo">
    <div class="wrap">
      <div class="section-head">
        <h2 id="agendaTitulo">Agenda do ano</h2>
        <p>Todos os encontros, retiros e ações do grupo.</p>
      </div>
      <div class="years" id="years" role="group" aria-label="Escolher ano"></div>
      <div id="agendaList"></div>
    </div>
  </section>
</main>

<footer id="contato">
  <div class="wrap">
    <div class="foot-grid">
      <div>
        <h2>Acompanhe o grupo no Instagram</h2>
        <p id="igHandle"></p>
      </div>
      <a class="btn btn-primary" id="btnInstagram" href="#" target="_blank" rel="noopener">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3" y="3" width="18" height="18" rx="5"/><circle cx="12" cy="12" r="4"/><circle cx="17.5" cy="6.5" r=".6" fill="currentColor"/></svg>
        Abrir o Instagram
      </a>
    </div>
    <p class="copy" id="copy"></p>
  </div>
</footer>

<!-- PEDIDO DE ORAÇÃO -->
<dialog id="prayerDialog" aria-labelledby="prayerTitle">
  <div class="dlg">
    <div class="dlg-head">
      <h2 id="prayerTitle">Pedido de oração</h2>
      <button class="close" type="button" id="closePrayer" aria-label="Fechar">×</button>
    </div>

    <form id="prayerForm" novalidate>
      <p class="lead">Escreva com liberdade. Vamos orar por você e por sua família.</p>
      <div class="field">
        <label for="prayerName">Seu nome (opcional)</label>
        <input type="text" id="prayerName" name="nome" autocomplete="name" maxlength="80">
      </div>
      <div class="field">
        <label for="prayerText">Seu pedido</label>
        <textarea id="prayerText" name="pedido" maxlength="1500" required aria-describedby="prayerCount"></textarea>
        <div class="hint"><span>Você pode escrever sem se identificar.</span><span id="prayerCount">0 / 1500</span></div>
      </div>
      <div class="dlg-actions">
        <button class="btn btn-primary" type="submit" id="prayerSubmit">Enviar pedido</button>
        <button class="btn btn-ghost" type="button" id="cancelPrayer">Cancelar</button>
      </div>
      <p class="status" id="prayerStatus" role="status" aria-live="polite"></p>
    </form>

    <div class="thanks" id="prayerThanks" hidden>
      <h3 id="thanksTitle">Pedido enviado</h3>
      <p id="thanksText">Estaremos orando por você.</p>
      <button class="btn btn-primary" type="button" id="donePrayerBtn">Fechar</button>
    </div>
  </div>
</dialog>

<script>
/* =====================================================================
   CONFIGURAÇÃO: edite apenas esta parte para personalizar a página
   ===================================================================== */
const CONFIG = {
  groupName: "Homens de Fé",
  churchName: "Igreja Exemplo",

  // Link do formulário do Google já existente (cadastro no grupo)
  signupUrl: "https://forms.gle/COLE-O-LINK-AQUI",

  // WhatsApp com código do país + DDD + número, só dígitos. Ex.: 5511999998888
  whatsapp: "5511999999999",
  whatsappMessage: "Olá! Vim pelo site do grupo de homens e gostaria de falar com vocês.",

  // Instagram
  instagramUrl: "https://www.instagram.com/SEU_PERFIL/",
  instagramHandle: "@seu_perfil",

  // Pedidos de oração: endereço do Formspree (ex.: "https://formspree.io/f/abcdwxyz").
  // Se deixar vazio, o pedido é enviado pelo WhatsApp do grupo.
  prayerEndpoint: ""
};

/* Eventos: date no formato AAAA-MM-DD. Pode adicionar, remover e editar à vontade. */
const EVENTS = [
  { date: "2026-12-19", time: "19h30", title: "Confraternização de fim de ano", place: "Salão da igreja", desc: "Jantar, testemunhos e um tempo de gratidão pelo ano que passou. Traga a família." },
  { date: "2027-01-16", time: "8h", title: "Café da manhã de início de ano", place: "Salão da igreja", desc: "Planejamento do ano e oração pelas metas do grupo." },
  { date: "2027-02-20", time: "19h", title: "Encontro mensal", place: "Sala 3", desc: "Estudo bíblico e partilha. Tema: o homem como líder-servo." },
  { date: "2027-03-27", time: "6h", title: "Vigília de oração", place: "Templo principal", desc: "Uma madrugada de oração pelas famílias, pela igreja e pelo país." },
  { date: "2027-04-17", time: "9h", title: "Mutirão de serviço", place: "A combinar", desc: "Dia de servir a comunidade com as mãos. Traga ferramentas e disposição." },
  { date: "2027-05-22", time: "19h", title: "Encontro mensal", place: "Sala 3", desc: "Estudo bíblico e partilha. Tema: pais que abençoam." },
  { date: "2027-06-19", time: "12h", title: "Churrasco dos homens", place: "Sítio de um irmão", desc: "Comunhão, esporte e conversa de homem para homem." },
  { date: "2027-08-14", time: "19h", title: "Encontro mensal", place: "Sala 3", desc: "Estudo bíblico e partilha. Tema: integridade no trabalho." },
  { date: "2027-09-24", time: "sexta, 19h", title: "Retiro de homens (abertura)", place: "Chácara do retiro", desc: "Três dias de palavra, oração e comunhão. Vagas limitadas." },
  { date: "2027-10-16", time: "19h", title: "Encontro mensal", place: "Sala 3", desc: "Estudo bíblico e partilha. Tema: perseverança." },
  { date: "2027-11-20", time: "9h", title: "Café com propósito", place: "Salão da igreja", desc: "Manhã de louvor, palavra e batizados de novos irmãos." },
  { date: "2027-12-18", time: "19h30", title: "Confraternização de fim de ano", place: "Salão da igreja", desc: "Encerramento do ano com gratidão e comunhão." }
];

/* Versículos da Palavra do dia: um por dia, em rodízio (Almeida Revista e Corrigida). */
const VERSES = [
  { t: "Não to mandei eu? Esforça-te, e tem bom ânimo; não pasmes, nem te espantes, porque o Senhor teu Deus é contigo, por onde quer que andares.", r: "Josué 1:9" },
  { t: "Posso todas as coisas em Cristo que me fortalece.", r: "Filipenses 4:13" },
  { t: "Confia no Senhor de todo o teu coração e não te estribes no teu próprio entendimento.", r: "Provérbios 3:5" },
  { t: "O Senhor é o meu pastor, nada me faltará.", r: "Salmos 23:1" },
  { t: "Não temas, porque eu sou contigo; não te assombres, porque eu sou teu Deus; eu te fortaleço, e te ajudo, e te sustento.", r: "Isaías 41:10" },
  { t: "Vigiai, estai firmes na fé, portai-vos varonilmente, e fortalecei-vos. Todas as vossas coisas sejam feitas com amor.", r: "1 Coríntios 16:13-14" },
  { t: "Eu e a minha casa serviremos ao Senhor.", r: "Josué 24:15" },
  { t: "Como o ferro com o ferro se afia, assim o homem afia o rosto do seu amigo.", r: "Provérbios 27:17" },
  { t: "Melhor é serem dois do que um, porque têm melhor paga do seu trabalho. Porque se caírem, um levantará o seu companheiro.", r: "Eclesiastes 4:9-10" },
  { t: "Mas buscai primeiro o reino de Deus, e a sua justiça, e todas essas coisas vos serão acrescentadas.", r: "Mateus 6:33" },
  { t: "E não vos conformeis com este mundo, mas transformai-vos pela renovação do vosso entendimento.", r: "Romanos 12:2" },
  { t: "E não nos cansemos de fazer bem, porque a seu tempo ceifaremos, se não houvermos desfalecido.", r: "Gálatas 6:9" },
  { t: "O meu socorro vem do Senhor, que fez o céu e a terra.", r: "Salmos 121:2" },
  { t: "E, se algum de vós tem falta de sabedoria, peça-a a Deus, que a todos dá liberalmente, e o não lança em rosto, e ser-lhe-á dada.", r: "Tiago 1:5" },
  { t: "Vós, maridos, amai vossas mulheres, como também Cristo amou a igreja, e a si mesmo se entregou por ela.", r: "Efésios 5:25" },
  { t: "No demais, irmãos meus, fortalecei-vos no Senhor e na força do seu poder.", r: "Efésios 6:10" },
  { t: "Entrega o teu caminho ao Senhor; confia nele, e ele o fará.", r: "Salmos 37:5" },
  { t: "Ensina a criança no caminho em que deve andar, e, até quando envelhecer, não se desviará dele.", r: "Provérbios 22:6" },
  { t: "E, tudo quanto fizerdes, fazei-o de coração, como ao Senhor, e não aos homens.", r: "Colossenses 3:23" },
  { t: "Porque Deus não nos deu o espírito de temor, mas de fortaleza, e de amor, e de moderação.", r: "2 Timóteo 1:7" },
  { t: "Deus é o nosso refúgio e fortaleza, socorro bem presente na angústia.", r: "Salmos 46:1" },
  { t: "Eu sou a videira, vós as varas; quem está em mim, e eu nele, esse dá muito fruto; porque sem mim nada podeis fazer.", r: "João 15:5" },
  { t: "Vinde a mim, todos os que estais cansados e oprimidos, e eu vos aliviarei.", r: "Mateus 11:28" },
  { t: "Sobre tudo o que se deve guardar, guarda o teu coração, porque dele procedem as saídas da vida.", r: "Provérbios 4:23" },
  { t: "Lançando sobre ele toda a vossa ansiedade, porque ele tem cuidado de vós.", r: "1 Pedro 5:7" },
  { t: "Os que esperam no Senhor renovarão as suas forças, subirão com asas como águias; correrão, e não se cansarão; caminharão, e não se fatigarão.", r: "Isaías 40:31" },
  { t: "Que pratiques a justiça, e ames a misericórdia, e andes humildemente com o teu Deus.", r: "Miqueias 6:8" },
  { t: "Oh! Quão bom e quão suave é que os irmãos vivam em união!", r: "Salmos 133:1" },
  { t: "E sede cumpridores da palavra, e não somente ouvintes, enganando-vos a vós mesmos.", r: "Tiago 1:22" },
  { t: "E sabemos que todas as coisas contribuem juntamente para o bem daqueles que amam a Deus.", r: "Romanos 8:28" }
];

/* =====================================================================
   CÓDIGO DA PÁGINA (não precisa mexer daqui para baixo)
   ===================================================================== */
const $ = (s) => document.querySelector(s);
const el = (tag, cls, text) => {
  const n = document.createElement(tag);
  if (cls) n.className = cls;
  if (text !== undefined) n.textContent = text;
  return n;
};

const today = new Date(); today.setHours(0, 0, 0, 0);
const parseDate = (s) => { const [y, m, d] = s.split("-").map(Number); return new Date(y, m - 1, d); };
const fmtLong = new Intl.DateTimeFormat("pt-BR", { day: "numeric", month: "long" });
const fmtMonth = new Intl.DateTimeFormat("pt-BR", { month: "long" });
const fmtMonthShort = new Intl.DateTimeFormat("pt-BR", { month: "short" });
const fmtWeek = new Intl.DateTimeFormat("pt-BR", { weekday: "long" });
const fmtWeekShort = new Intl.DateTimeFormat("pt-BR", { weekday: "short" });
const daysUntil = (d) => Math.round((d - today) / 864e5);

const waLink = (msg) => `https://wa.me/${CONFIG.whatsapp}?text=${encodeURIComponent(msg)}`;

/* ---------- Textos e links ---------- */
document.title = `${CONFIG.groupName} | ${CONFIG.churchName}`;
const brand = $("#brandName");
brand.textContent = "";
const parts = CONFIG.groupName.split(" ");
brand.append(parts.slice(0, -1).join(" ") + (parts.length > 1 ? " " : ""));
brand.append(Object.assign(el("span"), { textContent: parts[parts.length - 1] }));

$("#heroIntro").textContent = `Grupo de homens da ${CONFIG.churchName}. Venha caminhar com irmãos que oram, estudam a Palavra e se apoiam no dia a dia.`;
$("#btnSignup").href = CONFIG.signupUrl;
$("#btnContact").href = waLink(CONFIG.whatsappMessage);
$("#btnInstagram").href = CONFIG.instagramUrl;
$("#igHandle").textContent = CONFIG.instagramHandle;
$("#copy").textContent = `© ${today.getFullYear()} ${CONFIG.groupName}, ${CONFIG.churchName}.`;

/* ---------- Palavra do dia ---------- */
(function verseOfTheDay() {
  const startOfYear = new Date(today.getFullYear(), 0, 0);
  const dayOfYear = Math.floor((today - startOfYear) / 864e5);
  const v = VERSES[dayOfYear % VERSES.length];
  $("#verseText").textContent = `“${v.t}”`;
  $("#verseRef").textContent = v.r;
  $("#verseDate").textContent = fmtLong.format(today);
})();

/* ---------- Eventos ---------- */
const events = EVENTS.map((e) => ({ ...e, d: parseDate(e.date) })).sort((a, b) => a.d - b.d);
const upcoming = events.filter((e) => e.d >= today);

/* ---------- Carrossel ---------- */
(function carousel() {
  const track = $("#track");
  const dots = $("#dots");
  const list = upcoming.slice(0, 6);
  const carouselEl = $("#carousel");

  if (!list.length) {
    carouselEl.replaceWith(Object.assign(el("div", "empty"), {
      textContent: "Ainda não há eventos marcados. Volte em breve ou siga o grupo no Instagram."
    }));
    return;
  }

  const chipText = (d) => {
    const n = daysUntil(d);
    if (n === 0) return "É hoje";
    if (n === 1) return "É amanhã";
    return `Faltam ${n} dias`;
  };

  list.forEach((e, i) => {
    const slide = el("article", "slide");
    slide.setAttribute("role", "group");
    slide.setAttribute("aria-roledescription", "slide");
    slide.setAttribute("aria-label", `${i + 1} de ${list.length}`);

    const date = el("div", "slide-date");
    date.append(
      el("span", "day", String(e.d.getDate())),
      el("span", "month", fmtMonthShort.format(e.d).replace(".", "")),
      el("span", "weekday", fmtWeek.format(e.d))
    );

    const body = el("div", "slide-body");
    body.append(
      el("span", "chip", chipText(e.d)),
      el("h3", "", e.title),
      el("p", "slide-meta", [e.time, e.place].filter(Boolean).join(", ")),
      el("p", "slide-desc", e.desc || "")
    );
    slide.append(date, body);
    track.append(slide);

    const dot = el("button", "dot");
    dot.type = "button";
    dot.setAttribute("aria-label", `Ir para o evento ${i + 1}: ${e.title}`);
    dot.addEventListener("click", () => { go(i); restart(); });
    dots.append(dot);
  });

  let idx = 0, timer = null;
  const slides = [...track.children];
  const dotEls = [...dots.children];
  const reduced = matchMedia("(prefers-reduced-motion: reduce)").matches;

  function go(n) {
    idx = (n + list.length) % list.length;
    track.style.transform = `translateX(-${idx * 100}%)`;
    slides.forEach((s, i) => { s.inert = i !== idx; });
    dotEls.forEach((d, i) => d.setAttribute("aria-current", String(i === idx)));
  }
  const start = () => { if (!reduced && list.length > 1) timer = setInterval(() => go(idx + 1), 7000); };
  const stop = () => { clearInterval(timer); timer = null; };
  const restart = () => { stop(); start(); };

  $("#prev").addEventListener("click", () => { go(idx - 1); restart(); });
  $("#next").addEventListener("click", () => { go(idx + 1); restart(); });
  carouselEl.addEventListener("mouseenter", stop);
  carouselEl.addEventListener("mouseleave", start);
  carouselEl.addEventListener("focusin", stop);
  carouselEl.addEventListener("focusout", start);
  carouselEl.addEventListener("keydown", (ev) => {
    if (ev.key === "ArrowLeft") { go(idx - 1); }
    if (ev.key === "ArrowRight") { go(idx + 1); }
  });

  // Gesto de deslizar no celular
  let x0 = null;
  carouselEl.addEventListener("touchstart", (ev) => { x0 = ev.touches[0].clientX; stop(); }, { passive: true });
  carouselEl.addEventListener("touchend", (ev) => {
    if (x0 === null) return;
    const dx = ev.changedTouches[0].clientX - x0;
    if (Math.abs(dx) > 50) go(idx + (dx < 0 ? 1 : -1));
    x0 = null; start();
  });

  if (list.length < 2) { $("#prev").hidden = true; $("#next").hidden = true; dots.hidden = true; }
  go(0);
  start();
})();

/* ---------- Agenda ---------- */
(function agenda() {
  const years = [...new Set(events.map((e) => e.d.getFullYear()))];
  const yearsEl = $("#years");
  const listEl = $("#agendaList");
  const nextEvent = upcoming[0];
  let active = nextEvent ? nextEvent.d.getFullYear() : years[years.length - 1];

  if (!events.length) {
    listEl.append(Object.assign(el("div", "empty"), { textContent: "A agenda deste ano ainda está sendo montada." }));
    return;
  }

  function render() {
    yearsEl.textContent = "";
    years.forEach((y) => {
      const b = el("button", "year-btn", String(y));
      b.type = "button";
      b.setAttribute("aria-pressed", String(y === active));
      b.addEventListener("click", () => { active = y; render(); });
      yearsEl.append(b);
    });
    yearsEl.hidden = years.length < 2;

    listEl.textContent = "";
    const byMonth = new Map();
    events.filter((e) => e.d.getFullYear() === active).forEach((e) => {
      const m = e.d.getMonth();
      if (!byMonth.has(m)) byMonth.set(m, []);
      byMonth.get(m).push(e);
    });

    byMonth.forEach((items, m) => {
      const group = el("div", "month");
      group.append(el("h3", "", fmtMonth.format(new Date(active, m, 1))));
      items.forEach((e) => {
        const row = el("div", "event");
        if (e.d < today) row.classList.add("past");
        if (e === nextEvent) row.classList.add("next");
        const dt = el("div", "event-date");
        dt.append(el("div", "d", String(e.d.getDate())), el("div", "w", fmtWeekShort.format(e.d).replace(".", "")));
        const info = el("div");
        info.append(
          el("h4", "", e.title),
          el("p", "meta", [e.time, e.place].filter(Boolean).join(", "))
        );
        if (e.desc) info.append(el("p", "desc", e.desc));
        row.append(dt, info);
        group.append(row);
      });
      listEl.append(group);
    });
  }
  render();
})();

/* ---------- Pedido de oração ---------- */
(function prayer() {
  const dlg = $("#prayerDialog");
  const form = $("#prayerForm");
  const text = $("#prayerText");
  const name = $("#prayerName");
  const count = $("#prayerCount");
  const status = $("#prayerStatus");
  const thanks = $("#prayerThanks");
  const submit = $("#prayerSubmit");

  const open = () => {
    form.hidden = false; thanks.hidden = true; status.textContent = ""; status.className = "status";
    dlg.showModal(); text.focus();
  };
  const close = () => dlg.close();

  $("#btnPrayer").addEventListener("click", open);
  $("#closePrayer").addEventListener("click", close);
  $("#cancelPrayer").addEventListener("click", close);
  $("#donePrayerBtn").addEventListener("click", close);
  dlg.addEventListener("click", (ev) => { if (ev.target === dlg) close(); });

  text.addEventListener("input", () => { count.textContent = `${text.value.length} / ${text.maxLength}`; });

  function showThanks(title, msg) {
    form.hidden = true; thanks.hidden = false;
    $("#thanksTitle").textContent = title;
    $("#thanksText").textContent = msg;
    form.reset(); count.textContent = `0 / ${text.maxLength}`;
  }

  form.addEventListener("submit", async (ev) => {
    ev.preventDefault();
    const pedido = text.value.trim();
    const nome = name.value.trim();
    status.className = "status";

    if (!pedido) {
      status.textContent = "Escreva seu pedido antes de enviar.";
      status.classList.add("error");
      text.focus();
      return;
    }

    // Sem endpoint configurado: envia pelo WhatsApp do grupo
    if (!CONFIG.prayerEndpoint) {
      const msg = `Pedido de oração${nome ? " de " + nome : ""}:\n\n${pedido}`;
      window.open(waLink(msg), "_blank", "noopener");
      showThanks("Quase lá", "Abrimos o WhatsApp com o seu pedido pronto. Toque em enviar para concluir.");
      return;
    }

    submit.disabled = true;
    status.textContent = "Enviando…";
    try {
      const res = await fetch(CONFIG.prayerEndpoint, {
        method: "POST",
        headers: { "Content-Type": "application/json", "Accept": "application/json" },
        body: JSON.stringify({ nome: nome || "Anônimo", pedido, origem: CONFIG.groupName })
      });
      if (!res.ok) throw new Error("HTTP " + res.status);
      showThanks("Pedido enviado", "Recebemos o seu pedido. Estaremos orando por você.");
    } catch (err) {
      status.textContent = "Não foi possível enviar agora. Tente de novo ou use o botão Fale conosco.";
      status.classList.add("error");
    } finally {
      submit.disabled = false;
    }
  });
})();
</script>
</body>
</html>
