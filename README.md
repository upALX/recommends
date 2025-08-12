# API de Recomendação de Produtos

Este projeto é uma API criada com FastAPI para recomendação de produtos baseada no histórico de compras de usuários e preferências como categorias e tags.

## features

<!-- - **Criação de usuários**: Cadastro de novos usuários.
- **Cadastro de produtos**: Cadastro de produtos com nome, categoria e tags.
- **Histórico de compras**: Adicionar produtos ao histórico de compras de um usuário.
- **Recomendações de produtos**: Recomendação de produtos com base no histórico de compras e preferências do usuário. -->

## Tech stack

- **Python 3.9+**
- **FastAPI**
- **Pydantic**
- **Uvicorn**
- **Pytest** 

## How it works?

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/uranolais/boas-praticas-python-curso01.git
   cd recomendacao-produtos
   ```

2. **Crie um ambiente virtual:**
   ```bash
   python -m venv venv
   ```

3. **Ative o ambiente virtual:**
   - No Windows:
     ```bash
     venv\Scripts\activate
     ```
   - No macOS/Linux:
     ```bash
     source venv/bin/activate
     ```

4. **Instale as dependências:**
   ```bash
   pip install -r requirements.txt
   ```

5. **Execute o servidor:**
   ```bash
   uvicorn app.main:app --reload
   ```

6. **Acesse a documentação interativa da API:**
   Abra o navegador e acesse `http://127.0.0.1:8000/docs` para visualizar e testar as rotas da API.

## Tests 

```bash
pytest tests/
```

<!-- MELHORAR README -->
