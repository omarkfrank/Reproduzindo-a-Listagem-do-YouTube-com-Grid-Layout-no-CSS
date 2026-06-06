# Reproduzindo a Listagem do YouTube com Grid Layout no CSS

![Status](https://img.shields.io/badge/status-concluído-brightgreen)
![HTML5](https://img.shields.io/badge/HTML5-estrutura-orange)
![CSS3](https://img.shields.io/badge/CSS3-grid%20layout-blue)
![DIO](https://img.shields.io/badge/DIO-desafio%20de%20projeto-8A2BE2)

## Sobre o projeto

Este projeto foi desenvolvido como parte do desafio **“Reproduzindo a Listagem do YouTube com Grid Layout no CSS”**, proposto pela **Digital Innovation One — DIO**.

O objetivo principal da atividade é praticar os conceitos de **CSS Grid Layout**, recriando uma página inspirada na listagem de vídeos do YouTube. A interface contém um cabeçalho superior, menu lateral e uma área principal com cards de vídeos organizados em grade.

Além da estrutura visual, o projeto também aplica boas práticas de HTML semântico, organização de arquivos, acessibilidade básica e responsividade.

---

## Preview do projeto

## Preview do projeto

![Preview do projeto](./assets/img/preview.png)

---

## Objetivos do desafio

O desafio tem como foco colocar em prática os principais conceitos de **CSS Grid Layout**, incluindo:

- criação de layouts em duas dimensões;
- definição de colunas e linhas;
- uso de áreas nomeadas com `grid-template-areas`;
- construção de uma grade de cards responsiva;
- organização visual semelhante à interface do YouTube;
- aplicação de responsividade com media queries.

---

## Funcionalidades implementadas

- Header superior inspirado no YouTube;
- Botão de menu com ícone;
- Logo do YouTube utilizando imagem;
- Barra de pesquisa centralizada;
- Ícones de ações no topo;
- Avatar do usuário;
- Sidebar lateral com links de navegação;
- Listagem de vídeos em CSS Grid;
- Cards com thumbnail, avatar do canal, título e informações do vídeo;
- Layout responsivo para desktop, tablet e mobile;
- Estrutura de pastas organizada;
- Código comentado para facilitar manutenção e aprendizado.

---

## Tecnologias utilizadas

- HTML5
- CSS3
- CSS Grid Layout
- Flexbox
- Media Queries
- Semântica HTML
- Acessibilidade básica

---

## Conceitos de CSS aplicados

### Grid estrutural da página

A estrutura principal da aplicação foi construída com CSS Grid, separando a interface em três áreas principais:

```css
.app-shell {
  display: grid;
  grid-template-columns: var(--sidebar-width) 1fr;
  grid-template-rows: var(--topbar-height) 1fr;
  grid-template-areas:
    "topbar topbar"
    "sidebar content";
}
```

Essa organização permite controlar com clareza o posicionamento do cabeçalho, menu lateral e conteúdo principal.

---

### Header dividido em três áreas

O topo da página foi estruturado em três colunas:

```css
.topbar {
  display: grid;
  grid-template-columns: 180px 1fr 180px;
}
```

Essa solução permite manter a barra de pesquisa centralizada, separando corretamente:

```txt
[ menu + logo ] [ barra de pesquisa ] [ ícones + avatar ]
```

---

### Grid dos vídeos

A listagem dos vídeos utiliza CSS Grid para distribuir os cards em colunas flexíveis:

```css
.videos-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 38px 34px;
}
```

Com isso, a página exibe quatro colunas no desktop e se adapta para três, duas ou uma coluna em telas menores.

---

## Estrutura de pastas

```txt
youtube-grid-layout/
├── index.html
├── README.md
├── css/
│   └── styles.css
└── assets/
    ├── icons/
    │   ├── menu.svg
    │   ├── youtube.svg
    │   ├── search.svg
    │   ├── video.svg
    │   ├── bell.svg
    │   ├── home.svg
    │   ├── compass.svg
    │   ├── disc.svg
    │   ├── thumbs-up.svg
    │   ├── clock.svg
    │   ├── download.svg
    │   ├── film.svg
    │   ├── book.svg
    │   └── award.svg
    └── img/
        ├── thumbs/
        │   ├── Ciencia de Dados Unimed BH.jpg
        │   ├── Como Aprender Phython do Zero.jpg
        │   ├── Machine Learning.jpg
        │   ├── Project Planing.jpg
        │   └── Scrum Talks.jpg
        └── channels/
            ├── Channel Avatar.svg
            └── avatar user.jpg
```

---

## Como executar o projeto

### 1. Clone o repositório

```bash
git clone https://github.com/seu-usuario/seu-repositorio.git
```

### 2. Acesse a pasta do projeto

```bash
cd seu-repositorio
```

### 3. Abra o projeto no VS Code

```bash
code .
```

### 4. Execute com Live Server

Caso esteja usando o Visual Studio Code, instale a extensão **Live Server** e clique com o botão direito no arquivo `index.html`.

Depois, selecione:

```txt
Open with Live Server
```

---

## Responsividade

O projeto foi pensado para funcionar em diferentes tamanhos de tela.

### Desktop

- Header completo;
- Sidebar lateral visível;
- Grid com quatro colunas de vídeos.

### Tablet

- Sidebar reduzida;
- Grid adaptado para três ou duas colunas;
- Espaçamentos ajustados.

### Mobile

- Sidebar ocultada;
- Conteúdo em uma coluna;
- Header simplificado;
- Grid adaptado para melhor leitura em telas pequenas.

---

## Melhorias aplicadas além do desafio

Além da proposta principal do desafio, foram aplicadas algumas melhorias para deixar o projeto mais organizado e profissional:

- uso de variáveis CSS com `:root`;
- comentários explicativos no código;
- separação clara entre estrutura, topo, sidebar, conteúdo e responsividade;
- imagens locais para ícones e thumbnails;
- atributos `aria-label` para melhorar acessibilidade;
- uso de `alt` adequado nas imagens;
- layout mais próximo da referência visual do YouTube;
- centralização correta da barra de pesquisa no header.

---

## Aprendizados

Durante o desenvolvimento deste projeto, foram reforçados conhecimentos importantes de front-end, como:

- diferença entre Grid Layout e Flexbox;
- uso correto de `grid-template-columns`;
- aplicação de `grid-template-areas`;
- construção de layouts responsivos;
- organização de componentes visuais com HTML e CSS;
- importância da semântica e acessibilidade;
- estruturação profissional de um projeto estático.

---

## Possíveis melhorias futuras

- adicionar modo escuro;
- incluir menu lateral retrátil;
- criar filtro de categorias;
- adicionar estados de hover mais próximos do YouTube real;
- implementar JavaScript para interação no menu;
- melhorar a responsividade do header em telas muito pequenas;
- publicar o projeto no GitHub Pages.

---

## Autor

Desenvolvido por **Mark Frank**.

Projeto criado para fins educacionais como parte da formação da **Digital Innovation One — DIO**.

---

## Licença

Este projeto é de uso educacional e foi desenvolvido para prática de HTML e CSS.

Sinta-se livre para estudar, modificar e evoluir o código.
