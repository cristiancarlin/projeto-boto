# Boto
Um adaptador de interfaces web, melhorando a usabilidade de páginas à partir de limitações e gostos do usuário

### Como instalar e utilizar o Boto (sem Terminal/CMD)
Para quem não vai compilar o projeto, use a pasta pronta disponibilizada no Google Drive:

1. Acesse a pasta do Drive: [Boto — instalação e tutorial](https://drive.google.com/drive/folders/1ZdRIvHFXoY4RY7XhrxT-mT9TAJGaqriu?usp=drive_link)
2. Baixe o arquivo da extensão (por exemplo `Boto-extensao.zip`) e, se houver, o tutorial de execução/instalação que está na mesma pasta.
3. Extraia o `.zip` em uma pasta no computador (ex.: `Boto-extensao`).
4. No Google Chrome, abra `chrome://extensions/`.
5. Ative o **Modo do desenvolvedor** (*Developer mode*), no canto superior direito.
6. Clique em **Carregar sem compactação** (*Load unpacked*)
    - Selecione a pasta extraída (a que contém o `manifest.json`).
7. A extensão **Boto** deve aparecer na lista; fixe o ícone na barra do Chrome, caso não esteja.

Siga o tutorial que está no Drive para os passos visuais e detalhes de uso. Sempre que a extensão for atualizada no Drive, baixe o arquivo de novo, extraia por cima (ou em pasta nova) e clique em **Atualizar** (*Reload*) / **Update** em `chrome://extensions/`.

### Como rodar o projeto (desenvolvimento):
1. Abra o terminal dentro da pasta do projeto e rode os seguintes comandos:
    - `npm install`
    - `npm run build`
2. Após rodar o comando `npm run build`, uma pasta chamada `dist` será criada dentro do diretório do projeto (ela contém todo o código para que a extensão funcione no navegador).
3. Para instalar a extensão no navegador, abra a página de gerenciamento de extensões no Google Chrome (`chrome://extensions/`), ative o **Modo do desenvolvedor** (*Developer mode*) e carregue a pasta `dist`.

### Estrutura do projeto (principais arquivos):
- `src/popup/popup.js` (contém o código da interface da extensão, utiliza ReactJS e o Design System Bold para sua construção, além de Sass para a estilização)
- `src/contentscript/contentscript.js` (contém todo o código que serve para realizar a interação com o site)
- `src/background/background.js` (serve para salvar os dados e realizar a comunicação entre o contentscript e o popup)

Para mais informações sobre a estrutura de uma extensão, visite a página da **Google Developers**, que fala sobre extensões (https://developer.chrome.com/docs/extensions/).
Site do Bold: https://bold.bridge.ufsc.br/pt/
