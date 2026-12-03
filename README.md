# TechStore — Projeto Final de Desenvolvimento Web

Este projeto transforma a hamburgueria T-Burguer em uma loja virtual fictícia
de eletrônicos. A interface, o catálogo, os formulários e a API foram
adaptados para o novo negócio; o fluxo permite consultar produtos, criar
pedidos, acompanhar o status e excluir pedidos.

## Tecnologias e escolhas

- **Vue 3 e Vue Router 4:** mantêm a base estudada em aula e organizam a loja
  em componentes e páginas.
- **Bootstrap 5 e Bootstrap Icons:** oferecem uma base responsiva para os
  formulários, alertas, ícones e estados de carregamento.
- **JSON Server 0.17:** fornece uma API REST simples para demonstrar operações
  de leitura e gravação sem exigir um backend próprio. Os dados ficam em
  `banco_mock/db.json`.
- **Serviço HTTP centralizado:** `src/services/api.js` concentra a URL e os
  métodos GET, POST, PATCH e DELETE. A URL muda por ambiente usando
  `VUE_APP_API_URL`.
- **Vercel e Render:** a Vercel hospeda o frontend estático; o Render pode
  manter o processo Node.js da API mock em execução. O arquivo `render.yaml`
  configura esse serviço.

## Funcionalidades

- Identidade visual TechStore, com tema azul-marinho, azul e ciano, banner,
  imagens de eletrônicos e layout responsivo.
- Catálogo pesquisável por nome, categoria ou descrição.
- Seção e selo visual destacados para os produtos de oferta limitada.
- Formulário de compra com nome, e-mail e quantidade obrigatórios, validação
  dos dados e cálculo do total.
- Indicadores de carregamento nas consultas e operações HTTP.
- Alertas reutilizáveis de sucesso, erro, aviso e informação.
- Criação do pedido com redirecionamento para a lista e aviso de confirmação.
- Lista de pedidos com atualização do status e exclusão, ambas notificadas.

## Executar localmente

Requisitos: Node.js e npm.

```bash
npm install
```

Inicie a API mock em um terminal:

```bash
npm run bancojson
```

A API ficará disponível em `http://localhost:3000`. Em outro terminal:

```bash
npm run serve
```

Abra o endereço apresentado pelo Vue CLI (normalmente
`http://localhost:8080`). Para usar uma API hospedada, crie `.env.local` com:

```env
VUE_APP_API_URL=https://sua-api.onrender.com
```

Reinicie o servidor de desenvolvimento depois de alterar a variável.

## API mock

O arquivo `banco_mock/db.json` contém categorias, produtos, pedidos e status.
O endpoint de cada coleção é disponibilizado pelo JSON Server:

| Método | Endpoint | Finalidade |
| --- | --- | --- |
| GET | `/products` | Consultar produtos |
| GET | `/products/:id` | Consultar um produto |
| GET | `/categories` | Consultar categorias |
| GET | `/orders` | Consultar pedidos |
| POST | `/orders` | Criar pedido |
| PATCH | `/orders/:id` | Atualizar status do pedido |
| DELETE | `/orders/:id` | Excluir pedido |

## Publicação

As configurações de publicação estão preparadas, mas exigem que o projeto seja
enviado a um repositório Git e conectado às contas de hospedagem do autor.
Nenhum endereço público pode ser informado até que esses deploys sejam
realizados.

### Frontend na Vercel

1. Envie a pasta deste projeto a um repositório GitHub.
2. Importe o repositório na Vercel. Se o repositório contiver outros projetos,
   defina o diretório raiz como `Professor/Projeto Final/tburguer`.
3. Use `npm run build` como comando de build e `dist` como diretório de saída.
4. Configure `VUE_APP_API_URL` com a URL pública da API publicada no Render.
5. Publique o site. `vercel.json` encaminha as rotas do Vue Router para
   `index.html`.

### API JSON Server no Render

1. Conecte o mesmo repositório ao Render e crie um Web Service usando o arquivo
   `render.yaml` (ou configure o diretório raiz para esta pasta).
2. O serviço usa `npm install` no build e `npm run api:prod` para iniciar o
   JSON Server na porta fornecida pelo Render.
3. Copie a URL pública da API para a variável `VUE_APP_API_URL` na Vercel e
   publique o frontend novamente.

O JSON Server é um mock acadêmico, não um backend de produção. Em planos
gratuitos, consulte as condições de persistência e suspensão do serviço; os
dados podem ser reiniciados e pedidos armazenados não devem ser considerados
permanentes.

## Links publicados

- **Site Vercel:** pendente de publicação.
- **API JSON Server:** pendente de publicação.

## Próximos passos — desafio de backend

O JSON Server foi mantido para cumprir a etapa de API mock. Como evolução,
pode-se substituí-lo por uma API própria com banco de dados persistente,
validação de pedidos, controle de estoque e autenticação.

> Produtos, preços, estoque e imagens são dados fictícios usados para fins
> acadêmicos.
