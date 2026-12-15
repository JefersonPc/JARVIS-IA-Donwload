# JARVIS — Versão 1.0.4

Assistente pessoal de voz, automação inteligente do Windows, programação multi-stack, estúdio multimídia e interface HUD holográfica para computador, criado e mantido por **JefersonPc**.

O JARVIS combina conversa por voz em tempo real, automação visual **Computer Use 100% Windows**, ferramentas modulares para controle do computador, visão de tela sob demanda, atendimento via **Secretária Virtual & WhatsApp**, criação de fotos/vídeos em Full HD, programação assistida (**Cowork**) e monitoramento local. O projeto oferece suporte principal ao Windows 10/11, além de compatibilidade adaptada para macOS e Linux.

## Novidades da versão 1.0.4

- **Versão oficial atualizada para `1.0.4`** (`core/edition.py`, `core/updater.py`, `gui/theme.py`, painel **Sobre o JARVIS**, cabeçalho do HUD e `JARVIS.spec`).
- **JARVIS Computer Use 100% Windows (`core/computer_use.py`, `actions/computer_use.py`, `gui/computer_use_overlay.py`):**
  - Fluxo 100% nativo pelo próprio computador (captura de tela + UIA + *Set-of-Mark* + conversão DPI exata + mouse e teclado do Windows), **sem dependência de webcam ou controle por gestos**.
  - Ciclo formal com **9 estados** (`Desativado`, `Inicializando`, `Aguardando comando`, `Analisando tela`, `Executando ação`, `Aguardando autorização`, `Tarefa concluída`, `Erro na execução`, `Interrompido`).
  - Comandos diretos de voz e emergência: `"JARVIS, ativar computer"` / `"ativar computador"` / `"controle o meu PC"` / `"entre no modo de controle"`, parada imediata `"JARVIS, parar tudo"` e interrupção física pela tecla `ESC`.
  - **Minimização e restauração automática da janela do próprio JARVIS** (`_minimize_own_windows` / `_restore_own_windows`) ao operar o desktop/apps, evitando o bloqueio de clique na própria janela.
  - **Movimento suave de mouse** (~120+ FPS em `core/screenact.py` com duração proporcional e suporte `allow_self=True` para movimentação livre do cursor).
  - Painel **COMPUTER USE** renovado com **prévia ao vivo da tela**, mira/destaque visual no alvo, checklist de etapas (`✓`/`●`), cronômetro, narração em tempo real via `SpeechTurnQueue`, defesa contra *prompt injection* na tela e verificação pós-ação.
- **Cofre Seguro com Senha Principal (`core/computer_vault.py`):** criptografia local DPAPI/AES-GCM combinada com bloqueio opcional por senha principal (PBKDF2-HMAC-SHA256 com salt), edição de credenciais, confirmação explícita antes de preencher logins e gerenciamento de rotinas e histórico.
- **Windows Control Center expandido (`actions/file_controller.py`, `actions/computer_settings.py`):** compactação `.zip` (com `undo`), extração `.zip` segura contra *Zip-Slip*, detecção de arquivos duplicados por tamanho + SHA-256, consulta de dispositivos de áudio (`audio_devices`), status de rede Wi-Fi (`wifi_status`) e abertura das configurações de rede.
- **Secretária Virtual & WhatsApp com Dois Modos (`core/whatsapp_service.py`, `actions/whatsapp_secretary.py`, `gui/whatsapp_overlay.py`):**
  - Alternância entre **Modo Assistente Pessoal** e **Modo Secretária** (por botões ou voz).
  - Recados estruturados com nome, telefone, horário, assunto e conteúdo.
  - Correção da transcrição automática de áudios recebidos para `google-genai 2.x` (`types.Part.from_bytes`) e transparência técnica sobre chamadas de voz via WhatsApp Desktop no Windows + Cabo Virtual (VB-CABLE/WASAPI Loopback).
- **Troca de vozes e idiomas em tempo real corrigida (`main.py`, `core/live_voice_tts.py`, `core/gemini.py`):**
  - Seleção de vozes (`Charon`, `Puck`, `Kore`, `Fenrir`, `Aoede`, `JARVIS`) agora limpa avisos antigos da fila e envia pedido conversacional direto com prioridade `PRIO_USER` via `types.Content`, garantindo resposta falada imediata mesmo com `proactive_audio` ativo.
  - Correção de compatibilidade de payloads Live/REST no SDK `google-genai` e suporte explícito ao argumento `vision=True` em `gemini.text` e `gemini.as_json`.
- **Arquitetura modular refatorada e auditoria de projeto:**
  - `main.py` organizado com `core/live_helpers.py`, `core/live_voice_tts.py`, `core/live_tools.py` e `core/live_loops.py`; `gui/window.py` organizado com `gui/window_media.py`, `gui/window_panels.py`, `gui/window_controls.py` e `gui/window_overlays.py` (todos os módulos de lógica abaixo de 1.500 linhas).
  - Avatar holográfico e modo robô **Eiliko** com animações de abertura/fechamento, tela dedicada de **Auditoria do Projeto** (`core/project_audit.py`, `gui/project_audit_view.py`) com progresso percentual ao vivo e remoção de pacotes ociosos.

## Interface

- **HUD holográfico:** núcleo animado reativo à voz e ao áudio (incluindo estilo clássico e avatar robô **Eiliko**), animações de abertura/fechamento, temas e cor personalizáveis, escala de UI ajustável e subtítulo com a versão ativa (`JARVIS v1.0.4`).
- **Central do JARVIS e painéis móveis:** acesso rápido a Configurações, Controles, Auditoria de Projeto, Memória, Permissões Lembradas, Histórico de Ações, Extensões, Atualizações do GitHub, Motor/Provedores e módulos ao vivo (WhatsApp & Secretária, Computer Use 100% Windows, Estúdio de Vídeos e Imagens, Cowork Programação, JARVIS no Celular).
- **Painel MÓDULOS em tempo real (`core/module_status.py`, `gui/modules_overlay.py`):** acompanha o estado real (`ONLINE`, `OFFLINE`, `CONECTANDO`, `EXECUTANDO`, `AGUARDANDO`, `COM ERRO`) de todos os **7 subsistemas** ativos.
- **Central de atividade e mídia:** exibe transcrições, eventos do sistema, resultados de busca, revisões estruturadas, questionários e vídeos/imagens diretamente no painel central.
- **Monitoramento local:** gráficos em tempo real de CPU, memória e rede com histórico recente.
- **Múltiplos modos de entrada:** microfone contínuo com guarda contra eco (`core/echo.py`), palavra de ativação local opcional (`Hey Jarvis`), modo apertar para falar e campo de texto integrado.
- **Acesso pelo celular:** painel remoto em rede local (`dashboard/`) com pareamento por código temporário ou QR, tela do PC ao vivo, comandos de voz/texto e envio de arquivos.

## Armazenamento Interno e Configurações

No **Windows**, os dados persistentes do usuário ficam fora da pasta do código-fonte, separados por subpastas em:

`%LOCALAPPDATA%\Jarvis IA\Armazenamento Interno Jarvis IA\`

| Subpasta | Conteúdo armazenado |
|---|---|
| `config/` | Arquivo `api_keys.json` com chave Gemini, preferências, voz, modo secretária e provedores |
| `long_term/` | Memória de longo prazo e resumo de sessões (`long_term.json`) |
| `tasks/` | Estado e pontos de retomada de tarefas em segundo plano |
| `reports/` | Relatórios detalhados gerados por tarefas e análises |
| `routines/` | Lembretes e rotinas agendadas (`routines.json`) |
| `action_history/` | Registro local das ações executadas (`action_history.json`) |
| `permissions/` | Permissões lembradas e suas datas de expiração |
| `computer_use/` | Cofre criptografado DPAPI (`logins_vault.json`), senha principal (`vault_meta.json`), rotinas e histórico do Computer Use |
| `uploads/` | Arquivos e pastas enviados pelo usuário pela interface ou painel móvel |
| `whatsapp_auth/` | Sessões locais autenticadas do WhatsApp e WhatsApp Business + recados |
| `logs/` e `media/` | Logs internos de serviços e áudios/mídias temporários |
| `updater/` e `updates/` | Estado do verificador de versões e pacotes baixados do GitHub |
| `certs/` | Certificados TLS usados quando o painel remoto HTTPS está habilitado |
| `project_briefs/` | Resumos de arquitetura em cache usados pelo agente de desenvolvimento |

Em **Linux/macOS**, a estrutura padrão utiliza diretórios dedicados equivalentes em dados/configuração locais.

## Documentação para Usuários Finais (Download)

A pasta [`download/`](download/) reúne os documentos voltados para quem baixa a versão final do JARVIS:

- [`download/README.md`](download/README.md): guia completo de recursos, funcionamento, chaves de API, provedores, segurança, memória e privacidade (sem comandos de terminal).
- [`download/download.md`](download/download.md): registro detalhado das versões, novidades, melhorias e correções de cada lançamento.

## Instalação (Código-Fonte)

Recomenda-se Python 3.11 a 3.13 (compatível também com testes recentes em 3.15).

```powershell
cd C:\Users\jefer\Downloads\JARVIS-IA
python setup.py
python main.py
```

Para gerar o aplicativo empacotado nativo em cada sistema operacional:

- **Windows** (`dist\JARVIS.exe`):
```powershell
python build_app.py
```

- **macOS** (`dist/JARVIS.app` e `dist/JARVIS-macOS.zip`):
```bash
python3 setup.py
python3 -m pip install pyinstaller
python3 build_app.py
```

- **Linux** (`dist/JARVIS` e `dist/JARVIS-Linux.tar.gz`):
```bash
python3 setup.py
python3 -m pip install pyinstaller
python3 build_app.py
```

## Provedores de Voz e IA

O modo principal usa o **Gemini Live**, exigindo uma chave da API solicitada na tela inicial e gravada em `api_keys.json` (via `memory/config_manager.py`). Nunca compartilhe nem publique esse arquivo.

O sistema também oferece uma arquitetura modular (`providers/`) com modo em cadeia local/alternativa:
- **LLM:** provedores compatíveis com API OpenAI (Ollama, LM Studio, llama.cpp, vLLM, Jan, MiniMax, Groq, OpenAI, DeepSeek, Mistral, xAI, OpenRouter, Together, Cerebras ou endpoint customizado).
- **STT (Fala para Texto):** Whisper local, Groq Whisper ou OpenAI Whisper.
- **TTS (Texto para Fala):** Piper local, vozes nativas do sistema operacional ou ElevenLabs.

## Acesso Remoto, Segurança e Privacidade

- **Acesso remoto desativado por padrão:** o servidor Web local só inicia quando o usuário abre **Acesso remoto** e solicita pareamento com código/QR e token de sessão. Para HTTPS, habilite TLS e `cryptography`.
- **Autorização explícita por ação:** ações sensíveis, preenchimento de senhas, envios de mensagens, alterações destrutivas e gravação de tela exibem cartão de confirmação com detalhes claros.
- **Pastas protegidas:** listagem/leitura fora das áreas permitidas abre confirmação temporária (10 minutos, expira em 15 segundos sem resposta, somente leitura e resultado mantido apenas no painel local).
- **Bloqueio de entrada (`core/inputlock.py`):** suporte a PIN de desbloqueio e bloqueio até confirmação do usuário.

## Estrutura do Projeto

| Pasta ou arquivo | Finalidade |
|---|---|
| `main.py` | Inicialização, áudio, fila de turnos, conversa e ciclo principal |
| `core/live_*.py` | Módulos extraídos de `main.py`: `live_helpers.py`, `live_voice_tts.py`, `live_tools.py` e `live_loops.py` |
| `ui.py` e `gui/` | Janela Qt (`window.py` + `window_*.py`), HUD holográfico/Eiliko, painéis, auditoria de projeto e confirmações |
| `actions/` | 31 ações nativas (Computer Use, WhatsApp/Secretária, Estúdio Mídia, Cowork, Celular, arquivos, sistema, pesquisa, etc.) |
| `core/` | Motor Computer Use (`computer_use.py`, `computer_vault.py`), `speech_queue.py`, `module_status.py`, `project_audit.py`, `updater.py`, áudio e segurança |
| `providers/` | Adaptadores opcionais de LLM, STT e TTS e motor em cadeia |
| `whatsapp_bridge/` | Ponte local Node.js (Baileys + QR Code) para mensagens, áudios e contatos do WhatsApp |
| `android_app/` | Conector Kotlin (`JarvisBridge.kt`) e guia do app móvel |
| `dashboard/` | Painel remoto Web/PWA com tela do PC ao vivo, áudio, arquivos e status dos módulos |
| `plugins/` | Extensões modulares adicionadas pelo usuário |
| `agents/` | Perfis de agentes para tarefas em segundo plano |
| `locales/` | Traduções e idiomas de fala suportados |
