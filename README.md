# MT APP — Organizador de Declaração de Imposto de Renda

Ferramenta para organizar, em um só lugar, os dados e documentos necessários para a declaração anual de Imposto de Renda: informações pessoais, informes de rendimentos bancários e comprovantes mensais (holerites e notas). A ideia é deixar tudo centralizado antes de preencher a declaração oficial, reduzindo erros e retrabalho.

> **Atenção:** este repositório contém apenas a documentação do projeto. **O código-fonte do aplicativo não está aqui** — os únicos arquivos versionados são este README e a licença. Não há demo online nem instalador neste repositório.

## Capturas do aplicativo

As capturas abaixo são do autor e mostram as três seções principais:

### Dados do titular

![Tela de dados do titular](docs/screenshots/01-dados-do-titular.png)

### Informes de rendimentos bancários

![Tela de informes de rendimentos](docs/screenshots/02-informes-de-rendimentos.png)

### Notas e holerites

![Tela de notas e holerites](docs/screenshots/03-notas-e-holerites.png)

## Funcionalidades (conforme a documentação do projeto)

- **Dados do titular:** nome, CPF, data de nascimento, título de eleitor, contato e endereço; indicação de cônjuge, dependentes e residência no exterior; e campo para sinalizar alterações em relação à declaração do ano anterior.
- **Informes de rendimentos bancários:** cadastro de múltiplos bancos com os valores atuais, cálculo do total dos rendimentos declarados e anexo de PDFs dos informes ou extratos.
- **Notas bancárias e holerites:** registro mensal de entradas (receitas), com data, categoria (ex.: "HOLERITE") e valor, para organizar os comprovantes ao longo do ano.

## Como usar

Não há como executar o aplicativo a partir deste repositório, pois o código-fonte não foi versionado. Para torná-lo utilizável, o próximo passo é subir o código do aplicativo (ou indicar onde ele está hospedado) e documentar aqui como rodar e instalar.

## Estrutura de arquivos

```text
Organizador-de-Declaracao-de-Imposto-de-Renda/
├── README.md
├── LICENSE
└── docs/
    └── screenshots/   # Capturas do aplicativo (ver "Capturas do aplicativo")
```

## Limitações e observações

- **Sem código-fonte, sem demo e sem instalador** neste repositório: o conteúdo aqui é descritivo.
- Este aplicativo **não envia a declaração nem substitui o programa da Receita Federal** — ele apenas organiza os dados e documentos para o preenchimento.
- Os dados tratados aqui são sensíveis (CPF, rendimentos, extratos). Qualquer versão futura do aplicativo deve guardar esses dados localmente e nunca enviá-los para servidores sem consentimento.

## Autor

[Matheus Brasil](https://github.com/math4ez)

## Licença

© 2026 Matheus Brasil. Todos os direitos reservados. Este código é disponibilizado apenas para visualização no portfólio; não é permitido copiar, usar, modificar ou redistribuir sem autorização prévia.
