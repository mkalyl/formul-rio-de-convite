# 🎉 Festivite — Formulário de Convite

Projeto de interface para criação de convites digitais, desenvolvido com foco em organização de código, boas práticas de CSS e fidelidade ao design do Figma.

---

## 🚀 Tecnologias utilizadas

* HTML5
* CSS3
* Google Fonts
* CSS Grid & Flexbox
* Variáveis CSS (Design System)

---

## 🎯 Objetivo do projeto

Criar um formulário moderno e responsivo para geração de convites digitais, aplicando:

* Estrutura semântica em HTML
* Separação de responsabilidades no CSS
* Organização em múltiplos arquivos
* Estilização baseada em Design System
* Interações visuais sem uso de JavaScript

---

## 🧱 Estrutura do projeto

```bash
📁 projeto
 ┣ 📁 assets
 ┃ ┣ 📁 images
 ┃ ┗ 📁 icons
 ┣ 📁 style
 ┃ ┣ global.css
 ┃ ┣ typography.css
 ┃ ┣ color.css
 ┃ ┣ layout.css
 ┃ ┗ form.css
 ┣ index.html
 ┗ README.md
```

---

## 🎨 Design System

O projeto utiliza variáveis CSS definidas no `:root` para manter consistência:

### Cores

* Brand: azul principal
* Accent: cores secundárias (rosa, roxo, etc.)
* Feedback: erro (vermelho)
* Background: tons escuros

### Tipografia

* Logo: Leckerli One
* Títulos: Baloo 2
* Corpo: Open Sans

Exemplo:

```css
:root {
  --brand-mid: #3487CF;
  --text-body: #C8CDD0;
  --heading-md: 700 1.75rem/1.2 var(--font-heading);
}
```

---

## 🧩 Layout

Utiliza **CSS Grid** para estrutura principal:

```css
.container {
  display: grid;
  grid-template-columns: 420px 1fr;
}
```

* Sidebar (esquerda)
* Conteúdo do formulário (direita)

---

## ✨ Funcionalidades

* Seleção de tipo de evento (radio)
* Escolha de cor principal
* Seleção de tema com preview visual
* Toggle de tema (escuro/claro)
* Upload de imagem
* Validação de campos obrigatórios (HTML + CSS)
* Scroll customizado

---

## 🎯 Destaques técnicos

* Uso de `:has()` para seleção de elementos ativos
* Customização de scrollbar
* Inputs estilizados sem JavaScript
* Separação modular de CSS com `@import`
* Uso de `rem` para escalabilidade

---

## ⚠️ Limitações

* Validação completa de formulário sem JavaScript é limitada
* Upload de arquivo não possui lógica funcional (apenas visual)
* Responsividade ainda pode ser melhorada

---

## 📸 Preview

![Preview do projeto](assets/images/projeto.png)

---

## 📚 Aprendizados

Durante o desenvolvimento, foram praticados:

* Organização de código front-end
* Criação de Design System
* Boas práticas de CSS moderno
* Estruturação de formulários complexos
* Fidelidade ao layout do Figma

---

## 🔮 Melhorias futuras

* Adicionar JavaScript para validação real
* Tornar o layout responsivo
* Gerar convite dinâmico
* Integração com backend

---

## 👨‍💻 Autor

Desenvolvido por **Mendell Kalyl**

---
