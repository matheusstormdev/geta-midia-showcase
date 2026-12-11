# GETA Mídia

Estúdio de conteúdo para Instagram com IA, vendido por assinatura. A marca cadastra a própria identidade (referências visuais, público e tom de voz), e a plataforma cria posts de feed, stories e carrosséis, organiza tudo em biblioteca e calendário e publica no Instagram na hora marcada. **Projeto inativo.**

> Repositório de apresentação. O código-fonte é privado.

<img src="assets/landing.png" alt="Página inicial" width="100%">

## Problema

Pequenos negócios sabem que precisam postar com frequência, mas não têm tempo nem equipe para criar arte e legenda todo dia. A GETA Mídia junta criação, revisão, agendamento e publicação num só lugar, sempre no estilo da marca.

## Funcionalidades

- Estúdio de criação: feed, story, carrossel, feed + story, briefing e rascunhos.
- Identidade da marca: público, temas, tom de voz, direção visual e imagens de referência.
- Controle de qualidade visual das artes geradas, mantendo as referências da marca.
- Biblioteca pesquisável com edição de legenda e acesso às artes.
- Publicação e agendamento no Instagram, com cancelamento antes da execução.
- Calendário e fila com atualização automática e revisão de operações interrompidas.
- Rotinas diárias com horário, fuso, formato e publicação automática opcional.
- Conexão com o Instagram via OAuth.
- Planos Start, Pro e Scale, com ciclos mensal, trimestral e anual, cotas por plano e oferta de primeiro mês.
- Assinatura e pagamento pelo Mercado Pago.
- Workspaces com várias marcas no plano Scale.
- Painel de custos com consumo e histórico diário.
- Área administrativa: criação e desativação de clientes e registro de ações.
- Sessão com cookie HttpOnly e revogação de acesso ao desativar um cliente.

## Arquitetura

```
Navegador (React + TypeScript)
        │
        ▼
API FastAPI ── autenticação, planos, assinaturas, marcas, biblioteca, agendamentos
        │
        ├── Worker independente ── fila de criação e publicação
        │        └── Motor de conteúdo: IA de texto e imagem + controle de qualidade visual
        ├── Mercado Pago (assinaturas)
        └── Instagram (OAuth + publicação)
```

Decisões de engenharia:

- **Motor de conteúdo compartilhado** entre a API e o worker, separado da interface.
- **Worker separado da API:** criar e publicar posts acontece fora da requisição, em fila.
- **Cotas de publicação em janelas móveis** (24 horas ou 7 dias), para o limite não dobrar na virada do dia.
- **Envios incertos ficam reservados,** o que impede posts repetidos no Instagram.
- **Migração sem perda de dados:** a nova versão reaproveita usuários, bibliotecas e senhas da versão anterior, só com alterações aditivas no banco.

## Telas

Páginas públicas capturadas do site; telas internas de uma instalação local de demonstração, sem dados de clientes.

<img src="assets/planos.png" alt="Planos" width="100%">

<img src="assets/painel.png" alt="Painel" width="100%">

<img src="assets/estudio.png" alt="Estúdio de conteúdo" width="100%">

| Calendário | Identidade da marca |
|---|---|
| <img src="assets/calendario.png" alt="Calendário"> | <img src="assets/identidade.png" alt="Identidade da marca"> |

| Início no celular | Planos no celular | Painel no celular |
|---|---|---|
| <img src="assets/landing-mobile.png" alt="Início no celular" width="240"> | <img src="assets/planos-mobile.png" alt="Planos no celular" width="240"> | <img src="assets/painel-mobile.png" alt="Painel no celular" width="240"> |

## Tecnologias

| Área | Tecnologias |
|---|---|
| Linguagens | Python, TypeScript |
| Frontend | React, Vite, React Router, TanStack Query |
| Backend | FastAPI, Uvicorn |
| Banco de dados | SQLite |
| IA | OpenAI API (texto e imagem) |
| Pagamentos | Mercado Pago |
| Integrações | Instagram (Meta Graph API), Cloudinary |
| Infra | Caddy (HTTPS), Docker, VPS Windows Server |
| Testes | pytest, Playwright |

## Minha participação

Desenvolvimento completo do projeto: programação do backend, frontend, integrações e implantação.

## Créditos

- **Matheus**: desenvolvimento e programação
- **Thalles**: sócio
