# Webhooks Alexa + MacroDroid (100% Gratuito)

> **Desenvolvido por:** Elieston Junior

Sistema gratuito e sem limites mensais para disparar macros do **MacroDroid** através de comandos de voz na **Amazon Alexa**, substituindo serviços pagos como o Voice Monkey. Inclui painel web responsivo para gerenciar comandos, URLs e variáveis diretamente pelo celular.

---

## Arquitetura do Projeto

| Serviço | Papel no Sistema | Plano |
| :--- | :--- | :--- |
| **JSONBin.io** | Banco de dados JSON privado que guarda seus comandos e URLs | Gratuito |
| **GitHub Pages** | Hospeda a interface web de cadastro, edição e exclusão | Gratuito |
| **Cloudflare Workers** | Ponte serverless que lê o JSONBin e aciona o MacroDroid | Gratuito (100k req/dia) |
| **Alexa Developer Console** | Skill privada na conta Amazon para reconhecer a voz | Gratuito |

---

## Como Configurar (Resumo Rápido)

### 1. Banco de Dados (JSONBin.io)
1. Crie uma conta gratuita em [jsonbin.io](https://jsonbin.io/) e clique em **+ Create a Bin**.
2. Cole a estrutura inicial e salve como privado:
   ```json
   {
     "webhooks": []
   }
   ```
3. Copie o **BIN ID** (código alfanumérico de 24 caracteres na barra de endereço) e a sua **X-Master-Key** (em *API Keys*).

### 2. Painel Web (GitHub Pages)
1. Edite o arquivo `index.html` deste repositório e substitua `COLE_SEU_BIN_ID_AQUI` pelo seu **BIN ID**.
2. Vá em **Settings > Pages**, selecione a branch `main` (`/(root)`) e salve.
3. Acesse a URL gerada (`https://SEU_USUARIO.github.io/webhooks-alexa/`), informe sua `X-Master-Key` (salva apenas localmente no seu navegador) e cadastre seus webhooks.

### 3. Ponte Serverless (Cloudflare Workers)
1. Crie um Worker gratuito em [workers.cloudflare.com](https://workers.cloudflare.com/) chamado `alexa-macrodroid`.
2. Cole o código do Worker preenchendo seu `BIN_ID` e `API_KEY` (`X-Master-Key`) e clique em **Deploy**.

### 4. Skill Privada (Alexa Developer Console)
1. Crie uma Skill **Custom** em **Portuguese (BR)** com hospedagem **Provision your own** (*Start from scratch*).
2. No **JSON Editor** (*Interaction Model*), configure a intent `DispararWebhookIntent` com o slot `acao` (`AMAZON.SearchQuery`) e amostras como `ativar {acao}`.
3. Em **Endpoint**, selecione **HTTPS**, cole a URL do seu Worker em *Default Region* e marque a opção de **certificado curinga (wildcard)** de subdomínio.

### 5. Rotinas Naturais na Alexa
No aplicativo **Amazon Alexa** (*Mais > Rotinas > +*):
- **Quando isso acontecer:** Voz → `ligar exaustor`
- **Adicionar ação:** Personalizado → `pedir para meu sistema ativar ligar exaustor`

---

## Segurança
A `X-Master-Key` **nunca** é salva no código-fonte público do GitHub; ela fica armazenada exclusivamente no `localStorage` do dispositivo onde você abre o painel web.
