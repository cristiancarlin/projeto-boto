# Desenvolvimento do Boto em relação ao projeto original

Documento consolidado a partir das anotações locais das funcionalidades (máscara, Bionic Reading, silenciar mídias, temporizador, ocultação automática, reload e scroll da Interface).  
**Não** inclui o detalhamento de testes unitários, manual de instalação nem roteiro de regressão.

---

## 1. Contexto

O **Boto** original (Souza e Bagatini, 2020) é uma extensão Chrome de acessibilidade que adapta páginas web conforme o perfil do usuário (brilho, contraste, zoom, espaçamento, ruído/propagandas, daltonismo, clique automático, cookies, formulário de perfil e controle de voz).

Este trabalho de TCC **manteve a arquitetura e as funcionalidades antigas** e acrescentou opções novas na aba **Extras**, além de correções necessárias para o código rodar de forma estável em sites reais (G1, YouTube, UOL, etc.).

Crédito na interface (aba Extras):

> Desenvolvido por (Souza e Bagatini, 2020), atualizado em 2026

---

## 2. O que foi preservado do original

| Parte | Situação |
|---|---|
| Arquitetura popup + background + content script | Mantida |
| Abas Interface / Perfil / Extras | Mantidas (Extras ampliada) |
| Brilho, contraste, zoom, espaçamento | Mantidos |
| Esconder imagens / propagandas | Mantidos |
| Daltonismo (Protanopia, Deuteranopia, Tritanopia) | Mantido; só o **loop de reload** foi corrigido |
| Clique automático, aumentar tamanho da extensão, cookies | Mantidos |
| Formulário de perfil e mapeamento perfil → settings | Mantidos (extras manuais passam a ser zerados no “Restaurar”) |
| Controle de voz | Mantido e **estendido** com novas palavras |
| Manifest V3, Bold UI, Sass | Mantidos / ajustados conforme o ambiente atual |

---

## 3. Visão geral do que foi criado e ajustado

```
Projeto original (2020)
        |
        +-- Novas funcionalidades (Extras)
        |     • Máscara de leitura
        |     • Silenciar e pausar mídias
        |     • Bionic Reading
        |     • Cronômetro de navegação
        |     • Ocultação automática do cronômetro
        |
        +-- Ajustes no código existente
        |     • Reload em loop (daltonismo)
        |     • Labels dos sliders na rolagem da Interface
        |     • Restaurar configurações (extras manuais)
        |     • Comandos de voz ampliados
        |     • Crédito na UI
        |
        v
Boto atualizado (2026)
```

---

## 4. Novas funcionalidades

### 4.1 Máscara de leitura

**Onde:** Extras → *Ativar máscara de leitura que segue o cursor*  
**Arquivo novo:** `src/contentscript/functions/reading-mask.js`

Faixa horizontal clara que acompanha o cursor; o restante da página é escurecido por `box-shadow`. Não bloqueia cliques (`pointer-events: none`).

**Integração com o original:** mesmo fluxo das opções antigas — checkbox no popup → `settingsData` → content script liga/desliga.

**Principais ajustes na implementação:**

| Problema | Solução |
|---|---|
| Anúncios em iframe criavam “duas máscaras” | Faixa só no frame principal; iframes enviam posição via `postMessage` |
| Faixa poderia bloquear links | `pointer-events: none` |
| Desligar precisava limpar a tela | `disableReadingMask()` remove elemento e listeners |

**Voz:** “marcar/ativar máscara”, “máscara de leitura”, “desmarcar máscara”.

---

### 4.2 Silenciar e pausar mídias

**Onde:** Extras → *Silenciar e pausar mídias da página*  
**Arquivo novo:** `src/contentscript/functions/mute-pause-media.js`

Pausa e silencia `video`/`audio` da página (incluindo Shadow DOM). Ao desmarcar, tenta restaurar o estado anterior de cada mídia.

**Principais ajustes:**

| Problema | Solução |
|---|---|
| Mídia criada depois do clique | `MutationObserver` |
| Site tenta tocar de novo | listener em `play` |
| Página “piscando” (play→pause em loop) | não reprocessar mídia já silenciada; `pause()` só se ainda estiver tocando |
| Conteúdo em iframe | cada frame trata a própria mídia (`all_frames`) |

**Voz:** “marcar/ativar mídia”, “silenciar”, “pausar”, “desmarcar mídia”.

---

### 4.3 Bionic Reading

**Onde:** Extras → *Ativar Bionic Reading (primeira letra em negrito)*  
**Arquivo novo:** `src/contentscript/functions/bionic-reading.js`

Percorre **nós de texto** (`TreeWalker`), envolve cada palavra e coloca a primeira letra em negrito. Links continuam clicáveis (`pointer-events: none` nos spans).

**Por que não foi “só negritar a página”:** reescrever `innerHTML` quebraria links e scripts. A solução opera só em texto.

**Principais ajustes (testes em sites como o G1):**

| # | Problema | Solução |
|---|---|---|
| 1 | Quebrar links | Só nós de texto; `<a>` permanece |
| 2 | Aplicar duas vezes | Ignorar nós já marcados + flag `applying` |
| 3 | Conteúdo que nasce depois | `MutationObserver` |
| 4 | Restaurar ao desmarcar | Remover spans e `normalize()` |
| 5 | Campos / código | Pular `INPUT`, `TEXTAREA`, `CODE`, `PRE`… |
| 6 | Clique no span | `pointer-events: none` |
| 7 | Acentos | regex Unicode `\p{L}` |
| 8 | Espaço no meio da palavra (flex/gap) | wrapper `.boto-bionic-word` |
| 9 | Título já negrito “não mudava” | letra `800` / resto `400` + variation settings |
| 10–11 | CSS do site anulava o negrito | peso **inline** com `!important` |
| 12 | `contenteditable` genérico escondia artigo | não bloquear container genérico |
| 13 | Números destoaavam | incluir `\p{N}+` |
| 14–15 | Loop tipo F5 com React | cooldown; não reaplicar só porque o site removeu os spans |

**Voz:** “marcar/ativar bionic”, “bionic reading”, “negrito”.

---

### 4.4 Cronômetro de navegação

**Onde:** Extras → *Ativar cronômetro de navegação*  
Com a opção ligada, o relógio **hh:mm:ss** aparece na aba **Interface** (acima do Brilho) e também na página.

**Arquivos novos:**

- `src/contentscript/functions/navigation-timer.js`
- `src/popup/src/components/NavigationTimer.jsx`

**Principais ajustes:**

| Problema | Solução |
|---|---|
| Popup fecha ao clicar no site | mesmo tempo também na página |
| Relógio em cada anúncio (iframe) | só no frame principal |
| F5 zerava o tempo | início em `chrome.storage.local` (`navigationTimerStartedAt`) |
| Overlay comia cliques | `pointer-events: none` (sem auto-hide) |
| Leitor de tela anunciava cada segundo | `aria-live="off"` |
| Desmarcar precisava zerar | apaga o timestamp; próxima marcação começa em `00:00:00` |
| Bionic negritava o relógio | exclusão por `id` / `data-boto` |

**Voz:** “cronômetro”, “temporizador”, “timer”, “relógio”.

---

### 4.5 Ocultação automática do cronômetro

**Onde:** Extras → opção secundária (só aparece com o cronômetro ligado):  
*Ocultar automaticamente o cronômetro na página (aparece ao passar o mouse)*

**Campo:** `navigationTimerAutoHide`

| Situação | Comportamento |
|---|---|
| Auto-hide desligado | `hh:mm:ss` sempre visível; sem interceptar cliques |
| Auto-hide ligado | após ~3 s vira círculo (~36 px); hover expande; mouse sai → colapsa em ~1,2 s |

Se o cronômetro for desligado, a ocultação automática também é desmarcada.

---

## 5. Ajustes no código já existente

### 5.1 Reload em loop nas páginas

**Sintoma:** YouTube, UOL, G1 “recarregando sozinhos” com a extensão ligada.

**Causa (daltonismo antigo):**

- `case 0` fazia `location.reload()` e o flag `alreadyReloaded` era limpo em `TYPE_NAVIGATE`;
- constantes usam `'Não'` e o mapper grava `0` — parecia mudança a cada carga.

**O que mudou (sem remover o daltonismo):**

- não limpar o flag logo após o reload de restauração;
- tratar `'Não'` e `0` como o mesmo estado.

Arquivos: `domUtils.js`, `contentscript.js`.

---

### 5.2 Textos dos sliders na barra de rolagem (Interface)

**Sintoma:** com o cronômetro ativo, ao rolar a Interface os textos “padrão” / “-2%” ficavam fixos na tela.

**Causa:** `position: absolute` sem âncora dentro da área que rola.

**Correção:** valor no fluxo normal do layout, acima do slider (`OptionsItem.jsx` + `popup.sass`).

---

### 5.3 Restaurar configurações e as novas extras

**Sintoma:** ao clicar em *Restaurar configurações*, máscara, Bionic, cronômetro etc. podiam continuar ativos.

**O que foi feito:**

- o mapper do perfil **zera** extras manuais (`readingMask`, `mutePauseMedia`, `bionicReading`, `navigationTimer`, `navigationTimerAutoHide`, `colorLegend`);
- o popup desliga esses estados na hora, espera o background e sincroniza a página;
- remove `navigationTimerStartedAt`.

Arquivos: `userSettingsMapper.js`, `Popup.js`.

---

### 5.4 Comandos de voz ampliados

Além dos comandos antigos (brilho, contraste, abas, perfil…), o interpretador (`valuesTreatment.js`) passou a reconhecer as extras e sinônimos novos, por exemplo:

- **ativar** (equivalente a marcar)
- **bionic reading** / **negrito**
- **pausar** / **silenciar** (mídia)
- **máscara de leitura**
- **cronômetro** / **temporizador** / **timer** / **relógio**

A dica na UI menciona “marcar”, “ativar” ou “desmarcar”.

---

### 5.5 Outros pontos de integração com o original

| Tema | O que foi feito |
|---|---|
| Constantes duplicadas | Novas flags em `src/shared/constants.js` **e** `src/popup/src/utils/Constants.js` (popup é app separado) |
| Content script | `contentscript.js` liga/desliga cada extra no mesmo padrão das opções antigas |
| Operações pesadas | contraste pesado só no frame principal (evita travar/piscar em iframes) |
| Mensagens | garantia de que mudanças do popup alcancem também o contexto necessário das páginas |

---

## 6. Arquivos novos (resumo)

| Arquivo | Função |
|---|---|
| `src/contentscript/functions/reading-mask.js` | Máscara de leitura |
| `src/contentscript/functions/mute-pause-media.js` | Silenciar/pausar mídias |
| `src/contentscript/functions/bionic-reading.js` | Bionic Reading |
| `src/contentscript/functions/navigation-timer.js` | Cronômetro na página + auto-hide |
| `src/popup/src/components/NavigationTimer.jsx` | Cronômetro na aba Interface |

---

## 7. Arquivos do original que foram alterados (resumo)

| Arquivo | Motivo principal |
|---|---|
| `src/popup/src/Popup.js` | Checkboxes das extras, cronômetro na Interface, restore, crédito, voz |
| `src/popup/src/popup.sass` | Estilos do cronômetro, crédito, labels dos sliders |
| `src/popup/src/components/OptionsItem.jsx` | Labels dos sliders no fluxo do scroll |
| `src/popup/src/components/VoiceControl.jsx` | Ações de voz das extras |
| `src/popup/src/utils/valuesTreatment.js` | Novas palavras-chave de voz |
| `src/popup/src/utils/Constants.js` | Defaults das novas opções |
| `src/shared/constants.js` | Defaults das novas opções |
| `src/contentscript/contentscript.js` | Liga/desliga extras; equivalência `'Não'`/`0` |
| `src/contentscript/utils/domUtils.js` | Correção do loop de reload do daltonismo |
| `src/background/utils/userSettingsMapper.js` | Restore zera extras manuais |

---

## 8. Texto curto para o TCC (visão geral)

> Partindo do Boto original (Souza e Bagatini, 2020), este trabalho manteve a estrutura da extensão e as adaptações clássicas de interface, e acrescentou quatro recursos na aba Extras: máscara de leitura, silenciamento/pausa de mídias, Bionic Reading e cronômetro de navegação (com ocultação automática opcional). Cada recurso segue o fluxo já existente da extensão (popup → armazenamento → content script). Durante a validação em páginas reais foram necessários ajustes específicos — por exemplo, uma única máscara sobre iframes, prevenção de loops no Bionic e no silenciamento de mídia, persistência do tempo do cronômetro e correção de um reload em loop ligado ao daltonismo — sem remover o comportamento original das funcionalidades legadas. O controle de voz e o botão de restaurar configurações foram atualizados para contemplar as novas opções.

---

## 9. Fontes usadas neste consolidado

Documentos locais (exceto testes unitários, manual de instalação e testes de regressão):

- `MASCARA-DE-LEITURA.md`
- `BIONIC-READING.md`
- `TEMPORIZADOR-NAVEGACAO.md`
- `TEMPORIZADOR-OCULTACAO.md` / `cronometro-ocultacao-automatica.md`
- `RELOAD-PAGINAS.md`
- `INTERFACE-SCROLL.md`

*(O arquivo `SILENCIAR-MIDIAS.md` estava vazio; a seção correspondente foi preenchida com base no código e nos comentários de implementação em `mute-pause-media.js`.)*

Este arquivo é documentação local do TCC e permanece fora do Git (`*.md`, exceto `README.md`).
