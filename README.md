# Quiz "Diagnóstico da Defesa" · Felipe Raúl Haas

Funil em quiz para famílias que têm alguém preso e sentem que a defesa atual não anda.
No ar: https://guleite.github.io/quiz-defesa-felipe-haas/ (repositório `guleite/quiz-defesa-felipe-haas`, GitHub Pages pela branch main).

Página única (`index.html`), sem dependências, no mesmo formato dos quizzes da Melyssa, do Mario Condes e da Conquer.

## Fluxo
1. **Abertura**: "Quem está preso?" (marido, esposa, filho, filha, pai/mãe/irmão, outra pessoa). A resposta ajusta o gênero e o tratamento no resto do quiz ("seu filho está preso", "a defesa da sua esposa").
2. **Situação**: flagrante, preventiva, condenado ou solto respondendo a processo.
3. **Há quanto tempo** (só para prisão preventiva ou condenação).
4. **Caso · Vozes**: as três frases que o Felipe mais ouve das famílias (briefing da reunião de start).
5. **Defesa hoje**: advogado particular, Defensoria, ninguém ou não sei.
6. **O que sente da defesa** (múltipla escolha; pulada quando ninguém faz a defesa).
7. **Caso · Troca de advogado**: a defesa pode ser trocada em qualquer fase. Traz o artigo do Felipe no Migalhas sobre substituição da defesa.
8. **Acusação**: homicídio, drogas, patrimônio, natureza sexual, crime econômico ou outra.
9. **Caso · Felipe**: foto, formação e manifesto. Se a acusação for homicídio, destaca o Tribunal do Júri.
10. **O que mais pesa** → **Caso · Imprensa** (ConJur e VEJA, com links) → **Onde corre o processo** → **Quando quer falar**.
11. **Contato** (nome + WhatsApp) → análise → **resultado** com os prazos da lei para a fase do caso → **WhatsApp do Felipe** com a mensagem pronta.

## Regras seguidas
- Cada tela cabe sem rolar no celular (até 320×568), no celular deitado e no desktop. Fonte mínima de 18 px.
- Só material real: frases do briefing, manifesto da marca, dados do site e matérias conferidas.
- OAB (Provimento 205/2021): sem promessa de resultado, sem número de casos ganhos. Os prazos citados são os do CPP, em linguagem geral, e o resultado avisa que só a leitura do processo mostra o que cabe no caso.
- Sem termos explícitos: a pergunta da acusação usa "Acusação de natureza sexual".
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

Uma linha por lead, atualizada por etapa (`1 · Deixou o contato`, `2 · Abriu o WhatsApp`), com prioridade:
- **A · Urgente**: alguém preso e a família quer falar agora ou hoje.
- **B · Quente**: quer falar nesta semana, ou está solto e quer falar logo.
- **C · Pesquisa**: só quer entender melhor.

## Testar
- `?teste=1`: não grava na planilha nem dispara eventos (o lead aparece no console).
- `?teste=planilha`: grava na planilha sem disparar GTM/Pixel. Apague a linha depois.
- `#exemplo`: abre o resultado com respostas fictícias.
- `#tela=imprensa` (ou `vozes`, `troca`, `felipe`, `contato`, `resultado`, `whats`...): abre direto aquela tela.
- Teclado: as letras A–F escolhem a opção.

Servidor local: `python -m http.server 8791 --directory quiz-defesa` (já está em `.claude/launch.json` como "quiz-defesa").
