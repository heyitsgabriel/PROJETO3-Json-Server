# Projeto Individual — Módulo 3: JSON Server

Fake API REST criada com **JSON Server** como terceiro projeto individual do programa **Programadores Cariocas** (Prefeitura do Rio de Janeiro, Senac e Resilia). A API simula o backend de um restaurante, com clientes, chefes de cozinha, funcionários e menu.

## Funcionalidades (recursos da API)

- [Clientes](https://restaurantebiel.onrender.com/clientes)
- [Chefes de cozinha](https://restaurantebiel.onrender.com/chefes)
- [Funcionários](https://restaurantebiel.onrender.com/funcionarios)
- [Menu](https://restaurantebiel.onrender.com/menu)

## Demonstração

https://restaurantebiel.onrender.com/

## Como executar localmente

Pré-requisito: [Node.js](https://nodejs.org) instalado.

```bash
# Clone o repositório
git clone https://github.com/heyitsgabriel/PROJETO3-Json-Server.git

# Acesse a pasta do projeto
cd PROJETO3-Json-Server

# Instale as dependências
npm install

# Inicie a API (json-server na porta 3000)
npm start
```

E pronto. Happy Coding!

## Rotas personalizadas

Rotas utilizadas para manipulação das informações:

| Método | Caminho | Exemplo |
| :---------- | :--------- | :---------------------------------- |
| `GET` (ver todos) | `/"nome do caminho"/` | `/funcionarios` |
| `GET` | `/"nome do caminho"/get/:id` | `/chefes/2` |
| `POST` | `/"nome do caminho"/create` | `/clientes/` (cria uma id nova automaticamente) |
| `PUT` | `/"nome do caminho"/update/:id` | `/menu/` (altera o conteúdo da id escolhida) |
| `DELETE` | `/"nome do caminho"/delete/:id` | `/clientes/delete/"id que você quer deletar"` |

### Nomes dos caminhos

- Funcionários
- Clientes
- Chefes
- Menu

## Tecnologias

- Node.js
- JSON Server

## Referências

- [Digital Ocean](https://www.digitalocean.com/community/tutorials/json-server)
- [Dev.To](https://dev.to/youssefzidan/deploying-fake-back-end-server-database-using-json-server-github-and-render-4dbj)
- [Render](https://dashboard.render.com/)
- [NPM — json-server](https://www.npmjs.com/package/json-server)

## Autor

Gabriel da Silva Rocha — [GitHub](https://github.com/heyitsgabriel) · [LinkedIn](https://www.linkedin.com/in/gabriel-dev-junior/)
