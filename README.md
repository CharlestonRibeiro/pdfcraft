<h1 align="center">PdfCraft</h1>

<p align="center">
  <b>A bancada de PDF: uma reimplementação clean-room e de código aberto do Adobe Acrobat, refeita em Rust puro.</b><br>
  Leia, organize, combine, divida e proteja PDFs em um app nativo e rápido, escrito em Rust do zero.<br>
  macOS · Windows · Linux · FreeBSD · web
</p>

<p align="center">
  <img alt="Licença: MIT OU Apache-2.0" src="https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-12a58a">
  <img alt="Escrito em Rust" src="https://img.shields.io/badge/written%20in-Rust-0a7563">
  <img alt="Plataformas: macOS, Windows, Linux, FreeBSD, web" src="https://img.shields.io/badge/runs%20on-macOS%20%C2%B7%20Windows%20%C2%B7%20Linux%20%C2%B7%20FreeBSD%20%C2%B7%20web-12a58a">
  <img alt="Sem conta, sem telemetria" src="https://img.shields.io/badge/no%20account-no%20telemetry-0a7563">
</p>

> [!NOTE]
> **Cópia privada** de [storytold/pdfcraft](https://github.com/storytold/pdfcraft), com o README traduzido para o português. O projeto original é mantido pela equipe ArtCraft.

<p align="center">
  <a href="https://getartcraft.com/apps/pdfcraft"><b>PdfCraft no getartcraft.com</b></a> ·
  <a href="https://getartcraft.com/">ArtCraft</a> ·
  <a href="https://getartcraft.com/apps">Todos os Crafting Apps</a>
</p>

<br>

<p align="center">
  <img src="docs/images/pdfcraft-viewer.png" alt="PdfCraft com a capa do PdfCraft Showcase aberta, o painel Todas as ferramentas à esquerda e 20 comentários em conversas à direita" width="100%">
  <br>
  <sub>O PdfCraft Showcase, um PDF de demonstração de 13 páginas, aberto com o painel Todas as ferramentas e comentários em conversas.</sub>
</p>

> [!NOTE]
> **A ArtCraft é uma comunidade de artistas de todos os tipos.** Digital, generativa, música,
> games &mdash; se você cria coisas, você é um de nós. **[Venha dar um oi no Discord](https://discord.gg/artcraft).**

<p align="center">
  <a href="#destaques">Destaques</a> ·
  <a href="#leia-qualquer-coisa-com-capricho">Leitura</a> ·
  <a href="#encontre-selecione-copie">Busca</a> ·
  <a href="#organize-páginas-como-cartas-na-mesa">Organizar</a> ·
  <a href="#combine-e-divida-sem-perder-nada">Combinar e dividir</a> ·
  <a href="#abra-documentos-protegidos-e-respeite-as-regras-deles">Proteção</a> ·
  <a href="#comentários-formulários-camadas-e-anexos">Formulários e camadas</a> ·
  <a href="#roda-em-todo-lugar-continua-seu">Em todo lugar</a> ·
  <a href="#feito-também-para-agentes">Agentes</a> ·
  <a href="#como-é-construído">Como é construído</a> ·
  <a href="#primeiros-passos">Primeiros passos</a> ·
  <a href="#próximos-passos">Próximos passos</a> ·
  <a href="#downloads">Downloads</a> ·
  <a href="#os-crafting-apps">Crafting Apps</a>
</p>

---

## Comunidade

O PdfCraft faz parte da [ArtCraft](https://getartcraft.com). Venha dar um oi, pedir ajuda e acompanhar o desenvolvimento:

- **Discord: [discord.gg/artcraft](https://discord.gg/artcraft)**. É o jeito mais rápido de conseguir ajuda e dar feedback. O app tem um botão do Discord na barra de título.
- **Página na web:** [getartcraft.com/apps/pdfcraft](https://getartcraft.com/apps/pdfcraft)
- **Código-fonte:** [github.com/storytold/pdfcraft](https://github.com/storytold/pdfcraft)

O nome e os logotipos ArtCraft em `docs/brand/` são marcas registradas da ArtCraft Team e não são de código aberto. Só podem ser usados sem modificação, e apenas como parte do PdfCraft (veja `docs/brand/LICENSE-brand.txt`). Forks e versões modificadas devem removê-los.

## Destaques

<table>
<tr>
<td width="33%" valign="top">

### Fiel
Tipografia do mundo real: escritas do mundo todo, japonês vertical, emoji colorido, gradientes, máscaras suaves e transparência. Tudo é renderizado como o autor quis.

</td>
<td width="33%" valign="top">

### Sem medo
Todo salvamento acrescenta suas alterações e deixa os bytes originais intactos. As gravações são atômicas, o desfazer vai longe e nada se perde se você fechar por engano.

</td>
<td width="33%" valign="top">

### Seu
Sem conta, sem telemetria, sem nuvem. Funciona offline e abre na hora. O motor, a CLI e o app são todos de código aberto.

</td>
</tr>
</table>

---

## Leia qualquer coisa, com capricho

O PdfCraft renderiza PDFs com atenção aos detalhes que fazem uma página parecer certa: kerning e ligaduras, escritas da direita para a esquerda e complexas, CJK vertical, emoji colorido, sombreamentos, modos de mesclagem, máscaras suaves e conteúdo opcional.

<p align="center">
  <img src="docs/images/pdfcraft-scripts.png" alt="A página Escritas do Mundo: amostras em árabe, hebraico, devanágari, tailandês, grego, cirílico, chinês, coreano, AFI, armênio, georgiano e tâmil, com japonês vertical na margem direita" width="100%">
  <br>
  <sub>Doze sistemas de escrita em uma página, mais japonês vertical, a 125%.</sub>
</p>

- **O zoom profundo continua nítido.** Páginas grandes são renderizadas em blocos, então o texto fica nítido em qualquer ampliação.
- **Feito para sobreviver a arquivos ruins.** Cada página é renderizada isoladamente, e documentos danificados são reparados. Nos 983 arquivos do corpus de testes do pdf.js, o resultado é 0 travamentos.
- **Layouts para cada tarefa:** contínuo, página única, duas páginas, rotação da visualização, tela cheia e um modo Leitura sem distrações.
- **Temas claro e escuro**, ambos pensados para descansar a vista em sessões longas.

<table>
<tr>
<td width="50%"><img src="docs/images/pdfcraft-twoup.png" alt="Duas páginas lado a lado no modo Leitura com tema escuro: o Prefácio e o capítulo Compondo Texto, com capitular e citação em destaque"></td>
<td width="50%"><img src="docs/images/pdfcraft-dark.png" alt="O tema escuro mostrando o capítulo Código e Imagens, uma listagem com realce de sintaxe e uma imagem fractal, com o painel de comentários aberto"></td>
</tr>
<tr>
<td align="center"><sub>Modo Leitura em duas páginas, pronto para leituras longas</sub></td>
<td align="center"><sub>O tema escuro, com o painel de comentários aberto</sub></td>
</tr>
</table>

## Encontre, selecione, copie

Pesquise o documento inteiro enquanto digita, percorra os resultados com <kbd>⌘G</kbd> e selecione texto que sai na ordem de leitura correta. Isso vale também para colunas, trechos da direita para a esquerda e CJK.

## Navegue por documentos longos

Clique com o botão direito em uma aba de PDF para fechá-la, reabrir a última aba fechada que tinha arquivo ou mostrar o arquivo. Fechar ainda pergunta sobre alterações não salvas. Reabrir lê o arquivo salvo do disco; não restaura edições descartadas. Mostrar seleciona o arquivo no Explorer ou no Finder. No Linux e no FreeBSD, ele chama `org.freedesktop.FileManager1.ShowItems` e, se esse serviço não estiver disponível, abre a pasta com `xdg-open`. Reabrir e Mostrar não estão disponíveis na web; Mostrar também não está disponível para documentos sem caminho.

Marcadores, miniaturas de páginas e os rótulos de página do próprio documento (i, ii, 1, 2…) mantêm você orientado em documentos longos. Pesquise títulos de marcadores no painel Marcadores para achar entradas aninhadas mesmo com os pais recolhidos. Os resultados mantêm os ancestrais para dar contexto; Limpar restaura a árvore sem filtro, sem mudar o que estava expandido.

<table>
<tr>
<td width="50%"><img src="docs/images/pdfcraft-find.png" alt="A barra de busca mostrando o resultado 10 de 16 para a palavra 'type', destacada no título do capítulo Expressive Type"></td>
<td width="50%"><img src="docs/images/pdfcraft-bookmarks.png" alt="O painel Marcadores mostrando a estrutura aninhada do showcase, com rótulos de página como Cover, i e ii, ao lado da página Escritas do Mundo"></td>
</tr>
<tr>
<td align="center"><sub>Busca enquanto digita: resultado 10 de 16</sub></td>
<td align="center"><sub>Marcadores aninhados com os rótulos de página do próprio documento</sub></td>
</tr>
</table>

---

## Organize páginas como cartas na mesa

Abra **Organizar páginas** para ver todas as páginas de uma vez:
- **Selecione páginas:** clique, <kbd>⌘</kbd>-clique ou <kbd>⇧</kbd>-clique.
- **Altere-as:** gire, exclua, insira páginas em branco, insira páginas de outro arquivo e mova-as para antes ou depois.
- **Desfaça qualquer coisa:** <kbd>⌘Z</kbd>, e depois salve.

<p align="center">
  <img src="docs/images/pdfcraft-organize.png" alt="A grade Organizar páginas com as páginas do showcase como miniaturas, três delas selecionadas, e a barra de ferramentas de página acima" width="100%">
  <br>
  <sub>Organizar páginas com três páginas selecionadas e as ferramentas de página na barra acima.</sub>
</p>

<table>
<tr>
<td width="50%" valign="top">

**Um desfazer que vai longe.** Cada alteração é uma etapa em um histórico que você pode percorrer para trás e para frente. O menu Editar dá nome à etapa ("Desfazer Girar páginas"), e o desfazer continua funcionando depois de salvar.

**Salvamentos em que você pode confiar:**
- *Incremental:* os bytes originais ficam intactos, byte a byte.
- *Atômico:* o arquivo é gravado em uma cópia temporária e depois substituído.
- *Verificado:* conferido de forma independente com o qpdf, em toda execução da CI.

Quando os documentos abertos passam da largura da janela, role sobre a faixa de abas com a roda do mouse ou o trackpad, ou use a barra de rolagem horizontal dela. Abrir ou mudar para um documento traz a aba dele para a vista.

Documentos não salvos têm um ponto na aba, e fechar ou sair pergunta antes de perder qualquer coisa. As alterações são salvas automaticamente a cada minuto. Se o PdfCraft fechar inesperadamente, ele oferece recuperar seu trabalho na próxima vez que abrir. Documentos criptografados continuam criptografados no disco.

</td>
<td width="50%" valign="top"><img src="docs/images/pdfcraft-split.png" alt="A caixa Dividir documento sobre a visualização de organização, configurada para uma página por arquivo e informando que vai criar 13 arquivos a partir de 13 páginas"><br><sub>Dividir documento: uma página por arquivo gera 13 arquivos.</sub></td>
</tr>
</table>

## Combine e divida sem perder nada

**Combinar arquivos** junta qualquer número de PDFs em um só. Cada arquivo ganha um marcador, com os próprios marcadores aninhados abaixo.

**Extrair** copia as páginas que você seleciona para um novo documento. **Dividir** separa um documento a cada *n* páginas, ou antes das páginas que você escolher.

Nada desaparece silenciosamente no caminho:
- links e destinos nomeados são religados às páginas copiadas;
- campos de formulário continuam interativos;
- camadas mantêm seus padrões de ligado/desligado;
- anexos vão junto.

Cada página de um documento combinado é renderizada idêntica, pixel a pixel, à de origem.

```sh
pdfcraft-cli combine report.pdf appendix.pdf --out combined.pdf
pdfcraft-cli extract report.pdf --pages 1,3,5-8 --out highlights.pdf
pdfcraft-cli split   report.pdf --every 10 --out-dir parts/
```

---

## Abra documentos protegidos e respeite as regras deles

O PdfCraft implementa por completo o manipulador de segurança padrão do PDF:
- todas as revisões, de RC4 de 40 bits a AES-256;
- senhas de usuário e de proprietário, incluindo senhas Unicode normalizadas com SASLprep;
- filtros de criptografia e criptografia só de anexos.

Documentos restringidos pelo autor mostram um aviso claro, e o PdfCraft respeita as permissões deles. Digite a senha de proprietário e as restrições são removidas. Edições em documentos criptografados são salvas criptografadas, com as mesmas chaves.

<table>
<tr>
<td width="50%" valign="top"><img src="docs/images/pdfcraft-properties.png" alt="A caixa Propriedades do Documento na aba Descrição, com título, autor, assunto e palavras-chave editáveis, e abas para Segurança, Fontes e Avançado"><br><sub>Propriedades do Documento, aba Descrição</sub></td>
<td width="50%" valign="top">

**Propriedades do Documento** mostra:
- o título, o autor, o assunto e as palavras-chave do documento, que você pode editar;
- as fontes usadas e se cada uma está incorporada;
- versão do PDF, tamanho da página, tags, campos, camadas e anexos;
- o quadro completo de segurança: método de criptografia, qual senha o abriu e cada permissão.

</td>
</tr>
</table>

## Comentários, formulários, camadas e anexos

<table>
<tr>
<td width="50%"><img src="docs/images/pdfcraft-forms.png" alt="A página Formulário Interativo com campos de texto destacados, caixas de seleção, botões de opção, uma lista e um campo de assinatura, e o painel Campos listando os 13 campos e seus valores"></td>
<td width="50%"><img src="docs/images/pdfcraft-layers.png" alt="A página Revisão e Marcação com realces, formas, tinta e um carimbo APPROVED sob uma marca d'água DRAFT, e o painel Camadas com marca d'água Draft e notas só para impressão"></td>
</tr>
<tr>
<td valign="top"><b>Formulários</b>: todos os campos com o valor atual, destaque de campos, e caixas de seleção, botões de opção, listas e assinaturas desenhados do jeito que o autor projetou.</td>
<td valign="top"><b>Camadas</b>: ligue e desligue o conteúdo opcional e a página é renderizada de novo na hora. Os <b>comentários</b> aparecem como conversas, e os <b>anexos</b> podem ser abertos ou salvos.</td>
</tr>
</table>

## Todas as ferramentas a uma tecla de distância

Pressione <kbd>⌘K</kbd> para pesquisar todas as ferramentas e comandos, ou navegue pelo catálogo **Todas as ferramentas**. As ferramentas ainda em desenvolvimento são marcadas com o marco em que vão chegar.

<table>
<tr>
<td width="50%"><img src="docs/images/pdfcraft-palette.png" alt="A paleta de comandos pesquisando 'page', listando Grade de páginas, Rótulos de página, Girar páginas, Inserir páginas, Excluir páginas, Extrair páginas e mais, cada um com a ferramenta a que pertence"></td>
<td width="50%"><img src="docs/images/pdfcraft-tools.png" alt="A tela inicial Bem-vindo ao PdfCraft com ferramentas recomendadas, um arquivo recente, uma nota de privacidade e o catálogo completo de ferramentas no painel lateral"></td>
</tr>
<tr>
<td align="center"><sub>A paleta de comandos <kbd>⌘K</kbd></sub></td>
<td align="center"><sub>A tela inicial e o catálogo Todas as ferramentas</sub></td>
</tr>
</table>

---

## Roda em todo lugar, continua seu

- **Nativo no macOS, Windows, Linux e FreeBSD**, e **no navegador** via WebAssembly, a partir do mesmo código Rust. As builds para Windows existem em x64, x86 e ARM64 (Windows em ARM, sem emulação); toda mudança em ARM64 é testada em hardware ARM64 na CI.
- **Privado por design.** Os documentos nunca saem da sua máquina. Não há conta, telemetria nem processamento na nuvem.
- **Motor em primeiro lugar.** Leitura, renderização e edição ficam em crates de biblioteca reutilizáveis. A interface é uma camada substituível por cima.
- **Programável.** A ferramenta `pdfcraft-cli` (veja [Feito também para agentes](#feito-também-para-agentes)) cobre inspeção, renderização, extração de texto, edição, combinação, extração de páginas e divisão. As varreduras de robustez rodam no mesmo motor do app.

```sh
pdfcraft-cli info  form.pdf                                  # estrutura em JSON
pdfcraft-cli text  paper.pdf --page 3                        # texto na ordem de leitura
pdfcraft-cli edit  in.pdf --rotate 1,2:90 --delete 5 --title "Q3" --out out.pdf
```

---

## Feito também para agentes

Todo recurso do motor pode ser usado sem a interface gráfica, por uma única tabela de ferramentas descritas com JSON Schema: abrir, inspecionar, renderizar páginas em PNG, extrair e buscar texto, girar, excluir, mover e inserir páginas, editar marcadores e rótulos de página, adicionar, responder, mudar o estilo e excluir comentários (realce uma frase só dizendo qual é), listar e preencher campos de formulário, proteger com senha, definir metadados, desfazer e refazer, salvar, combinar, extrair e dividir. Três portas de entrada compartilham essa tabela:

- **`pdfcraft-cli run`**, para chamadas avulsas e scripts JSON:

  ```sh
  pdfcraft-cli tools                                        # todas as ferramentas e seus JSON Schemas
  pdfcraft-cli run text_find doc=1 query=invoice            # chave=valor; os valores são lidos como JSON
  pdfcraft-cli run --script review.json                     # ex.: comment_add {"type": "highlight", "find": "total due"}
  pdfcraft-cli run --script steps.json --root ./work        # várias etapas em uma sessão
  pdfcraft-cli run --script steps.json --report             # um documento JSON: por etapa, número, ferramenta, status, resultado ou erro
  ```

  Com `--root`, todo arquivo que as etapas do script leem ou gravam fica nesse diretório, incluindo o PNG que uma etapa salva com `"out"` (o próprio script é lido de onde você indicar).

- **Um servidor MCP**, para agentes de IA como o Claude. **Ele é opcional:** o PdfCraft nunca o inicia sozinho, e ele não abre nenhuma porta de rede. Só roda enquanto um agente executa `pdfcraft-cli mcp`, se comunica por stdin/stdout e para quando o agente desconecta. Para ativar, adicione-o à configuração MCP do seu agente:

  ```json
  { "mcpServers": { "pdfcraft": { "command": "pdfcraft-cli", "args": ["mcp", "--root", "/path/to/your/pdfs"] } } }
  ```

  `--compact` reduz a lista de ferramentas que o agente precisa ler: `tools/list` retorna cerca de dez ferramentas principais mais `tool_search` e `tool_call`, que encontram e executam todas as outras, então a lista custa muito menos tokens. Todas as ferramentas continuam funcionando.

  `--root` restringe todos os arquivos que o agente pode ler ou gravar a um diretório. Builds que não devem incluir o servidor podem usar `cargo build -p pdfcraft-cli --no-default-features`.

- **A API Rust** (`pdfcraft_automation::Automation::call`), para incorporar em outros programas.

As edições ficam em memória, podendo ser desfeitas, até `doc_save`. Salvar no mesmo arquivo acrescenta uma atualização incremental, então os bytes originais são preservados, e a gravação é atômica. Alterações não salvas nunca são descartadas em silêncio.

### Controlando o próprio app

Inicie o app desktop com `pdfcraft --control ~/.pdfcraft-control.json` e um agente pode ver e operar a interface real: a árvore de widgets com rótulos e posições (da árvore de acessibilidade), cliques, digitação, teclas, comandos, opções de visualização e capturas de tela. Isso também vem desligado. Ele só escuta em loopback, e toda conexão precisa apresentar o token aleatório gravado naquele arquivo, que só você pode ler.

Guarde o arquivo de controle em uma pasta onde só você pode gravar, não em uma compartilhada como `/tmp`: outro usuário poderia criar o arquivo lá antes e receber seus comandos. `pdfcraft-cli ui` recusa um arquivo de controle que seja link simbólico e, no macOS, Linux e FreeBSD, um que pertença a outro usuário ou que outro usuário possa ler ou gravar. O app não inicia se não conseguir gravar o arquivo.

```sh
pdfcraft-cli ui --control ~/.pdfcraft-control.json inspect query=rotate      # encontra widgets
pdfcraft-cli ui --control ~/.pdfcraft-control.json click label="Organize pages"
pdfcraft-cli ui --control ~/.pdfcraft-control.json key key=K modifiers='["command"]'
pdfcraft-cli ui --control ~/.pdfcraft-control.json command id=comment.square   # escolhe uma ferramenta e depois desenha:
pdfcraft-cli ui --control ~/.pdfcraft-control.json drag from='[400,300]' to='[600,420]'
pdfcraft-cli ui --control ~/.pdfcraft-control.json screenshot --out window.png
pdfcraft-cli ui --control ~/.pdfcraft-control.json resize width=1200 height=800
pdfcraft-cli ui --control ~/.pdfcraft-control.json focus label="Read"
pdfcraft-cli ui --control ~/.pdfcraft-control.json inspect focused=true
pdfcraft-cli ui --control ~/.pdfcraft-control.json quit
```

`ui.dock` organiza os painéis `tools` e `inspector`; `canvas` é a visualização protegida do documento.
Cada requisição por painel exige um ID de `panel` e uma `operation`: `open`, `close`,
`activate`, `float` com `rect: [x, y, width, height]`, ou `move` com `target` e
`zone: center|left|right|top|bottom`. Por exemplo,
`{"operation":"float","panel":"tools","rect":[100,100,320,440]}` deixa Ferramentas flutuando.
`ui.dock.reset` restaura a organização
padrão. O canal de controle aceita esses métodos diretamente; `ui.command` também aceita
`{"id":"ui.dock","params":{...}}`. As preferências salvas guardam grupos, abas ativas, visibilidade
e geometria flutuante. Requisições inválidas retornam erro sem mudar o documento nem o layout.


`resize` pede um tamanho interno nativo da janela em pontos lógicos (cada dimensão entre 320 e 8192); o gerenciador de janelas pode limitá-lo. `state` informa `window.width`, `window.height` e `window.pixels_per_point` observados. `focus` aceita exatamente um `id` de widget ou um `label` único, habilitado e focável; as requisições `key` seguintes percorrem ou ativam os widgets reais. `inspect` inclui se o widget é focável e aceita um filtro `focused`. `quit` não recebe parâmetros: documentos sem alterações fecham normalmente, enquanto edições ou digitação não salvas abrem o aviso existente Salvar/Não salvar/Cancelar e retornam `quitting: false, needs_confirmation: true`. Ele nunca descarta trabalho em silêncio. Redimensionar a janela e sair do app só existem na versão nativa.

---

## Como é construído

O PdfCraft é um workspace Cargo de crates focados, organizados em camadas para que o núcleo nunca dependa da interface:

| Crate | O que faz |
|---|---|
| `pdfcraft-filters` | Todos os filtros de stream do PDF (Flate, LZW, ASCII85, RunLength, preditores), codificação e decodificação, testados por propriedades |
| `pdfcraft-crypt` | O manipulador de segurança padrão: RC4, AES-128/256, revisões 2–6, permissões |
| `pdfcraft-cos` | A camada de objetos do PDF: leitura tolerante, reparo, edições copy-on-write, gravação incremental e completa |
| `pdfcraft-organize` | Operações de página, combinar / extrair / dividir, marcadores, rótulos de página, informações do documento |
| `pdfcraft-fonts` | Métricas e codificações de fontes para aparências geradas |
| `pdfcraft-annot` | Comentários: construtores e streams de aparência para notas, marcação de texto, formas, tinta e caixas de texto; respostas, status, edições |
| `pdfcraft-forms` | Formulários interativos: o modelo de campos, preenchimento com aparências regeneradas, Limpar formulário |
| `pdfcraft-render` | Renderização, inspeção e extração de texto com ordem de leitura |
| `pdfcraft-engine` | A fachada que todo front-end usa: sessões, edições, desfazer, salvar, o catálogo de ferramentas |
| `pdfcraft-automation` | Controle por agentes: a tabela de ferramentas sem interface, `pdfcraft-cli run` e o servidor MCP opcional |
| `pdfcraft-ui-egui` | A interface desktop e web |

**Critérios de qualidade.** Toda mudança passa pelas mesmas verificações automáticas:
- formatação, e Clippy com avisos tratados como erros;
- mais de 200 testes unitários, de propriedade e de interface;
- regras de camadas entre crates e verificação da build WebAssembly;
- uma auditoria das licenças dos recursos.

Além disso, duas varreduras de corpus rodam sobre arquivos reais:
- **Abrir e renderizar:** dos 983 arquivos de teste do pdf.js, 963 abrem e renderizam sem problemas, com 0 travamentos.
- **Ida e volta de abrir, editar e salvar:** 958 dão certo.

A saída é conferida contra implementações independentes: hayro e qpdf em toda execução da CI, e
poppler sobre o corpus quando solicitado (`cargo xtask text-oracle`).

O PdfCraft é uma implementação clean-room. Seu comportamento vem da especificação ISO 32000 e de observação de caixa-preta, nunca do código de outra pessoa. Todos os ícones, fontes e imagens têm licença aberta e estão listados em [ATTRIBUTION.md](ATTRIBUTION.md).

## Primeiros passos

Para compilar é preciso Rust 1.95 ou mais recente.

```sh
git clone https://github.com/storytold/pdfcraft
cd pdfcraft
cargo xtask models                                # baixa os modelos de OCR de que Digitalizar e OCR precisa (as builds de release já incluem)
cargo run --release -p pdfcraft -- some.pdf     # app desktop
cargo xtask demo-pdf                              # gera o PDF de demonstração usado nestas capturas
cargo xtask screenshots                           # gera de novo todas as capturas deste README
```

O idioma da interface é escolhido em **Menu → Editar → Preferências…** (Command-vírgula no macOS,
Ctrl-vírgula nos outros, também sem documento aberto; Automático segue o idioma do sistema;
veja [docs/localization.md](docs/localization.md)) e fica salvo. O japonês cobre comandos,
caixas de diálogo, painéis e atalhos de teclado. A busca de comandos aceita o rótulo traduzido, o
rótulo em inglês e o id estável do comando; nomes de arquivos, conteúdo dos PDFs, nomes de autores, nomes de ações
personalizadas e detalhes de erro do motor ou do sistema operacional mantêm o texto original.

As fontes japonesas vêm do [craft-fonts](https://github.com/storytold/craft-fonts), uma entrada opcional
de build que toda release inclui. Para compilar com elas (texto da interface em japonês e texto em japonês em
PDFs editados):

```sh
git clone https://github.com/storytold/craft-fonts ../craft-fonts
CRAFT_FONTS_DIR=../craft-fonts cargo run --release -p pdfcraft -- some.pdf
```

Cada [release no GitHub](https://github.com/storytold/pdfcraft/releases) tem builds prontas para macOS,
Windows, Linux (AppImage, Flatpak, `.deb`, `.rpm` e tarball), FreeBSD e web; veja
[Downloads](#downloads). No Gentoo, o [overlay ::snakebyte](https://github.com/switch87/snakebyte-overlay)
da comunidade empacota a release Linux como
`app-text/pdfcraft-bin` (não é mantido pela equipe do PdfCraft):

```sh
eselect repository add snakebyte git https://github.com/switch87/snakebyte-overlay.git
emaint sync -r snakebyte
echo 'app-text/pdfcraft-bin ~amd64' >> /etc/portage/package.accept_keywords/pdfcraft
emerge --ask app-text/pdfcraft-bin
```

Logs, variáveis de ambiente e outras notas de desenvolvimento estão em [docs/development.md](docs/development.md).

## Próximos passos

O PdfCraft é novo e está evoluindo rápido. O objetivo é uma bancada onde você possa ver, organizar, anotar, preencher, assinar e editar PDFs, no mesmo nível do Acrobat Pro.

**Onde ele está (outubro de 2026), com honestidade:** o PdfCraft está em **alpha**. A maior parte dos recursos offline do Acrobat Pro existe de alguma forma (57% de todos os recursos acompanhados, 94% dos essenciais). Para o trabalho do dia a dia (ver, comentar, preencher e assinar formulários, organizar páginas), ele está a cerca de 55% do caminho para substituir o Acrobat; contra todo o Acrobat Pro, cerca de 49%; para quem só precisa do essencial, cerca de 66%. Todo fluxo do dia a dia pode ser concluído, mas a conversão e o compartilhamento são fracos: sem Office para PDF, e a exportação para Word perde o layout.

- **Bom hoje:** visualização e busca; organizar, combinar e dividir; a maioria dos tipos de comentário; preencher e criar formulários (com JavaScript em sandbox); senhas, redação e limpeza; assinaturas digitais básicas; impressão; o Verificador de Acessibilidade; controle por agentes pela CLI e pelo MCP.
- **Ainda emprestado:** as páginas são desenhadas pelo crate `hayro` enquanto nosso próprio renderizador é construído.
- **Fraco ou ausente:** edição confiável de texto existente (especialmente CJK e da direita para a esquerda), OCR além da escrita latina, importação/exportação do Office, tokens de assinatura e validação online de longo prazo, Preflight e PDF/X/UA, impressão pela build web, fidelidade em impressoras físicas e formulários XFA completos.
- **Robustez:** o fuzzing ainda encontra travamentos e congelamentos com arquivos hostis; cada um é corrigido com um teste de regressão. A qualidade ainda não foi comparada lado a lado com o Acrobat.

**Próximos, em ordem:** Office para PDF e uma exportação para Word que mantenha o layout, os bugs relatados e a fonte da interface em chinês, um sistema de testes de fidelidade contra o Acrobat e o renderizador, edição de conteúdo existente, e depois os fluxos Pro (OCR, Office, Preflight, assinaturas, tags de acessibilidade) e o acabamento da 1.0.

O resumo está no **[ROADMAP.md](ROADMAP.md)**; a avaliação completa por dimensão e área está em [docs/target-app-parity.md](docs/target-app-parity.md), as lacunas priorizadas em [docs/gaps.md](docs/gaps.md) e os marcos em [docs/roadmap.md](docs/roadmap.md).

---

## Downloads

**Novo no PdfCraft?** Baixe pela [página do PdfCraft no getartcraft.com](https://getartcraft.com/apps/pdfcraft). É o jeito mais fácil de instalar.

**Quer uma build ou formato específico?** No GitHub, a [release mais recente](https://github.com/storytold/pdfcraft/releases/latest) tem todas as builds listadas abaixo, e [todas as releases](https://github.com/storytold/pdfcraft/releases) tem as versões anteriores e suas notas. `<ver>` nos nomes dos arquivos é o número da versão, e `SHA256SUMS.txt` lista um checksum para cada arquivo.

### Windows

| Build | Instalador | Portátil |
|---|---|---|
| x64 (Intel/AMD 64 bits) | `pdfcraft-<ver>-windows-x64.msi` | `pdfcraft-<ver>-windows-x64-portable.zip` |
| arm64 (Snapdragon e outros PCs ARM) | `pdfcraft-<ver>-windows-arm64.msi` | `pdfcraft-<ver>-windows-arm64-portable.zip` |
| x86 (32 bits) | `pdfcraft-<ver>-windows-x86.msi` | `pdfcraft-<ver>-windows-x86-portable.zip` |

Instaladores e executáveis têm assinatura de código.

O zip portátil roda de qualquer pasta, inclusive de um pendrive. O `portable.txt` dele mantém as configurações,
os logs e a recuperação de falhas em uma pasta `PdfCraftData` ao lado do `pdfcraft.exe`, então nada é gravado em
`%APPDATA%`; apague esse arquivo para usar as pastas normais por usuário.

O MSI instala para todos os usuários e exige privilégios de administrador. Ele adiciona "Editar com o PdfCraft"
ao menu do botão direito de arquivos PDF e "Criar PDF com o PdfCraft…" ao menu do botão direito de
imagens (.png .jpg .jpeg .tif .tiff .gif .bmp .jp2 .j2k .jpx) no Explorador de Arquivos (no Windows 11, em
"Mostrar mais opções"), sem mudar qual app os abre por padrão. Para implantação sem interação
e sem atalho na área de trabalho, rode em um terminal com privilégios elevados:

```powershell
msiexec /i "pdfcraft-<ver>-windows-x64.msi" /qn /norestart INSTALLDESKTOPSHORTCUT=0
```

| Propriedade | `=0` deixa de fora |
|---|---|
| `INSTALLDESKTOPSHORTCUT` | o atalho na área de trabalho para todos os usuários |
| `INSTALLPDFCONTEXTMENU` | "Editar com o PdfCraft" em arquivos PDF |
| `INSTALLIMAGECONTEXTMENU` | "Criar PDF com o PdfCraft…" em imagens |

As três vêm ligadas na primeira instalação. Uma atualização mantém o que a versão instalada tem: um atalho
ou item de menu que existe continua, e um que falta (deixado de fora na instalação, ou um atalho da área de trabalho
que alguém apagou) continua faltando, então você não precisa passá-los de novo. Um valor na
linha de comando sempre vence: `=1` traz de volta e `=0` remove. Atualizar a partir de uma release que
ainda não tinha o menu (0.6.0 e anteriores para o menu de PDF, 0.2.1 e anteriores para o menu de imagens)
o adiciona, como uma primeira instalação faria. Use o MSI da sua arquitetura. Substituições de instalação por
usuário não são suportadas.

**Fixe o checksum, não só a versão.** As versões candidatas de uma versão compartilham a versão do MSI
(versões de MSI são só números, então 1.2.3-rc.1 e 1.2.3 são ambas 1.2.3), e o instalador deixa um
MSI da mesma versão substituir o instalado sem perguntar. Dois MSIs `0.7.1` diferentes não podem
ser distinguidos pela versão, então, se a sua ferramenta de implantação confere o arquivo, fixe o SHA-256 dele a partir do
`SHA256SUMS.txt` (`Get-FileHash <arquivo> -Algorithm SHA256`).

**Identidades de assinatura.** Os MSIs para Windows e os dois executáveis são assinados pelo Azure Trusted
Signing com um certificado emitido para `Learning Machines Inc` (Atlanta, Geórgia, EUA). O app para macOS
e a ferramenta de linha de comando são assinados com o Developer ID `Learning Machines LLC (DJ6XS33FX8)` e
notarizados. O fabricante do MSI, mostrado como editor em Aplicativos instalados, é
`Learning Machines LLC`.

### macOS

| Build | Arquivo | Observações |
|---|---|---|
| App, universal (Apple silicon + Intel) | `pdfcraft-<ver>-macos-universal.dmg` | Assinado e notarizado |
| Ferramenta de linha de comando, universal | `pdfcraft-cli-<ver>-macos-universal.zip` | Assinada e notarizada |

### Linux

| Formato | x86_64 | aarch64 (ARM64) | Observações |
|---|---|---|---|
| AppImage | `pdfcraft-<ver>-linux-x86_64.AppImage` | `pdfcraft-<ver>-linux-aarch64.AppImage` | Roda em qualquer lugar; atualiza-se com o [AppImageUpdate](https://github.com/AppImageCommunity/AppImageUpdate) (arquivos `.zsync`) |
| Flatpak | `pdfcraft-<ver>-linux-x86_64.flatpak` | `pdfcraft-<ver>-linux-aarch64.flatpak` | Em sandbox; `flatpak install --user <arquivo>` |
| Debian/Ubuntu | `pdfcraft-<ver>-linux-x86_64.deb` | `pdfcraft-<ver>-linux-aarch64.deb` | |
| Fedora/RHEL/openSUSE | `pdfcraft-<ver>-linux-x86_64.rpm` | `pdfcraft-<ver>-linux-aarch64.rpm` | |
| Tarball | `pdfcraft-<ver>-linux-x86_64.tar.gz` | `pdfcraft-<ver>-linux-aarch64.tar.gz` | Descompacte onde quiser |
| Ferramenta de linha de comando | `pdfcraft-cli-<ver>-linux-x86_64.tar.gz` | `pdfcraft-cli-<ver>-linux-aarch64.tar.gz` | Só o `pdfcraft-cli` (e seu servidor MCP opcional), para servidores, CI e agentes |

As builds RISC-V (riscv64) vêm só como tarballs: `pdfcraft-<ver>-linux-riscv64.tar.gz` e `pdfcraft-cli-<ver>-linux-riscv64.tar.gz`. São feitas com compilação cruzada e precisam de glibc 2.39 ou mais recente (Ubuntu 24.04+, Debian 13+).

Todas as outras builds Linux precisam de glibc 2.35 ou mais recente (Ubuntu 22.04+, Debian 12+, Fedora 36+, RHEL 10).

### FreeBSD

| Build | Arquivo |
|---|---|
| x86_64 | `pdfcraft-<ver>-freebsd-x86_64.tar.gz` |

### Web (WebAssembly)

| Build | Arquivo | Observações |
|---|---|---|
| Site estático | `pdfcraft-web-<ver>.zip` | Roda em um navegador moderno; hospede em qualquer servidor estático |

---

## Os Crafting Apps

O PdfCraft é um dos **Crafting Apps**: ferramentas criativas gratuitas e de código aberto da equipe
[ArtCraft](https://getartcraft.com/), cada uma escrita do zero em Rust e cada uma capaz de
funcionar sozinha.

| | App | Para que serve | Código | Saiba mais |
|:-:|---|---|---|---|
| <img src="https://raw.githubusercontent.com/storytold/photocraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.photocraft.png" alt="" width="32" height="32"> | **PhotoCraft** | Edição de imagens: camadas, máscaras, texto e arquivos PSD de verdade | [GitHub](https://github.com/storytold/photocraft) | [Site](https://getartcraft.com/apps/photocraft) |
| <img src="https://raw.githubusercontent.com/storytold/vectorcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.vectorcraft.png" alt="" width="32" height="32"> | **VectorCraft** | Ilustração vetorial | [GitHub](https://github.com/storytold/vectorcraft) | [Site](https://getartcraft.com/apps/vectorcraft) |
| <img src="https://raw.githubusercontent.com/storytold/filmcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.filmcraft.png" alt="" width="32" height="32"> | **FilmCraft** | Edição de vídeo, cor e som | [GitHub](https://github.com/storytold/filmcraft) | [Site](https://getartcraft.com/apps/filmcraft) |
| <img src="https://raw.githubusercontent.com/storytold/lightcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.lightcraft.png" alt="" width="32" height="32"> | **LightCraft** | Biblioteca de fotos e revelação de raw | [GitHub](https://github.com/storytold/lightcraft) | [Site](https://getartcraft.com/apps/lightcraft) |
| <img src="https://raw.githubusercontent.com/storytold/pdfcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.pdfcraft.png" alt="" width="32" height="32"> | **PdfCraft** | **Leitura, organização e proteção de PDFs · você está aqui** | [GitHub](https://github.com/storytold/pdfcraft) | [Site](https://getartcraft.com/apps/pdfcraft) |
| <img src="https://raw.githubusercontent.com/storytold/effectcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.effectcraft.png" alt="" width="32" height="32"> | **EffectCraft** | Motion graphics e efeitos visuais | [GitHub](https://github.com/storytold/effectcraft) | [Site](https://getartcraft.com/apps/effectcraft) |
| <img src="https://raw.githubusercontent.com/storytold/designcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.designcraft.png" alt="" width="32" height="32"> | **DesignCraft** | Diagramação e publicação | [GitHub](https://github.com/storytold/designcraft) | [Site](https://getartcraft.com/apps/designcraft) |

E o próprio [**ArtCraft**](https://getartcraft.com/), nosso estúdio de imagem e vídeo com IA para artistas que querem controle de verdade.

<br>

<p align="center">
  <a href="https://discord.gg/artcraft"><img alt="Entre na comunidade ArtCraft no Discord" src="https://img.shields.io/badge/Join%20us%20on%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="40"></a>
</p>

<h3 align="center">Venha criar com a gente</h3>

<p align="center">
  Nosso Discord é onde artistas de todo tipo se encontram: gente que pinta, fotografa, desenha, edita filmes,
  faz tipografia, e gente que ainda está descobrindo o que gosta de criar. Mostre o que você está fazendo,
  peça ajuda, conte o que está quebrado ou o que você gostaria que essas ferramentas fizessem.
  Qualquer que seja seu meio e há quanto tempo você está nisso, você é bem-vindo aqui.
</p>

<p align="center">
  <a href="https://discord.gg/artcraft"><b>discord.gg/artcraft</b></a> ·
  <a href="https://getartcraft.com/">getartcraft.com</a> ·
  <a href="https://getartcraft.com/apps">Os Crafting Apps</a> ·
  <a href="https://getartcraft.com/apps/pdfcraft">PdfCraft</a>
</p>

---

## Licença e créditos

O PdfCraft tem licença dupla [MIT](LICENSE-MIT) ou [Apache-2.0](LICENSE-APACHE), à sua escolha.
Copyright (c) 2026 ArtCraft Team e colaboradores do PdfCraft. Os avisos obrigatórios estão em [NOTICE](NOTICE).

Fontes, ícones, imagens e outros recursos incluídos mantêm suas próprias licenças abertas; cada um está listado
com autor, fonte e licença em [ATTRIBUTION.md](ATTRIBUTION.md). As builds de release também incorporam
as fontes japonesas do [craft-fonts](https://github.com/storytold/craft-fonts/blob/main/ATTRIBUTION.md)
(SIL Open Font License 1.1).

O nome, o logotipo e as marcas ArtCraft em [`docs/brand/`](docs/brand/) são marcas registradas da
ArtCraft Team e não estão cobertos por esta licença. Só podem ser usados sem modificação, e apenas como
parte deste repositório e do PdfCraft, conforme [`docs/brand/LICENSE-brand.txt`](docs/brand/LICENSE-brand.txt).
Forks e versões modificadas devem removê-los.

<sub>Adobe, Photoshop, Illustrator, Premiere Pro, Lightroom, Acrobat, After Effects e InDesign são marcas comerciais ou registradas da Adobe Inc. nos Estados Unidos e/ou em outros países. O PdfCraft é um projeto independente e de código aberto, sem afiliação, patrocínio ou endosso da Adobe Inc.; esses nomes são usados só para descrever os fluxos de trabalho com que ele é compatível.</sub>

<p align="center">
  <sub>Feito pela equipe e pela comunidade <a href="https://getartcraft.com/">ArtCraft</a>.</sub>
</p>

Os painéis Ferramentas e Inspetor podem ser arrastados para grupos de abas, divididos ao lado do PDF ou deixados flutuando dentro da janela do app. Os modos Leitura e tela cheia mantêm a visualização focada atual do documento. Arraste o cabeçalho de um painel até uma borda de destino ou outro cabeçalho. O menu de contexto oferece Flutuar painel, Mover para grupo e Fechar painel. Os botões de painel existentes reabrem os painéis no local salvo; Redefinir Layout dos Painéis restaura o layout do app. Painéis flutuantes ficam dentro da janela atual do app.

As operações avançadas de `ui.dock` usam a mesma transação validada dos gestos de ponteiro:
`moveFloating` atualiza `rect`, `resizeSplit` aceita um `path` booleano do filho e
`size` (`{"Ratio":0.5}`, `{"FixedFirst":280}` ou `{"FixedSecond":280}`),
`setStackOpen` recebe `open`, e `resizeStack` recebe uma `height` em pontos ou null.
Um `move` para o centro pode incluir `before` (ID do painel, ou null para acrescentar no fim) para a ordem das abas.
A forma equivalente `{"action": ...}` aceita uma ação de encaixe compartilhada serializada;
é também a forma emitida pelo renderizador. As regras de canvas protegido e de painéis específicos do app
valem igualmente para as duas formas.
