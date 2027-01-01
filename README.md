# Lume Browser para Windows

Um navegador em Rust criado por **Ryan Garcia**.

<a href="https://apps.microsoft.com/detail/9PHCHXXZHZBD?mode=direct">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://get.microsoft.com/images/pt-br%20dark.svg">
    <img src="https://get.microsoft.com/images/pt-br%20light.svg" alt="Baixar o Lume Browser na Microsoft Store" width="200">
  </picture>
</a>

O instalador da Microsoft fica disponível após a aprovação e a publicação do Lume na sua região. Se a Store não encontrar o aplicativo, use o [instalador independente para Windows x64](https://github.com/AyrezRBLX/Lume/releases/latest/download/Lume-Setup.exe).

## Instalação

Use o Windows 10 ou 11 x64 com o [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). O Lume está em fase experimental.

**Microsoft Store** — Clique no selo acima e escolha a opção de download na página da Microsoft. Execute o instalador fornecido pela Store. Essa edição recebe atualizações pela própria loja.

**GitHub** — Feche o Lume e execute o arquivo `Lume-Setup.exe`. Ele instala o navegador para a sua conta do Windows e adiciona um atalho ao menu Iniciar. Se você usa uma versão anterior à 0.4.0, faça essa instalação uma vez para ativar as atualizações pelo GitHub.

O instalador independente ainda não tem um certificado Authenticode de editor verificado. O Windows pode mostrar um aviso. Confira a origem e o SHA-256 publicados na [página da versão](https://github.com/AyrezRBLX/Lume/releases/latest) antes de instalar.

## Atualizações da edição do GitHub

Com o Lume aberto, a busca automática consulta este repositório a cada dois minutos. Quando uma versão mais nova está disponível, o navegador baixa o pacote em segundo plano e valida a assinatura do manifesto e a integridade do arquivo.

Na versão 0.4.2 e nas seguintes, um ponto na seta para cima ao lado de **Minimizar** indica que há uma atualização pronta. Passe o mouse sobre o ícone para ver a versão e clique nele para abrir **Atualizações**. Nas versões 0.4.0 e 0.4.1, clique em **Atualizar**.

Termine downloads e salve formulários antes de escolher **Reiniciar e instalar**. O Lume reabre os endereços das abas. Use **Menu → Configurações → Atualizações** para verificar manualmente ou desativar a busca automática.

## Motor experimental do Lume

Abra **Menu → Configurações → Experimental** e ative **Motor próprio do Lume**. Uma aba com o ícone de laboratório mostra a demonstração. Digite um endereço ou siga um link. Para abrir outra, use **Menu → Aba experimental** ou **Ctrl + Shift + E**. Desativar a opção fecha as abas experimentais.

Use apenas sites confiáveis e contas de teste. A partir da **0.4.17**, o motor em Rust interpreta HTML em UTF-8, parte do CSS, imagens PNG da mesma origem e gráficos SVG simples. As páginas podem adaptar cores e espaçamento ao tema e à janela.

- **JavaScript** — Em páginas HTTPS, o [Boa](https://github.com/boa-dev/boa) executa scripts simples da mesma origem em um processo temporário com limites de memória e tempo. O código pode alterar a página durante o carregamento. Eventos interativos, chamadas de rede por script e aplicações complexas ainda exigem uma aba normal.
- **Login** — Em um formulário simples compatível, clique em **Entrar neste site**, confira o domínio e preencha os campos. Os dados são enviados por POST via HTTPS para a mesma origem. Os cookies ficam na memória, separados por aba. Fechar a aba ou mudar de origem encerra a sessão local. O cofre de senhas e as contas das abas normais ficam separados.
- **Limites** — Páginas com políticas de segurança que o protótipo ainda não interpreta podem abrir sem scripts ou login. O motor não tem o isolamento completo, o bloqueador, as extensões e os downloads da navegação normal. Para contas pessoais, logins por outro provedor e sites interativos, use uma aba normal.

**Ctrl + T** continua abrindo uma aba normal com WebView2. O botão **Abrir em aba normal** carrega o endereço na sessão normal quando você escolhe essa opção.

## Sugerir e salvar senhas

Na janela normal, preencha o e-mail ou usuário antes de clicar no campo de senha. A chave na barra de endereços ou **Ctrl + Shift + L** também abre as opções.

- Para criar uma conta, escolha **Sugerir senha forte** com o campo de nova senha vazio. Confira o site e o usuário e clique em **Salvar e preencher**. O Lume gera 20 caracteres, salva o login e preenche a confirmação quando disponível. Confira se o site aceitou a senha antes de concluir o cadastro.
- Para guardar uma senha que você digitou, escolha **Salvar login** antes de enviar o formulário. Confira o site e o usuário. O Lume pede confirmação para substituir uma senha existente. **Cancelar** mantém o cofre como estava.

O recurso funciona em formulários HTTPS compatíveis na página principal, com envio POST para a mesma origem. O Lume lê o login a pedido, sem enviar o formulário. Ele protege o site, o identificador e a senha no arquivo local do cofre com [DPAPI do Windows](https://learn.microsoft.com/pt-br/windows/win32/api/dpapi/nf-dpapi-cryptprotectdata). Quem tem acesso à sua sessão desbloqueada pode usar o cofre. O site pode ler os dados preenchidos. Verifique o endereço antes de continuar.

## Google na nova aba

Na edição do GitHub a partir da **0.4.13**, a nova aba normal mostra **Gmail**, **Imagens**, a grade de aplicativos e o botão da conta no canto superior direito. Clique no círculo para gerenciar sua conta, trocar de conta ou abrir as páginas de atividade e privacidade do Google. O login acontece no próprio Google.

O botão começa com o **G**. Ao visitar o Google ou o Gmail, se a foto do perfil estiver disponível, o Lume tenta carregar uma miniatura do domínio de imagens do Google sem enviar cookies nessa solicitação. O Lume mantém essa miniatura em memória durante a sessão. A janela privativa não exibe esses atalhos.

## Ler e anotar PDFs

Use **Ctrl + O** ou **☰ → Abrir PDF** e escolha um arquivo local. No Explorador do Windows, também é possível usar **Abrir com → Lume Browser**. A instalação preserva o leitor padrão do sistema.

- Use a barra do leitor para buscar, navegar pelas páginas, ajustar o zoom ou imprimir.
- Use o marcador, a ferramenta de texto e o lápis para acrescentar anotações. Também é possível preencher formulários compatíveis.
- Use **Salvar** ou **Ctrl + S** para baixar uma cópia com as alterações. Confira a cópia antes de fechar a aba. A ferramenta de texto adiciona conteúdo sobre a página e preserva o texto original.

Para anotar um PDF da internet, baixe o arquivo e abra a cópia com **Ctrl + O**. O editor local usa [PDF.js da Mozilla](https://github.com/mozilla/pdf.js/releases/tag/v6.5.438), distribuído sob a licença Apache 2.0. O leitor funciona sem conexão e não envia o arquivo para um serviço de conversão.

## Entrar com contas salvas

Na edição do GitHub a partir da 0.4.5, clique no campo de usuário, e-mail ou senha da página de login. O Lume mostra as contas salvas junto ao campo nos formulários compatíveis. Confira o endereço e clique na conta ou use **↑** e **↓** seguidos de **Enter**. **Esc** fecha a lista. Você confirma a entrada no site. Em logins com duas telas, escolha a conta novamente na segunda.

A **chave ao lado da estrela** ou **Ctrl + Shift + L** abre as demais opções. A janela de login exibe o ícone do Lume e a origem do site no título. Ela pode devolver o resultado à página que a abriu. Alguns provedores restringem o uso do WebView2.

O seletor mostra apenas as contas salvas para o endereço HTTPS exato, incluindo subdomínio e porta. Para importar um CSV exportado por você, use **Ctrl + Shift + P → Abrir CSV**. Apague a cópia legível depois de conferir a importação. Quem já importou as senhas pode usar o mesmo cofre.

Quando o formulário oferece uma caixa compatível, o seletor permite marcar **Manter conectado**. Cada serviço determina a duração da sessão e quando exigir outra verificação.

Nos sites compatíveis com **chaves de acesso**, siga a confirmação do dispositivo. O painel ajuda a localizar o campo ou botão do site e oferece acesso às configurações de chaves do Windows. O CSV não transfere passkeys ou sessões de outros navegadores.

## Favoritos e abas

Arraste um favorito e solte na marca colorida. Para mover um item para fora da barra, segure-o sobre a seta **Mais favoritos** até a lista abrir. Aproxime o ponteiro de uma das extremidades da lista para rolar. **Esc** cancela o arraste. O Lume salva a nova ordem ao soltar.

| Gesto | Resultado |
| --- | --- |
| Clique com a rodinha ou **Ctrl + clique** em um link, favorito, atalho ou item do histórico | Abre em uma aba em segundo plano |
| Os mesmos gestos com **Shift** | Abrem e selecionam a nova aba |
| Clique com a rodinha em uma aba | Fecha a aba |
| Clique com a rodinha em **Recarregar** | Abre o endereço atual em outra aba |
| Arraste uma aba | Muda a posição da aba |
| Segure **Ctrl** ao soltar uma aba | Abre uma cópia do endereço na posição escolhida |

Clique com o botão direito num favorito da barra ou do painel para **Editar favorito** ou **Excluir favorito**. A edição permite alterar o nome e o endereço. A seta **Mais favoritos** mostra apenas os que ficaram fora da barra. Para ver a lista completa, pressione **Ctrl + B**. Você pode clicar nas abas até o limite superior da janela.

Use **Ctrl + Page Up** e **Ctrl + Page Down** para trocar de aba, **Ctrl + 9** para ir à última e **F6** ou **Ctrl + L** para editar o endereço.

## Busca, menus e abas na 0.4.10

Use **Ctrl + L** e digite parte do nome ou endereço. O Lume sugere sites do histórico e favoritos e indica quando uma aba já está aberta. A parte sugerida fica selecionada. Continue digitando para substituí-la ou use **↑**, **↓** e **Enter** para escolher. **Esc** fecha a lista. As sugestões são calculadas no computador. A frequência começa a ser contada após a atualização.

Clique no ícone de busca ou pressione **Alt + ↓** durante a digitação. Escolha um dos sete buscadores para essa consulta, filtre favoritos, histórico e abas ou procure uma ação. **Ctrl + Shift + A** pesquisa abas. A busca usa até 500 endereços locais recentes e os primeiros 4.096 registros do histórico importado. A lista inteira continua em **Ctrl + H**.

Clique no **cadeado** ou no **escudo** para ver as opções do domínio atual logo abaixo do botão escolhido. Você pode pausar a proteção do site, exibir o total de bloqueios e limpar cookies e dados desse site após confirmação. A limpeza pode encerrar sua sessão. Salve alterações antes de recarregar.

## Tela cheia, temas e inspetor

Pressione **F11** ou use o botão de tela cheia do vídeo. **Esc** sai da tela cheia e restaura a janela.

**Menu → Configurações** abre uma aba do Lume. Digite na busca para localizar uma seção. Em **Aparência**, escolha **Sistema** para acompanhar as cores do Windows ou selecione **Escuro** ou **Claro**. A cor de destaque e as animações ficam na mesma seção.

**F12** abre ou fecha o inspetor na aba atual. O padrão é à direita. Em **Menu → Inspecionar**, escolha **Esquerda**, **Direita**, **Acima**, **Abaixo** ou **Separado**. O Lume lembra sua escolha. Você também pode destacar a janela pelo botão ↗ na barra do inspetor. Se o Windows impedir a fixação, o inspetor permanece em uma janela separada.

## Downloads

Na edição do GitHub a partir da **0.4.15**, escolha a pasta e o nome em **Salvar como**. O Lume sugere a última pasta usada na janela. Se você cancelar, a transferência será descartada.

O painel abre abaixo da seta de downloads e mostra os dados recebidos e a velocidade. Quando o site informa o tamanho do arquivo, aparecem também a porcentagem e uma estimativa do tempo restante. Clique na seta ou pressione **Ctrl + J** em qualquer aba para voltar ao painel.

Use os ícones para pausar, retomar, cancelar ou localizar o arquivo no Explorador. A lixeira limpa a lista de downloads finalizados e mantém os arquivos no computador. A lista do Lume vale apenas para a janela atual.

## Contas do Gmail

Ao adicionar uma conta no Gmail, o Lume direciona a nova caixa de entrada para uma aba da janela em uso. As páginas de autenticação de terceiros podem usar uma janela auxiliar para devolver a resposta ao site. O Google pode solicitar uma nova verificação.

No Gmail, o Lume mantém o bloqueio de requisições de rede e deixa a própria página controlar o layout. Se um site aparecer incompleto, use o escudo para testar a proteção apenas naquele domínio e recarregue a página.

Na edição do GitHub a partir da **0.4.14**, o Lume agrupa atualizações da barra e gravações do histórico durante a navegação. O bloqueador continua ativo por padrão.

## Retomada de páginas de login

Ao reiniciar ou atualizar, o Lume evita reabrir páginas de login e verificação da Microsoft. O Partner Center fica fora do pré-carregamento em segundo plano. Se o Lume interromper um redirecionamento para verificação durante o pré-carregamento, selecione a aba para continuar. Os limites de envio de códigos continuam sob controle de cada serviço.

## Extensões

Em **Menu → Extensões → Adicionar extensão**, escolha o arquivo `manifest.json` de uma extensão Chromium Manifest V3 já descompactada. Confira as permissões e os sites antes de autorizar. Extensões podem ler e alterar o conteúdo das páginas permitidas. Use somente fontes confiáveis.

Mantenha a pasta original no mesmo local, sem alterar seu conteúdo. Recarregue as páginas depois de ativar, desativar ou remover uma extensão. A remoção preserva a pasta. A compatibilidade depende das APIs do [WebView2](https://learn.microsoft.com/en-us/microsoft-edge/webview2/reference/win32/icorewebview2profile7). A instalação direta pelas lojas, arquivos CRX ou XPI e os menus personalizados de extensões na barra ficam fora desta versão.

## Navegador padrão no Windows

Na edição instalada pelo GitHub a partir da 0.4.8, o Lume pergunta ao iniciar se você quer usá-lo para abrir links. Clique em **Definir como padrão** e confirme em **Definir padrão** na página do Lume Browser no Windows. Se o Windows abrir a lista de **Aplicativos padrão**, escolha **Lume Browser**. Ao voltar, o Lume verifica se ficou responsável pelos links HTTP e HTTPS. [Como o Windows confirma a escolha](https://learn.microsoft.com/en-us/windows/apps/develop/windows-integration/default-apps-platform)

**Agora não** dispensa o aviso até a próxima abertura. Em **Menu → Configurações**, você pode desativar **Perguntar ao abrir o Lume** ou usar **Navegador padrão** a qualquer momento.

Ao abrir um link externo ou um arquivo local `.htm` ou `.html` com o Lume, ele usa uma nova aba na janela em uso. Arquivos locais ficam fora do histórico e da restauração de sessão.

## Janela privativa

Na edição do GitHub a partir da **0.4.12**, use **Ctrl + Shift + N** ou **☰ → Nova janela privativa**. O indicador roxo **Privativa** aparece junto aos controles da janela. Para iniciar diretamente nesse modo, use `Lume.exe --private`.

Cada janela privativa inicia uma sessão separada no modo InPrivate do WebView2. Você pode entrar em outra conta sem sair da conta da janela normal. As abas da mesma janela compartilham cookies. Para abrir uma sessão independente, crie outra janela privativa.

O Lume não grava o histórico ou a restauração dessas abas. Favoritos e ajustes feitos na janela privativa valem até ela ser fechada. O cofre de senhas, a importação de dados e as extensões ficam disponíveis na janela normal. A proteção contra anúncios vem ativada.

Arquivos baixados ficam no computador. Os sites ainda podem ver seu endereço IP e identificar você se entrar em uma conta. A pasta temporária é removida no encerramento normal. Uma falha abrupta pode deixar arquivos temporários no disco.

## Proteção contra anúncios e rastreadores

Na edição do GitHub a partir da 0.4.7, o **escudo** na barra de endereço mostra quantas requisições o Lume bloqueou na página atual. A proteção vem ativada e é gratuita. Se uma página não funcionar, desative **Proteger este site** e clique em **Recarregar site**. A exceção vale para o domínio exibido e fica salva no perfil. Salve suas edições antes de recarregar.

O Lume filtra pedidos das páginas, aplica regras visuais compatíveis e bloqueia chamadas a alguns serviços de consulta de IP feitas por outros sites. Os contadores medem pedidos de rede, não elementos ocultos. O site visitado e os serviços permitidos ainda podem ver o IP da conexão. Alguns anúncios, inclusive os incorporados ao próprio vídeo, podem continuar aparecendo.

Na **0.4.11**, o Lume filtra anúncios nos dados que o player do YouTube recebe ao abrir um vídeo ou trocar de vídeo na mesma aba. Se aparecer um anúncio, o Lume tenta usar **Pular anúncio** assim que o botão estiver disponível. Quando identifica um clipe publicitário curto e separado, pode avançá-lo até o fim. O contador do escudo continua mostrando apenas pedidos de rede bloqueados.

Os filtros funcionam localmente e são atualizados com novas versões do navegador. O Lume usa [adblock-rust](https://github.com/brave/adblock-rust) e compila [EasyList e EasyPrivacy](https://easylist.to/) de The EasyList authors, sob [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). O instalador inclui as listas de origem e os avisos na pasta `Filtros`.

## Abas e memória

Em **Menu → Desempenho**, escolha o modo e ajuste **Pré-carregar abas ao restaurar**. O Lume abre primeiro a aba selecionada e prepara abas vizinhas uma por vez, se houver RAM disponível. A pré-carga faz conexões com esses sites, pode usar mais memória e dados e pode ser desativada. Os links que você abre com a rodinha começam a carregar em segundo plano em todos os modos.

| Modo | Abas em segundo plano | Pré-carga ao restaurar |
| --- | --- | --- |
| Normal | Mantém as páginas carregadas | Até 4 abas |
| Eco (padrão) | Suspende após 5 minutos sem descartar a página | Até 2 abas |
| Ultra | Suspende após 1 minuto e pode descarregar após 15 minutos | 1 aba |

Se você alterna entre páginas com formulários, prefira Eco ou Normal. O modo Ultra e o botão **Liberar agora** podem descartar edições não salvas.

## Privacidade

Os perfis do Lume ficam no computador. A edição independente consulta o GitHub e a rede de distribuição de versões para verificar atualizações. Os ícones dos favoritos visíveis são solicitados diretamente aos sites. Cookies, cache e sessões de navegação são administrados pelo WebView2. Os arquivos de preferências, favoritos e cofre do Lume usam a proteção de dados da conta do Windows.

A desinstalação da edição independente preserva o perfil local.

[Todas as versões do GitHub](https://github.com/AyrezRBLX/Lume/releases)
