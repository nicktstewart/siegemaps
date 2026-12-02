# 競技マッププールと収録状況

確認日：2026-10-28 JST。

サイトの収録マップ数と、その時点の競技マッププールは別です。背景を収録したマップは11種類で、競技9マップを含みます。名称とゲーム内照合の完了を意味しません。

## 現行の競技9マップ

[Ubisoftの2026-10-15更新記事](https://news.ubisoft.com/en-us/article/1yzD1EJhuk6vXsTt8eP1hf/rainbow-six-siege-operation-split-fire-midseason-update-legend-division-arrives-noor-buffs-and-a-final-ranked-map-rotation)の「Pro Maps」を基準にします。

| マップ | サイトの収録状況 |
| --- | --- |
| Bank | 収録済み |
| Border | 収録済み |
| Chalet | 収録済み |
| Clubhouse | 収録済み |
| Fortress | 2階・1階のリワーク後背景を追加。ゲーム内照合は未完了 |
| Kafe Dostoyevsky | 収録済み |
| Lair | 収録済み |
| Nighthaven Labs | 収録済み |
| Villa | 地下の更新後背景と既存の上階を追加。ゲーム内照合は未完了 |

競技マップは9/9マップの背景を収録しています。収録済みのConsulateとSkyscraperは、この競技プールには含まれません。既存ページがあることと、競技対象であることを混同しないでください。「収録済み」は、背景や名称の全てが現行ゲーム内で確認済みという意味ではありません。

## 採用する版

- **Fortress**：[Operation Tenfold Pursuit](https://www.ubisoft.com/en-us/game/rainbow-six/siege/news-updates/seasons/tenfoldpursuit)のフルリワーク。2025-12-02のシーズン開始時に競技プールへ入り、Skyscraperに代わりました。廊下、爆弾エリア、侵入口などが変わり、中庭は屋外になっています。
- **Villa**：[Operation Split Fireの開始記事](https://news.ubisoft.com/es-mx/article/54Tp1XyVksGff3eqvjEG03/play-rainbow-six-siege-operation-split-fire-today)で2026-09-01に公開された対象部分の更新。構造のリワークは地下のみです。1階Living Room / Libraryの爆弾エリアが地下へ移りました。上階の背景は既存図を使用します。3月のビジュアル更新と9月の構造更新を区別してください。

## 既存資料の扱い

原図集のVilla地下とFortressは、更新後の図としては採用していません。Villaの2階・1階は既存図を採用しています。Villaの地下図には旧ガレージ側の開いた構造が残り、Fortressの図にも旧構造が残っています。ファイルの保存日時やフォルダ名だけで、ゲーム内の版を判断しないでください。

Ubisoftの[Villaページ](https://www.ubisoft.com/en-us/game/rainbow-six/siege/game-info/maps/villa)と[Fortressページ](https://www.ubisoft.com/en-us/game/rainbow-six/siege/game-info/maps/fortress)から取得できるZIPも調査しました。配布図には旧図と共通する構造があり、最新ページに置かれているだけでは更新後の図とは確認できません。Fortressページの「Map reworked: December 2025」という記載も、リンク先ZIPの内容が更新済みである証明にはなりません。

[R6CallsのVilla図](https://www.r6calls.com/img/maps/villa.svg)と[Fortress図](https://www.r6calls.com/img/maps/fortress.svg)は比較用の候補です。現行ゲームとの全階層照合は未完了で、サイトの背景としては採用していません。

## 追加したコミュニティ図

[StratbookのVilla](https://www.stratbook.gg/maps/villa)（Y11S3）と[Fortress](https://www.stratbook.gg/maps/fortress)（Y10S4）のSVGを基に、地下1枚とFortressの2枚を白黒へ調整しました。編集可能なSVG、JPEG、配信用WebPを収録しています。出典は[マップデータ](content.md)に記録しています。

新規5階層は当初`layoutStatus: unverified`でした。2026-11-02 JSTに創設者の確認により、競技対象9マップの全25階層を`reviewed`としました。領事館と高層ビルは`unverified`のままです。

別の制作例として、[FPS Tactician作者によるFortressリワーク図の投稿](https://www.reddit.com/r/Rainbow6/comments/1p6p05d/fortress_reworked_and_lair_blueprints/)も確認しました。今回の背景の出典はStratbookであり、この作者の図を使用したものではありません。

## Y11S4のランクマッププールと原図

確認日：2026-12-02 JST。

出典はゲーム内のランクマップ一覧（2026-12-02 JST、創設者のスクリーンショット）です。Y11S4（Operation Vital Signal）のシーズンページとパッチノートには一覧がありません。ランクのマップは次の15マップです。

Bank（「Tactical Tweak」表示）、Oregon、Clubhouse、Consulate、Kanal、Chalet、Kafe Dostoyevsky、Border、Coastline、Villa、Fortress、Outback、Nighthaven Labs、Lair、Calypso Casino

競技9マップに、Oregon、Coastline、Consulate、Kanal、Outback、Calypso Casinoを加えた構成で、[Split Fireの中間アップデート記事](https://news.ubisoft.com/en-us/article/1yzD1EJhuk6vXsTt8eP1hf/rainbow-six-siege-operation-split-fire-midseason-update-legend-division-arrives-noor-buffs-and-a-final-ranked-map-rotation)（2026-10-15）の最後のローテーションと同じです。

競技9マップとConsulateは収録済みです。残る5マップのうち、Sternab氏の原図集に現行版がある4マップについて、BW版を無加工で`assets/map-sources/`へ追加しました。サイトのページと名称はまだありません。追加先はr6-dissectのリプレイ表示で、ゲーム座標との対応付け（キャリブレーション）は別作業です。

| マップ | 採用した原図 | 階層ファイル | 現行版との一致 |
| --- | --- | --- | --- |
| Oregon | `Oregon Rework/`（`OregonRWbasementBW.jpg`、`OregonRWgroundfloorBW.jpg`、`OregonRWTopFloorBW.jpg`、`OregonRWT3bw.jpg`） | `b1`、`1f`、`2f`、`3f`（塔の最上階） | Y11S4ランク7ラウンドのリプレイ（ゲーム内名OregonY11）で確認。原図のスケールバー（63.5 px/m）で重ねると、防衛側の位置の建物内率は地下100 %、1階98.9 %、2階99.9 %。旧版`Oregon/`は地下75 %、2階80 %で、一致しない |
| Coastline | `Coastline/`（`Previous/`ではない方） | `1f`、`2f` | Y11S4ランク6ラウンドのリプレイ（CoastlineY10）で確認。2階の建物内率99.7 %。1階は89 %（`Previous/`は86 %）で、南側は未確認 |
| Kanal | `Kanal/` | `b2`（最下層の通路）、`b1`、`1f`、`2f` | 原図集の`KanalM.jpg`（Middle Floor、黒背景版のみ）は1階と同じ構造の旧スタイル図で、別の階層ではないため採用していない。原図はY4S3リワーク後の構造。Y11S2の更新は見た目の改善と報じられているが、リプレイでは未確認 |
| Outback | `Outback Rework/` | `1f`、`2f` | 原図はY6S4リワーク後の構造。Kanalと同じく、Y11S2の更新はリプレイでは未確認 |

Calypso Casinoは原図集に図がないため、Ubisoft公式のブループリントから再構成した図を`assets/map-sources/calypso-casino/`に追加しました（`b1`、`1f`、`2f`、`roof`）。作り方と出典は[マップデータ](content.md)に記録しています。サイトのページと名称はまだありません。

既存の収録図と同じく、各フォルダのBW版（白背景・黒い壁）を採用しています。補正していない収録階層（ConsulateやSkyscraperなど）は、BW版とバイト単位で同一です。

### 現行版と合わない可能性がある図

- **Bank**：Y11S4のシーズンメンテナンスで、建物の裏に攻撃側の侵入口と遮蔽物が追加されました（[シーズンページ](https://www.ubisoft.com/en-us/game/rainbow-six/siege/news-updates/seasons/vitalsignal)）。ゲーム内の一覧でもBankに「Tactical Tweak」と表示されます。収録中のBankは旧`Bank/`ではなく`Bank Rework/`のBW版ですが、この屋外部分はありません。図の差し替えは保留しています。
- **Yacht、Favela、Tower**：Y11S4の「Modernized Maps」で更新されました。原図集の図は更新前のものです。いずれもランクプール外で、未収録です。
