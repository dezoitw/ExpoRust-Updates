![ExpoRust — Música no celular e no computador](exporust.png)

## Instalar o ExpoRust

**A partir da versão 1.0.5**, o próprio aplicativo verifica as atualizações pelo Cloudflare. Para instalar pela primeira vez ou sair da edição antiga, entre no GitHub com uma conta autorizada nos repositórios privados.

<p align="center"><a href="https://github.com/dezoitw/ExpoRust-Mobile/releases/latest/download/ExpoRust.apk"><img src="docs/images/download-Android.svg" width="250" alt="Baixar para Android"></a>　<a href="https://github.com/dezoitw/ExpoRust-PC/releases/latest/download/ExpoRust.exe"><img src="docs/images/download-Windows.svg" width="250" alt="Baixar para Windows"></a></p>

[Salvar a página de instalação para abrir no navegador](https://github.com/dezoitw/ExpoRust-Updates/raw/refs/heads/main/Instalar-ExpoRust.html) · [Expo Link](#expo-link) · [Suporte](#suporte)

### Android · inclusive para quem está na 0.9.3

Abra **ExpoRust.apk** em Downloads e toque em **Atualizar**. Não desinstale a versão atual. A 0.9.3 consulta apenas as releases públicas e não anuncia a migração automaticamente.

### Windows x64

Feche o player, substitua **ExpoRust.exe** na pasta atual e abra o novo arquivo. Preserve **portable.txt** e a pasta **data**, se existirem.

> [!NOTE]
> Se o GitHub mostrar **404**, confira se a conta tem acesso à plataforma escolhida. As releases públicas abaixo são edições anteriores e não recebem o novo canal de atualização.

<details>
<summary>Histórico das edições públicas · Windows 1.0.0 e Android 0.9.3</summary>

## Escolha sua versão

| Plataforma | Disponibilidade | Acesso |
| :--- | :--- | :--- |
| **Android · 0.9.3** | Estável e pública | [Baixar ExpoRust.apk](https://github.com/dezoitw/ExpoRust-Updates/releases/latest/download/ExpoRust.apk) |
| **Windows x64 · 1.0.0** | Instalador EXE | [Baixar para PC](https://github.com/dezoitw/ExpoRust-Updates/releases/latest/download/ExpoRust-Setup-1.0.0.exe) |
| **Android · 1.0.0** | Testes internos | Apenas notas públicas |

O botão do Android entrega a versão estável do Android. Os recursos da edição 1.0.0 estão descritos a seguir para quem acompanha o desenvolvimento.

## ExpoRust 1.0.0

### Windows　·　Instalador

Abra o ExpoRust pelo menu Iniciar ou pelo atalho opcional na área de trabalho. O programa pede o login do Google quando não encontra uma sessão salva. Com o arquivo **portable.txt** ao lado do executável, as preferências ficam na pasta **data**.

- **Expo Link** atualiza a fila quando recebe títulos e durações das músicas.
- **Áudio** diferencia Vorbis e Opus em arquivos Ogg. O perfil JBL Quantum 400 foi removido.
- **Interface** usa ícones com transparência corrigida nos tamanhos pequenos.

### Android　·　Edição em testes

| Na tela | O que mudou |
| --- | --- |
| **Importar playlists** | A capa enviada pelo Spotify aparece durante a seleção e acompanha a playlist importada. Sem imagem disponível, o app usa a arte padrão. |
| **Editar playlist** | Escolha **Trocar foto** e salve. **Restaurar original** remove a escolha manual. A troca fica neste celular e preserva a imagem da conta de origem. |
| **Embaralhar** | Escolha a ordem comum ou a inteligente. A segunda espaça músicas do mesmo artista sempre que possível e preserva as faixas repetidas. |
| **Estúdio de som** | A busca encontra os controles de áudio. O filtro de versões de estúdio evita trechos curtos e álbuns instrumentais. |
| **Letras** | O ajuste palavra por palavra limita o número de comparações em gravações longas. |
| **Conta e atualizações** | A entrada do player principal usa a sessão Google. O download de atualizações abre no navegador, sem permissão do ExpoRust para instalar aplicativos. |

</details>

## Expo Link

Use as edições compatíveis do PC e do celular em uma rede local de confiança.

1. **No Windows**, abra **Configurações → Conexões → Expo Link** e clique em **Mostrar código**.
2. **No Android**, abra **Configurações → Expo Link**, escolha o computador e informe os seis números em até dois minutos.
3. Em **Tocar em**, selecione o aparelho que vai reproduzir a música. A faixa precisa estar disponível no destino.

Se o computador não aparecer, digite o endereço exibido por ele. Redes de convidados podem impedir a comunicação entre aparelhos.

<details>
<summary><strong>Como usar as configurações de áudio do computador</strong></summary>

Na página do computador conectado, toque em **Copiar ajustes de áudio do PC → Aplicar**. A cópia transfere uma vez o crossfade e os níveis compatíveis de normalização. O modo Alto fica no PC. O equalizador e os perfis dos fones continuam independentes.

</details>

<details>
<summary><strong>Como conferir o APK público antigo</strong></summary>

Na [página de versões](https://github.com/dezoitw/ExpoRust-Updates/releases), escolha **ExpoRust.apk**. Confira o SHA-256 indicado na versão correspondente.

No Windows, abra o PowerShell na pasta do download e execute `Get-FileHash .\ExpoRust.apk -Algorithm SHA256`. Se houver divergência, conflito de assinatura ou aviso do Play Protect, interrompa a instalação. Mantenha as proteções do aparelho ativadas.

</details>

## Suporte

[Relate um problema](https://github.com/dezoitw/ExpoRust-Updates/issues/new) informando o sistema, a versão do ExpoRust, o que você fez e o resultado esperado. Oculte informações pessoais, códigos de pareamento e endereços privados das capturas.
