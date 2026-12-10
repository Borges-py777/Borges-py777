<p align="center">
  <img src="banner-gojo.svg" width="100%" alt="Hi, I'm Lucas - Dev in the making">
</p>

<h3 align="center">Desenvolvedor Python focado em automação de processos e análise de dados</h3>
<p align="center">Transformo rotinas manuais de DP e ERP em software que a equipe usa no dia a dia.</p>

<img src="titulos/sobre.svg" alt="Sobre Mim">

Sou Analista de Departamento Pessoal PL em uma empresa de autopeças com cerca de **90 filiais** e estou em transição para **Desenvolvimento/TI**. Comecei automatizando minhas próprias tarefas; hoje desenvolvo sozinho ferramentas em Python usadas pelo time de DP.

Meu diferencial é unir conhecimento de **DP/RH e ERP** (TOTVS Protheus, eSocial, regras trabalhistas) à capacidade de transformar isso em sistemas com banco de dados, interface web e deploy em produção.

<img src="titulos/tecnologias.svg" alt="Tecnologias">

**Linguagem e dados**<br>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&amp;logo=python&amp;logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge" alt="SQL">
<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&amp;logo=pandas&amp;logoColor=white" alt="Pandas">
<img src="https://img.shields.io/badge/Polars-0075FF?style=for-the-badge&amp;logo=polars&amp;logoColor=white" alt="Polars">
<img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&amp;logo=sqlite&amp;logoColor=white" alt="SQLite">
<img src="https://img.shields.io/badge/Supabase-1C1C1C?style=for-the-badge&amp;logo=supabase&amp;logoColor=white" alt="Supabase">

**Web e dashboards**<br>
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&amp;logo=streamlit&amp;logoColor=white" alt="Streamlit">
<img src="https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&amp;logo=plotly&amp;logoColor=white" alt="Plotly">
<img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&amp;logo=html5&amp;logoColor=white" alt="HTML5">
<img src="https://img.shields.io/badge/CSS3-663399?style=for-the-badge&amp;logo=css&amp;logoColor=white" alt="CSS3">

**Automação**<br>
<img src="https://img.shields.io/badge/pdfplumber-1E5AA8?style=for-the-badge" alt="pdfplumber">
<img src="https://img.shields.io/badge/openpyxl-1E5AA8?style=for-the-badge" alt="openpyxl">
<img src="https://img.shields.io/badge/SMTP-1E5AA8?style=for-the-badge" alt="SMTP">
<img src="https://img.shields.io/badge/PyInstaller-1E5AA8?style=for-the-badge" alt="PyInstaller">
<img src="https://img.shields.io/badge/NSSM-1E5AA8?style=for-the-badge" alt="NSSM">
<img src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&amp;logo=n8n&amp;logoColor=white" alt="n8n">

**ERP e ferramentas**<br>
<img src="https://img.shields.io/badge/TOTVS%20Protheus-1E5AA8?style=for-the-badge" alt="TOTVS Protheus">
<img src="https://img.shields.io/badge/Oracle-C74634?style=for-the-badge" alt="Oracle">
<img src="https://img.shields.io/badge/eSocial-1351B4?style=for-the-badge" alt="eSocial">
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&amp;logo=git&amp;logoColor=white" alt="Git">
<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="GitHub">
<img src="https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge" alt="VS Code">
<img src="https://img.shields.io/badge/Photoshop-001E36?style=for-the-badge" alt="Photoshop">
<img src="https://img.shields.io/badge/After%20Effects-00005B?style=for-the-badge" alt="After Effects">

<img src="titulos/projetos.svg" alt="Projetos">

<table>
<tr>
<td width="50%" valign="top">
<h3>⏱️ <a href="https://github.com/Borges-py777/gestao-ponto-automacao">Gestao_ponto</a></h3>
<p>Lê os relatórios do Protheus, acha divergências de ponto e envia a cada uma das <b>90 filiais</b>, com histórico em dashboard.</p>
<p><code>Python</code> <code>Streamlit</code> <code>Supabase</code></p>
<details><summary>Ver detalhes</summary>
<ul>
<li>Migrado de SQLite para Supabase, com acesso concorrente</li>
<li>Deploy contínuo via GitHub → Streamlit Cloud</li>
<li>Reconexão automática de SMTP e imagens inline nos e-mails</li>
<li>Dashboards semanal e trimestral</li>
<li>Testes com pytest</li>
</ul>
</details>
</td>
<td width="50%" valign="top">
<h3>🧩 Castrillon Flow</h3>
<p>Painel na TV do DP que mostra em tempo real quais relógios de ponto das filiais estão <b>online ou offline</b>.</p>
<p><code>Python</code> <code>Streamlit</code> <code>SQLite</code></p>
<details><summary>Ver detalhes</summary>
<ul>
<li>Teste de conexão a cada 1 hora via tarefa agendada do Windows</li>
<li>Arquitetura de plugins para conectar novas automações</li>
</ul>
</details>
</td>
</tr>
<tr>
<td valign="top">
<h3>📦 Premiação de Entregadores</h3>
<p>Apuração mensal completa. O que era <b>processo manual virou só conferência</b>.</p>
<p><code>Python</code> <code>pdfplumber</code> <code>openpyxl</code></p>
<details><summary>Ver detalhes</summary>
<ul>
<li>Cruza admitidos e desligados e destaca o que conferir</li>
<li>Lê espelho de ponto em PDF e relatório de entregas em Excel</li>
<li>Casa nomes com correspondência exata, manual e fuzzy</li>
<li>Preenche a planilha regional sem sobrescrever fórmulas, respeitando piso sindical e descontos</li>
</ul>
</details>
</td>
<td valign="top">
<h3>🍽️ Vale-Alimentação</h3>
<p>Cálculo e aplicação das regras de vale-alimentação, já em uso no meu dia a dia.</p>
<p><img src="https://img.shields.io/badge/90%25-ajustes_finais_no_script-1E5AA8?style=flat-square" alt="90% concluído"></p>
</td>
</tr>
<tr>
<td colspan="2" valign="top">
<h3>📊 Análise de Inventário</h3>
<p>Projeto atual em uma iniciativa de Controlling/Supply Chain para <b>reduzir o valor de estoque</b>: classificação ABC/XYZ, itens obsoletos (SLOB) e OTIF.</p>
<p><code>Python</code> <code>Polars</code> <code>Protheus</code></p>
</td>
</tr>
</table>

<img src="titulos/estatisticas.svg" alt="Estatísticas">

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Borges-py777&amp;theme=tokyonight" alt="Estatísticas do GitHub">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Borges-py777&amp;theme=tokyonight" alt="Linguagem mais usada nos commits">
</p>

<img src="titulos/formacao.svg" alt="Formação">

| Status | Curso |
|:--:|---|
| ✅ | **Bacharelado em Administração**, UNIC (concluído em novembro de 2026) |
| ✅ | **Trilha Python**, Fundação Bradesco / Escola Virtual (53h) |
| ✅ | **Formação Python Fundamentals**, DIO (26h) |
| 📖 | **Formação Python Backend Developer**, DIO (35h) |
| 📖 | Engenharia de dados (Polars) e arquitetura de aplicações internas |

<img src="titulos/contato.svg" alt="Contato">

<p>
<a href="https://www.linkedin.com/in/lucas-borges-8433372b5"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
</p>

<p align="center">⭐ Sempre aprendendo e criando soluções reais com tecnologia.</p>
