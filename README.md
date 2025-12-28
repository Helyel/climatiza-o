# climatiza-o
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ClimaExpert AI - Assistente Técnico</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        body { background-color: #0f172a; color: #f8fafc; font-family: 'Segoe UI', Roboto, sans-serif; }
        .glass-card { background: rgba(30, 41, 59, 0.7); backdrop-filter: blur(10px); border: 1px solid rgba(255,255,255,0.1); }
        .btn-primary { background: linear-gradient(135deg, #3b82f6 0%, #2563eb 100%); transition: all 0.3s ease; }
        .btn-primary:active { transform: scale(0.95); }
        .loading-spinner { border: 3px solid rgba(255,255,255,0.1); border-top: 3px solid #3b82f6; border-radius: 50%; width: 24px; height: 24px; animation: spin 1s linear infinite; }
        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }
    </style>
</head>
<body class="p-4 md:max-w-2xl mx-auto">

    <!-- Header -->
    <header class="mb-6 text-center mt-4">
        <h1 class="text-2xl font-bold text-blue-400"><i class="fas fa-snowflake mr-2"></i>CLIMA-EXPERT AI</h1>
        <p class="text-gray-400 text-sm">Guia Técnico Inverter & Convencional</p>
    </header>

    <!-- Configuração da API (Pode ser escondida em produção) -->
    <div id="api-config" class="mb-4 glass-card p-4 rounded-xl">
        <label class="block text-xs font-semibold mb-2 text-gray-400 uppercase">Chave da API Gemini</label>
        <input type="password" id="apiKey" class="w-full bg-slate-900 border border-slate-700 rounded-lg p-2 text-sm" placeholder="Cole sua API Key aqui...">
    </div>

    <!-- Formulário Principal -->
    <main class="space-y-4">
        <div class="glass-card p-5 rounded-2xl shadow-xl">
            <div class="grid grid-cols-2 gap-3 mb-4">
                <div>
                    <label class="block text-xs font-bold text-gray-400 mb-1 uppercase">Marca</label>
                    <select id="marca" class="w-full bg-slate-800 border border-slate-600 rounded-lg p-3 text-white">
                        <option value="">Selecione...</option>
                        <option value="Samsung">Samsung</option>
                        <option value="LG">LG</option>
                        <option value="Midea">Midea/Springer</option>
                        <option value="Gree">Gree</option>
                        <option value="Philco">Philco</option>
                        <option value="Consul">Consul</option>
                        <option value="Daikin">Daikin</option>
                        <option value="Electrolux">Electrolux</option>
                        <option value="TCL">TCL</option>
                        <option value="Fujitsu">Fujitsu</option>
                        <option value="Outra">Outra</option>
                    </select>
                </div>
                <div>
                    <label class="block text-xs font-bold text-gray-400 mb-1 uppercase">Modelo (Opcional)</label>
                    <input type="text" id="modelo" class="w-full bg-slate-800 border border-slate-600 rounded-lg p-3 text-white" placeholder="Ex: WindFree">
                </div>
            </div>

            <div class="mb-4">
                <label class="block text-xs font-bold text-gray-400 mb-1 uppercase">Código de Erro ou Sintoma</label>
                <input type="text" id="problema" class="w-full bg-slate-800 border border-slate-600 rounded-lg p-3 text-white" placeholder="Ex: E101 ou 'Não liga compressor'">
            </div>

            <button onclick="diagnosticar()" id="btnDiag" class="btn-primary w-full py-4 rounded-xl font-bold flex justify-center items-center gap-2">
                <i class="fas fa-stethoscope"></i> DIAGNOSTICAR AGORA
            </button>
        </div>

        <!-- Área de Resultado -->
        <div id="resultado" class="hidden glass-card p-5 rounded-2xl border-l-4 border-blue-500 animate-fade-in">
            <div id="res-header" class="flex items-center gap-2 mb-3 text-blue-400 font-bold border-b border-slate-700 pb-2">
                <i class="fas fa-microchip"></i> DIAGNÓSTICO IA
            </div>
            <div id="res-content" class="text-sm leading-relaxed space-y-4 text-gray-200">
                <!-- Resposta da IA entra aqui -->
            </div>
        </div>

        <!-- Dicas Rápidas / Checklist -->
        <div class="grid grid-cols-2 gap-3">
            <div onclick="verChecklist()" class="glass-card p-3 rounded-lg text-center cursor-pointer hover:bg-slate-700">
                <i class="fas fa-tasks text-green-400 mb-1"></i>
                <span class="block text-xs font-bold">Checklist</span>
            </div>
            <div onclick="verSensores()" class="glass-card p-3 rounded-lg text-center cursor-pointer hover:bg-slate-700">
                <i class="fas fa-thermometer-half text-yellow-400 mb-1"></i>
                <span class="block text-xs font-bold">Sensores (kΩ)</span>
            </div>
        </div>
    </main>

    <footer class="mt-8 text-center text-gray-500 text-xs pb-6">
        ClimaExpert AI v1.0 • Baseado no Guia Técnico de Refrigeração
    </footer>

    <script>
        // BASE DE CONHECIMENTO EXTRAÍDA DO PDF (RESUMO TÉCNICO)
        const PDF_DATABASE = {
            samsung: "Sensores 10k (25°C). E101/E1: Falha comunicação (Fio S). E121: Sensor Amb interna. E122/E123: Sensor Tubo interna. E464: Pico corrente IPM. E461: Compressor não parte. 3 Leds piscando: Erro configuração/EEPROM.",
            lg: "Sensors: Amb 10k, Tubo 5k. CH05: Comunicação. CH01/02: Sensores Evap. CH10: Ventilador interno travado. CH21: Pico corrente IPM. CH23: Baixa tensão DC Link (<190V). CH26: Compressor travado/queimado.",
            midea: "Sensores 10k. E1: Comunicação. E3: Ventilador interno. E5: Sensor Amb. EC: Vazamento gás. P0: Proteção IPM. P4: Proteção Compressor.",
            gree: "Sensores variam (15k ou 20k). E6: Falha comunicação (Cabo sinal ou fusível). H6: Motor ventilador interno. F1/F2: Sensores. F0: Vazamento/Entupimento. H3: Sobrecarga. U1: Corrente fase compressor.",
            daikin: "Erro no 'Cancel' do controle. U4: Comunicação. A5: Alta pressão/Antigelo. L5: Sobrecorrente IPM. E7: Ventilador externo. U0: Falha de gás.",
            puloDoGato: "1. Emendas em cabo PP geram ruído. 2. Sensores descalibrados (mentirosos). 3. Pasta térmica seca no IPM causa desligamento em 10min. 4. Umidade no conector após limpeza. 5. Tensão 127v ligada em máquina 220v."
        };

        async function diagnosticar() {
            const apiKey = document.getElementById('apiKey').value;
            const marca = document.getElementById('marca').value;
            const problema = document.getElementById('problema').value;
            const modelo = document.getElementById('modelo').value;
            const btn = document.getElementById('btnDiag');
            const resDiv = document.getElementById('resultado');
            const resContent = document.getElementById('res-content');

            if (!apiKey) return alert("Por favor, insira sua API Key do Gemini.");
            if (!marca || !problema) return alert("Preencha a marca e o problema.");

            // Estado de carregamento
            btn.disabled = true;
            btn.innerHTML = `<div class="loading-spinner"></div> ANALISANDO...`;
            resDiv.classList.add('hidden');

            const prompt = `
                Você é um Assistente Técnico Master de Ar-condicionado.
                Baseie seu diagnóstico nestes dados oficiais: ${JSON.stringify(PDF_DATABASE)}
                
                DADOS DO CLIENTE:
                Marca: ${marca}
                Modelo: ${modelo || 'Não informado'}
                Sintoma/Erro: ${problema}

                FORMATO DE RESPOSTA (Seja direto e técnico):
                1. **Problema**: O que o código/sintoma significa.
                2. **Causas Prováveis**: Lista curta.
                3. **Passos de Diagnóstico**: O que medir/testar (ex: medir kΩ, tensão, continuidade).
                4. **Solução Recomendada**: Como resolver.
                5. **⚠️ ALERTA DE SEGURANÇA**: Se envolver alta tensão ou riscos.
            `;

            try {
                const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent?key=${apiKey}`, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({
                        contents: [{ parts: [{ text: prompt }] }]
                    })
                });

                const data = await response.json();
                const text = data.candidates[0].content.parts[0].text;
                
                // Formatação simples de Markdown para HTML
                resContent.innerHTML = text.replace(/\n/g, '<br>').replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>');
                resDiv.classList.remove('hidden');
            } catch (error) {
                resContent.innerHTML = "Erro ao conectar com a IA. Verifique sua chave e conexão.";
                resDiv.classList.remove('hidden');
            } finally {
                btn.disabled = false;
                btn.innerHTML = `<i class="fas fa-stethoscope"></i> DIAGNOSTICAR AGORA`;
            }
        }

        function verChecklist() {
            alert("CHECKLIST RÁPIDO:\n1. Tensão na Borneira (L/N/S)\n2. Resistência dos Sensores\n3. Pressão do Gás\n4. Capacitor de Partida\n5. Limpeza de Filtros/Serpentina\n6. Comunicação Serial (Fio S)");
        }

        function verSensores() {
            alert("TABELA DE SENSORES (Padrão):\n- Samsung/LG/Midea: 10k\n- LG (Tubo): 5k\n- Gree/Philco/Trane: 15k ou 20k\n- York: 5k\n(Medir sempre a 25°C)");
        }
    </script>
</body>
</html>
