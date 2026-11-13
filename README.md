# LuckSena `v1.0.0`

Aplicação web moderna desenvolvida em React 19, TypeScript e Tailwind CSS v4 para consulta e acompanhamento em tempo real dos resultados das Loterias Caixa, além de um motor estatístico interativo para geração e conferência de palpites de apostas. O projeto consome dados atualizados diretamente de uma API REST pública especializada, provendo cobertura completa de 10 modalidades oficiais de loteria, sistema resiliente de cache no cliente via `localStorage` com controle de expiração (TTL de 10 minutos), conferência automática de jogos contra o último concurso sorteado, alternância dinâmica de temas (Dark/Light mode) e conformidade com boas práticas de privacidade e LGPD.

Este projeto foi construído por **Vicente Dev** como uma aplicação de portfólio técnico demonstrativa, focada em boas práticas de engenharia de software front-end, arquitetura modular, tipagem estrita e experiência de usuário (UX) fluida e responsiva.

---

## Links e Recursos

* **Aplicação Front-end (Online)**: [lucksena.vicentedeveloper.com](https://lucksena.vicentedeveloper.com/)
* **Repositório Front-end (React + TypeScript)**: [luck-sena-react-app-ts](https://github.com/VicenteAlef/luck-sena-react-app-ts)
* **API Pública de Resultados**: [loteriascaixa-api.herokuapp.com](https://loteriascaixa-api.herokuapp.com)
* **Website Oficial do Desenvolvedor**: [vicentedeveloper.com](https://vicentedeveloper.com)

---

## Tecnologias e Ferramentas

* **Linguagem**: TypeScript 5.9
* **Biblioteca Principal**: React 19 (com React DOM 19)
* **Roteamento**: React Router DOM 7
* **Estilização**: Tailwind CSS 4 (+ plugin Vite `@tailwindcss/vite`)
* **Build Tool & Bundler**: Vite 7 com `@vitejs/plugin-react-swc`
* **Ícones**: Lucide React
* **Tipografia**: Fontes Google (*Carter One* & *Raleway*)
* **Gerenciamento de Estado**: React Context API + Custom Hooks (`useLottery`, `useTheme`)
* **Persistência & Cache**: Web Storage API (`localStorage`) com política de TTL (10 min) e fallback de contingência
* **Métricas & Privacidade**: Google Analytics 4 com Gestor de Consentimento de Cookies (LGPD)
* **Qualidade de Código**: ESLint 9 + TypeScript-ESLint

---

## Arquitetura e Estrutura de Pastas

O projeto segue uma arquitetura modular orientada a responsabilidades, promovendo desacoplamento entre componentes de interface, consumo de serviços externos, gerenciamento de estado e regras de negócio:

```text
src/
├── assets/                  # Arquivos estaticos e imagens (icones, logos)
├── components/              # Componentes de interface reutilizaveis
│   ├── AnalyticsTracker.tsx # Rastreamento de mudanca de rotas para o Google Analytics 4
│   ├── Button.tsx           # Botoes padronizados com variantes visuais e estados de loading
│   ├── Commons.tsx          # Componentes atomicos (Bolas estilizadas, Trevos, Badges e Titulos)
│   ├── CookieConsent.tsx    # Banner de gestao de consentimento de cookies em conformidade com a LGPD
│   ├── FadeIn.tsx           # Wrapper de animacao suave para transicoes de conteudo
│   ├── Footer.tsx           # Rodape com navegacao rapida, links institucionais e disclaimer
│   ├── Header.tsx           # Barra de navegacao responsiva com links e seletor de tema
│   ├── LotteryCard.tsx      # Card de sorteio para a Home com indicativo de acumulado e premio
│   ├── LotteryDetailView.tsx# Visao completa do concurso com tabela de premiacoes e ganhadores
│   ├── Modal.tsx            # Componente de modal acessivel para avisos e dialogos
│   ├── NumberGenerator.tsx  # Motor de geracao de palpites com conferencia em tempo real
│   └── ThemeToggle.tsx      # Alternador de tema Claro/Escuro (Dark Mode)
├── context/                 # Contextos globais da aplicacao (React Context API)
│   ├── LotteryContext.tsx   # Estado compartilhado dos sorteios, controle de cache e atualizacao
│   ├── ThemeContext.tsx     # Gerenciamento de tema (Light/Dark) com sincronizacao no localStorage
│   ├── useLottery.ts        # Hook para consumo e acoes dos dados de loterias
│   └── useTheme.ts          # Hook para alternancia e estado do tema
├── pages/                   # Paginas principais e rotas dedicadas
│   ├── Home.tsx             # Pagina inicial com filtros por categoria, busca e maior premio
│   ├── MegaSena.tsx         # Pagina dedicada da Mega-Sena
│   ├── Lotofacil.tsx        # Pagina dedicada da Lotofacil
│   ├── Quina.tsx            # Pagina dedicada da Quina
│   ├── Lotomania.tsx        # Pagina dedicada da Lotomania
│   ├── MaisMilionaria.tsx   # Pagina dedicada da +Milionaria (com Trevos)
│   ├── DuplaSena.tsx        # Pagina dedicada da Dupla Sena (1o e 2o Sorteios)
│   ├── DiaDeSorte.tsx       # Pagina dedicada do Dia de Sorte (com Mes da Sorte)
│   ├── Timemania.tsx        # Pagina dedicada da Timemania (com Time do Coracao)
│   ├── SuperSete.tsx        # Pagina dedicada do Super Sete (7 Colunas de 0 a 9)
│   ├── Federal.tsx          # Pagina dedicada da Loteria Federal (Bilhetes de 5 digitos)
│   ├── PrivacyPolicy.tsx    # Politica de Privacidade detalhada (LGPD)
│   └── TermsOfUse.tsx       # Termos de Uso e declaracoes legais
├── services/                # Camada de servicos e integracoes com APIs
│   ├── analytics.ts         # Integracao com Google Analytics 4 e controle de consentimento
│   └── lotteryApi.ts        # Cliente de requisicoes HTTP com cache local e tratamento de erros
├── types/                   # Definicoes de tipos estaticos do TypeScript
│   └── lottery.ts           # Interfaces de loterias, dados da API, faixas de premios e palpites
└── utils/                   # Funcoes utilitarias e configuracoes
    ├── drawer.ts            # Algoritmos de geracao aleatoria e conferencia de acertos
    └── lotteriesConfig.ts   # Mapeamento visual, dias de sorteio e regras das 10 modalidades
```

---

## Modalidades de Loterias Suportadas

A plataforma cobre integralmente as 10 modalidades operadas pelas Loterias Caixa, adaptando regras de aposta, formatação e identidade visual para cada jogo:

| Modalidade | Dezenas / Regras | Faixas & Particularidades | Dias de Sorteio |
| :--- | :--- | :--- | :--- |
| **Mega-Sena** | Escolha de 6 a 20 números (1 a 60) | Sena, Quina e Quadra | Terças, Quintas e Sábados às 20h |
| **Lotofácil** | Escolha de 15 a 20 números (1 a 25) | 15, 14, 13, 12 e 11 acertos | Segunda a Sábado às 20h |
| **Quina** | Escolha de 5 a 15 números (1 a 80) | Quina, Quadra, Terno e Duque | Segunda a Sábado às 20h |
| **Lotomania** | Escolha de 50 números (1 a 100) | Faixas de 20 até 15 acertos ou 0 acertos | Segundas, Quartas e Sextas às 20h |
| **+Milionária** | 6 a 12 números (1 a 50) + 2 a 6 Trevos (1 a 6) | 10 faixas de premiação com trevos | Quartas e Sábados às 20h |
| **Dupla Sena** | 6 a 15 números (1 a 50) | 2 sorteios exclusivos no mesmo concurso | Terças, Quintas e Sábados às 20h |
| **Dia de Sorte** | 7 a 15 números (1 a 31) + Mês da Sorte | Premiação por acertos e Mês da Sorte correto | Terças, Quintas e Sábados às 20h |
| **Timemania** | 10 números (1 a 80) + Time do Coração | Premiação por acertos e Time do Coração correto | Terças, Quintas e Sábados às 20h |
| **Super Sete** | 7 colunas (0 a 9) com 7 a 21 marcações | Premiação de 7 a 3 colunas acertadas | Segundas, Quartas e Sextas às 20h |
| **Federal** | 5 bilhetes com números de 5 dígitos | 5 prêmios principais em cada extração | Quartas e Sábados a partir das 19h |

---

## Principais Funcionalidades

* **Consulta em Tempo Real**: Conexão com API pública retornando números sorteados, data do concurso, cidade de apuração, valor acumulado e estimativa para o próximo prêmio.
* **Destaque do Maior Acumulado**: Algoritmo inteligente na Home que identifica e exibe com destaque o concurso com maior estimativa de prêmio vigente.
* **Filtros e Busca Dinâmica**: Filtragem instantânea das loterias por nome, além de categorias temáticas (*Todas*, *Mais Populares*, *Grandes Prêmios / Milionárias* e *Sorteios Diários*).
* **Gerador Estatístico de Palpites**: Gera volantes válidos respeitando as restrições de cada modalidade (incluindo trevos da +Milionária, times da Timemania, meses do Dia de Sorte e colunas do Super Sete).
* **Conferência Instantânea de Jogos**: Validação em um clique dos palpites gerados contra as dezenas sorteadas no último concurso oficial, exibindo quantidade de acertos e números coincidentes.
* **Tabelas Completas de Premiação**: Exibição detalhada de cada faixa de premiação, número de apostas ganhadoras e valor pago por cota.
* **Cache Resiliente no Navegador**: Estratégia de cache com TTL de 10 minutos no `localStorage`, reduzindo tráfego de rede e garantindo visualização rápida com fallback para os últimos dados conhecidos se houver instabilidade na API.
* **Tema Claro / Escuro (Dark Mode)**: Suporte a alternância de tema no cabeçalho com persistência em armazenamento local e prevenção contra flash de layout não estilizado (FOUC).
* **Privacidade e LGPD**: Banner de preferências de cookies, script condicional para inicialização do Google Analytics 4, modal informativo de portfólio e páginas completas de Termos de Uso e Política de Privacidade.

---

## Como Executar o Projeto Localmente

### Pré-requisitos

* **Node.js** (versão 20 LTS ou superior recomendada)
* **npm** (ou gerenciador equivalente como `pnpm` ou `yarn`)

### 1. Clonar o Repositório

```bash
git clone git@github.com:VicenteAlef/luck-sena-react-app-ts.git
cd luck-sena-react-app-ts
```

### 2. Instalar as Dependências

```bash
npm install
```

### 3. Executar o Projeto em Desenvolvimento

```bash
npm run dev
```

Acesse a aplicação no navegador em: `http://localhost:5173`

### 4. Gerar o Build de Produção

```bash
npm run build
```

Para inspecionar o pacote de produção compilado localmente:

```bash
npm run preview
```

### 5. Executar a Verificação Estática de Código (Lint)

```bash
npm run lint
```

---

## Estratégia de Branching (Git Flow)

* `main`: Código de produção estável e versão consolidada `v1.0.0` (espelho do ambiente publicado).
* `dev`: Branch de desenvolvimento contínuo, integração de novos módulos e validação de funcionalidades.

---

## Roadmap de Desenvolvimento

* **Fase 1 (Arquitetura, Design System & Setup)**: Configuração do Vite 7, TypeScript 5.9, Tailwind CSS v4, React Router 7, fontes personalizadas (*Carter One* & *Raleway*) e base responsiva. `[Concluída]`
* **Fase 2 (Integração com API & Camada de Cache)**: Serviço desacoplado `lotteryApi`, tipagem rigorosa dos retornos, implementação de cache local com TTL de 10 minutos e estratégia de fallback de contingência. `[Concluída]`
* **Fase 3 (Catálogo de Loterias & Páginas Dedicadas)**: Implementação das páginas completas para todas as 10 modalidades oficiais, cards interativos, destaque dinâmico do maior acumulado e filtros por categoria. `[Concluída]`
* **Fase 4 (Motor de Geração de Palpites & Conferência)**: Algoritmos de geração aleatória respeitando as particularidades de cada jogo e funcionalidade de conferência instantânea contra o último sorteio. `[Concluída]`
* **Fase 5 (Acessibilidade, Dark Mode & Conformidade LGPD)**: Implementação de Dark Mode persistente, modal informativo de portfólio, gestor de cookies com consentimento e rastreamento anônimo no GA4. `[Concluída]`
* **Fase 6 (Histórico de Concursos & Estatísticas Avançadas)**: Filtro por número de concurso anterior, ranking de dezenas mais e menos sorteadas e gráficos de probabilidade. `[Planejada]`
* **Fase 7 (Suporte Offline & Progressive Web App - PWA)**: Service Workers para funcionamento offline completo, instalação como aplicativo móvel/desktop e notificações push de novos sorteios. `[Planejada]`

---

## Isenção de Responsabilidade

O **LuckSena** é uma plataforma independente desenvolvida para fins de estudo técnico, portfólio e consulta informativa. O projeto não possui vínculo governamental com a Caixa Econômica Federal e **não comercializa, não intermedia e não realiza nenhum tipo de aposta financeira ou transação monetária**. Os dados apresentados são obtidos a partir de fontes e APIs públicas disponíveis na web.
