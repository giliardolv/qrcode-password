# Gerador de QR Code e Senha

Um projeto em Node.js que permite gerar QR Codes a partir de links ou textos e criar senhas aleatórias com diferentes combinações de caracteres, conforme definido em um arquivo `.env`. Ideal para aprendizado e automação rápida via terminal.

## Funcionalidades

- Pergunta ao usuário se deseja gerar QR Code ou senha.
- **QR Code**
  - Solicita o link ou texto para gerar.
  - Pergunta se quer em baixa qualidade (no terminal) ou alta qualidade (imagem).
- **Senha**
  - Gera senha aleatória com:
    - Letras maiúsculas e minúsculas
    - Números
    - Caracteres especiais
  - Quantidade de caracteres configurável pelo arquivo `.env`.

## Tecnologias utilizadas

- [Node.js](https://nodejs.org/pt-br)
- [chalk](https://www.npmjs.com/package/chalk) – para cores no terminal
- [prompt](https://www.npmjs.com/package/chalk) – para interações com o usuário
- [qrcode-terminal](https://www.npmjs.com/package/qrcode-terminal) – para gerar QR Codes no terminal

## Pré requisitos

- Node.js (versão >= 16)
- npm ou yarn instalado

## Instalação

1. Clone este repositório:

   ```bash
   git clone https://github.com/seu-usuario/qrcode-password.git
   ```

1. Entre na pasta do projeto:

   ```bash
   cd qrcode-password
   ```

1. Instale todas as dependências:

   ```bash
   npm install
   ```

   ou, se preferir usar yarn:

   ```bash
   yarn install
   ```

1. Crie um arquivo `.env` com as configurações da senha na raiz do projeto (exemplo abaixo):

   ```bash
    UPPERCASE_LETTERS=false
    LOWERCASE_LETTERS=true
    NUMBERS=true
    SPECIAL_CHARACTERS=true
    PASSWORD_LENGTH=8
   ```

   Os valores podem ser ajustados conforme a sua necessidade.

## Como usar

1. Execute o projeto:

   ```bash
   npm run start
   ```

1. Siga as instruções no terminal:

- Escolha se deseja gerar QR Code ou senha. (digite 1 ou 2)
- Para QR Code:
  - Digite o link ou texto.
  - Escolha a qualidade (1 para alta, 2 para baixa).

- Para senha
  - A senha será gerada automaticamente com base nas configurações do `.env`.

## Exemplo de uso

```bash
prompt: Escolha a ferramenta (1 - QRCODE ou (2 PASSWORD: 1
prompt: Digite o link para gerar o QR Code:  www.exemplo.com
prompt: Escolhe o tipo de QR Code (1- normal ou (2- terminal: 1
```

<img src="./assets/qrcode.png" alt="Print do QR Code gerado" width="200">

```bash
prompt: Escolha a ferramenta (1 - QRCODE ou (2 PASSWORD:  2
Senha gerada: 9b^@2$*$
```

## Creditos

Projeto desenvolvido durante o bootcamp de **Node.js** da [DIO](https://www.dio.me/), sob orientação do professor **Felipe Aguiar**.
