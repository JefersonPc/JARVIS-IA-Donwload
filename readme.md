# JARVIS — Versão 1.0.3

Assistente pessoal de voz, automação, produtividade e interface HUD para computador, criado e mantido por **JefersonPc**.

O JARVIS combina conversa por voz em tempo real, ferramentas modulares para o computador, visão de tela e câmera sob demanda, automação assistida com autorização explícita, monitoramento local e uma interface holográfica futurista. O projeto oferece suporte a Windows, macOS e Linux, com recursos adaptados às capacidades de cada sistema operacional e aos provedores configurados.

## Novidades da versão 1.0.3

- **Versão oficial atualizada para `1.0.3`** (`core/edition.py`, `core/updater.py`, `gui/theme.py` e cabeçalho do HUD).
- **Fila inteligente de falas e notificações (`core/speech_queue.py`):** enquanto o JARVIS está em conversa ativa, respondendo a ferramentas ou reproduzindo áudio/eco, notificações, lembretes, avisos de atualização, rotinas e confirmações aguardam em fila priorizada para falar em sequência, sem cortar a fala atual.
- **Tela de atualização em tempo real com GitHub Releases (`core/updater.py`, `gui/update_overlay.py`):** monitora automaticamente `JefersonPc/JARVIS-IA-Donwload` usando `ETag`, anuncia por voz os detalhes de novas versões disponíveis, exibe progresso de download com verificação SHA-256 e bloqueia o uso enquanto houver atualização pendente até o download ser concluído.
- **Armazenamento unificado no Windows (`core/paths.py`, `actions/storage_info.py`):** todas as configurações, chaves, memórias, tarefas, relatórios, rotinas, histórico e permissões ficam organizadas por categoria em `%LOCALAPPDATA%\Jarvis IA\Armazenamento Interno Jarvis IA` (mantendo o repositório limpo).
- **Segurança, permissões lembradas e histórico auditável:** cartões de confirmação separados por ação sensível com opção opcional e temporária de lembrar permissão (`core/action_permissions.py`), histórico consultável/limpável (`core/action_history.py`) e gravação de tela local controlada (`actions/screen_recording.py`).
- **Executável Windows (`.exe`) e estabilidade de interface:** ocultação de janelas de console auxiliares no Windows e empacotamento completo via `JARVIS.spec`.

## Interface

- **HUD holográfico:** núcleo animado reativo à voz e ao áudio, temas e cor personalizáveis, escala de UI ajustável e subtítulo com a versão ativa (`JARVIS v1.0.3`).
- **Central do JARVIS e painéis móveis:** acesso rápido a Configurações, Controles, Memória, Permissões Lembradas, Histórico de Ações, Extensões, Atualizações do GitHub e Motor/Provedores.
- **Central de atividade e mídia:** exibe transcrições, eventos do sistema, resultados de busca, revisões estruturadas, questionários e vídeos/imagens diretamente no painel central.
- **Monitoramento local:** gráficos em tempo real de CPU, memória e rede com histórico recente.
- **Aplicativos e janelas:** listagem e controle local de aplicativos e janelas do sistema.
- **Múltiplos modos de entrada:** microfone contínuo com guarda contra eco (`core/echo.py`), palavra de ativação local opcional (`Hey Jarvis`), modo apertar para falar e campo de texto integrado.
- **Acesso pelo celular:** painel remoto em rede local (`dashboard/`) com pareamento por código temporário ou QR, comandos de voz/texto e envio de arquivos.

## Armazenamento Interno e Configurações

No **Windows**, os dados persistentes do usuário ficam fora da pasta do código-fonte, separados por subpastas em:

`%LOCALAPPDATA%\Jarvis IA\Armazenamento Interno Jarvis IA\`

| Subpasta | Conteúdo armazenado |
|---|---|
| `config/` | Arquivo `api_keys.json` com chave Gemini, preferências, voz, tema e provedores |
| `long_term/` | Memória de longo prazo e resumo de sessões (`long_term.json`) |
| `tasks/` | Estado e pontos de retomada de tarefas em segundo plano |
| `reports/` | Relatórios detalhados gerados por tarefas e análises |
| `routines/` | Lembretes e rotinas agendadas (`routines.json`) |
| `action_history/` | Registro local das ações executadas (`action_history.json`) |
| `permissions/` | Permissões lembradas e suas datas de expiração |
| `updater/` e `updates/` | Estado do verificador de versões e pacotes baixados do GitHub |
| `certs/` | Certificados TLS usados quando o painel remoto HTTPS está habilitado |
| `project_briefs/` | Resumos de arquitetura em cache usados pelo agente de desenvolvimento |

Em **Linux/macOS**, a estrutura padrão utiliza `config/`, `memory/` e `reports/` no diretório da aplicação.

## Documentação para Usuários Finais (Download)

A pasta [`download/`](download/) reúne os documentos voltados para quem baixa a versão final do JARVIS:

- [`download/README.md`](download/README.md): guia completo de recursos, funcionamento, chaves de API, provedores, segurança, memória e privacidade (sem comandos de terminal).
- [`download/download.md`](download/download.md): registro detalhado das versões, novidades, melhorias e correções de cada lançamento.

## Instalação (Código-Fonte)

Recomenda-se Python 3.11 a 3.13 (versões mais novas podem exigir pacotes atualizados de áudio/Qt).

```powershell
cd C:\Users\jefer\Downloads\JARVIS-IA
python setup.py
python main.py
```

O instalador instala as dependências Python de `requirements.txt` e os navegadores do Playwright. Para gerar o executável Windows empacotado:

```powershell
python -m PyInstaller --noconfirm --clean JARVIS.spec
```

No Linux, algumas ações nativas opcionais podem utilizar `pactl`, `brightnessctl`, `systemd-run` ou `xdg-open`.

## Provedores de Voz e IA

O modo principal usa o **Gemini Live**, exigindo uma chave da API solicitada na tela inicial e gravada em `api_keys.json` (via `memory/config_manager.py`). Nunca compartilhe nem publique esse arquivo.

O sistema também oferece uma arquitetura modular (`providers/`) com modo em cadeia local/alternativa:
- **LLM:** provedores compatíveis com API OpenAI (Ollama, LM Studio, llama.cpp, vLLM, Jan, MiniMax, Groq, OpenAI, DeepSeek, Mistral, xAI, OpenRouter, Together, Cerebras ou endpoint customizado).
- **STT (Fala para Texto):** Whisper local, Groq Whisper ou OpenAI Whisper.
- **TTS (Texto para Fala):** Piper local, vozes nativas do sistema operacional ou ElevenLabs.

## Acesso Remoto, Segurança e Privacidade

- **Acesso remoto desativado por padrão:** o servidor Web local só inicia quando o usuário abre **Acesso remoto** e solicita pareamento com código/QR e token de sessão. Para HTTPS, habilite TLS e `cryptography`.
- **Autorização explícita por ação:** ações sensíveis, envios de mensagens, alterações destrutivas e gravação de tela exibem cartão de confirmação com detalhes claros.
- **Pastas protegidas:** listagem/leitura fora das áreas permitidas abre confirmação temporária (10 minutos, expira em 15 segundos sem resposta, somente leitura e resultado mantido apenas no painel local).
- **Bloqueio de entrada (`core/inputlock.py`):** suporte a PIN de desbloqueio e bloqueio até confirmação do usuário.
- **Privacidade:** áudio enviado ao Gemini Live trafega apenas durante sessão ativa com esse provedor; chaves ficam armazenadas apenas localmente no dispositivo do usuário.

## Estrutura do Projeto

| Pasta ou arquivo | Finalidade |
|---|---|
| `main.py` | Inicialização, áudio, fila de turnos, conversa e ciclo principal |
| `ui.py` e `gui/` | Janela Qt, HUD holográfico, painéis, temas, atualização e confirmações |
| `actions/` | 24 ações nativas para sistema, arquivos, pesquisa, mídia, código e automação |
| `core/` | Fila de fala (`speech_queue.py`), atualizador (`updater.py`), áudio, caminhos, segurança e tarefas |
| `providers/` | Adaptadores opcionais de LLM, STT e TTS e motor em cadeia |
| `dashboard/` | Painel remoto Web para celular |
| `plugins/` | Extensões modulares adicionadas pelo usuário |
| `agents/` | Perfis de agentes para tarefas em segundo plano |
| `locales/` | Traduções e idiomas de fala suportados |
| `memory/` | Gerenciamento thread-safe de preferências e memória persistente |
| `download/` | Documentação completa de uso e histórico de versões para distribuição |
| `JARVIS.spec` | Especificação PyInstaller para geração do executável Windows |

## Verificações

Verifique a sintaxe Python com `python -m compileall -q .` e execute a suíte de regressão em `providers/_tests.py` em ambiente isolado (sem credenciais pessoais).

## Créditos e Licenças

O projeto **JARVIS** é criado e mantido por **JefersonPc**. Dependências, modelos e ativos de terceiros mantêm seus respectivos avisos de autoria e licença nos documentos correspondentes.
