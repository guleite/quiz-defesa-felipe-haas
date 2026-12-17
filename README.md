# Quiz "Sua CNH corre risco?" · Felipe Raúl Haas

Funil em quiz para a campanha de trânsito e Lei Seca. A campanha de trânsito traz lead barato, mas fraco. O quiz separa quem tem um caso de verdade e entrega ao Felipe um contato "quente", com o caso já resumido.
No ar: https://guleite.github.io/quiz-defesa-felipe-haas/ (repositório `guleite/quiz-defesa-felipe-haas`, GitHub Pages pela branch main).
A versão anterior (famílias de quem está preso) fica no histórico do git, no commit `996ba6a`.

Página única (`index.html`), sem dependências, no mesmo formato dos outros quizzes.

## Mensagem
Tem saída, mas depende do tipo de caso e do prazo. Quanto antes agir, melhor, e o Felipe é o advogado para isso. O resultado nunca promete nada ("você vai recuperar sua CNH" é proibido pela OAB).

## Fluxo
Sempre 10 perguntas, com uma tela de "Saiba mais" a cada duas.

| # | Tela | O que pergunta ou mostra |
|---|---|---|
| 1 | Abertura | foto grande, "Sua CNH corre risco?" e "O que aconteceu?": bafômetro positivo, recusa, pontos, multa, acidente ou seguro negado |
| 2 | Detalhe | muda com o caso: quanto o bafômetro marcou; o que houve depois da recusa (liberado, delegacia, exame); quantos pontos tem; qual foi a infração; como foi o acidente; motivo da negativa do seguro |
| · | Saiba mais · O que está em jogo | foto de perfil e os valores do CTB para aquele caso |
| 3 | Fase | só foi parado, notificação, suspensão, cassação, JARI negada, delegacia, processo, negativa (as opções mudam com o caso) |
| 4 | Prazo | quando a carta chegou (ou quando foi a abordagem). É o que separa os urgentes |
| · | Saiba mais · O prazo | aviso em âmbar montado com a data e as etapas (defesa prévia, JARI, CETRAN) |
| 5 | Histórico | já aconteceu antes? (reincidência em 12 meses dobra a multa da Lei Seca). Para vítima de acidente: quais foram os danos. Para seguro: qual foi o prejuízo |
| 6 | CNH hoje | normal, recolhida, já suspensa, provisória. Para vítima e seguro: o que tem em mãos (boletim, fotos, apólice) |
| · | Saiba mais · Imprensa | prints reais de VEJA, O Globo, ConJur e Migalhas no trecho que cita o Felipe (nome marcado), com o endereço do site em cima. No celular aparecem 2 ou 3, no computador os 4 |
| 7 | Trabalho | depende da CNH para trabalhar? |
| 8 | O que mais pesa | ficar sem dirigir, renda, processo criminal, dinheiro (para vítima: receber, tempo, custos, por onde começar) |
| · | Saiba mais · Felipe | foto na poltrona, números e avaliação do Google; a frase muda com o que mais pesa |
| 9 | Quem cuida do caso | ninguém, despachante, outro advogado (segunda opinião), eu mesmo |
| · | Saiba mais · Como funciona | foto nova, os 3 passos do atendimento e a frase do Felipe: "A estratégia está em saber o que fazer, quando agir e por quê." |
| 10 | Quando quer falar | hoje, nesta semana, só entender por enquanto |
| · | Saiba mais · Vídeo | só aparece com `CONFIG.video` preenchido (ver abaixo) |
| | Contato → análise → resultado → WhatsApp | "{Nome}, seu caso tem caminhos de defesa, e o prazo importa", o que o Felipe vai examinar (até 4 itens) e a mensagem pronta |

Exemplo da mensagem:
```
Olá, Dr. Felipe. Sou Ana Paula Lima, de Canoas. Fiz o quiz "Sua CNH corre risco?" no site.
• O que aconteceu: Recusa ao bafômetro (levado à delegacia)
• Fase: Recebi uma notificação do Detran
• Quando a carta chegou: entre 1 e 3 semanas
• Antes: já aconteceu nos últimos 12 meses
• CNH hoje: recolhida na abordagem
• Depende da CNH para trabalhar: Sim, sou motorista profissional
• O que mais pesa: responder a processo criminal
• Quem cuida do caso: um despachante
• Quero falar: hoje
Posso mandar a foto da notificação?
```

Trocar uma resposta anterior pelo botão de voltar limpa as respostas que dependiam dela (mudar "O que aconteceu" refaz o detalhe, a fase, o prazo e as perguntas 5, 6 e 8).

## Vídeo
O Instagram do Felipe (@felipefehaas) não tem vídeo sobre trânsito. O que mais combina é o reel "Estratégia é saber o momento de agir" (instagram.com/reel/Dekqe2WME8B). O embed do Instagram não toca dentro da página: leva a pessoa para o Instagram e tira ela do funil. Por isso a tela usa um `<video>` com arquivo próprio:
1. Salvar o vídeo em `video/felipe-estrategia.mp4` (vertical, de preferência até 8 MB) e uma capa em `video/felipe-estrategia.jpg`.
2. Em `CONFIG`, trocar `video: null` por `video: {src:'video/felipe-estrategia.mp4', poster:'video/felipe-estrategia.jpg'}`.
   Opcional: `titulo` e `texto` para trocar o título e a frase da tela.

## Fontes dos dados
Os valores e prazos vêm da landing de trânsito do Felipe (`felipe-haas-transito`), que já foi conferida no CTB:
- R$ 2.934,70 e 12 meses de suspensão (arts. 165 e 165-A).
- Crime a partir de 0,3 mg/L (art. 306).
- 20, 30 e 40 pontos (art. 261).
- Notificação de autuação em até 30 dias.
- JARI em 30 dias ou mais, e CETRAN em 30 dias.
- Suspensão só depois de julgadas todas as defesas.
- Cassação: recomeço só depois de 2 anos.

Na tela, tudo aparece em linguagem geral. O resultado avisa que só a leitura do caso mostra o que cabe nele.

## Imagens (`img/`)
- Copiadas do site e da landing de trânsito (sem alterar a origem):
  - `felipe-hero` (abertura), `felipe-poltrona` (tela do Felipe), `felipe-cta` (WhatsApp), `prazo-relogio` (prazo)
  - `felipe-perfil` (o que está em jogo) e `felipe-maos` (como funciona), do site
  - `print-veja-felipe`, `print-oglobo-felipe`, `print-conjur-felipe`, `print-migalhas-felipe`: prints das páginas reais no trecho que cita o Felipe, com o nome marcado em amarelo (VEJA e O Globo: nota e menção da defesa; ConJur e Migalhas: título e assinatura). Os links abrem a matéria
- Fotos em moldura limpa, com um degradê por cima para o texto. **Sem `mask-image`**: o cliente reprovou bordas apagadas com máscara.
- No celular a foto ocupa a largura toda. No computador e no celular deitado, as telas com foto viram duas colunas.
- `og.jpg` (1200×630): imagem de compartilhamento com a foto e o título.

## Regras seguidas
- Cada tela cabe sem rolar no celular (até 320×568), no celular deitado e no desktop. Fonte mínima de 18 px.
- Só material real: dados da landing de trânsito, credenciais do Felipe, avaliação do Google, frase de um reel dele e prints de imprensa. Não há matéria dele sobre trânsito: os prints mostram casos criminais de repercussão nacional e artigos assinados por ele, e o título da tela ("Um nome que a imprensa procura") não fala de resultado.
- OAB (Provimento 205/2021): sem promessa de resultado, sem número de casos ganhos.
- `noindex`: a página é para tráfego pago, não para busca orgânica.

## Configurar antes de publicar (`CONFIG` no `index.html`)
| Campo | Situação |
|---|---|
| `whatsapp` | 5551981079736 (do site do Felipe) |
| `webhookUrl` | ligado ao receptor da planilha (ver "Planilha de leads") |
| `gtmId` / `metaPixelId` | vazios. Preencher quando o cliente passar os IDs |
| `video` | `null` (tela de vídeo escondida). Ver "Vídeo" |
| `og:image` / `og:url` | apontam para https://guleite.github.io/quiz-defesa-felipe-haas/ |

## Planilha de leads
**No ar desde 15/12/2026.**
- Planilha: "Felipe Haas | Quizes", aba "Quiz CNH", na conta da agência (operação concept).
- Receptor: projeto Apps Script "Felipe Haas | Quizes (receptor)" na mesma conta, implantação "Quiz CNH v1" (App da Web, executa como a agência, acesso "Qualquer pessoa"). O código é `../integracao-sheets/apps-script-quiz-defesa.gs`.
- Endereço `/exec` já em `CONFIG.webhookUrl`.
- Para mudar o receptor: colar o código novo no projeto, Implantar → Gerenciar implantações → lápis → Nova versão. O endereço `/exec` continua o mesmo.
- Se a aba for renomeada, o script cria outra "Quiz CNH". Colunas novas à direita (ex.: "Atendido") podem ser acrescentadas à vontade.

Uma linha por lead, atualizada por etapa (`1 · Deixou o contato`, `2 · Abriu o WhatsApp`). Colunas: o que aconteceu, detalhe, fase, quando, antes/danos, CNH hoje/documentos, CNH para trabalhar, o que mais pesa, quem cuida do caso, quer falar, prazo e prioridade:
- **A · Urgente**, em qualquer um destes casos:
  - Carta há mais de 3 semanas (ou JARI negada há 1 a 3 semanas, porque o CETRAN tem 30 dias).
  - Carta em mãos e: risco criminal (0,3 mg/L ou mais, recusa com delegacia, acidente com vítima, intimação), cassação, reincidência em 12 meses ou CNH já suspensa.
  - Depende da CNH e já tem carta (fora a que chegou nesta semana).
  - Tem carta ou risco criminal e quer falar hoje.
- **B · Quente**: tem carta ou processo, depende da CNH, risco criminal, CNH recolhida/suspensa/provisória, ou quer falar hoje ou nesta semana.
- **C · Pesquisa**: o resto.

A coluna "Prazo" diz o que a data indica: pode estar no fim, está correndo, conferir na carta, ou dá para preparar.

## Testar
- `?teste=1`: não grava na planilha nem dispara eventos (o lead aparece no console).
- `?teste=planilha`: grava na planilha sem disparar GTM/Pixel. Apague a linha depois.
- `#exemplo`: abre o resultado com respostas fictícias.
- `#tela=risco` (ou `relogio`, `imprensa`, `felipe`, `metodo`, `contato`, `resultado`, `whats`...): abre direto aquela tela.
- Teclado: as letras A–F escolhem a opção.

Servidor local: `python -m http.server 8791 --directory quiz-defesa` (já está em `.claude/launch.json` como "quiz-defesa").
