# 5 Towers — Edição Tabuleiro & Guilda P2P

Jogo de leilão e construção de torres (baseado no jogo de tabuleiro *5 Towers*):
110 cartas em 5 naipes, mercado de 5 cartas por rodada, lances de 1–5,
torres em ordem decrescente (15 → 0), `0` = telhado que dobra a torre,
`9` = coringa, `8` = salto sobre o `7`, pontuação triangular, brasões
(poder 1x por partida) e regras da casa (Turbo, Terremoto, Sabotagem).

Modos: **Solo contra bots** (2–4 jogadores, 3 dificuldades), **Passa-e-Joga
local** (2–4 no mesmo aparelho, com cortina de privacidade) e **Sala Online
P2P** (código de 4 letras, link `?room=XXXX`, até 4 jogadores).

Publicado em: https://ederdandan.github.io/5-towers/
Game Center: integração pronta (adaptador + entrada do `games.json`),
aplicação no hub pendente — ver "O que ainda falta testar de verdade".

## Análise resumida (do arquivo original)

O jogo original (2520 linhas, arquivo único) já tinha as regras certas e
completas — baralho de 110, pontuação triangular e IA com 3 níveis estavam
corretos e foram preservados. Os problemas estavam na rede, em alguns
detalhes de regras e no visual das cartas:

- P2P artesanal com `Peer` direto, sem versionamento de estado, sem
  heartbeat, sem retomada e sem tratamento de queda do anfitrião.
- QR Code falso (padrão pseudo-aleatório que nenhuma câmera lia).
- Terremoto, moedas e medalhas com lógica por aparelho, divergindo entre
  os jogadores online.
- Cartas com a torre desenhada em só 3 baldes (1–5, 6–10, 11–15): valores
  diferentes pareciam iguais, e os 5 naipes usavam o mesmo desenho.

## Decisão: motor-salas-p2p — sim, cabe

O jogo é *turn-based*, o estado é um JSON pequeno e totalmente público
(não há segredo: mercado, torres e lances são visíveis por todos), e o
modelo host-autoridade do motor encaixa perfeitamente: só o host aplica
ações e difunde `STATE` versionado; convidados mandam ações por
`sendProgress` e stickers por `sendCustom`.

O que o motor **não** resolve (e continua valendo aqui):

- **Segredo**: não há — todo o estado é público, então nada a esconder.
- **Latência**: jogadas dependem da conexão direta entre aparelhos
  (WebRTC via PeerJS); sem servidor, não há como garantir latência.
- **Brasão do convidado**: o perfil do motor só carrega nome/ícone/foto,
  então o convidado entra com o brasão Alvenaria; o host usa o escolhido
  no lobby.
- **Validação**: o host valida vez e fase antes de aplicar cada ação
  (`handleNetProgress` descarta ação fora da vez/fase); um cliente
  modificado ainda poderia mandar ações inválidas, mas elas são ignoradas.

Motor usado: `room-net.js` **v0.1.2** (vendored, idêntico ao repo
`ederdandan/motor-salas-p2p` — conferir com `diff -q`).

## Bugs corrigidos

### Críticos

1. **QR Code falso** — `renderCompactQRCodeSvg` gerava um padrão
   pseudo-aleatório a partir de um hash, sem nenhuma codificação QR real.
   Removido: a sala agora mostra o código de 4 letras + link direto
   (`?room=XXXX`, gerado pelo motor) com botões Copiar.
2. **Terremoto divergente** — antes cada aparelho abria o modal e aplicava
   o abalo com seu próprio `protectedIdx`. Agora só o host dispara
   (`gameState.earthquakePending` vai no `STATE`); cada jogador responde
   se protege (10 moedas, debitadas no próprio aparelho) via
   `sendProgress`; o host aplica a todos quando todos responderem ou
   após 20 s (com rearme do timer se o host migrar).
3. **Moedas e medalha premiando o host** — o bônus de +15 moedas do
   telhado `0` e a medalha de leilão de 5 cartas usavam `playerIdx === 0`
   no host. Agora: o host avisa via `sendCustom('reward')` e cada aparelho
   premia só o dono da jogada; a medalha guarda `won5CardAuctionBy` (id do
   jogador) e cada aparelho confere contra o seu jogador local; o prêmio de
   vitória e as medalhas de fim de jogo usam `localPlayerIdx()`.
4. **Demolir fora de hora** — demolir o topo não checava a fase: podia
   demolir em `bidding`/`selecting`/`sabotage`. Agora só na fase de
   construção (`selecting`), 1x por turno, e o host valida fase + vez +
   `demolishedThisTurn`.
5. **Bot na sabotagem sempre escolhia a carta 0** — agora escolhe a sobra
   menos útil (`chooseSabotageCard`: prefere carta que o bot não constrói
   e que poucos adversários aproveitam, desempate por valor baixo).
6. **Sem heartbeat/ressincronização/timeout** — lance perdido travava o
   turno para sempre. O motor dá heartbeat (5 s) + `SYNC_REQUEST`
   automático; foi acrescentado o botão **⟳ Ressinc.** no jogo online
   (convidado pede `requestSync()`, host reenvia `publishState()`).
7. **Entrar no meio da partida ficava preso no lobby** — o motor entrega
   o `STATE` atual a quem entra (espectador quando cheia/em andamento);
   o espectador vê o tabuleiro atualizado, sem jogar.

### Menores (encontrados e corrigidos junto)

8. **Convidado nunca via o fim de jogo** — `finishMatch` só rodava no
   host e o modal nunca abria nos convidados. O placar foi extraído para
   `showGameOverModal()` (1x por aparelho via `gameOverShown`): host via
   `finishMatch`, convidado via `renderBoard` ao receber `STATE` com
   `phase: 'gameover'`.
9. **Dica vazava para o STATE** — `hintIndices` ia no estado
   compartilhado. No P2P a dica agora é só local (`localHintIndices`).
10. **Revanche no P2P divergia** — cada aparelho remontava o baralho
    sozinho. Agora só o host remonta (`buildMatchState` + `startMatch`);
    o convidado aguarda; quem saiu da sala vira bot-proxy já na revanche.
11. **Sair da sala não fechava a conexão** — `exitToLobby` agora chama
    `net.leaveRoom()`; fechar o placar como host chama `net.endMatch()`.
12. **Manifest PWA em blob** — `injectPWAManifest()` criava um manifest
    em `blob:` sem ícones nem SW. Substituído por `manifest.json` real +
    `sw.js` + registro do Service Worker.
13. **Link de convite só `?sala=`** — o motor usa `?room=`; a entrada
    aceita os dois.
14. **Recarregar perdia a sala** — `tryResumeSavedRoom()` reabre a sala
    salva do host (token `REJOIN` do motor, até 2 h).

### Membro que cai (decisão)

**Bot-proxy** (mesmo padrão do Battle Wordle): quem cai no meio da
partida vira bot conduzido pelo host (`addProxyBot`, `proxy: true`) até
voltar — o `REJOIN` do motor remove o proxy e devolve o lugar. A
alternativa (pular o turno) foi descartada porque travaria o leilão
quando o jogador caído fosse o maior lanceiro.

## Cartas redesenhadas (`renderIllustratedCard`)

- Altura da torre cresce com o valor: 1 andar a cada 2 pontos
  (1–2 → 1 andar … 15 → 8 andares). Valores diferentes parecem diferentes.
- Silhueta própria por naipe: **Castelo** (ameias de pedra), **Pagode**
  (beiral curvo com pontas viradas), **Cristal** (ponta facetada),
  **Jardim** (cúpula de folhas), **Fortaleza** (cúpula dourada com
  pináculo) — e janelas com formato próprio em cada andar.
- Índices de canto nos dois cantos (o inferior girado 180°), moldura
  dourada interna + textura sutil, selos `0 • 2X TELHADO` / `9 • CORINGA` /
  `8 • SALTO +1` legíveis.
- Torres empilhadas também ficaram mais legíveis (tiras com valor, nome
  do naipe e ícone).
- Regras não mudaram — só o desenho.

## PWA

- `manifest.json` (nome 5 Towers, `standalone`, tema `#2a170c`, ícones
  192/512 + maskable), `sw.js` (cache `5-towers-v1`, `skipWaiting` /
  `clients.claim`, cache-first com fallback para `index.html`), ícones
  gerados por `gen-icons.py` (5 torres douradas sobre `#2a170c`).
- **Limitação honesta**: Tailwind, PeerJS e Google Fonts vêm de CDN e
  exigem rede na primeira carga; o SW guarda os arquivos locais, mas não
  pode garantir offline total dos CDNs. Após a primeira visita o jogo
  abre offline com os arquivos locais em cache (a parte online, claro,
  precisa de rede).

## Game Center

- Ponte injetada como primeiro script do `<head>` (entre
  `<!-- gc-bridge:start -->` e `<!-- gc-bridge:end -->`, gerada com
  `bridge/inject.mjs` do Game Center + `bridge-adapter-5-towers.js`).
- Adaptador (`bridge-adapter-5-towers.js`, também copiado para
  `game-center/bridge/adapters/5-towers.js`): semeia/atualiza
  `5towers_guild_profile_v1` (só `name`/`avatar`) a partir do perfil do hub
  (`gc={v:1,id,n,e,c,p}`); **nunca** apaga moedas, temas, lojinha ou
  medalhas. Perfil semeado pula o onboarding.
- Entrada para `games.json` em `game-center-entry.json` (pronta para aplicar
  no repo do Game Center — aplicação pendente): `slug: 5-towers`,
  `category: cartas`, `image: ../5-towers/icon-512.png`, `color: #2a170c`,
  `online: true`.

## Arquivos

| Arquivo | O quê |
|---|---|
| `index.html` | Jogo completo (motor + cartas novas + PWA + ponte GC) |
| `room-net.js` | motor-salas-p2p v0.1.2 vendored (idêntico ao original) |
| `manifest.json`, `sw.js` | PWA |
| `icon-192.png`, `icon-512.png` | Ícones (gerados por `gen-icons.py`) |
| `bridge-adapter-5-towers.js` | Adaptador do Game Center (cópia p/ o hub) |
| `game-center-entry.json` | Entrada pronta para o `games.json` do hub |

O arquivo original (`5_Towers_-_Edi__o_Tabuleiro___Guilda_P2P_50_27pc.html`)
não foi alterado.

## Validação feita

- `node --check` nos 2 scripts inline do `index.html` e no `room-net.js`.
- `diff -q` do `room-net.js` vendored contra o motor: idêntico.
- Teste Node (`/tmp/test5t.js`, não commitado): **40/40** — baralho 110
  (distribuição 2x/1x por naipe, ids únicos), 12 regras de empilhamento
  (0/9/8/alvenaria), pontuação triangular (telhado dobra, entulho −1),
  cartas (andares = `ceil(valor/2)`, 4/4 naipes distintos, selos, índices,
  moldura) e IA escolhendo jogada útil.
- Adaptador GC testado em Node: semeia do hub, não sobrescreve no acesso
  direto, foto do hub vence e moedas são preservadas.
- `manifest.json` e `game-center-entry.json`: JSON válido; `sw.js`
  referencia só arquivos existentes; ícones PNG 192/512 válidos.
- `grep`: zero restos do P2P artesanal (`myPeerId`, `p2pRole`, `sendP2P`,
  `renderCompactQRCodeSvg`, `injectPWAManifest`, `new Peer(`).
- Servidor local + `curl`: 200 em `/`, `index.html`, `room-net.js`,
  `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`,
  `bridge-adapter-5-towers.js`, `game-center-entry.json`; `/` contém
  a `gc-bridge`.

## O que ainda falta testar de verdade

- **P2P real entre dois celulares** (criar sala, entrar, jogar uma
  partida inteira, queda do anfitrião com migração, queda de convidado
  com bot-proxy e volta com REJOIN).
- **Instalação PWA no celular** (instalar pela tela inicial, abrir
  offline após a primeira visita).
- **Fluxo hub → JOGAR → perfil dentro do jogo** (nome/avatar do hub
  aparecendo na mesa sem passar pelo onboarding).
- Visual das cartas conferido por asserts em Node, não por screenshot
  (não havia navegador neste ambiente).
