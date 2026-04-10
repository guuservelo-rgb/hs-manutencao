# hs-manutencao
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HS - Manutenção Elétrica</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>
    <style>
        :root { --primary: #004a8d; --secondary: #333; --bg: #f0f2f5; }
        body { font-family: 'Segoe UI', Arial, sans-serif; background: var(--bg); margin: 0; padding: 0; }
        .container { max-width: 800px; margin: 0 auto; padding: 20px; }
        .card { background: white; padding: 30px; border-radius: 12px; box-shadow: 0 4px 15px rgba(0,0,0,0.1); text-align: center; }
        
        h1 { color: var(--primary); letter-spacing: 2px; }
        .btn { background: var(--primary); color: white; border: none; padding: 15px 25px; border-radius: 8px; cursor: pointer; font-size: 16px; font-weight: bold; margin: 10px; transition: 0.3s; }
        .btn:hover { opacity: 0.8; transform: translateY(-2px); }
        .btn-sec { background: #555; }
        
        input, textarea { width: 100%; padding: 12px; margin: 10px 0; border: 1px solid #ddd; border-radius: 6px; box-sizing: border-box; }
        .screen { display: none; animation: fadeIn 0.4s; }
        .active { display: block; }

        /* Estilo para as Tabelas de Materiais no Formulário */
        .item-row { display: grid; grid-template-columns: 3fr 1fr 1fr; gap: 10px; margin-bottom: 5px; }

        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }

        /* Modelos de Impressão (Escondidos na tela) */
        #print-area { display: none; }
        .print-page { width: 210mm; padding: 15mm; background: white; color: black; text-align: left; }
        .header-print { border-bottom: 2px solid var(--primary); margin-bottom: 20px; padding-bottom: 10px; text-align: center; }
        table { width: 100%; border-collapse: collapse; }
        th { background: #444; color: white; padding: 8px; }
        td { border-bottom: 1px solid #eee; padding: 8px; }
    </style>
</head>
<body>

<div class="container">
    <div id="screen-home" class="screen active card">
        <h1>HS - MANUTENÇÃO ELÉTRICA</h1>
        <br>
        <button class="btn" onclick="showScreen('screen-client-form')">Criar Ordem de Serviço</button>
        <button class="btn btn-sec" onclick="alert('Funcionalidade de buscar clientes antigos em breve!')">Meus Clientes</button>
    </div>

    <div id="screen-client-form" class="screen card">
        <h2>Novo Cliente</h2>
        <input type="text" id="cli-nome" placeholder="Nome do Cliente">
        <input type="text" id="cli-end" placeholder="Endereço Completo">
        <input type="text" id="cli-resp" placeholder="Responsável">
        <button class="btn" onclick="saveClient()">Salvar Cliente</button>
        <button class="btn btn-sec" onclick="showScreen('screen-home')">Voltar</button>
    </div>

    <div id="screen-project" class="screen card">
        <h2 id="view-cli-nome">Projeto: Cliente</h2>
        <p id="view-cli-end"></p>
        <hr>
        <div style="display: flex; justify-content: center; gap: 20px;">
            <div>
                <button class="btn" onclick="showScreen('screen-budget-form')">Criar Orçamento</button>
            </div>
            <div>
                <button class="btn" onclick="showScreen('screen-material-form')">Lista de Materiais</button>
            </div>
        </div>
        <br>
        <button class="btn btn-sec" onclick="showScreen('screen-home')">Finalizar e Sair</button>
    </div>

    <div id="screen-budget-form" class="screen card">
        <h2>Criar Orçamento Profissional</h2>
        <textarea id="orc-escopo" rows="4" placeholder="Escopo do Trabalho (Ex: Instalação de painéis...)"></textarea>
        <textarea id="orc-garantia" rows="3" placeholder="Diferencial e Garantia"></textarea>
        <input type="number" id="orc-mo" placeholder="Valor Mão de Obra (R$)">
        <button class="btn" onclick="saveBudget()">Salvar Orçamento</button>
        <button class="btn btn-sec" onclick="generatePDF('orcamento')">Gerar Orçamento em PDF</button>
        <button class="btn btn-sec" onclick="showScreen('screen-project')">Voltar</button>
    </div>

    <div id="screen-material-form" class="screen card">
        <h2>Criar Lista de Materiais</h2>
        <div id="material-inputs">
            <div class="item-row">
                <input type="text" placeholder="Material" class="mat-desc">
                <input type="number" placeholder="Qtd" class="mat-qtd">
                <input type="number" placeholder="Preço" class="mat-val">
            </div>
        </div>
        <button class="btn btn-sec" onclick="addMaterialRow()">+ Adicionar Item</button>
        <br><br>
        <button class="btn" onclick="saveMaterials()">Salvar Lista</button>
        <button class="btn btn-sec" onclick="generatePDF('lista')">Gerar PDF da Lista</button>
        <button class="btn btn-sec" onclick="showScreen('screen-project')">Voltar</button>
    </div>
</div>

<div id="print-area">
    <div id="pdf-template" class="print-page">
        <div class="header-print">
            <h1 id="pdf-h1">HS MANUTENÇÃO ELÉTRICA</h1>
            <strong id="pdf-tipo">DOCUMENTO</strong>
        </div>
        <p><strong>Cliente:</strong> <span id="pdf-cliente"></span></p>
        <p><strong>Endereço:</strong> <span id="pdf-endereco"></span></p>
        <p><strong>Responsável:</strong> <span id="pdf-responsavel"></span></p>
        <hr>
        <div id="pdf-content"></div>
    </div>
</div>

<script>
    let currentClient = {};

    function showScreen(id) {
        document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
        document.getElementById(id).classList.add('active');
        window.scrollTo(0,0);
    }

    function saveClient() {
        currentClient = {
            nome: document.getElementById('cli-nome').value,
            endereco: document.getElementById('cli-end').value,
            responsavel: document.getElementById('cli-resp').value,
            orcamento: {},
            materiais: []
        };
        
        if(!currentClient.nome) return alert("Digite o nome do cliente");

        document.getElementById('view-cli-nome').innerText = "Cliente: " + currentClient.nome;
        document.getElementById('view-cli-end').innerText = currentClient.endereco;
        
        // Simulação de salvar no "banco de dados" do navegador
        localStorage.setItem('last_client', JSON.stringify(currentClient));
        
        showScreen('screen-project');
    }

    function addMaterialRow() {
        const div = document.createElement('div');
        div.className = 'item-row';
        div.innerHTML = `<input type="text" placeholder="Material" class="mat-desc">
                         <input type="number" placeholder="Qtd" class="mat-qtd">
                         <input type="number" placeholder="Preço" class="mat-val">`;
        document.getElementById('material-inputs').appendChild(div);
    }

    function saveMaterials() {
        const rows = document.querySelectorAll('.item-row');
        currentClient.materiais = [];
        rows.forEach(row => {
            const desc = row.querySelector('.mat-desc').value;
            if(desc) {
                currentClient.materiais.push({
                    desc: desc,
                    qtd: row.querySelector('.mat-qtd').value || 0,
                    val: row.querySelector('.mat-val').value || 0
                });
            }
        });
        alert("Lista de materiais salva no projeto!");
    }

    function saveBudget() {
        currentClient.orcamento = {
            escopo: document.getElementById('orc-escopo').value,
            garantia: document.getElementById('orc-garantia').value,
            mo: document.getElementById('orc-mo').value
        };
        alert("Orçamento salvo no projeto!");
    }

    function generatePDF(tipo) {
        const content = document.getElementById('pdf-content');
        document.getElementById('pdf-cliente').innerText = currentClient.nome;
        document.getElementById('pdf-endereco').innerText = currentClient.endereco;
        document.getElementById('pdf-responsavel').innerText = currentClient.responsavel;

        if(tipo === 'lista') {
            document.getElementById('pdf-tipo').innerText = "LISTA DE MATERIAIS";
            let html = `<table><thead><tr><th>Item</th><th>Qtd</th><th>Unit.</th><th>Total</th></tr></thead><tbody>`;
            let totalGeral = 0;
            currentClient.materiais.forEach((m, i) => {
                let total = m.qtd * m.val;
                totalGeral += total;
                html += `<tr><td>${m.desc}</td><td>${m.qtd}</td><td>R$ ${m.val}</td><td>R$ ${total.toFixed(2)}</td></tr>`;
            });
            html += `</tbody></table><h3>TOTAL ESTIMADO: R$ ${totalGeral.toFixed(2)}</h3>`;
            content.innerHTML = html;
        } else {
            document.getElementById('pdf-tipo').innerText = "PROPOSTA DE SERVIÇO";
            content.innerHTML = `
                <h3>ESCOPO DO TRABALHO:</h3><p>${currentClient.orcamento.escopo || ''}</p>
                <h3>DIFERENCIAL E GARANTIA:</h3><p>${currentClient.orcamento.garantia || ''}</p>
                <hr>
                <h3>INVESTIMENTO MÃO DE OBRA: R$ ${currentClient.orcamento.mo || '0,00'}</h3>
            `;
        }

        const element = document.getElementById('pdf-template');
        document.getElementById('print-area').style.display = 'block';
        
        html2pdf().from(element).set({
            margin: 10,
            filename: `${tipo}_${currentClient.nome}.pdf`,
            html2canvas: { scale: 2 },
            jsPDF: { unit: 'mm', format: 'a4', orientation: 'portrait' }
        }).save().then(() => {
            document.getElementById('print-area').style.display = 'none';
        });
    }
</script>

</body>
</html>
