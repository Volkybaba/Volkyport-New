**Discord:** https://discord.gg/5xEezr7ku | **Destek / Support:** [Ko-fi](https://ko-fi.com/volkytolky) · [Buy Me a Coffee](https://buymeacoffee.com/volkybaba) · [Patreon](https://patreon.com/volkytolky) · [YouTube](https://youtube.com/@Volkybaba)

# Volkyport-New

[Türkçe](#türkçe) · [English](#english) · [Español](#español) · [Português (BR)](#português-br) · [中文](#中文) · [日本語](#日本語) · [한국어](#한국어)

## Türkçe

[Volkyport](https://github.com/Volkybaba/PortMaster-GUI) için port kaynağı
(Volkyport arayüzü, PortMaster-GUI'nin bir çatallamasıdır).

Arayüz, port listesini buradaki en son sürümden alır:

    https://github.com/Volkybaba/Volkyport-New/releases/latest/download/ports.json

### Nasıl çalışır

- Her sürüm, port zip'lerini ek dosya olarak ve bir `ports.json` ek dosyası içerir.
- `ports.json` iki üst düzey anahtara sahiptir: `ports` (her port zip'i için bir kayıt,
  zip dosya adıyla anahtarlanır; `source.md5`, `source.size` ve sürüm ek dosyasını
  gösteren `source.url` içerir) ve `utils` (`gameinfo.zip`, `images.zip`).
- Port zip'leri düzdür: başlatıcı `.sh`, `port.json`, `gameinfo.xml`,
  `README.md` ve oyun klasörü zip'in kökündedir. Oyun verisi dahil değildir;
  oynatıcı, yasal olarak sahip olduğu kendi oyun dosyalarını sağlar.
- `port.json` içindeki `version`, PortMaster şema sürümüdür (şu anda 4),
  asla paket sürümü değildir.

### Port ekleme

1. Port klasöründen düz zip'i oluşturun (`~/workspace/portmaster/<port>`).
2. Zip'i yeni bir sürümün ek dosyası olarak yükleyin (etiket `YYYY-MM-DD_HHMM`).
3. Kaydını `ports.json` dosyasına ekleyin (mevcut bir kaydı kopyalayın, `md5`,
   `size`, `release_id` ve `url` alanlarını güncelleyin), `ports.json` dosyasını aynı sürüme yükleyin.
4. Port'un kapağı/ekran görüntüsü varsa, `<port>.cover.png` /
   `<port>.screenshot.png` dosyalarını `images.zip` içine ve `gameinfo.xml` dosyasını
   `gameinfo.zip` içine (`<port>/gameinfo.xml` olarak) ekleyin ve iki yardımcı dosyayı da yeniden yükleyin.

---

## English

Port source for [Volkyport](https://github.com/Volkybaba/PortMaster-GUI)
(the Volkyport GUI, a fork of PortMaster-GUI).

The GUI fetches its port list from the latest release here:

    https://github.com/Volkybaba/Volkyport-New/releases/latest/download/ports.json

### How it works

- Each release holds the port zips as assets plus a `ports.json` asset.
- `ports.json` has two top-level keys: `ports` (one entry per port zip,
  keyed by zip filename, with `source.md5`, `source.size` and `source.url`
  pointing at the release asset) and `utils` (`gameinfo.zip`, `images.zip`).
- Port zips are flat: the launcher `.sh`, `port.json`, `gameinfo.xml`,
  `README.md` and the game folder at the zip root. No game data is
  included; the player supplies their own legally owned game files.
- `port.json` `version` is the PortMaster schema version (currently 4),
  never the package version.

### Adding a port

1. Build the flat zip from the port folder (`~/workspace/portmaster/<port>`).
2. Upload the zip as an asset of a new release (tag `YYYY-MM-DD_HHMM`).
3. Add its entry to `ports.json` (copy an existing entry, update `md5`,
   `size`, `release_id` and `url`), upload `ports.json` to the same release.
4. If the port has a cover/screenshot, add `<port>.cover.png` /
   `<port>.screenshot.png` to `images.zip` and its `gameinfo.xml` to
   `gameinfo.zip` (as `<port>/gameinfo.xml`), and re-upload both utils.

---

## Español

Fuente de ports para [Volkyport](https://github.com/Volkybaba/PortMaster-GUI)
(la interfaz de Volkyport, una bifurcación de PortMaster-GUI).

La interfaz obtiene su lista de ports de la última versión publicada aquí:

    https://github.com/Volkybaba/Volkyport-New/releases/latest/download/ports.json

### Cómo funciona

- Cada versión contiene los zip de los ports como archivos adjuntos, además de un archivo `ports.json`.
- `ports.json` tiene dos claves de nivel superior: `ports` (una entrada por cada zip de port,
  con el nombre del archivo zip como clave, con `source.md5`, `source.size` y `source.url`
  apuntando al archivo adjunto de la versión) y `utils` (`gameinfo.zip`, `images.zip`).
- Los zip de los ports son planos: el lanzador `.sh`, `port.json`, `gameinfo.xml`,
  `README.md` y la carpeta del juego están en la raíz del zip. No se incluyen datos del juego;
  el jugador aporta sus propios archivos de juego adquiridos legalmente.
- El campo `version` de `port.json` es la versión del esquema de PortMaster (actualmente 4),
  nunca la versión del paquete.

### Añadir un port

1. Crea el zip plano desde la carpeta del port (`~/workspace/portmaster/<port>`).
2. Sube el zip como archivo adjunto de una nueva versión (etiqueta `YYYY-MM-DD_HHMM`).
3. Añade su entrada a `ports.json` (copia una entrada existente y actualiza `md5`,
   `size`, `release_id` y `url`), y sube `ports.json` a la misma versión.
4. Si el port tiene portada o captura de pantalla, añade `<port>.cover.png` /
   `<port>.screenshot.png` a `images.zip` y su `gameinfo.xml` a
   `gameinfo.zip` (como `<port>/gameinfo.xml`), y vuelve a subir ambas utilidades.

---

## Português (BR)

Fonte de ports para o [Volkyport](https://github.com/Volkybaba/PortMaster-GUI)
(a interface do Volkyport, um fork do PortMaster-GUI).

A interface busca sua lista de ports na versão mais recente publicada aqui:

    https://github.com/Volkybaba/Volkyport-New/releases/latest/download/ports.json

### Como funciona

- Cada versão contém os zips dos ports como anexos, além de um anexo `ports.json`.
- O `ports.json` tem duas chaves de nível superior: `ports` (uma entrada para cada zip de port,
  com o nome do arquivo zip como chave, com `source.md5`, `source.size` e `source.url`
  apontando para o anexo da versão) e `utils` (`gameinfo.zip`, `images.zip`).
- Os zips dos ports são planos: o iniciador `.sh`, `port.json`, `gameinfo.xml`,
  `README.md` e a pasta do jogo ficam na raiz do zip. Nenhum dado do jogo é incluído;
  o jogador fornece seus próprios arquivos de jogo adquiridos legalmente.
- O campo `version` do `port.json` é a versão do esquema do PortMaster (atualmente 4),
  nunca a versão do pacote.

### Adicionando um port

1. Crie o zip plano a partir da pasta do port (`~/workspace/portmaster/<port>`).
2. Envie o zip como anexo de uma nova versão (tag `YYYY-MM-DD_HHMM`).
3. Adicione sua entrada ao `ports.json` (copie uma entrada existente e atualize `md5`,
   `size`, `release_id` e `url`) e envie o `ports.json` para a mesma versão.
4. Se o port tiver capa ou captura de tela, adicione `<port>.cover.png` /
   `<port>.screenshot.png` ao `images.zip` e seu `gameinfo.xml` ao
   `gameinfo.zip` (como `<port>/gameinfo.xml`) e reenvie os dois utilitários.

---

## 中文

[Volkyport](https://github.com/Volkybaba/PortMaster-GUI) 的移植版来源
（Volkyport 界面，PortMaster-GUI 的一个分支）。

界面会从这里的最新版本获取移植版列表：

    https://github.com/Volkybaba/Volkyport-New/releases/latest/download/ports.json

### 工作方式

- 每个版本都包含作为附件的移植版 zip 文件，以及一个 `ports.json` 附件。
- `ports.json` 有两个顶层键：`ports`（每个移植版 zip 一条记录，
  以 zip 文件名为键，包含 `source.md5`、`source.size` 和指向版本附件的 `source.url`）
  和 `utils`（`gameinfo.zip`、`images.zip`）。
- 移植版 zip 是扁平结构：启动器 `.sh`、`port.json`、`gameinfo.xml`、
  `README.md` 和游戏文件夹都位于 zip 根目录。不包含游戏数据；
  玩家需提供自己合法拥有的游戏文件。
- `port.json` 中的 `version` 是 PortMaster 架构版本（目前为 4），
  绝不是软件包版本。

### 添加移植版

1. 从移植版文件夹构建扁平 zip（`~/workspace/portmaster/<port>`）。
2. 将 zip 作为新版本的附件上传（标签 `YYYY-MM-DD_HHMM`）。
3. 将其记录添加到 `ports.json`（复制一条现有记录，更新 `md5`、
   `size`、`release_id` 和 `url`），并将 `ports.json` 上传到同一版本。
4. 如果移植版有封面/截图，请将 `<port>.cover.png` /
   `<port>.screenshot.png` 添加到 `images.zip`，将其 `gameinfo.xml` 添加到
   `gameinfo.zip`（作为 `<port>/gameinfo.xml`），然后重新上传这两个工具文件。

---

## 日本語

[Volkyport](https://github.com/Volkybaba/PortMaster-GUI) のポート配布元です
（Volkyport GUI、PortMaster-GUI のフォーク）。

GUI は、ここにある最新リリースからポート一覧を取得します：

    https://github.com/Volkybaba/Volkyport-New/releases/latest/download/ports.json

### 仕組み

- 各リリースには、ポートの zip がアセットとして含まれ、さらに `ports.json` アセットが含まれます。
- `ports.json` には2つのトップレベルキーがあります：`ports`（ポート zip ごとに1件、
  zip ファイル名をキーとし、リリースアセットを指す `source.md5`、`source.size`、`source.url` を含む）と
  `utils`（`gameinfo.zip`、`images.zip`）です。
- ポート zip はフラット構造です：ランチャー `.sh`、`port.json`、`gameinfo.xml`、
  `README.md`、ゲームフォルダが zip のルートにあります。ゲームデータは含まれていません。
  プレイヤーが合法的に所有する自分のゲームファイルを用意します。
- `port.json` の `version` は PortMaster スキーマのバージョン（現在は 4）であり、
  パッケージのバージョンではありません。

### ポートの追加

1. ポートフォルダからフラットな zip を作成します（`~/workspace/portmaster/<port>`）。
2. zip を新しいリリースのアセットとしてアップロードします（タグ `YYYY-MM-DD_HHMM`）。
3. そのエントリを `ports.json` に追加し（既存のエントリをコピーして `md5`、
   `size`、`release_id`、`url` を更新）、`ports.json` を同じリリースにアップロードします。
4. ポートにカバー／スクリーンショットがある場合は、`<port>.cover.png` /
   `<port>.screenshot.png` を `images.zip` に、その `gameinfo.xml` を
   `gameinfo.zip` に（`<port>/gameinfo.xml` として）追加し、両方のユーティリティを再アップロードします。

---

## 한국어

[Volkyport](https://github.com/Volkybaba/PortMaster-GUI)의 포트 소스입니다
(Volkyport GUI, PortMaster-GUI의 포크).

GUI는 여기에 있는 최신 릴리스에서 포트 목록을 가져옵니다:

    https://github.com/Volkybaba/Volkyport-New/releases/latest/download/ports.json

### 작동 방식

- 각 릴리스에는 포트 zip이 에셋으로 포함되며, `ports.json` 에셋도 함께 포함됩니다.
- `ports.json`에는 두 개의 최상위 키가 있습니다: `ports`(포트 zip마다 하나의 항목,
  zip 파일 이름을 키로 사용하며 릴리스 에셋을 가리키는 `source.md5`, `source.size`, `source.url` 포함)와
  `utils`(`gameinfo.zip`, `images.zip`)입니다.
- 포트 zip은 평면 구조입니다: 런처 `.sh`, `port.json`, `gameinfo.xml`,
  `README.md`, 게임 폴더가 zip 루트에 있습니다. 게임 데이터는 포함되지 않으며,
  플레이어가 합법적으로 소유한 자신의 게임 파일을 제공합니다.
- `port.json`의 `version`은 PortMaster 스키마 버전(현재 4)이며,
  패키지 버전이 아닙니다.

### 포트 추가

1. 포트 폴더에서 평면 zip을 만듭니다(`~/workspace/portmaster/<port>`).
2. zip을 새 릴리스의 에셋으로 업로드합니다(태그 `YYYY-MM-DD_HHMM`).
3. 항목을 `ports.json`에 추가하고(기존 항목을 복사해 `md5`,
   `size`, `release_id`, `url`을 업데이트), `ports.json`을 같은 릴리스에 업로드합니다.
4. 포트에 커버/스크린샷이 있으면 `<port>.cover.png` /
   `<port>.screenshot.png`를 `images.zip`에, `gameinfo.xml`을
   `gameinfo.zip`에(`<port>/gameinfo.xml`로) 추가하고 두 유틸리티를 다시 업로드합니다.
