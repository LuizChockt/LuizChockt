<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/identity/profile-octocat.webp">
  <source media="(prefers-color-scheme: light)" srcset="./assets/identity/profile-light-premium.webp">
  <img src="./assets/identity/profile-octocat.webp" alt="Luiz Chockt — Python, automação e ferramentas de desenvolvimento." width="1200">
</picture>

[English](./README.md) · [Python](#projetos) · [JavaScript](#projetos-web)

# Olá, sou o Luiz.

Sou advogado e formado em Análise e Desenvolvimento de Sistemas. Uso o Obsidian para organizar minhas notas em Markdown. Foi daí que vieram estes três projetos em Python.

## Projetos

<a href="https://github.com/LuizChockt/clipinbox">
  <img src="https://raw.githubusercontent.com/LuizChockt/clipinbox/main/assets/identity/cover-premium.webp" alt="ClipInbox — Captura de texto no Windows" width="600">
</a>

### [ClipInbox](https://github.com/LuizChockt/clipinbox)

Quando estou lendo um PDF, copio o trecho que quero guardar e pressiono **Ctrl+Alt+M**. O ClipInbox acrescenta a anotação ao `Inbox.md` com data e hora, mesmo com o Obsidian fechado.

```markdown
### 2026-01-02 14:30:00

Rever a cláusula de reajuste.
```

[Baixar para Windows](https://github.com/LuizChockt/clipinbox/releases/latest) · [Como usar](https://github.com/LuizChockt/clipinbox#capturar-um-texto)

<a href="https://github.com/LuizChockt/legal-markdown-organizer/blob/main/README.pt-BR.md">
  <img src="https://raw.githubusercontent.com/LuizChockt/legal-markdown-organizer/main/assets/identity/cover-premium.webp" alt="Legal Markdown Organizer — Prévia das pastas de destino" width="600">
</a>

### [Legal Markdown Organizer](https://github.com/LuizChockt/legal-markdown-organizer/blob/main/README.pt-BR.md)

Antes de organizar uma pasta de documentos jurídicos, uso `--dry-run` para conferir o destino de cada arquivo. O organizador lê o campo `type` do Markdown e, se não reconhecer o tipo, usa o nome do arquivo.

```text
despacho.md
-> Despachos/despacho.md
```

[Ver a simulação](https://github.com/LuizChockt/legal-markdown-organizer/blob/main/docs/demo.txt) · [Testar com os exemplos](https://github.com/LuizChockt/legal-markdown-organizer/blob/main/README.pt-BR.md#início-rápido)

<a href="https://github.com/LuizChockt/markdown-link-auditor/blob/main/README.pt-BR.md">
  <img src="https://raw.githubusercontent.com/LuizChockt/markdown-link-auditor/main/assets/identity/cover-premium.webp" alt="Markdown Link Auditor — Auditoria local de links em Markdown" width="600">
</a>

### [Markdown Link Auditor](https://github.com/LuizChockt/markdown-link-auditor/blob/main/README.pt-BR.md)

Quando duas notas se chamam `Introduction.md`, para qual delas aponta o link `[[Introduction]]`? O auditor mostra os dois caminhos. Também encontra links quebrados e anexos ausentes.

```text
Home.md:10
  [[Introduction]]
  Multiple possible targets
  Possible matches:
  - JavaScript/Introduction.md
  - Python/Introduction.md
```

[Relatório completo](https://github.com/LuizChockt/markdown-link-auditor/blob/main/examples/reports/sample-report.txt) · [Auditar uma pasta](https://github.com/LuizChockt/markdown-link-auditor/blob/main/README.pt-BR.md#início-rápido)

## Projetos web

Duas calculadoras que comecei a escrever quando estudava JavaScript. Ambas rodam no navegador.

- [Calculadora com histórico](https://luizchockt.github.io/CalculadoraAprendizadoJS/) — escolhe uma das últimas cinco contas para editar e calcular de novo. [Código](https://github.com/LuizChockt/CalculadoraAprendizadoJS)
- [Média escolar](https://luizchockt.github.io/Media-Escolar-Calc/) — ajusta os pesos e as notas mínimas. A classificação usa a média antes do arredondamento. [Código](https://github.com/LuizChockt/Media-Escolar-Calc)

[Todos os repositórios](https://github.com/LuizChockt?tab=repositories)
