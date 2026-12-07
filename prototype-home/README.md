# Prototype Home — V1.1

Protótipo local da direção criativa recebida em 06/12/2026. Revisão visual e
funcional pelo fundador pendente. Não substitui a página principal.

## Acesso e publicação

- Entrada local: `/prototype-home/`.
- Perspectiva compartilhável: `/prototype-home/?perspective=canvas` (também
  `heartspace`, `beats`, `travels` e `docs`). Retorno/avanço usa History API.
- Para prévia, servir o Website com um servidor HTTP local e abrir essa rota.
- Nenhum link foi adicionado ao Website atual. Nenhum deploy foi realizado.
- `noindex,nofollow` evita indexação por agentes cooperativos; **não restringe
  acesso**. Este diretório é estático e não deve ser publicado antes da definição
  e validação da proteção de acesso no servidor/hosting.
- O briefing pretende `https://heartspace.com/prototype-home`; o Website local
  referencia `heartspace.tools`. Domínio, roteamento e proteção no ambiente real
  precisam ser confirmados antes da disponibilização. Não houve alteração de DNS,
  autenticação, sessão, configuração do hosting ou contratos.

### Encaminhamento humano ao Master antes de disponibilizar

Objetivo: disponibilizar esta prévia apenas a membros autorizados do estúdio.
Componentes: rota estática `/prototype-home/`, hosting e eventual mecanismo de
identidade existente. Interface afetada: decisão de autorização do acesso à rota
**e aos seus arquivos**. Evidência: a integração de conta consultada descreve Auth
e estúdios, mas não estabelece uma regra de acesso para este protótipo. Risco:
publicar os arquivos estáticos os tornaria acessíveis sem uma proteção externa.
Proposta: definir a audiência e reutilizar uma proteção no servidor/hosting,
sem adotar um bloqueio apenas no navegador. Decisão necessária: domínio efetivo,
quem pode acessar e mecanismo de autorização. Não houve comunicação automática
com o Master. A implementação local está disponível independentemente disso.

## Organização e materiais substituíveis

- `index.html`: estrutura institucional, Hero e imagens independentes da exploradora/nave;
  narrativa provisória na mesma região e um único losango-personagem.
- `prototype.css`: composição, responsividade, movimento e estados visuais.
- `prototype.js`: textos por perspectiva (`tools`), cenas (`scenes`), sala
  compartilhada (`worldSVG`), goblin, criaturas e síntese musical provisória.
- O Hero usa os três PNGs fornecidos em `../assets/arts/`, sem modificar os arquivos.
  As demais demonstrações usam blocagens SVG no código, substituíveis por arte final.
  O logotipo institucional é o asset existente do Website.
- Sem dependências adicionais, fontes externas ou chamadas ao backend. O link
  Entrar conduz à conta existente sem consumir ou alterar a sessão.
- Aprender é uma prévia contextual; Galeria indica indisponibilidade. O convite
  leva à experiência local: distribuição e acesso real às ferramentas ficam abertos.

## Experiências

- Heartspace: sala explorável, decomposição visual e falas provisórias. A dimensão
  sonora é explicada visualmente; o áudio interativo está na perspectiva Beats.
- Canvas: goblin, reprodução/pausa, scrub de 120 quadros em quatro segundos,
  desenho esquemático, construção, rig e animação. Não reproduz a interface real.
- Beats: quatro vozes sintetizadas com relógio compartilhado, mute individual,
  volume e animações. Áudio inicia exclusivamente após ação explícita; para ao
  trocar de perspectiva, ocultar a aba ou sair. Voltar exige nova ação.
- Travels: sala 2D compacta, movimento com teclado ou botões, limites da sala e
  controle de vegetação, cristais, luz/partículas e estrutura; sem objetivos.
- Docs: três falas editáveis, atualização imediata na cena, anterior/próxima,
  indicação da fala ativa e restauração. Texto tratado como texto, sem HTML.
- A narrativa do Hero preserva a cena durante trocas de perspectiva, permite sair
  e retomar, e mostra a composição original na última cena antes da conclusão.
- O losango alterna entre Hero, retorno ao topo e convite final; uma seta assume
  o retorno no encerramento. Apenas um elemento representa o personagem.
- Preferência de movimento reduzido remove animações e transições CSS. A animação
  do goblin só roda quando solicitada; os controles permanecem operáveis.
- Dados de demonstração existem apenas na memória desta aba; recarregar restaura
  os padrões. Nenhuma gravação, publicação ou telemetria é realizada.

## Validação executada

- Verificação sintática de JavaScript com `node --check`: passou.
- Navegador local: Hero desktop e seletor visível na primeira tela observada;
  narrativa iniciada manualmente, persistência da segunda cena ao trocar de
  perspectiva, última cena e conclusão; troca das cinco perspectivas.
- Docs: edição refletida imediatamente, navegação entre falas e restauração.
- Canvas: reprodução com avanço da timeline; pausa, scrub e seleção de rig acionados.
- Beats: estado inicial silencioso, ativação, mute/reativação de percussão,
  desligamento e retorno à perspectiva com áudio desligado. Qualidade sonora
  e precisão musical perceptiva não foram avaliadas por escuta humana.
- Travels: movimento por botão e teclado (posição confirmada), vegetação e
  estrutura alternadas (classes/estados confirmados).
- Histórico: retorno do navegador restaurou Beats após Travels. Abertura direta
  em Docs funcionou. Tecla direcional no seletor selecionou Travels.
- Viewport móvel 390 × 844: Hero, editor, cena final e encerramento inspecionados.
  Overflow do editor corrigido; nova leitura: largura do documento 377 px em
  viewport de 390 px (barra vertical ocupa a diferença).
- Ainda pendentes: validação do fundador, outros navegadores/dispositivos,
  avaliação humana de áudio e acessibilidade, coreografia final, arte definitiva,
  domínio real e teste funcional da autorização no hosting. Login/callback não
  foram alterados nem exercitados com contas reais.

## V1.1 — composição artística do Hero

Exploradora ampliada e orientada para o centro; nave menor, dessaturada e atenuada
em plano secundário; estrelas esparsas e atmosfera neutra sem painel delimitador.
Os três elementos têm movimentos CSS independentes. A preferência de movimento
reduzido desativa esses movimentos, inclusive a reação musical do novo losango.
A imagem do losango ocupa o mesmo botão contextual existente: não há duplicação.

Escala e posição estão nas variáveis `.hero-art` (`--explorer-*`, `--ship-*`),
na âncora `#hero-mascot-anchor` e em `.mascot.in-hero`. A orientação da exploradora
é a original da imagem fornecida. Textos, seletor e demais experiências preservados.
Nenhuma mudança em contratos, backend, autenticação ou Website principal.

Validação V1.1: sintaxe JavaScript aprovada; três PNGs carregados no navegador;
Hero conferido em desktop (1128 px) e celular (390 × 844), sem excesso de largura;
animações independentes confirmadas pelos estilos computados. Retorno ao topo
com o novo losango e quarta cena narrativa com a composição artística conferidos.
Um único `#mascot` confirmado no documento. Avaliação artística pelo fundador
continua pendente; nenhuma publicação realizada.

## Ajuste pontual subsequente — nave, texto e logo

- Removida a chamada superior do Hero; o bloco restante alinha-se pelo centro
  vertical da região existente, sem alterar seletor ou demais regiões.
- Nave em `29.25%` da largura do Hero (antes `39%`, redução aproximada de 25%),
  deslocada para cima/direita e com opacidade/saturação reduzidas para profundidade.
- Logo: causa encontrada no protótipo era `.brand img { filter: invert(1) }` sobre
  um SVG que já traz fundo preto e desenho branco. O filtro invertia o fundo e o
  desenho juntos, criando aparência dependente da renderização do filtro externo
  ao SVG. Removido o filtro; mantido o recurso SVG original e a caixa preta que
  se integra ao fundo escuro. Chromium confirmou o carregamento (150 px intrínsecos,
  29 px CSS) e a exibição do desenho branco no fundo escuro. Não houve erro de
  console observado. Estilos dos símbolos futuros são independentes (`.tool-icon`);
  a regra `.brand img` não os atinge.
- Firefox não estava disponível como navegador controlável nesta sessão; sua
  validação visual e de console permanece pendente. A causa acima foi identificada
  estaticamente e corrigida, mas a correção ainda precisa ser confirmada no Firefox.


## V1.2 — logo e posição da nave

A nave mantém escala, saturação e opacidade; apenas sua posição horizontal passa
para a esquerda, acima do losango/notebook e separada do cabelo.
A chamada superior permanece removida.

`logo-inverted.svg` é uma cópia vetorial colorida diretamente da geometria de
`assets/icons/logo.svg`: fundo branco e traços pretos, sem filtro CSS. O original
não foi modificado. A regra da marca permanece isolada em `.brand img`; não se
estende a `.tool-icon`. Chromium confirmou o recurso e exibiu a variante.

A causa no Firefox não pôde ser confirmada diretamente: Firefox não aparece entre
os navegadores disponíveis nesta sessão, e a tentativa de abrir uma aba Firefox
foi recusada por indisponibilidade. A hipótese anterior sobre `filter: invert()`
não constitui evidência suficiente da causa efetiva. Portanto a inspeção do erro
no Firefox, a confirmação visual da variante e a aprovação cruzada Chromium +
Firefox seguem pendentes; V1.2 não deve ser considerada validada até essa conferência.

## Refinamento do seletor

No desktop, margem superior de `-50px` aproxima o seletor sem alterar as dimensões
ou o alinhamento interno do Hero. A opção ativa usa uma superfície monocromática
discreta com cor seletiva no símbolo/nome; opções inativas recebem estado tonal
no hover. A régua de seleção foi removida. Cada botão flexível mantém toda a sua
caixa clicável, com foco visível por teclado. A compactação sticky preserva os
estados, com altura reduzida ao rolar; no celular a margem de elevação não se aplica.

Verificação local: seletor desktop inicia 50 px antes do final geométrico do Hero;
linha ativa ausente; superfície ativa e hover presentes; foco e navegação por seta
selecionaram Canvas com contorno visível; CSS compactado foi observado após a
rolagem. Header, Hero e outras regiões não foram editados nesta etapa.

## Símbolos do seletor — materiais fornecidos pelo fundador

Os cinco símbolos do seletor são SVGs inline. Os caminhos e `viewBox` foram
copiados dos arquivos-fonte em `assets/icons/` sem mudar a geometria; preenchimentos
visíveis usam `currentColor`. Heartspace usa a geometria da variante
`heartspace_alt_logo.svg` e permanece monocromático em tom neutro. A logo do header
é um recurso separado e não participa desta família de símbolos. As caixas mantêm
presença proporcional e são reduzidas no estado compacto.

Na validação anterior, Chromium mostrou os quatro símbolos inline corretamente.
Firefox não estava disponível, então a compatibilidade não foi confirmada. Após a
padronização V1.5, conferir novamente o primeiro carregamento e os estados amplo e
compacto no Chromium; a confirmação visual em Firefox continua pendente.

## Prototype V1.4 — compatibilidade SVG

Causa técnica mais provável e diretamente demonstrável no código: os ícones eram
aplicados por `mask` CSS apontando para arquivos SVG externos; a cor era aplicada
como `background-color` no elemento mascarado. Isso depende da interpretação de
máscara SVG externa pelo navegador e combina a busca do recurso, o modo da máscara
e seu canal alfa/luminância. A logo que funciona é um `<img>` comum de um SVG já
preenchido; não usa máscara. Não há evidência coletada no Firefox/console nesta
sessão, então a atribuição é hipótese técnica, não diagnóstico confirmado.

Substituição V1.4: os caminhos dos quatro símbolos de ferramenta foram embutidos
no HTML com `fill="currentColor"`. V1.5 completa a família incorporando também o
caminho da variante Heartspace inline. Os cinco preservam seus `viewBox`, caminhos,
proporções e atributos geométricos originais; as fontes em `assets/icons/` não são
alteradas. O preenchimento herdado do botão mantém inativos monocromáticos e aplica
a cor própria da ferramenta selecionada; Heartspace usa tom neutro.

Chromium conferido em desktop, compacto e viewport 390 px; caminhos inline visíveis,
cores selecionadas/inativas e ausência de overflow horizontal observadas. Firefox
continua indisponível para este agente. Não declarar correção confirmada até teste
visual nesse navegador.

### Diagnóstico no Firefox

1. Inicie o preview local a partir da pasta `website`: `python3 -m http.server 4173 --bind 127.0.0.1`.
2. No Firefox, abra `http://127.0.0.1:4173/prototype-home/`.
3. Abra Ferramentas do Desenvolvedor (`F12`), guia **Console**, limpe mensagens,
   recarregue a página e copie erros/avisos que mencionem SVG, CSP ou estilos.
4. Na guia **Rede**, marque **Desativar cache**, recarregue e confirme HTTP 200 para
   `prototype.css` e `prototype-home/logo-inverted.svg` (logo do header). Nenhum
   arquivo SVG de símbolo deve ser requisitado: os cinco já estão inline no HTML.
5. No Console, execute e copie o retorno:
   `({symbols:[...document.querySelectorAll('.selector .symbol-art')].map(s=>({class:s.parentElement.className,paths:s.querySelectorAll('path').length,fill:getComputedStyle(s.querySelector('path')).fill,box:s.getBoundingClientRect().toJSON()})),headerLogo:{src:document.querySelector('.header .brand img').currentSrc,loaded:document.querySelector('.header .brand img').naturalWidth}})`
6. Registre uma captura do seletor no estado amplo e outra após rolar até o seletor
   ficar compacto. Inclua versão do Firefox e as mensagens do Console ao encaminhar.

## Complemento V1.4 — variante Heartspace no seletor

A variante Heartspace foi incorporada inline mantendo os caminhos originais de
`assets/icons/heartspace_alt_logo.svg`; o header continua usando
`prototype-home/logo-inverted.svg`. Como as formas SVG usam `currentColor`, a
opção inativa recebe o tom monocromático neutro e a ativa permanece neutra branca.
As dimensões do símbolo acompanham a caixa dos demais itens (52 px ampla, 28 px
compacta desktop e 25 px compacta em telas estreitas). O arquivo-fonte e sua
a geometria foram preservados.

## Padrão para novos símbolos — V1.5

1. Mantenha o SVG original do fundador intacto em `assets/icons/`.
2. Copie para a opção correspondente o `viewBox` e todos os elementos geométricos
   (`path`, `rect`, `circle` etc.) como filhos de um `<svg class="symbol-art">`
   inline no HTML do protótipo. Preserve coordenadas, transformações, regras de
   preenchimento e proporções.
3. Substitua cores sólidas de preenchimento/traço por `currentColor` quando a forma
   participa dos estados neutro/selecionado. Preserve transparências e opacidades.
4. Não renderize símbolos do seletor por `<img>`, `mask`, `background-image`, URL
   externa ou JavaScript. O HTML deve conter a forma desde a carga inicial, para
   não depender de cache ou recarregamento.
5. Use a classe `.symbol-art`; `.tool-icon` controla dimensões e estados. O CSS da
   opção define a cor herdada. Símbolos da identidade Heartspace continuam neutros.
6. Verifique a faixa ampla, troca de perspectiva, foco por teclado e compactação.
   Só registre compatibilidade Firefox após conferir visualmente nesse navegador.

## Alinhamento do header — navegação central

No protótipo, o header usa uma grade com colunas laterais iguais e uma coluna
central de largura automática. A marca permanece no início da coluna esquerda,
a navegação ocupa o centro geométrico do header e a conta fica no fim da coluna
direita. A largura do nome da conta não desloca a navegação; se o espaço for
insuficiente em telas estreitas, os itens laterais são contidos no próprio espaço
para evitar sobreposição. Os espaçamentos da navegação e a altura existente do
header permanecem inalterados.


## Experiência mobile — Hero pôster e navegação

Até 600 px, a cópia do Hero é distribuída em áreas verticais: título, texto, arte,
ações e assinatura. A arte mantém exploradora e nave em camadas independentes; o
losango continua ancorado à composição pelo comportamento existente. Os tamanhos
e posições usam a mesma base proporcional e variam com a largura da tela. Em 320 px,
as ações ficam empilhadas para preservar alvos de toque; a partir de 361 px podem
ficar lado a lado. A composição desktop não recebe essas regras.

No mobile, Ferramentas, Aprender e Galeria ficam no menu compacto ao lado de Entrar.
O botão comunica o estado expandido, fecha ao escolher um link, ao tocar fora ou
com Escape. A altura do header continua nos valores responsivos existentes.

## V1.6 — blocagem jogável do Templo Adormecido

A perspectiva Heartspace substitui a sala estática por uma ilha flutuante desenhada
em Canvas 2D. A cena inclui terreno, templo, cristal, vegetação, pedras, três
criaturas e a exploradora; formas, cores, posições e notas são materiais provisórios.
Setas ou W A S D (com o cenário focado) e os controles direcionais de pressionar e
manter movem a personagem em ritmo contínuo. Limites do terreno, templo, cristal,
vegetação e pedras bloqueiam a passagem. A proximidade desperta cada criatura sem
obrigar o visitante a completar a descoberta; cada reação é visual e só toca uma
nota quando o áudio foi habilitado conscientemente. O despertar das três acende o
cristal e muda a luz do terreno. Não há dependência das ferramentas ou backend.

Enquanto a ilha está em exploração, o losango existente acompanha a posição da
personagem e a seta de retorno ao topo permanece disponível. Ao sair da perspectiva,
o estado da ilha permanece na memória da aba; uma recarga restaura a experiência ao
estado inicial. O canvas é transparente e redimensionado com a tela, sem painel ou
moldura externa. A arte pode ser substituída no código da cena sem alterar a
navegação institucional, outras perspectivas ou o Website de produção.

## V1.7 — refinamento da apresentação Heartspace

A ilha foi ampliada em 20% e recebeu uma silhueta irregular com faces rochosas
inferiores e quatro fragmentos. O mesmo polígono que desenha o terreno define a
área caminhável; as colisões continuam considerando templo, cristal, árvores e
pedras. A projeção de movimento compensa discretamente o eixo vertical e normaliza
as diagonais no espaço visual.

Os controles direcionais ficam mais discretos no desktop e recuperam contraste ao
receber hover ou foco. Em telas de toque mantêm contraste total e alvos de 42 px.
O conteúdo Heartspace ganha a chamada “Como esse mundo ganhou vida?” e apresenta
as contribuições da aventura junto aos símbolos inline autorais de Canvas, Beats,
Travels e Docs. O texto identifica a cena como demonstração experimental em blocagem.
O contexto recebe margem de rolagem para manter distância do seletor fixo.

Validação manual no Chromium: o mistério completo foi percorrido em silêncio e
com áudio habilitado; os estados anunciaram as notas e a transformação final do
cristal/templo. O viewport de 390 px mostrou a ilha inteira, seletor compacto e
controles por toque. O retorno ao topo restaurou o Hero e o estado contextual do
losango. Uma tentativa prolongada de movimento junto à borda permaneceu dentro do
contorno visível. A inspeção do console não encontrou erros. O fluxo de áudio foi
ativado e emitiu as notas no código do navegador; a audição subjetiva do som não
foi avaliada neste ambiente. A escala desktop foi conferida visualmente, sem teste
de desempenho ou navegador Firefox.
