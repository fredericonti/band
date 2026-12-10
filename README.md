# Tonare

Marketplace que conecta artistas e bandas a bares, casas de show e estabelecimentos. Artistas montam o perfil e se candidatam a datas abertas; estabelecimentos encontram artistas, publicam vagas e fecham shows. O Tonare também oferece antecipação de cachê para o artista.

> Antes chamado **Band App**. O nome mudou na versão 1.2.0 (janeiro de 2026).

## Status

MVP em desenvolvimento. Login (Google e link mágico por email), sessão persistente, rotas protegidas e perfil do usuário já usam o Firebase de verdade. Dashboards, oportunidades, calendário, busca de artistas e de casas e o envio da antecipação ainda usam dados de exemplo.

## Funcionalidades

**Para artistas e bandas**
- Cadastro e perfil público com repertório e redes sociais
- Dashboard do artista com shows e oportunidades
- Feed de vagas abertas (Open Calls) e candidatura
- Antecipação de cachê, com termo de compromisso e cálculo de taxa

**Para estabelecimentos e casas de show**
- Busca de artistas por gênero e localização
- Pedido de orçamento por email, WhatsApp ou SMS
- Dashboard da casa com calendário de shows e vagas abertas
- Gestão de candidaturas recebidas

**Geral**
- Login com Google, Apple (na interface) e link mágico por email
- Layout responsivo, mobile first
- Design system **Pedestal** (veja `/pedestal-design-system` e `/tokens` com o app rodando)

## Stack

- React 18, React Router 6, Framer Motion
- Vite 7, Tailwind CSS 4, Radix UI, class-variance-authority
- Firebase 12 (Auth e Firestore)
- EmailJS, Google Maps JS API, Google Analytics 4 (react-ga4)

## Como rodar

Pré-requisitos: Node.js 18 ou superior, e um projeto Firebase.

```bash
git clone https://github.com/fredericonti/band.git
cd band
npm install
cp .env.example .env   # preencha as chaves
npm run dev            # http://localhost:5173
```

Outros comandos:

| Comando | O que faz |
|---|---|
| `npm run build` | Gera o build de produção em `dist/` |
| `npm run preview` | Serve o build localmente |
| `npm run lint` | Roda o ESLint |
| `make check` | Verifica se o site publicado está no ar |

## Variáveis de ambiente

Todas ficam no `.env` (modelo em [`.env.example`](.env.example)) e no painel do serviço de hospedagem.

| Variável | Para quê |
|---|---|
| `VITE_FIREBASE_*` (6 chaves) | Autenticação e Firestore |
| `VITE_GOOGLE_MAPS_API_KEY` | Mapas e busca por localização |
| `VITE_GA_MEASUREMENT_ID` | Google Analytics 4 |
| `VITE_EMAILJS_SERVICE_ID`, `VITE_EMAILJS_TEMPLATE_ID`, `VITE_EMAILJS_PUBLIC_KEY` | Envio de emails |

No Firebase, ative os provedores Google e Email (link mágico) em Authentication e crie um banco Firestore.

## Estrutura

```
src/
├── components/    # Sheets, Navbar, calendário, modal de antecipação, ui/Button
├── config/        # Firebase, Analytics, Google Maps
├── context/       # AuthContext (sessão do usuário)
├── models/        # Modelos de shows e vagas
├── pages/         # Landing, login, cadastro, dashboards, buscas, perfis, design system
├── utils/         # Acesso ao Firestore e envio de email
└── App.jsx        # Rotas (carregadas sob demanda)
docs/
├── ARCHITECTURE.md
├── TROUBLESHOOTING.md
└── deploy/        # Guias de deploy (Render, Vercel, Netlify, Firebase)
scripts/
└── check-deploy.sh
```

## Deploy

O deploy principal é um site estático no Render (`render.yaml`): build `npm install && npm run build`, publicação de `dist/` e rewrite de todas as rotas para `index.html`. Também há configuração para Vercel (`vercel.json`), Netlify (`netlify.toml`) e Firebase Hosting (`firebase.json`).

Passo a passo em [`docs/deploy/DEPLOY_RENDER.md`](docs/deploy/DEPLOY_RENDER.md). Problemas comuns em [`docs/TROUBLESHOOTING.md`](docs/TROUBLESHOOTING.md).

## Documentação

- [Arquitetura](docs/ARCHITECTURE.md)
- [Como contribuir](CONTRIBUTING.md)
- [Histórico de versões](CHANGELOG.md)

## Licença

Projeto privado e proprietário. Desenvolvido por Fred Conti.
