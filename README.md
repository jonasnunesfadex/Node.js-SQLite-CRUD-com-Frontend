Compreendo perfeitamente. Quando estamos em sala de aula, às vezes o excesso de ficheiros acaba confundindo os alunos. Para simplificar ao máximo e focar no que o vídeo propõe, vamos consolidar tudo em **apenas 2 ficheiros** dentro do VS Code.

Aqui está o roteiro "Copiar e Colar" para uma aula de sucesso:

---

### 🛠️ Preparação do Ambiente (No Terminal do VS Code)

Antes de criar os ficheiros, execute este comando para instalar tudo o que precisamos de uma vez:

```bash
npm init -y && npm install express sqlite sqlite3

```

**Importante:** Abra o `package.json` que foi criado e adicione a linha `"type": "module",` logo abaixo de `"main": "index.js",`.

---

### 📄 1. O Servidor e Banco de Dados (`app.js`)

Este ficheiro faz tudo: cria o banco, define as rotas de criar, ler e eliminar, e ainda serve o HTML.

```javascript
import express from 'express';
import sqlite3 from 'sqlite3';
import { open } from 'sqlite';

const app = express();
app.use(express.json());

// Configuração do Banco de Dados SQLite
const dbPromise = open({
  filename: './database.db',
  driver: sqlite3.Database
});

// Criar a tabela ao iniciar
const db = await dbPromise;
await db.run(`CREATE TABLE IF NOT EXISTS alunos (id INTEGER PRIMARY KEY AUTOINCREMENT, nome TEXT)`);

// ROTA 1: Buscar todos (Read)
app.get('/alunos', async (req, res) => {
  const alunos = await db.all('SELECT * FROM alunos');
  res.json(alunos);
});

// ROTA 2: Criar novo (Create)
app.post('/alunos', async (req, res) => {
  await db.run('INSERT INTO alunos (nome) VALUES (?)', [req.body.nome]);
  res.sendStatus(201);
});

// ROTA 3: Eliminar (Delete)
app.delete('/alunos/:id', async (req, res) => {
  await db.run('DELETE FROM alunos WHERE id = ?', [req.params.id]);
  res.sendStatus(200);
});

// Servir o HTML simples
app.get('/', (req, res) => {
  res.sendFile(process.cwd() + '/index.html');
});

app.listen(3000, () => console.log("🚀 Servidor em: http://localhost:3000"));

```

---

### 📄 2. A Interface Visual (`index.html`)

Tudo o que o aluno precisa para interagir com o banco de dados.

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Aula CRUD Node.js</title>
    <style>
        body { font-family: sans-serif; background: #121212; color: white; padding: 50px; text-align: center; }
        input { padding: 10px; border-radius: 5px; border: none; }
        button { padding: 10px; cursor: pointer; background: #00ff88; border: none; border-radius: 5px; font-weight: bold; }
        ul { list-style: none; padding: 0; margin-top: 20px; }
        li { background: #1e1e1e; margin: 5px; padding: 10px; border-radius: 5px; display: flex; justify-content: space-between; }
        .btn-del { background: #ff4444; color: white; padding: 5px; }
    </style>
</head>
<body>
    <h2>👨‍🏫 Cadastro de Alunos (CRUD)</h2>
    <input type="text" id="nomeAluno" placeholder="Nome do Aluno">
    <button onclick="adicionar()">Adicionar</button>

    <ul id="lista"></ul>

    <script>
        async function listar() {
            const res = await fetch('/alunos');
            const dados = await res.json();
            const lista = document.getElementById('lista');
            lista.innerHTML = dados.map(a => `
                <li>${a.nome} <button class="btn-del" onclick="remover(${a.id})">X</button></li>
            `).join('');
        }

        async function adicionar() {
            const nome = document.getElementById('nomeAluno').value;
            await fetch('/alunos', {
                method: 'POST',
                headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({ nome })
            });
            document.getElementById('nomeAluno').value = '';
            listar();
        }

        async function remover(id) {
            await fetch(`/alunos/${id}`, { method: 'DELETE' });
            listar();
        }

        listar(); // Inicia a lista ao abrir a página
    </script>
</body>
</html>

```

---

### ▶️ Como Executar na Aula

1. No terminal do VS Code, digite: `node app.js`
2. Abra o navegador em: `http://localhost:3000`
3. **Explicação rápida:**
* O `app.js` é o garçom (servidor).
* O `index.html` é o cliente pedindo a comida.
* O `database.db` é o armazém onde os dados ficam guardados.



Para que a sua aula seja dinâmica e os alunos compreendam o que está a acontecer "por baixo do capô", aqui está um roteiro de explicação dividido em 4 momentos chave.

Este guia foca na **lógica do fluxo de dados**, que é o conceito mais importante para estudantes de Informática.

---

## 👨‍🏫 Roteiro de Aula: Construindo um CRUD Real

### 1. Introdução: O que estamos a construir?

Explique que quase tudo na internet (Instagram, WhatsApp, Bancos) é um **CRUD**.

* **C**reate (Criar/Cadastrar)
* **R**ead (Ler/Listar)
* **U**pdate (Atualizar - *que veremos numa próxima aula*)
* **D**elete (Apagar/Remover)

### 2. A "Trindade" do Projeto

Mostre no quadro ou no projetor que o projeto funciona como uma conversa entre três entidades:

1. **O Cliente (Frontend):** O ficheiro `index.html`. É a cara do projeto, onde o utilizador clica.
2. **O Servidor (Backend):** O ficheiro `app.js`. É o cérebro que recebe os pedidos e decide o que fazer.
3. **O Banco de Dados:** O ficheiro `database.db`. É a memória de longo prazo.

### 3. Explicando o Código (Passo a Passo)

#### No `app.js` (O Cérebro):

* **As Rotas (`app.get`, `app.post`, `app.delete`):** Explique que cada uma é um "endereço" que o servidor monitoriza. Se alguém bater à porta do `DELETE`, o servidor sabe que deve apagar algo.
* **SQLite:** Destaque que não precisamos de um servidor de banco de dados complexo; o SQLite guarda tudo num único ficheiro, o que é perfeito para dispositivos móveis e projetos simples.

#### No `index.html` (A Interface):

* **A função `fetch()`:** Este é o ponto mais importante. Explique que o `fetch` é o "estafeta". Ele leva a informação do navegador até o servidor Node.js.
* **`listar()`:** Mostre que sempre que adicionamos ou removemos alguém, chamamos o `listar()` novamente para que a tela se atualize sozinha (conceito de Reatividade básica).

---

## 🔄 O Ciclo de Vida de um Clique (O "Caminho do Dado")

Para fixar o conteúdo, descreva o que acontece quando o aluno clica em **"Adicionar"**:

1. O JavaScript do navegador pega o nome digitado.
2. O `fetch` envia esse nome para o endereço `/alunos` no servidor.
3. O Servidor Node.js recebe o nome e diz ao SQLite: *"Guarda este nome na tabela alunos"*.
4. O SQLite escreve no ficheiro `database.db`.
5. O servidor responde "OK" (Status 201).
6. O navegador recebe o "OK" e redesenha a lista na tela.

---

## 🛠️ Atividade Sugerida para os Alunos

Para que eles pratiquem a alteração do código, peça que façam o seguinte:

1. **Mudança Visual:** No `<style>`, alterem a cor do botão "Adicionar" (atualmente `#00ff88`) para uma cor que eles prefiram.
2. **Alteração de Texto:** Mudem o texto do botão de remover de `X` para `Apagar`.
3. **Desafio de Lógica:** No `index.html`, adicionem um `if` na função `adicionar` para que ela não envie o nome se o campo estiver vazio (evitar cadastros em branco).

---

### 💡 Dica Pedagógica

Abra o **Inspecionar Elemento (F12)** do navegador na frente deles e vá ao separador **Network (Rede)**. Clique no botão de adicionar e mostre a "viagem" que o dado faz. Ver o ficheiro JSON a ser enviado e recebido é o que faz a "mágica" da programação tornar-se real para o aluno.
