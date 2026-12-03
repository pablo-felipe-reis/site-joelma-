# Joelma — Página de Fã

Página web interativa dedicada à cantora paraense **Joelma**, construída com **HTML5, CSS3 e JavaScript**, reunindo biografia, foto de palco, lista de sucessos e botões interativos com resposta na tela e link para o YouTube.

## Como ver no navegador funcionando

### 1. Abrindo diretamente ou por servidor local (na sua máquina)
- **Arquivo local:** abra o arquivo `index.html` diretamente no seu navegador (Chrome, Edge, Firefox etc.) clicando duas vezes nele ou usando o caminho local:
  - `file:///caminho/para/seu-projeto/index.html`
- **Servidor local (recomendado para evitar bloqueios de caminhos/assets):** na pasta do projeto, execute um dos comandos abaixo e abra o endereço indicado no terminal:
  - **Com Python:**
    ```bash
    python -m http.server 8000
    ```
    Acesse no navegador: `http://localhost:8000` (ou `http://localhost:8000/index.html`)
  - **Com Node.js:**
    ```bash
    npx serve
    ```

### 2. Publicando e acessando online pelo GitHub Pages
Se você criar um repositório no GitHub (por exemplo, `site-joelma` na conta `pablo-felipe-reis`) e ativar o **GitHub Pages** na branch `main` (pasta `/root`):
- **URL do site publicado:** `https://pablo-felipe-reis.github.io/site-joelma/`
- **Repositório de referência:** [site-anitta](https://github.com/pablo-felipe-reis/site-anitta)

> **Observação:** como eu não crio repositórios nem ativo o GitHub Pages diretamente na sua conta do GitHub, basta subir esses arquivos para o seu repositório e ativar o **Pages** em *Settings → Pages* para a URL `https://pablo-felipe-reis.github.io/<nome-do-repositorio>/` ficar ativa no navegador.

## O que a página contém

- **Biografia:** apresentação sobre a trajetória da artista, potência vocal, coreografias, figurinos e shows.
- **Imagem e lista de sucessos:** exibe `imagem/joelma-image.jpg` e destaca músicas como *Voando pro Pará*, *Cavalo Manco*, *A Lua Me Traiu*, *Dançando Calypso* e *Isso É Calypso*.
- **Botões interativos (`#sim`, `#nao`, `#video-btn` e `#resposta-fa`):** respondem ao clique exibindo mensagens na tela e abrem uma busca de vídeo oficial da Joelma no YouTube em nova aba.

## Estrutura sugerida do projeto

```text
├── index.html            # Estrutura HTML, estilos visuais e elementos interativos
├── CSS/
│   └── styles.css        # Folha de estilos externa (opcional, se separar o CSS)
├── script/
│   └── index.js          # Lógica dos botões #sim, #nao e #video-btn
├── imagem/
│   └── joelma-image.jpg  # Foto da Joelma exibida na página
└── README.md             # Documentação do projeto
```