# Cetário — Aplicação Web Interativa sobre Cetáceos

![HTML5](https://img.shields.io/badge/HTML5-Sem%C3%A2ntico-E34F26?style=flat-square&logo=html5&logoColor=FFFFFF)
![CSS3](https://img.shields.io/badge/CSS3-Anima%C3%A7%C3%B5es-1572B6?style=flat-square&logo=css3&logoColor=FFFFFF)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla_ES6%2B-F7DF1E?style=flat-square&logo=javascript&logoColor=000000)
![Design Responsivo](https://img.shields.io/badge/Design-Responsivo-2EA44F?style=flat-square)

Aplicação web interativa em página única (*one-page*) dedicada à apresentação de espécies de cetáceos, construída integralmente com **HTML5 semântico, CSS3 e JavaScript puro (Vanilla JS)**, reunindo carrossel adaptativo, modal informativo detalhado e tabela comparativa de sete espécies.

- **Repositório:** [github.com/paaulo-13/cetario](https://github.com/paaulo-13/cetario)

---

## Sobre o Projeto

O **Cetário** nasceu com o objetivo de transformar conteúdo informativo sobre biologia marinha (baleias, golfinhos e botos) em uma interface navegável e responsiva sem recorrer a frameworks ou bibliotecas de componentes.

- **Problema real:** apresentar múltiplas espécies com dados taxonômicos, métricas físicas e galerias visuais em uma página única, mantendo legibilidade e fluidez tanto em telas móveis quanto em desktop.
- **Decisão técnica:** estruturar os dados das 7 espécies em um dicionário JavaScript dedicado (`especies`), calcular dinamicamente o deslocamento do carrossel conforme o *viewport* (`calcularOffset`) e isolar animações de entrada, partículas e estilização em CSS3 com variáveis temáticas e manipulação direta do DOM.
- **Resultado observável:** aplicação leve, sem dependências de *build* ou *runtime* externo, com carrossel responsivo, modal dinâmico por espécie, animação de abertura e controle de navegação para dispositivos móveis.

---

## Funcionalidades e Arquitetura

### Funcionalidades Principais

- **Animação de Splash e Partículas na Entrada:**
  - Ao carregar a página, a camada `#splash` exibe uma animação de ondas antes da apresentação do conteúdo principal.
  - O botão **"Explore"** na seção `#hero` aciona um gerador dinâmico em JavaScript que cria 8 partículas de água (bolhas com tamanhos e posições aleatórias) animadas via CSS e removidas automaticamente após `1.2s`.
- **Carrossel Adaptativo de 7 Espécies:**
  - Exibe 7 cetáceos em trilha horizontal deslizante com controles de navegação `‹` e `›` e bloqueio de limites no início e no fim da lista.
  - O card central recebe a classe `.destaque`, aplicando escala e ênfase visual em relação aos itens adjacentes.
  - O comportamento é adaptado à largura da tela: em dispositivos móveis (`<= 768px`), cada item ocupa `100vw`; em desktop, `40vw`, com reposicionamento recalculado automaticamente no evento `resize`.
- **Modal Informativo por Espécie:**
  - Ao selecionar qualquer card do carrossel, o `#modal` é preenchido dinamicamente com nome popular, nome científico, grupo taxonômico, estado de conservação, peso, tamanho, alimentação, distribuição geográfica e curiosidade.
  - Cada registro define um valor próprio de `transform` para enquadrar a imagem do animal dentro do modal, com fechamento pelo botão `×`.
- **Menu Hambúrguer Responsivo:**
  - A barra de navegação alterna a visibilidade dos links internos (*Espécies*, *Sobre* e *Contato*) por meio de `classList.toggle('aberto')`.
- **Design Oceânico:**
  - Paleta baseada em variáveis CSS (como `--ocean-light`), tipografia via **Google Fonts** (**Montserrat**, **Roboto** e **Roboto Condensed**) e ícones sociais via **Font Awesome 7**.

### Tabela Comparativa das 7 Espécies Catalogadas

| # | Nome Popular | Nome Científico | Grupo |
|---|---|---|---|
| 1 | Baleia Azul | *Balaenoptera musculus* | Baleia de barbatanas |
| 2 | Jubarte | *Megaptera novaeangliae* | Baleia de barbatanas |
| 3 | Franca do Pacífico Norte | *Eubalaena japonica* | Baleia de barbatanas |
| 4 | Nariz de Garrafa | *Tursiops truncatus* | Golfinho |
| 5 | Orca | *Orcinus orca* | Golfinho oceânico |
| 6 | Cachalote | *Physeter macrocephalus* | Baleia dentada |
| 7 | Beluga | *Delphinapterus leucas* | Baleia dentada |

### Estrutura de Arquivos e Semântica HTML

```text
cetario/
├── index.html          # Estrutura semântica completa da página
├── css/
│   └── style.css       # Variáveis CSS, layout responsivo, keyframes e transições
├── scripts/
│   └── script.js       # Lógica de carrossel, modal, splash, partículas e menu
└── assets/
    └── images/         # Imagens das 7 espécies, logotipo e ativos visuais
```

Organização semântica principal no `index.html` (`<header>`, `<main>`, `<section>`, `<article>`, `<footer>`, `<dl>`):

```text
<header>                -> Navbar com logotipo e menu hambúrguer
<main>
  <section #hero>       -> Apresentação inicial e botão Explore com partículas
  <section #species>    -> Carrossel adaptativo das 7 espécies e controles ‹ ›
  <section #about>      -> Contextualização do projeto e curiosidades
<footer #contact>       -> Créditos do autor e links sociais
<div #splash>           -> Overlay de animação de ondas na entrada
<div #modal>            -> Modal dinâmico de detalhes da espécie selecionada
```

### Mecanismos JavaScript Implementados

#### 1. Cálculo Adaptativo de Deslocamento (`calcularOffset`)

```js
function calcularOffset(indice) {
    if (isMobile()) {
        return -indice * 100; // 100vw por item em telas moveis
    } else {
        return 30 - indice * 40; // 40vw por item em desktop
    }
}
```

#### 2. Gerador Dinâmico de Partículas de Água

```js
// Cria 8 bolhas com tamanho e posicao aleatorios ao clicar em Explore
for (let i = 0; i < 8; i++) {
    let gota = document.createElement('div');
    let tamanho = Math.random() * 22 + 8;
    // Aplica animacao CSS e remove o elemento do DOM apos 1.2s
}
```

#### 3. Dicionário Estruturado de Espécies (`especies`)

```js
let especies = {
    azul: {
        nome, cientifico, grupo, conservacao,
        peso, tamanho, alimentacao, distribuicao,
        curiosidade, transform
    },
    jubarte: { /* ... */ }
    // Demais especies catalogadas
};
```

### Tecnologias Utilizadas

| Tecnologia | Aplicação no Projeto |
|---|---|
| **HTML5 Semântico** | Marcação estrutural com `<header>`, `<main>`, `<section>`, `<article>`, `<footer>` e `<dl>` |
| **CSS3** | Responsividade com *viewport units*, variáveis CSS, `@keyframes`, transições e pseudo-elementos |
| **JavaScript (ES6+)** | Manipulação do DOM, eventos (`click`, `resize`), criação dinâmica de elementos, carrossel e modal |
| **Google Fonts** | Famílias tipográficas *Montserrat*, *Roboto* e *Roboto Condensed* |
| **Font Awesome 7** | Ícones vetoriais na área de contato |

---

## Como Executar

O projeto utiliza apenas arquivos estáticos e não exige etapa de instalação ou compilação.

### Execução Local Direta

```powershell
git clone https://github.com/paaulo-13/cetario.git
Set-Location cetario
```

Após clonar o repositório, escolha uma das opções abaixo:

1. **Abertura direta:** abra o arquivo `index.html` diretamente no navegador.
2. **Servidor local (recomendado para desenvolvimento):** utilize a extensão **Live Server** no VS Code ou inicie um servidor HTTP simples com Python:

```powershell
python -m http.server 8000
```

Em seguida, acesse `http://localhost:8000` no navegador.

---

## Autor

**Paulo Sérgio Moreira** — Graduando em Análise e Desenvolvimento de Sistemas (UNIJORGE), Técnico em Eletrônica (IFBA) e profissional de Operações de TI construindo interfaces web práticas e automações operacionais.

- **GitHub:** [github.com/paaulo-13](https://github.com/paaulo-13)
- **LinkedIn:** [linkedin.com/in/paulosergio13](https://www.linkedin.com/in/paulosergio13/)
- **E-mail:** [thepaulo1313@gmail.com](mailto:thepaulo1313@gmail.com)
