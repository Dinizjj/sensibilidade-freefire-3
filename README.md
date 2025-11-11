# sensibilidade-freefire-3
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Sensibilidade GG Mouse Pro — Free Fire | Curso</title>
  <style>
    body{font-family:Inter,system-ui;background:#080f1f;color:#fff;margin:0;padding:0}
    header,main,footer{max-width:960px;margin:auto;padding:20px}
    header{display:flex;justify-content:space-between;align-items:center}
    h1{font-size:22px;color:#9f7aea}
    nav a{color:#ccc;margin-left:12px;text-decoration:none}
    .hero{display:grid;grid-template-columns:1fr 1fr;align-items:center;gap:20px;margin-top:30px}
    .btn{padding:10px 16px;border-radius:8px;background:#9f7aea;color:white;text-decoration:none;font-weight:600}
    .card{background:#0d1325;padding:20px;border-radius:12px;margin-top:20px}
    input,button{padding:10px;border-radius:6px;border:none;margin-top:6px;width:100%}
    button{background:#9f7aea;color:white;font-weight:600;cursor:pointer}
  </style>
</head>
<body>
  <header>
    <h1>Curso Sensibilidade GG Mouse Pro</h1>
    <nav>
      <a href="#sobre">Sobre</a>
      <a href="#programa">Programa</a>
      <a href="#comprar">Comprar</a>
    </nav>
  </header>

  <main>
    <section class="hero">
      <div>
        <h2>Domine o Free Fire com a sensibilidade ideal</h2>
        <p>Aprenda a ajustar o GG Mouse Pro para atingir a melhor precisão no Free Fire. O curso ensina passo a passo com treinos, configurações e planilhas.</p>
        <a href="#comprar" class="btn">Comprar Agora — R$3,99</a>
      </div>
      <div>
        <img src="https://images.unsplash.com/photo-1603791440384-56cd371ee9a7?q=80&w=900&auto=format&fit=crop" alt="Curso GG Mouse Pro" style="width:100%;border-radius:10px"/>
      </div>
    </section>

    <section id="sobre" class="card">
      <h3>Sobre o curso</h3>
      <p>Este curso foi criado para jogadores que querem dominar a sensibilidade do GG Mouse Pro. Você vai aprender sobre DPI, ADS, recoil e ajustes finos para maximizar a precisão.</p>
    </section>

    <section id="programa" class="card">
      <h3>Programa do curso</h3>
      <ul>
        <li>Configuração completa do mouse</li>
        <li>Treino diário e rotina prática</li>
        <li>Mapeamento da mira e reflexo</li>
        <li>Planilha e presets prontos</li>
      </ul>
    </section>

    <section id="comprar" class="card">
      <h3>Comprar o curso</h3>
      <form id="formCompra">
        <input type="text" id="nome" placeholder="Seu nome" required>
        <input type="email" id="email" placeholder="Seu e-mail" required>
        <button type="submit">Comprar R$79</button>
      </form>
      <p id="msg"></p>
    </section>
  </main>

  <footer>
    <p>© 2025 Curso GG Mouse Pro — Contato: alexandrejunior050407@gmail.com</p>
  </footer>

  <script>
    document.getElementById('formCompra').addEventListener('submit', e => {
      e.preventDefault();
      const nome = document.getElementById('nome').value;
      const email = document.getElementById('email').value;
      document.getElementById('msg').textContent = `Obrigado, ${nome}! Em breve enviaremos as instruções para ${email}.`;
    });
  </script>
</body>
</html>
