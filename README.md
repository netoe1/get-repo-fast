# get-repo-fast
get data from all repos, to export to LLM, to create a README.md or process data!
# Especificação v1 — Exportador de Repositórios Públicos do GitHub (via HTML)

## 1. Objetivo
Gerar um único arquivo Markdown (`.md`) consolidado com os repositórios públicos de um usuário do GitHub, formatado para servir como **contexto para LLMs** (resumir, auditar ou responder perguntas sobre os projetos).

## 2. Restrições
- **Sem uso de API oficial:** proibido consumir REST API ou GraphQL do GitHub.
- **Fonte de dados:** exclusivamente HTML público retornado por requisições `GET` e rotas estáticas/raw associadas quando necessário.
- **Sem browser headless:** não utilizar Playwright, Selenium ou engenharia reversa de rotas internas na v1.
- **Concorrência = 1:** execução estritamente sequencial para reduzir risco de bloqueio temporário por frequência.

## 3. Estratégia de Coleta
1. **Descoberta:** realizar `GET` na listagem pública de repositórios do usuário (com paginação simples via parâmetros de página) para obter nomes e URLs.
2. **Coleta por repositório:** realizar `GET` na página principal de cada repositório para extrair apenas o que estiver presente no HTML bruto.
3. **Fallback do README:** se o corpo do `README.md` não vier completo ou legível no HTML principal, tentar leitura via URL estática/raw do arquivo principal.
4. **Parsing minimalista:** priorizar padrões estruturais simples (links de repositório, tags `meta`, contêiner/headings do README). Evitar seletores CSS profundos e expressões regulares complexas.

## 4. Cache em Disco (Simplificado)
- **Objetivo:** evitar repetir requisições `GET` durante desenvolvimento e ajustes do parser.
- **Estrutura:** salvar e ler HTML bruto por chave simples em disco (ex.: `cache/{usuario}/{repo}.html`).
- **Controle:** flag simples para forçar atualização; sem TTL complexo nem invalidação por ETag.

## 5. Campos Coletados e Política Anti-Invenção
Todo dado que não estiver comprovadamente presente no HTML/raw deve ser preenchido literalmente como **`não disponível no HTML`** — sem inferências, estimativas ou dados sintéticos.

| Campo | Origem esperada no HTML/raw | Observação |
| :--- | :--- | :--- |
| **Nome** | Link/título na listagem ou página do repo | Obrigatório para identificar o bloco |
| **Dono** | URL ou cabeçalho da página | Ex.: `@usuario` |
| **URL** | Link público do repositório | Formato `https://github.com/usuario/repo` |
| **Descrição** | Tag `meta` ou bloco de descrição visível | Caso ausente: `não disponível no HTML` |
| **Linguagens / Ferramentas** | Barra de linguagens ou tópicos visíveis no HTML | Sem percentual estimado se não houver no HTML |
| **Colaboradores** | Página estática do repo (se exposto) | Aceito como quase sempre `não disponível no HTML` na v1 |
| **README.md principal** | Contêiner de README no HTML ou fallback raw | Títulos `#` rebaixados para não quebrar hierarquia do `.md` |

## 6. Resiliência e Tratamento de Erros
- **Timeouts e bloqueios:** definir `timeout` nas requisições e aplicar pausa/retry simples em caso de HTTP `429` ou bloqueio temporário.
- **Falha isolada:** erro de rede, HTTP ou parsing em um repositório **não aborta** a geração do `.md` inteiro; registra-se aviso claro no log e o processamento segue para o próximo repositório.

## 7. Estrutura do Arquivo `.md` de Saída

```markdown
# Catálogo de Repositórios — @{usuario}
> Gerado em: {YYYY-MM-DD} | Total: {N} repositórios públicos

## 1. {nome-do-repositorio}
- **Dono:** @{dono}
- **URL:** {url}
- **Descrição:** {descricao ou "não disponível no HTML"}
- **Linguagens / Ferramentas:** {lista ou "não disponível no HTML"}
- **Colaboradores:** {lista ou "não disponível no HTML"}

### README.md
{conteudo do README com headings rebaixados em nível, ou "não disponível no HTML"}

---
