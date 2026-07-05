<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Controle de Extras</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.0/chart.umd.min.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-database-compat.js"></script>
<style>
  :root {
    --amarelo: #F2C200;
    --preto: #1a1a1a;
  }
  * { box-sizing: border-box; }
  body {
    margin: 0;
    font-family: -apple-system, Arial, sans-serif;
    background: #fdfdf5;
    color: var(--preto);
    padding-bottom: 60px;
  }
  header {
    background: var(--preto);
    color: var(--amarelo);
    padding: 16px;
    text-align: center;
    font-weight: bold;
    font-size: 18px;
  }
  .container { padding: 14px; }
  .data-fields {
    display: flex;
    gap: 8px;
    justify-content: center;
    margin-bottom: 14px;
    flex-wrap: wrap;
  }
  .data-fields input {
    width: 70px;
    padding: 6px;
    text-align: center;
    border: 1px solid var(--amarelo);
    border-radius: 4px;
  }
  table {
    width: 100%;
    border-collapse: collapse;
    margin-bottom: 18px;
    background: #fffdf0;
  }
  th {
    background: var(--amarelo);
    color: var(--preto);
    font-size: 11px;
    padding: 8px 4px;
    border: 1px solid #d4ab00;
  }
  td {
    border: 1px solid #eadfa0;
    padding: 4px;
    text-align: center;
  }
  td input, td select {
    width: 100%;
    border: none;
    background: transparent;
    text-align: center;
    font-size: 13px;
    padding: 4px 2px;
  }
  td input:focus { background: #fff8dc; outline: none; }
  .btn-row {
    display: flex;
    gap: 8px;
    margin-bottom: 16px;
    flex-wrap: wrap;
  }
  button {
    background: var(--amarelo);
    border: 1px solid #d4ab00;
    color: var(--preto);
    font-weight: bold;
    padding: 10px 14px;
    border-radius: 6px;
    font-size: 13px;
    cursor: pointer;
  }
  button.secondary {
    background: var(--preto);
    color: var(--amarelo);
  }
  button.danger {
    background: #e05555;
    color: white;
    border-color: #c04444;
  }
  h2 {
    font-size: 15px;
    background: var(--preto);
    color: var(--amarelo);
    padding: 8px 10px;
    border-radius: 6px;
    margin-top: 24px;
  }
  .valor-final {
    background: var(--amarelo);
    border: 1px solid #d4ab00;
    border-radius: 6px;
    padding: 14px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-weight: bold;
    font-size: 16px;
    margin-top: 12px;
  }
  .valor-final span:last-child { font-size: 20px; }
  .resumo {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 8px;
    margin-top: 10px;
  }
  .resumo-item {
    background: #fffdf0;
    border: 1px solid var(--amarelo);
    border-radius: 6px;
    padding: 10px;
    text-align: center;
  }
  .resumo-item .label { font-size: 11px; color: #555; }
  .resumo-item .valor { font-size: 16px; font-weight: bold; }
  #status { text-align:center; font-size:12px; color:#888; margin-top:6px; }
  .report-list { font-size: 13px; }
  .report-item {
    border-bottom: 1px solid #eadfa0;
    padding: 8px 4px;
    display: flex;
    justify-content: space-between;
  }
  #loginScreen {
    min-height: 100vh;
    background: var(--preto);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 20px;
  }
  #loginScreen h1 {
    color: var(--amarelo);
    font-size: 20px;
    margin-bottom: 24px;
    text-align: center;
  }
  #loginScreen select, #loginScreen input {
    width: 100%;
    max-width: 280px;
    padding: 12px;
    margin-bottom: 12px;
    border-radius: 6px;
    border: 1px solid var(--amarelo);
    font-size: 15px;
    text-align: center;
  }
  #loginScreen select:disabled {
    opacity: 0.4;
  }
  #loginScreen button {
    width: 100%;
    max-width: 280px;
    padding: 12px;
  }
  #loginError {
    color: #ff6b6b;
    font-size: 13px;
    margin-top: 10px;
    min-height: 16px;
  }
  #appContent { display: none; }
  #userBar {
    background: #2a2a2a;
    color: var(--amarelo);
    font-size: 12px;
    padding: 8px 14px;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
  #userBar button {
    padding: 4px 10px;
    font-size: 11px;
  }
  .assinar-btn {
    background: #eee;
    color: #999;
    font-size: 20px;
    padding: 2px 8px;
    border-radius: 4px;
    border: 1px solid #ddd;
  }
  .check-confirmado {
    font-size: 20px;
    cursor: pointer;
    display: block;
  }
  .confirmado-nome {
    font-size: 9px;
    color: #555;
    display: block;
  }
  .atalhos-data {
    display: flex;
    gap: 6px;
    justify-content: center;
    margin-bottom: 10px;
    flex-wrap: wrap;
  }
  .atalhos-data button {
    background: #2a2a2a;
    color: var(--amarelo);
    font-size: 11px;
    padding: 8px 12px;
    border-radius: 20px;
    border: none;
  }
  .filtro-relatorio {
    display: flex;
    gap: 6px;
    flex-wrap: wrap;
    margin-bottom: 12px;
  }
  .filtro-relatorio button {
    background: var(--preto);
    color: var(--amarelo);
    font-size: 11px;
    padding: 8px 12px;
    border-radius: 20px;
    border: none;
  }
  .filtro-relatorio button.ativo {
    background: var(--amarelo);
    color: var(--preto);
  }
  #outroPeriodoBox {
    display: none;
    gap: 8px;
    align-items: center;
    margin-bottom: 12px;
    flex-wrap: wrap;
  }
  #outroPeriodoBox input {
    padding: 8px;
    border: 1px solid var(--amarelo);
    border-radius: 6px;
  }
  #cabecalhoPDF { display: none; }
  @media print {
    body * { visibility: hidden; }
    #relatorio, #relatorio * { visibility: visible; }
    #relatorio {
      position: absolute;
      top: 0; left: 0;
      width: 100%;
      display: block !important;
    }
    .filtro-relatorio, #outroPeriodoBox, .btn-row { display: none !important; }
    #cabecalhoPDF {
      display: block !important;
      text-align: center;
      margin-bottom: 16px;
    }
    #cabecalhoPDF h1 { font-size: 18px; margin: 0; }
    #cabecalhoPDF p { font-size: 12px; color: #555; margin: 4px 0 0; }
  }
  #avisoFirebase {
    display: none;
    background: #e05555;
    color: white;
    font-size: 12px;
    padding: 10px;
    text-align: center;
  }
  #creditoDev {
    text-align: center;
    font-size: 10px;
    color: #999;
    padding: 12px 0 4px;
  }
  #linkDev {
    color: #666;
    font-size: 11px;
    margin-top: 16px;
    text-decoration: underline;
    background: none;
    border: none;
    padding: 0;
  }
  #devLoginScreen, #devPanel {
    display: none;
    min-height: 100vh;
    background: var(--preto);
    padding: 20px;
  }
  #devLoginScreen {
    flex-direction: column;
    align-items: center;
    justify-content: center;
  }
  #devLoginScreen h1 { color: var(--amarelo); font-size: 18px; text-align:center; }
  #devLoginScreen input {
    width: 100%; max-width: 280px; padding: 12px; margin-bottom: 12px;
    border-radius: 6px; border: 1px solid var(--amarelo); text-align: center;
  }
  #devLoginScreen button { width: 100%; max-width: 280px; padding: 12px; }
  #devPanel h1 { color: var(--amarelo); font-size: 18px; margin-bottom: 4px; }
  #devPanel h2 { font-size: 14px; }
  .dev-empresa-box {
    background: #2a2a2a;
    border: 1px solid var(--amarelo);
    border-radius: 8px;
    padding: 12px;
    margin-bottom: 14px;
  }
  .dev-empresa-box input {
    padding: 8px;
    border-radius: 4px;
    border: 1px solid #555;
    margin-bottom: 6px;
    width: 100%;
  }
  .dev-usuario-linha {
    display: flex;
    gap: 6px;
    align-items: center;
    margin-bottom: 6px;
  }
  .dev-usuario-linha input[type="text"], .dev-usuario-linha input[type="password"] {
    flex: 1;
    padding: 6px;
    border-radius: 4px;
    border: 1px solid #555;
  }
  .dev-usuario-linha input[type="color"] {
    width: 36px; height: 32px; padding: 0; border: none;
  }
  .dev-aparencia-linha {
    display: flex;
    gap: 10px;
    align-items: center;
    margin-bottom: 10px;
    color: white;
    font-size: 13px;
  }
  .dev-aparencia-linha input[type="text"] {
    flex: 1; padding: 8px; border-radius: 4px; border: 1px solid #555;
  }
  .dev-aparencia-linha input[type="color"] {
    width: 40px; height: 34px; padding: 0; border: none;
  }
</style>
</head>
<body>

<div id="avisoFirebase">⚠️ Banco de dados ainda não configurado — os dados não serão salvos. Avise o desenvolvedor.</div>

<div id="loginScreen">
  <h1>Controle de Extras<br>Acesso Restrito</h1>
  <select id="loginEmpresa">
    <option value="">Selecione a empresa</option>
  </select>
  <select id="loginUser" disabled>
    <option value="">Selecione seu nome</option>
  </select>
  <input type="password" id="loginPass" placeholder="Senha">
  <button onclick="tentarLogin()">Entrar</button>
  <div id="loginError"></div>
  <div style="color:#666; font-size:10px; margin-top:20px;">Desenvolvido por Lins</div>
  <button id="linkDev" onclick="abrirDevLogin()">Acesso do desenvolvedor</button>
</div>

<div id="devLoginScreen">
  <h1>Painel do Desenvolvedor</h1>
  <input type="password" id="devSenha" placeholder="Senha de desenvolvedor">
  <button onclick="tentarDevLogin()">Entrar</button>
  <button class="secondary" onclick="fecharDevLogin()">Voltar</button>
  <div id="devLoginError" style="color:#ff6b6b; font-size:12px; margin-top:10px;"></div>
</div>

<div id="devPanel">
  <h1>⚙️ Painel do Desenvolvedor</h1>
  <p style="color:#aaa; font-size:12px; margin-bottom:20px;">Aqui você edita empresas, gestores e aparência do app sem mexer no código.</p>

  <h2 style="color:var(--amarelo);">Aparência</h2>
  <div class="dev-aparencia-linha">
    <span>Nome do app:</span>
    <input type="text" id="devNomeApp">
  </div>
  <div class="dev-aparencia-linha">
    <span>Cor principal:</span>
    <input type="color" id="devCorAmarelo">
  </div>
  <div class="dev-aparencia-linha">
    <span>Cor escura:</span>
    <input type="color" id="devCorPreto">
  </div>

  <h2 style="color:var(--amarelo);">Empresas e Gestores</h2>
  <div id="devEmpresasLista"></div>
  <button class="secondary" onclick="devAdicionarEmpresa()">+ Nova Empresa</button>

  <div class="btn-row" style="margin-top:20px;">
    <button onclick="devSalvarConfig()">💾 Salvar tudo</button>
    <button class="secondary" onclick="fecharDevPanel()">Sair do painel</button>
  </div>
  <div id="devStatus" style="color:#aaa; font-size:12px; margin-top:10px; text-align:center;"></div>
</div>

<div id="appContent">
<header>Controle de Extras</header>
<div id="userBar">
  <span id="userLabel"></span>
  <button class="secondary" onclick="sair()">Sair</button>
</div>

<div class="container">

  <div class="atalhos-data">
    <button onclick="irParaHoje()">Hoje</button>
    <button onclick="irParaOntem()">Ontem</button>
  </div>

  <div class="data-fields">
    <span>Dia:</span><input id="dia" maxlength="2" placeholder="DD">
    <span>Mês:</span><input id="mes" maxlength="2" placeholder="MM">
    <span>Ano:</span><input id="ano" maxlength="4" placeholder="AAAA">
  </div>

  <h2>Funcionários</h2>
  <table id="tabelaFunc">
    <thead>
      <tr>
        <th>Nome + PIX</th>
        <th>Função</th>
        <th>Entrada/Almoço</th>
        <th>Saída</th>
        <th>Valor</th>
        <th>Pago</th>
        <th>Forma</th>
        <th>Restante</th>
        <th>Confirmação</th>
        <th></th>
      </tr>
    </thead>
    <tbody id="corpoFunc"></tbody>
  </table>
  <div class="btn-row">
    <button onclick="addLinhaFunc()">+ Funcionário</button>
  </div>

  <h2>Horas Extras</h2>
  <table id="tabelaExtra">
    <thead>
      <tr>
        <th>Funcionário</th>
        <th>Horas Extras</th>
        <th>Valor</th>
        <th>Pago</th>
        <th>Forma</th>
        <th>Restante</th>
        <th>Confirmação</th>
        <th></th>
      </tr>
    </thead>
    <tbody id="corpoExtra"></tbody>
  </table>
  <div class="btn-row">
    <button onclick="addLinhaExtra()">+ Hora Extra</button>
  </div>

  <div class="valor-final">
    <span>VALOR FINAL (a pagar)</span>
    <span id="valorFinal">R$ 0,00</span>
  </div>

  <div class="btn-row" style="margin-top:16px;">
    <button class="secondary" onclick="salvarDia()">💾 Salvar dia</button>
    <button class="secondary" onclick="gerarRelatorio()">📊 Ver relatório</button>
    <button class="danger" onclick="limparTudo()">Limpar</button>
  </div>

  <div id="status"></div>

  <h2>🔍 Buscar Funcionário</h2>
  <div class="data-fields">
    <input type="text" id="buscaNome" placeholder="Nome do funcionário" style="width:180px;">
    <button onclick="buscarFuncionario()">Buscar</button>
  </div>
  <div id="buscaResultado"></div>

  <div id="relatorio" style="display:none;">
    <div id="cabecalhoPDF">
      <h1 id="pdfEmpresa">Relatório</h1>
      <p id="pdfPeriodo"></p>
      <p id="pdfGeradoPor"></p>
    </div>
    <h2>Relatório Geral</h2>
    <div class="filtro-relatorio">
      <button class="ativo" onclick="filtrarRelatorio('todos', this)">Todo o período</button>
      <button onclick="filtrarRelatorio('mes', this)">Este mês</button>
      <button onclick="filtrarRelatorio('semana', this)">Esta semana</button>
      <button onclick="filtrarRelatorio('hoje', this)">Hoje</button>
      <button onclick="abrirOutroPeriodo(this)">Outro período</button>
    </div>
    <div id="outroPeriodoBox">
      <input type="date" id="dataEspecifica">
      <button onclick="filtrarPorDataEspecifica()">Filtrar</button>
    </div>
    <div class="btn-row">
      <button class="secondary" onclick="exportarPDF()">📄 Exportar PDF</button>
    </div>
    <div class="resumo">
      <div class="resumo-item"><div class="label">Total registrado</div><div class="valor" id="repTotal">R$ 0,00</div></div>
      <div class="resumo-item"><div class="label">Total pago</div><div class="valor" id="repPago">R$ 0,00</div></div>
      <div class="resumo-item"><div class="label">Total restante</div><div class="valor" id="repRestante">R$ 0,00</div></div>
      <div class="resumo-item"><div class="label">Dias registrados</div><div class="valor" id="repDias">0</div></div>
      <div class="resumo-item"><div class="label">Pago via Pix</div><div class="valor" id="repPix">R$ 0,00</div></div>
      <div class="resumo-item"><div class="label">Pago em Dinheiro</div><div class="valor" id="repDinheiro">R$ 0,00</div></div>
    </div>
    <h2>Histórico por dia</h2>
    <div class="report-list" id="repLista"></div>

    <h2>Movimentação de Horas Extras por Dia</h2>
    <div style="background:#fffdf0; border:1px solid var(--amarelo); border-radius:6px; padding:10px;">
      <canvas id="graficoExtras" height="220"></canvas>
    </div>
  </div>

  <div id="creditoDev">Desenvolvido por Lins</div>

</div>
</div>

<script>
// ===================================================================
// EMPRESAS E USUÁRIOS
// Para adicionar uma nova empresa, copie o bloco e ajuste os dados.
// O "slug" (chave, ex: "empresa-2") deve ser único e sem espaços.
// ===================================================================
// ===================================================================
// SENHA DE ACESSO DO DESENVOLVEDOR (painel de configuração)
// ===================================================================
const DEV_PASSWORD = "1605dev";

// Config padrão (usada apenas se ainda não houver nada salvo no Firebase)
let EMPRESAS = {
  "k08": {
    nome: "K08",
    usuarios: {
      "Lins": { senha: "1605", cor: "#b388ff" },
      "Vanessa": { senha: "1222", cor: "#4caf50" },
      "Vinícius": { senha: "1221", cor: "#2196f3" }
    }
  }
};

let APARENCIA = {
  nomeApp: "Controle de Extras",
  corAmarelo: "#F2C200",
  corPreto: "#1a1a1a"
};

// ===================================================================
// CONFIGURAÇÃO DO FIREBASE
// Substitua os valores abaixo pelas chaves do SEU projeto Firebase
// (Configurações do projeto > Seus aplicativos > ícone Web </>)
// ===================================================================
const firebaseConfig = {
  apiKey: "AIzaSyB4esSt84zvzx2K54ptB8Qp5Ef-_uLI4bo",
  authDomain: "controle-extras.firebaseapp.com",
  databaseURL: "https://controle-extras-default-rtdb.firebaseio.com",
  projectId: "controle-extras",
  storageBucket: "controle-extras.firebasestorage.app",
  messagingSenderId: "1041652985516",
  appId: "1:1041652985516:web:45f5a67e02a949ff837909"
};

let db = null;
try {
  if (firebaseConfig.apiKey !== "COLE_AQUI") {
    firebase.initializeApp(firebaseConfig);
    db = firebase.database();
  } else {
    document.getElementById('avisoFirebase').style.display = 'block';
  }
} catch (e) {
  document.getElementById('avisoFirebase').style.display = 'block';
  console.error('Erro ao iniciar Firebase:', e);
}

let empresaAtual = null;
let usuarioAtual = null;

function popularEmpresas() {
  const select = document.getElementById('loginEmpresa');
  Object.keys(EMPRESAS).forEach(slug => {
    const opt = document.createElement('option');
    opt.value = slug;
    opt.textContent = EMPRESAS[slug].nome;
    select.appendChild(opt);
  });
}

function popularUsuariosDaEmpresa() {
  const slug = document.getElementById('loginEmpresa').value;
  const selectUser = document.getElementById('loginUser');
  selectUser.innerHTML = '<option value="">Selecione seu nome</option>';
  if (!slug) { selectUser.disabled = true; return; }
  selectUser.disabled = false;
  Object.keys(EMPRESAS[slug].usuarios).forEach(nome => {
    const opt = document.createElement('option');
    opt.value = nome;
    opt.textContent = nome;
    selectUser.appendChild(opt);
  });
}

function tentarLogin() {
  const slug = document.getElementById('loginEmpresa').value;
  const nome = document.getElementById('loginUser').value;
  const senha = document.getElementById('loginPass').value;
  const erro = document.getElementById('loginError');

  if (!slug) { erro.textContent = 'Selecione a empresa.'; return; }
  if (!nome) { erro.textContent = 'Selecione seu nome.'; return; }

  const usuarios = EMPRESAS[slug].usuarios;
  if (!usuarios[nome] || usuarios[nome].senha !== senha) { erro.textContent = 'Senha incorreta.'; return; }

  empresaAtual = slug;
  usuarioAtual = nome;
  document.getElementById('loginScreen').style.display = 'none';
  document.getElementById('appContent').style.display = 'block';
  document.getElementById('userLabel').textContent = `${EMPRESAS[slug].nome} — Logado como: ${nome}`;
  erro.textContent = '';
}

function sair() {
  empresaAtual = null;
  usuarioAtual = null;
  document.getElementById('loginPass').value = '';
  document.getElementById('loginEmpresa').value = '';
  document.getElementById('loginUser').innerHTML = '<option value="">Selecione seu nome</option>';
  document.getElementById('loginUser').disabled = true;
  document.getElementById('appContent').style.display = 'none';
  document.getElementById('loginScreen').style.display = 'flex';
}

// ===== PAINEL DO DESENVOLVEDOR =====
function abrirDevLogin() {
  document.getElementById('loginScreen').style.display = 'none';
  document.getElementById('devLoginScreen').style.display = 'flex';
}

function fecharDevLogin() {
  document.getElementById('devLoginScreen').style.display = 'none';
  document.getElementById('loginScreen').style.display = 'flex';
  document.getElementById('devSenha').value = '';
  document.getElementById('devLoginError').textContent = '';
}

function tentarDevLogin() {
  const senha = document.getElementById('devSenha').value;
  if (senha !== DEV_PASSWORD) {
    document.getElementById('devLoginError').textContent = 'Senha incorreta.';
    return;
  }
  document.getElementById('devLoginScreen').style.display = 'none';
  document.getElementById('devPanel').style.display = 'block';
  renderizarPainelDev();
}

function fecharDevPanel() {
  document.getElementById('devPanel').style.display = 'none';
  document.getElementById('loginScreen').style.display = 'flex';
}

function renderizarPainelDev() {
  document.getElementById('devNomeApp').value = APARENCIA.nomeApp;
  document.getElementById('devCorAmarelo').value = APARENCIA.corAmarelo;
  document.getElementById('devCorPreto').value = APARENCIA.corPreto;

  const lista = document.getElementById('devEmpresasLista');
  lista.innerHTML = '';

  Object.keys(EMPRESAS).forEach(slug => {
    const empresa = EMPRESAS[slug];
    const box = document.createElement('div');
    box.className = 'dev-empresa-box';
    box.dataset.slug = slug;

    let usuariosHtml = '';
    Object.keys(empresa.usuarios).forEach(nomeUsuario => {
      const u = empresa.usuarios[nomeUsuario];
      usuariosHtml += `
        <div class="dev-usuario-linha" data-nome-original="${nomeUsuario}">
          <input type="text" class="dev-user-nome" value="${nomeUsuario}" placeholder="Nome">
          <input type="password" class="dev-user-senha" value="${u.senha}" placeholder="Senha">
          <input type="color" class="dev-user-cor" value="${u.cor}">
          <button class="danger" style="padding:6px 8px;" onclick="this.closest('.dev-usuario-linha').remove()">✕</button>
        </div>`;
    });

    box.innerHTML = `
      <input type="text" class="dev-empresa-nome" value="${empresa.nome}" placeholder="Nome da empresa">
      <div class="dev-usuarios-container">${usuariosHtml}</div>
      <div class="btn-row" style="margin-bottom:0;">
        <button class="secondary" style="font-size:11px;" onclick="devAdicionarUsuario(this)">+ Gestor</button>
        <button class="danger" style="font-size:11px;" onclick="devRemoverEmpresa(this)">Remover empresa</button>
      </div>
    `;
    lista.appendChild(box);
  });
}

function devAdicionarUsuario(botao) {
  const container = botao.closest('.dev-empresa-box').querySelector('.dev-usuarios-container');
  const div = document.createElement('div');
  div.className = 'dev-usuario-linha';
  div.dataset.novoUsuario = 'true';
  div.innerHTML = `
    <input type="text" class="dev-user-nome" value="" placeholder="Nome">
    <input type="password" class="dev-user-senha" value="" placeholder="Senha">
    <input type="color" class="dev-user-cor" value="#F2C200">
    <button class="danger" style="padding:6px 8px;" onclick="this.closest('.dev-usuario-linha').remove()">✕</button>
  `;
  container.appendChild(div);
}

function devAdicionarEmpresa() {
  const lista = document.getElementById('devEmpresasLista');
  const box = document.createElement('div');
  box.className = 'dev-empresa-box';
  box.dataset.slug = '';
  box.innerHTML = `
    <input type="text" class="dev-empresa-nome" value="" placeholder="Nome da nova empresa">
    <div class="dev-usuarios-container"></div>
    <div class="btn-row" style="margin-bottom:0;">
      <button class="secondary" style="font-size:11px;" onclick="devAdicionarUsuario(this)">+ Gestor</button>
      <button class="danger" style="font-size:11px;" onclick="devRemoverEmpresa(this)">Remover empresa</button>
    </div>
  `;
  lista.appendChild(box);
}

function devRemoverEmpresa(botao) {
  if (confirm('Remover esta empresa e todos os gestores dela?')) {
    botao.closest('.dev-empresa-box').remove();
  }
}

function slugificar(texto) {
  return texto.toLowerCase()
    .normalize('NFD').replace(/[\u0300-\u036f]/g, '')
    .replace(/[^a-z0-9]+/g, '-')
    .replace(/^-+|-+$/g, '');
}

async function devSalvarConfig() {
  const novasEmpresas = {};
  document.querySelectorAll('.dev-empresa-box').forEach(box => {
    const nomeEmpresa = box.querySelector('.dev-empresa-nome').value.trim();
    if (!nomeEmpresa) return;
    const slug = box.dataset.slug || slugificar(nomeEmpresa);
    const usuarios = {};
    box.querySelectorAll('.dev-usuario-linha').forEach(linha => {
      const nome = linha.querySelector('.dev-user-nome').value.trim();
      const senha = linha.querySelector('.dev-user-senha').value.trim();
      const cor = linha.querySelector('.dev-user-cor').value;
      if (nome && senha) {
        usuarios[nome] = { senha, cor };
      }
    });
    novasEmpresas[slug] = { nome: nomeEmpresa, usuarios };
  });

  const novaAparencia = {
    nomeApp: document.getElementById('devNomeApp').value.trim() || 'Controle de Extras',
    corAmarelo: document.getElementById('devCorAmarelo').value,
    corPreto: document.getElementById('devCorPreto').value
  };

  EMPRESAS = novasEmpresas;
  APARENCIA = novaAparencia;
  aplicarAparencia();

  document.getElementById('devStatus').textContent = 'Salvando...';

  if (!db) {
    document.getElementById('devStatus').textContent = 'Salvo localmente (banco de dados não conectado ainda).';
    return;
  }

  try {
    await db.ref('config').set({ empresas: EMPRESAS, aparencia: APARENCIA });
    document.getElementById('devStatus').textContent = 'Configuração salva com sucesso!';
  } catch(e) {
    document.getElementById('devStatus').textContent = 'Erro ao salvar: ' + (e && e.message ? e.message : String(e));
  }
}

async function carregarConfigRemota() {
  if (!db) { popularEmpresas(); return; }
  try {
    const snap = await db.ref('config').once('value');
    const config = snap.val();
    if (config && config.empresas) {
      EMPRESAS = config.empresas;
    }
    if (config && config.aparencia) {
      APARENCIA = config.aparencia;
    }
  } catch(e) {
    console.error('Erro ao carregar configuração remota:', e);
  }
  aplicarAparencia();
  popularEmpresas();
}

function aplicarAparencia() {
  document.documentElement.style.setProperty('--amarelo', APARENCIA.corAmarelo);
  document.documentElement.style.setProperty('--preto', APARENCIA.corPreto);
  document.title = APARENCIA.nomeApp;
  document.querySelectorAll('#loginScreen h1').forEach(el => el.innerHTML = `${APARENCIA.nomeApp}<br>Acesso Restrito`);
  const headerEl = document.querySelector('#appContent header');
  if (headerEl) headerEl.textContent = APARENCIA.nomeApp;
}

carregarConfigRemota();
document.getElementById('loginEmpresa').addEventListener('change', popularUsuariosDaEmpresa);

function novaLinhaFunc(dados = {}) {
  const tr = document.createElement('tr');
  tr.innerHTML = `
    <td><input type="text" value="${dados.nome||''}" placeholder="Nome + PIX"></td>
    <td><input type="text" value="${dados.funcao||''}" placeholder="Função"></td>
    <td><input type="text" value="${dados.horario1||''}" placeholder="Ex: 08:00/12:00"></td>
    <td><input type="text" value="${dados.horario2||''}" placeholder="Ex: 18:00"></td>
    <td><input type="number" class="valor" value="${dados.valor||''}" placeholder="0,00" oninput="calcularFunc(this)"></td>
    <td><input type="number" class="pago" value="${dados.pago||''}" placeholder="0,00" oninput="calcularFunc(this)"></td>
    <td>
      <select class="forma">
        <option value="" ${!dados.forma ? 'selected' : ''}>—</option>
        <option value="Pix" ${dados.forma==='Pix' ? 'selected' : ''}>Pix</option>
        <option value="Dinheiro" ${dados.forma==='Dinheiro' ? 'selected' : ''}>Dinheiro</option>
      </select>
    </td>
    <td class="restante">R$ 0,00</td>
    <td class="celula-assinatura"></td>
    <td><button class="danger" onclick="this.closest('tr').remove(); calcularFinal();" style="padding:4px 8px;">✕</button></td>
  `;
  document.getElementById('corpoFunc').appendChild(tr);
  renderizarAssinatura(tr, dados);
  calcularFunc(tr.querySelector('.valor'));
}

function novaLinhaExtra(dados = {}) {
  const tr = document.createElement('tr');
  tr.innerHTML = `
    <td><input type="text" value="${dados.nome||''}" placeholder="Funcionário"></td>
    <td><input type="text" value="${dados.horas||''}" placeholder="Ex: 2h"></td>
    <td><input type="number" class="valor" value="${dados.valor||''}" placeholder="0,00" oninput="calcularExtra(this)"></td>
    <td><input type="number" class="pago" value="${dados.pago||''}" placeholder="0,00" oninput="calcularExtra(this)"></td>
    <td>
      <select class="forma">
        <option value="" ${!dados.forma ? 'selected' : ''}>—</option>
        <option value="Pix" ${dados.forma==='Pix' ? 'selected' : ''}>Pix</option>
        <option value="Dinheiro" ${dados.forma==='Dinheiro' ? 'selected' : ''}>Dinheiro</option>
      </select>
    </td>
    <td class="restante">R$ 0,00</td>
    <td class="celula-assinatura"></td>
    <td><button class="danger" onclick="this.closest('tr').remove(); calcularFinal();" style="padding:4px 8px;">✕</button></td>
  `;
  document.getElementById('corpoExtra').appendChild(tr);
  renderizarAssinatura(tr, dados);
  calcularExtra(tr.querySelector('.valor'));
}

function addLinhaFunc() { novaLinhaFunc(); }
function addLinhaExtra() { novaLinhaExtra(); }

function calcularFunc(el) {
  const tr = el.closest('tr');
  const valor = parseFloat(tr.querySelector('.valor').value) || 0;
  const pago = parseFloat(tr.querySelector('.pago').value) || 0;
  const restante = valor - pago;
  tr.querySelector('.restante').textContent = formatarMoeda(restante);
  calcularFinal();
}

function calcularExtra(el) {
  const tr = el.closest('tr');
  const valor = parseFloat(tr.querySelector('.valor').value) || 0;
  const pago = parseFloat(tr.querySelector('.pago').value) || 0;
  const restante = valor - pago;
  tr.querySelector('.restante').textContent = formatarMoeda(restante);
  calcularFinal();
}

function calcularFinal() {
  let total = 0;
  document.querySelectorAll('#corpoFunc tr').forEach(tr => {
    const valor = parseFloat(tr.querySelector('.valor').value) || 0;
    const pago = parseFloat(tr.querySelector('.pago').value) || 0;
    total += (valor - pago);
  });
  document.querySelectorAll('#corpoExtra tr').forEach(tr => {
    const valor = parseFloat(tr.querySelector('.valor').value) || 0;
    const pago = parseFloat(tr.querySelector('.pago').value) || 0;
    total += (valor - pago);
  });
  document.getElementById('valorFinal').textContent = formatarMoeda(total);
}

function formatarMoeda(v) {
  return 'R$ ' + v.toFixed(2).replace('.', ',');
}

function coletarDados() {
  const funcionarios = [...document.querySelectorAll('#corpoFunc tr')].map(tr => {
    const inputs = tr.querySelectorAll('input');
    return {
      nome: inputs[0].value, funcao: inputs[1].value,
      horario1: inputs[2].value, horario2: inputs[3].value,
      valor: inputs[4].value, pago: inputs[5].value,
      forma: tr.querySelector('.forma') ? tr.querySelector('.forma').value : '',
      confirmadoPor: tr.dataset.confirmadoPor || '',
      confirmadoCor: tr.dataset.confirmadoCor || '',
      confirmadoEm: tr.dataset.confirmadoEm || ''
    };
  });
  const extras = [...document.querySelectorAll('#corpoExtra tr')].map(tr => {
    const inputs = tr.querySelectorAll('input');
    return {
      nome: inputs[0].value, horas: inputs[1].value,
      valor: inputs[2].value, pago: inputs[3].value,
      forma: tr.querySelector('.forma') ? tr.querySelector('.forma').value : '',
      confirmadoPor: tr.dataset.confirmadoPor || '',
      confirmadoCor: tr.dataset.confirmadoCor || '',
      confirmadoEm: tr.dataset.confirmadoEm || ''
    };
  });
  return { funcionarios, extras };
}

// ===== CONFIRMAÇÃO DE PAGAMENTO (check colorido) =====
function renderizarAssinatura(tr, dados) {
  const celula = tr.querySelector('.celula-assinatura');
  if (dados.confirmadoPor) {
    tr.dataset.confirmadoPor = dados.confirmadoPor;
    tr.dataset.confirmadoCor = dados.confirmadoCor || '';
    tr.dataset.confirmadoEm = dados.confirmadoEm || '';
    celula.innerHTML = `
      <span class="check-confirmado" style="color:${dados.confirmadoCor}" onclick="alternarConfirmacao(this.closest('tr'))">✅</span>
      <span class="confirmado-nome">${dados.confirmadoPor}</span>
    `;
  } else {
    celula.innerHTML = `<button class="assinar-btn" onclick="alternarConfirmacao(this.closest('tr'))">☐</button>`;
  }
}

function alternarConfirmacao(tr) {
  const jaConfirmadoPor = tr.dataset.confirmadoPor || '';

  if (jaConfirmadoPor === usuarioAtual) {
    renderizarAssinatura(tr, {});
    return;
  }

  const info = EMPRESAS[empresaAtual].usuarios[usuarioAtual];
  renderizarAssinatura(tr, {
    confirmadoPor: usuarioAtual,
    confirmadoCor: info.cor,
    confirmadoEm: new Date().toISOString()
  });
}

function preencherData(date) {
  document.getElementById('dia').value = String(date.getDate()).padStart(2,'0');
  document.getElementById('mes').value = String(date.getMonth()+1).padStart(2,'0');
  document.getElementById('ano').value = date.getFullYear();
  carregarDia();
}

function irParaHoje() {
  preencherData(new Date());
}

function irParaOntem() {
  const d = new Date();
  d.setDate(d.getDate() - 1);
  preencherData(d);
}

function caminhoDia(ano, mes, dia) {
  return `empresas/${empresaAtual}/dias/${ano}-${mes}-${dia}`;
}

async function salvarDia() {
  const dia = document.getElementById('dia').value.padStart(2,'0');
  const mes = document.getElementById('mes').value.padStart(2,'0');
  const ano = document.getElementById('ano').value;
  if (!dia || !mes || !ano || dia==='00' || mes==='00') {
    document.getElementById('status').textContent = 'Preencha dia, mês e ano antes de salvar.';
    return;
  }
  if (!db) {
    document.getElementById('status').textContent = 'Banco de dados não configurado ainda.';
    return;
  }
  const dados = coletarDados();
  dados.salvoPor = usuarioAtual;
  dados.salvoEm = new Date().toISOString();
  try {
    await db.ref(caminhoDia(ano, mes, dia)).set(dados);
    document.getElementById('status').textContent = `Salvo: ${dia}/${mes}/${ano}`;
  } catch(e) {
    document.getElementById('status').textContent = 'Erro ao salvar: ' + (e && e.message ? e.message : String(e));
  }
}

async function carregarDia() {
  const dia = document.getElementById('dia').value.padStart(2,'0');
  const mes = document.getElementById('mes').value.padStart(2,'0');
  const ano = document.getElementById('ano').value;
  if (!dia || !mes || !ano || dia==='00' || mes==='00' || !db) return;
  try {
    const snap = await db.ref(caminhoDia(ano, mes, dia)).once('value');
    const dados = snap.val();
    if (dados) {
      document.getElementById('corpoFunc').innerHTML = '';
      document.getElementById('corpoExtra').innerHTML = '';
      (dados.funcionarios || []).forEach(f => novaLinhaFunc(f));
      (dados.extras || []).forEach(e => novaLinhaExtra(e));
      document.getElementById('status').textContent = `Dia carregado: ${dia}/${mes}/${ano}`;
    } else {
      limparTudo();
      document.getElementById('status').textContent = `Dia ${dia}/${mes}/${ano} ainda sem registro.`;
    }
  } catch(e) {
    document.getElementById('status').textContent = 'Erro ao carregar: ' + (e && e.message ? e.message : String(e));
  }
}

function limparTudo() {
  document.getElementById('corpoFunc').innerHTML = '';
  document.getElementById('corpoExtra').innerHTML = '';
  novaLinhaFunc();
  novaLinhaExtra();
}

let todasLinhasRelatorio = [];

async function buscarFuncionario() {
  const termo = document.getElementById('buscaNome').value.trim().toLowerCase();
  const resultadoDiv = document.getElementById('buscaResultado');

  if (!termo) {
    resultadoDiv.innerHTML = '<p style="font-size:12px; color:#888;">Digite um nome para buscar.</p>';
    return;
  }
  if (!db) {
    resultadoDiv.innerHTML = '<p style="font-size:12px; color:#888;">Banco de dados não configurado ainda.</p>';
    return;
  }

  resultadoDiv.innerHTML = '<p style="font-size:12px; color:#888;">Buscando...</p>';

  try {
    const snap = await db.ref(`empresas/${empresaAtual}/dias`).once('value');
    const todosDias = snap.val() || {};
    const ocorrencias = [];

    Object.keys(todosDias).forEach(dataLabel => {
      const dados = todosDias[dataLabel];
      [...(dados.funcionarios||[]).map(f => ({...f, tipo:'Funcionário'})), ...(dados.extras||[]).map(f => ({...f, tipo:'Hora Extra'}))].forEach(item => {
        if (item.nome && item.nome.toLowerCase().includes(termo)) {
          ocorrencias.push({
            data: dataLabel,
            tipo: item.tipo,
            valor: parseFloat(item.valor) || 0,
            pago: parseFloat(item.pago) || 0,
            forma: item.forma || '—'
          });
        }
      });
    });

    ocorrencias.sort((a,b) => a.data.localeCompare(b.data));

    if (ocorrencias.length === 0) {
      resultadoDiv.innerHTML = '<p style="font-size:12px; color:#888;">Nenhum registro encontrado para esse nome.</p>';
      return;
    }

    let totalValor = 0, totalPago = 0;
    let html = `<p style="font-size:12px; color:#555; margin-bottom:8px;">${ocorrencias.length} dia(s) encontrado(s):</p>`;
    ocorrencias.forEach(o => {
      totalValor += o.valor;
      totalPago += o.pago;
      html += `
        <div class="report-item">
          <span>${o.data.split('-').reverse().join('/')} — ${o.tipo} (${o.forma})</span>
          <span>${formatarMoeda(o.valor)}</span>
        </div>`;
    });
    html += `<div class="report-item" style="font-weight:bold;"><span>Total</span><span>${formatarMoeda(totalValor)} (pago: ${formatarMoeda(totalPago)})</span></div>`;
    resultadoDiv.innerHTML = html;
  } catch(e) {
    resultadoDiv.innerHTML = '<p style="font-size:12px; color:#c04444;">Erro ao buscar: ' + (e && e.message ? e.message : String(e)) + '</p>';
  }
}

async function gerarRelatorio() {
  const rep = document.getElementById('relatorio');
  rep.style.display = 'block';
  document.getElementById('status').textContent = 'Carregando relatório...';

  if (!db) {
    document.getElementById('status').textContent = 'Banco de dados não configurado ainda.';
    return;
  }

  try {
    const snap = await db.ref(`empresas/${empresaAtual}/dias`).once('value');
    const todosDias = snap.val() || {};
    const linhas = [];

    Object.keys(todosDias).forEach(dataLabel => {
      const dados = todosDias[dataLabel];
      let diaTotal = 0, diaPago = 0, diaExtras = 0, diaPix = 0, diaDinheiro = 0;
      [...(dados.funcionarios||[]), ...(dados.extras||[])].forEach(item => {
        diaTotal += parseFloat(item.valor) || 0;
        const pagoItem = parseFloat(item.pago) || 0;
        diaPago += pagoItem;
        if (item.forma === 'Pix') diaPix += pagoItem;
        if (item.forma === 'Dinheiro') diaDinheiro += pagoItem;
      });
      (dados.extras || []).forEach(item => {
        diaExtras += parseFloat(item.valor) || 0;
      });
      linhas.push({ data: dataLabel, total: diaTotal, pago: diaPago, restante: diaTotal - diaPago, salvoPor: dados.salvoPor, extras: diaExtras, pix: diaPix, dinheiro: diaDinheiro });
    });

    linhas.sort((a,b) => a.data.localeCompare(b.data));
    todasLinhasRelatorio = linhas;
    document.querySelectorAll('.filtro-relatorio button').forEach(b => b.classList.remove('ativo'));
    document.querySelector('.filtro-relatorio button').classList.add('ativo');
    renderizarRelatorioFiltrado(linhas);
    document.getElementById('status').textContent = 'Relatório atualizado.';
  } catch(e) {
    document.getElementById('status').textContent = 'Erro ao carregar relatório: ' + (e && e.message ? e.message : String(e));
  }
}

function exportarPDF() {
  const nomeEmpresa = EMPRESAS[empresaAtual]?.nome || '';
  const filtroAtivo = document.querySelector('.filtro-relatorio button.ativo');
  const periodoTexto = filtroAtivo ? filtroAtivo.textContent : 'Todo o período';

  document.getElementById('pdfEmpresa').textContent = `Relatório de Pagamentos — ${nomeEmpresa}`;
  document.getElementById('pdfPeriodo').textContent = `Período: ${periodoTexto}`;
  document.getElementById('pdfGeradoPor').textContent = `Gerado por ${usuarioAtual} em ${new Date().toLocaleString('pt-BR')}`;

  window.print();
}

function abrirOutroPeriodo(botao) {
  document.querySelectorAll('.filtro-relatorio button').forEach(b => b.classList.remove('ativo'));
  botao.classList.add('ativo');
  document.getElementById('outroPeriodoBox').style.display = 'flex';
}

function filtrarPorDataEspecifica() {
  const dataEscolhida = document.getElementById('dataEspecifica').value; // formato AAAA-MM-DD
  if (!dataEscolhida) return;
  const linhasFiltradas = todasLinhasRelatorio.filter(l => l.data === dataEscolhida);
  renderizarRelatorioFiltrado(linhasFiltradas);
}

function filtrarRelatorio(periodo, botao) {
  document.getElementById('outroPeriodoBox').style.display = 'none';
  document.querySelectorAll('.filtro-relatorio button').forEach(b => b.classList.remove('ativo'));
  botao.classList.add('ativo');

  const hoje = new Date();
  let linhasFiltradas = todasLinhasRelatorio;

  if (periodo === 'hoje') {
    const chaveHoje = `${hoje.getFullYear()}-${String(hoje.getMonth()+1).padStart(2,'0')}-${String(hoje.getDate()).padStart(2,'0')}`;
    linhasFiltradas = todasLinhasRelatorio.filter(l => l.data === chaveHoje);
  } else if (periodo === 'semana') {
    const inicioSemana = new Date(hoje);
    inicioSemana.setDate(hoje.getDate() - hoje.getDay());
    inicioSemana.setHours(0,0,0,0);
    linhasFiltradas = todasLinhasRelatorio.filter(l => new Date(l.data) >= inicioSemana);
  } else if (periodo === 'mes') {
    const mesAtual = `${hoje.getFullYear()}-${String(hoje.getMonth()+1).padStart(2,'0')}`;
    linhasFiltradas = todasLinhasRelatorio.filter(l => l.data.startsWith(mesAtual));
  }

  renderizarRelatorioFiltrado(linhasFiltradas);
}

function renderizarRelatorioFiltrado(linhas) {
  let totalGeral = 0, totalPago = 0, totalRestante = 0, totalPix = 0, totalDinheiro = 0;
  linhas.forEach(l => {
    totalGeral += l.total;
    totalPago += l.pago;
    totalRestante += l.restante;
    totalPix += l.pix || 0;
    totalDinheiro += l.dinheiro || 0;
  });

  document.getElementById('repTotal').textContent = formatarMoeda(totalGeral);
  document.getElementById('repPago').textContent = formatarMoeda(totalPago);
  document.getElementById('repRestante').textContent = formatarMoeda(totalRestante);
  document.getElementById('repDias').textContent = linhas.length;
  document.getElementById('repPix').textContent = formatarMoeda(totalPix);
  document.getElementById('repDinheiro').textContent = formatarMoeda(totalDinheiro);

  const repLista = document.getElementById('repLista');
  repLista.innerHTML = linhas.length ? '' : '<p>Nenhum dia neste período.</p>';
  linhas.forEach(l => {
    const div = document.createElement('div');
    div.className = 'report-item';
    div.innerHTML = `<span>${l.data.split('-').reverse().join('/')}${l.salvoPor ? ' — ' + l.salvoPor : ''}</span><span>${formatarMoeda(l.restante)} restante</span>`;
    repLista.appendChild(div);
  });

  desenharGraficoExtras(linhas);
}

let graficoExtrasChart = null;
function desenharGraficoExtras(linhas) {
  const ctx = document.getElementById('graficoExtras').getContext('2d');
  const labels = linhas.map(l => l.data.split('-').reverse().join('/'));
  const valores = linhas.map(l => l.extras || 0);

  if (graficoExtrasChart) graficoExtrasChart.destroy();
  graficoExtrasChart = new Chart(ctx, {
    type: 'bar',
    data: {
      labels: labels,
      datasets: [{
        label: 'Horas extras (R$)',
        data: valores,
        backgroundColor: '#F2C200',
        borderColor: '#1a1a1a',
        borderWidth: 1
      }]
    },
    options: {
      responsive: true,
      plugins: { legend: { display: false } },
      scales: {
        y: { beginAtZero: true, ticks: { callback: v => 'R$ ' + v } }
      }
    }
  });
}

// inicializa com uma linha de cada
novaLinhaFunc();
novaLinhaExtra();

document.getElementById('ano').addEventListener('change', carregarDia);
document.getElementById('mes').addEventListener('change', carregarDia);
document.getElementById('dia').addEventListener('change', carregarDia);
</script>

</body>
</html>
