# Emissão automática de notas fiscais

Robô em Python que lê uma planilha com os dados de várias notas e preenche, uma por uma, o formulário de emissão no navegador, sem ninguém digitar nada.

## O problema

Emitir nota fiscal num portal web é repetitivo: abrir o formulário, digitar cliente, endereço, CPF/CNPJ, produto, quantidade e valor, clicar em emitir e começar de novo. Com dezenas de notas no mês, isso toma horas e dá margem para erro de digitação.

## O que o robô faz

1. Abre o Chrome controlado pelo **Selenium**.
2. Faz login no sistema de emissão.
3. Lê a planilha `NotasEmitir.xlsx` com o **pandas**.
4. Para cada linha da planilha, preenche o formulário:
   nome/razão social · endereço · bairro · município · CEP · UF · CPF/CNPJ · inscrição estadual · descrição · quantidade · valor unitário · valor total
5. Clica em **Emitir nota**, que baixa a nota em XML, e recarrega o formulário para a próxima.

## Sobre o sistema de notas

O `login.html` e o `index.html` deste repositório são uma **simulação** de um portal de emissão, para treinar a automação sem mexer num sistema real. A lógica é a mesma para um portal de verdade: só mudam os endereços e os seletores dos campos.

## Tecnologias

- **Python**
- **Selenium** (controle do navegador)
- **pandas** + **openpyxl** (leitura da planilha)
- HTML e JavaScript (portal simulado e geração do XML)

## Como rodar

Precisa do Google Chrome instalado.

```bash
pip install selenium pandas openpyxl jupyter
jupyter notebook EmissaoNF.ipynb
```

> No notebook, ajuste a pasta de download (`download.default_directory`) para uma pasta do seu computador.

## Estrutura

```
EmissaoNF.ipynb           robô de emissão
EmissaoNF_gabarito.ipynb  gabarito de referência
NotasEmitir.xlsx          notas a emitir (dados fictícios)
login.html / index.html   portal de emissão simulado
nota.xml                  exemplo de nota gerada
```

---

Projeto de estudo de automação com Python · [Michaell Dantas](https://github.com/michaelldantas)
