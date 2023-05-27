# Include-Everywhere
## Uma extensão de browser para tornar mais fácil a navegação na internet para pessoas com deficiência visual

---

## Overview:
 
- Para o desenvolvimento desta extensão fizemos o uso de 2 IAs, são elas: openAI, para "reconstruir" o HTML de páginas para que fiquem mais acessíveis e que seja mais tranquilo para uma pessoa com graves problemas de visão se encontrar e saber com certeza o que está fazendo e/ou clicando. Também usamos a Azure Computer Vision para poder gerar descrições para as imagens da página para que desta forma, independentemente se tiver sido colocado uma descrição para qualquer imagem, uma pessoa com deficiência visual poderá saber do que se trata.

---

## Como usar?

- Para acessar de qualquer navegador Chrome, basta entrar na loja de extensões do navegador e pesquisar por "Include Everywhere", deverá aparecer uma extensão com este logo: 

![Logo - Gime copy](https://github.com/Hackatona-AGES-2023/Kroks/assets/62674436/df045de9-1bbd-4605-8013-2ca6638374a9)

- Basta clicar nela agora e adicionar ao seu navegador. Da próxima vez que qualquer site for acessado as IAs em paralelo irão cada uma verificar a pagina e tornar o HTML mais acessível

---

## Como rodar localmente?
#### Backend:
- Para rodar o backend, é necessário criar um arquivo chamado `.env` e adicionar as seguintes variáveis de ambiente nele:
``` zsh
OPENAI_API_KEY="sua chave da open API"
VISION_KEY="sua chave do vision"
VISION_ENDPOINT="seu endpoint do vision"
```
ou, diretamente pelo terminal, para isso, basta rodar os seguintes comandos:
``` zsh
export OPENAI_API_KEY="sua chave da open API"
export VISION_KEY="sua chave do vision"
export VISION_ENDPOINT="seu endpoint do vision"
```
- Agora, basta abrir o terminal e executar os seguintes comandos para entrar na pasta `server/`, instalar as dependências e depois rodar o programa.
``` zsh
cd service/

npm install
npm build
npm start
```
#### Frontend:
- Para rodar a extensão localmente, basta entrar na página de [extensões](chrome://extensions/) do chrome, depois habilitar o modo desenvolvedor e em seguida carregar a extensão no modo sem compactação.
