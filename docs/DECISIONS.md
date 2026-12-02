# engyos — Decisions

One-liners for non-obvious choices. Append as made; never rewrite.

## 2026-11-25 — name — engyos (carried from pluvian)
Full story: pluvian docs/DECISIONS.md (same date). ἔγγυος, "guarantor";
EN-yos; chosen on sound + length, meaning landed after.

## 2026-12-01 — repo — ~/projects/engyos + erkos-hq/engyos (private)
Sibling to pluvian, same culture. Seed: docs/ENGYOS.md (IR first,
builder second). Rejected: incubating inside pluvian (different product
lifecycle, would bloat the engine repo).

## 2026-12-01 — posture — engine estática, nunca emissora
Choice: v1 = registro declarativo + engine que verifica o que existe
como texto, sem rede nem credenciais; o que só introspecção viva resolve
degrada honestamente ("could not evaluate"). Why: mesmo padrão do
pluvian (atrito zero; falso positivo é pior que lacuna honesta); emitir
exige uma confiança que só o registro constrói. Fases: introspecção viva
read-only = 2, builder/emissor = 3. Rejected: híbrido com introspecção
na v1 (conectores e credenciais desde o dia 1); autoridade emissora
(contraria IR-first); só registro (não vê nada fora de si).

## 2026-12-01 — product — duas rampas, v1 bottom-up
Choice: v1 serve o dev com agentes locais; o formato do registro nasce
agregável pela rampa top-down (security architect / plataforma) sem
construir a agregação agora. Why: engine estática e zero-install serve
primeiro o bottom-up; o comprador (conversa de consultoria) é top-down e
chega na fase 2. Rejected: top-down desde a v1 (puxa multi-repo e fontes
vivas para dentro da v1); só bottom-up (sem ambição de org).

## 2026-12-01 — schema — identidade amarra a fiador + workload, nunca à chave
Choice: um agente amarra a um fiador (humano responsável) e a um
workload (repo, pipeline, host). Credenciais são nós anexados via grant,
com tipo, escopo e expiração. Why: chave rotaciona, identidade precisa
sobreviver à rotação; registro que amarra à chave apodrece a cada
rotação. Herança (agente local sob a sessão do humano) vira um tipo
modelável. Rejected: identidade = credencial (rotação vira
re-registro); só workload identity (exclui o caso dominante); três
"identidades" sem separar identidade de credencial.

## 2026-12-01 — stack — ADR do pluvian herdado sem re-abrir
Choice: Node/TypeScript via npm/npx, puro JS, version pin em arquivo de
config. Why: o critério decisório do pluvian (atrito de adoção) vale
igual para engyos; o spec 00 referencia o do pluvian e registra só o
que muda. Rejected: re-avaliar a linguagem do engine; ADR do zero.

## 2026-12-01 — repo — packages/cli com um pacote
Choice: layout idêntico ao pluvian (`packages/cli`), sem package.json na
raiz, sem workspaces, lockfile por pacote. Why: os workflows copiam sem
edição; segundo pacote só quando existir uma segunda superfície de
distribuição real. Rejected: layout plano (edita todo workflow
copiado); `schema` + `cli` desde o início; npm workspaces.

## 2026-12-01 — npm — @erkos/engyos fica sem stub (no-op)
Choice: não publicar stub; a primeira publicação é a primeira fatia
rodável por npx, pelo pipeline de release. Why: o scope `@erkos` é
nosso (`@erkos/pluvian` 2.4.4), então a proteção contra squatting vem da
posse do scope, não de um stub; o pluvian nunca reservou o nome simples.
Rejected: stub 0.0.1 (queima uma versão e deixa uma página indexada para
sempre; precedente `@dotzen/dotzen`); reservar também `engyos` sem
scope.

## 2026-12-01 — scope — PDP de runtime fora da v1, sem promessa
Choice: nenhum enforcement de tool-calls em runtime na v1, e nenhum
compromisso de roadmap. Why: é produto de outra forma (está no caminho da
requisição); a fase 3 (emissor) define se precisa de um. Rejected:
declarar como fase 2; hook ou interceptador na v1.

## 2026-12-01 — registry — vive no repo, em .engyos/
Choice: um registro por repositório (`.engyos/registry.ts` +
`engyos.json`), revisável em MR e agregável depois pela rampa top-down.
Configs da home do dev são fonte só nas execuções locais; em CI só o repo
é visível e o engine declara isso. Why: o repo é a unidade revisável e
agregável (mesma topologia do spec 04 do pluvian). Rejected: registro no
nível do usuário (não passa por MR); os dois com merge local.

## 2026-12-01 — dsl — registro em TypeScript com builders
Choice: `.engyos/registry.ts` com builders tipados (`agent()`,
`credential()`, `grant()`). Why: mesma tese do pluvian; estado inválido
não representável, autocomplete, lê como prosa no MR. Rejected:
YAML/JSON/TOML puro (perde exaustividade); declarativo + JSON Schema
(valida no load, não na escrita).

## 2026-12-01 — checks — invariantes + drift; regras por org em v1.x
Choice: camada 1, invariantes do registro presos nos builders (todo
grant tem fiador, escopo, expiração); camada 2, drift embutido
(credencial sem grant; grant expirado cuja credencial ainda existe). Sem
DSL de regras autoráveis na v1. Why: a fatia fina prova registro + drift;
política por org é camada da rampa top-down. Rejected: `.engyos/spec.ts`
com `rule()` na v1; só invariantes (não vê o mundo).

## 2026-12-01 — schema — herança local é um grant
Choice: grant com modo `inheritance`: o registro declara quais agentes
podem herdar a sessão do dev e para quê; o engine aponta herança não
declarada nas execuções locais. Why: é o caso dominante e o menos
governado. Rejected: só apontar sem registro; fora da v1.

## 2026-12-01 — schema — três tipos de credencial desde o dia 1
Choice: `key`, `oidc_client`, `workload_identity` como união
discriminada completa; a engine verifica estaticamente o que vê e degrada
honestamente no resto. Why: o registro dura mais que a engine; schema sem
workload identity forçaria migração na fase 2. Rejected: só o que a
engine verifica; `kind` livre sem exaustividade.

## 2026-12-01 — evidence — inventário local: credencial de agente local não vive em texto de config
Fato (1 máquina, 4 harnesses; evidência, não prova): Claude Code guarda
zero credencial de provedor em texto (login via keychain); opencode e
Gemini não carregam credencial; credenciais chegam aos agentes pelo
ambiente do processo (shell, direnv) e servidores MCP são comandos que
herdam esse ambiente. Literais em texto são raros e acidentais
(`~/.npmrc`, `~/.claude/ide/*.lock`, config do ZCode). CI é a fonte
totalmente legível (`secrets.X`, `id-token: write`, `permissions:`).
Consequência: "estático" precisa incluir nomes do ambiente do processo
(nunca valores); para agente local o caminho principal é o honest-degrade.
Armadilhas: grep por palavra-chave ("token" = orçamento de LLM), arquivo
vazio-mas-presente, nome de env ≠ nome de secret, backups que retêm.

## 2026-12-01 — sources — v1 lê três fontes: CI, configs do repo, nomes do ambiente
Choice: (1) `.github/workflows` (`secrets.X`, `id-token: write`,
`permissions:`); (2) configs MCP/harness do projeto (`.mcp.json`,
`opencode.json(c)`, `.claude/settings.json`, `.cursor/mcp.json`); (3)
nomes de variáveis com cara de credencial no `process.env` e em
`.env*`/`.envrc`, só em execução local, nunca valores. Why: são as fontes
onde o inventário mostrou que a credencial é visível; sem (3) o grant de
herança nunca é verificável. Rejected: configs da home (`~/.zcode`,
`~/.claude`, `~/.npmrc`) na v1 (máquina a máquina, escopo maior; v1.1).

## 2026-12-01 — scope — auth do provedor de modelo fora do escopo v1
Choice: engyos governa credenciais que o agente usa para agir sobre
recursos; a credencial que alimenta o agente (chave ou OAuth do provedor)
é problema do harness. Representável (`purpose: provider_auth`), não
apontada. Why: o harness já é a parte confiável dessa relação; registrar
a própria chave pessoal é burocracia sem ganho de governança. Rejected:
dentro como credencial comum; dentro só quando literal.

## 2026-12-01 — schema — identificador do agente é nome legível único no registro
Choice: slug escolhido por humano, único no registro; workload é campo,
não id; na agregação o namespace é o repo. Why: legível no MR e no
achado; sobrevive a renomear o harness. Rejected: UUID (ilegível); hash
do workload (quebra quando o agente muda de lugar).

## 2026-12-01 — schema — um nível de delegação: ferramenta é nó
Choice: agente usa ferramenta (MCP, comando, skill); a ferramenta detém a
credencial; o grant aponta para o detentor real. Why: o inventário mostra
que quem usa a credencial é o servidor MCP; com esse nó já existe grafo
para checar caminhos. Rejected: modelo plano (sem grafo; o copy do site
fica sem sustentação); grafo completo de delegação desde a v1.

## 2026-12-01 — slice — fatia v0 = CI workflows
Choice: primeiro `engyos check` rodável lê `.engyos/registry.ts`, escaneia
`.github/workflows` (`secrets.X`, `id-token: write`, `permissions:`) e
imprime cada credencial ou federação sem grant. Why: 100% estático, nível
de repo, dados reais (laya, pluvian); mesmo critério do slice do pluvian
(provar a aposta antes de mais design). Ambiente do processo e configs
MCP entram na sequência. Rejected: ambiente primeiro (só local, traz a
heurística de nomes desde o dia 1); MCP primeiro (sinal baixo); as três
juntas.

## 2026-12-01 — cli — init adota o que existe
Choice: `engyos init` escaneia as fontes e pré-preenche um rascunho: cada
achado vira entrada pendente de fiador numa caixa de entrada; não é
grant, porque grant sem fiador é inválido por invariante. O dev promove
no MR. Why: registro vazio é página em branco; mesma lição do `init` do
pluvian (adivinha o layout, é para ser editado). Rejected: só scaffold;
scaffold + `adopt` em v1.1.

## 2026-12-01 — checks — caminho sem cobertura na v1; escalação real em v1.x
Choice: v1 verifica que todo caminho agente → ferramenta → credencial tem
um grant que o cubra. Escalação real (escopo maior que a autoridade do
fiador) exige modelar a autoridade do fiador e fica para o DSL de política
em v1.x. Why: com ferramenta como nó o grafo existe e a checagem é barata;
autoridade do fiador é política por org. Rejected: escalação real na v1;
nenhuma checagem de caminho.

## 2026-12-01 — site — copy "detecta caminhos de escalação" mantém por enquanto
Choice: manter o teaser; rever no launch com o que existir. Why: a página
é placeholder "in design" e a promessa fica para o produto. Rejected:
amolecer agora; remover a frase.

## 2026-12-01 — contract — efeitos e exit codes herdados do pluvian
Choice: block → exit 1 (achado sem grant; grant expirado cuja credencial
ainda existe); warn → 0 (grant fantasma: declarado, não achado em fonte
alguma); couldNotEvaluate → 0, sempre reportado com o motivo, nunca
silencioso. Why: mesmo contrato do pluvian (`reportExitCode` só olha
`Effect.Block`); bloquear lacuna honesta deixaria CI vermelho para todo
grant de herança. Rejected: estrito sobre achado não atribuído; fail
closed total.

## 2026-12-01 — repo — público antes do primeiro publish
Choice: `erkos-hq/engyos` deixa de ser privado antes do primeiro
`npm publish`. Why: `--provenance` exige repo público; specs públicos como
os do pluvian. Rejected: público só no launch (publish sem provenance);
privado por tempo indeterminado.

## 2026-12-01 — docs — cinco specs na Sessão 1, numeração do pluvian
Choice: `00-architecture-decision-record`, `01-product-overview`,
`02-identity-registry`, `03-sources-and-checks`, `04-phases`. Numeração
`NN-` como no pluvian; o `0001-*` do handoff era placeholder. Why: mesmo
formato, mesma leitura de bootstrap. Rejected: só 00-02; um spec
consolidado.

## 2026-12-01 — cli — self-check como snippet que o init imprime
Choice: `init` imprime, sem escrever sozinho, um trecho para
AGENTS.md/CLAUDE.md: antes de usar credencial, secret ou servidor MCP
novo, consultar o registro; sem fiador, parar e perguntar. Why: é o wedge
bottom-up do pluvian transplantado; escrever no AGENTS.md do usuário sem
pedir cruzaria a fronteira do repositório. Rejected: escrita automática;
fora da v1.

## 2026-12-01 — dsl — vocabulário do registro: vouch().by()
Choice: o registro de garantia é
`vouch(agente, credencial).by(fiador).scope(...).until(...)`, exportado
como `vouches`. Why: espelha o tagline ("who vouches for them?"), lê como
frase no MR e evita a colisão de "grant" com OAuth grant types (o
registro tem `oidc_client`). Nota: "grant" nas entradas anteriores deste
arquivo designa o mesmo conceito, o vouch. Rejected: `grant({ sponsor })`
em estilo objeto; `grant().vouchedBy()`; `grant().guaranteedBy()`.

## 2026-12-01 — dsl — preceitos do DSL e do engine do pluvian valem integralmente
Choice: tudo que o pluvian usa no DSL e no engine (Railway Oriented
Programming, vocabulário em const enum e nunca string solta, uniões
discriminadas, exaustividade, validação no builder) vale para engyos sem
reabrir. Why: decisão do usuário na confirmação da Sessão 1; mesma tese,
mesmo leitor. Consequência: os defaults "fiador com valor livre" e
"escopo como string livre" caem e viram tipo. O spec 02 mapeia preceito
por preceito.

## 2026-12-01 — dsl — vocabulário é enum; identificador é string; escopo aberto passa por custom()
Choice: todo conceito de domínio é `enum` regular (não `const enum`,
mesma razão de `isolatedModules` do pluvian); nomes de instância (slug de
agente, nome de secret, nome de variável de env, caminho, data) são
string, como `resource` e `names` no pluvian; escopo de alvo sem módulo
de vocabário passa por `custom('...')`, construtor tipado e marcado na
saída. Why: preceito "no bare strings" do pluvian, com a mesma fronteira
que o pluvian já desenha; `custom()` é a única extensão além da regra,
porque um registro é específico de org por natureza. Substitui os
defaults 4 e 5 da confirmação.

## 2026-12-01 — dsl — escopo de alvo desconhecido é enum da org via scopes({...}); custom() removido
Choice: um alvo que o pacote não conhece é vocabulário da própria org:
`const LogsApi = scopes({ Read: 'logs:read', Write: 'logs:write' })` no
registro, uso `.scope(LogsApi.Write)`. String solta não compila onde
`Scope` é esperado; typo é erro de compilação; a string só vive na
definição. Why: a regra "no bare strings" do pluvian vale integralmente;
`custom('...')` era string embrulhada no call site. Supersedes a cláusula
`custom()` da entrada "vocabulário é enum" acima e o item 5 do spec 00.
Rejected: `custom()` como construtor tipado; só enum do pacote com
`RegistryInvalid` para desconhecido (inviável para API privada).

## 2026-12-01 — sources — literal: forma, nunca conteúdo
Choice: o adaptador classifica cada valor como literal, referência ou
indireção e nada mais (não grava, não faz hash, não imprime). Literal sob
chave com cara de credencial é credencial observada `Via.Literal` e
precisa de vouch como qualquer outra; sem vouch, Block. Why: precedente
no pluvian (`denyPlaintextLocalSecret` decide pelo nome e por ser
literal); mantém "nomes, nunca valores" honesto. `ReasonKind.Unattributable`
sai. Rejected: inspecionar valores com padrões estilo gitleaks (engyos
viraria scanner de segredo); ignorar literais.

## 2026-12-01 — sources — GITHUB_TOKEN só entra quando concede write
Choice: concessões só de leitura no `permissions:` são isentas; qualquer
`write` torna o token automático uma credencial observada, que precisa de
vouch com esses escopos. `id-token: write` continua sendo a afirmação de
identidade federada, não um write do token. Why: o token existe em todo
workflow; exigir vouch sempre faria todo repo falhar no primeiro check.
Rejected: sempre no escopo (ruído no dia um); fora do escopo.

## 2026-12-01 — sources — permissão decidida fora do texto é couldNotEvaluate(DefaultApplies)
Choice: bloco `permissions:` ausente → couldNotEvaluate com
`DefaultApplies`, exit 0. engyos não vira linter de permissões na v1;
regra "fixe suas permissões" é DSL de política em v1.x. Rejected: Warn
embutido; Block.

## 2026-12-01 — schema — fiador é sempre pessoa na v1; SponsorKind.Team sai
Choice: `SponsorKind` fica com Github, Email e OidcSub. Quem responde é
um humano nomeável; `Team` volta com o DSL de política quando houver
regra sobre time. Rejected: manter `Team` com o autor do MR como humano.

## 2026-12-01 — checks — escopo do vouch é allowlist, Block
Choice: tudo observado fora da lista de escopos do vouch é
`ScopeExceeded`, Block. Why: escopo é o que dá sentido a "com que escopo"
no registro. Rejected: escopo descritivo; allowlist com Warn.

## 2026-12-01 — checks — herança é coberta pela união dos vouches do repo
Choice: na execução local, um nome de variável é coberto se qualquer
vouch de herança do repo o listar; sem atribuição a agente. Atribuição
por usuário corrente (`git config user.email` = fiador) fica para v1.x.
Why: o ambiente do processo é do dev, não de um agente. Rejected: só o
fiador corrente (depende de handle bater); flag `--agent`.

## 2026-12-01 — workflow — TDD e o gate de qualidade, semântica e segurança do pluvian valem integralmente
Choice: tudo que o pluvian impõe sobre o próprio código (TDD red →
green → refactor, camadas de teste, piso de cobertura, `tsc` strict,
ESLint, Prettier, Semgrep, CodeQL, gitleaks, `npm audit`, Renovate, pin
de digest, gate antes do publish) vale para engyos item por item. Nada de
"copiado do pluvian" genérico. Why: decisão do usuário na Sessão 1, ao
abrir o PR; a linha W1-W4 do spec 00 nomeava as ferramentas mas não o
contrato. Consequência: spec `05-development-workflow.md`, escrito a
partir do inventário dos arquivos reais do pluvian, não da memória.

## 2026-12-01 — evidence — inventário do gate real do pluvian (arquivos, não docs)
Fato: o que o pluvian impõe difere do que ele descreve em dois pontos.
Actions são pinadas por tag major (`@v7`) e o renovate.json não tem
`:pinDigests`, embora o spec 07 recomende digest; o ESLint não é
type-aware (sem `project` no eslint.config.js), embora o DECISIONS de
2026-11-06 diga que é. Também achado: Stryker é só dev, sem piso, só em
evaluate.ts; CodeQL exige repo público no plano free (igual ao erkos-dev);
fixtures com segredo falso dependem de allowlist no .gitleaks.toml; o
frontmatter do code-quality nomeia um eslint-plugin-security que não está
instalado. Consequência: o spec 05 copia o que está ligado e registra as
duas divergências numa tabela, cada uma a um `one-liner` de distância.

## 2026-12-01 — repo — público desde já; só squash; dois rulesets
Choice: `erkos-hq/engyos` virou público em 2026-12-01 (adianta "público
antes do primeiro publish", decisão já tomada); merge só por squash, com
a branch de origem apagada; rulesets `protect-main` (deleção, force push
e histórico linear em `refs/heads/main`) e `protect-release-tags`
(deleção e update em `refs/tags/v*`), sem ator com bypass. Why: o GitHub
pediu proteção de branch e o plano free só entrega rulesets e CodeQL
para repo público (403 verificado nas duas APIs); o conteúdo já era
público-safe (varredura sem email, token ou caminho absoluto). Diferença
do pluvian: `non_fast_forward` em main, que lá só existe em tags.
Pendente: os checks `test`, `audit`, `semgrep`, `gitleaks` entram em
`protect-main` quando houver CI. Rejected: GitHub Pro (pago,
desnecessário para uma pessoa); manter privado e sem proteção.

## 2026-12-01 — repo — ruleset de main espelha o pluvian ao pé da letra
Choice: `non_fast_forward` removido e o ruleset renomeado para
`require-ci-on-main`; ficam `deletion` e `required_linear_history`, como
no pluvian, e os checks de status entram quando houver CI. Why: decisão
do usuário ("espelhar o pluvian ao pé da letra"). Supersedes a cláusula
`non_fast_forward` da entrada anterior. Consequência: force push em main
volta a ser possível para quem tem write, a mesma exposição que o pluvian
tem hoje; deletar main e histórico não linear continuam bloqueados.

## 2026-12-01 — deps — app do Renovate na org em modo "all repositories"
Choice: a instalação do Renovate em `erkos-hq` passou de "selected" para
"all"; engyos e todo repo futuro ficam cobertos sem ativação manual.
Why: cada repo novo repetia o passo (pendência registrada no handoff do
erkos-dev); o usuário trocou o modo. Consequência: o `renovate.json`
copiado do pluvian entra no PR do scaffold junto do primeiro
`package.json`, para não nascer PR de onboarding. Rejected: adicionar
repo a repo.

## 2026-12-01 — evidence — terceira divergência doc/config do pluvian: Renovate
Fato: o spec 07 do pluvian diz "grouped, weekly" com `:pinDigests`; o
`renovate.json` real não tem schedule nem `:pinDigests`. O arquivo:
`config:recommended`, `:semanticCommitsDisabled`, `prConcurrentLimit: 10`,
três grupos com prefixo (`deps:` para dependências de produção e de dev
do packages/cli, `ci:` para github-actions), majors com aprovação no
dashboard, o major do TypeScript bloqueado, alertas de vulnerabilidade
com label security. Consequência: o spec 05 foi corrigido para descrever
o arquivo, e a tabela de divergências ganhou a terceira linha.

## 2026-12-02 — evidence — instalação "all repositories" nasce em Silent
Fato: no painel da Mend (developer.mend.io), o `erkos.dev` mostra
"Dependency Updates (Renovate): Silent" e por isso não tem issue
Dependency Dashboard nem PR, embora o Renovate já tenha rodado e
encontrado updates. O doc da Mend (Mend-hosted Apps Configuration) diz
que a instalação com a opção "All repositories" cai em Silent
(`dryRun=lookup`: "It is not just no PRs, it is also no Issues"), e que a
instalação com repos selecionados "always leads to onboarding PRs". O
pluvian entrega PRs porque era instalação com repo selecionado.
Consequência: o "cobertos sem ativação manual" da entrada de 2026-12-01
não vale do lado da Mend; o spec 05 §Renovate foi corrigido. Pendente
(usuário): trocar "Dependency Updates (Renovate)" de Silent para o modo
ativo, para o engyos ou na org inteira, e conferir depois que a issue
Dependency Dashboard aparece.
