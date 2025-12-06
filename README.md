# Tarefa_Mestrado-
Análise do Algoritmo Quicksort
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Análise do Algoritmo Quicksort - Infográfico</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Inter', sans-serif; background-color: #0f172a; color: #f8fafc; }
        
        /* Chart Container Styling Rules */
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 800px; /* Max width to prevent stretching */
            height: 300px;    /* Default mobile height */
            margin: 0 auto;   /* Center horizontally */
            max-height: 400px;
        }

        @media (min-width: 768px) {
            .chart-container {
                height: 400px; /* Desktop height */
            }
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: #1e293b; }
        ::-webkit-scrollbar-thumb { background: #4f46e5; border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: #4338ca; }

        /* Tree Diagram CSS (Replacing Mermaid) */
        .tree ul {
            padding-top: 20px; position: relative;
            transition: all 0.5s;
            display: flex; justify-content: center;
        }
        .tree li {
            float: left; text-align: center;
            list-style-type: none;
            position: relative;
            padding: 20px 5px 0 5px;
            transition: all 0.5s;
        }
        .tree li::before, .tree li::after {
            content: ''; position: absolute; top: 0; right: 50%;
            border-top: 2px solid #64748b; width: 50%; height: 20px;
        }
        .tree li::after {
            right: auto; left: 50%;
            border-left: 2px solid #64748b;
        }
        .tree li:only-child::after, .tree li:only-child::before {
            display: none;
        }
        .tree li:only-child { padding-top: 0; }
        .tree li:first-child::before, .tree li:last-child::after {
            border: 0 none;
        }
        .tree li:last-child::before{
            border-right: 2px solid #64748b;
            border-radius: 0 5px 0 0;
        }
        .tree li:first-child::after{
            border-radius: 5px 0 0 0;
        }
        .tree ul ul::before{
            content: ''; position: absolute; top: 0; left: 50%;
            border-left: 2px solid #64748b; width: 0; height: 20px;
        }
        .tree-node {
            border: 2px solid #4f46e5;
            padding: 10px;
            border-radius: 8px;
            display: inline-block;
            background: #1e293b;
            color: #fff;
            font-size: 0.8rem;
            min-width: 80px;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
        }
        .tree-leaf {
            border-color: #10b981; /* Green for base cases */
        }
    </style>
    <!-- 
        Palette: Dark Mode Tech
        Background: #0f172a (Slate 900)
        Cards: #1e293b (Slate 800)
        Primary: #4f46e5 (Indigo 600) - For key actions/highlights
        Secondary: #06b6d4 (Cyan 500) - For secondary data
        Accent: #f59e0b (Amber 500) - For warnings/bad cases
        Text: #f8fafc (Slate 50)
    -->
</head>
<body class="antialiased">

    <!-- Plan Summary:
         1. Introduction/Header: Title, Student info (Helder Aood da Silva).
         2. Part A: Visualizing the unique vector (Bar Chart) and the recursion process (CSS Tree).
         3. Part B: Complexity Analysis (Comparison Charts).
         4. Part C: Adversarial Case & Median of Three (Line Chart & CSS Diagram).
         5. Conclusion.
    -->

    <!-- Header -->
    <header class="bg-gradient-to-r from-slate-900 to-slate-800 border-b border-slate-700 sticky top-0 z-50 shadow-lg">
        <div class="container mx-auto px-4 py-4 flex flex-col md:flex-row justify-between items-center">
            <div>
                <h1 class="text-2xl md:text-3xl font-bold text-transparent bg-clip-text bg-gradient-to-r from-cyan-400 to-indigo-500">
                    Análise Quicksort
                </h1>
                <p class="text-sm text-slate-400 mt-1">PPGCC0107 - Projeto e Análise de Algoritmos</p>
            </div>
            <div class="text-right mt-4 md:mt-0">
                <p class="font-semibold text-white">Helder Aood da Silva</p>
                <p class="text-xs text-slate-400">Mestrando PPGCC - UFPA</p>
            </div>
        </div>
    </header>

    <main class="container mx-auto px-4 py-8 space-y-16">

        <!-- Section 1: Introduction & Data -->
        <section class="space-y-6">
            <div class="bg-slate-800 rounded-xl p-6 shadow-xl border border-slate-700">
                <h2 class="text-xl font-bold text-cyan-400 mb-4 flex items-center">
                    <span class="text-2xl mr-2">📊</span> O Vetor de Estudo
                </h2>
                <p class="text-slate-300 mb-6 leading-relaxed">
                    Para esta análise, foi construído um <strong>vetor único e não padronizado</strong> de 11 elementos, derivado dos dígitos finais da matrícula (10) e RG (20) do aluno, completado com valores distintos. Este vetor serve como base para o rastreamento manual do algoritmo.
                </p>
                
                <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                    <!-- Initial Vector Chart -->
                    <div class="bg-slate-900/50 p-4 rounded-lg">
                        <h3 class="text-center text-sm font-semibold text-indigo-400 mb-4 uppercase tracking-wider">Vetor Inicial (Não Ordenado)</h3>
                        <div class="chart-container">
                            <canvas id="initialVectorChart"></canvas>
                        </div>
                    </div>
                    
                    <!-- Sorted Vector Chart -->
                    <div class="bg-slate-900/50 p-4 rounded-lg">
                        <h3 class="text-center text-sm font-semibold text-emerald-400 mb-4 uppercase tracking-wider">Vetor Final (Ordenado)</h3>
                        <div class="chart-container">
                            <canvas id="sortedVectorChart"></canvas>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Section 2: Process Visualization (Item A) -->
        <section class="space-y-6">
            <div class="bg-slate-800 rounded-xl p-6 shadow-xl border border-slate-700">
                <div class="mb-6">
                    <h2 class="text-xl font-bold text-indigo-400 mb-4 flex items-center">
                        <span class="text-2xl mr-2">🌳</span> Árvore de Recursão (Item A)
                    </h2>
                    <p class="text-slate-300 leading-relaxed">
                        Visualização estrutural das chamadas recursivas realizadas durante o rastreamento manual.
                        O pivô escolhido é sempre o <strong>primeiro elemento</strong> do subvetor. Os nós em <span class="text-emerald-400 font-bold">verde</span> representam os casos base (vetores de tamanho 0 ou 1) onde a recursão termina.
                    </p>
                </div>

                <!-- CSS Tree Diagram -->
                <div class="overflow-x-auto pb-8">
                    <div class="tree w-[max-content] mx-auto">
                        <ul>
                            <li>
                                <div class="tree-node">
                                    <strong>QS(1..11)</strong><br>
                                    Pivô: 10
                                </div>
                                <ul>
                                    <li>
                                        <div class="tree-node">
                                            <strong>Esq(1..3)</strong><br>
                                            Pivô: 5
                                        </div>
                                        <ul>
                                            <li><div class="tree-node tree-leaf">[4]</div></li>
                                            <li><div class="tree-node tree-leaf">[8]</div></li>
                                        </ul>
                                    </li>
                                    <li>
                                        <div class="tree-node">
                                            <strong>Dir(5..11)</strong><br>
                                            Pivô: 20
                                        </div>
                                        <ul>
                                            <li><div class="tree-node tree-leaf">[15]</div></li>
                                            <li>
                                                <div class="tree-node">
                                                    <strong>Dir(7..11)</strong><br>
                                                    Pivô: 35
                                                </div>
                                                <ul>
                                                    <li><div class="tree-node tree-leaf text-slate-500">[]</div></li>
                                                    <li>
                                                        <div class="tree-node">
                                                            <strong>Dir(8..11)</strong><br>
                                                            Pivô: 50
                                                        </div>
                                                        <ul>
                                                            <li><div class="tree-node tree-leaf">[42]</div></li>
                                                            <li>
                                                                <div class="tree-node">
                                                                    <strong>Dir(10..11)</strong><br>
                                                                    Pivô: 99
                                                                </div>
                                                                <ul>
                                                                    <li><div class="tree-node tree-leaf">[60]</div></li>
                                                                    <li><div class="tree-node tree-leaf text-slate-500">[]</div></li>
                                                                </ul>
                                                            </li>
                                                        </ul>
                                                    </li>
                                                </ul>
                                            </li>
                                        </ul>
                                    </li>
                                </ul>
                            </li>
                        </ul>
                    </div>
                </div>
            </div>
        </section>

        <!-- Section 3: Theoretical Analysis (Item B) -->
        <section class="space-y-6">
            <h2 class="text-2xl font-bold text-white mb-6 border-l-4 border-amber-500 pl-4">Análise Teórica Rigorosa</h2>
            
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
                <!-- Complexity Chart -->
                <div class="bg-slate-800 rounded-xl p-6 shadow-xl border border-slate-700">
                    <h3 class="text-lg font-bold text-amber-400 mb-2">Complexidade de Tempo</h3>
                    <p class="text-sm text-slate-400 mb-6">
                        Comparação entre o comportamento quadrático do pior caso versus o comportamento linear-logarítmico dos casos médio e melhor.
                    </p>
                    <div class="chart-container">
                        <canvas id="complexityChart"></canvas>
                    </div>
                </div>

                <!-- Memory Usage Chart -->
                <div class="bg-slate-800 rounded-xl p-6 shadow-xl border border-slate-700">
                    <h3 class="text-lg font-bold text-cyan-400 mb-2">Memória e Recursão</h3>
                    <p class="text-sm text-slate-400 mb-6">
                        Análise do consumo de pilha (Stack Depth). O pior caso exige espaço linear O(n), arriscando <em>Stack Overflow</em>.
                    </p>
                    <div class="chart-container">
                        <canvas id="memoryChart"></canvas>
                    </div>
                </div>
            </div>
        </section>

        <!-- Section 4: Adversarial Case & Improvements (Item C) -->
        <section class="space-y-6">
            <div class="bg-slate-800 rounded-xl p-6 shadow-xl border border-slate-700">
                <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                    
                    <!-- Explanation -->
                    <div class="md:col-span-1 space-y-4">
                        <h2 class="text-xl font-bold text-red-400 mb-2 flex items-center">
                            <span class="text-2xl mr-2">⚠️</span> O Caso Adversarial
                        </h2>
                        <div class="bg-slate-900 p-4 rounded-lg border-l-4 border-red-500">
                            <h4 class="text-sm font-bold text-white mb-1">O Vetor Assassino</h4>
                            <p class="text-xs text-red-300 font-mono">[1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11]</p>
                        </div>
                        <p class="text-slate-300 text-sm leading-relaxed">
                            Quando o vetor já está <strong>ordenado</strong> e escolhemos o primeiro elemento como pivô, o Quicksort degenera.
                        </p>
                        <p class="text-slate-300 text-sm leading-relaxed">
                            O particionamento cria sempre um subvetor vazio e outro com <em>n-1</em> elementos. Isso força <em>N</em> níveis de recursão, resultando em desempenho catastrófico <strong>O(n²)</strong>.
                        </p>
                    </div>

                    <!-- Adversarial Chart -->
                    <div class="md:col-span-2">
                        <h3 class="text-lg font-bold text-slate-200 mb-4">Crescimento de Operações: Naive vs Otimizado</h3>
                        <div class="chart-container">
                            <canvas id="adversarialChart"></canvas>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Solution Section -->
            <div class="bg-gradient-to-br from-indigo-900 to-slate-800 rounded-xl p-6 shadow-xl border border-indigo-500/30">
                <h2 class="text-xl font-bold text-emerald-400 mb-6 flex items-center">
                    <span class="text-2xl mr-2">✅</span> A Solução: Mediana de Três
                </h2>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-8 items-center">
                    <div>
                        <p class="text-slate-200 mb-4 leading-relaxed">
                            Para evitar o pior caso, propomos a estratégia <strong>Mediana de Três</strong>. Em vez de pegar cegamente o primeiro índice, analisamos três candidatos.
                        </p>
                        <ul class="space-y-2 text-sm text-slate-300">
                            <li class="flex items-start">
                                <span class="text-indigo-400 mr-2">1.</span>
                                Identificar o Primeiro, o Meio e o Último elemento.
                            </li>
                            <li class="flex items-start">
                                <span class="text-indigo-400 mr-2">2.</span>
                                Calcular a mediana entre esses três valores.
                            </li>
                            <li class="flex items-start">
                                <span class="text-indigo-400 mr-2">3.</span>
                                Usar a mediana como pivô para garantir um corte balanceado.
                            </li>
                        </ul>
                    </div>

                    <!-- CSS Diagram for Median of 3 -->
                    <div class="bg-slate-900 p-6 rounded-lg border border-slate-700 flex flex-col items-center justify-center">
                        <div class="text-xs text-slate-500 uppercase mb-4">Exemplo: Vetor Ordenado [1..11]</div>
                        <div class="flex space-x-4 mb-4">
                            <div class="flex flex-col items-center">
                                <div class="w-12 h-12 rounded-lg bg-slate-700 flex items-center justify-center text-slate-400 font-mono border border-slate-600">1</div>
                                <span class="text-xs mt-1 text-slate-500">Início</span>
                            </div>
                            <div class="flex flex-col items-center">
                                <div class="w-12 h-12 rounded-lg bg-emerald-600 flex items-center justify-center text-white font-bold font-mono border-2 border-emerald-400 shadow-[0_0_15px_rgba(16,185,129,0.5)]">6</div>
                                <span class="text-xs mt-1 text-emerald-400 font-bold">Meio (Pivô)</span>
                            </div>
                            <div class="flex flex-col items-center">
                                <div class="w-12 h-12 rounded-lg bg-slate-700 flex items-center justify-center text-slate-400 font-mono border border-slate-600">11</div>
                                <span class="text-xs mt-1 text-slate-500">Fim</span>
                            </div>
                        </div>
                        <p class="text-center text-xs text-slate-400 max-w-xs">
                            Em um vetor ordenado, a mediana é o elemento central (6). Isso divide o vetor perfeitamente ao meio, restaurando a complexidade para <strong>O(n log n)</strong>.
                        </p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Footer -->
        <footer class="text-center text-slate-500 text-sm py-8 border-t border-slate-800">
            <p>Relatório gerado em 05 de Dezembro de 2025 para a disciplina PPGCC0107.</p>
        </footer>

    </main>

    <!-- JavaScript for Charts -->
    <script>
        // Data Processing for Label Wrapping
        function splitLabels(labels) {
            return labels.map(label => {
                if (label.length > 16) {
                    const words = label.split(' ');
                    const lines = [];
                    let currentLine = words[0];
                    for (let i = 1; i < words.length; i++) {
                        if ((currentLine + ' ' + words[i]).length <= 16) {
                            currentLine += ' ' + words[i];
                        } else {
                            lines.push(currentLine);
                            currentLine = words[i];
                        }
                    }
                    lines.push(currentLine);
                    return lines;
                }
                return label;
            });
        }

        // Common Tooltip Config for Multiline Support
        const commonTooltip = {
            callbacks: {
                title: function(tooltipItems) {
                    const item = tooltipItems[0];
                    let label = item.chart.data.labels[item.dataIndex];
                    if (Array.isArray(label)) {
                        return label.join(' ');
                    } else {
                        return label;
                    }
                }
            }
        };

        // Chart 1: Initial Vector
        const ctxInitial = document.getElementById('initialVectorChart').getContext('2d');
        new Chart(ctxInitial, {
            type: 'bar',
            data: {
                labels: ['10', '20', '5', '35', '50', '15', '99', '42', '60', '4', '8'],
                datasets: [{
                    label: 'Valor',
                    data: [10, 20, 5, 35, 50, 15, 99, 42, 60, 4, 8],
                    backgroundColor: '#4f46e5',
                    borderRadius: 4
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                plugins: {
                    legend: { display: false },
                    tooltip: commonTooltip
                },
                scales: {
                    y: { beginAtZero: true, grid: { color: '#334155' } },
                    x: { grid: { display: false } }
                }
            }
        });

        // Chart 2: Sorted Vector
        const ctxSorted = document.getElementById('sortedVectorChart').getContext('2d');
        new Chart(ctxSorted, {
            type: 'bar',
            data: {
                labels: ['4', '5', '8', '10', '15', '20', '35', '42', '50', '60', '99'],
                datasets: [{
                    label: 'Valor',
                    data: [4, 5, 8, 10, 15, 20, 35, 42, 50, 60, 99],
                    backgroundColor: '#10b981',
                    borderRadius: 4
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                plugins: {
                    legend: { display: false },
                    tooltip: commonTooltip
                },
                scales: {
                    y: { beginAtZero: true, grid: { color: '#334155' } },
                    x: { grid: { display: false } }
                }
            }
        });

        // Chart 3: Time Complexity Comparison
        const ctxComplexity = document.getElementById('complexityChart').getContext('2d');
        new Chart(ctxComplexity, {
            type: 'bar',
            data: {
                labels: ['Melhor Caso', 'Caso Médio', 'Pior Caso (Adversarial)'],
                datasets: [{
                    label: 'Custo Computacional (Estimado)',
                    data: [20, 30, 90], // Representative values
                    backgroundColor: ['#10b981', '#06b6d4', '#ef4444'],
                    borderRadius: 6
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                indexAxis: 'y', // Horizontal Bar
                plugins: {
                    legend: { display: false },
                    tooltip: commonTooltip
                },
                scales: {
                    x: { 
                        display: false, 
                        grid: { display: false } 
                    },
                    y: { 
                        ticks: { color: '#cbd5e1', font: {size: 14} },
                        grid: { display: false } 
                    }
                }
            }
        });

        // Chart 4: Memory/Recursion Depth
        const ctxMemory = document.getElementById('memoryChart').getContext('2d');
        new Chart(ctxMemory, {
            type: 'bar',
            data: {
                labels: splitLabels(['Otimizado (Log N)', 'Adversarial (N Linear)']),
                datasets: [{
                    label: 'Profundidade da Pilha',
                    data: [15, 85], // Representative
                    backgroundColor: ['#06b6d4', '#f59e0b'],
                    barThickness: 50,
                    borderRadius: 4
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                plugins: {
                    legend: { display: false },
                    tooltip: commonTooltip
                },
                scales: {
                    y: { 
                        beginAtZero: true,
                        grid: { color: '#334155' },
                        ticks: { display: false } // Abstract representation
                    },
                    x: {
                        ticks: { color: '#cbd5e1' },
                        grid: { display: false }
                    }
                }
            }
        });

        // Chart 5: Adversarial Curve (Line Chart)
        const ctxAdv = document.getElementById('adversarialChart').getContext('2d');
        
        // Generating data points for N=1 to 10
        const labelsN = Array.from({length: 15}, (_, i) => i + 1);
        const dataNLogN = labelsN.map(n => n * Math.log2(n));
        const dataNSquared = labelsN.map(n => n * n);

        new Chart(ctxAdv, {
            type: 'line',
            data: {
                labels: labelsN,
                datasets: [
                    {
                        label: 'Pior Caso: O(n²)',
                        data: dataNSquared,
                        borderColor: '#ef4444',
                        backgroundColor: 'rgba(239, 68, 68, 0.1)',
                        borderWidth: 3,
                        tension: 0.4,
                        fill: true
                    },
                    {
                        label: 'Melhor/Médio: O(n log n)',
                        data: dataNLogN,
                        borderColor: '#10b981',
                        backgroundColor: 'rgba(16, 185, 129, 0.1)',
                        borderWidth: 3,
                        tension: 0.4,
                        fill: true
                    }
                ]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                interaction: {
                    mode: 'index',
                    intersect: false,
                },
                plugins: {
                    legend: { labels: { color: '#cbd5e1' } },
                    tooltip: {
                        ...commonTooltip,
                        callbacks: {
                            title: (items) => `Tamanho da Entrada (N): ${items[0].label}`
                        }
                    }
                },
                scales: {
                    y: {
                        title: { display: true, text: 'Operações', color: '#64748b' },
                        grid: { color: '#334155' },
                        ticks: { color: '#94a3b8' }
                    },
                    x: {
                        title: { display: true, text: 'Tamanho do Vetor (N)', color: '#64748b' },
                        grid: { color: '#334155' },
                        ticks: { color: '#94a3b8' }
                    }
                }
            }
        });
    </script>
</body>
</html>
