# API REST com Flask e Flask-SQLAlchemy

## Descrição

Este projeto consiste no desenvolvimento de uma API REST utilizando o framework Flask em conjunto com o Flask-SQLAlchemy. A aplicação permite o gerenciamento de produtos de uma papelaria, realizando operações de criação, leitura, atualização e remoção de dados (CRUD).

Além disso, o sistema também possui rotas para renderização de páginas HTML.

---

## Tecnologias utilizadas

* Python
* Flask
* Flask-SQLAlchemy
* SQLite

---

## Funcionalidades

A API permite:

* Listar todos os produtos
* Buscar um produto por ID
* Criar um novo produto
* Atualizar um produto existente
* Deletar um produto

---

## Estrutura do banco de dados

A tabela `Produto` possui os seguintes campos:

* `id` (inteiro, chave primária)
* `nome` (texto)
* `quantidade` (inteiro)
* `preco` (float)

---

## Como executar o projeto

### 1. Clonar o repositório

```bash
git clone <link-do-repositorio>
cd <nome-da-pasta>
```

### 2. Criar ambiente virtual

```bash
python -m venv venv
```

### 3. Ativar o ambiente virtual

No Windows:

```bash
venv\Scripts\activate
```

---

### 4. Instalar as dependências

```bash
pip install flask
pip install flask-sqlalchemy
```

---

### 5. Executar a aplicação

```bash
python app.py
```

---

### 6. Acessar no navegador

* API:

```
http://127.0.0.1:5000/produtos
```

* Páginas:

```
http://127.0.0.1:5000/
```

---

## Rotas da API

### GET /produtos

Retorna todos os produtos.

---

### GET /produtos/<id>

Retorna um produto específico.

---

### POST /produtos

Cria um novo produto.

Exemplo de JSON:

```json
{
  "nome": "Caneta",
  "quantidade": 10,
  "preco": 2.5
}
```

---

### PUT /produtos/<id>

Atualiza um produto existente.

---

### DELETE /produtos/<id>

Remove um produto.

---

## Considerações finais

Neste projeto, foi realizado o desacoplamento da API em relação ao banco de dados utilizando o Flask-SQLAlchemy, substituindo o uso direto de SQL por um ORM. Isso torna o código mais organizado, legível e fácil de manter.

---
