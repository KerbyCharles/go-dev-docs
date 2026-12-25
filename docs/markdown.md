---
icon: simple/markdown
---

# Guia de Sintaxe Markdown

O Markdown é uma linguagem de marcação leve utilizada para formatar textos e organizar conteúdos em documentos. Nesta seção, você encontrará os principais recursos de sintaxe utilizados na construção desta documentação.

## Títulos e cabeçalhos

Os títulos são definidos utilizando o caractere #. O Markdown permite criar até seis níveis hierárquicos de títulos.

```markdown
# Título de nível 1
## Título de nível 2
### Título de nível 3
#### Título de nível 4
##### Título de nível 5
###### Título de nível 6
```

## Formatação de texto

A formatação permite destacar informações importantes e melhorar a organização do conteúdo.

**XML é uma linguagem de marcação.**

*Estrutura hierárquica dos documentos.*

***Conceitos fundamentais de XML.***

~~XML é uma linguagem de programação.~~

`<infNFCom Id="NFCom000910">`


- **Negrito:** destaca conceitos importantes.
- *Itálico:* enfatiza termos e expressões.
- ***Negrito e itálico:*** combina os dois estilos.
- ~~Tachado:~~ indica informações removidas ou incorretas.
- `Código em linha:` destaca elementos e trechos de código.

## Links e imagens

Os links permitem direcionar o leitor para páginas externas ou outras seções da documentação. As imagens ajudam a ilustrar conceitos e exemplos.

```markdown
[Documentação oficial do XML](https://www.w3.org/XML/)

[Especificação XML](https://www.w3.org/TR/xml/)

![Descrição da imagem](imagem.jpg)

![Estrutura de um documento XML](imagem.jpg "Estrutura XML")
```

- **Links:** utilizam colchetes e parênteses.
- **Imagens:** utilizam o sinal `!` antes dos colchetes.
- **Texto alternativo:** descreve a imagem.
- **Título:** apresenta informação adicional.


## Listas

As listas permitem organizar informações e apresentar conteúdos de maneira estruturada.

```markdown
Lista não ordenada:

- Estrutura XML
- Elementos XML
- Atributos XML
  - Atributos obrigatórios
  - Atributos opcionais
  

Lista ordenada:

1. Criar a declaração XML.
2. Definir o elemento raiz.
3. Adicionar elementos filhos.
4. Organizar os dados.
```

**Tipos de listas:**

- **Não ordenada:** utiliza hífen, asterisco ou sinal de adição.
- **Ordenada:** utiliza números seguidos de ponto.
- **Aninhada:** permite criar subitens.

## Citações em bloco

As citações em bloco permitem destacar informações, observações e conceitos importantes.

> XML é uma linguagem de marcação extensível.
> Sua estrutura permite organizar informações de maneira hierárquica.
>
> > Os documentos XML devem possuir um elemento raiz.

- **Citação simples:** utiliza `>` no início da linha.
- **Citação com múltiplas linhas:** permite organizar várias linhas dentro do mesmo bloco.
- **Citação aninhada:** utiliza `>>` para criar uma citação dentro de outra.

## Blocos de código

Os blocos de código permitem apresentar trechos de programação ou linguagens de marcação, preservando sua formatação e facilitando a leitura.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<NFCom>
    <infNFCom Id="NFCom000910">
        <emit>
            <CNPJ>12345678000199</CNPJ>
            <xNome>NetGood LTDA</xNome>
        </emit>
        <total>
            <vNF>1500.00</vNF>
        </total>
    </infNFCom>
</NFCom>
```


## Tabelas

As tabelas permitem organizar informações em linhas e colunas, facilitando a comparação e a visualização de dados.

| Elemento | Descrição |
|----------|-----------|
| XML      | Linguagem de marcação extensível |
| HTML     | Linguagem de marcação utilizada na Web |
| JSON     | Formato de intercâmbio de dados |

- **Cabeçalho:** define os títulos das colunas.
- **Separador:** utiliza hífens (`-`) para separar o cabeçalho dos dados.
- **Linhas:** apresentam as informações da tabela.

## Linhas horizontais

As linhas horizontais permitem separar visualmente seções ou conteúdos de um documento.


```markdown
---

ou

***

ou
___
```

## Listas de tarefas

As listas de tarefas permitem apresentar atividades que podem ser marcadas como concluídas ou pendentes.

- [x] Criar a estrutura inicial da documentação XML.
- [x] Apresentar os conceitos fundamentais.
- [ ] Explicar os elementos e atributos XML.
- [ ] Demonstrar a validação de documentos XML.

## Caracteres especiais

O caractere de barra invertida (`\`) permite exibir símbolos que normalmente possuem uma função especial no Markdown.

Exemplos:

```markdown
\* Asterisco
\_ Sublinhado
\# Cerquilha
\` Crase
```

## Quebras de linha

As quebras de linha permitem controlar a apresentação dos textos e separar conteúdos.

Para criar uma quebra de linha, adicione dois espaços no final da linha:

```markdown
XML organiza informações.  
Cada elemento possui uma função.

XML é uma linguagem de marcação.

Sua estrutura organiza dados de maneira hierárquica.  
```
