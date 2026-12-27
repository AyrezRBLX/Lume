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

## Privacidade

Os perfis do Lume ficam no computador. A edição independente consulta o GitHub e a rede de distribuição de versões para verificar atualizações. Os ícones dos favoritos visíveis são solicitados diretamente aos sites. Cookies, cache e sessões de navegação são administrados pelo WebView2. Os arquivos de preferências, favoritos e cofre do Lume usam a proteção de dados da conta do Windows.

A desinstalação da edição independente preserva o perfil local.

[Todas as versões do GitHub](https://github.com/AyrezRBLX/Lume/releases)
