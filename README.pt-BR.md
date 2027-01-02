[English](README.md) | **Portugues (Brasil)**

# Documentacao do Balburdia

> **Navegacao Rapida**
> [Visao Geral](#visao-geral) · [Servidores e Canais](#servidores-e-canais) · [Voz, Video e Audio](#voz-video-e-audio) · [Mensagens, DMs e Perfis](#mensagens-dms-e-perfis) · [Cargos e Moderacao](#cargos-moderacao-e-administracao) · [Seguranca e Privacidade](#seguranca-e-privacidade) · [Aplicativo Desktop](#aplicativo-desktop) · [Aplicativo Movel](#aplicativo-movel-android-apk) · [Alta Disponibilidade](#alta-disponibilidade-balburdia-ha) · [Sistema de Plugins](#sistema-de-plugins) · [Balburdia Music](#balburdia-music-multi-fonte-e-guia-de-cookies) · [Balburdia Watch](#balburdia-watch-guia-da-api-key-do-jellyfin) · [Ecossistema e Links](#ecossistema-e-links-uteis) · [Indice de Capturas](screenshots/README.md)

---

## Sumario

1. [Visao Geral](#visao-geral)
2. [Servidores e Canais](#servidores-e-canais)
3. [Voz, Video e Audio](#voz-video-e-audio)
4. [Mensagens, DMs e Perfis](#mensagens-dms-e-perfis)
5. [Cargos, Moderacao e Administracao](#cargos-moderacao-e-administracao)
6. [Seguranca e Privacidade](#seguranca-e-privacidade)
7. [Aplicativo Desktop](#aplicativo-desktop)
8. [Aplicativo Movel (Android APK)](#aplicativo-movel-android-apk)
9. [Alta Disponibilidade (balburdia-HA)](#alta-disponibilidade-balburdia-ha)
10. [Sistema de Plugins](#sistema-de-plugins)
11. [Balburdia Music (Multi-Fonte e Guia de Cookies)](#balburdia-music-multi-fonte-e-guia-de-cookies)
12. [Balburdia Watch (Guia da API Key do Jellyfin)](#balburdia-watch-guia-da-api-key-do-jellyfin)
13. [Ecossistema e Links Uteis](#ecossistema-e-links-uteis)

---

## Visao Geral

O Balburdia e uma plataforma de comunicacao em tempo real auto-hospedada, pensada para comunidades, grupos de amigos e equipes que querem controle total sobre servidor, arquivos de midia e contas sem depender de plataformas de terceiros ou limites de assinaturas externas.

Principais pilares do projeto:

- **Soberania Total dos Dados:** roda em servidor proprio ou container Docker com banco SQLite local (padrao) ou PostgreSQL externo opcional (`DATABASE_DRIVER=postgres` + `DATABASE_URL`), alem de pasta local de midias/uploads, sem nenhum tipo de telemetria externa.
- **Tempo Real com Baixa Latencia:** chat via WebSockets combinado com salas de voz, camera e compartilhamento de tela em WebRTC.
- **Arquitetura Multi-Servidor:** alem do Servidor Oficial da instancia, usuarios podem criar ou entrar em servidores Publicos ou Privados pela barra lateral de servidores.
- **Web, Desktop e Mobile:** funciona em navegadores desktop e mobile, alem do cliente leve **Desktop** para Windows e Linux (Rust com Tauri v2) e do **APK Android** nativo (Kotlin com Jetpack Compose).
- **Alta Disponibilidade Opcional:** suporte a failover ativo-passivo multi-servidor, regioes de voz SFU e atualizacoes zero-downtime via [balburdia-HA](https://github.com/balburdia-project/balburdia-HA), sem nenhum impacto em instalacoes de servidor unico.
- **Extensivel por Plugins:** gerenciador nativo com catalogo Marketplace, verificacao automatica SHA-256, contas de bot isoladas por servidor e players interativos fixados nos canais de texto.
- **Interface Bilingue:** suporte completo em Portugues (`pt-BR`) e Ingles (`en-US`) em toda a interface, e-mails, notificacoes e cards de plugins.

![Tela de Login](screenshots/01-login-screen.png)

![Area Principal do Balburdia](screenshots/02-main-workspace.png)

---

## Servidores e Canais

### Servidor Oficial vs. Servidores Customizados

O Balburdia permite gerenciar e alternar entre varios servidores pela barra esquerda (**Server Rail**):

- **Servidor Oficial:** administrado pelo Administrador Root da instancia. Concentra configuracoes globais, seguranca da plataforma, anuncios oficiais e controle de contas.
- **Servidores Publicos (Customizados) e Aba Explorar:** servidores publicos criados por usuarios (respeitando o limite por usuario definido pelo Administrador Root) nao aparecem mais automaticamente na barra lateral de todos. Um botao de bussola (**Explorar Servidores**) logo abaixo do `+` no Server Rail lista apenas comunidades publicas em que voce ainda nao entrou (com busca, contagem de membros, selo verificado e entrada em 1 clique). Mudar um servidor para privado remove-o do Explorar sem expulsar quem ja esta dentro. Usuarios comuns podem sair de qualquer servidor (incluindo o Servidor Oficial, com modal de confirmacao) e voltar quando quiserem pelo Explorar.
- **Servidores Privados (Customizados):** servidores ocultos da busca publica, acessiveis apenas por link/codigo de convite gerado pelo dono ou cargo autorizado. Os convites possuem tempo de expiracao e limite maximo de usos configuraveis.
- **Reordenacao Livre e Icones sem Margem:** servidores no Server Rail exibem icones preenchendo toda a caixa de ponta a ponta (sem moldura externa acolchoada nem bordas brancas ao redor da foto), mantendo aneis de destaque/verificado e selo no tooltip e cabecalho, e podem ser arrastados e reordenados livremente com animacao FLIP suave.

![Criar ou Entrar em Servidor](screenshots/03-create-server.png)

### Categorias, Canais de Texto e Canais de Voz

Dentro de cada servidor, os canais sao organizados em **Categorias** recolhiveis com animacao deslizante suave ao abrir/fechar e reordenacao por arrastar e soltar (drag-and-drop), alem de destaque deslizante entre canais ativos e transicoes animadas ao mover usuarios entre canais de voz:

- **Canais de Texto:** historico completo em tempo real, mensagens fixadas, anexos e suporte a cards interativos de plugins.
- **Canais de Voz:** salas abertas de audio e video com **Limite de Usuarios (`1` a `99`)** opcional na aba **Visao Geral** do canal (ilimitado por padrao). Quando ha limite configurado, a barra lateral exibe o contador de ocupacao (por exemplo `2/5`). Bots de plugins e administradores nao ocupam vagas do limite.
- **Canal AFK:** servidores podem definir um canal de voz AFK e tempo de inatividade para mover automaticamente usuarios ausentes.
- **Troca Limpa de Dispositivo (Single-Device Takeover):** ao entrar em uma chamada por outra aba ou dispositivo, a sessao de voz anterior e substituida de forma limpa sem deixar usuarios duplicados na sala.

### Canais de Forum (Ajuda / Suporte) e Topicos

O Balburdia trata **Topicos** e **Canais de Forum** sobre um mesmo motor unificado de subconversas:

- **Topicos (Publicos e Privados) em Canais de Texto:** crie subconversas a partir de qualquer mensagem ou do zero sem poluir o chat linear. Inclui lista aninhada recolhivel abaixo do canal pai com contador de ativos (salvo por usuario), painel lateral deslizante no desktop (tela cheia no mobile), clique para abrir e fechar novamente, gerenciamento de membros, niveis de notificacao por topico (`Todas` / `Mencoes` / `Nenhuma`), renomear, arquivar, fixar, trancar, auto-arquivamento por inatividade (`1h`, `24h`, `3d`, `7d`) e 4 permissoes granulares RBAC (`create_public_threads`, `create_private_threads`, `send_messages_in_threads`, `manage_threads`). Topicos em canais privados herdam estritamente a visibilidade do canal pai (`CanViewChannel`).
- **Canais de Forum (Suporte, Duvidas, Sugestoes e Bugs):** tipo de canal dedicado ao lado de Texto e Voz em que cada entrada e uma postagem estruturada. Conta com compositor inline estilo Discord com animacao suave de descida/subida, envio de ate **4 fotos** (botao, colar com `Ctrl+V` ou arrastar e soltar, ate `10 MB` cada), miniaturas limpas nos cards e resumo sem tokens de anexo, tags coloridas com opcao exclusiva da moderacao, exigencia de tag obrigatoria e tags rapidas em 1 clique (`Bug`, `Duvida`, `Suporte`, `Sugestao`, `Resolvido`), card expansivel de **Diretrizes de Postagem** com Markdown (`Ver tudo` / `Mostrar menos`), busca, abas deslizantes `Ativos` / `Fechados`, ordenacao (`Atividade Recente` / `Mais Recentes`) e clique no card aberto para fechar o painel lateral.

### Canais Privados e Permissoes por Canal

Qualquer canal de Texto ou Voz pode ser marcado como **Privado** na aba **Permissoes** das configuracoes do canal:

- **Visibilidade Restrita:** canais privados mostram um icone de cadeado para quem tem acesso e ficam totalmente ocultos para quem nao tem permissao, tanto na listagem REST quanto nos eventos WebSocket em tempo real.
- **Matriz de 3 Estados:** e possivel configurar permissoes por **Cargo** ou por **Membro Individual** usando tres estados:
  - **Negar** (bloqueia explicitamente)
  - **Herdar** (segue a regra superior)
  - **Permitir** (libera explicitamente)
- **Ordem de Precedencia:** o acesso segue a regra: **Substituicao de Membro -> Cargo Permitir -> Cargo Negar -> Padrao (`@everyone`) -> Permissao Global do Cargo no Servidor**.
- **Acesso Garantido:** Administradores Root, Dono do servidor customizado e bots de plugins ativos no servidor mantem acesso garantido para nao ficarem travados fora dos canais.

![Canais Privados e Permissoes por Canal](screenshots/04-private-channels-permissions.png)

---

## Voz, Video e Audio

A comunicacao de voz, webcam e compartilhamento de tela roda em WebRTC e aparece no palco interativo (**Voice Stage**):

- **Controles do Palco:** indicador de fala em tempo real, controle de volume individual por participante, fixar/desafixar qualquer camera ou tela (incluindo atalho com clique duplo), medidor de latencia (ping), reacoes animadas na chamada e animacoes suaves de deslize ao abrir e fechar o chat de texto dentro do canal de voz.
- **Camera e Compartilhamento de Tela:** envio de video pela webcam (com indicador visual de camera ativa ao lado do nome na barra lateral) e transmissao de tela ou audio de aplicativo. Inclui barra superior unificada com alto contraste nos temas Claro e Escuro, flags aprimoradas de supressao de eco no fallback `getDisplayMedia` e botao de rotacao para paisagem no mobile (`SENSOR_LANDSCAPE`), restaurando automaticamente a orientacao ao sair ou desconectar.
- **Supressao de Ruido por IA:** escolha no lado do cliente entre `Nenhum`, `Padrao`, `RNNoise` ou `DTLN`, alem de selecao de dispositivos de entrada/saida e atalhos de teclado (keybinds) para microfone e audio.
- **Soundboard Integrado:** envio de clipes de audio (com permissao granular de adicionar/gerenciar separada da reproducao), editor visual de recorte (trim) ao criar ou editar, reproducao ao vivo no canal de voz e controle de volume dedicado para efeitos sonoros. Os audios possuem numeracao sequencial (`#1`, `#2`, ...) e suporte a **atalhos ilimitados** (tecla unica, combinacao ou sequencia de ate 4 teclas) com animacoes deslizantes suaves ao adicionar e excluir em **Configuracoes de Usuario -> Atalhos de Teclado**.
- **Banner de Reconexao de Voz:** ao cair inesperadamente de um canal de voz de servidor (crash ou queda de energia), um banner verde aparece no topo para voltar rapidamente, com animacao suave subindo ao clicar em `Rejoin` ou `Dismiss` em um unico clique.
- **Tolerancia em Chamadas Privadas e em Grupo:** quando resta apenas 1 participante em uma chamada 1:1 ou em grupo, a chamada aguarda **5 minutos** antes de encerrar automaticamente; se alguem voltar nesse periodo, o contador e zerado sem fechar a ligacao.

![Palco de Voz com Video e Tela](screenshots/05-voice-stage.png)

![Configuracoes de Voz e Audio](screenshots/06-voice-audio-settings.png)

![Painel do Soundboard](screenshots/07-soundboard.png)

---

## Mensagens, DMs e Perfis

### Chat em Tempo Real

- **Recursos de Mensagem:** responder/citar mensagens especificas (pelo icone de resposta ou com **duplo clique na mensagem**, exibindo barra de resposta animada deslizando de baixo para cima e caindo para baixo ao fechar, tanto no chat principal quanto em topicos), encaminhar mensagens entre canais ou DMs, fixar mensagens com modal de confirmacao, editar/apagar mensagens e reagir com emojis padrao ou emojis customizados do servidor.
- **Lightbox de Midia em Tela Cheia:** visualize imagens em layout flex de 3 faixas onde os botoes superiores (`Copiar Link CDN`, `Baixar`, abrir externo e `X`) e a etiqueta inferior do nome do arquivo nunca ficam cobertos ou esmagados por imagens grandes.
- **Editor de Fotos Mobile (Pre-visualizar Foto):** fotos capturadas pela camera abrem em modal de previa com botao rapido de **girar 90° em 1 toque** e botao **Editar** completo com recorte interativo livre ou por proporcao (`Livre`, `Original`, `1:1`, `4:3`, `16:9`), rotacao ±90°, espelhamento horizontal/vertical e **Resetar** para a foto original antes do envio.
- **Reacoes em Portal e Duracao de Audio no Servidor:** o seletor de reacoes renderiza em portal limitado a viewport (sem ser cortado por imagens ou bordas de rolagem) com animacoes verticais ao adicionar (subindo) e remover (descendo) reacoes e centralizacao corrigida no celular. A duracao dos audios e calculada no servidor via `ffprobe` e os players usam `preload="none"` para nao interromper musicas tocando em segundo plano.
- **Enquetes e Votacoes:** criacao de enquetes interativas em canais e DMs com voto unico ou multiplo, opcao de alterar o voto e prazo de expiracao configuravel.
- **Envio de Arquivos e Midias Assinadas:** imagens, videos e arquivos sao salvos localmente e servidos por URLs CDN assinadas com validade configuravel (TTL), renovacao automatica em segundo plano (`/api/cdn/refresh`) enquanto o usuario esta logado para que avatares e midias nao expirem em sessoes longas, e cotas de disco globais e por usuario.
- **Indicadores Ao Vivo:** indicador de digitacao e contagem de mensagens nao lidas por canal e conversa privada.

### Aparencia e Temas Personalizados

O Balburdia possui um sistema completo de temas em **Configuracoes de Usuario -> Aparencia**:

- **Temas Pre-Configurados:** alterne instantaneamente entre **Escuro Padrao**, **Claro** (com contraste otimizado em configuracoes, mencoes, titulos de video e modais) e **AMOLED Preto Puro**.
- **Estudio de Temas Personalizados:** personalize cores por area (barra de servidores, laterais, fundo do chat, campo de mensagem, destaques, bordas e textos) com pre-visualizacao ao vivo.
- **Destaque Opcional do Botao Desconectar:** escolha se deseja exibir borda vermelha de destaque no botao **Disconnect** da chamada de voz (desabilitado por padrao para manter o visual sutil original).
- **Local ou Sincronizado:** escolha manter o tema somente no dispositivo atual ou sincroniza-lo automaticamente em todos os dispositivos conectados.

### Mensagens Diretas (DMs) e Grupos Privados

- **Conversas 1-para-1 e Grupos:** inicio rapido de DMs individuais ou grupos privados com multiplos membros pela tela inicial.
- **Atalhos de DMs Nao Lidas no Server Rail:** conversas diretas com mensagens nao lidas exibem avatar circular com contador na barra lateral de servidores para acesso rapido, desaparecendo automaticamente ao abrir ou silenciar a conversa.
- **Menu de Botao Direito (Mutar e Bloquear Rapido):** clique com o botao direito no bot de anuncios **Balburdia** (na lista de conversas ou direto no icone circular de notificacao no Server Rail) para **Mutar / Desmutar anuncios** sem opcao de bloquear — os anuncios continuam chegando dentro da conversa, sem sininho, som ou contador. Em usuarios comuns (na lista ou no Server Rail), permite **Mutar / Desmutar notificacoes** (silenciando DMs, badges, sininho, chats de texto e `@mencoes` / `@everyone` em todos os servidores mantendo o historico) e **Bloquear / Desbloquear** rapidamente. Preferencias salvas no backend (`/api/user/muted-users`).
- **Chamadas Privadas:** ligacoes de voz e video diretas dentro de DMs ou grupos, com opcao de adicionar mais participantes durante a chamada. *(Contas de bot de plugins sao bloqueadas de receber DMs ou chamadas privadas.)*

![Mensagens Diretas e Grupos Privados](screenshots/08-direct-messages-groups.png)

### Perfis e Presenca

- **Personalizacao de Perfil:** upload e recorte de avatar, banner de perfil, nome de exibicao, biografia, selecao de status (`Online`, `Ausente`, `Nao Perturbar` ou `Invisivel`), navegacao por deslize horizontal entre abas nas Configuracoes de Usuario no mobile e gerenciamento de contas salvas pelo **Trocar de Conta (Multi-Conta)** nas Configuracoes de Usuario.
- **Selos e Atividade:** selos de conta verificada, identificacao de bot (`APP`), status ao vivo de jogos e musicas do Spotify e **historico de atividades** recentes (jogos e faixas reproduzidas) ao usar o cliente Desktop.
- **Presenca em Voz ("Em voz") e Acesso Rapido:** exibe indicador informativo `Em voz · <Canal>` na barra lateral de membros e card dedicado **Em voz** nos perfis compacto e completo (convivendo com os cards de Jogos e Musica sem sobrescreve-los), com icone do servidor, nome do canal, tempo em chamada e botao para entrar/abrir a chamada via modal de confirmacao (trocando automaticamente de servidor quando for outro servidor em comum). Possui opcao de **privacidade validada no backend** e seletor de **Ordem de Exibicao** (`Canal de voz`, `Jogos`, `Musica / Spotify`) em **Configuracoes -> Seguranca** (Web, Mobile e Desktop). Canais privados, chamadas 1:1/grupo DM e servidores nao mutuos nunca aparecem.

![Modal de Perfil de Usuario](screenshots/09-user-profile.png)

---

## Cargos, Moderacao e Administracao

O painel de configuracoes separa claramente o que pertence ao Administrador Root (Servidor Oficial) e ao Dono de Servidores Customizados:

- **Gerenciamento de Cargos:** criacao de cargos com cor, hierarquia de prioridade e permissoes granulares — incluindo `manage_channel_permissions` tanto no servidor Oficial quanto nos Customizados.
- **Auto-Moderacao e Anti-Spam:** lista de palavras bloqueadas (blacklist) e limitacao automatica contra flood no chat.
- **Auto-Exclusao (Auto-Delete):** politicas de retencao para apagar mensagens antigas automaticamente.
- **Banimentos e Contas:** banir/desbanir usuarios, gerenciar contas e limites.
- **Armazenamento e Processamento:** cotas de upload globais e individuais e configuracao de processamento FFmpeg (`auto` para aceleracao por hardware ou `cpu`) para cortes de audio e midia.
- **Anuncios, Boas-Vindas e Changelog Bilingue:** publicacao de avisos globais com toggle deslizante de ativar/desativar (anuncios desativados nao sao entregues em pendentes/historico), **Anuncios de Novos Membros** estilo Discord configuraveis na aba Anuncios tanto no Servidor Oficial quanto em servidores customizados (8 frases variadas conforme o idioma, desativa automaticamente se o canal escolhido for excluido) e **changelogs bilingues** (`CHANGELOG.txt` em `en-US` e `CHANGELOG.pt-BR.txt` em `pt-BR`) servidos conforme o idioma do usuario.
- **Catalogo de Jogos (Desktop):** regras personalizadas para o detector de jogos do aplicativo Windows por nome do executavel (ex.: `cs2.exe`), executavel + titulo da janela (`javaw.exe|Nome do Modpack`) ou titulo da janela (`title:Nome da Janela`).

![Configuracoes de Cargos e Moderacao](screenshots/10-roles-and-moderation.png)

---

## Seguranca e Privacidade

- **Troca de Contas / Multi-Conta (ate 5 Contas Salvas):** mantenha ate 5 contas conectadas no mesmo dispositivo e alterne rapidamente pelas Configuracoes de Usuario (barra lateral no desktop e cabecalho no mobile). Inclui modal animado de **Adicionar Conta** (compativel com senha, 2FA e QR Code sem deslogar ao cancelar), validacao previa do token via `/api/auth/me` com opcao de entrar novamente se a sessao expirou, encerramento limpo de voz/soundboard/WebSocket com recarga de transicao para evitar vazamento de dados entre contas, **Sair** individual trocando automaticamente para a proxima conta valida e **Sair de Todas**.
- **Card Unificado de Login/Registro e Login via QR Code Bidirecional (PC <-> Celular):** Login e Registro reunidos em um unico card com abas deslizantes suaves (no celular, basta deslizar para os lados para alternar) e tela de carregamento padrao do Balburdia na inicializacao e ao trocar idioma. Dispositivos logados podem conectar outro aparelho sem digitar senha via **Login por QR Code** (Configuracoes -> Privacidade e Seguranca), com os modos `Mostrar QR` e `Escanear / Codigo` (codigo manual de 8 caracteres), sessao unica de 2 minutos, **compatibilidade total com 2FA** e confirmacao anti-phishing de dispositivo/IP.
- **Recuperacao de Conta (E-mail ou Usuario):** o botao **Recuperar conta** (somente na aba Login) permite redefinir uma senha esquecida com codigo de 6 digitos enviado por e-mail, com expiracao de 10 minutos, bloqueio apos 5 tentativas, rate limit, Turnstile opcional, respostas anti-enumeracao e 2FA mantido ativo. Requer SMTP configurado no servidor.
- **Restricao de Host (`ALLOWED_HOSTS`):** variavel de ambiente opcional (estilo Django) que limita o acesso somente aos dominios informados (lista separada por virgula, URLs completas, wildcards como `*.dominio.com` ou `host:porta`). Qualquer outro host, inclusive `localhost` e IPs locais, recebe `403 Forbidden`; `X-Forwarded-Host` so e confiavel vindo de proxy reverso em loopback/rede privada. Sem configurar ou com `*`, qualquer host e permitido.
- **Autenticacao em Dois Fatores (2FA / TOTP):** configuracao via QR Code com aplicativos autenticadores e codigos de recuperacao de emergencia nas configuracoes de seguranca da conta.
- **Envio de E-mails (SMTP) e Verificacao:** suporte a servidor SMTP proprio (com senha criptografada em repouso via AES-256-GCM) para exigir e-mail no cadastro e enviar codigos de 6 digitos de confirmacao.
- **Protecao Anti-Bot Cloudflare Turnstile:** validacao opcional nas telas de cadastro e login (Site Key e Secret Key armazenada com criptografia AES-256-GCM).
- **Termos de Uso:** editor de Termos com exigencia de aceite no registro e disparo de notificacao por e-mail quando os termos sao atualizados.
- **Autogerenciamento de Credenciais:** alteracao de senha e e-mail diretamente nas configuracoes do usuario mediante confirmacao de senha atual.

![Seguranca, 2FA e Configuracoes SMTP](screenshots/11-security-2fa-smtp.png)

---

## Aplicativo Desktop

O aplicativo oficial **Balburdia Desktop** para **Windows e Linux** e desenvolvido em **Rust** com **Tauri v2**, utilizando o motor WebView nativo do sistema operacional (WebView2 no Windows / WebKitGTK no Linux, ~10 MB) sem embutir um navegador inteiro:

- **Conexao Direta:** abre conectado diretamente ao servidor Balburdia configurado, sem barras de endereco.
- **Bandeja do Sistema e Submenu de Status:** ao fechar a janela no "X", minimiza para a bandeja (`Abrir Balburdia`, `Ocultar`, `Sair`) com submenu rapido de **Status** (`Online`, `Ausente`, `Ocupado`, `Invisivel`) sincronizado em tempo real e no idioma ativo.
- **Inicio Automatico e Notificacoes Nativas:** opcao de iniciar com o sistema (`auto-start`), notificacoes nativas clicaveis no Windows, links externos abrindo no navegador padrao, drag-and-drop HTML5 corrigido no WebView2, atalho rapido para o gerenciador de servidores (`Ctrl+Shift+S`, funcionando tanto em dev quanto em producao) e avisos integrados de atualizacao.
- **Compartilhamento de Tela Nativo (v1.0.11):** captura de tela nativa no Windows com descoberta em tempo real da sessao WASAPI / processo `AudioService` do WebView2 em todos os dispositivos de audio ativos, protecao contra captura da propria janela e reancoragem automatica (1500ms) caso o processo de audio reinicie — eliminando eco/retorno da chamada sem exibir o indicador intrusivo do WebView2.
- **Detector de Jogos e Icone Real do Executavel:** analisa processos ativos (`sysinfo`) conforme as regras do Catalogo de Jogos (`.exe`, `javaw.exe|Nome do Modpack` e `title:`) e extrai automaticamente o icone real do executavel em tempo real.
- **Capas do Spotify (GSMTC):** leitura completa da thumbnail GSMTC do Windows com deteccao real de formato e compressao automatica para JPEG leve.
- **Instaladores Oficiais:** [github.com/balburdia-project/balburdia-releases](https://github.com/balburdia-project/balburdia-releases)

![Aplicativo Desktop Windows](screenshots/12-desktop-app.png)

---

## Aplicativo Movel (Android APK)

O aplicativo oficial **Balburdia Mobile** para Android (`br.com.tsnunes.balburdia`) e uma casca nativa leve construida em **Kotlin** com **Jetpack Compose** que carrega diretamente a interface real do servidor via `WebView`:

- **Multi-Servidor:** abre o servidor padrao em tela cheia com barra superior nativa retratil para trocar, adicionar ou remover servidores proprios (HTTPS ou HTTP local/LAN), persistidos via DataStore.
- **Integracao com WebView:** persistencia de cookies e sessao, upload de arquivos/fotos, permissoes sob demanda de microfone e camera em chamadas, ajuste automatico de teclado (`adjustResize` + `imePadding`), rotacao sem recarregar a sessao e abertura segura de links externos.
- **Camera Interna Nativa (CameraX + ZXing):** substitui o app de camera externo do sistema por uma camera unificada e leve (~2,48 MB de APK) com **leitor de QR Code em tempo real** para login (funciona em HTTPS e HTTP local/LAN sem depender de Google Play Services, com atalho **"Entrar via QR Code"** no Seletor de Servidores) e captura de fotos do chat integrada ao **Editor de Fotos** embutido (recorte, rotacao e espelhamento). Inclui toque para focar, zoom por pinca, flash/lanterna e troca de camera.
- **Botao e Gesto Voltar Nativos:** intercepta o Voltar do Android para fechar menus, seletores, telas cheias, configuracoes do servidor e do usuario, modais, editor de fotos, troca de contas e gavetas laterais antes de sair do aplicativo (com fallback automatico via DOM para servidores antigos).
- **Controle Nativo de Orientacao de Tela:** expoe `setScreenOrientation` / `getScreenOrientation` permitindo rotacao para paisagem (`SENSOR_LANDSCAPE`) durante compartilhamento de tela e tela cheia mesmo com a rotacao automatica do Android desligada, restaurando a orientacao automaticamente ao sair, desconectar, reiniciar o WebView ou trocar de servidor.
- **Compartilhamento de Tela Nativo no Android (`MediaProjection`, v0.1.6):** compartilhe a tela do celular diretamente nos canais de voz via servico dedicado em primeiro plano (`BalburdiaScreenShareService`) com notificacao persistente e botao rapido **Parar**, captura de audio do sistema (Android 10+ `AudioPlaybackCapture`) excluindo o proprio UID do Balburdia para evitar eco, redimensionamento dinamico entre retrato e paisagem e servidor WebSocket local (`127.0.0.1`) integrado ao polyfill WebCodecs de `getDisplayMedia` (com fallback em canvas). Requer contexto seguro (`https://` ou `http://localhost`).
- **Downloads Nativos via MediaStore:** intercepta downloads (`hasNativeDownload` / `downloadFile` / `saveBase64File`) para salvar imagens, videos e anexos diretamente nas pastas `Downloads` ou `Pictures` do aparelho.
- **Sem Interrupcao de Musica em Segundo Plano:** adia a sondagem de microfone/dispositivos de audio ate ser solicitada pelo usuario, garantindo que abrir o APK nao corte reproducao Bluetooth A2DP em players externos.
- **Sincronizacao de Temas em Tempo Real:** espelha automaticamente o tema ativo do Balburdia (Escuro Padrao, Claro, AMOLED e Estudio de Temas Personalizados) na barra superior nativa, aba recolhida, Seletor de Servidores, tela de Atualizacoes, overlays, reticulo do QR Code e barras de status/navegacao do Android (incluindo a regiao proxima a camera frontal com contraste adaptativo dos icones).
- **Bridge Nativa:** expoe `window.BalburdiaAndroid` ao frontend web (integrando leitura nativa de QR Code, downloads via `MediaStore`, controle de orientacao de tela, sincronizacao de paleta de temas e compartilhamento de tela nativo via `MediaProjection`).
- **Auto-Updater Integrado:** verifica silenciosamente novas versoes em [balburdia-apk-release](https://github.com/balburdia-project/balburdia-apk-release) via GitHub Releases, compara SemVer, baixa o `.apk` com barra de progresso e abre o instalador nativo via `FileProvider`.
- **Releases Oficiais do APK:** [github.com/balburdia-project/balburdia-apk-release](https://github.com/balburdia-project/balburdia-apk-release)

---

## Alta Disponibilidade (balburdia-HA)

O **balburdia-HA** e um proxy reverso e controlador de cluster opcional em Go, distribuido em um unico container Docker (`ghcr.io/balburdia-project/balburdia-ha:latest`). Mantem o Balburdia Server disponivel entre dois ou mais servidores/VMs com **zero impacto em instalacoes de servidor unico** (o modulo `/api/ha/*` vem desativado por padrao, e ativado manualmente pelo Administrador Root e salva o token fora do banco em `ha_config.json`).

- **Failover Automatico e Failback Seguro:** monitora os servidores via health-check e aciona failover reativo imediato em erros de rede ou HTTP `502`/`503`/`504` de proxies reversos. O switchover manual encerra WebSockets antigos imediatamente. Quando o servidor padrao volta saudavel, o failback sincroniza dados mais novos do backup antes de devolver o trafego.
- **Topologias de Banco:** suporta **`per_node`** (copia primeiro `uploads/` e `plugins/`, e por ultimo o snapshot SQLite gerado apos checkpoint WAL passivo) e **`shared_db`** (pula o clone do banco e sincroniza apenas arquivos — suportando PostgreSQL opcionalmente no Balburdia Server via `DATABASE_DRIVER=postgres` e `DATABASE_URL`). O PostgreSQL e **100% opcional**: o Balburdia roda normalmente no SQLite sem nenhuma variavel de ambiente obrigatoria. Quando utilizado, as versoes **14–17** sao recomendadas (`postgres:16-alpine` ou `17-alpine`, sem extensoes extras); **12–13** sao compativeis; **9.5 ou inferior** nao sao suportadas.
- **Sync Orientado a Mudancas e Trava de Sync Inicial:** dispara sincronizacao automatica em segundo plano quando o checksum ou contagem de arquivos muda. Novos backups no modo `per_node` ficam bloqueados para failover ate concluir 100% da primeira copia (arquivos + banco) sem erro.
- **Trava de Versao e Analise Global:** impede clonagem entre versoes diferentes do Balburdia Server ate atualizacao ou confirmacao manual e analisa a atualidade real via `last_data_at`.
- **Regioes de Voz (Multi-SFU) e Status da Conexao:** permite dedicar canais de voz a servidores regionais com fallback automatico se a regiao cair. Atras do proxy, o popup **Estado da Conexao** mostra o dominio real do servidor conectado e os nos do cluster (oculto automaticamente em servidor unico).
- **Direct-Connect Opcional de Baixa Latencia (`DIRECT_CONNECT`):** desativado por padrao para manter compatibilidade total com setups de dominio unico ou rede privada/VPN. Quando ativado via `DIRECT_CONNECT=true` ou na aba **Configuracoes** do HA, os clientes Web/Desktop descobrem o no ativo via `/api/ha-proxy/connection-info` e conectam diretamente na URL HTTPS publica dele (eliminando a volta pelo proxy quando o usuario esta proximo ao servidor ativo). Exige dominios HTTPS validos em cada no e faz fallback automatico silencioso para o proxy em erros de rede, CORS ou HTTP `502`/`503`/`504`.
- **Atualizacao de Containers (Docker Engine API ou Portainer CE):** escolha por servidor entre **Docker Engine API** direta (`/var/run/docker.sock` ou socket proxy HTTP/HTTPS/TCP com rollback automatico e preservacao de envs/volumes/IP fixo) ou **Portainer CE** (`X-API-Key`) para atualizacao individual, **Rolling Update Zero-Downtime** (backup primeiro, troca de trafego, principal, sync e retorno ao padrao), auto-update oficial opcional e log dedicado (`update_logs.json`).
- **Modo de Manutencao e Painel Seguro:** bloqueio real no proxy (`HTTP 503` em HTML, API e WebSockets com desconexao imediata para todo o cluster ou servidores selecionados), interface bilingue (`pt-BR` e `en-US`), login com usuario/senha e rate-limit por IP, protecao CSRF por `Origin`, bloqueio de redirect cross-host, tempo limite de sessao configuravel, historico de eventos limpavel (limite de 500) e logs estruturados no `docker logs` (`LOG_LEVEL=info|debug`).
- **Repositorio:** [github.com/balburdia-project/balburdia-HA](https://github.com/balburdia-project/balburdia-HA)

---

## Sistema de Plugins

O Balburdia conta com um supervisor nativo de plugins que permite ao **Administrador Root** (no Servidor Oficial) e aos **Donos de Servidores Customizados** instalar e gerenciar bots oficiais diretamente pela interface web/desktop, sem mexer no terminal do servidor.

### Como os Plugins Funcionam

1. **Marketplace e Verificacao SHA-256:** os plugins ficam disponiveis em **Configuracoes do Servidor -> Plugins -> Marketplace**. Ao instalar ou atualizar, o servidor baixa o pacote da release oficial no GitHub e valida automaticamente o hash SHA-256 via `checksums.txt`.
2. **Isolamento por Servidor:** cada servidor que ativa um plugin executa seu proprio processo isolado em loopback local (`127.0.0.1`), protegido por token aleatorio por inicializacao.
3. **Conta de Bot Dedicada:** cada plugin recebe uma conta de bot propria dentro do servidor (`APP` + selo verificado), com personalizacao de **Nome**, **Avatar**, **Banner** e **Biografia**, alem de acesso garantido ao canal configurado.
4. **Logs e Controles Ao Vivo:** e possivel ativar/desativar, reiniciar, acompanhar logs em tempo real por servidor (`logs/official/...` ou `logs/custom/<server_id>/...`), limpar logs ou desinstalar com seguranca.
5. **Seguranca de Credenciais (Segredos):** chaves de API e cookies sao campos write-only (nunca voltam para o navegador depois de salvos), criptografados em repouso no SQLite com **AES-256-GCM**, nunca enviados por variaveis de ambiente e entregues ao processo apenas via HTTP local autenticado apos o healthcheck inicial.

![Marketplace e Gerenciamento de Plugins](screenshots/13-plugins-marketplace.png)

---

## Balburdia Music (Multi-Fonte e Guia de Cookies)

O plugin **Balburdia Music (`youtube-music` v0.3.0)** transmite musicas e playlists nos canais de voz a partir de um card interativo fixado no canal de texto escolhido.

### Fontes Suportadas (Sem Chaves de API)

- **YouTube e YouTube Music:** extracao direta via `yt-dlp` para buscas, videos, links `youtu.be`, playlists e Mixes/Radio (audio + streaming de video opcional na tela).
- **Spotify, Deezer e Apple Music:** links de musicas, albuns e playlists (incluindo links curtos como `spotify.link`, `spoti.fi`, `deezer.page.link` e `dzr.page.link`). Os metadados (titulo, artista, duracao e capa) entram na fila na hora e cada faixa e localizada no YouTube **sob demanda (lazy)** antes de tocar, com pre-busca em segundo plano da proxima faixa e pontuacao inteligente para evitar covers/remixes/slowed quando nao pedidos.
- **SoundCloud e Bandcamp:** faixas, `/sets/` do SoundCloud, `/album/` do Bandcamp e links curtos `on.soundcloud.com` via `yt-dlp`.
- **Streams Diretos de Audio e Radios Online:** reproducao direta via FFmpeg para `.mp3`, `.ogg`, `.opus`, `.aac`, `.m4a`, `.flac`, `.wav`, `.weba`, `.m3u8`, `.pls` e streams HTTP `audio/*` (com leitura de `icy-name`), sem passar pelo `yt-dlp`.

### Funcionalidades

- **Card Fixado no Canal:** exibe capa da musica, titulo, artista, quem pediu, barra de progresso ao vivo, volume, sala de voz atual e notas de status.
- **Busca e Fila:** basta enviar o nome da musica ou link de qualquer fonte suportada direto no canal de texto, ou abrir a busca integrada no botao do card.
- **Controles Completos:** Anterior, Play/Pause, Proxima, Parar, Embaralhar (Shuffle), Repetir (**Desativado / Faixa Atual / Fila**), Volume (`-10% / +10%`) e gerenciamento paginado da fila (tocar agora, subir/descer ordem, remover, limpar).
- **Automacao e Limpeza:** opcao de apagar automaticamente a mensagem do pedido apos ler, deteccao automatica de runtime JavaScript (`node` ou `deno`) para o `yt-dlp`, e desconexao automatica por inatividade ou sala vazia.
- **Documentacao Completa do Plugin:** [balburdia-plugins/plugins/youtube-music/README.md](https://github.com/balburdia-project/balburdia-plugins/blob/main/plugins/youtube-music/README.md)

![Card do Balburdia Music](screenshots/14-balburdia-music-card.png)

### Tutorial: Como Configurar Cookies do YouTube (`cookies.txt`) para Musicas +18

O YouTube exige conta autenticada +18 para musicas com **restricao de idade** (`Sign in to confirm your age`) e frequentemente pede verificacao em IPs de VPS/datacenter. Configurar um arquivo `cookies.txt` resolve ambos os casos.

#### Cuidados Importantes
- **Use uma conta Google/YouTube secundaria (+18)** em vez da sua conta pessoal principal.
- **Exporte usando uma janela anonima (privada)** e **feche a janela logo apos exportar sem clicar em "Sair"**. Continuar usando a mesma sessao aberta faz o YouTube invalidar/rotacionar os cookies rapidamente.

#### Passo 1: Exportar o arquivo `cookies.txt` (formato Netscape)
1. Instale uma extensao local de exportacao de cookies no navegador (e habilite a extensao para funcionar em modo anonimo):
   - **Chrome / Edge / Brave:** *Get cookies.txt LOCALLY*
   - **Firefox:** *cookies.txt*
2. Abra uma **janela anonima**, acesse o YouTube e faca login na sua conta +18.
3. Na mesma aba anonima, acesse `https://www.youtube.com/robots.txt` (evita rotacao imediata de cookie).
4. Clique no icone da extensao e exporte para `.txt` (`cookies.txt`, comecando com `# Netscape HTTP Cookie File`).
5. Feche a janela anonima diretamente (sem clicar em "Sair").

#### Passo 2: Enviar no Balburdia
1. No Balburdia, abra **Configuracoes do Servidor -> Plugins**.
2. Clique em **Configurar** no **Balburdia Music**.
3. No campo **Cookies do YouTube (opcional - cookies.txt)**, clique para enviar o arquivo `cookies.txt` ou cole o texto diretamente.
4. Clique em **Salvar**. O selo muda para **Configurado** (a credencial fica criptografada com AES-256-GCM e nunca volta a ser exibida) e o bot passa a usar os cookies imediatamente sem precisar reiniciar o servidor.

![Configuracao de Cookies no Balburdia Music](screenshots/15-balburdia-music-cookies.png)

---

## Balburdia Watch (Guia da API Key do Jellyfin)

O plugin **Balburdia Watch (`balburdia-watch`)** conecta o Balburdia ao seu proprio servidor **Jellyfin** para transmitir filmes e series na tela da chamada de voz com video H.264 e audio Opus sincronizados em WebRTC.

### Funcionalidades

- **Card Interativo de Cinema:** mostra poster, titulo, codigo do episodio, duracao, barra de tempo interativa (seek), botoes `-15s / +15s`, Anterior/Proximo/Parar, Play/Pause (mantendo o ultimo quadro congelado na tela durante a pausa em vez de tela preta), Volume (`-10% / +10%`) e botao **Repetir** (**Desativado / Repetir 1 / Repetir Fila**).
- **Catalogo, Temporadas, Preview e Aleatorio (`v0.1.14`):** pelo botao **Catalogo** dentro do proprio card e possivel pesquisar filmes e series do Jellyfin, clicar no titulo para abrir um **modal de preview** interno (capa, titulo e sinopse), usar o botao **Aleatorio** para iniciar rapidamente um filme ou o primeiro episodio de uma serie/anime aleatorio, navegar por temporadas e episodios, adicionar uma temporada inteira na fila ou iniciar qualquer episodio (enfileirando os seguintes automaticamente).
- **Troca Ao Vivo de Qualidade, FPS, Audio e Legenda:** altere qualidade (`480p`, `720p`, `1080p`, `1080p Alta`), taxa de quadros (`24 fps` ou `30 fps`), faixa de audio e legenda embutida durante a sessao — o video retoma do ponto exato com sincronismo 1x entre audio e imagem.
- **Privacidade e Seguranca Integradas:**
  - A **API Key do Jellyfin** e salva criptografada (`AES-256-GCM`) e nunca e enviada aos navegadores.
  - O FFmpeg le o stream atraves de um proxy HTTP local temporario em `127.0.0.1` dentro do proprio plugin, garantindo que nem a URL do Jellyfin nem a API Key aparecam em linha de comando ou logs.
  - As capas de filmes e series passam por proxy no backend (`/api/plugins/.../poster`), ocultando o dominio ou IP do seu Jellyfin dos membros da sala.
  - Servidores customizados exigem HTTPS e bloqueiam enderecos locais/privados (protecao anti-SSRF).

![Card do Balburdia Watch](screenshots/16-balburdia-watch-card.png)

### Tutorial: Como Criar a API Key do Jellyfin e Configurar o Balburdia Watch

#### Passo 1: Gerar uma API Key Dedicada no Jellyfin
1. Acesse o painel do seu servidor **Jellyfin** com uma conta administradora.
2. Entre em **Painel (Dashboard) -> Avancado (Advanced) -> Chaves de API (API Keys)**.
3. Clique no botao **+** para criar uma nova chave.
4. Em **Nome do Aplicativo (App Name)**, digite `Balburdia Watch` e salve. *(Usar uma chave dedicada permite revogar o acesso isoladamente com 1 clique caso necessario.)*
5. Copie a chave gerada.

![Criacao da API Key no Jellyfin](screenshots/17-jellyfin-api-key.png)

#### Passo 2: Instalar e Configurar no Balburdia
1. No Balburdia, acesse **Configuracoes do Servidor -> Plugins -> Marketplace**.
2. Clique em **Instalar** no plugin **Balburdia Watch** e aguarde ele ficar em execucao.
3. Clique em **Configurar** no **Balburdia Watch** e preencha:
   - **Canal de texto do Balburdia Watch:** selecione o canal de texto onde o card do player ficara fixado.
   - **URL do servidor Jellyfin:** endereco completo do seu Jellyfin (ex.: `https://jellyfin.seudominio.com`). HTTPS e recomendado no servidor oficial e obrigatorio em servidores customizados.
   - **API Key do Jellyfin:** cole a chave copiada no Passo 1 (apos salvar, ela fica oculta e criptografada no servidor).
   - **Usuario do Jellyfin (opcional):** deixe vazio para usar o primeiro usuario ativo, ou informe um usuario especifico do Jellyfin para limitar quais bibliotecas aparecem no catalogo.
   - **Qualidade e FPS padrao:** defina a resolucao inicial (`720p` e `24 fps` sao ideais como padrao leve) e ajuste conforme sua banda/CPU.
   - **Idioma preferido de audio e legenda:** codigos ISO de 3 letras como `por`, `eng` ou `jpn` (ou `off` para iniciar sem legenda).
   - **Volume padrao e tempo de inatividade:** ganho inicial (`10%` a `150%`) e tempo em segundos para o bot desconectar quando ficar ocioso ou quando todos sairem da sala de voz.
4. Clique em **Salvar**. Entre em um canal de voz, clique em **Catalogo** no card fixado no canal de texto do Watch e inicie seu filme ou serie.

![Configuracao do Balburdia Watch](screenshots/18-balburdia-watch-config.png)

---

## Ecossistema e Links Uteis

| Componente | Descricao | Link |
| :--- | :--- | :--- |
| **Balburdia Server** | Backend de sinalizacao, salas e midia | Privado |
| **Balburdia HA** | Proxy de alta disponibilidade, failover, sync e atualizador Docker/Portainer | [balburdia-HA](https://github.com/balburdia-project/balburdia-HA) |
| **Balburdia Desktop** | Instaladores nativos para Windows e Linux | [balburdia-releases](https://github.com/balburdia-project/balburdia-releases) |
| **Balburdia Mobile** | Releases do APK Android e auto-updater | [balburdia-apk-release](https://github.com/balburdia-project/balburdia-apk-release) |
| **Plugins** | Plugins oficiais e catalogo do Marketplace | [balburdia-plugins](https://github.com/balburdia-project/balburdia-plugins) |
| **Documentacao** | Guias, arquitetura e tutoriais | [balburdia-docs](https://github.com/balburdia-project/balburdia-docs) |

