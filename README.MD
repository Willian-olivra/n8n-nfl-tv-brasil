# 🏈 Notificador Automatizado de Jogos da NFL no Brasil (n8n)

Projeto prático final desenvolvido para a disciplina de **Automação e Programabilidade em Redes** (Curso de Análise e Desenvolvimento de Sistemas — Centro Universitário UNISENAC, Campus Pelotas), ministrada pelo **Prof. Me. Wagner Loch**.

**Autor:** Willian Silva de Oliveira

---

## 1. Sobre o Projeto e Problema Resolvido

Acompanhar as transmissões da NFL no Brasil exige consultar manualmente múltiplas fontes toda semana: as APIs e calendários oficiais da liga divulgam os horários em UTC e exibem apenas as emissoras norte-americanas (CBS, FOX, NBC, ESPN, Prime Video), enquanto no Brasil os direitos de transmissão estão divididos entre **ESPN, Disney+, SporTV, GeTV, Netflix e NFL Game Pass (DAZN)**.

Esta solução automatiza essa rotina de ponta a ponta. Em dias estratégicos da rodada (quinta-feira antes do *Thursday Night Football* e domingo pela manhã), o fluxo consulta a grade oficial da semana, descarta partidas já encerradas, converte os fusos horários para Brasília (`America/Sao_Paulo`), deduz onde cada janela de jogo será transmitida no Brasil e envia um boletim formatado diretamente no Telegram.

---

## 2. Arquitetura e Fluxo de Funcionamento

A automação foi construída em um workflow unificado no **n8n** auto-hospedado via Docker, contemplando caminhos dedicados para sucesso, semanas sem jogos e falhas de rede:

1. **Gatilho (`Agendamento (Qui 21h / Dom 14h/ Seg 21h)`):** Nó `Schedule Trigger` configurado via Cron para execução autônoma às quintas-feiras (21h00), domingos (14h00) e segundas-feiras (21h00).
2. **Coleta (`Buscar Jogos NFL (API ESPN)`):** Nó `HTTP Request` realizando requisições `GET` via HTTPS na API REST pública de placares/calendário da ESPN, configurado com *timeout* de 10 segundos, política de **Retry On Fail** (3 tentativas com intervalo de 2 segundos) e saída de erro dedicada (`Continue using error output`).
3. **Processamento e Regra de Negócio (`Filtrar e Mapear Canais BR`):** Nó `Code` (JavaScript) que percorre o payload JSON, filtra partidas com status diferente de `post` (encerradas), converte `event.date` (UTC) para `America/Sao_Paulo`, mapeia o canal brasileiro conforme o dia e horário da janela e agrega os itens em uma mensagem HTML estruturada.
4. **Validação Condicional (`Existem Jogos Futuros?`):** Nó `IF` que verifica se `total_jogos > 0`. Caso falso (ex.: dias sem jogos ou pós-temporada), o fluxo segue para o nó `Sem Jogos Futuros (Encerrar)` (`No Operation`), finalizando sem disparar mensagens vazias.
5. **Saída Concreta (`Enviar Agenda no Telegram`):** Nó `Telegram` autenticado via *Bot Token* que envia o boletim formatado ao usuário.
6. **Tratamento de Erros (`Alerta de Erro Telegram`):** Conectado à saída de erro do nó `HTTP Request`, captura falhas de comunicação, *timeouts* ou códigos HTTP 4xx/5xx e dispara um alerta imediato no Telegram detalhando o motivo da falha.

![Arquitetura do Fluxo no n8n](src/fluxo-n8n.png)

---

## 3. Tecnologias e APIs Utilizadas

* **Motor de Orquestração:** n8n (Self-hosted)
* **Infraestrutura e Containerização:** Docker Desktop & Docker Compose
* **Linguagem de Transformação:** JavaScript (ES6+ no nó `Code` do n8n)
* **Protocolos e Formatos:** HTTPS / REST API, JSON, HTML (formatação de payload)
* **Serviços Integrados:**
  * **ESPN NFL Scoreboard API:** `https://site.api.espn.com/apis/site/v2/sports/football/nfl/scoreboard`
  * **Telegram Bot API:** Envio de boletins semanais e alertas de monitoramento

---

## 4. Pré-requisitos e Como Executar

### Pré-requisitos
* Docker Desktop (ou Docker Engine + Docker Compose) instalado e em execução.
* Uma conta no Telegram e um bot criado via `@BotFather` (para obtenção do `TELEGRAM_BOT_TOKEN` e `TELEGRAM_CHAT_ID`).

### Passo a Passo
1. Clone este repositório:
   ```bash
   git clone https://github.com/Willian-olivra/n8n-nfl-tv-brasil.git
   cd n8n-nfl-tv-brasil
   ```
2. Crie o arquivo `.env` a partir do modelo de exemplo:
   ```bash
   cp .env.example .env
   ```
3. Inicie o container do n8n em segundo plano:
   ```bash
   docker compose up -d
   ```
4. Acesse `http://localhost:5678` no navegador e conclua a configuração inicial do painel do n8n.
5. No menu **Credentials**, crie uma credencial do tipo **Telegram API** inserindo o token gerado pelo `@BotFather`.
6. Crie um novo workflow, importe o arquivo `workflows/nfl-notifier-main.json`, substitua `SEU_TELEGRAM_CHAT_ID` pelo seu ID nos dois nós do Telegram, clique em **Save** e ative o workflow em **Publish**.

---

## 5. Demonstração (Resultados)

### Boletim Semanal Recebido no Telegram
![Boletim NFL no Telegram](src/resultado-telegram.png)

### Alerta de Resiliência (Falha Simulada na API)
![Alerta de Erro no Telegram](src/alerta-erro-telegram.png)

---

## 6. Melhorias Futuras (Roadmap)

* **Filtro Personalizado por Time Favorito:** Adicionar parâmetro para destacar com alertas prioritários os jogos de uma franquia específica.
* **Lembretes Individuais Pré-Kickoff:** Integrar o nó do **Google Calendar** para criar eventos automaticamente na agenda 30 minutos antes do início das partidas nobres (*Prime Time*).
* **Resumo Pós-Rodada:** Criar uma ramificação às terças-feiras pela manhã enviando o placar final consolidado dos jogos encerrados (`status === 'post'`).