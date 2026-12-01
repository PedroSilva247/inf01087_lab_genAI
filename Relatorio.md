# inf01087_lab_genAI
## Parte 1
Ferramenta utilizada (versão): Gemini (4 Hydrogen)

Data de uso: 01/12/2026

Versão Paga

Link: <https://share.gemini.google/Lvh8MQn5Lj60>
## Parte 2
### Prompt simples
Na primeira resposta o Gemini fez uma explicação mais genérica, abordadno termos mais utilizados no assunto e fazendo uma analogia ao assunto do dia a dia, a fim de facilitar a compreensão de um conceito técnico.
### Prompt elaborado
Já na segunda resposta, como o público alvo já estava definido, o Gemini focou em explicar mais detalhadamente cada processo e o fluxo de informações. Além disso, explicou termos mais complexos e aprofundados do assunto.

## Parte 3
### Prompt simples utilizado
Gere um código de uma pequena API.
### Código gerado 1
```javascript
const express = require('express');
const cors = require('cors');

const app = express();
const PORT = 3000;

// 1. Middlewares globais (Camada de Entrada)
app.use(cors()); // Libera requisições de origens diferentes (seu Front End)
app.use(express.json()); // Faz o parsing automático do corpo JSON para req.body

// Simulação de banco de dados em memória
let tarefas = [
  { id: 1, titulo: 'Estruturar rotas da API', concluida: true, segredoInterno: 'hash_123' },
  { id: 2, titulo: 'Integrar com o Front End', concluida: false, segredoInterno: 'hash_456' }
];
let proximoId = 3;

// Função auxiliar (DTO) para filtrar dados internos antes de enviar ao cliente
const toDTO = (tarefa) => ({
  id: tarefa.id,
  titulo: tarefa.titulo,
  concluida: tarefa.concluida
});

// 2. Rotas e Controladores

// [GET] Listar todas as tarefas
app.get('/api/tarefas', (req, res) => {
  const resposta = tarefas.map(toDTO);
  return res.status(200).json(resposta);
});

// [POST] Criar uma nova tarefa
app.post('/api/tarefas', (req, res) => {
  const { titulo } = req.body;

  // Validação de entrada
  if (!titulo || typeof titulo !== 'string' || titulo.trim() === '') {
    return res.status(400).json({ erro: 'O campo "titulo" é obrigatório.' });
  }

  const novaTarefa = {
    id: proximoId++,
    titulo: titulo.trim(),
    concluida: false,
    segredoInterno: 'hash_gerado_no_servidor'
  };

  tarefas.push(novaTarefa);

  // Retorna 201 (Created) com o objeto sanitizado pelo DTO
  return res.status(201).json(toDTO(novaTarefa));
});

// [PATCH] Alternar o status de conclusão de uma tarefa
app.patch('/api/tarefas/:id', (req, res) => {
  const id = Number(req.params.id);
  const tarefa = tarefas.find((t) => t.id === id);

  if (!tarefa) {
    return res.status(404).json({ erro: 'Tarefa não encontrada.' });
  }

  tarefa.concluida = !tarefa.concluida;
  return res.status(200).json(toDTO(tarefa));
});

// [DELETE] Remover uma tarefa
app.delete('/api/tarefas/:id', (req, res) => {
  const id = Number(req.params.id);
  const indice = tarefas.findIndex((t) => t.id === id);

  if (indice === -1) {
    return res.status(404).json({ erro: 'Tarefa não encontrada.' });
  }

  tarefas.splice(indice, 1);
  // 204 (No Content) indica sucesso sem corpo de resposta
  return res.status(204).send();
});

// 3. Inicialização do Servidor
app.listen(PORT, () => {
  console.log(`Servidor rodando em http://localhost:${PORT}`);
});
```

### Explicação do código
O Gemini criou uma pequena API RESTful de uma ToDoList utilizando Node.js com Express. Criou rotas básicas como GET, POST, PATCH e DELETE. Fez verificações básicas de erros. Não implementou nenhum tipo de autenticação de usuário. Sobre segurança, o Gemini optou por criar um DTO, para evitar que dados sensíveis sejam passados como resposta.

### Análise crítica
O código serviria bem para exemplificar o funcionamento de uma API, porém não teria utilidade no mercado visto que não possui segurança suficiente para ser publicado, além de ser simples demais.

### Prompt elaborado utilizado
Gere um código de uma pequena API em python, com sistema de authenticação de usuário e segurança. A API deve ser de um sistema de uma loja de roupas online. Deve haver tratamento de erro e o código deve ser gerado em somente um arquivo.

### Código gerado 2
```python
import os
from datetime import datetime, timedelta, timezone
from typing import Dict, List, Optional

import jwt
from fastapi import Depends, FastAPI, HTTPException, Request, status
from fastapi.exceptions import RequestValidationError
from fastapi.middleware.cors import CORSMiddleware
from fastapi.responses import JSONResponse
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from passlib.context import CryptContext
from pydantic import BaseModel, Field

# =====================================================================
# 1. CONFIGURAÇÕES DE SEGURANÇA E INICIALIZAÇÃO
# =====================================================================
SECRET_KEY = os.getenv("JWT_SECRET_KEY", "chave_super_secreta_trocar_em_producao_2026")
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 60

app = FastAPI(
    title="API Loja de Roupas Online",
    description="API RESTful segura com autenticação JWT e controle de estoque.",
    version="1.0.0",
)

# Configuração de CORS para integração segura com o Front End
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000", "http://localhost:5173"],
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["Authorization", "Content-Type"],
)

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/auth/login")


# =====================================================================
# 2. TRATAMENTO GLOBAL DE ERROS
# =====================================================================
class ErroNegocioException(Exception):
    def __init__(self, mensagem: str, status_code: int = 400):
        self.mensagem = mensagem
        self.status_code = status_code


@app.exception_handler(ErroNegocioException)
async def handle_erro_negocio(request: Request, exc: ErroNegocioException):
    return JSONResponse(
        status_code=exc.status_code,
        content={"erro": "Regra de Negócio", "detalhe": exc.mensagem},
    )


@app.exception_handler(RequestValidationError)
async def handle_validacao_pydantic(request: Request, exc: RequestValidationError):
    erros_formatados = [
        {"campo": " -> ".join(map(str, err["loc"])), "mensagem": err["msg"]}
        for err in exc.errors()
    ]
    return JSONResponse(
        status_code=status.HTTP_422_UNPROCESSABLE_ENTITY,
        content={"erro": "Dados de entrada inválidos", "detalhes": erros_formatados},
    )


@app.exception_handler(Exception)
async def handle_erro_inesperado(request: Request, exc: Exception):
    # Em produção, logar `exc` internamente sem expor detalhes técnicos ao cliente
    return JSONResponse(
        status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
        content={"erro": "Erro interno no servidor", "detalhe": "Tente novamente mais tarde."},
    )


# =====================================================================
# 3. MODELOS E CONTRATOS (DTOs via Pydantic)
# =====================================================================
class UsuarioCreate(BaseModel):
    nome: str = Field(..., min_length=2, max_length=80)
    email: str = Field(..., pattern=r"^[\w\.-]+@[\w\.-]+\.\w+$")
    senha: str = Field(..., min_length=8, description="Mínimo de 8 caracteres")


class UsuarioDTO(BaseModel):
    id: int
    nome: str
    email: str
    role: str


class TokenResponse(BaseModel):
    access_token: str
    token_type: str


class ProdutoCreate(BaseModel):
    nome: str = Field(..., min_length=2, max_length=100)
    categoria: str = Field(..., examples=["Camisetas", "Calças", "Jaquetas"])
    tamanho: str = Field(..., pattern=r"^(PP|P|M|G|GG)$")
    preco: float = Field(..., gt=0)
    estoque: int = Field(..., ge=0)


class ProdutoDTO(ProdutoCreate):
    id: int


class ItemPedido(BaseModel):
    produto_id: int
    quantidade: int = Field(..., gt=0)


class PedidoCreate(BaseModel):
    itens: List[ItemPedido] = Field(..., min_length=1)


# =====================================================================
# 4. SIMULAÇÃO DE BANCO DE DADOS EM MEMÓRIA
# =====================================================================
def gerar_hash_senha(senha: str) -> str:
    return pwd_context.hash(senha)


usuarios_db: Dict[str, dict] = {
    "admin@loja.com": {
        "id": 1,
        "nome": "Administrador",
        "email": "admin@loja.com",
        "senha_hash": gerar_hash_senha("Admin@123"),
        "role": "admin",
    }
}

produtos_db: Dict[int, dict] = {
    1: {
        "id": 1,
        "nome": "Camiseta Básica Algodão",
        "categoria": "Camisetas",
        "tamanho": "M",
        "preco": 79.90,
        "estoque": 15,
    },
    2: {
        "id": 2,
        "nome": "Jaqueta Jeans Oversized",
        "categoria": "Jaquetas",
        "tamanho": "G",
        "preco": 249.90,
        "estoque": 5,
    },
}

pedidos_db: List[dict] = []
contadores = {"usuario": 2, "produto": 3, "pedido": 1}


# =====================================================================
# 5. SERVIÇOS DE AUTENTICAÇÃO E DEPENDÊNCIAS DE SEGURANÇA
# =====================================================================
def verificar_senha(senha_plana: str, senha_hash: str) -> bool:
    return pwd_context.verify(senha_plana, senha_hash)


def criar_access_token(dados: dict) -> str:
    payload = dados.copy()
    expiracao = datetime.now(timezone.utc) + timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
    payload.update({"exp": expiracao})
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)


def get_usuario_atual(token: str = Depends(oauth2_scheme)) -> dict:
    credenciais_invalidas = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Token inválido ou expirado.",
        headers={"WWW-Authenticate": "Bearer"},
    )
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        email: Optional[str] = payload.get("sub")
        if email is None or email not in usuarios_db:
            raise credenciais_invalidas
        return usuarios_db[email]
    except jwt.PyJWTError:
        raise credenciais_invalidas


def exigir_admin(usuario: dict = Depends(get_usuario_atual)) -> dict:
    if usuario["role"] != "admin":
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Acesso negado: privilégios de administrador necessários.",
        )
    return usuario


# =====================================================================
# 6. ROTAS DA API (ENDPOINTS)
# =====================================================================

# --- Autenticação ---
@app.post("/auth/registrar", response_model=UsuarioDTO, status_code=status.HTTP_201_CREATED, tags=["Autenticação"])
def registrar_usuario(dados: UsuarioCreate):
    if dados.email in usuarios_db:
        raise ErroNegocioException("E-mail já cadastrado no sistema.", status.HTTP_409_CONFLICT)

    novo_usuario = {
        "id": contadores["usuario"],
        "nome": dados.nome,
        "email": dados.email,
        "senha_hash": gerar_hash_senha(dados.senha),
        "role": "cliente",
    }
    usuarios_db[dados.email] = novo_usuario
    contadores["usuario"] += 1
    return novo_usuario


@app.post("/auth/login", response_model=TokenResponse, tags=["Autenticação"])
def login(form_data: OAuth2PasswordRequestForm = Depends()):
    usuario = usuarios_db.get(form_data.username)
    if not usuario or not verificar_senha(form_data.password, usuario["senha_hash"]):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="E-mail ou senha incorretos.",
            headers={"WWW-Authenticate": "Bearer"},
        )

    token = criar_access_token({"sub": usuario["email"], "role": usuario["role"]})
    return {"access_token": token, "token_type": "bearer"}


# --- Catálogo de Produtos ---
@app.get("/produtos", response_model=List[ProdutoDTO], tags=["Produtos"])
def listar_produtos(categoria: Optional[str] = None, tamanho: Optional[str] = None):
    resultado = list(produtos_db.values())
    if categoria:
        resultado = [p for p in resultado if p["categoria"].lower() == categoria.lower()]
    if tamanho:
        resultado = [p for p in resultado if p["tamanho"].upper() == tamanho.upper()]
    return resultado


@app.post("/produtos", response_model=ProdutoDTO, status_code=status.HTTP_201_CREATED, tags=["Produtos"])
def cadastrar_produto(produto: ProdutoCreate, _: dict = Depends(exigir_admin)):
    novo_id = contadores["produto"]
    novo_produto = {"id": novo_id, **produto.model_dump()}
    produtos_db[novo_id] = novo_produto
    contadores["produto"] += 1
    return novo_produto


# --- Pedidos / Checkout (Requer Usuário Autenticado) ---
@app.post("/pedidos", status_code=status.HTTP_201_CREATED, tags=["Pedidos"])
def criar_pedido(pedido: PedidoCreate, usuario: dict = Depends(get_usuario_atual)):
    valor_total = 0.0
    itens_processados = []

    # 1ª passada: valida existência e disponibilidade de estoque de todos os itens
    for item in pedido.itens:
        produto = produtos_db.get(item.produto_id)
        if not produto:
            raise ErroNegocioException(f"Produto ID {item.produto_id} não encontrado.", status.HTTP_404_NOT_FOUND)
        if produto["estoque"] < item.quantidade:
            raise ErroNegocioException(
                f"Estoque insuficiente para '{produto['nome']}'. Disponível: {produto['estoque']}."
            )

    # 2ª passada: debita estoque de forma atômica e calcula total
    for item in pedido.itens:
        produto = produtos_db[item.produto_id]
        produto["estoque"] -= item.quantidade
        subtotal = round(produto["preco"] * item.quantidade, 2)
        valor_total = round(valor_total + subtotal, 2)
        itens_processados.append({
            "produto_id": produto["id"],
            "nome": produto["nome"],
            "tamanho": produto["tamanho"],
            "quantidade": item.quantidade,
            "subtotal": subtotal,
        })

    novo_pedido = {
        "id": contadores["pedido"],
        "cliente_email": usuario["email"],
        "data": datetime.now(timezone.utc).isoformat(),
        "itens": itens_processados,
        "valor_total": valor_total,
    }
    pedidos_db.append(novo_pedido)
    contadores["pedido"] += 1
    return novo_pedido


@app.get("/pedidos/meus", tags=["Pedidos"])
def listar_meus_pedidos(usuario: dict = Depends(get_usuario_atual)):
    return [p for p in pedidos_db if p["cliente_email"] == usuario["email"]]
```

### Comparação das respostas

1. No segundo prompt, o Gemini desenvolveu um código muito mais robusto, com rotas de autenticação e tratamento de erros mais elaborado. Por outro lado, para uma pessoa que está aprendendo, o código pode ser complexo demais, dificultando o aprendizado. Para atenuar isso, o Gemini opta por fazer comentários em meio ao código, explicando cada parte dele.
2. Sim, o assistente foi fiel ao comando, visto que desenvolveu uma API funcional e com os requisitos citados.
3. Compreendi grande parte do código, apesar de nunca ter programado em python, no entanto, eu já possuia uma base em desenvolvimento backend com Java, então, imagino que para um iniciante, o código complexo demais.
4. Logo abaixo dos códigos, o Gemini ensinou como rodá-los e vê-los funcionando. Como necessita de instalação de pacotes, optei por não testalos no momento. Então, apenas li o código e assumi que rodaria.