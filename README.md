# 🚀 Desenvolvendo APIs e Aplicações Web com MongoDB

Projeto desenvolvido durante o curso **"Desenvolvendo APIs e Aplicações Web com MongoDB"** da [Alura](https://www.alura.com.br/), com o objetivo de aprender a integrar o banco de dados **MongoDB** a aplicações **Python Flask**, criando APIs e interfaces web dinâmicas.

---

## 🧩 **Descrição do Projeto**

Esta aplicação web permite **gerenciar produtos e vendas**, além de **realizar login, upload de arquivos e visualização de relatórios**.  
O projeto integra o backend em **Flask** com um banco de dados **MongoDB**, aplicando boas práticas de arquitetura e organização de código.

---

## ⚙️ **Tecnologias Utilizadas**

- 🐍 **Python 3**
- 🌶️ **Flask**
- 🍃 **MongoDB**
- 🐳 **Docker e Docker Compose**
- 🧪 **Pytest**
- 🧰 **Jinja2 (templates HTML)**

---

## 📁 **Estrutura do Projeto**

desenvolvendo APIs e aplicações web com MongoDB-ALURA/
│
├── app/
│ ├── init.py
│ ├── routes/
│ │ └── main.py
│ ├── models/
│ │ ├── product.py
│ │ ├── sale.py
│ │ └── user.py
│ ├── templates/
│ │ ├── base.html
│ │ ├── login.html
│ │ ├── products.html
│ │ ├── dashboard.html
│ │ └── add_product.html
│ └── utils.py
│
├── config.py
├── run.py
├── docker-compose.yml
├── .env
├── .gitignore
└── test/
└── test_utils.py

yaml
Copiar código

---

## 💡 **Principais Funcionalidades**

✅ Login e autenticação de usuários  
✅ Cadastro e listagem de produtos  
✅ Registro e upload de vendas  
✅ Painel de controle com dados dinâmicos  
✅ Integração total com o banco **MongoDB**  
✅ Ambiente configurado com **Docker Compose**

---

## 🧠 **Como Executar o Projeto**

### 🔹 1. Clone o repositório
```bash
git clone https://github.com/JvrCandido/desenvolvendo-APIs-MongoDB-ALURA.git
cd desenvolvendo-APIs-MongoDB-ALURA
🔹 2. Crie e configure o ambiente
Crie um arquivo .env com as variáveis:

env
Copiar código
MONGO_URI=mongodb://localhost:27017
FLASK_ENV=development
SECRET_KEY=sua_chave_secreta
🔹 3. Execute com Docker (recomendado)
bash
Copiar código
docker-compose up
🔹 4. Ou execute localmente
bash
Copiar código
pip install -r requirements.txt
python run.py
O servidor estará disponível em:
👉 http://localhost:5000

🧑‍💻 Autor
Desenvolvido por João Victor Rocha Cândido 👨‍💻
Atividade realizada durante o curso Alura – Desenvolvendo APIs e Aplicações Web com MongoDB.
