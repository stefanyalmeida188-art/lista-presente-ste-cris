<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Lista de Presentes Ste e Cris</title>
  <style>
    body {
      font-family: 'Arial', sans-serif;
      margin: 0;
      padding: 0;
      background: url('bambu.jpg') repeat;
      background-size: cover;
      color: #000;
    }
    header {
      text-align: center;
      padding: 20px;
      background-color: rgba(173, 216, 230, 0.8); /* azul bebê translúcido */
      border-bottom: 5px solid #000;
    }
    header img {
      max-width: 200px;
      border-radius: 10px;
      border: 3px solid #fff;
    }
    h1 {
      margin: 10px 0;
      font-size: 28px;
      color: #000;
    }
    h2 {
      color: #000;
    }
    .welcome {
      text-align: center;
      padding: 20px;
      background-color: rgba(255, 255, 255, 0.85);
      border-radius: 10px;
      margin: 20px auto;
      max-width: 700px;
      font-size: 16px;
    }
    .paleta-cores {
      text-align: center;
      margin: 15px auto;
    }
    .cor {
      width: 40px;
      height: 40px;
      border-radius: 50%;
      display: inline-block;
      margin: 0 10px;
      border: 2px solid #444;
    }
    .preto { background-color: black; }
    .branco { background-color: white; }
    .bambu { background: url('https://img.freepik.com/fotos-premium/bambu-de-madeira-textura-de-madeira-para-o-fundo_7636-1103.jpghttps://img.freepik.com/fotos-premium/bambu-de-madeira-textura-de-madeira-para-o-fundo_7636-1103.jpg') center/cover; }
    .lista {
      max-width: 800px;
      margin: 20px auto;
      background-color: rgba(255, 255, 255, 0.9);
      border-radius: 10px;
      padding: 20px;
    }
    .categoria {
      margin-bottom: 25px;
    }
    .categoria h3 {
      background-color: #add8e6;
      padding: 10px;
      border-radius: 5px;
    }
    ul {
      list-style: none;
      padding-left: 0;
    }
    li {
      margin: 8px 0;
      background: #f9f9f9;
      padding: 10px;
      border-radius: 5px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
    }
    button {
      background-color: #add8e6;
      border: none;
      padding: 5px 10px;
      border-radius: 5px;
      cursor: pointer;
      margin-top: 5px;
    }
    button:disabled {
      background-color: #ccc;
      cursor: not-allowed;
    }
    .inputNome {
      display: none;
      margin-top: 5px;
      padding: 5px;
      border-radius: 5px;
      border: 1px solid #aaa;
      width: 100%;
      max-width: 250px;
    }
    .novo-presente {
      text-align: center;
      margin: 20px auto;
    }
    .novo-presente input {
      padding: 5px;
      border-radius: 5px;
      border: 1px solid #aaa;
    }
  </style>
</head>
<body>

  <header>
    
    <h1>Lista de Presentes Ste e Cris</h1>
    <h2>Casamento: 24/01/2026</h2>
  </header>

  <div class="welcome">
    <p>Sejam bem-vindos à nossa lista de presentes! 💙</p>
    <p>Fiquem à vontade para escolher o presente que desejarem. Os presentes podem ser entregues até a data do casamento.</p>
    <p>Agradecemos de coração por fazerem parte dessa fase tão especial das nossas vidas. Que Deus abençoe cada um de vocês!</p>
  </div>

  <!-- Paleta de cores -->
  <div class="paleta-cores">
    <p><strong>Paleta de Cores dos Presentes:</strong></p>
    <span class="cor preto" title="Preto"></span>
    <span class="cor branco" title="Branco"></span>
    <span class="cor bambu" title="Bambu"></span>
  </div>

  <div class="lista">

    <!-- COZINHA -->
    <div class="categoria">
      <h3>🥘 Cozinha</h3>
      <ul>
        <li>Jogo de panelas <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Panela de Pressão <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Frigideira <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Assadeiras (Redonda) <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Assadeiras (Retangular) <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Forma de pudim <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Talheres (mesa e sobremesa) <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Pratos <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Aparelho de Jantar <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Kit copo <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Potes plásticos com tampa <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Travessa de vidro <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Jarra de vidro <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Colher de pau <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Escumadeira, concha, pegador de macarrão <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Tábua de corte <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Facas <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Ralador, peneira, abridor de latas <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Liquidificador <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Panos de prato <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Toalha de mesa <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Porta tempero <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Garrafa de Café <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Escorredor de pratos <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Kit de pia <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Mesa com cadeiras <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Armário de cozinha <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Geladeira <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Fogão <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Micro-ondas <button onclick="reservar(this)">Quero dar esse presente</button></li>
      </ul>
    </div>

    <!-- QUARTO -->
    <div class="categoria">
      <h3>🛏️ Quarto</h3>
      <ul>
        <li>Jogo de cama <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Cobertor <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Travesseiros <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Colcha <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Lençol e fronha <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Cortina <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Cabides <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Cama de casal <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Guarda-roupa <button onclick="reservar(this)">Quero dar esse presente</button></li>
      </ul>
    </div>

    <!-- SALA -->
    <div class="categoria">
      <h3>🛋️ Sala</h3>
      <ul>
        <li>Sofá <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Tv <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Tapete <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Cortina <button onclick="reservar(this)">Quero dar esse presente</button></li>
      </ul>
    </div>

    <!-- ÁREA DE SERVIÇO -->
    <div class="categoria">
      <h3>🧺 Área de Serviço</h3>
      <ul>
        <li>Balde <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Bacia <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Ferro de passar <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Rodo, vassoura, pá de lixo <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Mop <button onclick="reservar(this)">Quero dar esse presente</button></li>
      </ul>
    </div>

    <!-- BANHEIRO -->
    <div class="categoria">
      <h3>🚿 Banheiro</h3>
      <ul>
        <li>Toalhas de banho <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Toalhas de rosto <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Lixeira <button onclick="reservar(this)">Quero dar esse presente</button></li>
        <li>Tapete <button onclick="reservar(this)">Quero dar esse presente</button></li>
      </ul>
    </div>

    <!-- ADICIONAR PRESENTE -->
    <div class="novo-presente">
      <h3>Quer adicionar um presente?</h3>
      <input type="text" id="novoPresente" placeholder="Digite o presente">
      <button onclick="adicionarPresente()">Adicionar</button>
      <ul id="listaExtra"></ul>
    </div>

  </div>

  <script>
    function reservar(botao) {
      const item = botao.parentElement;
      const inputNome = document.createElement('input');
      inputNome.placeholder = 'Digite seu nome';
      inputNome.classList.add('inputNome');
      item.appendChild(inputNome);
      inputNome.style.display = 'block';

      inputNome.addEventListener('keypress', function(e) {
        if (e.key === 'Enter') {
          botao.textContent = 'Reservado por ' + inputNome.value;
          botao.disabled = true;
          inputNome.remove();
        }
      });
    }

    function adicionarPresente() {
      const listaExtra = document.getElementById('listaExtra');
      const novoPresente = document.getElementById('novoPresente').value;
      if (novoPresente.trim() !== "") {
        const li = document.createElement('li');
        li.innerHTML = novoPresente + " <button onclick='reservar(this)'>Quero dar esse presente</button>";
        listaExtra.appendChild(li);
        document.getElementById('novoPresente').value = "";
      }
    }
  </script>
</body>
</html>
