# 🔍 Métodos de Verificação de Strings e Arrays em JavaScript

Estudo sobre os métodos `includes()`, `startsWith()` e `endsWith()` — ferramentas essenciais para verificar conteúdo em strings e arrays de forma simples e legível.

---

## 📋 Índice

- [includes()](#includes)
- [startsWith()](#startswith)
- [endsWith()](#endswith)
- [Resumo Comparativo](#resumo-comparativo)

---

## `includes()`

Verifica se um valor existe dentro de uma **string** ou **array**. Retorna `true` ou `false`.

### Em Arrays

```javascript
let nomes = ["Matheus", "Lucas", "Jose"];

console.log(nomes.includes("João")); // false

if (nomes.includes("Matheus")) {
  console.log("Opção correta!"); // ✅ Executado
} else {
  console.log("Nome não encontrado");
}
```

### 💡 Como funciona

| Valor buscado | Resultado |
|---------------|-----------|
| `"Matheus"`   | `true`    |
| `"Lucas"`     | `true`    |
| `"João"`      | `false`   |

> **Atenção:** a comparação é **case-sensitive** — `"matheus"` e `"Matheus"` são diferentes.

---

## `startsWith()`

Verifica se uma string **começa** com determinado trecho. Retorna `true` ou `false`.

```javascript
let nome = "Matheus";

if (nome.startsWith("D")) {
  console.log("Primeira opção correta");
} else if (nome.startsWith("T")) {
  console.log("Segunda opção correta");
} else {
  console.log("Nenhuma das opções!"); // ✅ Executado
}
```

### 💡 Como funciona

| Verificação              | Resultado |
|--------------------------|-----------|
| `"Matheus".startsWith("M")` | `true`  |
| `"Matheus".startsWith("D")` | `false` |
| `"Matheus".startsWith("ma")` | `false` *(case-sensitive)* |

---

## `endsWith()`

Verifica se uma string **termina** com determinado trecho. Retorna `true` ou `false`.

```javascript
let nome = "João";

console.log(nome.endsWith("ão")); // true
console.log(nome.endsWith("Jo")); // false
```

### 💡 Como funciona

| Verificação              | Resultado |
|--------------------------|-----------|
| `"João".endsWith("ão")`  | `true`    |
| `"João".endsWith("Jo")`  | `false`   |
| `"João".endsWith("joão")` | `false` *(case-sensitive)* |

---

## 📊 Resumo Comparativo

| Método        | Aplica-se a         | O que verifica                        |
|---------------|---------------------|---------------------------------------|
| `includes()`  | String e Array      | Se contém o valor em qualquer posição |
| `startsWith()`| String              | Se começa com o trecho informado      |
| `endsWith()`  | String              | Se termina com o trecho informado     |

---

## 🛠️ Tecnologias

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

---

## 👨‍💻 Autor

Dev Souza 
