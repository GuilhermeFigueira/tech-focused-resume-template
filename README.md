# tech-focused-resume

[English](#english) | [Português](#português)

## English

Modular, ATS-friendly résumé template for software developers.

## Quick start

```sh
typst init @preview/tech-focused-resume:0.1.2
```

This creates a ready-to-edit résumé project. To use the package in an existing
document, import its public definitions:

```typ
#import "@preview/tech-focused-resume:0.1.2": *
```

## Minimal example

The `resume` function configures the page and applies the résumé layout to the
content that follows it. Pass it to a show rule with `resume.with(...)`:

```typ
#import "@preview/tech-focused-resume:0.1.2": *

#show: resume.with(
  header-info: (
    author: (
      name: "Jane Doe",
      headline: "Software Engineer",
    ),
    contact: (
      info: (
        email: "jane.doe@example.com",
        github: "janedoe",
      ),
    ),
  ),
  style: (
    accent-color: "#26428b",
    paper: "a4",
  ),
)

#section("Summary")[
  Software engineer focused on building reliable web applications.
]

#section("Work Experience")[
  #work(
    company: "Acme Corp",
    title: "Software Engineer",
    dates: dates-helper(start-date: "2022", end-date: "Present"),
    tech-stack: "TypeScript, React, Node.js",
    modality: "Remote",
    location: "São Paulo, Brazil",
  )[
    - Built and maintained production web applications.
    - Improved delivery workflows through automation.
  ]
]
```

## Configuration

### `resume`

`resume` accepts the following dictionaries:

| Parameter | Description |
| --- | --- |
| `header-info` | Configures the author and contact information shown at the top of the page. |
| `style` | Configures the accent color, font, paper size, font size, and page margins. |
| `config` | Sets the document language and regional conventions. |
| `document-metadata` | Sets the PDF title, description, and keywords. |

The main `header-info` options are:

| Parameter | Description |
| --- | --- |
| `style` | Header arrangement: `"row"` or `"column"`. |
| `author.name` | Name displayed in the header. |
| `author.headline` | Professional headline displayed below the name. |
| `author.position` | Author alignment: `left`, `center`, or `right`. |
| `author.uppercase` | Whether to uppercase the name and headline. |
| `contact.info` | Contact values such as `email`, `github`, `linkedin`, `phone`, `location`, and `personal-site`. |
| `contact.show-icons` | Whether to display icons next to contact values. |
| `contact.show-sensitive-info` | Whether to display `phone` and `location`. |
| `contact.position` | Contact alignment: `left`, `center`, `right`, or `horizon`. |
| `contact.gap` | Spacing between contact values when not using `horizon`. |

The `style` options are `accent-color`, `font`, `paper`, `font-size`, and
`margin`. The `margin` dictionary accepts `top`, `bottom`, `left`, and `right`.
The default language and region are `"en"` and `"us"`.

## Components

All components accept a content block where indicated, so entries can contain
paragraphs, lists, links, or other Typst content.

### `section` and `grid-section`

Use `section(title)[content]` for a full-width section. Use
`grid-section(columns: ..., gutter: ..., sections: (...))` to place multiple
sections side by side. Each item in `sections` is normally created with
`section("Title")[content]`.

### `work`

```typ
#work(
  company: "Acme Corp",
  company-category: "Fintech",
  title: "Software Engineer",
  tech-stack: "TypeScript, React",
  dates: dates-helper(start-date: "Jan 2022", end-date: "Present"),
  modality: "Hybrid",
  location: "New York, NY",
  columns: (2fr, 1fr),
)[
  - Describe an achievement.
]
```

### `edu`

```typ
#edu(
  institution: "University of Example",
  location: "Boston, MA",
  degree: "B.Sc. in Computer Science",
  dates: dates-helper(start-date: "Aug 2019", end-date: "Aug 2023"),
  columns: (1fr, 1fr),
)[
  Relevant coursework or academic achievements.
]
```

### `project`

`project` supports an optional role, URL, tagline, relation, and relation type.
When `relation` is provided without `relation-type`, it is displayed in italic
without a leading hyphen. When both are provided, they are displayed in italic
with the relation type followed by a hyphen.

```typ
#project(
  name: "TaskFlow",
  role: "Lead Developer",
  tagline: "Team task management platform",
  dates: dates-helper(start-date: "Mar 2023", end-date: "Aug 2023"),
  relation: "University of Example",
  relation-type: "Capstone Project",
  url: "https://github.com/janedoe/taskflow",
  columns: (2fr, 1fr),
)[
  - Describe the project and its impact.
]
```

For a personal project without an associated type, provide only `relation`:

```typ
#project(
  name: "Budget Tracker",
  tagline: "Personal finance tracking tool",
  dates: dates-helper(start-date: "Feb 2022", end-date: "Jul 2022"),
  relation: "Personal Project",
  columns: (1fr, 1fr),
)[
  - Describe the project and its impact.
]
```

For an open source contribution, use `role` to describe your contribution
and `url` to link to the repository:

```typ
#project(
  name: "OpenForms",
  tagline: "Accessible form components for web applications",
  role: "Open Source Contributor",
  dates: "Oct 2024",
  url: "https://github.com/janedoe/openforms",
  columns: (3fr, 1fr),
)[
  - Describe your contribution and the impact you made.
  - Describe how you collaborated with the community.
]
```

### `certificates`

```typ
#certificates(
  name: "AWS Certified Cloud Practitioner",
  issuer: "Amazon Web Services",
  date: "Mar 2025",
  url: "https://aws.amazon.com/certification",
)
```

### `extracurriculars`

```typ
#extracurriculars(
  activity: "Open-source contributor",
  dates: dates-helper(start-date: "2024", end-date: "Present"),
)
```

### `skills` and `languages`

Use these components with a list. They remove list markers while preserving
inline formatting such as `*bold labels*`:

```typ
#skills[
  - *Languages:* TypeScript, Python, SQL
  - *Tools:* Git, Docker, GitHub Actions
]

#languages[
  - *English:* Fluent
  - *Portuguese:* Native
]
```

### `dates-helper`

`dates-helper(start-date: ..., end-date: ...)` joins two dates with an em dash.
It is useful for keeping date formatting consistent:

```typ
dates: dates-helper(start-date: "Jan 2022", end-date: "Mar 2022")
dates: dates-helper(start-date: "Jul 2022", end-date: "Present")
```

## Fonts

The package does not distribute fonts. The selected font must be available in
the user's Typst environment. The default is `Calibri`; the included example
uses `New Computer Modern`, which can be replaced with any installed font.

## Credits

Based on [basic-resume](https://github.com/stuxf/basic-typst-resume-template)
by stuxf, and adapted from
[simple-technical-resume](https://github.com/steadyfall/simple-technical-resume-template)
by steadyfall. Also inspired by [RenderCV](https://github.com/rendercv/rendercv).

## Third-party assets

The icons in `src/assets/icons/` are from [Font Awesome Free](https://fontawesome.com)
(v7.3.1) by Fonticons, Inc., licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
They are not covered by this package's license.

## License

The package library in `src/` is licensed under the MIT License. See
[LICENSE](LICENSE).

The starter files in `template/` are licensed under the MIT-0 License. See
[LICENSE-MIT-0](LICENSE-MIT-0). This allows users to modify and redistribute
their initialized projects without attribution requirements.

The Font Awesome icons in `src/assets/icons/` are third-party assets and are
licensed separately under CC BY 4.0 as described above.

## Português

Template modular de currículo, compatível com sistemas ATS, para desenvolvedores
de software.

### Início rápido

```sh
typst init @preview/tech-focused-resume:0.1.2
```

Isso cria um projeto de currículo pronto para edição. Para usar o pacote em um
documento existente, importe suas definições públicas:

```typ
#import "@preview/tech-focused-resume:0.1.2": *
```

### Exemplo mínimo

A função `resume` configura a página e aplica o layout do currículo ao conteúdo
que vem depois dela. Passe-a para uma regra `show` com `resume.with(...)`:

```typ
#import "@preview/tech-focused-resume:0.1.2": *

#show: resume.with(
  header-info: (
    author: (
      name: "Jane Doe",
      headline: "Engenheira de Software",
    ),
    contact: (
      info: (
        email: "jane.doe@example.com",
        github: "janedoe",
      ),
    ),
  ),
  style: (
    accent-color: "#26428b",
    paper: "a4",
  ),
)

#section("Resumo")[
  Engenheira de software focada na criação de aplicações web confiáveis.
]

#section("Experiência profissional")[
  #work(
    company: "Acme Corp",
    title: "Engenheira de Software",
    dates: dates-helper(start-date: "2022", end-date: "Presente"),
    tech-stack: "TypeScript, React, Node.js",
    modality: "Remoto",
    location: "São Paulo, Brasil",
  )[
    - Criei e mantive aplicações web em produção.
    - Melhorei os fluxos de entrega por meio de automação.
  ]
]
```

### Configuração

#### `resume`

`resume` aceita os seguintes dicionários:

| Parâmetro | Descrição |
| --- | --- |
| `header-info` | Configura as informações do autor e de contato exibidas no topo da página. |
| `style` | Configura a cor de destaque, a fonte, o tamanho do papel, o tamanho da fonte e as margens da página. |
| `config` | Define o idioma do documento e as convenções regionais. |
| `document-metadata` | Define o título, a descrição e as palavras-chave do PDF. |

As principais opções de `header-info` são:

| Parâmetro | Descrição |
| --- | --- |
| `style` | Organização do cabeçalho: `"row"` ou `"column"`. |
| `author.name` | Nome exibido no cabeçalho. |
| `author.headline` | Título profissional exibido abaixo do nome. |
| `author.position` | Alinhamento do autor: `left`, `center` ou `right`. |
| `author.uppercase` | Define se o nome e o título devem ser convertidos para maiúsculas. |
| `contact.info` | Valores de contato, como `email`, `github`, `linkedin`, `phone`, `location` e `personal-site`. |
| `contact.show-icons` | Define se ícones devem ser exibidos ao lado dos valores de contato. |
| `contact.show-sensitive-info` | Define se `phone` e `location` devem ser exibidos. |
| `contact.position` | Alinhamento dos contatos: `left`, `center`, `right` ou `horizon`. |
| `contact.gap` | Espaçamento entre os valores de contato quando `horizon` não é usado. |

As opções de `style` são `accent-color`, `font`, `paper`, `font-size` e
`margin`. O dicionário `margin` aceita `top`, `bottom`, `left` e `right`.
O idioma e a região padrão são `"en"` e `"us"`.

### Componentes

Todos os componentes aceitam um bloco de conteúdo quando indicado, portanto as
entradas podem conter parágrafos, listas, links ou outro conteúdo Typst.

#### `section` e `grid-section`

Use `section(title)[content]` para uma seção de largura total. Use
`grid-section(columns: ..., gutter: ..., sections: (...))` para posicionar
várias seções lado a lado. Cada item em `sections` normalmente é criado com
`section("Title")[content]`.

#### `work`

```typ
#work(
  company: "Acme Corp",
  company-category: "Fintech",
  title: "Engenheiro de Software",
  tech-stack: "TypeScript, React",
  dates: dates-helper(start-date: "Jan 2022", end-date: "Presente"),
  modality: "Híbrido",
  location: "Nova York, NY",
  columns: (2fr, 1fr),
)[
  - Descreva uma conquista.
]
```

#### `edu`

```typ
#edu(
  institution: "Universidade de Exemplo",
  location: "Boston, MA",
  degree: "Bacharelado em Ciência da Computação",
  dates: dates-helper(start-date: "Ago 2019", end-date: "Ago 2023"),
  columns: (1fr, 1fr),
)[
  Disciplinas relevantes ou conquistas acadêmicas.
]
```

#### `project`

`project` aceita opcionalmente uma função, uma URL, uma descrição curta, uma
relação e um tipo de relação. Quando `relation` é informado sem
`relation-type`, ele é exibido em itálico sem um hífen inicial. Quando ambos
são informados, eles são exibidos em itálico, com o tipo de relação seguido por
um hífen.

```typ
#project(
  name: "TaskFlow",
  role: "Desenvolvedor Líder",
  tagline: "Plataforma de gerenciamento de tarefas em equipe",
  dates: dates-helper(start-date: "Mar 2023", end-date: "Ago 2023"),
  relation: "Universidade de Exemplo",
  relation-type: "Projeto de Conclusão",
  url: "https://github.com/janedoe/taskflow",
  columns: (2fr, 1fr),
)[
  - Descreva o projeto e seu impacto.
]
```

Para um projeto pessoal sem um tipo associado, informe apenas `relation`:

```typ
#project(
  name: "Budget Tracker",
  tagline: "Ferramenta de controle de finanças pessoais",
  dates: dates-helper(start-date: "Fev 2022", end-date: "Jul 2022"),
  relation: "Projeto Pessoal",
  columns: (1fr, 1fr),
)[
  - Descreva o projeto e seu impacto.
]
```

Para uma contribuição de código aberto, use `role` para descrever sua
contribuição e `url` para vincular ao repositório:

```typ
#project(
  name: "OpenForms",
  tagline: "Componentes de formulário acessíveis para aplicações web",
  role: "Colaborador de Código Aberto",
  dates: "Out 2024",
  url: "https://github.com/janedoe/openforms",
  columns: (3fr, 1fr),
)[
  - Descreva sua contribuição e o impacto gerado.
  - Descreva como você colaborou com a comunidade.
]
```

#### `certificates`

```typ
#certificates(
  name: "AWS Certified Cloud Practitioner",
  issuer: "Amazon Web Services",
  date: "Mar 2025",
  url: "https://aws.amazon.com/certification",
)
```

#### `extracurriculars`

```typ
#extracurriculars(
  activity: "Colaborador de código aberto",
  dates: dates-helper(start-date: "2024", end-date: "Presente"),
)
```

#### `skills` e `languages`

Use estes componentes com uma lista. Eles removem os marcadores da lista e
preservam formatação inline, como `*rótulos em negrito*`:

```typ
#skills[
  - *Linguagens:* TypeScript, Python, SQL
  - *Ferramentas:* Git, Docker, GitHub Actions
]

#languages[
  - *Inglês:* Fluente
  - *Português:* Nativo
]
```

#### `dates-helper`

`dates-helper(start-date: ..., end-date: ...)` une duas datas com um travessão.
É útil para manter a formatação das datas consistente:

```typ
dates: dates-helper(start-date: "Jan 2022", end-date: "Mar 2022")
dates: dates-helper(start-date: "Jul 2022", end-date: "Presente")
```

### Fontes

O pacote não distribui fontes. A fonte selecionada deve estar disponível no
ambiente Typst do usuário. O padrão é `Calibri`; o exemplo incluído usa
`New Computer Modern`, que pode ser substituída por qualquer fonte instalada.

### Créditos

Baseado no [basic-resume](https://github.com/stuxf/basic-typst-resume-template),
de stuxf, e adaptado do
[simple-technical-resume](https://github.com/steadyfall/simple-technical-resume-template),
de steadyfall. Também inspirado pelo [RenderCV](https://github.com/rendercv/rendercv).

### Ativos de terceiros

Os ícones em `src/assets/icons/` são do
[Font Awesome Free](https://fontawesome.com) (v7.3.1), da Fonticons, Inc.,
licenciados sob [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Eles não estão cobertos pela licença deste pacote.

### Licença

A biblioteca do pacote em `src/` é licenciada sob a Licença MIT. Consulte
[LICENSE](LICENSE).

Os arquivos iniciais em `template/` são licenciados sob a Licença MIT-0.
Consulte [LICENSE-MIT-0](LICENSE-MIT-0). Isso permite que os usuários
modifiquem e redistribuam seus projetos inicializados sem requisitos de
atribuição.

Os ícones do Font Awesome em `src/assets/icons/` são ativos de terceiros e são
licenciados separadamente sob CC BY 4.0, conforme descrito acima.
