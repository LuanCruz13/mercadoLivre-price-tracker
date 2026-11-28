# 🛒 Mercado Livre Price Tracker (Full-Stack Web Application)

🔗 **Demo:** https://mercado-livre-price-tracker-web.vercel.app/

Uma aplicação Full-Stack desenvolvida para rastreamento de preços e catálogos do Mercado Livre. O sistema permite que o usuário cole o link de um anúncio oficial, cadastre o produto e acompanhe um histórico de preços através de uma interface limpa e responsiva.

Este projeto foi estruturado em um padrão **Monorepo** (separando `/api` e `/web`), lidando desde a construção da UI até integrações complexas de backend (autenticação server-to-server, bypass de WAF e gestão de banco de dados).

## 🚀 Destaques Técnicos (Engineering Highlights)

A arquitetura do projeto foi pensada para resiliência e viabilidade em ambientes de nuvem:

### Front-end (Web)
*   **Interface Orientada ao Usuário:** Layout moderno, responsivo e focado na experiência do usuário (UX) para o cadastro e visualização imediata dos produtos rastreados.
*   **Comunicação Segura:** Consumo da API própria via requisições assíncronas com tratamento de erros (CORS devidamente configurado e variáveis de ambiente isoladas).
*   **Deploy Serverless:** Hospedado de forma autônoma na Vercel com CI/CD ativado.

### Back-end (API)
*   **Autenticação OAuth2 Autônoma:** O servidor gerencia de forma independente o `App Token` do Mercado Livre, identificando tokens expirados e fazendo o *refresh* automático (fluxo *Machine-to-Machine*).
*   **Fallback Strategy contra WAF:** Quando a API oficial do Mercado Livre bloqueia o acesso via 401/403 ou não retorna preço, o sistema aciona um mecanismo secundário que extrai título, preço e imagem das tags Open Graph e dos microdados do HTML público. O fallback também **detecta páginas anti-bot** (que respondem HTTP 200 se passando por sucesso) e retorna um erro honesto (503) em vez de dados falsos.
*   **Extração de IDs por Regex:** Aceita URLs variadas do Mercado Livre (catálogo `/p/MLB...`, `/up/MLBU...` e anúncios `MLB-123...`), limpa parâmetros de rastreamento e identifica se é produto de catálogo ou anúncio.
*   **Database Integration:** Modelagem e persistência do histórico de preços utilizando PostgreSQL e Prisma ORM.

## 🧠 Decisões de Arquitetura e Trade-offs

Durante o desenvolvimento, uma decisão técnica crucial foi tomada para balancear a Regra de Negócios (capturar descontos dinâmicos de Pix) com as restrições da Nuvem (Free Tier):

Para capturar subsídios condicionais de Pix gerados no Client-Side pelo Mercado Pago, seria necessário utilizar ferramentas de *Web Scraping* profundo, como **Puppeteer** ou **Playwright**. Essa abordagem foi **descartada** pelas restrições físicas de ambientes Serverless gratuitos:
*   **Build Size:** Limite de 50MB (O Chromium exige >150MB).
*   **Memória (RAM):** Limite de 512MB, sujeito a *Out of Memory (OOM)*.
*   **Timeouts:** A renderização completa excederia o limite de 10s.

**Solução Adotada:** O consumo focado na API REST via Axios e extração leve via DOM estático garante tempos de resposta na casa dos milissegundos, consumo mínimo de memória e viabilidade de deploy 100% gratuito.

## ⚠️ Status Atual e Desafios Técnicos (nov/2026)

Em novembro de 2026 o Mercado Livre endureceu o acesso aos dados de preço, e a coleta parou em produção. O diagnóstico:

1. **API oficial:** o app continua autenticado, mas o endpoint de produtos passou a omitir o preço (`buy_box_winner: null`) e os endpoints de itens e busca respondem 403 (`PolicyAgent`).
2. **Fallback de HTML:** a página pública passou a responder HTTP 200 com uma **página anti-bot** em vez do produto.
3. **Testes de hipótese:** um navegador real (Puppeteer + stealth) passa pelo desafio a partir de IP residencial, mas é bloqueado a partir de IP de datacenter (testado no GitHub Actions). Ou seja, nenhuma solução serverless **gratuita** contorna o bloqueio.

**Decisão: degradação controlada**, dentro da restrição de custo zero do projeto:
*   Produtos de catálogo continuam sendo cadastrados com os dados oficiais (nome, imagem e link), e o preço fica pendente ("R$ ---").
*   Bloqueios retornam **503** com uma mensagem clara, em vez de um 500 genérico.
*   A sincronização diária retorna **502** quando nenhum produto é atualizado e lista o motivo de cada falha. Antes, ela respondia "sucesso" mesmo quando tudo falhava.
*   O front-end exibe avisos e erros conhecidos ao usuário.

Alternativas avaliadas e descartadas: proxy residencial ou serviço de scraping (pagos) e navegador headless na Vercel (limites do serverless e IP de datacenter).

## 🛠️ Tecnologias Utilizadas

**Ecossistema Principal:** 
* 100% desenvolvido em **TypeScript** (End-to-End), garantindo segurança de tipos e previsibilidade entre o cliente e o servidor.

**Front-end (`/web`):**
*   React / Next.js (TypeScript)
*   Tailwind CSS (Estilização de componentes e layout)
*   Vercel (Deploy)

**Back-end (`/api`):**
*   TypeScript / Node.js
*   Prisma ORM
*   PostgreSQL (Neon)
*   Axios

## 💻 Como Rodar o Projeto Localmente

O projeto está dividido em duas pastas principais na raiz do repositório. Siga os passos abaixo:

### 1. Configurando a API (Back-end)
Navegue até a pasta da API:
```bash
cd api
npm install
```

Crie um arquivo `.env` em `/api` com:
```env
DATABASE_URL=         # PostgreSQL (ex.: Neon ou Docker local)
API_SECRET_KEY=       # chave exigida no header x-api-key
CRON_SECRET=          # segredo do cron da Vercel
MELI_CLIENT_ID=       # credenciais do app no DevCenter do Mercado Livre
MELI_CLIENT_SECRET=
FRONTEND_URL=http://localhost:3000
```

Aplique as migrations e suba a API (porta 3001):
```bash
npx prisma migrate dev
npm run dev
```

> Os tokens OAuth do Mercado Livre ficam na tabela `SystemConfig` (chave `ML_TOKENS`), para que o refresh persista entre execuções serverless. Para gerá-los, use `src/scripts/generateToken.js` com um `MELI_AUTH_CODE` obtido no fluxo de autorização.

### 2. Configurando o Front-end (Web)
```bash
cd web
npm install
```

Crie um `.env.local` em `/web`:
```env
NEXT_PUBLIC_API_URL=http://localhost:3001
NEXT_PUBLIC_API_SECRET_KEY=   # mesma API_SECRET_KEY da API
```

```bash
npm run dev
```
Acesse http://localhost:3000.

## 🔮 Melhorias Futuras
*   **Segurança:** a chave usada para cadastrar produtos (`NEXT_PUBLIC_API_SECRET_KEY`) fica exposta no navegador. O próximo passo é mover o cadastro para uma rota server-side do Next.js (ou adicionar autenticação de usuário) e manter a chave só no servidor.
*   **Coleta de preço:** um job agendado executado a partir de IP residencial (navegador real), alimentando a mesma API.
*   **Testes automatizados** e pipeline de CI.