# CODEX Audit — World Gazetteer / Interactive World Map

## Escopo e premissas desta auditoria

Esta auditoria foi solicitada para continuar o projeto **sem reiniciar do zero** e reconciliar especificação vs implementação.

No estado atual do repositório clonado, os artefatos obrigatórios citados no enunciado **não estão presentes** (AGENTS.md, documentação, protótipos e dataset). Portanto, a auditoria abaixo é um diagnóstico técnico do que está efetivamente versionado hoje e um plano de desbloqueio incremental.

## Inventário real encontrado no repositório

Árvore real (HEAD atual):

- `README.md`

Não foram encontrados:

- `AGENTS.md`
- `docs/WORLD_MAP_SPEC.md`
- `docs/CURRENT_STATE.md`
- `docs/ROADMAP.md`
- `prototypes/Plano - Mapa Interativo.dc.html`
- `prototypes/Mapa Interativo v0.dc.html`
- `prototypes/Mapa Interativo v1.html`
- `data/gazetteer-sa-v2.json`

---

## 1) Arquitetura existente

Não há arquitetura de aplicação auditável neste snapshot. O repositório contém apenas um `README.md` mínimo.

## 2) Funcionalidades que já funcionam

Não há funcionalidades de produto executáveis neste snapshot (sem código-fonte de frontend/backend, sem scripts de build/test, sem dados canônicos).

## 3) Partes do plano anterior já implementadas

Não é possível validar implementação prévia do plano por ausência dos arquivos de especificação e implementação.

## 4) Divergências entre implementação e especificação

Divergência crítica de baseline:

- A especificação/tarefa assume um projeto já existente com múltiplos artefatos.
- O repositório atual não contém esses artefatos para comparação.

Conclusão: antes de qualquer evolução técnica, é necessário restaurar a baseline documental e de código.

## 5) Dívida técnica

Dívida técnica imediata (bloqueante):

1. **Ausência de fonte única de verdade versionada** (spec, estado atual, roadmap e dados).
2. **Ausência de estrutura de projeto** (pastas, código e convenções).
3. **Ausência de automação de qualidade** (testes/lint/build).

## 6) Dependências externas

Não há manifesto de dependências (`package.json`, `requirements.txt`, etc.) neste snapshot.

Dependências presumidas (a confirmar quando baseline for restaurada):

- Stack web para visualização cartográfica (potencialmente D3 e ecossistema associado).
- Fonte de dados geográficos administrativos reais (estados/províncias/departamentos).

## 7) Riscos de continuar crescendo HTML monolítico

Mesmo sem o HTML atual no repositório, os riscos arquiteturais descritos no enunciado permanecem válidos:

- Acoplamento excessivo entre UI, modelo de domínio geográfico e lógica de gameplay.
- Dificuldade de separar camadas obrigatórias (física, administrativa, funcional, futebolística).
- Baixa testabilidade e alto custo de evolução por regressões visuais/lógicas.
- Reuso limitado de componentes e impossibilidade de validação de schema em pipeline.

## 8) Avaliação do schema atual do gazetteer

`data/gazetteer-sa-v2.json` não está presente; portanto não foi possível auditar campos, chaves, cardinalidades, normalização ou consistência semântica dos níveis:

`World -> Continent -> Country -> MacroRegion -> AdministrativeSubdivision -> City`.

## 9) Plano de migração incremental (sem redesign completo nesta fase)

### Fase 0 — Desbloqueio de baseline (obrigatória)

1. Restaurar no repositório os arquivos obrigatórios da task (docs/prototypes/data).
2. Congelar um snapshot canônico inicial para auditoria comparativa.
3. Definir convenção de versionamento para dados e protótipos.

### Fase 1 — Auditoria técnica completa (após baseline restaurada)

1. Mapear módulos e responsabilidades atuais.
2. Classificar camadas existentes em:
   - geografia física
   - geografia administrativa
   - geografia funcional
   - geografia/gameplay futebolística
3. Reclassificar explicitamente Voronoi como camada de influência (não administrativa).

### Fase 2 — Hardening de modelo e validação

1. Definir schema versionado do gazetteer (com validação automática).
2. Validar integridade hierárquica entre níveis geográficos.
3. Criar testes focados para invariantes de dados.

### Fase 3 — Refatoração incremental de código

1. Extrair lógica de domínio para módulos independentes de rendering.
2. Reduzir monolito HTML para componentes com fronteiras claras.
3. Manter compatibilidade visual/funcional durante transição.

## 10) Arquivos a preservar, refatorar ou aposentar

Com o snapshot atual:

### Preservar

- `README.md` (como ponto de entrada inicial, até ser expandido).

### Refatorar

- N/A no estado atual (não há código auditável).

### Aposentar

- N/A no estado atual.

Após restauração da baseline, esta seção deve ser atualizada com lista objetiva por arquivo.

---

## Milestones propostos

### M0 — Restaurar baseline documental/técnica

**Entregáveis**
- Arquivos obrigatórios presentes e versionados.
- Inventário de referência confirmado.

**Critério de aceite**
- Auditoria completa torna-se executável sem lacunas bloqueantes.

### M1 — Auditoria reconciliada (spec x implementação)

**Entregáveis**
- Mapa de arquitetura atual.
- Tabela de aderência vs divergência por requisito.
- Classificação formal das 4 geografias.

**Critério de aceite**
- Aprovação humana da classificação conceitual e fronteiras de camada.

### M2 — Contrato de dados (gazetteer)

**Entregáveis**
- Schema versionado.
- Validações automatizadas de consistência hierárquica.

**Critério de aceite**
- Dataset passa em validação sem alteração indevida de dados canônicos.

### M3 — Refatoração incremental do runtime cartográfico

**Entregáveis**
- Separação progressiva entre domínio, dados e rendering.
- Voronoi formalmente tratado como camada de influência.

**Critério de aceite**
- Sem regressão funcional e com cobertura mínima de testes-alvo.

---

## Comandos e verificações executados nesta task

- `find . -maxdepth 3 -mindepth 1 -print`
- `git status --short --branch`
- `git branch -a`
- `git remote -v`
- `git fetch --unshallow origin`
- `git fetch origin main:refs/remotes/origin/main`
- `git ls-tree --name-only -r origin/main`

Resultado: os artefatos esperados pela task não existem na cópia atual do repositório nem na branch `origin/main`.

## Limitações encontradas

1. Repositório praticamente vazio (apenas `README.md`).
2. Impossibilidade de cumprir a leitura obrigatória dos arquivos listados no enunciado por ausência física.
3. Impossibilidade de executar testes/lint/build por falta de projeto executável.

## Árvore recomendada do projeto (target)

```text
worldmapsystem/
  docs/
    WORLD_MAP_SPEC.md
    CURRENT_STATE.md
    ROADMAP.md
    CODEX_AUDIT.md
  data/
    gazetteer/
      gazetteer-sa-v2.json
      schema/
        gazetteer.schema.json
  prototypes/
    Plano - Mapa Interativo.dc.html
    Mapa Interativo v0.dc.html
    Mapa Interativo v1.html
  src/
    domain/
      geography/
      gameplay/
    map/
      layers/
      rendering/
    app/
  tests/
    data/
    domain/
    integration/
  README.md
```

## Decisões que precisam de aprovação humana

1. **Confirmação da baseline correta**: onde estão os arquivos obrigatórios e qual branch/tag deve ser a referência oficial.
2. **Governança de dados canônicos**: processo de mudança para `gazetteer` (quem aprova e como versiona).
3. **Contrato conceitual das camadas**: definição formal e definitiva entre geografia administrativa vs áreas de influência (Voronoi/gameplay).
4. **Prioridade de milestones**: validar se M0→M3 está na ordem esperada para o roadmap do jogo.

