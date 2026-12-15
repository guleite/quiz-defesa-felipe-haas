# Quiz "Sua CNH corre risco?" · Felipe Raúl Haas

Funil em quiz para a campanha de trânsito e Lei Seca. A campanha de trânsito traz lead barato, mas fraco. O quiz separa quem tem um caso de verdade e entrega ao Felipe um contato "quente", com o caso já resumido.
No ar: https://guleite.github.io/quiz-defesa-felipe-haas/ (repositório `guleite/quiz-defesa-felipe-haas`, GitHub Pages pela branch main).
A versão anterior (famílias de quem está preso) fica no histórico do git, no commit `996ba6a`.

Página única (`index.html`), sem dependências, no mesmo formato dos outros quizzes.

## Mensagem
Tem saída, mas depende do tipo de caso e do prazo. Quanto antes agir, melhor, e o Felipe é o advogado para isso. O resultado nunca promete nada ("você vai recuperar sua CNH" é proibido pela OAB).

## Fluxo
1. **Abertura**: foto grande do Felipe, "Sua CNH corre risco? Descubra em 1 minuto o que fazer no seu caso." e "O que aconteceu?": bafômetro positivo, recusa ao bafômetro, pontos, multa, acidente ou seguro negado.
2. **Detalhe** (só quando cabe):
   - Bafômetro positivo: quanto marcou (abaixo de 0,30 mg/L, 0,30 ou mais, não sei).
   - Acidente: só danos, alguém ferido, alguém morreu, ou eu fui a vítima.
   - Seguro: o motivo da negativa.
3. **Caso · O que está em jogo**: valores do CTB para aquele tipo de caso (multa, suspensão, crime a partir de 0,3 mg/L, limites de pontos, as três frentes do acidente).
4. **Fase**: só fui parado, recebi notificação, processo de suspensão, processo de cassação, recurso negado na JARI, chamado na delegacia, processo na Justiça, negativa do seguro. As opções mudam conforme o tipo de caso.
5. **Prazo**: quando a carta chegou (menos de 7 dias, 1 a 3 semanas, mais de 3 semanas, não lembro). Se a pessoa só foi parada, a pergunta passa a ser quando foi a abordagem. É esta resposta que separa os casos urgentes.
6. **Caso · O relógio**: o prazo começa a correr na notificação. Um aviso em âmbar é montado a partir da data informada, e a tela mostra as etapas (defesa prévia, JARI, CETRAN).
7. **Trabalho**: depende da CNH para trabalhar? (motorista profissional, usa o carro no trabalho, ajuda, não depende). Mede o tamanho da dor.
8. **Caso · Felipe**: foto, credenciais, uma frase para cada tipo de caso e uma avaliação real do Google.
9. **Contato** (nome, WhatsApp e cidade opcional) → análise → **resultado**: "{Nome}, seu caso tem caminhos de defesa, e o prazo importa", com o selo do prazo, o que o Felipe vai examinar e um aviso de urgência.
10. **WhatsApp**: a mensagem já vai pronta. Exemplo:
    ```
    Olá, Dr. Felipe. Sou Carlos Souza, de Porto Alegre. Fiz o quiz "Sua CNH corre risco?" no site.
    • O que aconteceu: Bafômetro positivo (0,30 mg/L ou mais)
    • Fase: Recebi uma notificação do Detran
    • Quando a carta chegou: há mais de 3 semanas
    • Depende da CNH para trabalhar: Sim, sou motorista profissional
    Posso mandar a foto da notificação?
    ```

Trocar uma resposta anterior pelo botão de voltar limpa as respostas que dependiam dela. Por exemplo, mudar "O que aconteceu" refaz o detalhe, a fase e o prazo.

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
- Copiadas da landing de trânsito (`felipe-haas-transito/assets/img`, sem alterar a origem):
  - `felipe-hero` (abertura)
  - `felipe-poltrona` (tela do Felipe)
  - `felipe-cta` (WhatsApp)
  - `prazo-relogio` (tela do prazo)
- Fotos em moldura limpa, com um degradê por cima para o texto. **Sem `mask-image`**: o cliente reprovou bordas apagadas com máscara.
- No celular a foto ocupa a largura toda. No computador e no celular deitado, as telas com foto viram duas colunas.
- `og.jpg` (1200×630): imagem de compartilhamento com a foto e o título.

## Regras seguidas
- Cada tela cabe sem rolar no celular (até 320×568), no celular deitado e no desktop. Fonte mínima de 18 px.
- Só material real: dados da landing de trânsito, credenciais do Felipe e avaliação do Google. Não achamos matérias de imprensa do Felipe sobre trânsito, então o quiz não usa prints.
- OAB (Provimento 205/2021): sem promessa de resultado, sem número de casos ganhos.
- `noindex`: a página é para tráfego pago, não para busca orgânica.

## Configurar antes de publicar (`CONFIG` no `index.html`)
| Campo | Situação |
|---|---|
| `whatsapp` | 5551981079736 (do site do Felipe) |
| `webhookUrl` | vazio. Preencher com o endereço `/exec` do Apps Script (ver abaixo) |
| `gtmId` / `metaPixelId` | vazios. Preencher quando o cliente passar os IDs |
| `og:image` / `og:url` | apontam para https://guleite.github.io/quiz-defesa-felipe-haas/ |

## Planilha de leads
Código pronto em `../integracao-sheets/apps-script-quiz-defesa.gs` (ainda **não** implantado):
1. Criar a planilha e colar o ID em `PLANILHA_ID`.
2. Colar o código num projeto Apps Script, rodar `configurar()` uma vez e autorizar.
3. Implantar → Nova implantação → App da Web, executar como "Eu", acesso "Qualquer pessoa".
4. Colar o endereço `/exec` em `CONFIG.webhookUrl`.

Uma linha por lead, atualizada por etapa (`1 · Deixou o contato`, `2 · Abriu o WhatsApp`). Colunas: o que aconteceu, detalhe, fase, quando, CNH para trabalhar, prazo e prioridade:
- **A · Urgente**: o lead entra aqui em qualquer um destes casos:
  - Carta há mais de 3 semanas (ou JARI negada há 1 a 3 semanas, porque o CETRAN tem 30 dias).
  - Risco criminal com carta em mãos (0,3 mg/L ou mais, acidente com vítima, chamado na delegacia).
  - Processo de cassação.
  - Depende da CNH e já tem carta.
- **B · Quente**: já tem carta ou processo, depende da CNH ou tem risco criminal.
- **C · Pesquisa**: só foi parado e não depende da CNH.

A coluna "Prazo" diz o que a data indica: pode estar no fim, está correndo, conferir na carta, ou dá para preparar.

## Testar
- `?teste=1`: não grava na planilha nem dispara eventos (o lead aparece no console).
- `?teste=planilha`: grava na planilha sem disparar GTM/Pixel. Apague a linha depois.
- `#exemplo`: abre o resultado com respostas fictícias.
- `#tela=risco` (ou `relogio`, `felipe`, `contato`, `resultado`, `whats`...): abre direto aquela tela.
- Teclado: as letras A–F escolhem a opção.

Servidor local: `python -m http.server 8791 --directory quiz-defesa` (já está em `.claude/launch.json` como "quiz-defesa").
