# 📌 Projeto: Componentes Reutilizáveis em React + TypeScript

Este projeto foi desenvolvido com o objetivo de criar entre **5 e 10 componentes funcionais reutilizáveis** em **React com TypeScript**, utilizando **interfaces para tipagem de propriedades (props)**.

A proposta demonstra como criar componentes genéricos, organizados e escaláveis, podendo ser utilizados em diferentes contextos sem duplicação de código.

---

## 🚀 Tecnologias utilizadas

* **React.js**
* **TypeScript**
* **Vite (para criação do projeto)**

---

## 🎯 Objetivos do projeto

✔ Criar componentes usando **React Functional Components**.
✔ Utilizar **interfaces TypeScript** para tipagem de props.
✔ Demonstrar **reutilização e flexibilidade** dos componentes.
✔ Explorar diferentes tipos de propriedades:

| Tipo      | Exemplos usados               |
| --------- | ----------------------------- |
| string    | título, texto                 |
| number    | tamanho, valor inicial        |
| boolean   | estados de ativação, destaque |
| array     | listas de itens               |
| objeto    | lista de usuários             |
| ReactNode | conteúdo de modal             |

---

## 🧩 Componentes Criados

| Nº | Componente | Descrição                                |
| -- | ---------- | ---------------------------------------- |
| 1  | Title      | Título dinâmico com tamanho ajustável    |
| 2  | Button     | Botão reutilizável com evento de clique  |
| 3  | Card       | Card com borda opcional destacada        |
| 4  | InputField | Campo de entrada controlado              |
| 5  | List       | Lista simples baseada em array           |
| 6  | Badge      | Etiqueta colorida dinâmica               |
| 7  | Modal      | Modal com exibição condicional           |
| 8  | Avatar     | Foto de usuário com tamanho configurável |
| 9  | Counter    | Contador com incremento e decremento     |
| 10 | UserList   | Lista de objetos com nome e ID           |

---

## 🛠️ Como executar o projeto

Se você quiser rodar o projeto localmente:

```sh
npm create vite@latest meu-projeto -- --template react-ts
cd meu-projeto
npm install
npm run dev
```

---

## 📂 Estrutura de pastas sugerida

```
src/
 ├── components/
 │    ├── Button.tsx
 │    ├── Title.tsx
 │    ├── Card.tsx
 │    ├── Modal.tsx
 │    └── ...
 ├── App.tsx
 └── main.tsx
```

---

## 📌 Exemplo de uso no `App.tsx`

```tsx
<Title text="Exemplo de Componentes Reutilizáveis" size={30} />
<Badge text="Ativo" color="blue" />
<Button label="Clique aqui" onClick={() => alert("Botão clicado!")} />
<Card title="Card de Exemplo" content="Este é um card reutilizável" highlighted />
```

---

## 🧠 Benefícios do uso de TypeScript em componentes

* Melhor **autocompletar e inteligência de código**.
* Redução de erros em runtime.
* Componentes mais claros, reutilizáveis e padronizados.
* Facilita manutenção e escalabilidade.

---

## 📎 Conclusão

Este projeto demonstra com clareza como **componentes reutilizáveis e tipados** tornam o desenvolvimento em React muito mais organizado e profissional.
Através do uso de **interfaces**, conseguimos estabelecer um contrato seguro entre a aplicação e os componentes, tornando o código limpo, escalável e fácil de manter.

---

🧑‍💻 **Autor:** *Renata Revorêdo*

📅 **Data:** *01/12/2025*

