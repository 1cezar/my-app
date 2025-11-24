
# 📘 Tutorial Incremental e Detalhado — TODO List com MockAPI (Expo + React Native + Expo Router)

Este tutorial mostra como criar, **passo a passo**, uma TODO List integrada a uma API falsa (MockAPI), usando **Expo Router**.  
A ideia é ir **construindo o código aos poucos**, explicando:

- **Onde** cada trecho de código deve ser colocado (arquivo e localização).
- **O que** cada função faz (requisições HTTP, estados, efeitos).
- **Como** a tela vai evoluindo, de algo simples até a versão final.

---

## 📍 Sumário

1. [Visão geral do que vamos construir](#1-visão-geral-do-que-vamos-construir)  
2. [Preparando o projeto Expo](#2-preparando-o-projeto-expo)  
3. [Criando a API falsa na MockAPI](#3-criando-a-api-falsa-na-mockapi)  
4. [Entendendo a estrutura do projeto com Expo Router](#4-entendendo-a-estrutura-do-projeto-com-expo-router)  
5. [Criando o cliente HTTP (`src/services/api.ts`)](#5-criando-o-cliente-http-srcservicesapits)  
   - 5.1 [Constantes de URL](#51-constantes-de-url)  
   - 5.2 [Função `listTodos` (GET)](#52-função-listtodos-get)  
   - 5.3 [Função `createTodo` (POST)](#53-função-createtodo-post)  
   - 5.4 [Função `deleteTodo` (DELETE)](#54-função-deletetodo-delete)  
6. [Construindo a tela principal aos poucos (`src/app/index.tsx`)](#6-construindo-a-tela-principal-aos-poucos-srcappindextsx)  
   - 6.1 [Tela mínima “Hello World”](#61-tela-mínima-hello-world)  
   - 6.2 [Adicionando estado para armazenar os TODOs](#62-adicionando-estado-para-armazenar-os-todos)  
   - 6.3 [Carregando TODOs da API com `useEffect`](#63-carregando-todos-da-api-com-useeffect)  
   - 6.4 [Adicionando campo de texto para nova tarefa](#64-adicionando-campo-de-texto-para-nova-tarefa)  
   - 6.5 [Criando a função de adicionar (POST)](#65-criando-a-função-de-adicionar-post)  
   - 6.6 [Listando as tarefas com `FlatList`](#66-listando-as-tarefas-com-flatlist)  
   - 6.7 [Removendo tarefas (DELETE)](#67-removendo-tarefas-delete)  
   - 6.8 [Tratando estados de carregamento e envio](#68-tratando-estados-de-carregamento-e-envio)  
   - 6.9 [Aplicando estilos finais](#69-aplicando-estilos-finais)  
7. [Código final completo](#7-código-final-completo)  
   - 7.1 [`src/services/api.ts`](#71-srcservicesapits)  
   - 7.2 [`src/app/index.tsx`](#72-srcappindextsx)  
8. [Resumo do fluxo de operações](#8-resumo-do-fluxo-de-operações)

---

## 1. Visão geral do que vamos construir

Vamos criar um app com este fluxo:

1. Ao abrir, a tela faz um **`GET /todos`** na MockAPI e carrega a lista de tarefas.
2. Quando o usuário digita um texto e clica em **Adicionar**, o app faz um **`POST /todos`** e insere a nova tarefa.
3. Quando o usuário clica em **Remover** em algum item, o app faz um **`DELETE /todos/:id`** e atualiza a lista.

Tudo isso será feito consumindo a MockAPI a partir do front-end em React Native.

---

## 2. Preparando o projeto Expo

No terminal:

```sh
npx create-expo-app todo-mockapi
cd todo-mockapi
npm install
```

Abrir o projeto em seu editor:

```sh
code .
```

Para testar futuramente:

```sh
npm start
```

---

## 3. Criando a API falsa na MockAPI

1. Acesse: <https://mockapi.io>  
2. Crie uma conta (Google ou e-mail).  
3. Crie um **novo projeto** (por exemplo: `todo-app`).  
4. Dentro do projeto, clique em **Create Resource** e preencha:
   - **Resource name:** `todos`
   - Campos:
     - `title` (string)
     - `done` (boolean)
5. Depois de criado o resource, copie a **Base URL** do projeto, algo como:

```txt
https://seu-subdominio.mockapi.io/api/v1
```

Vamos usar essa URL no arquivo `api.ts`.

---

## 4. Entendendo a estrutura do projeto com Expo Router

Quando usamos Expo Router com a estrutura padrão:

- A pasta `src/app` contém as **rotas**.
- O arquivo `src/app/index.tsx` representa a **tela inicial** do app (rota `/`).

É nessa tela que vamos montar nossa TODO List.

---

## 5. Criando o cliente HTTP (`src/services/api.ts`)

Vamos centralizar todas as chamadas HTTP para a MockAPI em um único arquivo de serviço.

### 🗂 Arquivo a criar

- Caminho: `src/services/api.ts`

Se a pasta `src/services` não existir, crie:

```txt
src/
 └── services/
       └── api.ts   ← vamos trabalhar neste arquivo
```

---

### 5.1 Constantes de URL

No arquivo `src/services/api.ts`, comece com:

```ts
// src/services/api.ts

// TROCAR pelo endereço Base URL da sua MockAPI
const BASE_URL = 'https://<seu-subdominio>.mockapi.io/api/v1';

// URL específica do recurso "todos"
const TODOS_URL = `${BASE_URL}/todos`;
```

**Descrição das operações:**

- `BASE_URL` é a parte “raiz” da API.
- `TODOS_URL` é a URL do endpoint de tarefas, que ficará algo como:
  `https://seu-subdominio.mockapi.io/api/v1/todos`.

---

### 5.2 Função `listTodos` (GET)

Logo abaixo das constantes, adicione:

```ts
export async function listTodos() {
  const res = await fetch(TODOS_URL);
  return res.json();
}
```

**O que essa função faz:**

- Usa `fetch` para fazer uma requisição **HTTP GET** na URL de `todos`.
- `await fetch(...)` espera a resposta do servidor.
- `res.json()` converte o corpo da resposta em JSON (lista de objetos).
- A função retorna uma *Promise* que resolve para a lista de TODOs.

---

### 5.3 Função `createTodo` (POST)

Adicione abaixo:

```ts
export async function createTodo(payload: { title: string; done?: boolean }) {
  const res = await fetch(TODOS_URL, {
    method: 'POST', // método HTTP para criar recurso
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(payload), // converte o objeto JS em JSON
  });

  return res.json();
}
```

**Descrição das operações:**

- `method: 'POST'` indica que queremos **criar** um novo recurso.
- `headers` define que estamos enviando JSON.
- `body` recebe `payload` convertido em string JSON.
- A MockAPI vai salvar esse objeto e devolver o registro criado, incluindo `id` gerado automaticamente.

---

### 5.4 Função `deleteTodo` (DELETE)

Por fim, adicione:

```ts
export async function deleteTodo(id: string) {
  const res = await fetch(`${TODOS_URL}/${id}`, {
    method: 'DELETE', // método HTTP para remover recurso
  });

  return res.json();
}
```

**Descrição das operações:**

- A URL é montada com `/${id}` (ex.: `.../todos/5`).
- O método HTTP `DELETE` indica remoção.
- A MockAPI apaga o registro correspondente àquele `id`.

---

## 6. Construindo a tela principal aos poucos (`src/app/index.tsx`)

Agora vamos trabalhar no arquivo:

```txt
src/app/index.tsx
```

Vamos evoluir a tela em etapas.

---

### 6.1 Tela mínima “Hello World”

Primeiro, deixe o arquivo com o mínimo:

```tsx
// src/app/index.tsx
import { View, Text } from 'react-native';

export default function Home() {
  return (
    <View>
      <Text>TODO List</Text>
    </View>
  );
}
```

**O que temos aqui:**

- Um componente funcional `Home`.
- Um `<View>` como contêiner.
- Um `<Text>` apenas com o título.

---

### 6.2 Adicionando estado para armazenar os TODOs

Agora queremos guardar a lista de tarefas na memória do componente.

Atualize o arquivo para:

```tsx
// src/app/index.tsx
import React, { useState } from 'react';
import { View, Text } from 'react-native';

type Todo = {
  id: string;
  title: string;
  done: boolean;
};

export default function Home() {
  // Estado para armazenar a lista de TODOs
  const [todos, setTodos] = useState<Todo[]>([]);

  return (
    <View>
      <Text>Quantidade de tarefas: {todos.length}</Text>
    </View>
  );
}
```

**Descrição:**

- `useState<Todo[]>([])` cria um estado chamado `todos`, inicializado como lista vazia.
- `setTodos` é a função usada para atualizar essa lista.
- `todos.length` mostra quantos elementos temos — ajuda a testar.

---

### 6.3 Carregando TODOs da API com `useEffect`

Agora vamos conectar com a API.

1. Vamos importar a função `listTodos` que criamos.
2. Vamos usar `useEffect` para carregar os dados **uma vez** quando a tela abrir.

Atualize `src/app/index.tsx`:

```tsx
// src/app/index.tsx
import React, { useEffect, useState } from 'react';
import { View, Text, Alert } from 'react-native';
import { listTodos } from '../services/api';

type Todo = {
  id: string;
  title: string;
  done: boolean;
};

export default function Home() {
  const [todos, setTodos] = useState<Todo[]>([]);

  async function load() {
    try {
      const data = await listTodos(); // chama GET /todos
      setTodos(data);                 // salva no estado
    } catch (error) {
      Alert.alert('Erro', 'Não foi possível carregar os TODOs');
    }
  }

  // useEffect executa após o componente ser montado
  useEffect(() => {
    load();
  }, []); // array vazio = executa apenas uma vez

  return (
    <View>
      <Text>Quantidade de tarefas: {todos.length}</Text>
    </View>
  );
}
```

**Descrição das operações:**

- `load()` faz uma requisição HTTP GET usando `listTodos`.
- Se der certo, atualiza o estado `todos` com os dados da API.
- Se der erro, mostra um `Alert` com mensagem de erro.
- `useEffect(..., [])` garante que `load()` seja chamado apenas uma vez, como se fosse o “onLoad” da tela.

---

### 6.4 Adicionando campo de texto para nova tarefa

Agora vamos permitir que o usuário digite o texto da nova tarefa.

1. Crie um estado para o título.
2. Adicione um `<TextInput>`.

Atualize o componente:

```tsx
import React, { useEffect, useState } from 'react';
import { View, Text, TextInput, Alert } from 'react-native';
import { listTodos } from '../services/api';

// ... (type Todo e resto igual)

export default function Home() {
  const [todos, setTodos] = useState<Todo[]>([]);
  const [title, setTitle] = useState(''); // novo estado para o texto digitado

  // ... (função load e useEffect)

  return (
    <View>
      <Text>Quantidade de tarefas: {todos.length}</Text>

      <TextInput
        placeholder="Adicionar tarefa"
        value={title}               // valor ligado ao estado
        onChangeText={setTitle}     // atualiza o estado a cada digitação
        style={{ 
          borderWidth: 1, 
          borderColor: '#ccc', 
          padding: 8, 
          marginTop: 16 
        }}
      />
    </View>
  );
}
```

**Descrição:**

- `title` guarda o texto que o usuário está digitando.
- `TextInput` é um campo de texto controlado:
  - `value={title}` sempre mostra o valor em estado.
  - `onChangeText={setTitle}` atualiza o estado conforme o usuário digita.

---

### 6.5 Criando a função de adicionar (POST)

Agora vamos criar a função que:

1. Valida se o campo não está vazio.
2. Chama `createTodo` (POST).
3. Atualiza a lista local com o novo item.
4. Limpa o campo de texto.

Atualize o arquivo para:

```tsx
import React, { useEffect, useState } from 'react';
import { 
  View, 
  Text, 
  TextInput, 
  TouchableOpacity, 
  Alert 
} from 'react-native';
import { listTodos, createTodo } from '../services/api';

// ... type Todo

export default function Home() {
  const [todos, setTodos] = useState<Todo[]>([]);
  const [title, setTitle] = useState('');

  async function load() {
    try {
      const data = await listTodos();
      setTodos(data);
    } catch (error) {
      Alert.alert('Erro', 'Não foi possível carregar os TODOs');
    }
  }

  async function handleAdd() {
    // 1. Evita criar tarefa vazia
    if (!title.trim()) {
      return;
    }

    try {
      // 2. Chama POST /todos com título e done = false
      const newTodo = await createTodo({ title: title.trim(), done: false });

      // 3. Atualiza lista local, colocando o novo item no topo
      setTodos((prev) => [newTodo, ...prev]);

      // 4. Limpa o campo de texto
      setTitle('');
    } catch (error) {
      Alert.alert('Erro', 'Não foi possível criar o item');
    }
  }

  useEffect(() => {
    load();
  }, []);

  return (
    <View>
      <Text>Quantidade de tarefas: {todos.length}</Text>

      <TextInput
        placeholder="Adicionar tarefa"
        value={title}
        onChangeText={setTitle}
        style={{ 
          borderWidth: 1, 
          borderColor: '#ccc', 
          padding: 8, 
          marginTop: 16 
        }}
      />

      <TouchableOpacity 
        onPress={handleAdd} 
        style={{ 
          marginTop: 8, 
          backgroundColor: '#67159C', 
          padding: 10 
        }}
      >
        <Text style={{ color: '#fff', textAlign: 'center' }}>
          Adicionar
        </Text>
      </TouchableOpacity>
    </View>
  );
}
```

**Descrição das operações em `handleAdd`:**

- `title.trim()` remove espaços no começo/fim.
- Se `title` estiver vazio, apenas retorna (não faz POST).
- `createTodo` envia os dados para a MockAPI.
- O retorno de `createTodo` é o objeto criado (com `id`, `title`, `done`).
- `setTodos((prev) => [newTodo, ...prev])`:
  - Recebe a lista anterior (`prev`).
  - Cria um novo array com o novo item na frente.
- `setTitle('')` limpa o campo de texto.

---

### 6.6 Listando as tarefas com `FlatList`

Agora vamos mostrar as tarefas na tela, não apenas a contagem.

Substitua o retorno do componente por:

```tsx
import { FlatList } from 'react-native';

// ...

return (
  <View style={{ padding: 24 }}>
    <Text style={{ fontSize: 20, fontWeight: 'bold' }}>Minha TODO List</Text>

    <TextInput
      placeholder="Adicionar tarefa"
      value={title}
      onChangeText={setTitle}
      style({ 
        borderWidth: 1, 
        borderColor: '#ccc', 
        padding: 8, 
        marginTop: 16 
      }}
    />

    <TouchableOpacity 
      onPress={handleAdd} 
      style={{ 
        marginTop: 8, 
        backgroundColor: '#67159C', 
        padding: 10 
      }}
    >
      <Text style={{ color: '#fff', textAlign: 'center' }}>
        Adicionar
      </Text>
    </TouchableOpacity>

    <FlatList
      data={todos}
      keyExtractor={(item) => item.id}
      style={{ marginTop: 16 }}
      renderItem={({ item }) => (
        <View 
          style={{ 
            paddingVertical: 8, 
            borderBottomWidth: 1, 
            borderBottomColor: '#333' 
          }}
        >
          <Text style={{ color: '#000' }}>{item.title}</Text>
        </View>
      )}
    />
  </View>
);
```

**Descrição das operações:**

- `FlatList` recebe:
  - `data={todos}` → array de tarefas.
  - `keyExtractor={(item) => item.id}` → informa qual campo é a chave única.
  - `renderItem` define como cada item será desenhado na tela.
- Em `renderItem`, recebemos um objeto `item` e mostramos `item.title`.

---

### 6.7 Removendo tarefas (DELETE)

Agora vamos adicionar um botão “Remover” para cada item da lista.

1. Importar `deleteTodo` do serviço.
2. Criar a função `handleDelete`.
3. Atualizar o `renderItem` para incluir o botão.

Atualize o topo do arquivo:

```tsx
import { listTodos, createTodo, deleteTodo } from '../services/api';
```

Crie a função `handleDelete` dentro do componente `Home`:

```tsx
async function handleDelete(id: string) {
  try {
    // Chama DELETE /todos/:id
    await deleteTodo(id);

    // Atualiza a lista local removendo o item pelo id
    setTodos((prev) => prev.filter((t) => t.id !== id));
  } catch (error) {
    Alert.alert('Erro', 'Não foi possível remover o item');
  }
}
```

Agora, altere o `renderItem` da `FlatList`:

```tsx
renderItem={({ item }) => (
  <View 
    style={{ 
      paddingVertical: 8, 
      borderBottomWidth: 1, 
      borderBottomColor: '#333', 
      flexDirection: 'row', 
      justifyContent: 'space-between', 
      alignItems: 'center' 
    }}
  >
    <Text style={{ color: '#000' }}>{item.title}</Text>

    <TouchableOpacity onPress={() => handleDelete(item.id)}>
      <Text style={{ color: 'red' }}>Remover</Text>
    </TouchableOpacity>
  </View>
)}
```

**Descrição das operações em `handleDelete`:**

- Recebe o `id` do item a ser removido.
- Chama `deleteTodo(id)` que faz a requisição HTTP DELETE.
- Se der certo, filtra a lista `todos`, removendo o item com aquele `id`.
- `setTodos(prev => prev.filter(...))` cria uma nova lista sem o item removido.

---

### 6.8 Tratando estados de carregamento e envio

Vamos adicionar dois estados auxiliares:

- `loading` → indica se a lista está sendo carregada.
- `submitting` → indica se uma tarefa está sendo enviada.

No componente `Home`, adicione:

```tsx
const [loading, setLoading] = useState(true);
const [submitting, setSubmitting] = useState(false);
```

Atualize `load()`:

```tsx
async function load() {
  try {
    setLoading(true);           // começa carregamento
    const data = await listTodos();
    setTodos(data);
  } catch (error) {
    Alert.alert('Erro', 'Não foi possível carregar os TODOs');
  } finally {
    setLoading(false);          // encerra carregamento
  }
}
```

Atualize `handleAdd()`:

```tsx
async function handleAdd() {
  if (!title.trim()) return;

  try {
    setSubmitting(true); // bloqueia o botão enquanto envia
    const newTodo = await createTodo({ title: title.trim(), done: false });
    setTodos((prev) => [newTodo, ...prev]);
    setTitle('');
  } catch (error) {
    Alert.alert('Erro', 'Não foi possível criar o item');
  } finally {
    setSubmitting(false); // libera o botão
  }
}
```

Na interface, podemos exibir um `ActivityIndicator` quando `loading` for `true`:

```tsx
import { ActivityIndicator } from 'react-native';

// ...

{loading ? (
  <ActivityIndicator style={{ marginTop: 16 }} />
) : (
  <FlatList
    data={todos}
    // ...
  />
)}
```

E desabilitar o botão de adicionar quando `submitting` for `true`:

```tsx
<TouchableOpacity 
  onPress={handleAdd} 
  disabled={submitting}
  style={{ 
    marginTop: 8, 
    backgroundColor: submitting ? '#444' : '#67159C', 
    padding: 10 
  }}
>
  <Text style={{ color: '#fff', textAlign: 'center' }}>
    {submitting ? 'Enviando...' : 'Adicionar'}
  </Text>
</TouchableOpacity>
```

---

### 6.9 Aplicando estilos finais

Após validar toda a lógica, podemos substituir o conteúdo de `index.tsx` por uma versão com layout mais trabalhado (containers, cores, espaçamentos).  
Essa versão completa está na seção [7.2](#72-srcappindextsx).

---

## 7. Código final completo

A seguir estão os **arquivos finais completos**, já com tudo integrado.

---

### 7.1 `src/services/api.ts`

```ts
// src/services/api.ts

// TROQUE pela base URL do seu projeto na MockAPI
const BASE_URL = 'https://<seu-subdominio>.mockapi.io/api/v1';
const TODOS_URL = `${BASE_URL}/todos`;

type TodoPayload = { 
  title: string; 
  done?: boolean;
};

// GET /todos
export async function listTodos() {
  const res = await fetch(TODOS_URL);
  if (!res.ok) throw new Error('Erro ao buscar TODOs');
  return res.json();
}

// POST /todos
export async function createTodo(payload: TodoPayload) {
  const res = await fetch(TODOS_URL, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(payload),
  });
  if (!res.ok) throw new Error('Erro ao criar TODO');
  return res.json();
}

// DELETE /todos/:id
export async function deleteTodo(id: string) {
  const res = await fetch(`${TODOS_URL}/${id}`, { method: 'DELETE' });
  if (!res.ok) throw new Error('Erro ao remover TODO');
  return res.json();
}
```

---

### 7.2 `src/app/index.tsx`

```tsx
// src/app/index.tsx
import React, { useEffect, useState } from 'react';
import { 
  FlatList, 
  StyleSheet, 
  Text, 
  TextInput, 
  TouchableOpacity, 
  View, 
  ActivityIndicator, 
  Alert 
} from 'react-native';
import { listTodos, createTodo, deleteTodo } from '../services/api';

type Todo = { 
  id: string; 
  title: string; 
  done: boolean;
};

export default function Home() {
  const [todos, setTodos] = useState<Todo[]>([]);
  const [loading, setLoading] = useState(true);
  const [submitting, setSubmitting] = useState(false);
  const [title, setTitle] = useState('');

  async function load() {
    try {
      setLoading(true);
      const data = await listTodos();
      setTodos(data);
    } catch (error) {
      Alert.alert('Erro', 'Não foi possível carregar os itens');
    } finally {
      setLoading(false);
    }
  }

  async function handleAdd() {
    if (!title.trim()) return;

    try {
      setSubmitting(true);
      const newTodo = await createTodo({ title: title.trim(), done: false });
      setTodos((prev) => [newTodo, ...prev]);
      setTitle('');
    } catch (error) {
      Alert.alert('Erro', 'Não foi possível criar o item');
    } finally {
      setSubmitting(false);
    }
  }

  async function handleDelete(id: string) {
    try {
      await deleteTodo(id);
      setTodos((prev) => prev.filter((t) => t.id !== id));
    } catch (error) {
      Alert.alert('Erro', 'Não foi possível remover o item');
    }
  }

  useEffect(() => {
    load();
  }, []);

  return (
    <View style={styles.container}>
      <Text style={styles.title}>Minha TODO List</Text>

      <View style={styles.form}>
        <TextInput
          placeholder="Adicionar tarefa"
          value={title}
          onChangeText={setTitle}
          style={styles.input}
          editable={!submitting}
        />
        <TouchableOpacity 
          style={[styles.button, submitting && styles.buttonDisabled]} 
          onPress={handleAdd} 
          disabled={submitting}
        >
          <Text style={styles.buttonText}>
            {submitting ? '...' : 'Add'}
          </Text>
        </TouchableOpacity>
      </View>

      {loading ? (
        <ActivityIndicator color="#67159C" />
      ) : (
        <FlatList
          data={todos}
          keyExtractor={(item) => item.id}
          contentContainerStyle={{ gap: 10, paddingVertical: 12 }}
          renderItem={({ item }) => (
            <View style={styles.card}>
              <Text style={styles.cardText}>{item.title}</Text>
              <TouchableOpacity onPress={() => handleDelete(item.id)}>
                <Text style={styles.remove}>Remover</Text>
              </TouchableOpacity>
            </View>
          )}
        />
      )}
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 24,
    backgroundColor: '#0A0A0F',
  },
  title: {
    fontSize: 26,
    fontWeight: 'bold',
    color: '#F5F2FF',
    marginBottom: 12,
  },
  form: {
    flexDirection: 'row',
    gap: 12,
    marginBottom: 12,
  },
  input: {
    flex: 1,
    backgroundColor: '#1A1A22',
    color: '#F5F2FF',
    paddingHorizontal: 12,
    paddingVertical: 10,
    borderRadius: 8,
  },
  button: {
    backgroundColor: '#67159C',
    paddingHorizontal: 16,
    justifyContent: 'center',
    borderRadius: 8,
  },
  buttonDisabled: {
    opacity: 0.6,
  },
  buttonText: {
    color: '#F5F2FF',
    fontWeight: 'bold',
  },
  card: {
    backgroundColor: '#14141C',
    padding: 14,
    borderRadius: 10,
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
  },
  cardText: {
    color: '#F5F2FF',
    fontSize: 16,
  },
  remove: {
    color: '#FF8FA3',
    fontWeight: 'bold',
  },
});
```

---

## 8. Resumo do fluxo de operações

1. **Carregamento inicial (`load` + `useEffect`)**
   - Operação: `GET /todos`
   - Objetivo: buscar a lista de tarefas existentes na MockAPI.
   - Resultado: atualiza o estado `todos`.

2. **Criação de tarefa (`handleAdd`)**
   - Operação: `POST /todos`
   - Objetivo: adicionar uma nova tarefa com `title` digitado.
   - Resultado: insere o novo item no início da lista `todos`.

3. **Remoção de tarefa (`handleDelete`)**
   - Operação: `DELETE /todos/:id`
   - Objetivo: remover um item específico.
   - Resultado: atualiza a lista local removendo o item do estado `todos`.

4. **Estados auxiliares**
   - `loading`: controla indicador de carregamento da lista.
   - `submitting`: evita cliques múltiplos no botão de adicionar.
