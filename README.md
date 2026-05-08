# 🎙️ Podcast Manager API

Uma API REST simples desenvolvida com Node.js + TypeScript para gerenciamento e listagem de podcasts.

O projeto foi criado com foco em aprendizado de:

* Node.js puro
* Criação de APIs sem frameworks
* TypeScript
* Rotas HTTP
* Manipulação de JSON
* Estruturação backend

---

# 🚀 Tecnologias Utilizadas

* Node.js
* TypeScript
* TSX
* TSUP
* HTTP nativo do Node.js

---

# 📁 Estrutura do Projeto

```bash
src/
 ├── app.ts
 ├── server.ts
 ├── controllers/
 ├── models/
 ├── repositories/
 ├── routes/
 ├── services/
 └── utils/
```

---

# ⚙️ Funcionalidades

## ✅ Listar podcasts

Retorna todos os podcasts cadastrados.

### Endpoint

```http
GET /api/list
```

### Exemplo de resposta

```json
[
  {
    "podcastName": "flow",
    "episode": "CBUM - Flow #319",
    "videoId": "pQSuQmUfS30",
    "categories": [
      "saúde",
      "esporte",
      "bodybuilder"
    ]
  }
]
```

---

## ✅ Filtrar podcasts

Permite buscar podcasts pelo nome.

### Endpoint

```http
GET /api/podcasts?p=flow
```

### Exemplo

```http
http://localhost:3333/api/podcasts?p=flow
```

---

# ▶️ Como Executar o Projeto

## 1. Clone o repositório

```bash
git clone https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git
```

---

## 2. Entre na pasta do projeto

```bash
cd NOME-DO-REPOSITORIO
```

---

## 3. Instale as dependências

```bash
npm install
```

---

## 4. Execute o projeto

```bash
npm run start:dev
```

---

# 🌐 Porta padrão

O servidor roda em:

```bash
http://localhost:3333
```

---

# 📌 Rotas disponíveis

| Método | Rota                 | Descrição               |
| ------ | -------------------- | ----------------------- |
| GET    | /api/list            | Lista todos os podcasts |
| GET    | /api/podcasts?p=flow | Filtra podcasts         |

---

# 🧪 Testando a API

Você pode testar usando:

* Navegador
* Postman
* Insomnia

## Recomendado

* Insomnia
* Postman

---

# 📦 Scripts Disponíveis

## Rodar em desenvolvimento

```bash
npm run start:dev
```

## Rodar com watch

```bash
npm run start:watch
```

## Gerar build

```bash
npm run build
```

## Rodar versão compilada

```bash
npm run start:dist
```

---

# 🔧 Melhorias Futuras

O projeto ainda é simples e pode evoluir bastante.

Melhorias possíveis:

* Integração com banco de dados
* Autenticação JWT
* Swagger/OpenAPI
* Testes automatizados
* Docker
* Deploy em nuvem
* Frontend React
* CRUD completo
* Validação robusta
* Logs profissionais

---

# 📚 Objetivo do Projeto

Esse projeto foi desenvolvido com foco em aprendizado backend utilizando Node.js sem frameworks como Express.

O objetivo é entender:

* funcionamento do protocolo HTTP
* criação manual de rotas
* organização backend
* estruturação de APIs REST
* TypeScript no backend

---

# ⚠️ Observações

Este projeto é educacional e não está pronto para produção.

Ainda faltam:

* segurança avançada
* autenticação
* rate limit
* tratamento global de erros
* banco de dados real
* testes automatizados

---

# 👨‍💻 Autor

Projeto desenvolvido para fins de estudo e prática com Node.js + TypeScript.
