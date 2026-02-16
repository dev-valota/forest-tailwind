# Forest

Landing page responsiva criada durante o curso de **Tailwind CSS** na plataforma **Origamid**, com foco em layout moderno, componentes reutilizaveis e boas praticas de estilizacao utilitaria.

## Sobre o projeto

O **Forest** simula o site de um refúgio ecológico, com seções de acomodações, eventos, experiências e contato.

Este projeto foi desenvolvido para consolidar habilidades de frontend, principalmente:

- Estruturação de interface com HTML semântico.
- Estilização com Tailwind CSS v4 usando `@theme`, `@utility` e `@layer`.
- Criação de componentes visuais reutilizáveis (botões, inputs, efeitos neon).
- Responsividade (mobile-first) e navegação adaptada para menu mobile.
- Interações com JavaScript puro (temperatura aleatória, troca de vídeo e menu hamburguer).

## Tecnologias utilizadas

- HTML5
- Tailwind CSS v4
- JavaScript (Vanilla JS)

## Destaques técnicos

- Tema customizado com tokens de cor e tipografia no `src/input.css`.
- Animações customizadas (`slideIn` e `fadeIn`) integradas ao Tailwind.
- Componentização via `@layer components` (`.btn`, `.input`, `.neon`).
- Layout responsivo com grids complexos e comportamento adaptativo em diferentes breakpoints.
- Experiência visual rica com vídeos, gradientes e imagens otimizadas para composição da interface.

## Como executar o projeto

### 1. Clonar o repositório

```bash
git clone https://github.com/dev-valota/forest-tailwind.git
cd forest-tailwind
```

### 2. Instalar dependências

```bash
npm install
```

### 3. Gerar o CSS com Tailwind (modo watch)

```bash
npx @tailwindcss/cli -i ./src/input.css -o ./src/output.css --watch
```

### 4. Abrir o projeto

Abra o arquivo `src/index.html` no navegador.

## Estrutura do projeto

```txt
forest-tailwind/
  src/
    index.html
    input.css
    output.css
    img/
  package.json
```
