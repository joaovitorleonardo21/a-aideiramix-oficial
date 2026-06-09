<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<meta name="robots" content="noindex"/>
<title>Painel do Dono — AçaíDeira Mix</title>
<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800;900&family=Fredoka+One&display=swap" rel="stylesheet"/>
<style>
:root{
  --roxo-escuro:#2B004D;
  --roxo-medio:#5B1FA6;
  --verde:#8BCF3F;
  --verde-dark:#6aaa28;
  --branco:#FFFFFF;
  --sombra:0 4px 20px rgba(43,0,77,0.12);
}
*{margin:0;padding:0;box-sizing:border-box}
body{font-family:'Nunito',sans-serif;background:#f0eaf8;color:#222;min-height:100vh}
/* LOGIN */
.login-screen{min-height:100vh;display:flex;align-items:center;justify-content:center;background:linear-gradient(135deg,var(--roxo-escuro),var(--roxo-medio))}
.login-box{background:#fff;border-radius:24px;padding:40px 36px;width:min(380px,94vw);box-shadow:0 8px 40px rgba(0,0,0,0.25)}
.login-logo{font-family:'Fredoka One',sans-serif;font-size:1.8rem;color:var(--roxo-escuro);text-align:center;margin-bottom:4px}
.login-logo span{color:var(--verde)}
.login-sub{text-align:center;color:#888;font-size:0.88rem;margin-bottom:28px}
.login-form label{display:block;font-weight:700;font-size:0.85rem;color:var(--roxo-escuro);margin-bottom:6px}
.login-form input{width:100%;border:2px solid #e0d0f0;border-radius:12px;padding:12px 14px;font-family:'Nunito',sans-serif;font-size:0.95rem;outline:none;margin-bottom:14px;transition:border 0.2s}
.login-form input:focus{border-color:var(--roxo-medio)}
.login-btn{width:100%;background:var(--roxo-medio);color:#fff;border:none;border-radius:14px;padding:14px;font-family:'Nunito',sans-serif;font-weight:800;font-size:1rem;cursor:pointer;transition:background 0.2s;margin-top:4px}
.login-btn:hover{background:var(--roxo-escuro)}
.login-err{background:#fee;border:1px solid #e74c3c;color:#c0392b;border-radius:10px;padding:10px 14px;font-size:0.85rem;margin-bottom:14px;display:none}
/* DASH */
.dash-hidden{display:none!important}
/* SIDEBAR */
.layout{display:flex;min-height:100vh}
.sidebar{width:220px;background:var(--roxo-escuro);flex-shrink:0;display:flex;flex-direction:column;position:fixed;top:0;left:0;bottom:0;z-index:50;transform:translateX(-100%);transition:transform 0.3s}
.sidebar.open{transform:translateX(0)}
@media(min-width:768px){.sidebar{transform:translateX(0);position:sticky;top:0;height:100vh}}
.sidebar-logo{padding:24px 20px;font-family:'Fredoka One',sans-serif;font-size:1.4rem;color:var(--verde);border-bottom:1px solid rgba(255,255,255,0.1)}
.sidebar-logo span{color:#fff}
.nav-items{flex:1;padding:12px 0}
.nav-item{display:flex;align-items:center;gap:10px;padding:12px 20px;color:rgba(255,255,255,0.75);cursor:pointer;transition:all 0.2s;font-weight:700;font-size:0.9rem;border-left:3px solid transparent}
.nav-item:hover{color:#fff;background:rgba(255,255,255,0.07)}
.nav-item.active{color:#fff;background:rgba(139,207,63,0.15);border-left-color:var(--verde)}
.nav-item .icon{font-size:1.1rem;width:22px;text-align:center}
.sidebar-foot{padding:16px 20px;border-top:1px solid rgba(255,255,255,0.1)}
.logout-btn{width:100%;background:rgba(255,255,255,0.1);color:rgba(255,255,255,0.7);border:none;border-radius:10px;padding:10px;font-family:'Nunito',sans-serif;font-weight:700;cursor:pointer;font-size:0.85rem;transition:all 0.2s}
.logout-btn:hover{background:rgba(255,255,255,0.2);color:#fff}
/* TOPBAR */
.main{flex:1;display:flex;flex-direction:column;overflow:hidden;margin-left:0}
@media(min-width:768px){.main{margin-left:220px}}
.topbar{background:#fff;padding:14px 20px;display:flex;align-items:center;justify-content:space-between;box-shadow:0 2px 8px rgba(0,0,0,0.06);position:sticky;top:0;z-index:40}
.topbar-title{font-family:'Fredoka One',sans-serif;font-size:1.3rem;color:var(--roxo-escuro)}
.menu-toggle{display:flex;flex-direction:column;gap:4px;background:none;border:none;cursor:pointer;padding:4px}
.menu-toggle span{display:block;width:22px;height:2px;background:var(--roxo-escuro);border-radius:2px}
@media(min-width:768px){.menu-toggle{display:none}}
.overlay-mob{display:none;position:fixed;inset:0;background:rgba(0,0,0,0.4);z-index:49}
/* CONTENT */
.content{padding:24px 20px;flex:1;overflow-y:auto}
/* CARDS DE STATS */
.stats-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:14px;margin-bottom:28px}
@media(min-width:600px){.stats-grid{grid-template-columns:repeat(4,1fr)}}
.stat-card{background:#fff;border-radius:16px;padding:18px;box-shadow:var(--sombra)}
.stat-label{font-size:0.78rem;color:#888;font-weight:700;text-transform:uppercase;letter-spacing:0.5px;margin-bottom:6px}
.stat-val{font-family:'Fredoka One',sans-serif;font-size:1.6rem;color:var(--roxo-escuro)}
.stat-sub{font-size:0.78rem;color:var(--verde);font-weight:700;margin-top:4px}
/* SECTIONS */
.page{display:none}
.page.active{display:block}
.section-header{display:flex;align-items:center;justify-content:space-between;margin-bottom:20px;flex-wrap:wrap;gap:10px}
.section-header h2{font-family:'Fredoka One',sans-serif;font-size:1.4rem;color:var(--roxo-escuro)}
.btn-green{background:var(--verde);color:#fff;border:none;border-radius:12px;padding:10px 20px;font-family:'Nunito',sans-serif;font-weight:800;font-size:0.9rem;cursor:pointer;transition:background 0.2s}
.btn-green:hover{background:var(--verde-dark)}
.btn-purple{background:var(--roxo-medio);color:#fff;border:none;border-radius:12px;padding:9px 18px;font-family:'Nunito',sans-serif;font-weight:800;font-size:0.85rem;cursor:pointer;transition:background 0.2s}
.btn-purple:hover{background:var(--roxo-escuro)}
.btn-red{background:#e74c3c;color:#fff;border:none;border-radius:10px;padding:7px 14px;font-family:'Nunito',sans-serif;font-weight:800;font-size:0.82rem;cursor:pointer}
/* ORDERS */
.orders-list{display:flex;flex-direction:column;gap:14px}
.order-card{background:#fff;border-radius:16px;padding:18px;box-shadow:var(--sombra)}
.order-head{display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:8px;margin-bottom:10px}
.order-id{font-weight:800;color:var(--roxo-escuro);font-size:0.95rem}
.order-date{font-size:0.78rem;color:#888}
.order-name{font-weight:700;font-size:0.9rem;color:#444}
.order-items{font-size:0.82rem;color:#666;margin:6px 0;line-height:1.7}
.order-total{font-family:'Fredoka One',sans-serif;color:var(--verde-dark);font-size:1.1rem}
.order-status{display:flex;align-items:center;gap:8px;margin-top:10px;flex-wrap:wrap}
.status-badge{display:inline-block;border-radius:30px;padding:4px 12px;font-size:0.78rem;font-weight:800;text-transform:uppercase;letter-spacing:0.5px}
.s-novo{background:#fff3cd;color:#856404}
.s-pago{background:#d4edda;color:#155724}
.s-preparo{background:#cce5ff;color:#004085}
.s-saiu{background:#e2cfff;color:#4a1090}
.s-entregue{background:#d4edda;color:#155724}
.s-cancelado{background:#f8d7da;color:#721c24}
select.status-sel{border:2px solid #e0d0f0;border-radius:10px;padding:6px 10px;font-family:'Nunito',sans-serif;font-weight:700;font-size:0.83rem;color:var(--roxo-escuro);outline:none;cursor:pointer;background:#faf6ff}
/* MENU EDITOR */
.menu-tabs{display:flex;gap:8px;margin-bottom:20px;flex-wrap:wrap}
.menu-tab{border:2px solid #e0d0f0;border-radius:30px;padding:7px 16px;font-weight:700;font-size:0.82rem;cursor:pointer;background:#fff;color:#666;transition:all 0.2s}
.menu-tab.active{background:var(--roxo-medio);color:#fff;border-color:var(--roxo-medio)}
.menu-tab-content{display:none}
.menu-tab-content.active{display:block}
.item-list{display:flex;flex-direction:column;gap:10px;margin-bottom:16px}
.item-row{background:#fff;border-radius:12px;padding:12px 16px;display:flex;align-items:center;gap:12px;box-shadow:var(--sombra)}
.item-name-edit{flex:1;border:2px solid #e0d0f0;border-radius:10px;padding:7px 12px;font-family:'Nunito',sans-serif;font-size:0.9rem;outline:none;background:#faf6ff}
.item-name-edit:focus{border-color:var(--roxo-medio)}
.item-price-edit{width:80px;border:2px solid #e0d0f0;border-radius:10px;padding:7px 10px;font-family:'Fredoka One',sans-serif;font-size:0.95rem;color:var(--verde-dark);outline:none;text-align:right;background:#faf6ff}
.item-price-edit:focus{border-color:var(--verde)}
.add-item-row{display:flex;gap:8px;flex-wrap:wrap;margin-top:8px}
.add-input{flex:1;min-width:140px;border:2px solid #e0d0f0;border-radius:10px;padding:8px 12px;font-family:'Nunito',sans-serif;font-size:0.9rem;outline:none}
.add-input:focus{border-color:var(--verde)}
.price-input{width:90px;border:2px solid #e0d0f0;border-radius:10px;padding:8px 10px;font-family:'Nunito',sans-serif;font-size:0.9rem;outline:none;text-align:right}
/* SIZE EDITOR */
.size-row{background:#fff;border-radius:12px;padding:14px 16px;display:flex;align-items:center;gap:10px;flex-wrap:wrap;box-shadow:var(--sombra);margin-bottom:10px}
.size-lbl{font-weight:800;color:var(--roxo-escuro);min-width:50px}
/* FATURAMENTO */
.fat-cards{display:grid;grid-template-columns:repeat(2,1fr);gap:14px;margin-bottom:24px}
@media(min-width:600px){.fat-cards{grid-template-columns:repeat(3,1fr)}}
.fat-card{background:#fff;border-radius:16px;padding:20px;box-shadow:var(--sombra);text-align:center}
.fat-icon{font-size:2rem;margin-bottom:8px}
.fat-label{font-size:0.78rem;color:#888;font-weight:700;text-transform:uppercase;margin-bottom:4px}
.fat-val{font-family:'Fredoka One',sans-serif;font-size:1.8rem;color:var(--roxo-escuro)}
.fat-sub{font-size:0.8rem;color:var(--verde);font-weight:700}
.fat-orders-list{display:flex;flex-direction:column;gap:10px}
.fat-row{background:#fff;border-radius:12px;padding:12px 16px;box-shadow:var(--sombra);display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:8px}
.fat-row-name{font-weight:700;font-size:0.9rem}
.fat-row-val{font-family:'Fredoka One',sans-serif;color:var(--verde-dark)}
/* TOAST */
.toast{position:fixed;bottom:24px;left:50%;transform:translateX(-50%) translateY(20px);background:var(--roxo-escuro);color:#fff;border-radius:30px;padding:12px 24px;font-weight:700;font-size:0.9rem;z-index:999;opacity:0;transition:all 0.3s;pointer-events:none;white-space:nowrap}
.toast.show{opacity:1;transform:translateX(-50%) translateY(0)}
/* MODAL */
.modal-overlay{position:fixed;inset:0;background:rgba(0,0,0,0.5);z-index:200;display:none;align-items:center;justify-content:center}
.modal-overlay.open{display:flex}
.mini-modal{background:#fff;border-radius:20px;padding:28px 24px;width:min(380px,92vw);box-shadow:0 8px 40px rgba(0,0,0,0.2)}
.mini-title{font-family:'Fredoka One',sans-serif;font-size:1.2rem;color:var(--roxo-escuro);margin-bottom:16px}
.mini-input{width:100%;border:2px solid #e0d0f0;border-radius:12px;padding:11px 14px;font-family:'Nunito',sans-serif;font-size:0.95rem;outline:none;margin-bottom:10px}
.mini-input:focus{border-color:var(--roxo-medio)}
.mini-btn-row{display:flex;gap:8px;margin-top:4px}
/* CHIP LIST EDITOR */
.chip-editor{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:12px}
.chip-edit{border:2px solid #e0d0f0;border-radius:30px;padding:6px 10px 6px 14px;display:flex;align-items:center;gap:6px;background:#fff;font-size:0.85rem;font-weight:700}
.chip-del{background:none;border:none;cursor:pointer;color:#e74c3c;font-size:1rem;line-height:1;padding:0 2px}
.chip-del:hover{color:#c0392b}
</style>
</head>
<body>

<!-- LOGIN SCREEN -->
<div id="login-screen" class="login-screen">
  <div class="login-box">
    <div class="login-logo">Açaí<span>Deira</span> Mix</div>
    <div class="login-sub">🔒 Painel Administrativo</div>
    <div class="login-err" id="login-err">Usuário ou senha incorretos.</div>
    <div class="login-form">
      <label>Usuário</label>
      <input type="text" id="login-user" placeholder="admin" autocomplete="username"/>
      <label>Senha</label>
      <input type="password" id="login-pass" placeholder="••••••••" autocomplete="current-password" onkeydown="if(event.key==='Enter')doLogin()"/>
      <button class="login-btn" onclick="doLogin()">Entrar →</button>
    </div>
    <p style="text-align:center;font-size:0.75rem;color:#aaa;margin-top:16px">Credenciais padrão: admin / acaideira2025</p>
  </div>
</div>

<!-- DASHBOARD -->
<div id="dashboard" class="dash-hidden">
  <!-- SIDEBAR -->
  <div class="layout">
    <div class="sidebar" id="sidebar">
      <div class="sidebar-logo">Açaí<span>Deira</span></div>
      <div class="nav-items">
        <div class="nav-item active" onclick="showPage('home')" id="nav-home"><span class="icon">📊</span> Dashboard</div>
        <div class="nav-item" onclick="showPage('pedidos')" id="nav-pedidos"><span class="icon">🧾</span> Pedidos</div>
        <div class="nav-item" onclick="showPage('cardapio')" id="nav-cardapio"><span class="icon">🍧</span> Cardápio</div>
        <div class="nav-item" onclick="showPage('faturamento')" id="nav-faturamento"><span class="icon">💰</span> Faturamento</div>
        <div class="nav-item" onclick="showPage('config')" id="nav-config"><span class="icon">⚙️</span> Configurações</div>
      </div>
      <div class="sidebar-foot">
        <button class="logout-btn" onclick="doLogout()">🚪 Sair</button>
      </div>
    </div>

    <div class="main">
      <div class="topbar">
        <button class="menu-toggle" onclick="toggleSidebar()"><span></span><span></span><span></span></button>
        <div class="topbar-title" id="topbar-title">Dashboard</div>
        <a href="index.html" target="_blank" style="font-size:0.82rem;color:var(--roxo-medio);font-weight:700;text-decoration:none">👁 Ver site do cliente</a>
      </div>
      <div class="content">

        <!-- HOME PAGE -->
        <div class="page active" id="page-home">
          <div class="stats-grid" id="stats-grid"></div>
          <div style="background:#fff;border-radius:16px;padding:20px;box-shadow:var(--sombra)">
            <div style="font-family:'Fredoka One',sans-serif;font-size:1.1rem;color:var(--roxo-escuro);margin-bottom:14px">Últimos Pedidos</div>
            <div id="recent-orders"></div>
          </div>
        </div>

        <!-- PEDIDOS PAGE -->
        <div class="page" id="page-pedidos">
          <div class="section-header">
            <h2>🧾 Pedidos</h2>
            <select id="filter-status" onchange="renderOrders()" style="border:2px solid #e0d0f0;border-radius:10px;padding:8px 12px;font-family:'Nunito',sans-serif;font-weight:700;font-size:0.85rem;outline:none">
              <option value="">Todos</option>
              <option value="novo">Novo</option>
              <option value="pago">Pago</option>
              <option value="preparo">Em Preparo</option>
              <option value="saiu">Saiu para Entrega</option>
              <option value="entregue">Entregue</option>
              <option value="cancelado">Cancelado</option>
            </select>
          </div>
          <div class="orders-list" id="orders-list"></div>
        </div>

        <!-- CARDÁPIO PAGE -->
        <div class="page" id="page-cardapio">
          <div class="section-header">
            <h2>🍧 Editar Cardápio</h2>
            <button class="btn-green" onclick="saveMenu()">💾 Salvar Alterações</button>
          </div>
          <div class="menu-tabs" id="menu-tabs"></div>
          <div id="menu-editor"></div>
        </div>

        <!-- FATURAMENTO PAGE -->
        <div class="page" id="page-faturamento">
          <div class="section-header"><h2>💰 Faturamento</h2></div>
          <div class="fat-cards" id="fat-cards"></div>
          <div style="background:#fff;border-radius:16px;padding:20px;box-shadow:var(--sombra)">
            <div style="font-family:'Fredoka One',sans-serif;font-size:1.1rem;color:var(--roxo-escuro);margin-bottom:14px">Histórico de Pedidos Entregues</div>
            <div class="fat-orders-list" id="fat-orders"></div>
          </div>
        </div>

        <!-- CONFIG PAGE -->
        <div class="page" id="page-config">
          <div class="section-header"><h2>⚙️ Configurações</h2></div>
          <div style="background:#fff;border-radius:16px;padding:24px;box-shadow:var(--sombra);max-width:500px">
            <div style="font-weight:800;color:var(--roxo-escuro);margin-bottom:16px">Informações da Loja</div>
            <label style="display:block;font-weight:700;font-size:0.85rem;color:#555;margin-bottom:6px">WhatsApp</label>
            <input class="mini-input" id="cfg-wpp" value="5584999822489" style="margin-bottom:14px"/>
            <label style="display:block;font-weight:700;font-size:0.85rem;color:#555;margin-bottom:6px">Chave PIX</label>
            <input class="mini-input" id="cfg-pix" value="84997072860" style="margin-bottom:14px"/>
            <label style="display:block;font-weight:700;font-size:0.85rem;color:#555;margin-bottom:6px">Instagram</label>
            <input class="mini-input" id="cfg-insta" value="@acaideira_mixx" style="margin-bottom:14px"/>
            <label style="display:block;font-weight:700;font-size:0.85rem;color:#555;margin-bottom:6px">Horário de Funcionamento</label>
            <input class="mini-input" id="cfg-horario" value="Seg–Dom: 14h às 23h" style="margin-bottom:14px"/>
            <label style="display:block;font-weight:700;font-size:0.85rem;color:#555;margin-bottom:6px">Alterar Senha</label>
            <input type="password" class="mini-input" id="cfg-senha" placeholder="Nova senha (mínimo 6 caracteres)" style="margin-bottom:14px"/>
            <button class="btn-green" onclick="saveConfig()">💾 Salvar Configurações</button>
          </div>
        </div>

      </div><!-- content -->
    </div><!-- main -->
  </div><!-- layout -->
</div><!-- dashboard -->

<!-- MOBILE OVERLAY -->
<div class="overlay-mob" id="mob-overlay" onclick="closeSidebar()"></div>

<!-- TOAST -->
<div class="toast" id="toast"></div>

<script>
// ========== AUTH ==========
const DEFAULT_USER='admin';
const DEFAULT_PASS='acaideira2025';

function doLogin(){
  const u=document.getElementById('login-user').value.trim();
  const p=document.getElementById('login-pass').value;
  const stored=JSON.parse(localStorage.getItem('acaideira_config')||'{}');
  const validUser=u===DEFAULT_USER;
  const validPass=p===(stored.senha||DEFAULT_PASS);
  if(validUser&&validPass){
    document.getElementById('login-screen').style.display='none';
    document.getElementById('dashboard').classList.remove('dash-hidden');
    initDash();
  } else {
    document.getElementById('login-err').style.display='block';
  }
}
function doLogout(){
  document.getElementById('login-screen').style.display='flex';
  document.getElementById('dashboard').classList.add('dash-hidden');
  document.getElementById('login-pass').value='';
  document.getElementById('login-err').style.display='none';
}

// ========== NAV ==========
let currentPage='home';
function showPage(p){
  document.querySelectorAll('.page').forEach(el=>el.classList.remove('active'));
  document.querySelectorAll('.nav-item').forEach(el=>el.classList.remove('active'));
  document.getElementById('page-'+p).classList.add('active');
  document.getElementById('nav-'+p).classList.add('active');
  const titles={home:'Dashboard',pedidos:'Pedidos',cardapio:'Cardápio',faturamento:'Faturamento',config:'Configurações'};
  document.getElementById('topbar-title').textContent=titles[p];
  currentPage=p;
  if(p==='home') renderHome();
  if(p==='pedidos') renderOrders();
  if(p==='cardapio') renderCardapioEditor();
  if(p==='faturamento') renderFaturamento();
  closeSidebar();
}
function toggleSidebar(){document.getElementById('sidebar').classList.toggle('open');document.getElementById('mob-overlay').style.display='block';}
function closeSidebar(){document.getElementById('sidebar').classList.remove('open');document.getElementById('mob-overlay').style.display='none';}

// ========== DATA ==========
function loadMenu(){
  const saved=localStorage.getItem('acaideira_menu');
  return saved?JSON.parse(saved):getDefaultMenu();
}
function getDefaultMenu(){
  return {
    acai:{
      bases:['Açaí Tradicional','Açaí Zero','Açaí Mesclado Banana','Açaí Mesclado Ninho','Creme de Ninho','Creme de Ninho Trufado','Creme Maltine','Creme Cupuaçu','Creme de Tapioca','Creme de Morango','Creme de Guaraná','Creme de Abacaxi','Creme de Maracujá'],
      frutas:['Banana','Morango','Kiwi','Cereja','Coco','Abacaxi'],
      coberturas:['Morango','Chocolate','Uva','Caramelo','Kiwi','Limão','Menta','Nutella','Leite Condensado','Choco Bis Preto','Choco Bis Branco','Cookies and Cream','Amendoim em Pedaços','Fini Dentadura','Fini Beijo','Fini Banana'],
      acompanhamentos:['Disquete','Gotas Pretas','Gotas Brancas','Choco Power','Flocos de Arroz','Jujuba','Fini','Negresco Triturado','Ovomaltine','Cereais','Granulado Colorido','Granulado Preto','Leite em Pó','Granola','Farinha Láctea','Amendoim Inteiro','Amendoim Triturado','Amendoim Colorido','Castanha','Paçoca','Passas','Bis','Canudos','Biscoito Oreo','Choco Ball','Serenata','Sonho de Valsa'],
      sizes:[{label:'290ml',price:12,slots:5},{label:'340ml',price:14,slots:6},{label:'480ml',price:20,slots:8}]
    },
    sorvete:{
      sabores:['Morango','Chocolate','Nata','Nata Uva','Nata Goiaba','Napolitano','7 Belo','Pudim','3 Chocolate','Chocolate Meio Amargo','Chiclete com Banana','Serenata','Chocomenta'],
      frutas:['Banana','Morango','Kiwi','Cereja','Coco','Abacaxi'],
      coberturas:['Morango','Chocolate','Uva','Caramelo','Kiwi','Limão','Menta','Nutella','Leite Condensado','Choco Bis Preto','Choco Bis Branco','Cookies and Cream','Amendoim em Pedaços','Fini Dentadura','Fini Beijo','Fini Banana'],
      acompanhamentos:['Disquete','Gotas Pretas','Gotas Brancas','Choco Power','Flocos de Arroz','Jujuba','Fini','Negresco Triturado','Ovomaltine','Cereais','Granulado Colorido','Granulado Preto','Leite em Pó','Granola','Farinha Láctea','Amendoim Inteiro','Amendoim Triturado','Amendoim Colorido','Castanha','Paçoca','Passas','Bis','Canudos','Biscoito Oreo','Choco Ball','Serenata','Sonho de Valsa'],
      sizes:[{label:'240ml',price:10,slots:4},{label:'340ml',price:14,slots:6},{label:'480ml',price:20,slots:8}]
    },
    sanduiches:[
      {name:'Hot Dog',price:8,desc:'Pão, salsicha, frango, carne, milho verde, batata palha e ovo de codorna.'},
      {name:'Hot Dog Carne na Nata',price:10,desc:'Pão, salsicha, carne na nata, milho verde, ervilha, batata palha, ovo de codorna, maionese especial e ketchup.'},
      {name:'Mix da Casa',price:8,desc:'Pão da casa, maionese especial, ketchup, salada, queijo, carne e ovo.'},
      {name:'Bacon ao Catupiry',price:8,desc:'Pão da casa, maionese especial, ketchup, salada, bacon, queijo, carne e catupiry.'},
      {name:'4 Queijos',price:8,desc:'Pão da casa, maionese especial, ketchup, salada, carne, queijo, catupiry, cheddar e coalho.'},
      {name:'Tubá à Calabresa',price:8,desc:'Pão da casa, maionese especial, ketchup, salada, calabresa, carne, queijo e cheddar.'},
      {name:'Filé ao Cheddar',price:10,desc:'Pão da casa, maionese especial, ketchup, salada, filé de carne, queijo, carne e cheddar.'},
      {name:'Frango Topzão',price:12,desc:'Pão da casa, maionese especial, ketchup, salada, frango, salsicha, queijo e carne.'},
      {name:'Sertanejo',price:14,desc:'Pão da casa, maionese especial, ketchup, salada, queijo coalho, carne, catupiry e carne de sol.'},
      {name:'Salmão O Top',price:15,desc:'Pão da casa, maionese especial, ketchup, salada, 2 carnes, calabresa, bacon, queijo, ovo e cheddar.'},
      {name:'X-Monstro',price:18,desc:'Pão da casa, maionese especial, ketchup, salada, carne artesanal, ovo, queijo, frango, salsicha, cheddar e bacon.'},
      {name:'Blackout',price:18,desc:'Pão da casa, maionese especial, ketchup, salada, carne artesanal, calabresa, bacon, filé de carne, queijo, ovo e catupiry.'}
    ],
    salgados:[
      {name:'Coxinha',price:7},{name:'Rizole',price:7},{name:'Enroladinho',price:7},
      {name:'Pastel de Forno',price:7},{name:'Empada',price:7},{name:'Bola de Ovo',price:7}
    ],
    milkshakes:[{name:'Milk Shake Morango',price:17},{name:'Milk Shake Chocolate',price:17},{name:'Milk Shake Ovomaltine',price:17}],
    sucos:[
      {name:'Suco de Uva',price:6},{name:'Suco de Morango',price:6},{name:'Suco de Maracujá',price:6},
      {name:'Suco de Laranja Natural',price:7},{name:'Suco de Graviola',price:6},{name:'Suco de Goiaba',price:6},
      {name:'Suco de Cajá',price:6},{name:'Suco de Acerola',price:6},{name:'Suco de Abacaxi',price:6},{name:'Suco de Mangaba',price:6}
    ],
    vitaminas:[{name:'Vitamina (todos os sabores)',price:7}],
    bebidas:[
      {name:'Água Mineral',price:2},{name:'Água com Gás',price:4},{name:'Refrigerante 1L',price:10},
      {name:'Refrigerante Lata',price:6},{name:'Refrigerante KS',price:6},{name:'Refrigerante PET 250ml',price:4},
      {name:'Coca-Cola 600ml',price:8},{name:'Kapo',price:4},{name:'H2O',price:8},{name:'Aquarius Fresh',price:8}
    ],
    acrescimos:[
      {name:'Artesanal',price:5},{name:'Carne de Sol',price:4},{name:'Filé de Carne',price:4},
      {name:'Frango',price:4},{name:'Ovo',price:2},{name:'Salsicha',price:2},
      {name:'Bacon',price:3},{name:'Calabresa',price:3},{name:'Queijo Coalho',price:3},{name:'Molho Extra',price:1}
    ]
  };
}

let menuData=loadMenu();
let activeMenuTab='acai';

function getOrders(){return JSON.parse(localStorage.getItem('acaideira_orders')||'[]');}
function saveOrders(o){localStorage.setItem('acaideira_orders',JSON.stringify(o));}

// ========== HOME ==========
function renderHome(){
  const orders=getOrders();
  const today=new Date().toDateString();
  const todayOrders=orders.filter(o=>new Date(o.date).toDateString()===today);
  const todayRev=todayOrders.filter(o=>o.status==='entregue').reduce((a,o)=>a+o.total,0);
  const weekRev=getWeekRevenue(orders);
  const monthRev=getMonthRevenue(orders);
  const pending=orders.filter(o=>['novo','pago','preparo','saiu'].includes(o.status)).length;
  document.getElementById('stats-grid').innerHTML=`
    <div class="stat-card"><div class="stat-label">Vendas hoje</div><div class="stat-val">R$ ${todayRev.toFixed(2).replace('.',',')}</div><div class="stat-sub">${todayOrders.length} pedidos</div></div>
    <div class="stat-card"><div class="stat-label">Semana</div><div class="stat-val">R$ ${weekRev.toFixed(2).replace('.',',')}</div></div>
    <div class="stat-card"><div class="stat-label">Mês</div><div class="stat-val">R$ ${monthRev.toFixed(2).replace('.',',')}</div></div>
    <div class="stat-card"><div class="stat-label">Pendentes</div><div class="stat-val">${pending}</div><div class="stat-sub">em aberto</div></div>
  `;
  const recent=orders.slice(-5).reverse();
  if(recent.length===0){
    document.getElementById('recent-orders').innerHTML='<p style="color:#aaa;text-align:center;padding:20px">Nenhum pedido ainda.</p>';
    return;
  }
  document.getElementById('recent-orders').innerHTML=recent.map(o=>`
    <div class="fat-row">
      <div><div class="fat-row-name">${o.nome}</div><div style="font-size:0.78rem;color:#888">${fmtDate(o.date)} · ${o.delivery==='delivery'?'Delivery':'Retirada'}</div></div>
      <div style="display:flex;align-items:center;gap:10px">
        <span class="fat-row-val">R$ ${o.total.toFixed(2).replace('.',',')}</span>
        <span class="status-badge s-${o.status}">${statusLabel(o.status)}</span>
      </div>
    </div>
  `).join('');
}

function getWeekRevenue(orders){
  const now=new Date();const weekAgo=new Date(now-7*86400000);
  return orders.filter(o=>new Date(o.date)>=weekAgo&&o.status==='entregue').reduce((a,o)=>a+o.total,0);
}
function getMonthRevenue(orders){
  const now=new Date();
  return orders.filter(o=>{const d=new Date(o.date);return d.getMonth()===now.getMonth()&&d.getFullYear()===now.getFullYear()&&o.status==='entregue';}).reduce((a,o)=>a+o.total,0);
}

// ========== ORDERS ==========
function renderOrders(){
  const filter=document.getElementById('filter-status').value;
  let orders=getOrders().reverse();
  if(filter) orders=orders.filter(o=>o.status===filter);
  const el=document.getElementById('orders-list');
  if(orders.length===0){el.innerHTML='<p style="color:#aaa;text-align:center;padding:30px">Nenhum pedido encontrado.</p>';return;}
  el.innerHTML=orders.map(o=>`
    <div class="order-card">
      <div class="order-head">
        <div>
          <div class="order-id">#${String(o.id).slice(-6)}</div>
          <div class="order-date">${fmtDate(o.date)}</div>
        </div>
        <span class="status-badge s-${o.status}">${statusLabel(o.status)}</span>
      </div>
      <div class="order-name">👤 ${o.nome} · 📞 ${o.tel}</div>
      <div class="order-items">${o.items.map(i=>`${i.qty}x ${i.name}${i.detail?' ('+i.detail+')':''}`).join(' · ')}</div>
      <div class="order-total">R$ ${o.total.toFixed(2).replace('.',',')} · ${o.pagamento==='pix'?'PIX':'Dinheiro'} · ${o.delivery==='delivery'?'🏍️ Delivery':'🏪 Retirada'}</div>
      ${o.delivery==='delivery'?`<div style="font-size:0.8rem;color:#666;margin-top:4px">📍 ${o.endereco}</div>`:''}
      <div class="order-status">
        <span style="font-size:0.82rem;font-weight:700;color:#666">Atualizar:</span>
        <select class="status-sel" onchange="updateOrderStatus('${o.id}',this.value)">
          <option value="novo"${o.status==='novo'?' selected':''}>Novo</option>
          <option value="pago"${o.status==='pago'?' selected':''}>Pago</option>
          <option value="preparo"${o.status==='preparo'?' selected':''}>Em Preparo</option>
          <option value="saiu"${o.status==='saiu'?' selected':''}>Saiu para Entrega</option>
          <option value="entregue"${o.status==='entregue'?' selected':''}>Entregue</option>
          <option value="cancelado"${o.status==='cancelado'?' selected':''}>Cancelado</option>
        </select>
        <button class="btn-red" onclick="deleteOrder('${o.id}')">🗑 Remover</button>
      </div>
    </div>
  `).join('');
}

function updateOrderStatus(id,status){
  const orders=getOrders();
  const o=orders.find(x=>x.id==id);
  if(o){o.status=status;saveOrders(orders);showToast('✅ Status atualizado!');}
  if(currentPage==='pedidos') renderOrders();
  if(currentPage==='home') renderHome();
}
function deleteOrder(id){
  if(!confirm('Remover pedido?')) return;
  const orders=getOrders().filter(o=>o.id!=id);
  saveOrders(orders);
  renderOrders();showToast('🗑 Pedido removido.');
}

// ========== CARDÁPIO EDITOR ==========
const MENU_TABS=[
  {id:'acai',label:'🍧 Açaí'},
  {id:'sorvete',label:'🍦 Sorvete'},
  {id:'sanduiches',label:'🥪 Sanduíches'},
  {id:'salgados',label:'🥟 Salgados'},
  {id:'milkshakes',label:'🥤 Milk Shake'},
  {id:'sucos',label:'🧃 Sucos'},
  {id:'vitaminas',label:'🫐 Vitaminas'},
  {id:'bebidas',label:'💧 Bebidas'},
  {id:'acrescimos',label:'➕ Acréscimos'}
];

function renderCardapioEditor(){
  document.getElementById('menu-tabs').innerHTML=MENU_TABS.map(t=>`
    <div class="menu-tab${t.id===activeMenuTab?' active':''}" onclick="switchMenuTab('${t.id}')">${t.label}</div>
  `).join('');
  renderMenuTabContent();
}
function switchMenuTab(id){activeMenuTab=id;renderCardapioEditor();}

function renderMenuTabContent(){
  const el=document.getElementById('menu-editor');
  const m=menuData;
  if(activeMenuTab==='acai'){
    el.innerHTML=`
      <div style="background:#fff;border-radius:16px;padding:20px;box-shadow:var(--sombra);margin-bottom:16px">
        <div style="font-weight:800;color:var(--roxo-escuro);margin-bottom:14px">Tamanhos e Preços</div>
        ${m.acai.sizes.map((sz,i)=>`
          <div class="size-row">
            <span class="size-lbl">${sz.label}</span>
            <span style="font-size:0.85rem;color:#666">Preço: R$</span>
            <input type="number" class="item-price-edit" value="${sz.price}" onchange="m.acai.sizes[${i}].price=parseFloat(this.value)" style="width:70px"/>
            <span style="font-size:0.85rem;color:#666">Acomp.</span>
            <input type="number" class="item-price-edit" value="${sz.slots}" onchange="menuData.acai.sizes[${i}].slots=parseInt(this.value)" style="width:60px;color:var(--roxo-medio)"/>
          </div>
        `).join('')}
      </div>
      ${renderChipSection('acai','bases','🍧 Bases / Cremes',m.acai.bases)}
      ${renderChipSection('acai','frutas','🍓 Frutas',m.acai.frutas)}
      ${renderChipSection('acai','coberturas','🫐 Coberturas',m.acai.coberturas)}
      ${renderChipSection('acai','acompanhamentos','🍪 Acompanhamentos',m.acai.acompanhamentos)}
    `;
  } else if(activeMenuTab==='sorvete'){
    el.innerHTML=`
      <div style="background:#fff;border-radius:16px;padding:20px;box-shadow:var(--sombra);margin-bottom:16px">
        <div style="font-weight:800;color:var(--roxo-escuro);margin-bottom:14px">Tamanhos e Preços</div>
        ${m.sorvete.sizes.map((sz,i)=>`
          <div class="size-row">
            <span class="size-lbl">${sz.label}</span>
            <span style="font-size:0.85rem;color:#666">R$</span>
            <input type="number" class="item-price-edit" value="${sz.price}" onchange="menuData.sorvete.sizes[${i}].price=parseFloat(this.value)" style="width:70px"/>
            <span style="font-size:0.85rem;color:#666">Acomp.</span>
            <input type="number" class="item-price-edit" value="${sz.slots}" onchange="menuData.sorvete.sizes[${i}].slots=parseInt(this.value)" style="width:60px;color:var(--roxo-medio)"/>
          </div>
        `).join('')}
      </div>
      ${renderChipSection('sorvete','sabores','🍦 Sabores',m.sorvete.sabores)}
      ${renderChipSection('sorvete','frutas','🍓 Frutas',m.sorvete.frutas)}
      ${renderChipSection('sorvete','coberturas','🫐 Coberturas',m.sorvete.coberturas)}
      ${renderChipSection('sorvete','acompanhamentos','🍪 Acompanhamentos',m.sorvete.acompanhamentos)}
    `;
  } else {
    const items=m[activeMenuTab]||[];
    el.innerHTML=`
      <div style="background:#fff;border-radius:16px;padding:20px;box-shadow:var(--sombra)">
        <div class="item-list" id="item-list-${activeMenuTab}">
          ${items.map((p,i)=>`
            <div class="item-row" id="irow-${i}">
              <input class="item-name-edit" value="${p.name}" onchange="menuData['${activeMenuTab}'][${i}].name=this.value"/>
              <span style="font-size:0.85rem;color:#888">R$</span>
              <input type="number" class="item-price-edit" value="${p.price}" onchange="menuData['${activeMenuTab}'][${i}].price=parseFloat(this.value)"/>
              <button class="btn-red" onclick="removeItem('${activeMenuTab}',${i})">✕</button>
            </div>
          `).join('')}
        </div>
        <div class="add-item-row">
          <input class="add-input" id="new-name-${activeMenuTab}" placeholder="Nome do produto"/>
          <input type="number" class="price-input" id="new-price-${activeMenuTab}" placeholder="R$" min="0" step="0.5"/>
          <button class="btn-green" onclick="addItem('${activeMenuTab}')">+ Adicionar</button>
        </div>
      </div>
    `;
  }
  attachSizeEvents();
}

function renderChipSection(cat,field,label,arr){
  return `
  <div style="background:#fff;border-radius:16px;padding:20px;box-shadow:var(--sombra);margin-bottom:14px">
    <div style="font-weight:800;color:var(--roxo-escuro);margin-bottom:12px">${label}</div>
    <div class="chip-editor" id="chips-${cat}-${field}">
      ${arr.map((v,i)=>`
        <div class="chip-edit">${v}<button class="chip-del" onclick="removeChip('${cat}','${field}',${i})">×</button></div>
      `).join('')}
    </div>
    <div style="display:flex;gap:8px;flex-wrap:wrap;margin-top:4px">
      <input class="add-input" id="new-chip-${cat}-${field}" placeholder="Adicionar ${label.split(' ').slice(1).join(' ')}..." style="flex:1;min-width:160px"/>
      <button class="btn-purple" onclick="addChip('${cat}','${field}')">+ Add</button>
    </div>
  </div>`;
}

function attachSizeEvents(){
  // sizes bound via onchange in HTML
}
function removeChip(cat,field,i){
  menuData[cat][field].splice(i,1);
  renderMenuTabContent();
}
function addChip(cat,field){
  const el=document.getElementById(`new-chip-${cat}-${field}`);
  if(!el||!el.value.trim()) return;
  menuData[cat][field].push(el.value.trim());
  renderMenuTabContent();
}
function removeItem(cat,i){menuData[cat].splice(i,1);renderMenuTabContent();}
function addItem(cat){
  const n=document.getElementById(`new-name-${cat}`).value.trim();
  const p=parseFloat(document.getElementById(`new-price-${cat}`).value);
  if(!n||isNaN(p)) return showToast('⚠️ Preencha nome e preço!');
  menuData[cat].push({name:n,price:p});
  renderMenuTabContent();
}

function saveMenu(){
  localStorage.setItem('acaideira_menu',JSON.stringify(menuData));
  showToast('✅ Cardápio salvo e atualizado no site do cliente!');
}

// ========== FATURAMENTO ==========
function renderFaturamento(){
  const orders=getOrders();
  const delivered=orders.filter(o=>o.status==='entregue');
  const today=new Date().toDateString();
  const todayRev=orders.filter(o=>new Date(o.date).toDateString()===today&&o.status==='entregue').reduce((a,o)=>a+o.total,0);
  const weekRev=getWeekRevenue(orders);
  const monthRev=getMonthRevenue(orders);
  const total=delivered.reduce((a,o)=>a+o.total,0);
  const avg=delivered.length?total/delivered.length:0;
  document.getElementById('fat-cards').innerHTML=`
    <div class="fat-card"><div class="fat-icon">📅</div><div class="fat-label">Hoje</div><div class="fat-val">R$ ${todayRev.toFixed(2).replace('.',',')}</div></div>
    <div class="fat-card"><div class="fat-icon">📊</div><div class="fat-label">Semana</div><div class="fat-val">R$ ${weekRev.toFixed(2).replace('.',',')}</div></div>
    <div class="fat-card"><div class="fat-icon">💰</div><div class="fat-label">Mês</div><div class="fat-val">R$ ${monthRev.toFixed(2).replace('.',',')}</div></div>
    <div class="fat-card"><div class="fat-icon">🏦</div><div class="fat-label">Total Geral</div><div class="fat-val">R$ ${total.toFixed(2).replace('.',',')}</div></div>
    <div class="fat-card"><div class="fat-icon">🎯</div><div class="fat-label">Ticket Médio</div><div class="fat-val">R$ ${avg.toFixed(2).replace('.',',')}</div></div>
    <div class="fat-card"><div class="fat-icon">📦</div><div class="fat-label">Entregues</div><div class="fat-val">${delivered.length}</div></div>
  `;
  const el=document.getElementById('fat-orders');
  if(delivered.length===0){el.innerHTML='<p style="color:#aaa;text-align:center;padding:24px">Nenhum pedido entregue ainda.</p>';return;}
  el.innerHTML=delivered.reverse().map(o=>`
    <div class="fat-row">
      <div>
        <div class="fat-row-name">${o.nome}</div>
        <div style="font-size:0.78rem;color:#888">${fmtDate(o.date)} · ${o.pagamento==='pix'?'PIX':'Dinheiro'}</div>
        <div style="font-size:0.78rem;color:#aaa">${o.items.map(i=>`${i.qty}x ${i.name}`).join(', ')}</div>
      </div>
      <div class="fat-row-val">R$ ${o.total.toFixed(2).replace('.',',')}</div>
    </div>
  `).join('');
}

// ========== CONFIG ==========
function saveConfig(){
  const cfg={
    wpp:document.getElementById('cfg-wpp').value,
    pix:document.getElementById('cfg-pix').value,
    insta:document.getElementById('cfg-insta').value,
    horario:document.getElementById('cfg-horario').value
  };
  const novaSenha=document.getElementById('cfg-senha').value;
  if(novaSenha){
    if(novaSenha.length<6){showToast('⚠️ Senha mínimo 6 caracteres');return;}
    cfg.senha=novaSenha;
  }
  localStorage.setItem('acaideira_config',JSON.stringify(cfg));
  showToast('✅ Configurações salvas!');
}

// ========== UTILS ==========
function statusLabel(s){return{novo:'Novo',pago:'Pago',preparo:'Em Preparo',saiu:'Saiu p/ Entrega',entregue:'Entregue',cancelado:'Cancelado'}[s]||s;}
function fmtDate(d){return new Date(d).toLocaleString('pt-BR',{day:'2-digit',month:'2-digit',year:'2-digit',hour:'2-digit',minute:'2-digit'});}
function showToast(msg){
  const t=document.getElementById('toast');
  t.textContent=msg;t.classList.add('show');
  setTimeout(()=>t.classList.remove('show'),2400);
}

// ========== INIT ==========
function initDash(){
  menuData=loadMenu();
  renderHome();
  // Poll for new orders every 30s
  setInterval(()=>{if(currentPage==='home')renderHome();if(currentPage==='pedidos')renderOrders();},30000);
}
</script>
</body>
</html>
