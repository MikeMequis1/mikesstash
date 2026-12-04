---
{"dg-publish":true,"permalink":"/stick2-planner/plataformas-and-instalacao/","title":{"pt":"📱 Plataformas & Instalação","en":"📱 Platforms & Installation"},"dg-note-properties":{"dgShowComments":false,"title":{"pt":"📱 Plataformas & Instalação","en":"📱 Platforms & Installation"},"navOrder":4}}
---


:::lang pt

## 📦 Downloads

A release mais recente é a **[v0.10.3](https://github.com/MikeMequis1/Stick2Planner/releases/latest)**.

| Plataforma | Arquivo | Observação |
| --- | --- | --- |
| Android | `Stick2Planner-0.10.3-arm64.apk` | Recomendado para a maioria dos aparelhos |
| Android | `Stick2Planner-0.10.3-universal.apk` | Alternativa para outros aparelhos |
| Windows | `Stick2Planner-0.10.3-windows-x64.zip` | Build portátil; recomendado |
| Windows | `Stick2Planner-0.10.3-windows-x64.msix` | Não assinado; exige assinatura para instalação normal |
| Linux | — | Ainda não publicado; gerar com `scripts/build_linux.sh` |

## 🤖 Android

- Android **7.0+** (`minSdk 24`).
- Sem conta na Play Store.
- Notificações locais, pareamento por QR e sync periódico usam APIs Android.
- Em HyperOS/MIUI, se a instalação direta for bloqueada, use `adb install -r -i com.android.vending`.
- O APK de release atual usa assinatura de debug; um keystore real é necessário para distribuição fora do GitHub Releases.

## 🪟 Windows

- Windows **10/11 x64**.
- O ZIP portátil é a distribuição sem assinatura; mantenha a pasta inteira junta.
- O MSIX é opcional e não assinado por padrão.
- Requer o runtime Microsoft Visual C++ (normalmente presente no Windows 10/11).
- Atalhos: `Ctrl+1…4`, `Ctrl+Tab`, `Ctrl+N`, `Ctrl+,`, `Ctrl+Shift+S`, `Ctrl+S`, `Ctrl+Enter`, `Ctrl+←/→`, `Alt+←/→`, `Ctrl++/-`, `Ctrl+T`, `F1`.
- Dados ficam em `%APPDATA%\com.example\Stick2Planner` (nome legado mantido de propósito).

## 🐧 Linux

- Linux **x64 com GTK 3**.
- Build local:

```bash
sudo apt-get install clang cmake ninja-build pkg-config \
  libgtk-3-dev libsecret-1-dev libjsoncpp-dev liblzma-dev \
  dpkg-dev appimagetool
bash scripts/build_linux.sh
```

- Gera tar.gz, `.deb` e, quando `appimagetool` existe, AppImage.
- O token seguro exige um Secret Service em execução (GNOME Keyring, KWallet etc.).
- O AppImage ainda usa GTK/Secret Service do host.
- Dados ficam em `$XDG_DATA_HOME/com.mikemequis1.planner`.

## 🛠️ Compilar do código

```bash
flutter pub get
dart run build_runner build        # apenas após mudanças de esquema/tabelas
flutter analyze
flutter test
flutter run
```

Builds:

```bash
flutter build apk --release --split-per-abi
pwsh -File scripts/build_windows.ps1
bash scripts/build_linux.sh
```

Requisitos completos: [DEVELOPMENT.md](https://github.com/MikeMequis1/Stick2Planner/blob/main/docs/DEVELOPMENT.md).

## 🔐 Onde ficam os dados

| Plataforma | Diretório |
| --- | --- |
| Android | diretório privado de suporte do app |
| Windows | `%APPDATA%\com.example\Stick2Planner` |
| Linux | `$XDG_DATA_HOME/com.mikemequis1.planner` |

O banco é `planner.sqlite`. Os snapshots automáticos de backup ficam em `backups/` ao lado dele.

## ⚠️ Limitações por plataforma

- **Android:** notificações agendadas, QR e WorkManager são exclusivos; o trabalho periódico é best-effort.
- **Windows/Linux:** sem notificações agendadas e sem leitor de QR; pareie com o código manual.
- **Linux:** Secret Service é obrigatório para o token; o teste real de GUI ainda está pendente.
- **Windows:** Developer Mode é necessário para compilar por causa dos symlinks de plugins.

## 🔗 Relacionados

- [[Stick2Planner/⬇️ Releases\|⬇️ Releases]]
- [[Stick2Planner/🔄 Sincronização\|🔄 Sincronização]]
- [[Stick2Planner/🧪 Testes & Validação\|🧪 Testes & Validação]]

---

[[🗓️ Stick2Planner\|< Voltar]]

:::

:::lang en

## 📦 Downloads

The latest release is **[v0.10.3](https://github.com/MikeMequis1/Stick2Planner/releases/latest)**.

| Platform | File | Note |
| --- | --- | --- |
| Android | `Stick2Planner-0.10.3-arm64.apk` | Recommended for most devices |
| Android | `Stick2Planner-0.10.3-universal.apk` | Fallback for other devices |
| Windows | `Stick2Planner-0.10.3-windows-x64.zip` | Portable build; recommended |
| Windows | `Stick2Planner-0.10.3-windows-x64.msix` | Unsigned; requires signing for normal installation |
| Linux | — | Not published yet; build with `scripts/build_linux.sh` |

## 🤖 Android

- Android **7.0+** (`minSdk 24`).
- No Play Store account required.
- Local notifications, QR pairing and periodic sync use Android APIs.
- On HyperOS/MIUI, if direct installation is blocked, use `adb install -r -i com.android.vending`.
- The current release APK uses debug signing; a real keystore is required for distribution outside GitHub Releases.

## 🪟 Windows

- Windows **10/11 x64**.
- The portable ZIP is the no-signing distribution; keep the whole folder together.
- The MSIX is optional and unsigned by default.
- Requires the Microsoft Visual C++ runtime (normally present on Windows 10/11).
- Shortcuts: `Ctrl+1…4`, `Ctrl+Tab`, `Ctrl+N`, `Ctrl+,`, `Ctrl+Shift+S`, `Ctrl+S`, `Ctrl+Enter`, `Ctrl+←/→`, `Alt+←/→`, `Ctrl++/-`, `Ctrl+T`, `F1`.
- Data lives in `%APPDATA%\com.example\Stick2Planner` (legacy name intentionally kept).

## 🐧 Linux

- Linux **x64 with GTK 3**.
- Local build:

```bash
sudo apt-get install clang cmake ninja-build pkg-config \
  libgtk-3-dev libsecret-1-dev libjsoncpp-dev liblzma-dev \
  dpkg-dev appimagetool
bash scripts/build_linux.sh
```

- Produces tar.gz, `.deb` and, when `appimagetool` exists, an AppImage.
- Secure token storage requires a running Secret Service (GNOME Keyring, KWallet, etc.).
- The AppImage still uses host GTK/Secret Service libraries.
- Data lives in `$XDG_DATA_HOME/com.mikemequis1.planner`.

## 🛠️ Build from source

```bash
flutter pub get
dart run build_runner build        # only after schema/table changes
flutter analyze
flutter test
flutter run
```

Builds:

```bash
flutter build apk --release --split-per-abi
pwsh -File scripts/build_windows.ps1
bash scripts/build_linux.sh
```

Full requirements: [DEVELOPMENT.md](https://github.com/MikeMequis1/Stick2Planner/blob/main/docs/DEVELOPMENT.md).

## 🔐 Where data lives

| Platform | Directory |
| --- | --- |
| Android | app-private support directory |
| Windows | `%APPDATA%\com.example\Stick2Planner` |
| Linux | `$XDG_DATA_HOME/com.mikemequis1.planner` |

The database is `planner.sqlite`. Automatic backup snapshots live in `backups/` beside it.

## ⚠️ Platform limitations

- **Android:** scheduled notifications, QR and WorkManager are exclusive; periodic work is best effort.
- **Windows/Linux:** no scheduled notifications and no QR scanner; pair with the manual code.
- **Linux:** Secret Service is required for the token; a real GUI test is still pending.
- **Windows:** Developer Mode is required to build because of plugin symlinks.

## 🔗 Related

- [[Stick2Planner/⬇️ Releases\|⬇️ Releases]]
- [[Stick2Planner/🔄 Sincronização\|🔄 Synchronization]]
- [[Stick2Planner/🧪 Testes & Validação\|🧪 Tests & Validation]]

---

[[🗓️ Stick2Planner\|< Back]]

:::
