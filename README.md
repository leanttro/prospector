# Prospector IA — Leanttro

Projeto reorganizado em backend Python/FastAPI concentrado, frontend HTML/CSS/JavaScript e serviço Baileys para WhatsApp. O banco principal é SQLite persistido em `/data/db.sqlite`.

## Estrutura

```text
.
├── api/
│   ├── app.py                 # API, autenticação, SQLite, diagnóstico, IA e regras
│   └── requirements.txt
├── frontend/
│   ├── index.html
│   ├── login.html
│   ├── dashboard.html         # SPA em HTML/CSS/JS sem React/Vite
│   ├── admin.html
│   └── nginx.conf             # proxy /api para o serviço api
├── baileys/
│   ├── index.js
│   └── package.json
├── Dockerfile.api
├── Dockerfile.frontend
├── Dockerfile.baileys
├── docker-compose.yml
└── .env.example
```

## O que foi preservado / reorganizado

- Rotas originais de autenticação, contatos, campanhas, conversas, WhatsApp, leads, enriquecimento, oportunidades, catálogo de serviços, diagnóstico digital, configurações de IA, descoberta programada, analytics e chatbot.
- Integrações já presentes no código-fonte: Serper/Google Maps, ReceitaWS, LinkedIn via Serper, Groq e Baileys.
- Lógica de diagnóstico técnico e pontuação heurística foi incorporada ao `api/app.py`; não depende mais de módulos Python separados.
- O frontend React/Vite foi removido. A nova interface usa HTML, CSS e JavaScript e inclui navegação para Dashboard, Busca de leads, Leads, Enriquecimento, Oportunidades, Campanhas, WhatsApp, Conversas, Assistente IA, Analytics, Configurações e Administração.
- Redis permanece como serviço auxiliar para filas e comunicação do Baileys. Não substitui o SQLite.

## SQLite e persistência

- Caminho: `/data/db.sqlite`.
- O schema e migrações são executados automaticamente na inicialização.
- Conexões habilitam WAL, `busy_timeout=30000` e `foreign_keys=ON`.
- O volume `prospector_data` persiste o banco durante recriações e atualizações dos containers.
- Sessão WhatsApp persiste no volume `baileys_session`; Redis usa `redis_data`.

Faça backup antes de atualizar a aplicação. Exemplo no host:

```bash
docker compose exec api python -c "import shutil; shutil.copy2('/data/db.sqlite','/data/db-backup.sqlite')"
```

## Deploy pelo GitHub e Dokploy

1. Crie um repositório Git e envie todo o conteúdo desta pasta para a raiz do repositório.
2. No servidor Dokploy, confirme que a rede Docker externa `dokploy-network` existe. Se sua rede tiver outro nome, configure `DOKPLOY_NETWORK` no ambiente do projeto.
3. Crie o projeto no Dokploy usando Docker Compose e conecte o repositório.
4. Cadastre as variáveis do `.env.example` no ambiente do Dokploy. **Troque `SECRET_KEY` por um valor aleatório forte.**
5. Configure os domínios/hosts no proxy do Dokploy para o serviço `frontend` (porta interna 80). A API é acessada pelo frontend por `/api` e não precisa de domínio público separado.
6. Faça o deploy. Os volumes nomeados precisam ser mantidos entre atualizações.

Para executar localmente:

```bash
cp .env.example .env
# edite SECRET_KEY e as chaves opcionais
docker compose up -d --build
docker compose logs -f api frontend baileys
```

## Primeiro usuário

A API possui `POST /auth/register` para registrar usuário. Faça o primeiro cadastro pela chamada abaixo, ajustando os dados:

```bash
curl -X POST http://localhost:8000/auth/register \
  -H 'Content-Type: application/json' \
  -d '{"nome":"Administrador","email":"admin@seudominio.com","senha":"troque-esta-senha"}'
```

Depois, entre pela tela de login. O endpoint `/auth/register` está aberto no código original; restrinja-o após criar o administrador caso o ambiente seja exposto publicamente.

## Variáveis e integrações

| Variável | Obrigatória | Uso |
|---|---:|---|
| `SECRET_KEY` | Sim | Assinatura dos tokens JWT |
| `GROQ_API_KEY` | Não | Interpretação, recomendações, personalização e chatbot |
| `SERPER_API_KEY` | Para busca | Google Maps/Serper e pesquisa pública de perfis |
| `ADMIN_TOKEN` | Conforme rotas admin | Token administrativo legado |
| `USUARIO_ID` | Não | Identificador usado pelo serviço Baileys |
| `DOKPLOY_NETWORK` | Sim no Compose atual | Nome da rede externa Docker do Dokploy |

ReceitaWS e Nominatim são chamadas externas feitas pelo backend. Baileys precisa parear o WhatsApp escaneando o QR Code na tela WhatsApp.

## Observações importantes

- Chaves externas não estão incluídas. Sem `SERPER_API_KEY`, buscas e pesquisas Serper não funcionam; sem `GROQ_API_KEY` (ou chave própria configurada), recursos que dependem de IA não geram respostas; o WhatsApp exige pareamento ativo.
- O código legado mantém fluxos e contratos de API originais. A interface HTML cobre os principais fluxos, mas algumas operações avançadas continuam disponíveis diretamente pelas rotas documentadas na API e podem precisar de refinamento visual.
- A execução em um único processo da API mantém o worker de campanhas, follow-ups, enriquecimento e descoberta programada junto ao backend; Redis continua necessário.
- O serviço frontend faz proxy `/api/*` para a API removendo o prefixo `/api`.
- Configure política de privacidade, consentimento e opt-out antes de executar campanhas. A ferramenta não deve ser usada para mensagens não solicitadas; respeite bloqueios e solicitações de interrupção.

## Verificações realizadas nesta entrega

Os testes efetivamente executados e seus resultados devem ser conferidos na seção de validação informada junto ao arquivo ZIP. Integrações externas dependem das credenciais e serviços disponíveis no ambiente de implantação.


## Relatório de validação desta versão

**Executado neste ambiente:**
- Compilação sintática de `api/app.py` com `py_compile`: aprovada.
- Importação do aplicativo FastAPI com stubs apenas para os pacotes ausentes no ambiente de validação: aprovada; 62 rotas registradas e OpenAPI com 47 caminhos.
- Inicialização real do schema SQLite: aprovada; 19 tabelas criadas.
- Verificação de `journal_mode=WAL`, `foreign_keys=1` e `busy_timeout=30000`: aprovada.
- Operações de gravação/leitura de usuário, lead e contato no SQLite: aprovadas. CRUD de contato, criação de campanha e consultas das listas de leads/oportunidades foram exercitados diretamente. O hash de senha foi simulado nesse teste por ausência do pacote bcrypt no ambiente.
- Diagnóstico de empresa sem site e cálculo determinístico dos scores: aprovados.
- Verificação sintática dos scripts JavaScript do login e dashboard com Node.js: aprovada.
- Verificação sintática do `baileys/index.js` com Node.js: aprovada.
- Leitura/parse do `docker-compose.yml` como YAML: aprovada.

**Não executado / depende do ambiente:**
- `docker compose config`, build e inicialização dos containers: não executados porque o Docker CLI não está instalado no ambiente desta geração.
- Teste ponta a ponta real de login com bcrypt, Redis, Baileys, Groq, Serper, ReceitaWS e envio WhatsApp: não executado; exige dependências instaladas, credenciais e serviços ativos.
- Fluxos de follow-up de orçamento separados dos follow-ups de prospecção: o código de origem não possuía um fluxo de orçamento próprio nem um tipo de follow-up para orçamento; esse fluxo não foi inventado nesta reorganização.
- Importação CSV e telas avançadas de administração/gestão de planos continuam disponíveis pelas rotas preservadas da API; a interface desta versão cobre os fluxos principais, mas não recria cada formulário administrativo legado.
