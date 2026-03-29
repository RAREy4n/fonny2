# 🔥 Guia de Configuração do Firebase — Foony

## Por que Firebase?

- ✅ **Gratuito** no plano Spark (suficiente para o Foony)
- ✅ **Sem servidor** — funciona direto no navegador
- ✅ **NoSQL** (Firestore) — dados em formato JSON, perfeito para perfis de crianças
- ✅ Sem instalação de nada — usa CDN

---

## Passo 1 — Criar conta e projeto

1. Acesse [console.firebase.google.com](https://console.firebase.google.com)
2. Faça login com sua conta Google
3. Clique em **"Criar um projeto"**
4. Digite o nome: `foony` (ou qualquer nome)
5. Desmarque o Google Analytics (opcional) → **Criar projeto**

---

## Passo 2 — Ativar o Firestore

1. No painel do projeto, clique em **"Firestore Database"** (menu lateral)
2. Clique em **"Criar banco de dados"**
3. Escolha **"Iniciar em modo de teste"** *(permite leitura/escrita por 30 dias — depois configure as regras abaixo)*
4. Escolha a localização mais próxima (ex: `us-east1` ou `southamerica-east1`)
5. Clique em **"Ativar"**

---

## Passo 3 — Obter as credenciais do app

1. No painel do projeto, clique no ícone **`</>`** (Web)
2. Digite um apelido: `foony-web`
3. **Não** marque Firebase Hosting
4. Clique em **"Registrar app"**
5. Você verá um bloco de configuração assim:

```js
const firebaseConfig = {
  apiKey: "AIzaSy...",
  authDomain: "foony-abc.firebaseapp.com",
  projectId: "foony-abc",
  storageBucket: "foony-abc.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123"
};
```

6. **Copie esses valores** e cole em `js/foony-config.js`:

```js
const FOONY_FIREBASE_CONFIG = {
  apiKey:            "AIzaSy...",           // ← cole aqui
  authDomain:        "foony-abc.firebaseapp.com",
  projectId:         "foony-abc",
  storageBucket:     "foony-abc.appspot.com",
  messagingSenderId: "123456789",
  appId:             "1:123456789:web:abc123"
};
```

---

## Passo 4 — Configurar as regras de segurança

1. No painel do Firestore, clique na aba **"Regras"**
2. Substitua o conteúdo pelas regras abaixo e publique:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /jogadores/{docId} {
      allow read, write: if true;
    }
  }
}
```

> ⚠️ Essas regras são abertas (qualquer um pode ler/escrever). Para um app público, considere restringir mais. Para uso local e escolar, é seguro.

---

## Passo 5 — Testar

1. Abra `login.html` no navegador
2. Digite um nome de criança e clique em "Vamos jogar!"
3. No [painel do Firestore](https://console.firebase.google.com), vá em **Firestore Database → Dados**
4. Você deve ver uma coleção `jogadores` com um documento com o nome digitado ✅

---

## Estrutura dos dados no Firestore

Cada criança é um documento na coleção `jogadores`:

```
jogadores/
  └── maria/                       ← slug do nome (lowercase)
      ├── nome: "Maria"
      ├── criadoEm: "2024-..."
      ├── ultimoAcesso: "2024-..."
      └── progresso:
          ├── qual_o_animal: { completo: true, pontuacao: 100 }
          ├── abc: { completo: false, pontuacao: 0 }
          ├── montar_frase: { completo: false, pontuacao: 0 }
          └── jogo_memoria: { completo: false, pontuacao: 0 }
```

---

## ℹ️ Sem Firebase (modo offline)

Se as credenciais não estiverem preenchidas, o sistema **automaticamente** usa o `localStorage` do navegador como fallback. O jogo funciona normalmente, mas o progresso fica salvo apenas naquele computador/navegador.
