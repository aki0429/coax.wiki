# WindowsでtorneをUSB接続し、TVTestで視聴する手順

## 配布停止のお知らせ（2026-11-07）

`torne_multi_tuner_Windows_amd64.zip` 内の `coax.exe` がMicrosoft Defenderで `Trojan:Win32/Wacatac.C!ml` として検出された報告を受け、該当Releaseを非公開にしました。原因と安全性は調査中です。以下に残っている同Releaseへのリンクは、現在のダウンロード案内ではありません。取得済みファイルは実行・復元・除外登録せず、Defenderの隔離・削除に従ってください。実行済みの場合は該当プログラムを終了し、Defenderを更新してフルスキャンしてください。


対象：Sony **CECH-ZD1 J**、64bit版Windows、64bit版TVTest。最終更新：**2026-11-07**。

配布済みバイナリを使うため、ソースコードのビルドは不要です。このページでは、USB接続、WinUSBドライバーの導入、受信ソフトの配置、チャンネル登録、問題の切り分けを順番に説明します。

> **先に接続方法を確認してください。** この手順は、torneを視聴するWindowsパソコンへ直接USB接続する場合のものです。torneをLinuxサーバーへ接続し、Mirakurun経由で見る場合は、そのサーバーへ接続するBonDriverを使います。Windows側でこのUSB用ドライバーを入れても、サーバー側のUSB機器を直接操作できるようにはなりません。

独立したGitHub上のWindows環境で同じソースとGo 1.26.2から再ビルドし、配布したcoax.exe/coaxd.exeのSHA-256が両方一致することは[確認済みです](https://github.com/aki0429/coax/actions/runs/42367492005)。ただし、これはソースと配布物の一致の確認であり、検出が誤検知であるという判定ではありません。検出原因は未確定で、配布停止を継続しています。

## 1. 必要なもの

| 必要なもの | 確認する点 |
| --- | --- |
| Sony torne CECH-ZD1 J | nasneなど別製品は、この手順の対象外です。 |
| Windowsパソコン | このページのBonDriver修正版はx64用です。32bit版TVTestでは読み込めません。Windows on ARM向けのこの修正DLLも提供していません。 |
| USBケーブル | 端子形状が合い、データ通信できるもの。ランプの点灯だけではUSB通信できていることは確認できません。 |
| 地デジのアンテナ線 | torneのアンテナ入力へ接続します。 |
| 64bit版TVTest | このReleaseには含まれません。既存の動作する環境があれば、それを使えます。 |
| B-CASカードとカードを利用する視聴環境 | 受信データの取得と放送の復号は別の処理です。詳しくは「6. B-CASと復号」を確認してください。 |
| Windowsの管理者権限 | WinUSBドライバーの導入時に使います。 |

TVTestのソースや説明は[TVTestの開発元](https://github.com/DBCTRADO/TVTest)を参照してください。開発元のTVTest本体だけではCAS処理は実装されていません。初めて環境を作る場合、以下の受信ソフトの配置だけで通常の放送が表示できるとは限りません。

## 2. ダウンロードするファイル

[複数台対応Windowsセット](https://github.com/aki0429/coax/releases/tag/windows-multi-tuner-v0.1.2)から、[torne_multi_tuner_Windows_amd64.zip](https://github.com/aki0429/coax/releases/download/windows-multi-tuner-v0.1.2/torne_multi_tuner_Windows_amd64.zip)をダウンロードします。

この1つのZIPに、受信サービスの`coaxd.exe`、確認用`coax.exe`、`BonDriver_coax.dll`、INIひな形、WinUSB導入用ファイル、更新手順と検証結果をまとめています。右クリックして「すべて展開」してください。ZIP内から直接実行しないでください。

**2台目が使えない問題の対策には、coaxd.exeも更新してください。** 前回の`bondriver-v0.1.2`単体ZIPには、USB機器識別修正済みのcoaxdが入っていませんでした。既存のINI・チャンネル設定は保持します。

「Source code (zip)」は開発用ソースであり、実行ファイル入りZIPとは異なります。

### 2つのTVTestで複数台を同時利用する場合

- 両方のTVTestが、同じ更新済みcoaxdへ接続するようにします。別フォルダーの古いcoaxdが先に起動していると、DLLを更新しても受信サービスの修正が使われません。
- 個別の1台だけへ固定せず、下のINI例の`cech-zd1j:*`で複数台から選ぶ設定にします。
- 録画・受信中でないときに両方のTVTestと利用中のcoaxdを終了し、実際に使うcoaxd.exe・DLLを更新してから起動し直します。
- 実DLLを使った2プロセス同時利用の模擬試験には成功しています。実機複数台でのRF受信・長時間録画試験は未実施です。[詳細な設定と検証範囲](https://github.com/aki0429/coax/blob/windows-multi-tuner-v0.1.2/docs/boards/cech-zd1j-two-tvtests.md)も確認してください。

### 2026-10-30のINI同梱漏れの訂正

初回公開のBonDriver ZIPには、INIのひな形と初回設定の説明が不足していました。ご不便をおかけし、申し訳ありません。2026-10-30にINIと配置手順を追加しました。**DLL本体は変更していません。**

- 以前のZIPにINIがなければ、ZIPを再取得するか、[INI単体](https://github.com/aki0429/coax/releases/download/v0.1.1/BonDriver_coax.ini)をダウンロードしてください。
- すでに動作しているINIがある場合は、ひな形で上書きせず、既存設定を使ってください。
- 更新後のZIPには、更新後の`.zip.sha256`を使ってください。

### 必要に応じてチェックサムを確認する

PowerShellでは、ダウンロードしたZIPのある場所で次を実行できます。

```powershell
Get-FileHash .\torne_multi_tuner_Windows_amd64.zip -Algorithm SHA256
```

表示されたハッシュを、Releaseにある同名の`.zip.sha256`と比較します。展開後の各ファイルは、同梱の`SHA256SUMS.txt`にも記録しています。

## 3. USBとアンテナを接続する

1. torneのアンテナ**入力**端子へ、地デジ用のアンテナ線をつなぎます。
2. USBケーブルでtorneとWindowsパソコンをつなぎます。
3. 初回は、USBハブを介さずパソコン本体のUSB端子へ直接つなぐと、問題を切り分けやすくなります。
4. デバイスマネージャーを開き、接続・取り外しで機器一覧が変化することを確認します。

torneのUSB識別子は **`VID_054C&PID_04B2`** です。表示名は導入済みドライバーによって変わる場合があります。必要ならデバイスの「プロパティ → 詳細 → ハードウェアID」で確認してください。

**ランプは点くのに一覧へ現れない場合**は、ドライバー設定へ進む前に、ケーブルの両端、別のデータ通信可能なケーブル、パソコン本体の別USB端子を確認します。USBの機器認識自体が起きていない状態は、INIを書き換えても解決しません。

## 4. torneにWinUSBを割り当てる

1. TVTestと、起動している`coaxd.exe`を終了します。
2. 展開した`torne_multi_tuner_Windows_amd64`の **`driver\windows`** を開きます。
3. **`cech-zd1j-winusb.inf`を`install-winusb.bat`へドラッグ＆ドロップ**します。
4. スクリプトが管理者権限を要求するので、Windowsの確認画面で内容を確認して許可します。
5. 導入結果を確認します。再起動が必要と表示された場合は、Windowsを再起動します。
6. 完了後、torneのUSBを一度外し、挿し直します。

```text
driver\windows\
  cech-zd1j-winusb.inf  ── このファイルを下のBATへドラッグ
  install-winusb.bat
  uninstall-winusb.bat
```

**BATを単独でダブルクリックすると、同じフォルダー内の対応INFすべてが対象になります。torneだけを設定する場合は、必ずtorne用INFを指定してください。**

このスクリプトはWindows標準のWinUSBを利用するためのパッケージを登録します。その際、署名用の自己署名証明書を作成し、Windowsの証明書ストアへ登録する処理も行います。詳細は[導入スクリプトのソース](https://github.com/aki0429/coax/blob/v0.1.1/driver/windows/install-winusb.bat)で確認できます。

導入済みで受信できている場合、coaxやBonDriverの更新のたびにWinUSBを入れ直す必要は通常ありません。

## 5. TVTestのフォルダーへ配置する

説明では、TVTestを`C:\TVTest`へ置いた例を使います。実際の場所は任意ですが、一般ユーザーで設定を保存できるフォルダーを選んでください。

### 基本の配置

```text
C:\TVTest\
  TVTest.exe                 ← 別途用意した64bit版TVTest
  BonDriver_coax.dll         ← 今回の更新セットから
  BonDriver_coax.ini         ← 今回の更新セットから
  coaxd.exe                  ← 今回の更新セットから
```

この例では、4ファイルを同じフォルダーに置きます。`coaxd.exe`が同じ場所にあれば、必要時にBonDriverが自動で起動します。torne用の別途ファームウェアファイルは不要です。

`coax.exe`は、TVTestで通常視聴するだけなら同じフォルダーへコピーする必要はありません。確認用の`coax.exe`は、展開先に残しておくと便利です。

### INIの名前と内容

拡張子を含めて **`BonDriver_coax.ini`** にします。Windowsで拡張子を隠している場合、誤って`BonDriver_coax.ini.txt`にしないよう確認してください。

同梱のひな形の主要部分は次のとおりです。

```ini
[coax]
Host =
StartDaemon = yes
Tuner = cech-zd1j:*

[Tuners]
terrestrial = ISDBT, cech-zd1j:*, bands=UHF

[Spaces]
0 = 地デジ, terrestrial
```

| 設定 | 意味 |
| --- | --- |
| `Host =` | 空欄で既定のローカル接続先を使います。この手順ではIPアドレスや個人のフォルダーパスを書く必要はありません。 |
| `StartDaemon = yes` | 必要時に受信サービスを自動起動します。 |
| `cech-zd1j:*` | 接続されているSony CECH-ZD1 Jを選ぶ指定です。 |
| `bands=UHF` | 地デジのUHF帯を対象にします。 |
| `地デジ` | TVTestに表示するチューニング空間の名前です。 |

ひな形には地域ごとの放送局一覧は入っていません。次のチャンネルスキャンで登録します。DLLを別名へ変更する場合は、INIも同じファイル名部分へ変更してください。

BonDriverをサブフォルダーへ配置する既存環境では、TVTestのBonDriverフォルダー設定も確認してください。初回は、上の基本配置にそろえると確認しやすくなります。

## 6. B-CASと復号を準備する

**WinUSB、coaxd、BonDriverの導入は「放送データを受信する部分」です。通常の放送を映像・音声として表示するには、別途、カードを利用するCAS処理と映像・音声デコーダーが必要です。**

このフォークのReleaseには、次のものは含みません。

- TVTest本体
- B-CASカードや復号鍵
- TVTest側のCAS処理プラグイン・モジュール一式
- カード用の`winscard.dll`

すでに他のチューナーで視聴できるTVTest環境がある場合は、そのカードリーダーとCAS処理の設定を引き継ぎます。TVTest、プラグイン、DLLは64bitでそろえてください。

### torne内蔵のカードスロットを利用する場合

[上流BonDriver_coax](https://github.com/Till0196/BonDriver_coax)は、coax経由の内蔵カードリーダーをTVTestから利用するための`winscard.dll`も提供しています。カードを利用する方法と対応する配布物は、[上流の説明](https://github.com/Till0196/BonDriver_coax#入れ方tvtest)と[上流Release](https://github.com/Till0196/BonDriver_coax/releases)を確認してください。

このカード用DLLを利用する場合は64bit用を選び、TVTest.exeの隣へ置きます。すでに同名ファイルを使用している環境では、役割を確認し、バックアップしてから変更してください。**WindowsのシステムフォルダーにあるDLLを置き換える手順ではありません。**

カードを読めることと、TVTestでCAS処理を行えることは別です。使用するCAS処理プラグイン・モジュール側でも、カードが認識されていることを確認します。

### 外付けカードリーダーを利用する場合

既存の外付けカードリーダーをそのまま使えます。その場合、torne内蔵スロットを使うためだけにcoax版`winscard.dll`を追加する必要はありません。

## 7. チャンネルを登録する

### coaxプラグインを追加していない場合

1. TVTestを起動します。
2. 右クリックメニューの「チューナー」から **`BonDriver_coax`** を選びます。
3. 「設定 → チャンネルスキャン」を開きます。
4. 対象チューニング空間に **「地デジ」** を選びます。
5. アンテナ線が接続されていることを確認し、スキャンを開始します。
6. 完了まで待ち、受信した放送局が一覧に出たら設定を保存します。
7. 受信できる放送局を選び、映像と音声を確認します。

### coaxプラグインを利用する場合

[上流BonDriver_coax](https://github.com/Till0196/BonDriver_coax)の`coax_plugin.dll`を`coax.tvtp`に名前変更し、TVTestの`Plugins`フォルダーへ置く方法です。このフォークの再接続修正版ZIPにはプラグインは含まれていません。

1. TVTestの「プラグイン」メニューで「coax」を開きます。
2. 「経路と空間の設定」でSonyの地デジ受信用の経路と空間を設定します。
3. coaxプラグイン側でチャンネルスキャンします。
4. その後に、TVTest本体の「設定 → チャンネルスキャン」を実行します。

coax側の受信経路・チャンネル定義と、TVTest側の視聴チャンネル一覧は別の設定です。プラグインのスキャンだけで、TVTest側の登録がすべて終わるわけではありません。

## 8. 動作確認の目安

1. 地元の強い地デジ局を1局選び、映像と音声が出ることを確認します。
2. 別の局へ数回切り替え、元の局へ戻せることを確認します。
3. 数分間そのまま再生し、映像停止やエラー数の増加がないか見ます。
4. TVTestを正常終了し、もう一度起動して設定が残っていることを確認します。

TVTestの`D / E / S`表示は切り分けの参考になります。`D`はドロップ、`E`はエラー、`S`はスクランブルの残りを確認する目安です。チャンネルを切り替えた直後だけで判断せず、再生が落ち着いてから数値が増え続けるかを確認してください。

受信ビットレートが出ているのに`S`が増え続けて映らない場合は、カード認識やCAS処理の設定も確認します。USB認識や選局の失敗とは分けて調べてください。

## 9. 映らない・不安定な場合

| 症状 | 確認する順番 |
| --- | --- |
| ランプは点くがUSB機器として出ない | ケーブルの両端 → データ通信できる別ケーブル → パソコン本体の別USB端子 → ハブを外して直結。 |
| USB機器は出るがcoaxから見えない | `VID_054C&PID_04B2`か → torne用WinUSBを導入したか → 挿し直したか。 |
| BonDriverを読み込めない | 64bit版TVTestと64bit DLLの組み合わせか → TVTestが実際に参照する場所へ置いたか。 |
| 受信サービスに接続できない | `coaxd.exe`の配置 → INIの`Host`や`StartDaemon` → 古いcoaxdが別の場所で動いていないか。 |
| チャンネルが1つも見つからない | アンテナ入力へ接続したか → 「地デジ」をスキャンしたか → 実際の電波・ケーブルの状態。 |
| 局名やビットレートは出るが映像が黒い | B-CASカード・カードリーダー認識 → CAS処理 → 映像デコーダーとレンダラー。 |
| USBを挿し直すと映らなくなる | USBの再認識 → 修正版coaxdとBonDriverの配置 → チャンネルの選び直し。自動復帰は、USB機器自体が認識されない問題までは直せません。 |
| ハブ経由で途切れる | 直結時と比較し、ケーブル、ハブの給電、同じハブ上の他機器の影響を切り分けます。 |
| 一部の地域局だけ映らない | まず強い地元局と比較します。同梱INIに他地域の局名を書き足すだけで受信可能になるわけではありません。 |
| PCの再生が重い | GPU動画支援の有効化を確認し、使わないデータ放送ブラウザなどのプラグインとPC全体の負荷を確認します。 |

### 確認用コマンド

TVTestを終了し、coax本体ZIPを展開したフォルダーでPowerShellを開くと、次を実行できます。

```powershell
.\coax.exe version
.\coax.exe list --json
```

`cech-zd1j`やSonyの説明が出るかを確認します。機器一覧へ出ることはUSB検出の確認であり、そのチャンネルの電波が受信できたことまでは意味しません。

## 10. 更新・戻し方

### 既存環境を更新する

1. TVTestを正常終了し、使用している`coaxd.exe`も終了します。
2. `BonDriver_coax.dll`、`BonDriver_coax.ini`、TVTestの設定をバックアップします。
3. 実際に読み込む場所の`coaxd.exe`と`BonDriver_coax.dll`を更新します。
4. **既存のINIとチャンネル設定は残します。**
5. TVTestを起動し、受信とチャンネル切替を確認します。

別フォルダーに古いDLLやEXEが残っていると、更新したつもりでも古いものを使う場合があります。エクスプローラーでコピーした場所だけでなく、TVTest側のBonDriver設定も確認してください。

### 変更前へ戻す

TVTestとcoaxdを終了し、バックアップしたDLL・EXE・INIを元の場所へ戻します。WinUSB自体を外す場合は、`cech-zd1j-winusb.inf`を同梱の`uninstall-winusb.bat`へドラッグします。別の用途へ戻す際は、必要なドライバーの再導入も確認してください。

## 対応範囲と検証の限界

- CECH-ZD1 Jの受信方式はISDB-Tです。メーカー仕様上CATVはパススルーのみで、ISDB-CのトランスモジュレーションやBS/CSには対応しません。[公式説明書](https://www.playstation.com/content/dam/global_pdc/en/corporate/support/manuals/ps3-docs/JA_CECH-ZD1J_WEB.pdf)
- 同梱のINIは地デジUHF向けです。CATV周波数変換パススルー用の設定を含むものではありません。
- v0.1.1では一部チャンネルの選局待機と再探索を改善し、追加のBonDriverでは受信サービス停止後の復帰処理を修正しています。
- 受信できる局は地域・アンテナ・信号状態によって変わります。Releaseの実測一覧は、すべての環境での受信や長時間安定動作を保証するものではありません。
- このWikiのWindows USB直結手順は、Mirakurun用BonDriverの構築手順とは別です。

詳しい変更内容と確認範囲は、[Releaseの説明](https://github.com/aki0429/coax/releases/tag/v0.1.1)、[受信安定化の記録](https://github.com/aki0429/coax/blob/v0.1.1/docs/boards/cech-zd1j-stability.md)、[再接続修正の記録](https://github.com/aki0429/coax/blob/v0.1.1/docs/boards/cech-zd1j-reconnect.md)を参照してください。
