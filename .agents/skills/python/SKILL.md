---
name: python
description: >-
  Use esta skill ao criar, refatorar, empacotar ou testar código Python no get-repo-fast,
  incluindo pipenv (Pipfile/Pipfile.lock), pyproject.toml, cliente HTTP síncrono, parsing HTML minimalista e testes pytest.
---

# Python (`get-repo-fast` v1)

Diretrizes práticas para implementar o projeto em Python mantendo simplicidade, empacotamento limpo e conformidade estrita com `CON-01`..`CON-05`.

## Diretrizes de Implementação

1. **Versão, Ambiente (`pipenv`) e Empacotamento:**
   - Alvo mínimo **Python 3.11+**.
   - Gerenciar ambiente virtual e dependências com **`pipenv`** (`Pipfile` + `Pipfile.lock`): usar `pipenv install` para dependências de runtime, `pipenv install --dev` para desenvolvimento/testes e instalar o pacote local em modo editável via `pyproject.toml` (entry point CLI `get-repo-fast`).
   - Executar ferramentas e testes dentro do ambiente com `pipenv run ...` (ex.: `pipenv run pytest`).
   - Configurar metadados de empacotamento em `pyproject.toml` (padrão PEP 621).
   - Preferir biblioteca padrão sempre que suficiente (`argparse`, `pathlib`, `dataclasses`, `logging`, `tempfile`, `os.replace`).

2. **HTTP Estritamente Síncrono (`CON-01`, `CON-02`, `CON-04`):**
   - Utilizar cliente HTTP síncrono (`httpx.Client` ou `requests.Session` — confirmar escolha na Rodada 2).
   - **Proibido** usar `asyncio`, `aiohttp`, `httpx.AsyncClient`, `ThreadPoolExecutor` ou `ProcessPoolExecutor` para disparar requisições HTTP.
   - Suportar apenas `GET` com timeout explícito, `User-Agent` honesto, *politeness delay* entre requisições reais e retry simples para HTTP `429`/`5xx`/timeout.

3. **Parsing HTML Minimalista (`CON-03`, `RNF-02`):**
   - Usar `beautifulsoup4` com parser nativo `html.parser` (sem Playwright, Selenium ou Puppeteer).
   - Priorizar atributos estruturais simples, links de repositório, tags `meta` e contêiner de README; evitar seletores CSS profundos e regexes complexas.

4. **Qualidade, Tipagem e I/O Seguro:**
   - Seguir **PEP 8** e adicionar **type hints** em funções, métodos e modelos de dados públicos.
   - Representar internamente dados ausentes como `None` (ou lista vazia) e converter para a literal `não disponível no HTML` somente na renderização (`CON-05`).
   - Isolar erros de rede/HTTP/parsing por repositório, registrando `WARN` claro em `stderr` (`logging` apontando para `sys.stderr`).
   - Gravar arquivos em `UTF-8` com quebras `LF` (`\n`), usando escrita atômica (arquivo temporário no mesmo diretório + `os.replace`).
   - Sanitizar caminhos de cache (`pathlib.Path.resolve()`) garantindo permanência dentro de `{cache_dir}` (`RNF-04`).

5. **Testes Offline com `pytest`:**
   - Manter fixtures HTML/raw locais em diretório de testes.
   - Injetar transporte HTTP mock/stub local nos testes — zero dependência de internet.
   - Cobrir `TC-01`..`TC-16` de [../../../.specs/04-test-plan.md](../../../.specs/04-test-plan.md).

## Checklist de Verificação

1. Rodar `pipenv run pytest` e garantir 100% dos testes passando offline.
2. Conferir ausência de `api.github.com`, `/graphql`, tokens e bibliotecas headless ou de concorrência HTTP no código, em `Pipfile` e em `pyproject.toml`.
3. Se `ruff` estiver configurado no projeto, executar verificação de lint/formatação antes do commit.
