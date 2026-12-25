---
icon: lucide/rocket
---

# Introdução ao XML

Para consultar a documentação oficial e completa do XML, acesse o site do [W3C](https://www.w3.org/XML/).

## Conceitos fundamentais

- **O que é XML?** — Entenda o conceito e a finalidade do XML.
- **Estrutura XML** — Conheça a organização de um documento XML.
- **Elementos e atributos** — Aprenda a criar e organizar informações.
- **Validação XML** — Entenda como verificar a estrutura de documentos.

[w3c]: https://www.w3.org/
[xml]: https://www.w3.org/XML/
[xml-spec]: https://www.w3.org/TR/xml/

## Recursos e exemplos de XML

### Observações importantes

!!! note

    XML significa Extensible Markup Language. É uma linguagem de marcação utilizada para armazenar, organizar e transportar dados.

!!! warning

    XML diferencia letras maiúsculas de minúsculas. Portanto, as tags de abertura e fechamento devem utilizar exatamente a mesma escrita.

!!! tip

    Utilize uma estrutura hierárquica organizada e mantenha os elementos XML corretamente aninhados.

### Exemplo de estrutura XML

```xml
<?xml version="1.0" encoding="UTF-8"?>
<aluno>
    <nome>Kerby</nome>
    <curso>Analise e Desenvolvimento de Sistemas</curso>
</aluno>

### Perguntas frequentes

??? question "O que é XML?"

    XML é uma linguagem de marcação utilizada para estruturar, armazenar e transportar dados.

??? question "Qual é a finalidade do XML?"

    Sua finalidade é organizar informações em uma estrutura hierárquica que pode ser interpretada por diferentes sistemas.

??? question "XML e HTML são a mesma coisa?"

    Não. XML é utilizado para estruturar e transportar dados, enquanto HTML é utilizado para estruturar conteúdos de páginas web.
```xml hl_lines="3" title="Exemplo de documento XML"
<?xml version="1.0" encoding="UTF-8"?>
<aluno>
    <nome>Kerby</nome>
    <curso>ADS</curso>
</aluno>
```

1. > Consulte a [documentação sobre anotações de código](https://zensical.org/docs/authoring/code-blocks/#code-annotations).

    As anotações de código permitem explicar partes específicas de um documento XML.

O código também pode ser destacado diretamente no texto: `#!xml <aluno>Kerby</aluno>`.

## Diagramas de estrutura XML

Os diagramas ajudam a visualizar a organização hierárquica dos elementos de um documento XML.

> Consulte também a [documentação dos Diagramas](https://mermaid.js.org/intro/).

```mermaid
flowchart TB
    A(["Documento XML"]) --> B["Elemento raiz"]

    B --> C["Elemento filho"]
    B --> D["Atributos"]

    C --> E["Subelementos"]
    C --> F["Conteúdo textual"]

    E --> G["Dados estruturados"]

    style A fill:#164e63,color:#fff,stroke:#164e63
    style B fill:#0e7490,color:#fff,stroke:#0e7490
    style C fill:#0891b2,color:#fff,stroke:#0891b2
    style D fill:#0d9488,color:#fff,stroke:#0d9488
    style E fill:#155e75,color:#fff,stroke:#155e75
    style F fill:#155e75,color:#fff,stroke:#155e75
    style G fill:#134e4a,color:#fff,stroke:#134e4a
```

## Notas de rodapé

O XML é uma linguagem de marcação utilizada para estruturar e transportar dados.[^1]

Um documento XML deve possuir um único elemento raiz, que envolve todos os demais elementos.[^2]

[^1]: XML significa Extensible Markup Language (Linguagem de Marcação Extensível).

[^2]: O elemento raiz é o elemento principal da estrutura hierárquica do documento XML.


## Formatação de texto

A documentação XML utiliza diferentes recursos de formatação para destacar conceitos e informações importantes.

- ==XML é uma linguagem de marcação.==
- ^^Elementos XML devem ser corretamente aninhados.^^
- ~~XML é uma linguagem de programação.~~
- H~2~O
- XML^1.0^
- ++Ctrl+S++

### Exemplos de utilização

- **Destaque:** para conceitos importantes.
- **Sublinhado:** para chamar atenção para determinadas informações.
- **Tachado:** para demonstrar informações incorretas ou desatualizadas.
- **Subscrito:** para fórmulas químicas.
- **Sobrescrito:** para referências e expoentes.
- **Teclas:** para apresentar atalhos de teclado.

## Ícones e emojis

Os ícones e emojis podem ser utilizados para destacar informações e melhorar a identificação visual dos conteúdos.

- :file_folder: `:file_folder:` — Organização de arquivos.
- :page_facing_up: `:page_facing_up:` — Documentos XML.
- :computer: `:computer:` — Tecnologia.
- :white_check_mark: `:white_check_mark:` — Validação concluída.
- :warning: `:warning:` — Atenção e alertas.
- :books: `:books:` — Materiais de estudo.

## Expressões e fórmulas

O XML também pode ser utilizado para representar dados matemáticos de maneira estruturada.

Por exemplo, uma expressão matemática pode ser armazenada em um documento XML:

```xml title="expressao.xml"
<?xml version="1.0" encoding="UTF-8"?>
<expressao>
    <operacao>adicao</operacao>
    <valor1>10</valor1>
    <valor2>20</valor2>
    <resultado>30</resultado>
</expressao>
```

## Lista de aprendizado XML

Acompanhe seu progresso durante o estudo da linguagem XML.

- [x] Conhecer o conceito de XML.
- [x] Entender a finalidade do XML.
- [ ] Aprender a estrutura básica de um documento XML.
- [ ] Conhecer elementos e atributos.
- [ ] Aprender sobre namespaces.
- [ ] Estudar DTD e XML Schema (XSD).
- [ ] Aprender a validar documentos XML.
- [ ] Desenvolver exemplos práticos.

## Tooltips (Dicas informativas)

Passe o mouse sobre os termos para visualizar suas descrições.

[XML][xml-tip] é uma linguagem de marcação utilizada para estruturar dados.

[Elemento][elemento-tip] é uma unidade fundamental de um documento XML.

[Atributo][atributo-tip] fornece informações adicionais sobre um elemento.

  [xml-tip]: https://www.w3.org/XML/ "Extensible Markup Language"
  [elemento-tip]: https://www.w3.org/TR/xml/ "Componente estrutural de um documento XML"
  [atributo-tip]: https://www.w3.org/TR/xml/ "Informação adicional associada a um elemento"
