# JARVIS — Guia Completo do Aplicativo (v1.0.3)

Bem-vindo à documentação oficial completa do **JARVIS**, um assistente pessoal inteligente de voz, produtividade, programação e automação para computador, criado e desenvolvido por **JefersonPc**.

Este guia reúne tudo o que o JARVIS faz, como ele foi projetado para funcionar, quais chaves e serviços ele utiliza, como a memória e os arquivos internos são organizados, e todas as camadas de segurança, controle e interface disponíveis no aplicativo.

---

## Sumário

1. [O que é o JARVIS e para que foi desenvolvido](#1-o-que-é-o-jarvis-e-para-que-foi-desenvolvido)
2. [Principais diferenciais da arquitetura](#2-principais-diferenciais-da-arquitetura)
3. [Interface HUD e experiência visual](#3-interface-hud-e-experiência-visual)
4. [Comunicação por voz, escuta e fila anti-interrupção](#4-comunicação-por-voz-escuta-e-fila-anti-interrupção)
5. [Todos os recursos e ferramentas nativas](#5-todos-os-recursos-e-ferramentas-nativas)
6. [Tarefas em segundo plano, rotinas e lembretes](#6-tarefas-em-segundo-plano-rotinas-e-lembretes)
7. [Chaves de API, provedores de IA e configurações](#7-chaves-de-api-provedores-de-ia-e-configurações)
8. [Armazenamento interno e memória completa](#8-armazenamento-interno-e-memória-completa)
9. [Sistema de atualização em tempo real com GitHub](#9-sistema-de-atualização-em-tempo-real-com-github)
10. [Segurança, privacidade e autorizações](#10-segurança-privacidade-e-autorizações)
11. [Acesso remoto pelo celular](#11-acesso-remoto-pelo-celular)
12. [Extensões modulares](#12-extensões-modulares)
13. [Limitações transparentes e dependências externas](#13-limitações-transparentes-e-dependências-externas)
14. [Créditos](#14-créditos)

---

## 1. O que é o JARVIS e para que foi desenvolvido

O **JARVIS** (versão **1.0.3**) nasceu para transformar o computador em um ambiente interativo controlado por linguagem natural — por **voz** ou **texto** — combinando uma interface holográfica estilo painel tático com ferramentas reais do sistema operacional.

Em vez de ser apenas um chat de perguntas e respostas, ele foi desenvolvido para atuar em cinco grandes frentes:

1. **Conversa natural em tempo real:** escuta contínua (ou controlada por palavra de ativação / atalho), respostas faladas com baixa latência, suporte a múltiplos idiomas e acompanhamento da conversa na tela.
2. **Produtividade e uso diário:** leitura de documentos (PDF, Word, Excel, PowerPoint, imagens e vídeos locais), pesquisas na internet, resumo matinal com notícias, previsão do tempo, busca de voos, lembretes, rotinas automáticas e abertura de aplicativos e janelas.
3. **Programação e criação de projetos:** leitura estruturada de projetos de código, planejamento antes de alterações grandes, edição assistida de arquivos, diagnóstico de falhas e ajuda na construção de sistemas, sites e aplicativos.
4. **Automação assistida e visão sob demanda:** análise da tela ou da webcam apenas quando solicitado, automação controlada de navegador e interfaces nativas, e gravação local da tela com controles visíveis.
5. **Privacidade, controle e rastreabilidade:** nenhum comando crítico executa às cegas — o JARVIS solicita confirmação explícita em cartões visuais dedicados, permite permissões lembradas com validade limitada, registra um histórico auditável de ações e mantém os dados pessoais isolados no armazenamento interno do usuário.

---

## 2. Principais diferenciais da arquitetura

O aplicativo separa claramente cada responsabilidade em camadas independentes:

- **Thread principal de interface gráfica:** toda a janela, HUD, temas, painéis, gráficos, player de vídeo e cartões de confirmação rodam na interface principal com fluidez e segurança visual.
- **Sessão assíncrona de voz e IA:** a comunicação de áudio, transcrição, execução de ferramentas e controle de turnos ocorre em segundo plano sem travar a janela.
- **Núcleo modular de ferramentas e extensões:** cada capacidade fica em módulos separados e independentes, com catálogo unificado e regras claras de segurança.
- **Camada agnóstica de provedores:** embora o padrão principal seja o **Gemini Live**, toda a base suporta alternar para modelos de linguagem, reconhecimento de fala e síntese de voz locais ou em nuvem configurados pelo próprio usuário.
- **Fila centralizada de falas e turnos:** evita que notificações, alertas e rotinas interrompam o assistente enquanto ele ainda está falando ou respondendo a você.

---

## 3. Interface HUD e experiência visual

A janela principal foi construída em torno de um **HUD holográfico** moderno e altamente personalizável:

### Núcleo central e indicadores de estado
- **Orbe holográfico reativo:** acompanha em tempo real o nível da sua voz quando você fala e a modulação do áudio quando o JARVIS responde.
- **Indicador de estado (Chip de Status):** mostra visualmente o momento atual do sistema:
  - `LISTENING` (Ouvindo)
  - `THINKING` (Processando / Pensando)
  - `SPEAKING` (Falando)
  - `PROCESSING` / `EDITING` (Executando ferramenta ou editando código)
  - `SLEEPING` (Em espera — modo Palavra de Ativação)
  - `MUTED` (Microfone silenciado)
- **Cabeçalho informativo:** exibe o nome personalizado do assistente, o selo da versão ativa (`JARVIS v1.0.3 · ASSISTENTE PESSOAL`), relógio digital (12h ou 24h) e data atual.

### Painéis e áreas interativas
- **Painel de conteúdo central:** abaixo do núcleo, exibe resultados de pesquisas web, resumo de notícias do dia, conteúdo de arquivos lidos, revisões estruturadas, questionários interativos e até vídeos/imagens reproduzidos diretamente no HUD.
- **Central de atividade (Log):** acompanha tudo o que foi dito por você, as respostas do JARVIS, eventos do sistema, status de tarefas em segundo plano e eventuais avisos de erro em linguagem clara.
- **Monitoramento de sistema em tempo real:** gráficos locais exibindo uso de CPU, consumo de memória RAM e tráfego de rede recente.
- **Aplicativos e janelas:** visualização das janelas abertas e controle rápido direto da interface.
- **Campo de envio por texto e anexo de arquivos:** permite digitar comandos silenciosamente ou enviar arquivos/pastas diretamente para análise ou edição assistida.
- **Personalização completa de aparência e rótulos:** na tela **Personalizar o Assistente**, é possível trocar o nome do assistente, o nome pelo qual você quer ser chamado, a voz, a cor principal do HUD (com seletor circular e código hexadecimal), escala da interface e rótulos personalizados dos botões.

### Central do JARVIS (Configurações e Controles)
Pelo menu central, você acessa duas abas organizadas:

- **Aba Configurações:**
  - **Sistema e Acesso:** Acesso Remoto (celular), Criar Atalho na Área de Trabalho, Iniciar com o Sistema (com aviso falado ao ativar/desativar) e Atualizações do GitHub em tempo real.
  - **Preferências do Assistente:** Personalizar o Assistente, Formato de Hora (12h/24h), Dispositivos de Áudio (entrada e saída) e Gerenciador de Memória.
  - **Privacidade e Histórico:** Permissões Lembradas (consulta e revogação), Histórico de Ações e PIN de Desbloqueio.
  - **Extensões e Serviços:** Lista de Extensões (ativar/desativar), Configurações de Extensões e Motor e Provedores.
- **Aba Controles:**
  - **Tela:** Tela Cheia.
  - **Rotinas e Voz:** Resumo da Manhã (ativar/desativar com confirmação por voz), Palavra de Ativação (`Hey Jarvis` — com download guiado do detector local), Ativar ou Colocar em Espera manualmente, e Apertar para Falar (Push-to-Talk).

---

## 4. Comunicação por voz, escuta e fila anti-interrupção

Um dos pontos mais cuidados do JARVIS v1.0.3 é a naturalidade e estabilidade da fala:

### Modos de entrada de voz
1. **Escuta contínua com Guarda de Eco:** o JARVIS monitora o microfone continuamente e mede a latência real do alto-falante, ignorando o retorno da própria voz na sala (cauda de eco) para nunca responder a si mesmo.
2. **Palavra de Ativação local (`Hey Jarvis`):** quando ativada, o áudio **não sai do computador** enquanto o assistente estiver dormindo. Um detector local em segundo plano aguarda você dizer *"Hey Jarvis"* para despertar a sessão e volta ao modo de espera após o período de silêncio configurado.
3. **Apertar para Falar (Push-to-Talk):** o microfone permanece fechado por padrão e só capta áudio enquanto você segura o atalho configurado.
4. **Entrada por texto ou celular:** além da voz pelo microfone do PC, você pode digitar no aplicativo ou enviar comandos de voz/texto pelo painel remoto do celular.

### Fila priorizada de falas e turnos (Anti-interrupção)
Para impedir que o assistente corte a própria fala no meio ao receber um aviso ou notificação, toda saída falada passa por uma **fila inteligente centralizada**:

- **Conversas e ferramentas têm prioridade:** enquanto você estiver falando, o modelo estiver pensando, ferramentas estiverem rodando, visão estiver em andamento, áudio estiver tocando ou o eco da caixa de som ainda estiver ativo, **nenhum aviso interrompe o turno atual**.
- **Ordem natural após concluir:** assim que a resposta atual termina completamente, os itens aguardando na fila são entregues **um de cada vez**, respeitando a conclusão total de cada fala:
  1. Comandos diretos digitados ou enviados por você;
  2. Respostas imediatas e etapas encadeadas (como saudação + notícias do resumo matinal ou confirmações de botões);
  3. Notificações em segundo plano (tarefas concluídas, lembretes, rotinas agendadas, alertas de notícias monitoradas, avisos de atualização do GitHub e alertas do sistema).
- **Agrupamento inteligente:** alertas repetitivos do mesmo tipo (como medições recorrentes do monitor de sistema) são atualizados na fila para o estado mais recente, evitando falas repetidas em sequência.
- **Interrupção imediata pelo usuário:** ao acionar a interrupção manual, o áudio atual é descartado na hora e os avisos pendentes aguardam uma pausa antes de voltar a falar.

---

## 5. Todos os recursos e ferramentas nativas

O JARVIS possui **24 ferramentas nativas integradas**, ativadas automaticamente conforme o seu pedido:

| Categoria | Recurso | O que faz na prática |
|---|---|---|
| **Computador e Sistema** | Controle do Computador | Controla mouse, teclado, digitação, rolagem e captura visual de controles na tela. |
| | Configurações do Computador | Ajusta volume, mudo, brilho, controles de mídia e ações rápidas de energia/sistema. |
| | Controle de Janelas | Minimiza, maximiza, restaura, fixa à esquerda/direita ou fecha janelas por nome. |
| | Área de Trabalho | Organiza arquivos da área de trabalho e permite alterar o papel de parede. |
| | Abertura de Aplicativos | Localiza e abre aplicativos instalados no computador pelo nome. |
| | Monitoramento do Sistema | Verifica uso de CPU, RAM, GPU, temperatura e processos ativos em tempo real. |
| **Arquivos e Mídia** | Gerenciador de Arquivos | Lista, procura, move, renomeia, cria e apaga arquivos/pastas com confirmação de segurança. |
| | Leitura de Arquivos | Analisa arquivos enviados ou selecionados (textos, PDFs, planilhas, documentos, imagens). |
| | Reprodutor de Vídeo | Reproduz vídeos e exibe imagens dentro da área central do HUD com controles de reprodução. |
| | Vídeos do YouTube | Busca, resume, obtém informações e abre vídeos do YouTube. |
| **Gravação e Visão** | Visão de Tela e Câmera | Captura a tela atual ou abre a webcam sob solicitação para descrever o que está visível. |
| | Gravação de Tela | Grava apenas a imagem do monitor principal em MP4 local, com barra visível (pausar, retomar, parar, descartar). |
| **Internet e Informação** | Pesquisa na Internet | Realiza buscas web atualizadas e traz resumo falado + lista detalhada no painel central. |
| | Previsão do Tempo | Consulta clima atual e previsão dos próximos dias para qualquer cidade. |
| | Busca de Voos | Pesquisa opções de passagens aéreas no Google Flights e informa os melhores resultados. |
| | Data e Hora | Informa data e hora local respeitando o formato 12h ou 24h configurado. |
| **Programação e Automação** | Agente de Desenvolvimento | Analisa projetos existentes, planeja melhorias estruturadas e edita códigos com revisão segura. |
| | Assistente de Programação | Escreve, explica, revisa e executa trechos/arquivos de código rápidos. |
| | Controle de Navegador | Abre páginas, navega, preenche formulários e interage em sites de forma assistida. |
| | Controle Visual de Aplicativos | Observa interfaces nativas (como aplicativos de mensagens instalados) e age passo a passo. |
| **Organização e Memória** | Lembretes | Agenda lembretes com data e hora no agendador local para avisar por voz no momento certo. |
| | Rotinas | Gerencia rotinas periódicas ou por horário (como resumo inicial, check-ins e buscas agendadas). |
| | Tarefas em Segundo Plano | Executa pesquisas aprofundadas ou documentos longos usando perfis especializados em paralelo. |
| | Armazenamento Interno | Informa os caminhos exatos onde ficam salvos dados, configs e memória e abre as pastas. |
| **Comunicação e Jogos** | Envio de Mensagens | Prepara mensagens para plataformas conectadas, sempre mostrando destinatário e texto antes de enviar. |
| | Atualização de Jogos | Auxilia em solicitações ligadas a jogos instalados na Steam ou Epic Games. |

---

## 6. Tarefas em segundo plano, rotinas e lembretes

- **Tarefas em Segundo Plano:** pedidos complexos (pesquisas amplas, relatórios estruturados ou análises extensas) são encaminhados para um motor dedicado que trabalha paralelamente enquanto você continua conversando. Ao concluir, salva um relatório detalhado em `reports/`, mostra o conteúdo na tela e aguarda o momento certo na fila de fala para avisar por voz. Caso o aplicativo seja fechado no meio, o progresso em disco pode ser retomado na abertura seguinte.
- **Rotinas Automáticas e Lembretes:**
  - **Resumo da Manhã:** ao iniciar (se habilitado), faz uma saudação curta com a hora e o contexto da última sessão enquanto busca as principais notícias em paralelo para exibir na tela.
  - **Monitor de Notícias:** acompanha tópicos escolhidos por você e informa novidades sem interromper conversas em andamento.
  - **Horário Silencioso:** rotinas espontâneas respeitam a janela de silêncio configurada; lembretes marcados com horário exato continuam sendo respeitados.

---

## 7. Chaves de API, provedores de IA e configurações

O JARVIS concentra todas as suas preferências e credenciais em um único arquivo local estruturado (`api_keys.json`), gerenciado inteiramente pelas telas de configuração do aplicativo — sem necessidade de editar arquivos manualmente.

### Chaves e Serviços Suportados

#### 1. Modo Padrão — Gemini Live (Google)
- **`gemini_api_key` (Chave da API do Google Gemini):**
  - **O que faz:** alimenta a conversa de voz em tempo real (Gemini Live), além de servir como provedor padrão de raciocínio para análise de imagens/arquivos, resumo de sessões e planejamento de tarefas/código quando não houver outro provedor alternativo selecionado.
  - **Onde configurar:** solicitada automaticamente na primeira abertura do aplicativo ou alterável a qualquer momento no painel de **Motor e Provedores** / **Personalizar**.
  - **Observação de privacidade:** quando o Gemini Live está conectado, apenas o áudio enquanto você fala (ou enquanto a sessão estiver ativa e desmutada), capturas explicitamente solicitadas ou textos enviados seguem para a API do Google usando sua própria chave.

#### 2. Provedores Alternativos em Cadeia (Opcional — Local ou Nuvem)
Caso queira rodar o JARVIS com outros modelos de inteligência artificial, voz ou transcrição — inclusive **100% offline/local no seu próprio computador** — você pode ativar o modo **Em Cadeia** na aba **Motor e Provedores** e combinar três blocos:

- **Modelo de Linguagem (LLM — compatível com padrão OpenAI):**
  - **Servidores locais (sem chave externa obrigatória):** Ollama, LM Studio, llama.cpp, vLLM e Jan.
  - **Serviços em nuvem (exigem sua própria chave `api_key`):** OpenAI, Groq, DeepSeek, Mistral, xAI (Grok), MiniMax, OpenRouter, Together, Cerebras ou qualquer endereço compatível personalizado (`base_url`, `model`, suporte a visão e limites de ferramentas).
- **Reconhecimento de Fala (STT — Fala para Texto):**
  - **Whisper Local:** roda diretamente na sua máquina (`cpu` ou `cuda`), escolhendo tamanho do modelo e pasta de download, sem enviar voz pela internet.
  - **Groq Whisper ou OpenAI Whisper:** usam transcrição em nuvem mediante chave própria (`api_key`).
- **Síntese de Voz (TTS — Texto para Fala):**
  - **Piper Local:** vozes neurais rápidas rodando offline no computador, com acompanhamento automático de idioma e velocidade ajustável.
  - **Voz do Sistema:** utiliza diretamente as vozes nativas já instaladas no Windows, macOS ou Linux.
  - **ElevenLabs:** síntese em nuvem de alta naturalidade (exige `api_key` própria e escolha de `voice_id`, modelo, estabilidade e similaridade).

#### 3. Chaves de Preferências Salvas em `api_keys.json`
Além das credenciais acima, o arquivo guarda exclusivamente suas escolhas da interface:

- **Identidade e Voz:** `assistant_name` (nome do assistente), `user_name` (seu nome), `voice_name` (Charon, Puck, Kore, Fenrir ou Aoede).
- **Modos de Escuta e Áudio:** `wake_word_enabled`, `push_to_talk_enabled`, `input_device` (microfone escolhido), `output_device` (alto-falante escolhido), `proactive_audio_enabled`, `turn_tuning` (sensibilidade e silêncio de turno), `thinking_enabled`, `media_resolution`.
- **Interface e Rotinas:** `ui_look` (cor, transparência e estilo visual), `ui_labels` (nomes personalizados dos botões), `ui_scale`, `time_format` (`12h` ou `24h`), `brief_enabled` (resumo inicial).
- **Provedores e Tarefas:** `providers` (`mode`, `pipeline`, `creds`, `sidecar`, `coding`, `sidecar_first`), `local_only`, `tasks_max_parallel`.
- **Extensões e Acesso Remoto:** `plugins` (ativação e configurações individuais das extensões instaladas) e `dashboard_https` (uso de criptografia HTTPS no acesso remoto).

> **Segurança das chaves:** suas chaves são gravadas somente no arquivo local deste computador usando escrita atômica para evitar perda de configurações. Nunca compartilhe seu `api_keys.json` com terceiros.

---

## 8. Armazenamento interno e memória completa

No **Windows**, todo o armazenamento interno do JARVIS fica centralizado em um diretório dedicado fora da pasta do programa, organizado em subpastas por tipo de informação:

**Local padrão:**
`%LOCALAPPDATA%\Jarvis IA\Armazenamento Interno Jarvis IA`
*(Exemplo típico de usuário: `C:\Users\<seu-usuario>\AppData\Local\Jarvis IA\Armazenamento Interno Jarvis IA`)*

| Subpasta | Finalidade completa |
|---|---|
| `config/` | Armazena `api_keys.json` com todas as chaves de API, preferências de voz, tema, dispositivos e provedores. |
| `long_term/` | Guarda `long_term.json` com fatos aprendidos na conversa, idioma preferido, resumo da última sessão e memória pessoal consultável e editável na tela **Memória**. A identidade oficial do projeto (`JARVIS` / `JefersonPc`) é protegida contra sobrescritas acidentais. |
| `tasks/` | Armazena o estado e pontos de retomada de pesquisas e tarefas longas em segundo plano. |
| `reports/` | Guarda os relatórios completos em Markdown gerados pelas tarefas em segundo plano. |
| `routines/` | Salva `routines.json` com lembretes, rotinas automáticas e horário silencioso. |
| `action_history/` | Mantém `action_history.json` com o registro compreensível das ações realizadas (consultável e apagável pelo usuário). |
| `permissions/` | Salva apenas as permissões lembradas explicitamente autorizadas por você, com aplicativo, ação, destino e data de expiração. |
| `updater/` | Guarda `state.json` com o histórico de checagem (`ETag`) e versão instalada conhecida pelo atualizador. |
| `updates/` | Armazena temporariamente pacotes baixados do GitHub para atualização com verificação de integridade. |
| `certs/` | Guarda chaves e certificados TLS locais caso o HTTPS do painel remoto esteja ativo. |
| `project_briefs/` | Cache de resumos de estrutura de projetos analisados pelo Agente de Desenvolvimento. |

Você pode perguntar diretamente ao JARVIS **"onde fica o armazenamento?"** ou **"abra sua pasta de memória"** para que ele informe os caminhos exatos e abra a pasta correspondente no sistema.

---

## 9. Sistema de atualização em tempo real com GitHub

O JARVIS v1.0.3 possui verificação automática integrada em tempo real com o repositório oficial de lançamentos (`JefersonPc/JARVIS-IA-Donwload`):

- **Monitoramento contínuo e leve:** verifica automaticamente ao abrir e em intervalos regulares (além de verificação manual em **Configurações → Atualizações do GitHub**), usando `ETag` para não desperdiçar requisições quando não houver novidade.
- **Anúncio falado completo:** sempre que uma versão mais recente é publicada no GitHub, o JARVIS anuncia por voz a nova versão, o título, a data, o arquivo e as notas da atualização (aguardando encerrar a fala atual pela fila de turnos).
- **Tela de atualização bloqueante até concluir:** exibe comparativo visual (`ATUAL` vs `NOVA VERSÃO`), notas completas da versão, barra de progresso em tempo real e validação criptográfica **SHA-256** do download. Enquanto houver uma nova versão oficial obrigatória detectada no GitHub, a tela permanece ativa até você baixar e atualizar o aplicativo.

---

## 10. Segurança, privacidade e autorizações

O JARVIS segue o princípio do menor privilégio e da transparência total:

1. **Cartões de autorização por ação:** ações com impacto real (alterações em arquivos, comandos no sistema, envios externos, início de gravação de tela) exibem um cartão claro informando **o que será feito**, **em qual aplicativo/arquivo/destino**, **quais dados serão lidos ou alterados**, **se pode ser desfeito**, com botões explícitos **Confirmar** e **Cancelar**. Fechar a janela ou ignorar o aviso **nunca** conta como aprovação.
2. **Permissões lembradas granulares:** em ações elegíveis, você pode marcar a caixa opcional (desmarcada por padrão) para lembrar a autorização **apenas** para aquele aplicativo/tipo de ação e destino específico, com **prazo de validade** configurável e opção de revogar a qualquer momento em **Configurações → Permissões Lembradas**. Ações muito sensíveis (como apagar dados importantes, compras/pagamentos, alterar segurança ou enviar mensagens externas sem regra explícita) continuam pedindo confirmação.
3. **Pastas protegidas do sistema:** ao tentar listar ou ler diretórios fora das pastas comuns do usuário (ou pastas sensíveis como `.ssh`), o JARVIS abre uma tela dedicada mostrando caminho exato e limite de leitura. O acesso dura no máximo 10 minutos (expira em 15 segundos se não confirmado), funciona em **somente leitura** e os resultados ficam apenas no painel local do seu computador sem serem enviados à IA externa.
4. **Gravação de tela transparente:** nunca grava de forma oculta. Antes de iniciar pede autorização, exibe barra flutuante visível com controles para pausar, encerrar e salvar, grava apenas a imagem do monitor principal em arquivo MP4 local (sem microfone/câmera ocultos) e informa exatamente onde o arquivo foi salvo.
5. **Bloqueio de entrada e PIN:** suporte a **PIN de desbloqueio** nas configurações e bloqueio automático quando um módulo de proteção ativa a trava local (como verificação presencial), impedindo que microfone ou acesso remoto executem comandos sem desbloqueio.
6. **Histórico de ações:** todas as ferramentas acionadas ficam visíveis na tela **Histórico de Ações**, onde podem ser revisadas ou apagadas com um clique.

---

## 11. Acesso remoto pelo celular

Você pode acompanhar e controlar o JARVIS pelo navegador do celular na mesma rede local:

- **Desativado por padrão:** o servidor Web local só liga quando você clica em **Acesso Remoto** e aprova o pareamento.
- **Pareamento seguro:** gera código temporário e QR Code para conexão autenticada por token de sessão.
- **Recursos no navegador móvel:** envio de comandos por texto, transmissão de voz do celular para o JARVIS, visualização da atividade em tempo real e envio de arquivos.
- **Criptografia opcional:** suporta HTTPS local usando certificados gerados em `certs/`.

---

## 12. Extensões modulares

Além das 24 ferramentas nativas, o JARVIS possui suporte automático a **extensões (`plugins`)**:

- Qualquer extensão instalada na pasta de plugins é descoberta automaticamente na inicialização, sem precisar editar arquivos internos manualmente.
- Você pode ativar, desativar ou configurar as opções de cada extensão diretamente pela interface em **Configurações → Extensões** e **Configurações de Extensões**.
- As extensões seguem as mesmas regras de segurança da interface: executam fora da thread visual, não criam janelas ocultas e entregam mensagens por meio da fila falada sincronizada.

---

## 13. Limitações transparentes e dependências externas

Para garantir clareza total sobre o que o aplicativo entrega pronto e o que depende de serviços externos:

- **Provedor de IA:** para conversar usando o modo principal **Gemini Live**, é indispensável informar uma chave válida (`gemini_api_key`) e possuir conexão com a internet. Sem chave Gemini, é necessário configurar um provedor local ou compatível em **Motor e Provedores**.
- **Contas e mensageiros externos:** esta distribuição não inclui conexão automática pronta com Google Calendar, Outlook, caixas de e-mail, WhatsApp Web ou Discord por API oficial fechada sem conta logada. Quando usados via navegador/aplicativo desktop aberto pelo usuário, o JARVIS sempre mostra destinatário, canal e texto completo antes de confirmar qualquer envio.
- **Recursos dependentes do sistema operacional:** controles específicos como ajuste de brilho, detecção avançada de janelas, inicialização automática ou controle de jogos da Steam/Epic dependem das permissões do Windows (ou equivalentes no Linux/macOS) e de os programas estarem instalados no computador.
- **Firewall do Windows:** ao ativar o Acesso Remoto pela primeira vez, o Windows pode solicitar permissão no Firewall para permitir a conexão do celular na rede local. Recusar mantém apenas o painel remoto inacessível, sem afetar o restante do aplicativo.

---

## 14. Créditos

- **Autor e mantenedor:** **JefersonPc**
- **Nome oficial do aplicativo:** **JARVIS**
- **Versão documentada:** **1.0.3**
- Componentes de terceiros utilizados pelo aplicativo mantêm seus respectivos créditos e licenças nos arquivos de aviso da distribuição.
