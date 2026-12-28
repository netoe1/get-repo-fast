# Guia de Tecnologias e Conceitos — `get-repo-fast` v1

Este guia explica, de forma direta e acessível, **o que é**, **por que usamos** e **como funciona na prática** cada biblioteca, ferramenta e conceito técnico adotado na v1 do `get-repo-fast`. Ele existe para facilitar o uso do projeto e o onboarding de quem for contribuir.

> **Links relacionados:** [README.md](../README.md) · [Especificações (`.specs/`)](../.specs/README.md) · [Regras dos agentes (`.agents/rules/project.md`)](../.agents/rules/project.md)

---

## 1. Visão Geral (Mapa Rápido)

| Tecnologia / Pasta | O que é | Papel no `get-repo-fast` |
| :--- | :--- | :--- |
| **Python 3.11+** | Linguagem de programação | Base do código, fácil de executar, ler e empacotar |
| **`pyproject.toml`** | Arquivo padrão de empacotamento Python (PEP 621) | Declara metadados do pacote e o comando CLI `get-repo-fast` |
| **`pipenv`** | Gerenciador de ambiente virtual e dependências | Isola pacotes do projeto e trava versões via `Pipfile` e `Pipfile.lock` |
| **`httpx`** | Cliente HTTP moderno para Python | Faz requisições `GET` sequenciais (`httpx.Client`) e simula rede em testes (`MockTransport`) |
| **`beautifulsoup4`** | Biblioteca de parsing (leitura) de HTML | Transforma HTML bruto em árvore navegável usando o `html.parser` nativo |
| **`pytest`** | Framework de testes automatizados | Executa os testes offline `TC-01`..`TC-16` com fixtures locais |
| **`ruff`** | Linter e formatador ultrarrápido | Detecta erros simples e padroniza o estilo do código |
| **`.specs/`** | Especificações da v1 | Fonte da verdade de requisitos, arquitetura, parsing e testes |
| **`.agents/`** | Instruções para agentes de IA | Guarda regras sempre ativas e fluxos sob demanda (*skills*) |

---

## 2. Python 3.11+ e `pyproject.toml`

### O que é e por que usamos
Python 3.11+ oferece ótima legibilidade, biblioteca padrão completa (`argparse`, `pathlib`, `dataclasses`, `logging`, `tempfile`, `os.replace`) e excelente suporte a tipagem estática. Além disso, evita depender de bibliotecas pesadas ou navegadores ocultos.

### O que é o `pyproject.toml`
É o arquivo oficial de configuração de projetos Python modernos (padrão PEP 621). Nele ficam:
- Nome, versão e versão mínima do Python (`>=3.11`).
- Dependências básicas e informações de build/empacotamento.
- O **entry point da CLI**, que permite rodar `get-repo-fast <usuario>` diretamente no terminal depois de instalado.

### Conceitos Python importantes neste projeto
- **Type hints:** anotações de tipo nas funções e classes públicas (ex.: `def fetch_page(url: str) -> str:`). Elas **não mudam** como o Python roda, mas documentam o contrato das funções e ajudam editores/revisores a evitar erros.
- **`pathlib`:** módulo nativo para lidar com caminhos de arquivo de forma segura em vez de concatenar strings com `/` manualmente.
- **`stdout` vs. `stderr`:** todo programa de terminal tem dois canais de saída de texto. O `stderr` é reservado para mensagens de log (`[INFO]`, `[WARN]`, `[ERROR]`), mantendo o `stdout` limpo caso alguém redirecione ou encadeie comandos no terminal.

---

## 3. `pipenv` (`Pipfile` e `Pipfile.lock`)

### O que é um ambiente virtual
Em vez de instalar bibliotecas "globalmente" no computador (onde um projeto pode quebrar o outro por conflito de versões), um **ambiente virtual** cria uma pasta isolada só para as dependências do `get-repo-fast`.

### Como o `pipenv` funciona
O `pipenv` junta o gerenciamento de ambiente virtual e a lista de dependências em **dois arquivos** na raiz do projeto:

| Arquivo | Para que serve | Vai para o Git? |
| :--- | :--- | :---: |
| **`Pipfile`** | Lista legível escrita por humanos: `[packages]` (necessárias para rodar) e `[dev-packages]` (só para desenvolver/testar, como `pytest` e `ruff`) | **Sim** |
| **`Pipfile.lock`** | Arquivo gerado automaticamente que "trava" a versão exata e o hash de cada biblioteca (incluindo subdependências), garantindo que o ambiente fique idêntico em qualquer máquina | **Sim** |
| **`.venv/`** | Pasta com o Python e os pacotes instalados localmente (pode ser recriada a qualquer momento) | **Não** |

### Comandos do dia a dia
```bash
pipenv install              # Instala dependências de runtime (ou cria o ambiente pelo Pipfile)
pipenv install --dev        # Instala também ferramentas de desenvolvimento (pytest, ruff)
pipenv run pytest           # Executa os testes dentro do ambiente isolado
pipenv run ruff check .     # Roda o linter dentro do ambiente isolado
pipenv shell                # (Opcional) Abre um terminal já dentro do ambiente virtual
```

---

## 4. `httpx` (Modo Síncrono + `MockTransport`)

### O que é e por que usamos
O `httpx` é a biblioteca que faz as requisições HTTP `GET` para baixar o HTML público das páginas do GitHub e o texto bruto de `README.md` em rotas `raw.githubusercontent.com`.

### Síncrono vs. Assíncrono (e por que aqui é síncrono)
- **Síncrono (`httpx.Client`):** envia uma requisição, **espera ela terminar**, aplica a pausa configurada (`--delay`) e só então envia a próxima. Isso garante por construção a restrição **`CON-04` (concorrência = 1)**, reduzindo o risco de bloqueio temporário por frequência (`HTTP 429`).
- **Assíncrono (`httpx.AsyncClient`):** dispara várias requisições ao mesmo tempo. **Não usamos** na v1 justamente porque quebraria `CON-04`.

### O que é `httpx.MockTransport`
Durante os testes automatizados (`pytest`), não queremos depender da internet nem ficar batendo no GitHub real. O `httpx.MockTransport` é um recurso nativo do `httpx` que **intercepta** cada requisição feita pelo `httpx.Client` e devolve uma resposta falsa controlada em memória (ex.: HTML salvo em arquivo local, erro `404`, bloqueio `429` ou timeout). Assim testamos até cenários difíceis de reproduzir na vida real, 100% offline e em milissegundos.

```python
import httpx


def handler(request: httpx.Request) -> httpx.Response:
    if request.url.path == "/usuario-inexistente":
        return httpx.Response(404, text="Not Found")
    return httpx.Response(200, text="<html>...</html>")


client = httpx.Client(transport=httpx.MockTransport(handler))
```

---

## 5. `beautifulsoup4` com `html.parser`

### O que é parsing de HTML
Quando baixamos uma página do GitHub via `GET`, recebemos apenas um texto longo cheio de tags HTML (`<html>`, `<meta>`, `<a>`, `<article>`...). Fazer **parsing** é transformar esse texto bruto em uma estrutura navegável para encontrar informações com segurança, sem usar expressões regulares frágeis.

### Por que `html.parser` nativo
O `beautifulsoup4` aceita diferentes "motores" por baixo dos panos. Escolhemos o **`html.parser`**, que já vem embutido no próprio Python:
- Zero dependências externas em C para compilar.
- Zero navegador oculto/headless (respeita **`CON-03`** — sem Playwright, Selenium ou Puppeteer).
- Mais que suficiente para nosso **parsing minimalista** (tags `meta`, links de repositório, barra de linguagens e contêiner de README).

### Exemplo minimalista
```python
from bs4 import BeautifulSoup

soup = BeautifulSoup(html, "html.parser")
meta = soup.find("meta", attrs={"name": "description"})
descricao = meta.get("content") if meta else None
```

> Repare que, se a tag não existir, o parser devolve `None` em vez de inventar um texto. A conversão para a string literal `não disponível no HTML` acontece só na hora de montar o `.md` final (`CON-05`).

---

## 6. `pytest` e Fixtures Offline

### O que é o `pytest`
É o framework de testes mais comum do ecossistema Python. Ele procura automaticamente arquivos `test_*.py` e funções `def test_...()`, executa cada uma e mostra um resumo claro do que passou ou falhou.

### O que são *fixtures*
*Fixtures* são **dados de entrada prontos e salvos no projeto** — no nosso caso, arquivos `.html` e `.md` locais que imitam páginas reais do GitHub (com descrição real, com descrição boilerplate, sem README, com paginação, etc.). Elas garantem que os casos de teste `TC-01`..`TC-16` sejam rápidos, repetíveis e 100% offline.

```bash
pipenv run pytest
```

---

## 7. `ruff` (Linter e Formatador)

O `ruff` reúne duas ferramentas que cuidam da qualidade e consistência do código Python:

| Comando | Função | O que faz na prática |
| :--- | :--- | :--- |
| `pipenv run ruff check .` | **Linter** | Aponta problemas como imports não usados, variáveis sobrando, erros comuns e desvios de PEP 8 |
| `pipenv run ruff format .` | **Formatador** | Ajusta automaticamente indentação, quebras de linha, aspas e espaçamento |
| `pipenv run ruff format --check .` | **Verificação de formatação** | Apenas confere se o código já está formatado (usado antes de commits e no CI) |

---

## 8. Fluxo de Engenharia e Conceitos do Projeto

### Conventional Commits + Commits Sequenciais
Cada commit representa **uma única mudança lógica** em ordem de dependência (por exemplo: primeiro configuração, depois módulo, depois testes). As mensagens seguem o formato em inglês:

```text
<tipo>(<escopo opcional>): <descrição imperativa curta>
```

Exemplos de tipos: `feat` (nova funcionalidade), `fix` (correção), `docs` (documentação), `test` (testes), `refactor` (reestruturação sem mudar comportamento), `build` (empacotamento/dependências), `ci` (GitHub Actions), `chore` (manutenção).

### Spec-Driven Development (`.specs/`)
Em vez de sair programando direto, **especificamos antes** em `.specs/`:
- **`CON-XX`:** restrições inegociáveis (o que nunca pode ser quebrado).
- **`RF-XX` / `RNF-XX`:** requisitos funcionais (o que o sistema faz) e não-funcionais (como deve se comportar).
- **`CA-XX`:** critérios de aceitação (*Dado / Quando / Então*).
- **`TC-XX`:** casos de teste que comprovam os requisitos.
- **`TASK-XX`:** tarefas pequenas e ordenadas de implementação.

### Customizações de Agentes (`.agents/`)
A pasta `.agents/` organiza instruções para assistentes/agentes de IA:
- **`rules/project.md`:** regra curta e **sempre ativa** com as decisões e restrições do projeto.
- **`skills/<nome>/SKILL.md`:** guias passo a passo (`python`, `git`, `github`, `spec-driven-development`) carregados **sob demanda**, evitando poluir o contexto do agente quando não são necessários.

---

## 9. Glossário Prático da v1

- **HTML bruto:** o código HTML exato que o servidor do GitHub entrega em um `GET`, antes de qualquer JavaScript rodar no navegador.
- **Rota raw (`raw.githubusercontent.com`):** endereço estático público que entrega o conteúdo puro de um arquivo (como o `README.md` sem interface do site ao redor). Usado como *fallback* quando o HTML principal não traz o README completo.
- **HTTP `429`, `Retry-After` e *backoff*:** `429` significa "muitas requisições em pouco tempo". Quando isso acontece, o servidor pode enviar o cabeçalho `Retry-After` dizendo quantos segundos esperar. *Backoff* é a pausa crescente entre novas tentativas (`2s`, `5s`, `10s`) caso esse cabeçalho não venha.
- **Cache em disco simples vs. `--refresh`:** salvar o HTML bruto em `cache/{usuario}/{repo}.html` evita repetir downloads durante ajustes do parser. Não tem validade automática (sem TTL/ETag); para buscar tudo de novo, basta passar `--refresh`.
- **Boilerplate:** texto padrão automático inserido pelo GitHub quando o autor não escreveu uma descrição (ex.: `"Contribute to user/repo development by creating an account on GitHub."`). A v1 descarta esse texto e grava `não disponível no HTML`.
- ***Path traversal*:** tentativa (acidental ou maliciosa) de escapar de uma pasta usando caminhos como `../../etc/passwd`. O `disk_cache` bloqueia isso garantindo que todo arquivo gravado fique dentro de `{cache_dir}`.
- **Escrita atômica:** em vez de sobrescrever o `.md` final diretamente (correndo risco de corromper o arquivo se o processo cair no meio), gravamos primeiro em um arquivo temporário na mesma pasta e depois renomeamos (`os.replace`).
- **Rebaixamento de headings:** como cada README entra dentro de `### README.md` (nível 3), títulos `#` internos são convertidos para `####` (e no máximo `######`) para manter a hierarquia do documento final — sem mexer em `# comentários` dentro de blocos de código cercados (```` ``` ```` ou `~~~`).
