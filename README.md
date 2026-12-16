# Escudo AdBlock (Chrome Manifest V3)

**Download rápido (Release):** [Baixar v1.0.0 (.zip)](https://github.com/vnz1nx/escudo-adblock-chrome/releases/latest)

![Preview de escudo-adblock-chrome](./docs/preview.png)

| Regras Personalizadas & Whitelist | Arquitetura Manifest V3 em 4 Camadas |
| :---: | :---: |
| ![Regras Personalizadas & Whitelist](./docs/preview-2.png) | ![Arquitetura Manifest V3 em 4 Camadas](./docs/preview-3.png) |


Extensão bloqueadora de anúncios, pop-ups, clickbait e rastreadores construída em **Chrome Manifest V3** nativo, sem bibliotecas externas.

## O que é

O **Escudo AdBlock** é uma extensão de privacidade e bloqueio de publicidade para Google Chrome, Edge e navegadores Chromium (Linux e Windows), combinando filtragem de rede nativa (`declarativeNetRequest`) com proteção cosmética e guarda contra redirecionamentos.

## Qual necessidade atende

Com a transição do Chrome para o **Manifest V3**, diversos bloqueadores tradicionais perderam eficiência ou passaram a exigir configurações complexas, enquanto sites continuam carregando anúncios invasivos no YouTube, widgets de clickbait, rastreadores e overlays transparentes de sequestro de clique (*pop-unders*). O projeto foi criado para oferecer um bloqueador leve, auditável e independente, pronto para rodar no Chrome sem dependências de terceiros.

## O que oferece

- **Bloqueio de rede nativo (`rules/ads-network.json`):** intercepta requisições de redes de anúncios (DoubleClick, Google Ads, Criteo, AdRoll, PubMatic, PropellerAds, PopAds, Adsterra e afins) antes mesmo do download.
- **Proteção dedicada para YouTube e YouTube Music (`rules/youtube-ads.json` + `content/youtube-*`):** limpa metadados publicitários (`adPlacements`, `playerAds`, `adSlots`), bloqueia endpoints de anúncios, oculta anúncios cosméticos no feed e aplica pulo automático como fallback.
- **Bloqueio de clickbait e pop-ups (`rules/native-clickbait.json` + `content/popup-guard.js`):** neutraliza widgets patrocinados (Taboola, Outbrain, MGID, Revcontent, Teads, etc.), camadas invisíveis de clique e aberturas abusivas via `window.open`.
- **Bloqueio de rastreadores (`rules/trackers.json`):** interrompe pixels e scripts comuns de rastreamento de terceiros.
- **Controle por site no popup:** painel limpo com tema claro/escuro automático para pausar o escudo em domínios específicos, alternar camadas e acompanhar o contador no badge.

## Como usar

### Requisitos
- Google Chrome, Microsoft Edge ou qualquer navegador Chromium (Ubuntu/Linux ou Windows).

### Instalação local (Modo Desenvolvedor)
1. Clone o repositório:
   ```bash
   git clone https://github.com/vnz1nx/escudo-adblock-chrome.git
   ```
2. Acesse `chrome://extensions` no navegador.
3. Ative o **Modo do desenvolvedor** (canto superior direito).
4. Clique em **Carregar sem compactação** (*Load unpacked*) e selecione a pasta `escudo-adblock-chrome` (contendo `manifest.json`).
5. Fixe o ícone do **Escudo AdBlock** na barra de extensões para gerenciar a proteção por site.

### Estrutura do projeto
- `manifest.json` — Definição Manifest V3, rulesets estáticos e scripts injetados.
- `background/service-worker.js` — Gerenciamento de whitelist por domínio, regras dinâmicas e badge.
- `rules/` — Listas JSON do `declarativeNetRequest` separadas por categoria.
- `content/` — Scripts cosméticos, proteção de YouTube/YT Music e guarda contra pop-ups.
- `popup/` — Interface de controle rápido das camadas.
- `scripts/generate-icons.mjs` — Script utilitário de geração dos ícones PNG.

## Decisões Técnicas & Aprendizados

- **Bloqueio nativo em `declarativeNetRequest` (Manifest V3):** executar o bloqueio de rede em 4 rulesets JSON independentes (`ads-network`, `youtube-ads`, `native-clickbait`, `trackers`) evita overhead de JavaScript em cada requisição e respeita integralmente as restrições do Manifest V3.
- **Separação de mundos (`world: "MAIN"` vs. isolado):** limpar metadados de anúncios no YouTube exige interceptação no contexto principal antes da inicialização do player, enquanto o bloqueio cosmético roda isolado com CSS/MutationObserver.
- **Zero dependências externas:** extensão totalmente auditável, leve e instalável em segundos via Release `.zip` ou código-fonte.

---

## Propriedade Intelectual e Direitos Autorais

**Copyright © 2026 Marcos Vinicius Goncalves Piedade (vnz1nxz). Todos os direitos reservados.**

Todo o código-fonte, arquitetura, design, interface e ativos originais deste projeto são de propriedade intelectual exclusiva de **Marcos Vinicius Goncalves Piedade (vnz1nxz)**. É proibida a cópia, redistribuição, modificação ou uso comercial/não comercial por terceiros sem autorização prévia e por escrito do titular. Consulte o arquivo [LICENSE](./LICENSE) para os termos completos.
