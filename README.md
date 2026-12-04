# ✨ Joelma — Fan Club Oficial & Quiz

Site interativo de fã dedicado à cantora **Joelma**, com galeria ampliável, reprodução dos sucessos com a voz real da artista via player oficial do YouTube, **Quiz da Rainha do Calypso**, enquete interativa e link direto para o clipe de [Joelma - Voando Pro Pará](https://www.youtube.com/watch?v=wR3jqHayULY).

- **Site ao vivo (GitHub Pages):** https://pablo-felipe-reis.github.io/site-joelma-/
- **Configuração do GitHub Pages:** https://github.com/pablo-felipe-reis/site-joelma-/settings/pages

---

## 📋 Visão Geral da Arquitetura

O projeto foi construído em **arquivo único (`index.html`)** reunindo estrutura semântica, estilização responsiva e lógica interativa em JavaScript puro, sem necessidade de frameworks ou instalação de dependências:

| Camada | Responsabilidade no Código | Principais Recursos |
| :--- | :--- | :--- |
| **HTML5** | Define as seções da página e os elementos interativos | Hero, Galeria, Sucessos, Quiz, Enquete, Destaque e Modal |
| **CSS3** | Controla layout, cores, bordas curvas, animações e responsividade | Variáveis CSS (`:root`), CSS Grid, `backdrop-filter` e `@media` |
| **JavaScript (Vanilla)** | Gerencia cliques, troca de vídeos no player, pontuação do quiz e modal | `addEventListener`, `dataset`, DOM dinâmico e `window.location.href` |

---

## 🧩 Anatomia Detalhada do Código (`index.html`)

### 1. Cabeçalho (`<head>`) e Fontes Tipográficas
- Configura codificação `UTF-8` e `viewport` para adaptação em telas de celular, tablet e desktop.
- Importa as fontes **Syne** (para títulos com personalidade de palco) e **Plus Jakarta Sans** (para textos e botões com boa leitura).

### 2. Variáveis e Estilo Visual (`<style>`)
- **Variáveis CSS (`:root`)**: centralizam cores como `--magenta`, `--amber`, `--gold` e superfícies translúcidas (`--surface`), facilitando ajustes globais de tema.
- **Fundo em camadas (`body`)**: combina múltiplos `radial-gradient` e `linear-gradient` para criar profundidade luminosa roxa, rosa e dourada.
- **Cartões arredondados (`.fanpage`, `.hero`, `.quiz-card`, `.faixa-btn`)**: usam `border-radius` generosos para suavizar o visual e evitar aparência de blocos rígidos.
- **Responsividade (`@media (max-width: 700px)`)**: reorganiza grades de várias colunas em coluna única em telas menores.

### 3. Hero e Galeria Interativa (`.hero`, `.mural-fotos`, `.modal-foto`)
- **Hero**: apresenta a biografia resumida da Joelma ao lado de um cartão com foto ampliável ao clicar.
- **Galeria**: exibe cartões de fotos em grade (`grid-template-columns: repeat(3, 1fr)`).
- **Como funciona a ampliação no JS**:
  1. Seleciona todos os elementos `.retrato-destaque` e `.item-mural`.
  2. Ao clicar em um cartão, lê a `<img>` interna e o atributo `data-titulo`.
  3. Injeta `src`, `alt` e legenda no modal (`#modal-foto`) e adiciona a classe `.aberto`.
  4. Permite fechar pelo botão **Fechar** (`#btn-fechar-modal`) ou clicando fora do cartão no fundo escuro.

### 4. Melhores Sucessos com Voz Real da Joelma (`.faixas-grid` e `#video-frame`)
- Em vez de usar síntese de voz artificial, cada botão `.faixa-btn` guarda informações nos atributos `data-*`:
  - `data-titulo`: nome da música.
  - `data-trecho`: frase marcante exibida na legenda.
  - `data-video-id`: ID do vídeo oficial no YouTube.
  - `data-start`: segundo inicial para começar no trecho da música.
  - `data-url`: link direto para abrir no YouTube.
- **Função `tocarTrechoOficial(...)`**:
  - Monta a URL de incorporação (`https://www.youtube.com/embed/${videoId}?start=${start}&autoplay=1`).
  - Torna o `<iframe>` visível (`.visivel`), atualiza a legenda (`#player-legenda`) e exibe o link externo (`#link-yt-faixa`).

### 5. Quiz da Rainha do Calypso (`.quiz-card` e `perguntasQuiz`)
- **Estrutura de dados**: `perguntasQuiz` é um array de objetos, cada um contendo `pergunta`, `opcoes`, `correta` (índice da resposta certa) e `explicacao`.
- **Fluxo de execução**:
  - `renderizarPergunta()` atualiza o contador (`Pergunta X de Y`), o placar (`Pontos: N`), a largura da barra de progresso (`#barra-preenchida`) e cria os botões de opção dinamicamente.
  - `selecionarOpcao(idxEscolhido, botaoClicado)` bloqueia os botões da rodada, compara com `atual.correta`, aplica as classes `.correta` ou `.errada` e exibe a explicação.
  - Na última pergunta, calcula uma classificação de fã com base na pontuação final e exibe o botão **Jogar novamente** (`#btn-reiniciar`), que zera `indiceAtual` e `pontos`.

### 6. Enquete *"Você gosta da Joelma?"* e Destaque Final
- **Botão Sim (`#btn-sim-calypso`)**: exibe mensagem comemorativa em `#msg-enquete` e chama `tocarTrechoOficial(...)` para reproduzir o trecho de **Isso É Calypso**.
- **Botão Não (`#btn-nao-wiki`)**: exibe aviso e redireciona o navegador para `https://pt.wikipedia.org/wiki/Joelma` via `window.location.href`.
- **Destaque de Maior Sucesso**: botão em formato de pílula levando diretamente ao clipe de [Joelma - Voando Pro Pará](https://www.youtube.com/watch?v=wR3jqHayULY).

---

## 🚀 Como Publicar ou Atualizar no GitHub Pages

1. Salve o código atualizado como `index.html` na raiz do repositório.
2. Faça o *commit* e o *push* para a branch principal (`main`).
3. Em [Pages](https://github.com/pablo-felipe-reis/site-joelma-/settings/pages), confirme que a publicação está apontada para a branch e pasta corretas (`/(root)`).
4. Aguarde a atualização do build e abra https://pablo-felipe-reis.github.io/site-joelma-/ (use `Ctrl + F5` ou `Cmd + Shift + R` se o navegador mantiver cache antigo).
