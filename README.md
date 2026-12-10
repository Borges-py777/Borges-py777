<p align="center">
  <img src="banner-gojo.svg" width="100%" alt="Hi, I'm Lucas - Dev in the making">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&amp;logo=python&amp;logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge" alt="SQL">
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&amp;logo=pandas&amp;logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/Polars-0075FF?style=for-the-badge&amp;logo=polars&amp;logoColor=white" alt="Polars">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&amp;logo=sqlite&amp;logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/Supabase-1C1C1C?style=for-the-badge&amp;logo=supabase&amp;logoColor=white" alt="Supabase">
  <img src="https://img.shields.io/badge/Oracle-C74634?style=for-the-badge" alt="Oracle">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&amp;logo=streamlit&amp;logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&amp;logo=html5&amp;logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-663399?style=for-the-badge&amp;logo=css&amp;logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&amp;logo=git&amp;logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="GitHub">
  <img src="https://img.shields.io/badge/TOTVS_Protheus-5A35C8?style=for-the-badge" alt="TOTVS Protheus">
</p>

# 👋 Olá, eu sou Lucas Borges

💼 Analista de Departamento Pessoal PL | Transição para Desenvolvimento/TI  
💻 Construindo automações, dashboards e ferramentas internas com Python  
🚀 Unindo expertise em ERP corporativo (TOTVS Protheus) com engenharia de software  

---

## 🚀 Sobre mim

Atuo como Analista de Departamento Pessoal PL em uma empresa de autopeças com cerca de 90 filiais, cuidando de controle de ponto, banco de horas, cadastro de colaboradores, manutenção de relógios de ponto, vale-transporte/refeição e premiação de entregadores — tudo dentro do TOTVS Protheus (SIGAPONTO/SIGAGPE, backend Oracle).

Com o tempo, comecei a automatizar tarefas manuais do meu próprio dia a dia e isso virou um caminho sério: hoje desenvolvo sozinho ferramentas internas em Python que já são usadas por outros colegas do time de DP, e estou migrando ativamente minha carreira para uma posição de desenvolvimento/TI.

Meu diferencial é a combinação rara entre conhecimento profundo de rotinas de DP/RH e ERP (Protheus, eSocial, regras trabalhistas) e capacidade de transformar isso em software real — não só planilhas, mas sistemas com banco de dados, interface web e deploy em produção.

---

## 📌 Projetos em destaque

### ⏱️ Gestao_ponto
Sistema de gestão de divergências de ponto que lê os relatórios exportados do Protheus (Excel), identifica as inconsistências por colaborador e **envia individualmente para cada uma das 90 filiais**, além de armazenar todo o histórico em um dashboard próprio.
- Banco de dados migrado de **SQLite para Supabase**, permitindo acesso concorrente e deploy em nuvem
- **Deploy contínuo via GitHub → Streamlit Cloud**, com o dashboard publicamente acessível
- Reconexão automática de SMTP e imagens inline (CID) nos e-mails enviados
- Dois dashboards em Streamlit (visão semanal e trimestral) para acompanhamento gerencial das divergências

### 🧩 Castrillon Flow
Painel exibido em **TV no próprio Departamento Pessoal**, mostrando em tempo real quais das 90 filiais estão com o relógio de ponto conectado e quais estão offline.
- O módulo `ping_monitor.py` testa a conexão de todas as filiais **a cada 1 hora**, via tarefa agendada do Windows
- Resultado representado graficamente em um dashboard Streamlit, com persistência em SQLite
- Base para uma plataforma maior de automações internas de DP, com arquitetura de plugins (`INFO`, `validar()`, `executar()`) pensada para novas automações se conectarem facilmente

### 📦 Automação de Premiação de Entregadores
Automação que realiza a **apuração mensal completa da premiação**, com um painel de controle em terminal para uso próprio, dividido em 3 etapas:

1. **Cruzamento de admitidos e desligados** — cruza as planilhas de admissão e desligamento com a base, e destaca os pontos que exigem conferência manual após a execução
2. **Limpeza dos destaques** — remove as marcações de conferência criadas na etapa 1, devolvendo a planilha ao padrão de uso normal
3. **Motor de leitura e cruzamento de dados** (etapa principal, executada todo mês) — composto por três camadas independentes:
   - `extrair_espelho.py`: extrai os dados do espelho de ponto por coordenada X/Y na página, devolvendo todos os dias sem qualquer filtro
   - `matching_colaboradores.py`: casa o nome do documento com o cadastro, em cascata — correspondência exata → mapeamento manual → correspondência fuzzy
   - `regras_ponto.py`: funções puras que classificam cada dia (testáveis isoladamente, sem precisar abrir nenhum arquivo)

O motor também extrai os dados de um relatório de entregas em Excel e alimenta a planilha base automaticamente. Além dos dados de ponto, lê exportações em PDF do TOTVS (via `pdfplumber`) e preenche a planilha regional de premiação (5 abas: MT, RO, GO, PA, NORTE), sem sobrescrever colunas de fórmula — respeitando piso salarial de sindicato e regras de desconto. O que antes era um processo manual virou apenas conferência, graças ao alto nível de automação.

### 🍽️ Automação de Vale-Alimentação *(em desenvolvimento — 80%)*
Automação para cálculo e aplicação de regras de vale-alimentação, já em uso pessoal no dia a dia. Faltam alguns mapeamentos e regras específicas para finalização completa.

### 📊 Análise de Inventário (Curva ABC/XYZ, SLOB, OTIF)
Projeto atual dentro de uma iniciativa de Controlling/Supply Chain para redução de valor de estoque, usando **Python + Polars** sobre dados no padrão Protheus para classificação ABC/XYZ, análise de itens obsoletos (SLOB) e indicadores OTIF.

---

## 🛠️ Tecnologias e Ferramentas

<p align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="45" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vscode/vscode-original.svg" width="45" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" width="45" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg" width="45" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg" width="45" />
  <img src="https://streamlit.io/images/brand/streamlit-mark-color.png" width="45" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/photoshop/photoshop-plain.svg" width="45" />
  <img src="https://upload.wikimedia.org/wikipedia/commons/c/cb/Adobe_After_Effects_CC_icon.svg" width="45" />
</p>

**Linguagem & Dados:** Python · SQL · Polars · Pandas · SQLite · Supabase (PostgreSQL)  
**Web/Dashboards:** Streamlit · Streamlit Cloud · Plotly · HTML · CSS  
**Automação & Integração:** pdfplumber · openpyxl · SMTP · PyInstaller · NSSM  
**ERP & Sistemas Corporativos:** TOTVS Protheus (SIGAPONTO/SIGAGPE) · Oracle · eSocial  
**Ferramentas:** VS Code · Git/GitHub · Adobe Photoshop · Adobe After Effects

---

## 📈 Estatísticas do GitHub

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Borges-py777&amp;theme=tokyonight" alt="Estatísticas do GitHub">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Borges-py777&amp;theme=tokyonight" alt="Linguagem mais usada nos commits">
</p>

---

## 📚 Formação e estudos

### ✅ Certificados concluídos

**Trilha Linguagem de Programação em Python** — Fundação Bradesco / Escola Virtual *(53h)*  
Lógica de programação · Programação Orientada a Objetos (POO) · Python básico e intermediário · Interfaces gráficas com Kivy · Estrutura de Dados · Banco de Dados com SQLite · Desenvolvimento de Projetos em Python

**Formação Python Fundamentals** — DIO *(26h)*  
Fundamentos da linguagem, tipos e operadores, estruturas condicionais e de repetição, manipulação de strings, listas, tuplas, conjuntos e dicionários, funções, estruturas de dados, POO (herança, encapsulamento, polimorfismo, interfaces e classes abstratas), decoradores, iteradores, geradores e manipulação de arquivos/data e hora

### 📖 Em andamento

- **Formação Python Backend Developer** — DIO *(35h)*
- Engenharia de dados aplicada (Polars, análise de inventário)
- Arquitetura de aplicações internas (plugins, deploy como serviço Windows)
- Administração (bacharelado, UNIC — conclusão prevista para o fim de 2026)
- Boas práticas de portfólio e documentação técnica no GitHub

---

## 🎯 Objetivo

Estou em transição ativa de Departamento Pessoal para uma posição de Desenvolvimento/TI, usando meus próprios projetos internos como prova prática dessa mudança. Busco unir a vivência real com processos corporativos e ERP a uma atuação técnica mais forte, criando soluções que realmente resolvem problemas operacionais do dia a dia das empresas.

---

# 🌐 Redes Sociais

<p align="left">
  <a href="https://github.com/Borges-py777">
    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/github/github-original.svg" width="45" />
  </a>
  <a href="https://www.linkedin.com/in/lucas-borges-8433372b5">
    <img src="https://cdn-icons-png.flaticon.com/512/174/174857.png" width="45" />
  </a>
</p>

---

## 📫 Contato

💼 LinkedIn: www.linkedin.com/in/lucas-borges-8433372b5  
📧 Email: lucasgfx10@gmail.com

---

⭐ Sempre buscando aprender, evoluir e criar soluções reais com tecnologia — assinado, **LuCa$**
