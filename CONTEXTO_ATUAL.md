# Fala Direito! — Contexto Atual

**Atualizado em:** 08/12/2026
**Estado em produção:** v0.48.1 — correções no iPhone da repaginação v0.48 (publicada em 08/12/2026, conferida no ar às 15:20). A v0.48 repaginou o app inteiro (visual de app no celular, tela larga no desktop, marca M2Labs) sem mudar o funcionamento. Base de funcionamento: v0.47 (gravação retomável e tela ligada pedida no toque).
**App:** https://fala-direito.pages.dev · **GitHub:** https://github.com/marcelomendesnai/fala-direito · **Notion:** https://app.notion.com/p/43040f5d229c81c78783df9c4d7e3f0f

## Propósito do projeto

O Fala Direito! é um treinador pessoal de comunicação. Ele grava ou recebe uma conversa, identifica a fala do Marcelo, analisa-a contra o manual de regras e transforma os achados em treino prático e evolução ao longo do tempo.

O projeto deve aumentar clareza, autoridade, capacidade de negociação e qualidade de relacionamento — sem transformar o Marcelo em um personagem artificial, seco ou agressivo.

## Decisões confirmadas antes da próxima etapa de código

### 1. Análise organizada do macro para o micro

O laudo deixará de ser apresentado como uma lista solta de acertos e erros. A ordem desejada é:

1. **Resultado da mensagem** — a mensagem, pedido, decisão ou posição foi compreendida? Sim ou não, com evidência disponível.
2. **Estrutura** — a fala foi organizada na ordem que mais ajudava aquele contexto? Ponto principal, contexto necessário, justificativa e fechamento/pedido quando aplicável.
3. **Entrega** — segurança, convicção, muletas, gaguejos, falhas de memória, vitimismo, excesso de justificativa e outros micro-hábitos.
4. **Evidências** — trechos exatos que sustentam cada observação.
5. **Padrões e treino** — distinguir ocorrência pontual de comportamento recorrente e indicar o próximo foco de treino.

Objetividade não deve ser confundida com fala curta, dura ou sem nuance. Uma crítica só deve existir quando houver regra aplicável, trecho literal e impacto claro em clareza, autoridade, negociação ou relacionamento.

### 2. Regras que permanecem firmes

- **A14 — “eu acho”**: Marcelo quer eliminar esse início de frase. A ocorrência deve ser apontada e receber alternativa mais firme e adequada ao contexto.
- **A12 — muletas**: toda ocorrência deve ser contabilizada, pois a meta é chegar a zero. Porém, o sistema deve diferenciar uma ocorrência isolada de repetição que realmente compromete a clareza.
- **A7 e A9**: não podem virar punição mecânica por frase longa ou por começar com contexto. A avaliação precisa considerar se houve ruído, redundância ou atraso desnecessário do ponto principal naquele contexto.

### 3. Evidência antes de leitura de padrão

O mentor não pode transformar um hábito pontual em explicação psicológica pesada.

Hierarquia de evidência desejada:

1. **Fato:** trecho literal + regra + efeito observado.
2. **Padrão da sessão:** mesma conduta aparece mais de uma vez na mesma conversa.
3. **Padrão recorrente:** a conduta reaparece em sessões diferentes.

Só no terceiro nível o mentor poderá sugerir uma hipótese de padrão de comunicação, sempre como hipótese e nunca como diagnóstico. Sem evidência suficiente, ele deve limitar-se ao comportamento observado.

O nome preferencial para essa área é **“Leitura de padrão de comunicação”**, não “leitura psicológica”.

### 4. Experiência de uso no computador

O aplicativo precisa ganhar uma leitura amigável para desktop. A análise atual foi desenhada quase toda como tela de celular.

Direção aprovada para o desktop:

- navegação clara entre Visão geral, Conversas, Regras e Biblioteca;
- área de leitura ampla para o laudo;
- evidências e plano de treino facilmente consultáveis;
- histórico que permita comparar evolução entre sessões.

### 5. Biblioteca de Comunicação

Será criado um espaço em que Marcelo poderá colar, por exemplo, a transcrição de um vídeo de comunicação que considera interessante.

O sistema deverá:

1. extrair as lições propostas pela fonte;
2. comparar cada lição com o manual e o modo de trabalho já adotado;
3. classificar cada uma como:
   - **Já temos** — regra já coberta;
   - **Melhorar regra existente** — traz exceção, exemplo ou formulação útil;
   - **Nova regra proposta** — contribuição realmente nova e aplicável;
   - **Rejeitar** — genérica, contraditória, teatral ou incompatível com o projeto;
4. mostrar o trecho de origem e a justificativa da decisão.

## Proteção do manual — regra de governança

O manual de comunicação é um ativo do projeto e não pode ser contaminado por ideias isoladas de vídeos ou por conclusões automáticas de IA.

**Nenhuma lição importada poderá criar, alterar ou apagar regra automaticamente.**

Toda sugestão deve ficar como proposta, com fonte, evidência, comparação com regras existentes e justificativa. A alteração do manual só ocorre após aprovação consciente do Marcelo.

Critério de aceitação: uma nova lição deve melhorar de forma concreta a clareza, a autoridade, a negociação ou o relacionamento, sem descaracterizar o estilo desejado.

## Implementado nesta etapa (v0.40)

- Novo system prompt: análise do macro para o micro, com resultado da mensagem, estrutura, entrega, evidências, padrão e próximo treino.
- Leitura de padrão condicionada a evidências; não há mais obrigação de psicologizar uma sessão isolada.
- A14 passa a registrar “eu acho”/“acho que” em posição, pedido ou recomendação própria; A12 passa a contar as muletas para a meta de zero sem transformar automaticamente uma ocorrência isolada em erro grave.
- Laudo reorganizado e preparado para leitura em computador, com navegação lateral, cartões de visão macro e colunas de evidências/padrão/plano.
- Biblioteca de Comunicação criada: recebe transcrição, compara com o manual e classifica cada lição como Já temos, Melhorar existente, Nova proposta ou Rejeitar.
- A Biblioteca mantém uma fila local de revisão. Ela **não** altera o manual automaticamente.

## Implementado nesta etapa (v0.41)

- Banco central Cloudflare D1 para guardar transcrição, métricas, contexto e laudo completo de cada conversa.
- Migração automática do histórico já existente no navegador, preservando a cópia local como segurança.
- Reavaliação automática das transcrições antigas pelo modelo macro → micro atual.
- Novas conversas passam a ser salvas no banco logo após a análise.
- Renomear, conversar com o mentor e apagar uma conversa também atualizam o registro central.
- Banco esperado no Cloudflare: `fala-direito-db`, vinculado ao Pages pela variável `DB`.
- Criação inicial do D1 corrigida: tabela e índice são enviados como comandos completos e separados, evitando `incomplete input`.

## Implementado nesta etapa (v0.42)

- Cada conversa recebe automaticamente um título curto baseado no assunto, sem nomes de pessoas.
- Data e título aparecem juntos no histórico.
- O título continua editável pelo botão de renomear.
- Conversas antigas com transcrição são reavaliadas automaticamente para receber o título.

## Implementado nesta etapa (v0.43)

- Ao abrir o app, o histórico remoto é consultado antes de qualquer envio.
- Conversas que já existem no D1 não são reenviadas.
- Apenas registros realmente ausentes são enviados.
- A mensagem final informa quantos já estavam salvos e quantos foram enviados agora.
- A versão do modelo de análise permanece v0.42, evitando uma nova reavaliação desnecessária.

## Implementado nesta etapa (v0.44)

- A sincronização consulta um manifesto leve do D1, compara os identificadores e envia somente conversas novas marcadas como pendentes.
- Se uma conversa pendente já existir no banco, ela é reconhecida como sincronizada e não é reenviada.
- Alterações remotas são baixadas individualmente; o app não precisa recarregar todo o conteúdo das transcrições em cada abertura.
- Exclusões viraram marcações permanentes no D1, impedindo que uma cópia antiga em outro aparelho recrie uma conversa apagada.
- Nova área unificada **Preparar e Treinar**: Marcelo descreve a reunião, recebe uma proposta de abertura, mensagem central, argumentos, pedido, objeções, cuidados e checklist.
- O plano gerado é editável. Marcelo pode corrigir diretamente o que a IA não sabe, acrescentar informações e pedir uma nova versão sem perder as decisões já aprovadas.
- Informações ausentes aparecem como pendências; a IA não deve inventar fatos para completar o plano.
- Cada preparação e cada tentativa de ensaio são salvas no D1 em tabelas próprias.
- O ensaio usa as regras e as evidências do histórico real para personalizar o treino, mas é avaliado em rota separada e **nunca entra no histórico oficial, nas médias nem na confirmação de padrões recorrentes**.
- O resultado do ensaio compara a fala com o plano aprovado e mostra aderência por etapa e foco para a próxima tentativa.
- A versão do modelo de análise oficial continua v0.42. A v0.44 é uma versão do aplicativo e não provoca reavaliação desnecessária das conversas.

## Implementado nesta etapa (v0.44.2)

- A página principal fica presa à viewport no iPhone/PWA; o conteúdo rola dentro do aplicativo sem o deslocamento elástico da tela inteira.
- Nova área **Saúde do sistema** verifica Cloudflare, D1, ElevenLabs, Anthropic, microfone e armazenamento local sem gravar áudio nem consumir uma análise.
- O endpoint de saúde agora exige a senha do app e não expõe a lista de variáveis do ambiente.
- Respostas inválidas ou truncadas do Mentor deixam de ser salvas como laudo vazio; a transcrição é preservada e a tela oferece nova tentativa.
- O limite de saída do Mentor foi ampliado e ocorrências da mesma regra passam a ser agrupadas para reduzir o risco de truncamento em conversas longas.
- O laudo ganhou o botão **Copiar transcrição**, inclusive no histórico.

## Implementado nesta etapa (v0.46) — critérios v3

Motivo: o laudo de 30/09 ("Oportunidade comunicada com clareza") mostrou que o sistema avaliava errado: tratou pergunta aberta de líder como pedido de aprovação (A2), puniu a mesma abertura em A9 e A7, contou "acho que era gerente" como falta de convicção (A14), deu 0 acertos com mensagem "passou" e marcou "recorrente" sem prova.

Causas encontradas:

1. As regras eram listas de palavras, sem dizer quando NÃO é erro.
2. O contexto que o Marcelo digita antes da análise chegava ao Mentor, mas o prompt não mandava usá-lo para calibrar as regras.
3. O Mentor não classificava a função da fala (pergunta genuína x validação; âncora x repetição; posição própria x dúvida factual).
4. Gagueira era tratada como erro de regra (A7).
5. O contador automático contava a palavra, não o uso, e tinha bug: "né" e "aí" nunca eram contados (limite de palavra do JavaScript não reconhece acento).
6. Nada no código conferia a coerência do laudo antes de salvar.

O que mudou:

- **Fonte única das regras:** `functions/api/_regras.js`. O Mentor (análise, chat, ensaio, preparação, biblioteca) e a tela do app (`/api/regras`) leem daqui. `MANUAL_REGRAS_v3.md` é gerado a partir dele.
- **Cada regra tem:** objetivo, pré-requisito, quando é erro, quando NÃO é erro, como muda com a situação, com qual regra não confundir e gravidade.
- **Princípios do Mentor:** situação primeiro (usa o campo de contexto), função antes da forma, teste de impacto, oralidade não é erro, uma passagem uma regra, varredura das 14 regras com status (acerto, erro, atenção, não se aplica, não avaliável), números automáticos como candidatos, recorrência só com a mesma regra datada.
- **Checagem no código (`consolidarVeredicto`):** remove o mesmo trecho em duas regras, rebaixa "recorrente" sem prova, calcula o placar pelo que foi avaliado (acabou o "14 regras" fixo) e avisa quando a mensagem passou sem nenhum acerto. Os avisos aparecem no laudo.
- **Contagem:** corrigido o bug de acento; a tela mostra a contagem confirmada pelo Mentor e o "eu acho" só em posição própria.
- **Ritmo:** comparado com a mediana pessoal (3+ sessões). Sem histórico, usa as faixas antigas como provisórias.
- **Chat do Mentor:** revisa o laudo contra a transcrição quando contestado e admite erro com clareza (antes era instruído a "defender").
- **Memória na reavaliação:** usa só sessões anteriores à conversa reavaliada; a reavaliação roda da mais antiga para a mais nova.
- **ANALYSIS_VERSION v0.46:** ao abrir o app, todo o histórico é reavaliado com os critérios novos (custo: uma chamada ao Mentor por conversa).

Observação: existe no GitHub a branch `feat/gravacao-retomavel-v045` (gravação retomável, 27/08), nunca integrada. Por isso esta versão foi numerada v0.46. Integrada na v0.47 (08/12/2026).

## Implementado nesta etapa (v0.45)

- A gravação é salva localmente em pequenos trechos enquanto acontece, em vez de existir apenas na memória temporária da página.
- Quando o navegador vai para segundo plano ou a tela é bloqueada, o app pausa a sessão e oferece **Retomar gravação**, **Usar o que foi salvo** ou **Descartar**.
- Se o iPhone encerrar a página, o app recupera a sessão incompleta quando for aberto novamente.
- Quando o microfone anterior não sobrevive ao bloqueio, a retomada cria uma nova parte ligada à mesma reunião.
- Gravações com mais de uma parte são transcritas em ordem. A revisão alerta para conferir os locutores perto da retomada, pois o serviço de transcrição pode trocar os rótulos entre arquivos.
- O áudio local de recuperação é removido depois que todas as partes são transcritas com sucesso ou quando Marcelo escolhe descartar.
- A proteção retomável foi aplicada às conversas reais. O fluxo de ensaio preserva o comportamento anterior para não correr o risco de misturar ensaio recuperado com histórico oficial.
- Validação local concluída: armazenamento, ordenação de partes, recuperação após reabertura e finalização do áudio salvo passaram; carregamento da página não apresentou erros. A interrupção real pelo bloqueio do iPhone ainda exige prova no aparelho publicado.

## Implementado nesta etapa (v0.47) — gravação que não se perde

Motivo: em 08/12/2026 o Marcelo gravou uma conversa e a gravação falhou. A v0.45 (gravação retomável) nunca tinha ido ao ar; a produção ainda guardava o áudio só na memória da página.

Causa encontrada para a tela apagar: o iPhone só aceita o pedido de "manter a tela ligada" logo depois de um toque (exigência do WebKit, o motor do Safari). O app fazia esse pedido só depois de esperar a liberação do microfone e o banco local; quando o iPhone mostrava a pergunta do microfone, a janela do toque já tinha passado, o pedido era recusado, a tela apagava e a gravação morria.

O que mudou:

- **Gravação retomável integrada:** a v0.45 foi juntada à v0.46 sem perder nada das duas.
- **Tela ligada pedida no toque:** o pedido sai no mesmo instante em que o botão Gravar é tocado, antes de esperar microfone e banco. O mesmo já valia para Retomar.
- **Segunda chance:** se o iPhone soltar a tela ligada durante a gravação, o próximo toque na tela pede de novo.
- **Sem pedidos duplicados:** toques seguidos não criam várias travas de tela; ao parar ou se a liberação do microfone falhar, a trava é solta.
- **Aviso atualizado:** quando o iPhone recusa a tela ligada, o aviso diz que a gravação pausa e fica salva (antes dizia que parava).

Teste local (navegador do PC com microfone simulado e com a mesma regra do iPhone de exigir toque recente):

- v0.46: pedido da tela feito 6 s depois do toque, recusado, aviso de bloqueio exibido.
- v0.47: pedido feito no toque, aceito, tela preta ligada; interrupção simulada pausou e salvou 13 trechos; ao reabrir, "Gravação recuperada" com o tempo certo; Retomar criou a parte 2 com a tela ligada de novo; Parar juntou 2 partes; transcrição das 2 partes em ordem, com o aviso de conferir locutores; áudio local apagado depois.
- Trava solta à força durante a gravação: um toque pediu de novo e foi aceito.
- Ainda falta a prova no iPhone de verdade (bloqueio real da tela e retomada).
- Publicada em 08/12/2026 com aprovação do Marcelo: `main` em `b0a6754`; o app no ar mostra v0.47, serve `recording-store.js` e o servidor responde.

## Implementado nesta etapa (v0.48) — repaginação visual

Feita com a skill `repaginar-app`, refinando a identidade aprovada "Aurora Noir" (fundo escuro, degradê violeta para ciano). Só a camada visual mudou: nenhum `id`, chamada ao servidor, chave do armazenamento local ou cálculo foi alterado (conferido contra a v0.47).

- **Fonte:** Plus Jakarta Sans em toda a interface (Inter e Space Grotesk eram proibidas); DM Sans só no wordmark M2Labs e Fraunces só em "por Marcelo Mendes". Botões e campos herdam a fonte (sem isso caíam em Arial).
- **Medidas de app:** texto 16px, apoio 14px, rótulo 12px no mínimo, campos com 16px (o iPhone não amplia ao tocar) e toques de 44px.
- **Celular:** topo congelado; menu de baixo com Gravar, Preparar, Evolução, Regras e Biblioteca, respeitando a área segura; Saúde virou ícone no topo; sem zoom (viewport, `touch-action` e bloqueio do gesto); nada anda para o lado.
- **Desktop (1024px+):** coluna lateral com o menu; tela de gravar com palco (tempo e botão) e painel "Sessão" (rigor, tela preta e banco) ao lado; conteúdo até min(1680px, 96vw); regras, evolução, biblioteca e preparações em duas colunas a partir de 1280px; saúde em três; contexto, revisão e chat em coluna de leitura.
- **Botão de gravar:** só ícone de linha quando parado (o texto "GPS ativo" saiu a pedido do Marcelo); quadrado com "Parar" gravando; play com "Retomar" pausado.
- **Emojis:** trocados por texto ou ícone de linha em botões, etiquetas do laudo e cartões da evolução.
- **Ações do laudo:** "Nova gravação" em destaque e as demais numa grade; botões "Voltar" passaram a discretos.
- **Barra de rolagem lateral escondida** a pedido do Marcelo: rola com dedo, roda do mouse e touchpad. Caixas de texto mantêm a barra.
- **Marca:** rodapé oficial M2Labs (castor em imagem, 40px, sem sombra) e splash com v0.48.
- **Encerrado:** o ramo `app-comportamento` (04/12) ficou coberto por esta versão e pode ser aposentado; ramo de trabalho no GitHub: `repaginacao-v048`.

Teste local (dados fictícios, sem conta real): telas conferidas em 375, 1280 e 1920px; gravação com microfone simulado iniciou, contou o tempo e ao parar levou ao contexto; tela pausada conferida; nenhuma fonte proibida; roda do mouse rola; nenhum erro novo no console. A tecla End não rolou a página no teste, igual à v0.47.

Publicada em 08/12/2026 com aprovação do Marcelo: `main` em `8d01228`; o app no ar é idêntico à `main`, serve `recording-store.js` e o castor, e abriu sem erros no console.

## Implementado nesta etapa (v0.48.1) — correções no iPhone

Marcelo abriu a v0.48 no iPhone (app instalado na tela inicial) e reprovou: menu de baixo cortado ou sumindo ao rolar, topo deixando o texto aparecer por trás, brilho colorido no fundo ("vinheta"), faixa preta embaixo em todas as telas e castor com quadrado branco. Nada disso aparecia no teste do navegador do computador.

- **Menu de baixo cortado:** o `.app` tinha `overflow: hidden`; no iPhone isso recorta também o menu `position: fixed` que fica dentro dele, na altura em que o `.app` termina (por isso sumia ao rolar). No celular o `.app` passou a `overflow: visible` e o corte lateral ficou no `.wrap` (`overflow-x: hidden`).
- **Topo e menu sólidos:** fundo `var(--bg)` opaco, sem transparência nem desfoque.
- **Sem vinheta no celular:** o fundo do `body` ficou liso até 1023px; os brilhos continuam só no desktop.
- **Faixa preta embaixo:** defeito conhecido do iOS em app instalado com barra de horas `black-translucent` e `viewport-fit=cover`: `100dvh` e `100%` vêm menores que a tela pela altura da barra de horas, e o menu fixo sobe junto. Correção: `@media (display-mode: standalone), (display-mode: fullscreen) { html, body { height: 100vh; } }`. Fonte: github.com/LivingSparks10/ios-pwa-status-bar-gap (testado lá no iOS 18; há relatos de variação no iOS 26). Se a faixa continuar, a saída garantida é trocar a barra de horas para `default`.
- **Castor:** o arquivo do repositório era a versão sem transparência (1254px, fundo branco); trocado pelo oficial de `_meta\marca_M2Labs\m2labs-castor.png` (512px, cantos transparentes), com `?v=0481` para o iPhone não usar a imagem velha.

Teste local em 375px: menu inteiro com ícones e nomes, topo e menu opacos, fundo liso, castor sem quadrado, nada anda para o lado, splash conferida. A faixa preta e o corte do menu só se provam no iPhone.

Publicada em 08/12/2026 com aprovação do Marcelo: `main` em `3aa3969`; o app no ar é idêntico à `main`.

## Próxima etapa (v0.48.1)

- No iPhone, fechando o app de vez e abrindo pelo ícone: menu de baixo inteiro em qualquer ponto da rolagem, sem faixa preta embaixo, topo congelado e sólido, pinça e toque duplo sem zoom.
- Seguir valendo a prova da v0.47 abaixo (tela ligada e retomada no iPhone).

## Próxima etapa (v0.47)

- Abrir o app no iPhone, gravar com o Bloqueio Automático no padrão e conferir que a tela não apaga além do tempo normal de bloqueio.
- No meio de uma gravação, bloquear a tela de propósito, reabrir, tocar em Retomar, parar e conferir a transcrição completa das duas partes.
- Se aparecer o aviso de bloqueio automático, registrar a versão do iOS: o pedido de tela ligada pode estar sendo recusado por outro motivo.

## Próxima etapa (v0.46)

- Abrir o app, deixar a reavaliação do histórico terminar e conferir a conversa de 30/09: A2 só no "Tá bom?", sem A7 duplicado, A14 só em posição própria, acertos maiores que zero, padrão "sessão" para A9.
- Se algum laudo mostrar "Checagem automática", usar "Corrigir contexto e reanalisar".
- Calibrar o limite de densidade de A12 com a média pessoal depois de algumas sessões.

## Próxima etapa (anterior)

- Validar a v0.45 no iPhone usando um deploy de prévia: iniciar, bloquear a tela, reabrir, retomar, finalizar e conferir a transcrição completa antes de levar a mudança para a `main`.
- Abrir ou atualizar a v0.44 e confirmar que conversas já salvas aparecem como `0 enviada(s) agora`.
- Criar uma preparação real, corrigir pelo menos uma informação no plano e executar um ensaio completo.
- Confirmar no uso publicado que o ensaio aparece apenas na preparação e não altera os gráficos ou contagens da Evolução.
- Validar o novo laudo com conversas reais e calibrar a diferenciação entre ocorrência, atenção e erro em A12.
- Validar a leitura desktop na publicação e ajustar o que ficar menos confortável de ler.
- Usar a primeira fonte real na Biblioteca e revisar manualmente as propostas antes de qualquer mudança no manual.
