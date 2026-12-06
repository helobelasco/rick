# rick
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Rick and Morty - Personagens</title>
    <style>
        body { font-family: Arial, sans-serif; background: #272b33; color: white; text-align: center; }
        .grid { display: flex; flex-wrap: wrap; justify-content: center; gap: 20px; padding: 20px; }
        .card { background: #3c3e44; border-radius: 8px; width: 200px; padding: 10px; text-align: left; }
        img { width: 100%; border-radius: 5px; }
    </style>
</head>
<body>
    <h1>Personagens de Rick and Morty</h1>
    <div class="grid" id="container"></div>

    <script>
        async function carregarPersonagens() {
            // Onde o código chama a API
            const resposta = await fetch('https://rickandmortyapi.com/api/character');
            const dados = await resposta.json();
            const container = document.getElementById('container');
            
            dados.results.forEach(personagem => {
                container.innerHTML += `
                    <div class="card">
                        <img src="${personagem.image}" alt="${personagem.name}">
                        <h3>${personagem.name}</h3>
                        <p>Status: ${personagem.status}</p>
                    </div>
                `;
            });
        }
        carregarPersonagens();
    </script>
</body>
</html>
