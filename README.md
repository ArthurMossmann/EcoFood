# 🌿 Despensa App — Guia de Instalação e Uso

## 📁 Estrutura de Pastas

Crie exatamente esta estrutura no seu computador:

```
despensa-app/
│
├── index.html          ← Tela de Login / Cadastro
├── home.html           ← Tela Inicial
├── despensa.html       ← Minha Despensa
├── receitas.html       ← Receitas Sugeridas
├── compras.html        ← Lista de Compras
├── doacao.html         ← Doação de Alimentos
├── configuracoes.html  ← Configurações
│
├── css/
│   └── style.css       ← Estilos globais do app
│
└── js/
    ├── db.js           ← Banco de dados (localStorage)
    └── scanner.js      ← Leitor de código de barras
```

---

## ⚙️ Como abrir no VS Code

1. Abra o **VS Code**
2. Vá em `File > Open Folder` e selecione a pasta `despensa-app`
3. Instale a extensão **Live Server** (procure na aba Extensions: `ritwickdey.LiveServer`)
4. Clique com o botão direito em `index.html` → **"Open with Live Server"**
5. O app abrirá no navegador em `http://127.0.0.1:5500`

> ⚠️ **Importante**: Abra sempre via Live Server, nunca clicando direto no arquivo `.html`.  
> O scanner de câmera requer HTTPS ou localhost para funcionar.

---

## 📱 Como testar no celular (modo mobile)

No Chrome/Edge:
1. Pressione `F12` para abrir DevTools
2. Clique no ícone de celular (Toggle Device Toolbar) ou pressione `Ctrl+Shift+M`
3. Selecione um dispositivo como **iPhone SE** ou **Samsung Galaxy S20**
4. Pronto! O app aparecerá como mobile.

### Para testar no celular físico:
1. Conecte o celular na mesma rede Wi-Fi do computador
2. Descubra o IP do computador (`ipconfig` no Windows ou `ifconfig` no Mac/Linux)
3. Acesse no celular: `http://SEU_IP:5500/index.html`

---

## 🗄️ Banco de Dados

O app usa **localStorage** do navegador — não precisa instalar nada!

- Os dados ficam salvos no próprio navegador
- Cada usuário tem seus dados separados
- Para limpar tudo: no DevTools → Application → Local Storage → Clear

### Dados criados automaticamente:
Ao fazer o primeiro login, o app cria dados de demonstração:
- 5 itens na despensa (com validades variadas)
- 6 itens na lista de compras

---

## 📷 Scanner de Código de Barras

O scanner usa a biblioteca **Quagga2** carregada via CDN.

**Para funcionar:**
- Precisa de acesso à câmera (o navegador vai pedir permissão)
- Funciona com códigos EAN-13 (padrão brasileiro), EAN-8, Code 128, UPC
- Após ler o código, tenta buscar o nome do produto na base Open Food Facts

**Se a câmera não abrir:**
- Verifique se está em `localhost` ou HTTPS
- Permita acesso à câmera quando o navegador perguntar
- No celular físico, use HTTPS

---

## 🔐 Login e Senhas

- As senhas são armazenadas em Base64 (codificação, não criptografia real)
- Para produção real, use um backend com bcrypt + JWT
- Para teste, crie uma conta com qualquer email/senha na tela de cadastro

---

## 🚀 Funcionalidades

| Tela           | O que faz |
|----------------|-----------|
| **Login**      | Cadastro e login com validação |
| **Home**       | Alertas de validade + receitas urgentes |
| **Despensa**   | CRUD completo de alimentos + scanner |
| **Receitas**   | Lista de receitas com ingredientes urgentes |
| **Compras**    | Lista de compras com categorias + IA badge |
| **Doação**     | Itens urgentes disponíveis para doação |
| **Config**     | Editar perfil, toggles, logout |

---

## 📦 Dependências externas (carregadas via CDN)

Não precisa instalar nada manualmente. O app carrega via internet:

```html
<!-- Scanner de código de barras -->
<script src="https://cdn.jsdelivr.net/npm/@ericblade/quagga2/dist/quagga.min.js"></script>

<!-- Fonte Google Nunito -->
<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800;900&display=swap">
```

---

## 🎨 Cores do Tema

| Variável CSS       | Valor     | Uso |
|--------------------|-----------|-----|
| `--purple-dark`    | `#3d0038` | Header / Hero |
| `--dark`           | `#1a1a1a` | Fundo geral |
| `--card`           | `#2a2a2a` | Cards escuros |
| `--green`          | `#2e7d32` | Botões primários |
| `--yellow`         | `#F5C842` | Avatar / bordas destaque |
| `--amber`          | `#E65100` | Tags urgentes |

---

Feito com 💚 para reduzir o desperdício de alimentos no Brasil.
