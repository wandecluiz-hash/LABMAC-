
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>LABMAC — Análises Clínicas em Grajaú</title>
  <style>
    :root {
      --branco-gelo: #F9FAF9;
      --bege: #EFE9DF;
      --bege-claro: #F6F3ED;
      --dourado: #B89347;
      --dourado-escuro: #9A7833;
      --verde-algodao: #4E7A65;
      --verde-escuro: #385B4A;
      --texto-principal: #2C3531;
      --texto-suave: #5C6661;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
    }

    body {
      background-color: var(--branco-gelo);
      color: var(--texto-principal);
      line-height: 1.6;
    }

    /* Cabeçalho */
    header {
      background-color: var(--branco-gelo);
      border-bottom: 2px solid var(--bege);
      padding: 1rem 5%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      position: sticky;
      top: 0;
      z-index: 100;
    }

    .logo {
      font-size: 1.6rem;
      font-weight: 700;
      color: var(--verde-escuro);
      letter-spacing: 1px;
    }

    .logo span {
      color: var(--dourado);
    }

    .btn-header {
      background-color: var(--verde-algodao);
      color: #FFFFFF;
      text-decoration: none;
      padding: 0.6rem 1.2rem;
      border-radius: 6px;
      font-weight: 600;
      font-size: 0.9rem;
      transition: background 0.3s;
    }

    .btn-header:hover {
      background-color: var(--verde-escuro);
    }

    /* Seção Principal (Hero) */
    .hero {
      background: linear-gradient(135deg, var(--bege-claro) 0%, var(--bege) 100%);
      padding: 4.5rem 5%;
      text-align: center;
      border-bottom: 1px solid rgba(184, 147, 71, 0.25);
    }

    .tag-local {
      display: inline-block;
      background-color: var(--branco-gelo);
      color: var(--dourado-escuro);
      border: 1px solid var(--dourado);
      padding: 0.3rem 0.9rem;
      border-radius: 20px;
      font-size: 0.85rem;
      font-weight: 600;
      margin-bottom: 1.2rem;
    }

    .hero h1 {
      font-size: 2.2rem;
      color: var(--verde-escuro);
      max-width: 720px;
      margin: 0 auto 1rem;
      line-height: 1.25;
    }

    .hero p {
      font-size: 1.1rem;
      color: var(--texto-suave);
      max-width: 640px;
      margin: 0 auto 2rem;
    }

    .btn-principal {
      display: inline-block;
      background-color: var(--verde-algodao);
      color: #FFFFFF;
      text-decoration: none;
      padding: 0.95rem 2rem;
      border-radius: 8px;
      font-weight: 600;
      font-size: 1rem;
      border-bottom: 3px solid var(--dourado);
      transition: transform 0.2s, background 0.3s;
    }

    .btn-principal:hover {
      background-color: var(--verde-escuro);
      transform: translateY(-2px);
    }

    /* Seções Gerais */
    section {
      padding: 4rem 5%;
      max-width: 1100px;
      margin: 0 auto;
    }

    .titulo-secao {
      text-align: center;
      margin-bottom: 2.5rem;
    }

    .titulo-secao h2 {
      font-size: 1.8rem;
      color: var(--verde-escuro);
      margin-bottom: 0.4rem;
    }

    .linha-dourada {
      width: 60px;
      height: 3px;
      background-color: var(--dourado);
      margin: 0 auto;
      border-radius: 2px;
    }

    /* Cartões de Exames */
    .grid-cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 1.5rem;
    }

    .card {
      background-color: var(--bege-claro);
      border: 1px solid var(--bege);
      border-top: 4px solid var(--dourado);
      border-radius: 10px;
      padding: 1.8rem;
      transition: transform 0.2s;
    }

    .card:hover {
      transform: translateY(-4px);
    }

    .card h3 {
      color: var(--verde-escuro);
      margin-bottom: 0.6rem;
      font-size: 1.15rem;
    }

    .card p {
      color: var(--texto-suave);
      font-size: 0.95rem;
    }

    /* Faixa de Orientações e Horários */
    .faixa-info {
      background-color: var(--bege);
      border-radius: 12px;
      padding: 2.5rem;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 2rem;
    }

    .info-bloco h3 {
      color: var(--verde-escuro);
      margin-bottom: 0.5rem;
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    .info-bloco h3::before {
      content: "";
      display: inline-block;
      width: 10px;
      height: 10px;
      background-color: var(--dourado);
      border-radius: 50%;
    }

    .info-bloco p {
      color: var(--texto-principal);
      font-size: 0.95rem;
    }

    /* Rodapé */
    footer {
      background-color: var(--verde-escuro);
      color: var(--branco-gelo);
      text-align: center;
      padding: 2.5rem 5%;
      margin-top: 2rem;
      border-top: 4px solid var(--dourado);
    }

    footer p {
      font-size: 0.9rem;
      opacity: 0.9;
      margin-bottom: 0.4rem;
    }

    @media (max-width: 600px) {
      .hero h1 {
        font-size: 1.7rem;
      }
    }
  </style>
</head>
<body>

  <header>
    <div class="logo">LAB<span>MAC</span></div>
    <a href="https://wa.me/5599999999999" target="_blank" class="btn-header">WhatsApp</a>
  </header>

  <div class="hero">
    <span class="tag-local">Análises Clínicas • Grajaú - MA</span>
    <h1>Precisão diagnóstica e cuidado próximo em cada exame.</h1>
    <p>O <strong>LABMAC</strong> oferece análises clínicas com rigor técnico, agilidade na entrega de resultados e atendimento acolhedor para cuidar da sua saúde e da sua família.</p>
    <a href="https://wa.me/5599999999999" target="_blank" class="btn-principal">Agendar ou Consultar Exames</a>
  </div>

  <section id="exames">
    <div class="titulo-secao">
      <h2>Nossos Exames</h2>
      <div class="linha-dourada"></div>
    </div>

    <div class="grid-cards">
      <div class="card">
        <h3>Bioquímica</h3>
        <p>Glicemia, colesterol, triglicerídeos, função renal e hepática com análise automatizada de alta precisão.</p>
      </div>
      <div class="card">
        <h3>Hematologia</h3>
        <p>Hemograma completo, coagulograma e avaliações hematológicas essenciais para check-ups de rotina.</p>
      </div>
      <div class="card">
        <h3>Hormônios e Vitaminas</h3>
        <p>Dosagens hormonais, tireoide (TSH, T4 livre), vitamina D, vitamina B12 e acompanhamento preventivo.</p>
      </div>
      <div class="card">
        <h3>Urinálise e Parasitologia</h3>
        <p>Exames de urina tipo 1, urocultura e parasitológico de fezes com laudos claros e rápidos.</p>
      </div>
    </div>
  </section>

  <section id="atendimento">
    <div class="faixa-info">
      <div class="info-bloco">
        <h3>Horário de Coleta</h3>
        <p>Segunda a Sexta: 06h30 às 17h00<br>Sábado: 07h00 às 11h00</p>
      </div>
      <div class="info-bloco">
        <h3>Preparo para Exames</h3>
        <p>Nem todo exame exige jejum. Envie seu pedido médico pelo nosso WhatsApp para receber as orientações exatas antes da coleta.</p>
      </div>
      <div class="info-bloco">
        <h3>Localização</h3>
        <p>Grajaú — Maranhão<br><em>(Inserir endereço completo da unidade)</em></p>
      </div>
    </div>
  </section>

  <footer>
    <p><strong>LABMAC — Laboratório de Análises Clínicas</strong></p>
    <p>Grajaú - MA • Atendimento humanizado e excelência diagnóstica</p>
    <p style="font-size: 0.8rem; margin-top: 1rem; color: #EFE9DF;">© 2026 LABMAC. Todos os direitos reservados.</p>
  </footer>

</body>
</html>
