# つづトレ

**自宅向けの筋トレタイマー＋習慣化アプリです！！！(Android向け)**

<p align="center">
  <img src="docs/images/home.png" width="24%" alt="ホーム画面。英字の大見出しTODAY、今日の進捗リング、種目数とセット数の大きな数字">
  <img src="docs/images/timer-work.png" width="24%" alt="運動中のタイマー。黒い背景に、ライム色で画面幅いっぱいの残り時間">
  <img src="docs/images/timer-final-seconds.png" width="24%" alt="残り3秒のタイマー。数字がオレンジレッドになり、背景が暗い赤に変わる">
  <img src="docs/images/timer-rest.png" width="24%" alt="休憩中のタイマー。シアンの残り時間と、次にやる種目の一覧">
</p>

## 概要

自宅で筋トレを続けるための、Kotlin／Jetpack Compose製のAndroidアプリです（Android 8.0以上）。登録・広告・課金・サーバーはなく、ネット接続なしで動きます。

**使用技術**：Kotlin、Jetpack Compose、Material 3、Room、DataStore、フォアグラウンドサービス、Compose Multiplatform（PCデバッグ版）

<details>
<summary>ほかの画面（開始前・メニュー・カレンダー・記録）</summary>
<p align="center">
  <img src="docs/images/timer-ready.png" width="24%" alt="セット開始前の画面。次のセットの目標回数を大きく表示">
  <img src="docs/images/menu.png" width="24%" alt="メニュー画面。種目の一覧と開始ボタン">
  <img src="docs/images/calendar.png" width="24%" alt="カレンダー画面。予定の曜日と実施済みの日">
  <img src="docs/images/history.png" width="24%" alt="記録画面。日付ごとの実績と回数の修正">
</p>
</details>

画面の画像は、PC版のテストでスマホと同じ大きさ（412×892dp）に描画したものです（実機のスクリーンショットではありません）。

## 使い方

### アプリを入れる

スマホに直接入れる場合は、スマホのブラウザで[最新のリリース](https://github.com/genin753/tsuzutore-android/releases/latest)を開き、「Assets」にあるAPKをダウンロードして開きます。「この提供元のアプリを許可」を求められたらONにして、インストールします。

ソースから入れる場合は、Android Studio（JDK 17、Android SDK 36）でこのリポジトリを開き、`app`を実行します。

コマンドで入れる場合は、スマホの開発者向けオプションで「USBデバッグ」をONにしてPCにつなぎ、リポジトリ直下で次を実行します（macOS・Linuxでは`./gradlew installRelease`）。環境変数`ANDROID_HOME`には、Android SDKの場所を設定しておきます。

```powershell
.\gradlew.bat installRelease
```

初回のビルドでは、ライブラリの取得にネット接続が必要です。署名用の鍵は、初回のビルドで自動的に作られます。
リリースのAPKと自分でビルドしたAPKは署名が違うため、互いに上書きはできません。

### トレーニングする

STEP1. ホームの「トレーニングを開始」を押し、始める種目をタップします。すぐに始まります。

STEP2. 回数制の種目は、終わったら「セット完了」を押します。時間制の種目は、カウントダウンが終わると自動で記録します。回数も残したいときだけ「＋ 回数も記録する（任意）」を使います。

STEP3. セットの間は休憩タイマーが動きます。次にやる種目は好きな順に選べます。

STEP4. 途中でやめるときは「今日はここで終了する」を押します。できた分が記録に残ります。

### そのほかの機能

- **メニュー**：種目・セット数・目標・休憩時間を編集し、並べ替えます。
- **カレンダー**：日付ごとにメニューと時刻を決めて、予定を追加します。
- **記録**：日付ごとの実績を見て、回数の入力・修正や、間違えた記録の削除ができます。
- **設定**：トレーニングする曜日、週間目標、リマインド通知、合図（効果音・振動・音声）、バックアップの書き出し・取り込みを設定します。
- **自由タイマー**：ホームの「インターバルを設定」から、運動・休憩・ラウンド数を決めて自動で進めます（初期値は20秒＋10秒×8回）。
