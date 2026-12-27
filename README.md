# Lume para Windows

Um navegador em Rust criado por **Ryan Garcia**.

[Baixar o instalador do Lume para Windows x64](https://github.com/AyrezRBLX/Lume/releases/latest/download/Lume-Setup.exe) · [Todas as versões](https://github.com/AyrezRBLX/Lume/releases)

## Instalação

Use o Windows 10 ou 11 com o [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). Baixe Lume-Setup.exe, feche o Lume e execute o instalador. A instalação vale para a sua conta do Windows e adiciona o Lume ao menu Iniciar. Se usa uma versão anterior à 0.4.0, faça essa instalação uma vez. O perfil local é preservado.

O Lume está em fase experimental. O instalador ainda não tem um certificado Authenticode de editor verificado. O Windows pode mostrar um aviso. Confira a origem e o SHA-256 publicados na página da versão antes de instalar.

## Atualizações

Com o Lume aberto, a busca automática consulta este repositório a cada dois minutos. Quando uma versão mais nova está disponível, o navegador baixa o pacote em segundo plano e valida a assinatura do manifesto e a integridade do arquivo.

Clique em **Atualizar** e depois em **Reiniciar e instalar**. O Lume reabre os endereços das abas. Termine downloads e salve formulários antes de reiniciar. Use **Menu → Configurações → Atualizações** para verificar manualmente ou desativar a busca automática.

## Privacidade

Os perfis do Lume ficam no computador. As verificações consultam o GitHub e a rede de distribuição de versões. Os ícones dos favoritos visíveis são solicitados diretamente aos sites. Cookies, cache e sessões de navegação são administrados pelo WebView2. Os arquivos de preferências, favoritos e cofre do Lume usam a proteção de dados da conta do Windows.

A desinstalação pelo Windows remove o aplicativo e preserva o perfil. Este repositório distribui as versões compiladas para Windows.
