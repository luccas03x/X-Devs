<h1 align="center">🦸 X-Devs</h1>

<p align="center">
  Um carrossel de cards com os X-Devs, uma paródia dos X-Men em que os heróis e vilões são programadores: cada card mostra o personagem, o fundo dele e a sua história.
</p>

<p align="center">
  <a href="https://luccas03x.github.io/X-Devs/"><strong>Acessar o site »</strong></a>
</p>

<p align="center">
  <img alt="Prévia do site: o Professor Cafeze no computador e a Jubiléia e a Tempestade Solar no celular" src="./readme/banner.jpg" width="100%">
</p>

## 📌 Sobre

Esse é um site feito só com HTML, CSS e JavaScript, sem nenhuma biblioteca. Fiz ele em 2024, durante a **Semana do Zero ao Programador Contratado**, do canal [Dev em Dobro](https://www.youtube.com/@DevemDobro).

O site mostra seis personagens: **Seu Clope, Vamplena, Jubiléia, Tempestade Solar, Loggineto e Professor Cafeze**. Cada um tem a sua "mania" de programador, como o Seu Clope, que não larga o COBOL por nada, e a Jubiléia, que não suporta tema claro no editor.

Como usar:

- ⬅️➡️ Clique nas setas dos lados do card para trocar de personagem

## ✨ Funcionalidades

- **Cards empilhados** que aparecem e somem com uma transição suave de opacidade.
- **Setas de avançar e voltar**, que param no primeiro e no último personagem.
- **Fundo próprio** para cada card, combinando com o personagem.
- **Nome, imagem e descrição** de cada personagem, com rolagem no texto quando ele é maior que o card.
- **Efeito no botão** ao passar o mouse por cima.
- **Layout responsivo**, com as setas menores no celular.

## 🛠️ Tecnologias

- HTML
- CSS
- JavaScript
- Git e GitHub
- GitHub Pages (hospedagem)

## 🧠 O que eu aprendi

- Selecionar elementos da página com `getElementById` e `querySelectorAll`
- Ouvir o **clique** dos botões com `addEventListener`
- Guardar a posição do card atual numa variável e **somar ou subtrair** a cada clique
- Usar um `return` no começo da função para **não passar do primeiro nem do último** card
- Mostrar e esconder elementos adicionando e removendo classes (`classList.add` e `classList.remove`)
- Separar o código em **funções** pequenas, cada uma com uma tarefa
- Empilhar os cards um em cima do outro com `position: absolute`, usando `opacity` e `z-index` para mostrar só o selecionado
- Fazer uma **transição** suave com `transition`
- Entender o **Flexbox** com `flex-direction: column`, em que o `justify-content` passa a alinhar na vertical e o `align-items` na horizontal
- Criar uma área com rolagem usando `overflow-y: auto`
- Usar uma fonte do **Google Fonts** (Outfit)
- Separar o CSS em arquivos (reset, estilos e responsivo) e deixar o site **responsivo** com media queries

## 🙏 Créditos

Projeto base criado pelo canal [**Dev em Dobro**](https://www.youtube.com/@DevemDobro), dos irmãos Ricardo e Roberto, na **Semana do Zero ao Programador Contratado**. Os personagens, as descrições e as imagens vieram do material da aula.

As imagens dos personagens e dos fundos foram **geradas por inteligência artificial**.

Os X-Devs são uma paródia dos **X-Men**, que pertencem à **Marvel**. Esse é um projeto de estudo, sem fins comerciais.
