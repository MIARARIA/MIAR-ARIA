# MIAR AI — Relatório da Fase 1: regularização dos testes e diagnóstico de autenticação

## 0. O que este relatório é (e o que não é)

**Executado de verdade:** clone do GitLab, ambiente de teste local, execução completa da suíte da API (antes e depois), typecheck do monorepo, testes dos pacotes de front, correção dos testes em branch isolada, confirmação por evidência de 5 dos apontamentos.

**NÃO executado nesta fase** (não há número honesto para eles ainda):
- Matriz oficial de requisitos com prova de execução; percentuais de implementação, funcionamento, homologação e cobertura por plataforma e por segmento.
- Prontidão comercial por segmento.
- Suíte de ponta a ponta no navegador (`tests/e2e`, 225 arquivos), testes em celular, biometria/WebAuthn em aparelho físico.
- Auditoria funcional tela a tela do Gestor, Edita, Supergestora, Cliente, Representante.
- Atualização dos Manuais de Fábrica (depende da sua aprovação da metodologia).

**Não calculo percentual de prontidão sem a matriz.** Qualquer número de "% pronto" agora seria estimativa, o que você proibiu.

## 1. Referência

| Item | Valor |
|---|---|
| Repositório | GitLab `Ciamiarai/miar-ai`, branch `main` |
| Commit de referência | `7ac777467d30f54e36020fa60d25a3cb5991af26` (04/12/2026, "Merge branch 'gestor/promocoes'") |
| Branch do trabalho (local, **não enviada**) | `claude/regulariza-testes-autenticacao` — commits `c191123` e `b09ae9c` |
| Ambiente | Linux, Node 22.23, pnpm 10.28, PostgreSQL 16.15 local em `127.0.0.1:55432`, bancos descartáveis; Docker indisponível |
| Comando | `CI=true DATABASE_URL=postgres://postgres:postgres@127.0.0.1:55432/miar_test bash scripts/test-api.sh` (a trava `miar_test`/55432 do script foi mantida) |
| Evidências | `relatorio-auditoria/evidencias/` (`api-baseline.log`, `api-pos1/2/3.log`, pastas `api-*/*.tap`, `typecheck-*.log`, `front-libs-testes.log`); patch em `regularizacao-testes.patch` |

Observação: a sessão abriu o repositório do GitHub `MIARARIA/MIAR-ARIA`, que só contém um ZIP de 1,6 MB. Não foi usado. Não acessei Merge Requests nem o banco de produção/Render/Neon. Não verifiquei trabalho simultâneo de outros agentes além do `git log` do clone (últimos commits sobre Promoções).

## 2. Números reais dos testes da API (antes e depois)

| | Antes (commit 7ac7774) | Depois (branch) |
|---|--:|--:|
| Testes executados | 1.255 | 1.284 |
| Aprovados | 1.103 | 1.248 |
| Reprovados | 126 | 11* |
| Ignorados (skip) | 26 | 25 |
| Taxa de aprovação (aprov. ÷ conclusivos) | 1.103 ÷ 1.229 = **89,7%** | 1.248 ÷ 1.259 = **99,1%** |
| Erros de tipagem (`pnpm run typecheck`) | 2 (`edita-conectores.test.ts`) | **0** |

\* O 12º arquivo (`supergestora-equipe-custos`) foi corrigido depois da última execução completa e **passou em execução isolada**, não numa quarta rodada completa. Logo, o número oficial medido é 11; o esperado é 10. Para fechar, rodar a suíte completa de novo.

O baseline reproduziu quase exatamente a auditoria anterior (1.249 / 1.095 / 128 / 26): os números dela eram reais e reprodutíveis.

O total subiu 29: 2 são testes novos meus; os outros 27 não investiguei (provavelmente casos que antes não chegavam a rodar).

**Pacotes de front e libs (execução separada, `evidencias/front-libs-testes.log`):**
- `lib/i18n`: 70/70. `artifacts/gestor`: 88/88 (via `pnpm test`).
- `lib/api-client-react`: 36/37 pelo script; o 1 reprovado passa com o resolvedor `tsx` (config do executor, não defeito).
- **Testes que nenhum script executa:** Cliente 10 arquivos, Caixa 2, Gestor 2. Rodados à mão: Cliente 10/10 (1 só com `tsx`), Gestor 2/2, Caixa 1/2 (`fila-offline.test.ts` reprova; causa não investigada). **Supergestora, Representante e Família têm 0 testes unitários.**

**Ignorados (25):** 23 no grupo padrão, 2 no hotelaria-browser. Existem ainda cerca de 189 `skip` condicionais por variável de ambiente no código; quais efetivamente pularam não foi analisado por teste.

**Não executados:** 225 arquivos E2E de navegador, `check:tenant`, o grupo `miar-edita-gates`, bateria de ataque do job `security`, k6.

## 3. O que foi corrigido (sem enfraquecer segurança)

1. **Causa raiz da maioria das falhas:** o servidor exige, para dono e representante, `mfa:true` **e** `authMethod` ∈ {passkey, e-mail, totp}; para a Supergestora, `authMethod='totp'` mais uma linha em `supergestora_sessions` com `mfa_verified_at`. Os testes montavam tokens à mão, sem isso (401 `MFA_REQUIRED`).
2. **Solução estrutural** (não é "mfa:true" solto): `api-server/src/test-support/sessoes-de-teste.ts` monta o token com `completeAuthentication`, a **mesma função** do login real. Recusa `NODE_ENV=production`. O teste `test-support/isolamento.test.ts` prova que nenhum código de produção o importa. Nenhuma checagem do servidor foi alterada.
3. `lib/dono-de-teste.ts` (usado por 27 arquivos) agora delega ao helper. Cerca de 60 arquivos de teste migrados; sessões da Supergestora nos testes agora gravam `mfa_verified_at`.
4. Baselines de segurança: classifiquei **7 rotas públicas de entrada** (MFA por e-mail, passkeys de representante/supergestora, revogação de aparelho) e **9 rotas com posse por sessão**; cada uma conferida no código antes (limitador, credencial no corpo, filtro SQL por pessoa/dono/cliente).
5. Tipagem (2 erros), `conhecimento.json` regenerado pelo script oficial, ids de pagamento simulados únicos por execução (o banco do grupo padrão é persistente e `payment_id` é UNIQUE), lista de colunas de `familia_eventos` atualizada (2 colunas novas são só identificadores; a asserção de "sem conteúdo" foi mantida).
6. Ambiente: links `chromium-1234 → 1243` e `CHROMIUM_PATH` para os testes de WebAuthn e PDF (fora do repositório).

**Revertido por mim:** movi chamadas `decifrarSegredo` das rotas de pet para a `lib` só para o guard do cofre parar de achá-las. Isso contorna o controle, não corrige. Desfeito; ver defeito D5.

## 4. Falhas remanescentes (11 medidas; 10 esperadas) — classificação

| # | Teste | Causa real | Classe |
|---|---|---|---|
| 1–5 | `autenticador-ilegivel`, `supergestora-excluir-empresa`, `supergestora-refazer-autenticador`, `supergestora-dindin-acesso`, `supergestora-senha` | `reautenticarSupergestora` com `AUTENTICADOR_EXIGIDO=false` confirma ações sensíveis **só com a senha** e ignora o código. Os testes (corretamente, pelo critério antigo) exigem código errado → 401 | 3 (alteração recente) **e risco de segurança: ver D1** |
| 6 | `suporte-gestor` | **Defeito real:** `/suporte/trocar` emite token de dono sem MFA | 1 (ver D2) |
| 7 | `supergestora-meus-aplicativos` | O teste codifica a regra aposentada em 03/12 (representante sem autenticador "continua recusado"; hoje passa com e-mail) | 3 (teste desatualizado; precisa de decisão) |
| 8 | `backup-portatil` | Restauração falha: coluna `mia_preferencias.voz_automatica` não está no `schema.sql` | 1/5 (ver D3) |
| 9 | `schema-drift` | 47 tabelas criadas em runtime ausentes do `schema.sql` | 1 (ver D3) |
| 10 | `cofre` | Rotas `pet-care.ts`, `pets.ts`, `saude-lembretes.ts`, `saude-profissional.ts` leem valor do cofre | 1 ou decisão de arquitetura (ver D5) |

Não reescrevi os testes 1–5 e 7 para "passarem": isso consolidaria uma regra mais fraca sem decisão sua.

## 5. Defeitos reais documentados para correção planejada (Codex)

- **D1 — Supergestora: ações destrutivas e financeiras sem segundo fator.** Em `api-server/src/lib/supergestora-reauth.ts:21-27`, com `AUTENTICADOR_EXIGIDO=false` (`lib/account-mfa.ts`), trocar senha, emitir DinDin, excluir empresa e refazer o autenticador de outra pessoa pedem só a senha. O login da Supergestora ainda exige TOTP. **Decisão necessária:** manter só senha (e reescrever os 5 testes) ou exigir biometria/passkey recente (`hasRecentAuthentication`) nessas ações. Recomendo a segunda.
- **D2 — Acesso de suporte quebrado.** `routes/suporte-gestor.ts:236` assina token de dono sem `mfa`/`authMethod`; `requireOwnerAuth` (`routes/auth.ts:535`) responde 401. O suporte da Supergestora no Gestor não funciona. Correção: `completeAuthentication(..., 'email')` ou método dedicado de suporte, com registro de auditoria.
- **D3 — Schema defasado e gerador quebrado.** 355 tabelas criadas em runtime, 47 fora do `schema.sql` (313 tabelas): `edita_conectores`, `health_*`, `client_health_*`, `mia_audiovisual_*`, `pet_*`, `appointment_early_*`, `account_mfa_isencao` e outras; colunas ALTER também faltam (`voz_automatica`). `scripts/gerar-schema.sh` falha neste commit (22 erros: `DEFAULT` com interpolação `${...}` e `nfce_notas`). Efeito: banco novo e backup/restauração portátil ficam sem essas tabelas.
- **D4 — Cartão no app mascara erro.** `routes/pix.ts:~398`: o `catch` sem log devolve 400 "Mercado Pago não aceitou o cartão" para **qualquer** exceção interna (foi assim que a colisão de chave única apareceu como "recusa"). Registrar o erro e separar falha interna de recusa.
- **D5 — Cofre.** O guard diz "nenhuma rota lê o valor do cofre", mas as rotas de saúde/pet usam `decifrarSegredo` para dados clínicos. Decidir: estreitar o guard (credenciais armazenadas vs. cifra de dado clínico) ou mover a cifra para um serviço. Não mascarar.
- **D6 — Tokens de teste legados ainda fora do helper** em arquivos hoje verdes (`pet-care.integration`, `saude-prontuario.integration`, `ponto-rede`, `tables-pagamento`, `lib/seguranca-etapa1` e outros). Migrar quando forem tocados.
- **D7 — Testes não ligados a script:** Cliente (10), Caixa (2), Gestor (2); `caixa/fila-offline.test.ts` reprovado.

## 6. Apontamentos anteriores — confirmados ou descartados

| Apontamento | Veredito | Evidência |
|---|---|---|
| Academia sem alunos/matrículas/turmas/treinos | **Confirmado** | 0 telas, 0 rotas, 0 tabelas (`aluno`, `matricula`, `turma`); só perfil de cargo "instrutor" em `perfis-segmento.ts:31` |
| Casa de show sem eventos/ingressos/lista VIP | **Confirmado** | 0 telas/rotas/tabelas de ingresso ou lista VIP; só perfil de cargos (`perfis-segmento.ts:34`) |
| Food truck sem operação móvel | **Parcial**: só aparece em catálogo/SEO/onboarding; sem rota ou tabela específica. Telas do Gestor não analisadas |
| Tabelas em runtime fora do schema | **Confirmado**: 47 de 355 | `schema-drift.test.ts`, D3 |
| Rotas sem guard classificadas | **Confirmado e tratado**: 7 sem classificação (todas fluxos de entrada legítimos, agora classificadas) + 9 sem predicado de posse (todas com posse por sessão, conferidas) | `catalogo-*-baseline.ts` |
| Erros de tipagem | **Confirmado e corrigido** (2 → 0) | `typecheck-*.log` |
| Testes E2E incompatíveis com a autenticação | **Não verificado** (E2E não executado) |
| Hotelaria afetada pela autenticação | **Confirmado**: 38 falhas no baseline, 1 hoje (a do `equipe-custos`, já corrigida) |
| Advocacia/contabilidade com limites de permissão | **Não verificado** |
| Roupas/confecções distorcidas por testes | **Parcial**: 3 falhas de `confeccoes.test.ts` eram de token (corrigidas) |
| Restaurante com falhas de mesas/entregas | **Parcial**: grupo `mesa` 13 falhas no baseline, todas de token; hoje 0. Fluxo ponta a ponta não executado |
| Segmentos no manual ausentes da seleção | **Não verificado** |

## 7. Segmentos: o que a fonte oficial diz

- `lib/i18n/segmentos.ts`: **13 grupos e 41 segmentos únicos** (refeicoes 8, fastfood 5, bebidas 6, cafe 3, mercado 5, hospedagem 4, liberais 4, e 1 cada em academia, beleza, pet, moda, bem-estar-adulto, provedor).
- Isso **não confirma** "19 áreas / 20 em Comida" nem "39 sem emBreve". O `emBreve` não é constante de código: vem de `supergestora_segmentos_anotados` no banco (`api-server/src/lib/segmentos-globais.ts`). **A contagem comercial depende do estado do banco de produção, que não acessei.** Preciso da sua autorização (somente leitura) ou de um export.
- Manual de Fábrica: **1.001 identificadores de regra únicos** (`MIAR-XXX-nnn`; o gerador de conhecimento conta 996 regras). Maiores grupos: IA 95, VEN 69, CLI 59, SUP 56, EST 54, REP 53, GES 52, SRV 51, HOS 51.
- Matriz antiga (`docs/auditoria/MATRIZ-MANUAL-X-CODIGO-2026-10-09.md`, 10/10): 811 regras classificadas — 270 implementado, 375 parcial, 154 não implementado, 12 não verificável. É leitura de código, **sem execução**, e já tem quase dois meses. Serve de ponto de partida, não de resultado.

## 8. Autenticação: situação atual (por leitura de código)

- Decisão de 03/12/2026: **o autenticador sai do sistema** para Gestor, Cliente, Representante e equipe (`AUTENTICADOR_EXIGIDO=false`); entram com senha + e-mail/passkey/biometria do aparelho. A Supergestora mantém TOTP no login.
- Dono e representante: a senha só gera um desafio; passam com passkey, código por e-mail ou TOTP (`authentication-policy.ts`). `/auth/mfa/skip` devolve 403 para dono, representante e equipe.
- Biometria: existe WebAuthn/passkey para dono, cliente, representante, supergestora (`routes/passkeys.ts`, `webauthn_credentials`) e credencial biométrica de sessão da Supergestora (`supergestora-session-store.ts`). O teste de WebAuthn em navegador virtual **passou** na suíte; funcionamento em aparelho físico Android/iOS **não foi comprovado**.
- Redundância: `mfa:true` aparece em vários emissores legítimos (`supergestora-gestao.ts`, `representante.ts:506`, `pix.ts:475`, `gestor-meus-aplicativos.ts:57`). Alguns emitem token de cliente/dono sem `authMethod`; não auditei quais deles são recusados por `requireOwnerAuth` (o D2 é um caso confirmado). Vale uma varredura dedicada.
- Não auditado: recuperação de acesso, dispositivos autorizados, renovação/revogação de credenciais, compatibilidade PWA/Android/iOS.

## 9. Dependências externas, físicas e humanas

- **Físicas:** biometria e push em aparelhos Android/iOS reais; impressoras; câmeras.
- **Credenciais externas:** Mercado Pago, Asaas, Stripe, Anam AI, provedores de IA, e-mail (Resend). Os testes usam servidores simulados; **nada foi homologado com provedor real**.
- **Humanas:** pagamento real de Pix, recebimento de código por e-mail, liberação de cobrança no Render.
- **Infra:** Docker não existe aqui; usei Postgres local. O CI (GitLab, 400 min/mês) roda `api-tests` sem `allow_failure`; só o `e2e` de tela é `allow_failure`.

## 10. Próximos passos que dependem de você

1. **D1:** só senha ou biometria/passkey recente nas ações sensíveis da Supergestora?
2. **D5:** o guard do cofre deve ser estreitado ou as rotas de saúde mudam?
3. Posso **enviar a branch** `claude/regulariza-testes-autenticacao` ao GitLab (sem merge, sem deploy)? Branch fora de `ci/*` e sem MR não gasta minutos de CI.
4. Posso consultar, **só leitura**, o estado de `supergestora_segmentos_anotados` e `supergestora_segmentos` na produção, ou você exporta?
5. Autoriza a próxima fase: matriz de requisitos a partir das 1.001 regras, E2E de navegador num ambiente de homologação, e auditoria por plataforma?

A metodologia dos Manuais (item 19) só será escrita depois da sua aprovação.
