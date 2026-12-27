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

## Entrar com contas salvas

Na edição do GitHub a partir da 0.4.4, abra a página de login e clique na **chave ao lado da estrela** ou pressione **Ctrl + Shift + L**. Confira o endereço e escolha uma conta. O Lume preenche os campos compatíveis e você confirma a entrada. Se o site pedir o usuário e a senha em telas separadas, escolha a conta novamente na segunda tela.

O seletor mostra apenas as contas salvas para o endereço HTTPS exato, incluindo subdomínio e porta. Para importar um CSV exportado por você, use **Ctrl + Shift + P → Abrir CSV**. Apague a cópia legível depois de conferir a importação. Quem já importou as senhas pode usar o mesmo cofre.

Quando o formulário oferece uma caixa compatível, o seletor permite marcar **Manter conectado**. Cada serviço determina a duração da sessão e quando exigir outra verificação.

Nos sites compatíveis com **chaves de acesso**, siga a confirmação do dispositivo. O painel ajuda a localizar o campo ou botão do site e oferece acesso às configurações de chaves do Windows. O CSV não transfere passkeys ou sessões de outros navegadores.

## Privacidade

Os perfis do Lume ficam no computador. A edição independente consulta o GitHub e a rede de distribuição de versões para verificar atualizações. Os ícones dos favoritos visíveis são solicitados diretamente aos sites. Cookies, cache e sessões de navegação são administrados pelo WebView2. Os arquivos de preferências, favoritos e cofre do Lume usam a proteção de dados da conta do Windows.

A desinstalação da edição independente preserva o perfil local.

[Todas as versões do GitHub](https://github.com/AyrezRBLX/Lume/releases)
