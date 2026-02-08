Welcome to the Davizin-gerador-de-configura-es- wiki!
https://github.com/davidbenjaminalmeida07-commits/Davizin-gerador-de-configura-es-.githttps://github.com/davidbenjaminalmeida07-commits/Davizin-gerador-de-configura-es-.git<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gerador de Configuração de Otimização</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            background-color: #000;
            color: #fff;
            display: flex;
            justify-content: center;
            align-items: flex-start;
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            background-color: #1a1a2e;
            padding: 30px;
            border-radius: 10px;
            width: 100%;
            max-width: 450px;
            text-align: center;
        }

        h1 {
            color: #a855f7;
            font-size: 1.5rem;
            margin-bottom: 15px;
        }

        p {
            font-size: 0.9rem;
            margin-bottom: 25px;
            opacity: 0.8;
        }

        .step {
            text-align: left;
            margin-bottom: 20px;
        }

        .step label {
            display: block;
            font-size: 0.95rem;
            margin-bottom: 8px;
            color: #ddd;
        }

        .os-buttons, .style-buttons {
            display: flex;
            gap: 10px;
        }

        .os-btn, .style-btn {
            flex: 1;
            padding: 10px;
            border: none;
            border-radius: 5px;
            font-size: 1rem;
            cursor: pointer;
        }

        .os-btn.active, .style-btn.active {
            background-color: #a855f7;
            color: #fff;
        }

        .os-btn.inactive, .style-btn.inactive {
            background-color: #333;
            color: #aaa;
            cursor: not-allowed;
        }

        #phone-model {
            width: 100%;
            padding: 12px;
            border: 1px solid #444;
            border-radius: 5px;
            background-color: #2d2d44;
            color: #fff;
            font-size: 1rem;
            outline: none;
        }

        #phone-model::placeholder {
            color: #aaa;
        }

        #generate-btn {
            width: 100%;
            padding: 12px;
            background-color: #a855f7;
            color: #fff;
            border: none;
            border-radius: 5px;
            font-size: 1rem;
            cursor: pointer;
            margin-top: 15px;
            margin-bottom: 25px;
        }

        #generate-btn:hover {
            background-color: #9333ea;
        }

        /* Abas de configurações */
        .tabs {
            display: none;
            gap: 5px;
            margin-bottom: 15px;
        }

        .tab-btn {
            flex: 1;
            padding: 8px;
            border: none;
            border-radius: 5px 5px 0 0;
            background-color: #333;
            color: #aaa;
            cursor: pointer;
            font-size: 0.9rem;
        }

        .tab-btn.active {
            background-color: #2d2d44;
            color: #a855f7;
            font-weight: bold;
        }

        .tab-content {
            display: none;
            background-color: #2d2d44;
            border-radius: 0 8px 8px 8px;
            padding: 20px;
            text-align: left;
        }

        .tab-content.active {
            display: block;
        }

        .config-result h2 {
            color: #a855f7;
            font-size: 1.2rem;
            margin-bottom: 15px;
            text-align: center;
        }

        .config-item {
            display: flex;
            justify-content: space-between;
            padding: 8px 0;
            border-bottom: 1px solid #444;
        }

        .config-item:last-child {
            border-bottom: none;
        }

        .config-label {
            color: #ddd;
        }

        .config-value {
            color: #a855f7;
            font-weight: bold;
        }

        .system-config-list {
            list-style-type: disc;
            padding-left: 20px;
            color: #ddd;
        }

        .system-config-list li {
            margin-bottom: 10px;
            line-height: 1.4;
        }

        .system-config-list li span {
            color: #a855f7;
            font-weight: bold;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>GERADOR DE CONFIGURAÇÃO DE OTIMIZAÇÃO</h1>
        <p>Obtenha a configuração de otimização perfeita para o seu dispositivo.</p>

        <div class="step">
            <label>1. Selecione o Sistema Operacional</label>
            <div class="os-buttons">
                <button class="os-btn active" id="android-btn">Android</button>
                <button class="os-btn inactive" id="ios-btn">iOS</button>
            </div>
        </div>

        <div class="step">
            <label>2. Digite o Modelo do seu Celular</label>
            <input type="text" id="phone-model" placeholder="Ex: Samsung Galaxy S23, iPhone 14">
        </div>

        <div class="step">
            <label>3. Selecione o Estilo de Uso/Jogo</label>
            <div class="style-buttons">
                <button class="style-btn active" id="performance-btn">Performance Máxima</button>
                <button class="style-btn inactive" id="balance-btn">Equilíbrio Qualidade/Perf.</button>
                <button class="style-btn inactive" id="quality-btn">Qualidade Máxima</button>
            </div>
        </div>

        <button id="generate-btn">Gerar Configuração</button>

        <!-- Abas de resultados -->
        <div class="tabs" id="tabs">
            <button class="tab-btn active" id="game-tab">Configurações do Jogo</button>
            <button class="tab-btn" id="system-tab">Configurações do Celular</button>
        </div>

        <!-- Conteúdo da aba Jogo -->
        <div class="tab-content active" id="game-content">
            <h2>CONFIGURAÇÕES PARA FREE FIRE</h2>
            <div class="config-item">
                <span class="config-label">Sistema Operacional:</span>
                <span class="config-value" id="result-os">-</span>
            </div>
            <div class="config-item">
                <span class="config-label">Modelo do Celular:</span>
                <span class="config-value" id="result-model">-</span>
            </div>
            <div class="config-item">
                <span class="config-label">Estilo de Otimização:</span>
                <span class="config-value" id="result-style">-</span>
            </div>
            <div class="config-item">
                <span class="config-label">Taxa de Quadros:</span>
                <span class="config-value" id="result-fps">-</span>
            </div>
            <div class="config-item">
                <span class="config-label">Resolução:</span>
                <span class="config-value" id="result-res">-</span>
            </div>
            <div class="config-item">
                <span class="config-label">Qualidade de Gráficos:</span>
                <span class="config-value" id="result-graph">-</span>
            </div>
            <div class="config-item">
                <span class="config-label">Sombras:</span>
                <span class="config-value" id="result-shadows">-</span>
            </div>
            <div class="config-item">
                <span class="config-label">Texturas:</span>
                <span class="config-value" id="result-textures">-</span>
            </div>
        </div>

        <!-- Conteúdo da aba Celular -->
        <div class="tab-content" id="system-content">
            <h2>CONFIGURAÇÕES DO CELULAR</h2>
            <h3 style="color: #a855f7; margin-bottom: 10px; font-size: 1.1rem;">Opções do Desenvolvedor</h3>
            <ul class="system-config-list">
                <li><span>Depuração USB:</span> Desativada (evita consumo desnecessário)</li>
                <li><span>Ativar GPU forçada:</span> Ativada (melhora renderização de jogos)</li>
                <li><span>Limite de atualização de janela:</span> 60Hz / 90Hz (conforme tela)</li>
                <li><span>Marcação de tempo:</span> Desativada (reduz sobrecarga)</li>
                <li><span>Modo de tela completa:</span> Ativado (otimiza espaço para jogo)</li>
                <li><span>Velocidade de animação:</span> 0.5x / Desativada (acelera respostas)</li>
            </ul>

            <h3 style="color: #a855f7; margin-bottom: 10px; font-size: 1.1rem; margin-top: 15px;">Controles e Acessibilidade</h3>
            <ul class="system-config-list">
                <li><span>Acesso com interruptor:</span> Desativado (evita interferências acidentais)</li>
                <li><span>Controle de toque preciso:</span> Ativado (melhora precisão no jogo)</li>
                <li><span>Tempo de resposta do toque:</span> Máxima (menor atraso)</li>
                <li><span>Modo de jogo:</span> Ativado (se disponível – otimiza recursos para jogos)</li>
            </ul>

            <h3 style="color: #a855f7; margin-bottom: 10px; font-size: 1.1rem; margin-top: 15px;">Outras Configurações</h3>
            <ul class="system-config-list">
                <li><span>Atualizações automáticas:</span> Desativadas durante jogo</li>
                <li><span>Notificações:</span> Silenciadas durante jogo</li>
                <li><span>Economia de bateria:</span> Desativada (libera todos os recursos)</li>
            </ul>
        </div>
    </div>

    <script>
        // Seleção de botões de SO
        const androidBtn = document.getElementById('android-btn');
        const iosBtn = document.getElementById('ios-btn');
        let selectedOS = 'Android';

        androidBtn.addEventListener('click', () => {
            androidBtn.classList.add('active');
            androidBtn.classList.remove('inactive');
            iosBtn.classList.add('inactive');
            iosBtn.classList.remove('active');
            selectedOS = 'Android';
        });

        iosBtn.addEventListener('click', () => {
            iosBtn.classList.add('active');
            iosBtn.classList.remove('inactive');
            androidBtn.classList.add('inactive');
            androidBtn.classList.remove('active');
            selectedOS = 'iOS';
        });

        // Seleção de estilo de uso
        const performanceBtn = document.getElementById('performance-btn');
        const balanceBtn = document.getElementById('balance-btn');
        const qualityBtn = document.getElementById('quality-btn');
        let selectedStyle = 'Performance Máxima';

        performanceBtn.addEventListener('click', () => {
            performanceBtn.classList.add('active');
            performanceBtn.classList.remove('inactive');
            balanceBtn.classList.add('inactive');
            balanceBtn.classList.remove('active');
            qualityBtn.classList.add('inactive');
            qualityBtn.classList.remove('active');
            selectedStyle = 'Performance Máxima';
        });

        balanceBtn.addEventListener('click', () => {
            balanceBtn.classList.add('active');
            balanceBtn.classList.remove('inactive');
            performanceBtn.classList.add('inactive');
            performanceBtn.classList.remove('active');
            qualityBtn.classList.add('inactive');
            qualityBtn.classList.remove('active');
            selectedStyle = 'Equilíbrio Qualidade/Performance';
        });

        qualityBtn.addEventListener('click', () => {
            qualityBtn.classList.add('active');
            qualityBtn.classList.remove('inactive');
            performanceBtn.classList.add('inactive');
            performanceBtn.classList.remove('active');
            balanceBtn.classList.add('inactive');
            balanceBtn.classList.remove('active');
            selectedStyle = 'Qualidade Máxima';
        });

        // Elementos das abas e resultados
        const tabs = document.getElementById('tabs');
        const gameTab = document.getElementById('game-tab');
        const systemTab = document.getElementById('system-tab');
        const gameContent = document.getElementById('game-content');
        const systemContent = document.getElementById('system-content');

        const resultOS = document.getElementById('result-os');
        const resultModel = document.getElementById('result-model');
        const resultStyle = document.getElementById('result-style');
        const resultFPS = document.getElementById('result-fps');
        const resultRes = document.getElementById('result-res');
        const resultGraph = document.getElementById('result-graph');
        const resultShadows = document.getElementById('result-shadows');
        const resultTextures = document.getElementById('result-textures');

        // Troca de abas
        gameTab.addEventListener('click', () => {
            gameTab.classList.add('active');
            systemTab.classList.remove('active');
            gameContent.classList.add('active');
            systemContent.classList.remove('active');
        });

        systemTab.addEventListener('click', () => {
            systemTab.classList.add('active');
            gameTab.classList.remove('active');
            systemContent.classList.add('active');
            gameContent.classList.remove('active');
        });

        // Função de geração de configurações
        const generateBtn = document.getElementById('generate-btn');
        const phoneModelInput = document.getElementById('phone-model');

        generateBtn.addEventListener('click', () => {
            const phoneModel = phoneModelInput.value.trim();

            if (!phoneModel) {
                alert('Por favor, digite o modelo do seu celular!');
                return;
            }

            // Mostra as abas
            tabs.style.display = 'flex';

            // Define as configurações do jogo conforme o estilo selecionado
            let fps, res, graph, shadows, textures;

            if (selectedStyle === 'Performance Máxima') {
                fps = '60 FPS (Bloqueado)';
                res = '720p (Reduzida)';
                graph = 'Baixa';
                shadows = 'Desativadas';
                textures = 'Baixas';
            } else if (selectedStyle === 'Equilíbrio Qualidade/Performance') {
                fps = '60 FPS (Automático)';
                res = '900p (Padrão)';
                graph = 'Média';
                shadows = 'Ativadas (Leve)';
                textures = 'Médias';
            } else {
                fps = '30-60 FPS (Conforme Capacidade)';
                res = '1080p (Máxima)';
                graph = 'Alta';
                shadows = 'Ativadas (Completas)';
                textures = 'Altas';
            }

            // Atualiza os valores na tela
            resultOS.textContent = selectedOS;
            resultModel.textContent = phoneModel;
            resultStyle.textContent = selectedStyle;
            resultFPS.textContent = fps;
            resultRes.textContent = res;
            resultGraph.textContent = graph;
            resultShadows.textContent = shadows;
            resultTextures.textContent = textures;
        });
    </script>
</body>
</html>

