#  Documentação da Linguagem de Marcação XML

Repositório dedicado ao desenvolvimento de uma documentação técnica sobre **XML (Extensible Markup Language)**, com o objetivo de apresentar seus conceitos, estrutura, sintaxe e aplicações de forma clara e organizada.

O projeto utiliza o **Zensical** para construir e disponibilizar a documentação em formato de site.

##  Objetivo

Criar um material de consulta para estudantes e desenvolvedores que desejam compreender a linguagem XML, desde seus fundamentos até sua utilização na organização e representação de dados.

##  Conteúdo

A documentação aborda os seguintes assuntos:

- Introdução ao XML;
- Conceitos fundamentais;
- Estrutura de um documento XML;
- Elementos e atributos;
- Sintaxe e regras de escrita;
- Validação de documentos XML;
- Exemplos práticos.

##  Tecnologias utilizadas

- **[Zensical](https://zensical.org/)** — geração e gerenciamento da documentação.
- **Markdown** — escrita e organização do conteúdo.
- **XML** — linguagem de marcação estudada no projeto.
- **Git e GitHub** — versionamento e gerenciamento do código.
- **GitHub Actions** — automação do processo de publicação.

##  Executando o projeto localmente

### 1. Clone o repositório

```bash
git clone https://github.com/KerbyCharles/go-dev-docs.git
```

### 2. Entre no diretório

```bash
cd go-dev-docs
```

### 3. Instale o Zensical

```bash
pip install zensical
```

### 4. Inicie o servidor local

```bash
zensical serve
```

O servidor disponibilizará a documentação para visualização no navegador.

##  Estrutura do projeto

```text
go-dev-docs/
│
├── docs/
│   ├── index.md
│   ├── markdown.md
│   └── sintaxe-variaveis.md
│
├── README.md
└── zensical.toml
```

##  Autor

**Kerby Charles**

##  Status do projeto

Concluído.

---

Desenvolvido com [Zensical](https://zensical.org/).