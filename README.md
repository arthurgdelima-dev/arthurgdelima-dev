<h1 align="center">Olá, eu sou o Arthur 👋</h1>

<p align="center">
  Estudante de Análise e Desenvolvimento de Sistemas na UNISANTA (2026–2028).<br>
  Gosto de construir produtos completos, do banco de dados à tela.
</p>

---

### Sobre mim

- 🎓 ADS na **UNISANTA**, de mar/2026 a jul/2028
- 💼 Estágio com **Python, PHP e JavaScript**
- 🧱 Comecei por **C#** e hoje trabalho principalmente com **TypeScript, Next.js e Luau**
- 🏆 Participei do **Hackathon Piersec**, na Semana de TI da UNISANTA 2026

### Tecnologias

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat&logo=prisma&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat&logo=dotnet&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat&logo=dotnet&logoColor=white)
![Avalonia](https://img.shields.io/badge/Avalonia-8B44AC?style=flat&logo=avaloniaui&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)
![Roblox](https://img.shields.io/badge/Roblox_(Luau)-000000?style=flat&logo=roblox&logoColor=white)
![Blender](https://img.shields.io/badge/Blender-E87D0D?style=flat&logo=blender&logoColor=white)

---

## Projetos em destaque

### ✂️ Time Barber: agendamento online para barbearias
> 🔒 Código privado (produto comercial) · demonstração sob pedido

Sistema SaaS em que um único código atende várias barbearias. Cada barbearia tem o próprio endereço (subdomínio ou domínio próprio), o logo, as cores, os serviços, os barbeiros e os horários. O cliente marca pelo celular, sem instalar nada.

- Painel do dono com agenda, clientes, serviços, horários e auditoria de alterações
- Assinaturas e cobrança recorrente, com período de teste
- Segurança: dados separados por barbearia, login próprio, limite de tentativas e LGPD (o cliente baixa ou exclui os próprios dados)
- Mais de 400 testes automatizados

**Stack:** Next.js · TypeScript · Tailwind CSS · PostgreSQL · Prisma · Zod

<img src="assets/barbearia-painel.png" alt="Painel da barbearia: agenda do dia, próximos clientes e horários da semana" width="720">

---

### 🦈 GetShark: jogo no Roblox
> 🔒 Código privado · [🎮 Jogar no Roblox](https://www.roblox.com/share?code=548ec410c8ec6e4488689c5c35659195&type=ExperienceDetails&stamp=1796300249847)

Jogo no fundo do mar: o jogador mergulha, pesca tubarões com arpão, monta um aquário gigante que rende moedas e avança por 6 zonas do oceano com Rebirth.

- 36 tubarões em 3D low poly, gerados por script no Blender (Python)
- O servidor decide tudo que vale moeda (captura, venda, Rebirth), para evitar trapaça
- Save com ProfileStore, rankings globais, eventos, pets, trocas entre jogadores e loja com Robux
- Pensado para rodar a 60 fps também no celular

**Stack:** Luau · Rojo · Roblox Studio · Blender · Python

<img src="assets/getshark-tubaroes.png" alt="Folha com 18 tubarões low poly do jogo" width="720">

---

### 🎮 Input Store: loja gamer
> [Ver o código](https://github.com/arthurgdelima-dev/loja-gamer)

Loja online de periféricos e hardware gamer no modelo dropshipping.

- Carrinho e checkout sem precisar criar conta
- Pagamento pelo Mercado Pago, com o pagamento sempre conferido no servidor
- Painel `/admin` com autenticação em dois fatores e calculadora de preço e margem
- Cada cliente só vê os próprios pedidos (Row Level Security no banco)

**Stack:** Next.js · TypeScript · Tailwind CSS · Supabase · Mercado Pago

<p>
  <img src="assets/loja-gamer-catalogo.png" alt="Catálogo da Input Store com filtros por categoria, marca e preço" width="49%">
  <img src="assets/loja-gamer-produto.png" alt="Página de produto da Input Store com variações de cor e prazo de entrega" width="49%">
</p>

---

### 🛡️ Baixada Tech: análise de risco de segurança (Hackathon Piersec 2026)
> [Ver o código](https://github.com/arthurgdelima-dev/HACKATHON-PIERSEC-2026) · feito em equipe na Semana de TI da UNISANTA

Recebe a carga de logs que o SIEM (Wazuh) exporta de uma empresa e devolve um relatório de uma tela. Ele mostra a nota de risco de 0 a 100, de onde vem cada risco, quanto dinheiro está em jogo e o que corrigir primeiro.

- 11 regras de correlação que cruzam eventos de fontes diferentes (Windows, Linux, firewall, Office 365, Google Workspace)
- Cruza as vulnerabilidades com listas oficiais de falhas já exploradas (CISA KEV) e com a chance de exploração (FIRST EPSS)
- Estima o custo de um incidente e a multa da LGPD, com um simulador "e se eu corrigir só isso?" que recalcula a nota
- Dados pessoais pseudonimizados na entrada (LGPD) e login com verificação em duas etapas
- O sistema confere os próprios cálculos por um segundo caminho antes de gerar o relatório; são quase 800 testes automatizados

**Stack:** Python · FastAPI · SQLite · Jinja2 · YAML

<p>
  <img src="assets/baixada-tech-relatorio.png" alt="Relatório da Baixada Tech: nota de risco 74 de 100, falhas já exploradas, plano de ação e riscos mais graves" width="49%">
  <img src="assets/baixada-tech-simulador.png" alt="Simulador da Baixada Tech: marcando duas correções, a nota cai de 74 para 51,5" width="49%">
</p>

<sub>Prints gerados com dados fictícios.</sub>

---

### 🖱️ Perialls: seus periféricos num lugar só
> [Ver o código](https://github.com/arthurgdelima-dev/perialls) · [⬇️ Baixar a versão mais recente](https://github.com/arthurgdelima-dev/perialls/releases/latest) · Windows e Linux

App leve que mostra numa tela só os periféricos conectados: bateria, cor do RGB, DPI e Hz do mouse. Ele não substitui os apps das marcas; é uma tela simples para o dia a dia.

- Reconhece qualquer aparelho USB, HID, Bluetooth ou de áudio, usando o que o próprio sistema informa
- Conversa direto com o hardware: protocolo HID++ da Logitech e protocolo dos mouses ATK/VXE estudado e documentado a partir do driver oficial
- RGB sincronizado em todos os aparelhos (via OpenRGB) e perfis aplicados com um clique
- Aparelhos novos entram por arquivos de driver em JSON, sem mudar o código
- Versões para Windows e Linux geradas automaticamente pelo GitHub Actions, com testes automatizados

**Stack:** C# · .NET 8 · Avalonia · HID/USB · OpenRGB

<img src="assets/perialls.png" alt="Tela do Perialls com mouse ATK (DPI e Hz), teclado MonsGeek (cor, efeito, brilho e Hz), headset e controle com bateria" width="420">

<sub>Print com aparelhos de demonstração.</sub>

---

### Outros projetos

- [PayFlow: simulação de gateway de pagamento](https://github.com/arthurgdelima-dev/PayFlow-Simulacao-de-Gateway)
- [Exercícios do Beecrowd](https://github.com/arthurgdelima-dev/exerc-cios-beecrowd)

---

### Contato

[![LinkedIn](https://img.shields.io/badge/LinkedIn-arthurgdelima-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/arthurgdelima)
