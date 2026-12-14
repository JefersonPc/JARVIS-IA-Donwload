# JARVIS

Assistente pessoal de voz e interface de computador, criado e mantido por **JefersonPc**.

O JARVIS combina conversa por voz, ferramentas para o computador, monitoramento local e uma interface futurista. O projeto oferece suporte a Windows, macOS e Linux, com recursos que dependem do sistema operacional e dos serviços configurados.

## Interface

- **HUD holográfico:** núcleo animado, camadas visuais, brilho, profundidade, temas e movimento ajustáveis.
- **Painéis móveis:** painéis laterais podem ser reposicionados e restaurados.
- **Central de atividade:** reúne conversa, eventos do sistema, extensões e arquivos recebidos. E-mail, mensageiros e notificações externas só aparecem quando uma integração compatível for instalada e configurada.
- **Monitoramento:** gráficos de CPU, memória e tráfego de rede com histórico recente. A disponibilidade de dados varia conforme o sistema e as dependências instaladas.
- **Aplicativos e janelas:** lista e controles locais de janelas disponíveis, sujeitos às capacidades de cada sistema operacional.
- **Comandos:** campo de texto, microfone, controles inferiores e menu flutuante para acessar as áreas do aplicativo.
- **Rótulos personalizáveis:** os campos de comandos e controles podem ser renomeados.
- **Acesso pelo celular:** painel remoto com pareamento por código temporário ou QR, envio de comandos e arquivos.

## Instalação

Recomenda-se Python 3.11 a 3.13. Versões mais novas podem funcionar, mas ainda não foram validadas pelo instalador.

```powershell
cd C:\Users\jefer\Downloads\JARVIS-IA
python setup.py
python main.py
```

O instalador instala as dependências Python e os navegadores do Playwright. Também é possível instalar as dependências com `python -m pip install -r requirements.txt`. No Linux, algumas ações podem exigir ferramentas nativas opcionais, como `pactl`, `brightnessctl`, `systemd-run` ou `xdg-open`.

## Provedores de voz e IA

O provedor Gemini requer uma chave da API. O aplicativo solicita a chave na primeira configuração e a guarda localmente em `config/api_keys.json`. Não inclua esse arquivo em commits nem compartilhe a chave.

Também há uma arquitetura para provedores alternativos de reconhecimento de fala, modelo de linguagem e síntese de voz. Alguns desses serviços exigem instalação, configuração local ou credenciais externas próprias. O modo local depende dos modelos e pacotes opcionais escolhidos.

## Acesso remoto e privacidade

O servidor remoto fica desativado até que o usuário abra **Acesso remoto** no JARVIS e solicite o pareamento. A conexão exige um código temporário ou QR e um token de sessão; o navegador pede permissão própria para usar o microfone. O JARVIS não libera uma sessão remota sem esse pareamento explícito.

O acesso pelo celular pode exigir autorização do Firewall do Windows ou do firewall do sistema. O JARVIS apresenta essa solicitação quando o recurso remoto é aberto. Recusar mantém o painel remoto inacessível e não deve alterar outras funções. HTTP simples não criptografa o tráfego; para HTTPS, configure `dashboard_https` em `config/api_keys.json` e instale `cryptography`.

Ao listar ou ler uma pasta protegida, o JARVIS abre uma tela própria com o caminho, o motivo e os limites do pedido. A autorização exige clique em **Permitir leitura por 10 min**; **Cancelar**, fechar a tela ou deixar o prazo de 15 segundos vencer não libera o acesso. O escopo é somente leitura para a pasta escolhida e suas subpastas, expira automaticamente e não fica salvo entre execuções. O JARVIS não contorna permissões do Windows. Resultados protegidos ficam no painel local e não são enviados ao provedor de IA. Ferramentas de análise externa ou de alteração continuam bloqueadas nesse caminho.

O áudio enviado ao Gemini Live sai do computador enquanto essa sessão estiver ativa. No modo local, o processamento depende dos provedores instalados e configurados. As chaves externas são armazenadas localmente em texto simples dentro do arquivo de configuração, portanto proteja sua conta de usuário e não compartilhe esse arquivo.

## Calendário e notificações externas

Lembretes e rotinas do JARVIS são recursos locais. Esta distribuição não inclui conexão pronta com Google Calendar, Outlook Calendar, caixas de e-mail, WhatsApp ou Telegram. A sincronização dessas contas exige uma extensão compatível, as credenciais OAuth ou chaves exigidas pelo serviço e a autorização do usuário.

## Uso

- As configurações, o nome do assistente e os rótulos da interface podem ser ajustados nos painéis do aplicativo.
- Os gráficos mostram medições locais; não representam dados de um serviço remoto.
- A lista de aplicativos depende das permissões e APIs disponíveis no sistema operacional.
- A palavra de ativação local é opcional e pode ser instalada no painel de configurações.
- As rotinas, lembretes, histórico e preferências ficam neste computador.

## Verificações

Verifique a sintaxe Python com `python -m compileall -q .`. A suíte completa de provedores pode baixar arquivos de voz e ler ou gravar configurações locais; execute-a em uma cópia isolada do projeto e sem credenciais reais.

## Estrutura do projeto

| Pasta ou arquivo | Finalidade |
|---|---|
| `main.py` | Inicialização, áudio, conversa e ciclo principal |
| `gui/` | Janela, núcleo JARVIS, painéis, temas e sobreposições |
| `actions/` | Ações para sistema, janelas, pesquisa e arquivos |
| `core/` | Áudio, provedores, segurança, tarefas, extensões e ferramentas |
| `providers/` | Adaptadores opcionais de modelos e áudio |
| `dashboard/` | Painel remoto para celular e arquivos estáticos |
| `plugins/` | Extensões instaladas pelo usuário |
| `locales/` | Frases traduzidas e nomes de idiomas |
| `memory/` | Gerenciamento das preferências e da memória local |
| `config/` | Configuração local, chaves e certificados; não compartilhar |

## Créditos e licenças

O projeto JARVIS é criado e mantido por **JefersonPc**. Dependências, modelos e ativos de terceiros mantêm seus respectivos avisos de autoria e licença nos arquivos `LICENSE`, `NOTICE` e documentos correspondentes. Esses avisos legais são mantidos no idioma original quando necessário para preservar a atribuição e os termos da licença.
