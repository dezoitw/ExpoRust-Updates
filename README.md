<div align="center">

# ExpoRust

**Música no Android e no Windows**

[Baixar APK estável](https://github.com/dezoitw/ExpoRust-Updates/releases/latest/download/ExpoRust.apk) · [Notas da versão](https://github.com/dezoitw/ExpoRust-Updates/releases/latest) · [Todas as versões](https://github.com/dezoitw/ExpoRust-Updates/releases)

</div>

## Escolha a versão

| Canal | Para quem é | Onde encontrar |
| --- | --- | --- |
| Estável · Android | Uso diário | [ExpoRust.apk](https://github.com/dezoitw/ExpoRust-Updates/releases/latest/download/ExpoRust.apk) |
| Pré-lançamentos | Quem quer testar novidades e relatar problemas | [Releases marcadas como Pre-release](https://github.com/dezoitw/ExpoRust-Updates/releases) |

Se aparecerem dois APKs na versão 0.9.3, escolha **ExpoRust.apk**. O arquivo Aeri-ExpoRust.apk é uma cópia para instalações antigas.

## Notas de desenvolvimento · 1.0.0 Preview 2

**Em testes internos no Windows e no Android.** A versão estável continua sendo a 0.9.3. Esta página traz as mudanças em avaliação. A prévia ainda não está disponível para download.

### Windows

- O Expo Link atualiza a fila quando chegam o título ou a duração de uma faixa.
- O pacote de ícones passa a incluir máscaras de transparência para os tamanhos pequenos.
- O leitor de áudio diferencia Vorbis de Opus ao verificar arquivos Ogg.

### Android

- A prévia abre a página oficial no navegador para atualizar. O ExpoRust deixa de solicitar a permissão de instalar aplicativos. O Android e o Play Protect continuam responsáveis pelas verificações do dispositivo.
- O Estúdio de som aparece na busca das configurações. O filtro de versões de estúdio evita trechos curtos e álbuns instrumentais.
- O ajuste de letras sincronizadas limita o trabalho de comparação em gravações longas.

### Playlists e acesso no Android

- Ao abrir o player principal sem sessão salva, use **Entrar com o Google**. Uma sessão válida evita repetir o login.
- Na importação do Spotify, a prévia exibe a capa fornecida pela origem e a associa à playlist criada. Se a origem não fornecer uma imagem, a playlist mantém a arte padrão.
- Em **⋮ → Editar playlist**, escolha **Trocar foto** e salve. **Restaurar original** remove a escolha manual. A foto é local e não altera sua conta do Spotify.
- Ao tocar no botão de embaralhar, escolha a ordem comum ou a **ordem aleatória inteligente**. A opção inteligente separa faixas do mesmo artista sempre que possível e mantém as músicas da seleção.
- O perfil JBL Quantum 400 foi retirado dos menus de áudio do Windows e do Android.

### Expo Link

Com as duas prévias conectadas, abra **Configurações → Expo Link** no celular. Em **Copiar ajustes de áudio do PC**, toque em **Aplicar** para copiar uma vez o crossfade e o nível de normalização compatível. O modo Alto fica no computador. A cópia preserva o equalizador do celular e os perfis dos fones.

## Atualize com segurança

1. Confira se o endereço começa com **github.com/dezoitw/ExpoRust-Updates**.
2. Compare o SHA-256 do download com o valor na página da versão correspondente. No PowerShell, execute `Get-FileHash .\ExpoRust.apk -Algorithm SHA256` na pasta do download.
3. Abra o APK e confirme a atualização pelo Android. Se aparecer um alerta do Play Protect ou um conflito de assinatura, interrompa a instalação e informe a mensagem exibida. Mantenha o Play Protect ativado.

## Expo Link · Em preparação para a versão 1.0

Para testar, use versões compatíveis em ambos os dispositivos. O controle clássico por IP usa outro protocolo.

1. Conecte o PC e o celular à mesma rede local de confiança.
2. No Windows, abra **Configurações → Conexões → Expo Link** e selecione **Mostrar código**.
3. No Android, abra **Configurações → Expo Link**, escolha o computador e digite os seis números em até dois minutos.
4. Use **Tocar em** para escolher o dispositivo de reprodução. A faixa precisa estar disponível no destino.

Se o PC não aparecer, use o endereço exibido por ele. Evite redes de convidados que isolam os dispositivos.

## Relate um problema

[Abra uma ocorrência](https://github.com/dezoitw/ExpoRust-Updates/issues/new) com a versão do aplicativo, o sistema, os passos para reproduzir o problema e o resultado esperado. Oculte dados pessoais, códigos de pareamento e endereços privados das capturas.

## Créditos

O desenvolvimento da versão 1.0 usa [Aeri para desktop](https://github.com/grapedjuice/ytm-rs) e [Aeri Mobile](https://github.com/grapedjuice/aeri-mobile). Os projetos de origem são distribuídos sob a GPLv3.