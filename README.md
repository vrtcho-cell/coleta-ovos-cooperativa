<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#1b5e20" />
  <title>Coleta de Ovos - Cooperativa</title>
  <style>
    :root {
      --primary: #2e7d32;
      --primary-dark: #1b5e20;
      --bg: #f3f5f3;
      --card: #ffffff;
      --text: #1f2937;
      --muted: #6b7280;
      --danger: #dc2626;
      --border: #e5e7eb;
    }
    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
    body { margin: 0; background: var(--bg); color: var(--text); padding: 14px; }
    .container { max-width: 580px; margin: 0 auto; }
    .card {
      background: var(--card); border-radius: 14px; padding: 18px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.06); margin-bottom: 14px;
    }
    h2, h3 { margin-top: 0; color: var(--primary-dark); }
    label { display: block; font-size: 0.9rem; font-weight: 600; margin-bottom: 6px; }
    input, button {
      width: 100%; padding: 12px; border-radius: 10px; font-size: 1rem;
      border: 1px solid var(--border); margin-bottom: 12px;
    }
    button {
      background: var(--primary); color: #fff; font-weight: 600; border: none; cursor: pointer;
    }
    button:active { transform: scale(0.99); }
    button.secondary { background: #4b5563; }
    button.outline { background: transparent; color: var(--primary-dark); border: 1px solid var(--primary); }
    button.danger { background: var(--danger); padding: 6px 10px; font-size: 0.85rem; width: auto; margin: 0; }
    button.edit { background: #0284c7; padding: 6px 10px; font-size: 0.85rem; width: auto; margin: 0; }
    .badge {
      display: inline-block; background: #dcfce7; color: #166534;
      padding: 4px 10px; border-radius: 20px; font-size: 0.8rem; font-weight: 700;
    }
    .preview-box {
      background: #f0fdf4; border: 1px dashed #16a34a; padding: 12px;
      border-radius: 10px; text-align: center; margin-bottom: 12px; font-weight: 700; color: #166534;
    }
    .row-between { display: flex; justify-content: space-between; align-items: center; gap: 8px; }
    table { width: 100%; border-collapse: collapse; font-size: 0.9rem; }
    th, td { padding: 10px 6px; border-bottom: 1px solid var(--border); text-align: left; }
    th { background: #f9fafb; font-size: 0.85rem; color: var(--muted); }
    .hidden { display: none; }
    .summary-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
    .stat { background: #f9fafb; padding: 12px; border-radius: 10px; text-align: center; border: 1px solid var(--border); }
    .stat span { font-size: 0.82rem; color: var(--muted); }
    .stat strong { display: block; font-size: 1.35rem; color: var(--primary-dark); margin-top: 4px; }
    #loader { text-align: center; color: var(--primary-dark); font-weight: 600; padding: 8px; }
    .config-link { font-size: 0.82rem; color: var(--muted); text-align: center; cursor: pointer; text-decoration: underline; margin-top: 6px; }
  </style>
</head>
<body>
  <div class="container">
    <!-- CONFIGURAÇÃO DA URL DO BANCO DE DADOS -->
    <div id="configScreen" class="card hidden">
      <h3>Conectar Banco de Dados</h3>
      <p style="font-size: 0.9rem; color: var(--muted);">Cole abaixo a URL do App da Web gerada no Google Apps Script:</p>
      <input type="url" id="apiUrlInput" placeholder="https://script.google.com/macros/s/.../exec" />
      <button onclick="saveApiUrl()">Salvar Conexão</button>
      <button class="secondary" onclick="closeConfig()">Voltar</button>
    </div>

    <!-- TELA DE LOGIN -->
    <div id="loginScreen" class="card">
      <h2>Coleta de Ovos</h2>
      <p style="color: var(--muted); font-size: 0.95rem;">Digite seu código PIN individual para registrar ou consultar entregas.</p>
      <label for="pinInput">Código PIN</label>
      <input type="password" id="pinInput" inputmode="numeric" placeholder="Ex: 1001" onkeyup="if(event.key==='Enter') login()" />
      <button onclick="login()">Entrar</button>
      <div id="loginMsg" style="color: var(--danger); font-size: 0.9rem; text-align: center;"></div>
      <div class="config-link" onclick="openConfig()">Configurar link da planilha</div>
    </div>

    <!-- TELA PRINCIPAL -->
    <div id="appScreen" class="hidden">
      <div class="card row-between">
        <div>
          <span class="badge" id="userRoleBadge">PRODUTOR</span>
          <h3 style="margin: 6px 0 0;" id="userNameTitle">Produtor</h3>
        </div>
        <button class="secondary" style="width: auto; margin: 0; padding: 8px 14px;" onclick="logout()">Sair</button>
      </div>

      <!-- RESUMO DO MÊS -->
      <div class="card">
        <label for="monthFilter">Mês de Referência</label>
        <input type="month" id="monthFilter" onchange="renderAll()" />
        <div class="summary-grid">
          <div class="stat">
            <span>Bandejas (30 un)</span>
            <strong id="totalBandejas">0</strong>
          </div>
          <div class="stat">
            <span>Total em Dúzias</span>
            <strong id="totalDuzias">0</strong>
          </div>
        </div>
      </div>

      <!-- NOVO LANÇAMENTO / EDIÇÃO -->
      <div class="card">
        <h3 id="formTitle">Registrar Coleta / Entrega</h3>
        <input type="hidden" id="editId" />
        <label for="dataInput">Data</label>
        <input type="date" id="dataInput" />

        <label for="bandejasInput">Quantidade de Bandejas (30 ovos cada)</label>
        <input type="number" id="bandejasInput" step="0.5" min="0.5" placeholder="Ex: 12" oninput="updatePreview()" />

        <div class="preview-box" id="conversionPreview">
          Equivalente: 0 dúzias (0 ovos)
        </div>

        <button onclick="saveRecord()" id="saveBtn">Salvar Lançamento</button>
        <button onclick="cancelEdit()" id="cancelEditBtn" class="secondary hidden">Cancelar Edição</button>
      </div>

      <!-- RELATÓRIO CONSOLIDADO (ADMIN) -->
      <div class="card hidden" id="adminReportCard">
        <div class="row-between" style="margin-bottom: 10px;">
          <h3 style="margin: 0;">Relatório Mensal Consolidado</h3>
          <button class="outline" style="width: auto; margin: 0; padding: 6px 12px; font-size: 0.85rem;" onclick="exportCSV()">Baixar CSV</button>
        </div>
        <table>
          <thead>
            <tr>
              <th>Produtor</th>
              <th>Bandejas</th>
              <th>Dúzias</th>
            </tr>
          </thead>
          <tbody id="adminSummaryBody"></tbody>
        </table>
      </div>

      <!-- HISTÓRICO DO MÊS -->
      <div class="card">
        <div class="row-between" style="margin-bottom: 8px;">
          <h3 style="margin: 0;">Registros do Mês</h3>
          <button class="outline" style="width: auto; margin: 0; padding: 5px 10px; font-size: 0.8rem;" onclick="refreshData()">Atualizar</button>
        </div>
        <div id="loader" class="hidden">Sincronizando dados...</div>
        <div style="overflow-x: auto;">
          <table>
            <thead>
              <tr>
                <th>Data</th>
                <th id="thProdutor" class="hidden">Produtor</th>
                <th>Band.</th>
                <th>Dúzias</th>
                <th>Ações</th>
              </tr>
            </thead>
            <tbody id="recordsBody"></tbody>
          </table>
        </div>
      </div>
    </div>
  </div>

  <script>
    // Opcional: cole sua URL do Apps Script (/exec) aqui para já abrir direto na tela do PIN
    const DEFAULT_API_URL = "";

    let currentUser = null;
    let allRecords = [];

    function getApiUrl() {
      return localStorage.getItem("coop_ovos_api_url") || DEFAULT_API_URL;
    }

    function openConfig() {
      document.getElementById("apiUrlInput").value = getApiUrl();
      document.getElementById("loginScreen").classList.add("hidden");
      document.getElementById("configScreen").classList.remove("hidden");
    }

    function closeConfig() {
      document.getElementById("configScreen").classList.add("hidden");
      document.getElementById("loginScreen").classList.remove("hidden");
    }

    function saveApiUrl() {
      const url = document.getElementById("apiUrlInput").value.trim();
      if (!url.startsWith("https://script.google.com/")) {
        alert("Cole a URL válida do Google Apps Script (começa com https://script.google.com/...).");
        return;
      }
      localStorage.setItem("coop_ovos_api_url", url);
      alert("Conexão salva com sucesso!");
      closeConfig();
    }

    const today = new Date();
    const yyyy = today.getFullYear();
    const mm = String(today.getMonth() + 1).padStart(2, "0");
    const dd = String(today.getDate()).padStart(2, "0");
    document.getElementById("dataInput").value = `${yyyy}-${mm}-${dd}`;
    document.getElementById("monthFilter").value = `${yyyy}-${mm}`;

    if (!getApiUrl()) {
      openConfig();
    }

    function updatePreview() {
      const b = parseFloat(document.getElementById("bandejasInput").value) || 0;
      const duzias = (b * 2.5).toLocaleString("pt-BR", { minimumFractionDigits: 1, maximumFractionDigits: 2 });
      const ovos = Math.round(b * 30).toLocaleString("pt-BR");
      document.getElementById("conversionPreview").textContent = `Equivalente: ${duzias} dúzias (${ovos} ovos)`;
    }

    async function apiCall(payload) {
      const url = getApiUrl();
      if (!url) {
        openConfig();
        return { ok: false, error: "Configure o link da planilha primeiro." };
      }
      document.getElementById("loader").classList.remove("hidden");
      try {
        const res = await fetch(url, {
          method: "POST",
          body: JSON.stringify(payload)
        });
        return await res.json();
      } catch (e) {
        return { ok: false, error: "Falha de conexão com a planilha." };
      } finally {
        document.getElementById("loader").classList.add("hidden");
      }
    }

    async function login() {
      const pin = document.getElementById("pinInput").value.trim();
      if (!pin) return;
      document.getElementById("loginMsg").textContent = "Entrando...";
      const res = await apiCall({ action: "login", pin });
      if (!res.ok) {
        document.getElementById("loginMsg").textContent = res.error || "PIN inválido.";
        return;
      }
      currentUser = res.user;
      allRecords = res.records || [];
      document.getElementById("loginMsg").textContent = "";
      document.getElementById("loginScreen").classList.add("hidden");
      document.getElementById("appScreen").classList.remove("hidden");

      document.getElementById("userNameTitle").textContent = currentUser.nome;
      document.getElementById("userRoleBadge").textContent = currentUser.perfil;

      if (currentUser.perfil === "ADMIN") {
        document.getElementById("adminReportCard").classList.remove("hidden");
        document.getElementById("thProdutor").classList.remove("hidden");
      } else {
        document.getElementById("adminReportCard").classList.add("hidden");
        document.getElementById("thProdutor").classList.add("hidden");
      }
      renderAll();
    }

    async function refreshData() {
      if (!currentUser) return;
      const res = await apiCall({ action: "login", pin: currentUser.pin });
      if (res.ok) {
        allRecords = res.records || [];
        renderAll();
      }
    }

    function logout() {
      currentUser = null;
      allRecords = [];
      document.getElementById("pinInput").value = "";
      document.getElementById("appScreen").classList.add("hidden");
      document.getElementById("loginScreen").classList.remove("hidden");
    }

    async function saveRecord() {
      const id = document.getElementById("editId").value;
      const data = document.getElementById("dataInput").value;
      const bandejas = parseFloat(document.getElementById("bandejasInput").value);

      if (!data || !bandejas || bandejas <= 0) {
        alert("Informe a data e a quantidade de bandejas.");
        return;
      }

      const res = await apiCall({
        action: "save",
        pin: currentUser.pin,
        id: id || null,
        data,
        bandejas
      });

      if (!res.ok) {
        alert(res.error || "Erro ao salvar.");
        return;
      }

      allRecords = res.records;
      cancelEdit();
      renderAll();
    }

    function editRecord(rec) {
      document.getElementById("editId").value = rec.id;
      document.getElementById("dataInput").value = rec.data;
      document.getElementById("bandejasInput").value = rec.bandejas;
      document.getElementById("formTitle").textContent = "Editar Lançamento";
      document.getElementById("saveBtn").textContent = "Atualizar";
      document.getElementById("cancelEditBtn").classList.remove("hidden");
      updatePreview();
      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    function cancelEdit() {
      document.getElementById("editId").value = "";
      document.getElementById("bandejasInput").value = "";
      document.getElementById("formTitle").textContent = "Registrar Coleta / Entrega";
      document.getElementById("saveBtn").textContent = "Salvar Lançamento";
      document.getElementById("cancelEditBtn").classList.add("hidden");
      updatePreview();
    }

    async function deleteRecord(id) {
      if (!confirm("Excluir este lançamento?")) return;
      const res = await apiCall({ action: "delete", pin: currentUser.pin, id });
      if (!res.ok) {
        alert(res.error || "Erro ao excluir.");
        return;
      }
      allRecords = res.records;
      renderAll();
    }

    function renderAll() {
      const selectedMonth = document.getElementById("monthFilter").value;
      const filtered = allRecords
        .filter(r => r.data.startsWith(selectedMonth))
        .sort((a, b) => b.data.localeCompare(a.data));

      let sumBandejas = 0;
      let sumDuzias = 0;
      const byProducer = {};

      const tbody = document.getElementById("recordsBody");
      tbody.innerHTML = "";

      filtered.forEach(r => {
        sumBandejas += r.bandejas;
        sumDuzias += r.duzias;

        if (!byProducer[r.produtor]) {
          byProducer[r.produtor] = { bandejas: 0, duzias: 0 };
        }
        byProducer[r.produtor].bandejas += r.bandejas;
        byProducer[r.produtor].duzias += r.duzias;

        const [y, m, d] = r.data.split("-");
        const tr = document.createElement("tr");
        tr.innerHTML = `
          <td>${d}/${m}</td>
          ${currentUser.perfil === "ADMIN" ? `<td>${r.produtor}</td>` : ""}
          <td>${r.bandejas}</td>
          <td><strong>${r.duzias.toLocaleString("pt-BR")}</strong></td>
          <td style="white-space: nowrap;">
            <button class="edit" onclick='editRecord(${JSON.stringify(r)})'>Editar</button>
            <button class="danger" onclick='deleteRecord("${r.id}")'>X</button>
          </td>
        `;
        tbody.appendChild(tr);
      });

      document.getElementById("totalBandejas").textContent = sumBandejas.toLocaleString("pt-BR");
      document.getElementById("totalDuzias").textContent = sumDuzias.toLocaleString("pt-BR");

      if (currentUser.perfil === "ADMIN") {
        const adminBody = document.getElementById("adminSummaryBody");
        adminBody.innerHTML = "";
        Object.keys(byProducer).sort().forEach(prod => {
          const item = byProducer[prod];
          const tr = document.createElement("tr");
          tr.innerHTML = `
            <td>${prod}</td>
            <td>${item.bandejas.toLocaleString("pt-BR")}</td>
            <td><strong>${item.duzias.toLocaleString("pt-BR")}</strong></td>
          `;
          adminBody.appendChild(tr);
        });
      }
    }

    function exportCSV() {
      const selectedMonth = document.getElementById("monthFilter").value;
      const filtered = allRecords.filter(r => r.data.startsWith(selectedMonth));
      let csv = "Data;Produtor;Bandejas;Duzias\n";
      filtered.forEach(r => {
        csv += `${r.data};${r.produtor};${String(r.bandejas).replace(".", ",")};${String(r.duzias).replace(".", ",")}\n`;
      });
      const blob = new Blob(["\uFEFF" + csv], { type: "text/csv;charset=utf-8;" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = `Relatorio_Ovos_${selectedMonth}.csv`;
      a.click();
    }
  </script>
</body>
</html>
