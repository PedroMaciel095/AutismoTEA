#  Projeto: Conscientização sobre o Autismo

Este projeto consiste em um site informativo desenvolvido com o objetivo de promover a conscientização sobre o Transtorno do Espectro Autista (TEA), incentivando o respeito, a inclusão e a disseminação de informação de qualidade.

---

##  Sobre o Projeto

A proposta do site é apresentar conteúdos claros, acessíveis e bem organizados para facilitar a compreensão do autismo por diferentes públicos.

O projeto busca reduzir preconceitos e desinformação, promovendo uma visão mais empática e consciente da sociedade.

---

##  Objetivos

- Explicar o que é o Transtorno do Espectro Autista (TEA)
- Promover a inclusão social
- Compartilhar informações confiáveis
- Auxiliar estudantes, educadores e familiares

---

##  Público-Alvo

- Estudantes
- Educadores
- Familiares
- Pessoas interessadas no tema
- Público em geral

---

##  Funcionalidades

- 📖 Seções informativas sobre o autismo
- 📌 Navegação por rolagem (scroll suave)
- 🎨 Interface visual moderna e responsiva
- 🧩 Estrutura organizada em seções:
  - Início (Hero)
  - Sobre
  - O que é o Autismo
  - Conscientização

---

##  Tecnologias Utilizadas

- **HTML5** → Estrutura do site
- **CSS3** → Estilização e layout (Flexbox, Gradientes, Glass effect)
- **JavaScript (básico)** → Interações simples (se aplicável)

---

##  Estrutura do Projeto


📁 projeto/
┣ 📄 index.html
┣ 📁 css/
┃ ┗ 📄 style.css
┣ 📁 img/
┗ 📄 README.md



---

##  Lógica de Desenvolvimento

### 🔹 Estrutura HTML

O site segue o conceito de **Single Page Application (SPA simples)**, onde todo o conteúdo está em uma única página dividido por seções:

```html
<section id="inicio"></section>
<section id="sobre"></section>
<section id="autismo"></section>
<section id="conscientizacao"></section>

Layout com Flexbox

O posicionamento dos elementos utiliza Flexbox, garantindo organização e responsividade:

.hero {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

✔ Permite layout lado a lado (texto + imagem)


## Design Visual

O design utiliza:

Gradientes (background moderno)
Glassmorphism leve (efeito vidro)
Sombras suaves (profundidade)
Tipografia com hierarquia visual

Exemplo:

background: linear-gradient(135deg, #fff7b0, #ffd900);
box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);