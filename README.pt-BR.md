<div align="center">

<img src="https://momaiassistente.studio/icon.png" width="160" alt="MomAI" />

# MomAI

**A assistente que vê, escuta, fala e age nos seus sistemas.**

[![Último release](https://img.shields.io/github/v/release/WesleyQDev/MomAI-App?style=for-the-badge&label=%C3%BAltimo%20release&color=8B5CF6)](https://github.com/WesleyQDev/MomAI-App/releases) [![Microsoft Store](https://img.shields.io/badge/Microsoft_Store-baixar-0078D4?style=for-the-badge&logo=microsoft)](https://apps.microsoft.com/detail/9nm4jg67cgcd?hl=pt-BR&gl=BR) [![Documentação](https://img.shields.io/badge/docs-guia%20do%20usu%C3%A1rio-0EA5E9?style=for-the-badge&logo=readthedocs&logoColor=white)](https://momaiassistente.studio/docs/pt-BR/)

[English](README.md) | Português (BR)

</div>

## O que é a MomAI?

A MomAI é uma assistente para Windows e Linux. Você fala com ela por texto ou voz, e ela trabalha no seu computador e nos seus serviços conectados por meio de extensões: abre programas, responde no WhatsApp, acende luzes, lê seu e-mail e mostra cada etapa enquanto trabalha.

Você pode rodar os modelos na sua própria máquina, sem chave de API. Se preferir um provedor em nuvem, conecte sua própria chave e escolha um modelo diferente para chat, agentes, visão e resumos.

Você pode usar a MomAI sem conta. A conta é opcional: crie uma quando quiser saldo em moedas e compras na loja, com pedidos e itens vinculados a essa conta.

Este repositório é a casa pública dos releases da MomAI e da documentação de extensões. O código-fonte do aplicativo não é distribuído aqui.

## Baixar

- **Windows 10/11 (x64):** [Microsoft Store](https://apps.microsoft.com/detail/9nm4jg67cgcd?hl=pt-BR&gl=BR) (recomendado) ou o [instalador direto](https://github.com/WesleyQDev/MomAI-App/releases/latest/download/MomAI-Installer.exe).
- **Linux (x64):** o pacote `.flatpak` em [Releases](https://github.com/WesleyQDev/MomAI-App/releases). Instale o Flatpak primeiro e depois rode `flatpak install --user ./MomAI-<versão>.flatpak`. O runtime do Flatpak é baixado na primeira instalação.
- **MomAI Server (avançado):** builds standalone do servidor para Windows e Linux/Termux também estão em [Releases](https://github.com/WesleyQDev/MomAI-App/releases).

O download da MomAI é gratuito. Provedores em nuvem são opcionais e podem cobrar pelos preços deles próprios. No Windows, a Microsoft Store é o canal recomendado; o instalador direto e o pacote Linux são publicados aqui.

## Destaques

- **Chat que lembra.** Converse por texto ou voz. A MomAI guarda fatos das suas conversas na memória, e você revisa, edita, fixa ou apaga esses itens em Configurações > Memória.
- **Voz, mãos livres.** Diga "Luna" para acordar a MomAI, fale naturalmente e ouça as respostas enquanto elas são geradas. Escolha as vozes locais Kokoro ou a voz online Edge.
- **Modelos locais ou em nuvem.** Rode MomAI Lite, Pro ou Ultra na sua CPU/GPU, ou conecte Google Gemini, OpenAI, Groq, DeepSeek, OpenRouter, OpenCode Zen ou OpenCode Go com sua própria chave.
- **Notas e documentos.** Mantenha vários cofres Markdown, edite no editor embutido, acompanhe o grafo de notas e abra os mesmos arquivos no Obsidian ou em qualquer editor de texto. Anexe arquivos PDF, Word, planilhas e texto ao chat (até 6 anexos, 25 MB por mensagem). Arquivos maiores são indexados na sua máquina e respondidos a partir dos trechos relevantes.
- **Tarefas por extensões.** Extensões adicionam ferramentas, telas e widgets. As oficiais cobrem WhatsApp, automação de desktop, e-mail, casa inteligente, visão, notícias, código e documentos.
- **Uma tela inicial do seu jeito.** Monte seu layout com widgets de chat, lembretes, automações, clima e conteúdo diário. Crie rotinas com horário ou gatilho.
- **Do seu jeito.** Seis idiomas de interface, temas, um pet de desktop, atalhos globais, controles de acessibilidade e um overlay compacto para acesso rápido.

## Veja em ação

[![Assista à demonstração da MomAI](assets/demo-cover.png)](https://www.youtube.com/watch?v=qMNFRyFCZuY)

<sub>Demonstração em português.</sub>

## Telas

<sub>Chat, notas, agenda e loja, no tamanho da janela do app (880 x 670).</sub>

<p align="center"><img src="assets/screenshots/chat.png" width="760" alt="Chat da MomAI"></p>
<p align="center"><img src="assets/screenshots/notes.png" width="760" alt="Notas da MomAI"></p>
<p align="center"><img src="assets/screenshots/agenda.png" width="760" alt="Agenda da MomAI"></p>
<p align="center"><img src="assets/screenshots/store.png" width="760" alt="Loja da MomAI"></p>

## Extensões oficiais

Extensões são opcionais. Cada uma lista suas permissões na loja, e você pode desativar ou remover qualquer uma a qualquer momento.

| Extensão | O que ela adiciona |
| --- | --- |
| [MomAI Desktop](https://github.com/WesleyQDev/momai-desktop) | Abre programas e automatiza tarefas na tela, mostrando cada etapa. |
| [MomAI WhatsApp](https://github.com/WesleyQDev/momai-whatsapp) | Acompanha conversas do WhatsApp e responde por voz ou texto pelo PC. |
| [MomAI Smart Home](https://github.com/WesleyQDev/momai-smarthome) | Controla luzes, TVs, clima, sensores e mais do Home Assistant. |
| [MomAI Vision](https://github.com/WesleyQDev/momai-vision) | Capturas de câmera, alertas de movimento e monitoramento local. |
| [MomAI E-mails](https://github.com/WesleyQDev/momai-emails) | Lê, envia e organiza e-mails sem abrir o navegador. |
| [MomAI News](https://github.com/WesleyQDev/momai-noticias) | Um feed de notícias no estilo Discover, com fontes curadas e próprias. |
| [MomAI Code](https://github.com/WesleyQDev/momai-code) | Terminal com regras de aprovação, edição de arquivos e projetos de código. |
| [MomAI Docs](https://github.com/WesleyQDev/momai-docs) | Documentos, trabalhos acadêmicos, apresentações, podcasts e vídeos explicativos a partir das suas fontes. Extensão paga, vendida na loja. |
| [Holy Bible](https://github.com/WesleyQDev/momai-biblia-sagrada) | Estudo da Bíblia em seis idiomas, 640 hinos, busca, versículo do dia e favoritos. |

Veja o catálogo completo na loja do app ou na [página de extensões](https://momaiassistente.studio/#/extensoes).

## Privacidade, conta e permissões

- **Conta é opcional.** Baixe e use a MomAI como visitante, sem cadastro para começar. Crie uma conta quando quiser saldo em moedas, compras, pedidos e direitos de itens na loja.
- **O local fica no seu computador.** Modelos locais, notas, memória e configurações ficam na sua máquina.
- **Nuvem é sua escolha.** Se você configurar um provedor em nuvem ou um recurso online, aquele serviço recebe os dados necessários para aquela solicitação, e as políticas daquele provedor valem para ela.
- **Permissões aparecem antes de instalar.** As extensões declaram suas permissões na loja. Desative ou remova uma extensão no app quando quiser.
- **Sem analytics.** O app não inclui analytics nem SDKs de rastreamento.
- **Confira o download.** Os releases incluem `SHA256SUMS.txt`. A Microsoft Store é o canal recomendado no Windows.

Leia a [política de privacidade](https://momaiassistente.studio/privacy-policy-momai.html) e as [notas de segurança](https://momaiassistente.studio/#/seguranca).

## Requisitos

- **Windows:** Windows 10 ou 11, x64.
- **Linux:** x64, com Flatpak instalado. A distribuição é um pacote `.flatpak` único em Releases.
- **Hardware:** não há um requisito único para todos os modelos. Modelos locais são baixados no primeiro uso; modelos menores rodam na CPU, e os maiores rodam melhor com GPU.
- **Internet:** necessária para downloads, atualizações, busca na web, catálogo da loja e provedores em nuvem. A inferência local funciona offline depois que os modelos são instalados.

## Documentação e suporte

- [Guia do usuário](https://momaiassistente.studio/docs/pt-BR/): instalação, chat, voz, notas, provedores, extensões e configurações.
- [Changelog](https://momaiassistente.studio/#/changelog): o que mudou em cada versão.
- [Catálogo de extensões](https://momaiassistente.studio/#/extensoes): extensões oficiais e da comunidade.
- [Reportar um problema](https://github.com/WesleyQDev/MomAI-App/issues): informe sua versão da MomAI, sistema operacional e passos para reproduzir. Nunca compartilhe chaves de API, senhas ou dados pessoais.
- [Notas de segurança](https://momaiassistente.studio/#/seguranca): como downloads, provedores e extensões são tratados.

### Criar uma extensão

Extensões são pacotes autocontidos com manifesto, UI React opcional, ferramentas e widgets. O catálogo da loja é servido pelo registro da MomAI em [`v2/store.json`](https://momai-registry.wesleyqueirozdeveloper.workers.dev/v2/store.json).

- [Guia de desenvolvimento de extensões](https://momaiassistente.studio/docs/pt-BR/dev/overview)
- [Guia de publicação](https://momaiassistente.studio/docs/pt-BR/dev/publishing)

## Licença

A MomAI é software proprietário, gratuito para baixar e usar nos termos da [LICENSE](LICENSE). Este repositório hospeda releases públicos, o catálogo de extensões e a documentação pública de extensões; ele não contém o código-fonte do aplicativo.

---

<div align="center">

<sub>A MomAI é desenvolvida pela Wesley Developer Studios.</sub>

</div>
