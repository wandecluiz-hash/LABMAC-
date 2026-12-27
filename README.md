<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>LABMAC Carola| Laboratório de Análises Clínicas em Grajaú - MA</title>
  <meta name="description" content="LABMAC - Laboratório de Análises Clínicas em Grajaú, Maranhão. Precisão diagnóstica, tecnologia e atendimento humanizado. Em breve." />
  <style>
    :root {
      --primary: #0f4c81;
      --primary-light: #e8f1f8;
      --accent: #16a085;
      --text-dark: #1e293b;
      --text-muted: #64748b;
      --bg: #f8fafc;
      --white: #ffffff;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    }

    body {
      background-color: var(--bg);
      color: var(--text-dark);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      line-height: 1.6;
    }

    header {
      padding: 24px 5%;
      background: var(--white);
      border-bottom: 1px solid #e2e8f0;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .logo {
      font-size: 1.6rem;
      font-weight: 800;
      color: var(--primary);
      letter-spacing: 0.5px;
    }

    .logo span {
      color: var(--accent);
    }

    .location-tag {
      font-size: 0.85rem;
      color: var(--text-muted);
      background: var(--primary-light);
      color: var(--primary);
      padding: 6px 14px;
      border-radius: 20px;
      font-weight: 600;
    }

    main {
      max-width: 820px;
      margin: 40px auto;
      padding: 0 20px;
      text-align: center;
    }

    .badge {
      display: inline-block;
      background-color: #d1fae5;
      color: #065f46;
      font-size: 0.85rem;
      font-weight: 700;
      padding: 6px 16px;
      border-radius: 50px;
      margin-bottom: 20px;
      text-transform: uppercase;
      letter-spacing: 0.8px;
    }

    h1 {
      font-size: 2.3rem;
      color: var(--primary);
      line-height: 1.25;
      margin-bottom: 18px;
    }

    .subtitle {
      font-size: 1.1rem;
      color: var(--text-muted);
      max-width: 640px;
      margin: 0 auto 36px auto;
    }

    .cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px;
      margin-bottom: 40px;
      text-align: left;
    }

    .card {
      background: var(--white);
      padding: 24px;
      border-radius: 12px;
      border: 1px solid #e2e8f0;
      box-shadow: 0 2px 8px rgba(15, 76, 129, 0.04);
    }

    .card h3 {
      color: var(--primary);
      font-size: 1.05rem;
      margin-bottom: 8px;
    }

    .card p {
      color: var(--text-muted);
      font-size: 0.92rem;
    }

    .cta-box {
      background: var(--white);
      padding: 28px;
      border-radius: 14px;
      border: 1px solid #cbd5e1;
      max-width: 560px;
      margin: 0 auto;
    }

    .cta-box p {
      font-size: 0.98rem;
      margin-bottom: 16px;
      color: var(--text-dark);
    }

    .btn {
      display: inline-block;
      background-color: var(--primary);
      color: var(--white);
      text-decoration: none;
      padding: 13px 28px;
      border-radius: 8px;
      font-weight: 600;
      font-size: 0.98rem;
      transition: background 0.2s ease;
    }

    .btn:hover {
      background-color: #0b3a63;
    }

    footer {
      text-align: center;
      padding: 24px 20px;
      font-size: 0.85rem;
      color: var(--text-muted);
      border-top: 1px solid #e2e8f0;
      background: var(--white);
    }

    @media (max-width: 600px) {
      h1 { font-size: 1.75rem; }
      header { flex-direction: column; gap: 10px; }
    }
  </style>
</head>
<body>

  <header>
    <div class="logo">LAB<span>MAC</span></div>
    <div class="location-tag">Grajaú • Maranhão</div>
  </header>

  <main>
    <div class="badge">Em fase de implantação</div>
    <h1>Um novo padrão em análises clínicas está chegando a Grajaú.</h1>
    <p class="subtitle">
      Estamos preparando uma estrutura moderna, com equipamentos automatizados e atendimento humanizado para cuidar da saúde de você e da sua família com precisão e agilidade.
    </p>

    <div class="cards">
      <div class="card">
        <h3>Exames Laboratoriais</h3>
        <p>Bioquímica, hematologia, imunologia, hormônios e exames de rotina com rigoroso controle de qualidade.</p>
      </div>
      <div class="card">
        <h3>Atendimento Ágil</h3>
        <p>Ambiente confortável, coleta segura e entrega rápida de resultados online e presencial.</p>
      </div>
      <div class="card">
        <h3>Compromisso Local</h3>
        <p>Estrutura planejada para atender pacientes, médicos, clínicas e empresas de Grajaú e região.</p>
      </div>
    </div>

    <div class="cta-box">
      <p><strong>Contato Institucional e Parcerias</strong><br>
      Para fornecedores, convênios ou informações sobre a inauguração:</p>
      <!-- Troque o e-mail abaixo pelo seu e-mail comercial quando tiver -->
      <a href="mailto:contato@labmac.com.br" class="btn">Enviar E-mail</a>
    </div>
  </main>

  <footer>
    &copy; 2026 LABMAC — Laboratório de Análises Clínicas • Grajaú - MA.<br>
    Todos os direitos reservados.
  </footer>

</body>
</html>
