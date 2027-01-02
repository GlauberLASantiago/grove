# Dicionário Grove — verbete a verbete

Site constantemente atualizado, com pelo menos um verbete por dia — ritmo
variável, aberto para dias com mais verbetes, sem promessa rígida de
quantidade diária —, publicando na ordem do dicionário os verbetes do
*Grove's Dictionary of Music and Musicians* (vol. I, A–E, Macmillan, 1904,
domínio público), a partir do PDF fornecido pelo prof. Glauber Santiago.
(Descrição pública ajustada em 30/12/2026, a pedido do Glauber.)

Cada verbete tem página própria em `verbetes/<slug>.html` com:

- texto original em inglês, transcrito fielmente (OCR corrigido);
- tradução completa para o português;
- texto explicativo próprio, com elementos interativos para explorar o conceito;
- quando houver referência importante ou útil, vídeo real do YouTube
  relacionado ao tema e verificado (título/canal conferidos), incorporado
  na página (miniatura clicável que toca sem sair da página) — procurar
  ativamente em todo verbete; só fica de fora quando realmente não houver
  nada útil/verificável; nunca exemplos musicais de áudio
  criados/gerados na página (exceção: nota única/frequência de referência
  sintetizada, como o Lá de 440 Hz do verbete nº 1);
- podcast curto em português comentando o verbete segundo o dicionário,
  o único outro áudio de cada página.

O `index.html` lista os verbetes publicados, com busca simples.
O `estado.json` registra o último verbete publicado e o próximo da fila,
para a rotina diária continuar sem repetir nem pular verbetes
(inclusive remissões curtas, que contam como um dos verbetes do dia).

## Vídeos e playlist

Os verbetes também viram vídeo. Playlist do YouTube **“Dicionário Grove de
Música”**: https://www.youtube.com/playlist?list=PLfE3VuCXNOss (link também
na página inicial do site, no topo e na seção “Como funciona”).

Regra de vídeos (Glauber, 30/12/2026):

- crédito nos vídeos e nas descrições de publicação: “Elaborado sob
  orientação do professor Glauber Santiago - DAC/UFSCar”;
- vídeo zero de apresentação do projeto;
- rotina horária de vídeos a partir do verbete nº 1, no máximo 15 vídeos
  por dia no YouTube;
- ACT (nº 40) já postado no Facebook e no YouTube.

## Áudio do podcast

Regra do Glauber (25/12/2026, refinada na madrugada): não criar exemplos
musicais de áudio. Exceção: nota única/frequência de referência sintetizada
(ex.: o Lá de 440 Hz e o slider de afinação do verbete nº 1). O único outro
áudio de cada página é o podcast. Vídeo do YouTube: procurar ativamente
em todo verbete (obra da própria pessoa ou referência bem relacionada),
sem conservadorismo; só fica de fora quando realmente não houver nada
útil/verificável. Quando houver, vai incorporado na página (miniatura
clicável, toca sem sair da página), sempre verificado. (Reforço do
Glauber em 26/12/2026, após sentir falta de vídeos no lote dos verbetes
6–20; os 12 que estavam sem vídeo foram revisados e ganharam vídeo.)

O conector de publicação só aceita arquivos de texto UTF-8, então o episódio
é comprimido em Ogg Opus mono a 20 kbps (ffmpeg) e embutido na página do
verbete como data URI base64, com botão de leitura do roteiro via Web Speech
API como alternativa. O MP3 original de cada episódio fica guardado fora do
repositório, na pasta do projeto.

## Rotina diária

Uma tarefa agendada diária (manhã, America/Sao_Paulo) lê o `estado.json`
e produz os próximos **cinco** verbetes no mesmo formato, sem pedir
aprovação a cada dia — conforme pedido do Glauber em 24/12/2026, com a
quantidade diária alterada de 1 para 5 em 30/12/2026. Cada verbete é
preparado e conferido individualmente, um de cada vez; só com os cinco
prontos e conferidos localmente a rotina atualiza `index.html`,
`estado.json` e a navegação uma única vez e sobe **todas** as alterações
num **único envio** ao GitHub (nada de um push por verbete). Se o envio
único estourar o limite de tamanho, o peso é reduzido (compressão de
áudio/imagens) e tenta-se de novo num envio só; lotes só se for
tecnicamente impossível, com o motivo registrado.

Elaborado por prof. Glauber Santiago - DAC/UFSCar

- Capa de compartilhamento: `capa.jpg` (1200×630) na raiz; toda página nova leva metadados Open Graph/Twitter apontando para https://glauberlasantiago.github.io/grove/capa.jpg (og:title = título da página, og:description = descrição, og:url = URL da página).

- Tema noturno: botão 🌙/☀️ no cabeçalho de toda página (índice e verbetes), respeita prefers-color-scheme na primeira visita e guarda a escolha em localStorage (grove-tema); páginas novas devem incluir o mesmo CSS/JS de tema.

- Exemplos musicais e figuras do livro: todo verbete novo traz os exemplos
  em notação e figuras do próprio dicionário como imagem recortada da página
  do PDF de 1904 (print fiel, sem redesenhar nem recriar a partitura em
  editor), embutida em base64 junto ao texto, com
  legenda em português e texto alternativo; só fica sem se o verbete não
  tiver exemplo visual. Páginas faltantes no PDF (pp. 2–3) usam cópia
  pública da mesma edição, com a fonte registrada. Regra do Glauber em
  28/12/2026; retroativo aplicado aos nº 8, 30, 31, 32 e 33.

- Figuras nos dois fluxos: cada figura aparece no lugar exato tanto na tradução (legenda pt-BR) quanto no original em inglês (legenda curta em inglês), reutilizando a mesma imagem embutida via JS (clone da figura da tradução, sem duplicar base64). Glauber, 28/12/2026.
- Figuras no lugar exato: exemplos musicais/figuras do livro entram NO MEIO do texto do verbete, no ponto correspondente ao livro (parágrafo, exemplo, continua o texto) — nunca agrupados numa seção no fim. Glauber, 28/12/2026.

- Critério de recorte das figuras (Glauber, 28/12/2026; reforçado na
  noite de 28/12 após print mostrando pauta cortada): recorte só na
  partitura/figura — sem linhas de texto do verbete antes/depois, sem
  pedaço da coluna vizinha — MAS com margem de respiro generosa de papel
  em branco acima e abaixo de cada sistema (e nas laterais): nenhuma
  pauta, haste, feixe, ligadura, cifra ou "etc." encostando na borda ou
  cortado; sistema completo, da primeira à última pauta, exemplo inteiro
  legível em largura completa (esquerda e direita, claves e barras finais
  inteiras), alinhado. Preferir respiro de papel a cortar qualquer
  elemento musical — margem apertada foi o erro. Quando vários exemplos
  vão numa figura, recortar cada um separadamente com respiro e empilhar
  com faixa branca entre eles, removendo o texto entre eles. Conferência
  visual obrigatória e rigorosa: abrir cada recorte final em tamanho
  grande e comparar com a página do livro em alta resolução, sistema a
  sistema, antes de incorporar — nunca confiar só em coordenadas.
  Retroativo refeito em 28/12/2026 nas 5 páginas com figuras
  (ABBREVIATIONS 4, ACCENT 8, ACCIACCATURA 1, ACCIDENTALS 2,
  ACCOMPANIMENT 12) e refeito de novo na noite de 28/12 com margem
  generosa, após o Glauber apontar corte residual no ACCOMPANIMENT.

## Título com tradução entre parênteses

Regra do Glauber (2027-01-02): quando o verbete é um termo em inglês (ou
outra língua) que tem equivalente em português, o título ganha a tradução
em português entre parênteses — por exemplo, "ADDITIONAL ACCOMPANIMENTS
(acompanhamentos adicionais)" e "A CAPPELLA (à capela)". Só nesses casos:
nome de pessoa, obra ou instituição sem equivalente não ganha parênteses.
Vale para o título da página, os metadados de compartilhamento, a lista
do índice e a navegação anterior/próximo; os endereços (slugs) não mudam.
Aplicado retroativamente aos verbetes nº 1–55 em 2027-01-02 (21 verbetes
ganharam a tradução no título; lista em `estado.json`,
`regra_titulo_traducao`). Os vídeos já publicados não são alterados.
