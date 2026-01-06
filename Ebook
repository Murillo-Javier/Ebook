<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lanches Criativos para Crianças</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@300;400;600&family=Nunito:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Nunito', sans-serif;
            background-color: #FFFBEB;
        }
        h1, h2, h3, .brand-font {
            font-family: 'Fredoka', sans-serif;
        }
        .card-hover:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.1), 0 8px 10px -6px rgba(0, 0, 0, 0.1);
        }
        @media print {
            .no-print { display: none !important; }
            body { background-color: white; }
            .card { break-inside: avoid; border: 1px solid #ddd; box-shadow: none; }
        }
    </style>
</head>
<body class="text-gray-700">

    <!-- Hero Section -->
    <header class="bg-orange-400 text-white pt-12 pb-20 px-4 relative overflow-hidden">
        <div class="absolute top-0 left-0 w-full h-full opacity-10 pointer-events-none">
            <!-- Decorative patterns would go here -->
            <svg width="100%" height="100%"><circle cx="10%" cy="20%" r="50" fill="white"/><circle cx="90%" cy="80%" r="80" fill="white"/></svg>
        </div>
        <div class="max-w-4xl mx-auto text-center relative z-10">
            <span class="bg-white text-orange-500 px-3 py-1 rounded-full text-sm font-bold tracking-wide uppercase mb-4 inline-block shadow-sm">eBook de Receitas</span>
            <h1 class="text-4xl md:text-6xl font-bold mb-4 drop-shadow-md">Lanches Criativos 🍎</h1>
            <p class="text-xl md:text-2xl font-light opacity-95">Do Rápido ao Chef Mirim: 30+ Receitas Práticas, Nutritivas e Divertidas.</p>
        </div>
    </header>

    <!-- Content Container -->
    <main class="max-w-6xl mx-auto px-4 -mt-10 relative z-20 pb-12">
        
        <!-- Intro Card -->
        <div class="bg-white rounded-2xl shadow-lg p-6 md:p-8 mb-8 border-b-4 border-orange-200">
            <h2 class="text-2xl font-bold text-gray-800 mb-4">✨ Apresentação</h2>
            <p class="mb-4 leading-relaxed">
                Preparar lanches para crianças pode ser simples, nutritivo e até divertido. Este eBook foi criado para pais, cuidadores e educadores que desejam opções práticas, com ingredientes acessíveis e preparos graduais — do mais fácil ao mais elaborado.
            </p>
            
            <div class="bg-orange-50 rounded-xl p-5 mt-6">
                <h3 class="text-lg font-bold text-orange-600 mb-3">📊 Como usar este eBook</h3>
                <div class="grid md:grid-cols-3 gap-4 text-sm">
                    <div class="flex items-start gap-3">
                        <span class="text-2xl">🟢</span>
                        <div>
                            <strong class="block text-green-600">Nível 1 – Praticidade</strong>
                            Receitas rápidas, sem fogão ou com preparo mínimo.
                        </div>
                    </div>
                    <div class="flex items-start gap-3">
                        <span class="text-2xl">🟡</span>
                        <div>
                            <strong class="block text-yellow-600">Nível 2 – Mão na Massa</strong>
                            Preparos simples que envolvem forno ou fogão.
                        </div>
                    </div>
                    <div class="flex items-start gap-3">
                        <span class="text-2xl">🔴</span>
                        <div>
                            <strong class="block text-red-600">Nível 3 – Chef Mirim</strong>
                            Receitas elaboradas para finais de semana.
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Filter Controls -->
        <div class="flex flex-wrap justify-center gap-3 mb-8 no-print sticky top-2 z-30 bg-[#FFFBEB]/90 p-2 backdrop-blur-sm rounded-lg">
            <button onclick="filterRecipes('all')" id="btn-all" class="filter-btn px-5 py-2 rounded-full font-bold shadow-sm transition-all bg-gray-800 text-white hover:bg-gray-700">
                Todas
            </button>
            <button onclick="filterRecipes(1)" id="btn-1" class="filter-btn px-5 py-2 rounded-full font-bold shadow-sm transition-all bg-white text-green-600 hover:bg-green-50 border border-green-200">
                🟢 Nível 1
            </button>
            <button onclick="filterRecipes(2)" id="btn-2" class="filter-btn px-5 py-2 rounded-full font-bold shadow-sm transition-all bg-white text-yellow-600 hover:bg-yellow-50 border border-yellow-200">
                🟡 Nível 2
            </button>
            <button onclick="filterRecipes(3)" id="btn-3" class="filter-btn px-5 py-2 rounded-full font-bold shadow-sm transition-all bg-white text-red-600 hover:bg-red-50 border border-red-200">
                🔴 Nível 3
            </button>
        </div>

        <!-- Recipe Grid -->
        <div id="recipe-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <!-- Recipes will be injected here by JS -->
        </div>

        <!-- Footer -->
        <div class="mt-12 text-center p-8 bg-orange-100 rounded-2xl border border-orange-200">
            <h3 class="text-xl font-bold text-orange-800 mb-2">💛 Considerações Finais</h3>
            <p class="text-orange-700 max-w-2xl mx-auto">
                Cozinhar para crianças é um ato de cuidado, criatividade e amor. Use este eBook como inspiração — adapte, brinque e envolva os pequenos sempre que possível.
            </p>
        </div>
    </main>

    <script>
        // Data Source
        const recipes = [
            // LEVEL 1
            { id: 1, level: 1, title: "Sanduíche Estrela", content: "Use moldes de estrela para cortar 2 fatias de pão integral. Passe creme de ricota, adicione cenoura ralada bem fina e feche. <br><span class='text-xs font-bold text-gray-500'>Dica: O que sobrar do pão pode virar torradinha!</span>" },
            { id: 2, level: 1, title: "Espetinho de Frutas", content: "Corte manga e morango em cubos. Corte uvas sem semente ao meio (segurança). Intercale nos palitos. <br><span class='text-xs font-bold text-red-500'>⚠️ Atenção: Use palitos sem ponta.</span>" },
            { id: 3, level: 1, title: "Iogurte com “Areia”", content: "Coloque iogurte natural em um pote hermético. À parte, leve um saquinho com farelo de aveia, sementes e mel para a criança misturar na hora." },
            { id: 4, level: 1, title: "Enroladinho de Rap10", content: "Aqueça a tortilha levemente. Espalhe requeijão, coloque queijo, presunto e alface. Enrole bem apertado e corte em fatias estilo sushi." },
            { id: 5, level: 1, title: "Pipoca Lemon Pepper", content: "Estoure o milho com pouco óleo. Ainda quente, salpique lemon pepper e uma pitada mínima de sal." },
            { id: 6, level: 1, title: "Barquinhos de Maçã", content: "Corte a maçã em gomos grossos. Passe pasta de amendoim e grude uvas passas. <br><span class='text-xs font-bold text-gray-500'>Dica: Use limão para evitar escurecimento.</span>" },
            { id: 7, level: 1, title: "Vegetais com Homus", content: "Cenoura e pepino em bastões, bem gelados. Envie o homus em potinho separado." },
            { id: 8, level: 1, title: "Mix de Energia", content: "Misture castanhas, amêndoas, uvas passas e damascos picados em partes iguais." },
            { id: 9, level: 1, title: "Torradas com Avocado", content: "Amasse o abacate com limão e sal. Envie as torradas separadas ou montadas se o consumo for rápido." },
            { id: 10, level: 1, title: "Ovo de Codorna", content: "Cozinhe por 4 minutos. Descasque e tempere com azeite e orégano." },

            // LEVEL 2
            { id: 11, level: 2, title: "Muffins de Banana", content: "Bata 2 bananas, 2 ovos e 1 xícara de aveia. Adicione fermento e asse por 20 min a 180°C." },
            { id: 12, level: 2, title: "Pão de Queijo Frigideira", content: "Misture 1 ovo, goma de tapioca e queijo ralado. Doure dos dois lados na frigideira." },
            { id: 13, level: 2, title: "Bolinho de Chuva Assado", content: "Prepare a massa tradicional, asse em formas de mini-muffin e finalize com canela." },
            { id: 14, level: 2, title: "Cookies de Granola", content: "Misture granola, ovo e mel. Formate os cookies e asse por 15 minutos." },
            { id: 15, level: 2, title: "Panqueca de Beterraba", content: "Bata os ingredientes no liquidificador (ovo, leite, farinha, beterraba). Recheie com queijo." },
            { id: 16, level: 2, title: "Nuggets Caseiros", content: "Triture frango com temperos, modele, empane no fubá e asse." },
            { id: 17, level: 2, title: "Mini Quiche Pão", content: "Use pão de forma achatado como base na forminha, recheie com ovo/queijo e asse por 15 min." },
            { id: 18, level: 2, title: "Bolo de Caneca (Cacau)", content: "Misture ovo, cacau, aveia e leite. Leve ao micro-ondas por 2 minutos." },
            { id: 19, level: 2, title: "Dadinhos de Tapioca", content: "Prepare a massa (tapioca + queijo + leite quente), deixe esfriar/firmar, corte e asse até dourar." },
            { id: 20, level: 2, title: "Pudim de Chia", content: "Chia + leite de coco hidratando por 4h na geladeira. Finalize com manga batida por cima." },

            // LEVEL 3
            { id: 21, level: 3, title: "Pãozinho de Mandioca", content: "Massa de mandioca cozida e amassada + polvilho. Recheie (opcional) e asse." },
            { id: 22, level: 3, title: "Empadinhas Grão-de-Bico", content: "Massa feita com grão-de-bico processado e farinha. Recheio de frango desfiado. Assar." },
            { id: 23, level: 3, title: "Hambúrguer de Lentilha", content: "Lentilha cozida e processada com temperos e farinha para dar liga. Grelhar ou assar." },
            { id: 24, level: 3, title: "Enroladinho Salsicha", content: "Massa de pão caseira envolvendo salsicha fervida (artesanal). Assar até dourar." },
            { id: 25, level: 3, title: "Tortinha de Maçã", content: "Massa de farinha de amêndoas, recheio de maçã cozida com canela." },
            { id: 26, level: 3, title: "Falafel Assado", content: "Grão-de-bico cru deixado de molho, processado com ervas e especiarias. Moldar e assar." },
            { id: 27, level: 3, title: "Muffin Abobrinha", content: "Abobrinha ralada e espremida, misturada com ricota, ovos e farinha. Assar." },
            { id: 28, level: 3, title: "Pão de Mel Caseiro", content: "Massa aromática com especiarias e mel. Recheio de doce de leite, cobertura de chocolate." },
            { id: 29, level: 3, title: "Esfiha Aberta", content: "Massa de pão fermentada, cobertura de carne moída temperada com limão. Forno bem quente." },
            { id: 30, level: 3, title: "Barra de Cereal", content: "Mistura de melado, aveia, castanhas e frutas secas prensada na forma. Forno rápido." },
            { id: 31, level: 3, title: "Mini Pizza Couve-Flor", content: "Base feita de couve-flor triturada, ovo e queijo. Pré-assar, rechear e assar novamente." }
        ];

        function getLevelInfo(level) {
            if (level === 1) return { color: "green", label: "Fácil", icon: "🟢", bg: "bg-green-50", border: "border-green-200", text: "text-green-700" };
            if (level === 2) return { color: "yellow", label: "Médio", icon: "🟡", bg: "bg-yellow-50", border: "border-yellow-200", text: "text-yellow-700" };
            if (level === 3) return { color: "red", label: "Difícil", icon: "🔴", bg: "bg-red-50", border: "border-red-200", text: "text-red-700" };
            return {};
        }

        function renderRecipes(filter = 'all') {
            const grid = document.getElementById('recipe-grid');
            grid.innerHTML = '';

            const filtered = filter === 'all' ? recipes : recipes.filter(r => r.level === filter);

            filtered.forEach(recipe => {
                const info = getLevelInfo(recipe.level);
                
                const card = document.createElement('div');
                card.className = `card bg-white rounded-xl p-6 border ${info.border} shadow-sm transition-all duration-300 card-hover flex flex-col`;
                
                card.innerHTML = `
                    <div class="flex justify-between items-start mb-3">
                        <span class="font-bold text-4xl opacity-20 text-gray-300">#${recipe.id}</span>
                        <span class="${info.bg} ${info.text} px-2 py-1 rounded text-xs font-bold uppercase tracking-wider border ${info.border}">
                            ${info.icon} ${info.label}
                        </span>
                    </div>
                    <h3 class="text-xl font-bold text-gray-800 mb-3 leading-tight">${recipe.title}</h3>
                    <p class="text-gray-600 text-sm leading-relaxed flex-grow">${recipe.content}</p>
                `;
                grid.appendChild(card);
            });

            // Update buttons
            document.querySelectorAll('.filter-btn').forEach(btn => {
                // Reset styles
                if(btn.id !== 'btn-all') {
                    const color = btn.id.split('-')[1] === '1' ? 'green' : btn.id.split('-')[1] === '2' ? 'yellow' : 'red';
                     btn.className = `filter-btn px-5 py-2 rounded-full font-bold shadow-sm transition-all bg-white text-${color}-600 hover:bg-${color}-50 border border-${color}-200`;
                } else {
                     btn.className = `filter-btn px-5 py-2 rounded-full font-bold shadow-sm transition-all bg-white text-gray-700 hover:bg-gray-50 border border-gray-200`;
                }
            });

            // Set Active State
            const activeBtn = document.getElementById(`btn-${filter}`);
            if (filter === 'all') {
                activeBtn.className = "filter-btn px-5 py-2 rounded-full font-bold shadow-sm transition-all bg-gray-800 text-white transform scale-105";
            } else {
                 const info = getLevelInfo(filter);
                 activeBtn.className = `filter-btn px-5 py-2 rounded-full font-bold shadow-sm transition-all ${info.bg.replace('50','100')} ${info.text} border ${info.border} transform scale-105 ring-2 ring-offset-2 ring-${info.color}-200`;
            }
        }

        // Init
        renderRecipes();

    </script>
</body>
</html>
