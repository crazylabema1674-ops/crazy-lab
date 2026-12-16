# ウエディングランナー 公開手順（Netlify）

最終更新: 2026-12-12

LINEグループに送るURLを作るための手順です。**パソコン（Windows / Mac どちらでも）での作業をおすすめします**（スマホだとファイルのドラッグ＆ドロップが難しいため）。費用は0円です。

公開は2回に分けて行います。

| 回 | やること | 理由 |
|---|---|---|
| 1回目 | ゲームを置いて、URLを決める | URLは置いてみるまで決まらない |
| 2回目 | URL入りの最終版に差し替える | LINEでサムネイル画像を出すには、画像の場所をURLで書いておく必要がある |

---

## 準備: ファイルを受け取る

1. Claude から送られた **`wedding-runner.zip`** をパソコンに保存する。
2. zip を **展開（解凍）** する。
   - Windows: 右クリック →「すべて展開」
   - Mac: ダブルクリック
3. `wedding-runner` というフォルダができ、中に `index.html` と `og.png` の2つが入っていることを確認する。

## 手順1: Netlify のアカウントを作る

1. ブラウザで **https://app.netlify.com/signup** を開く。
2. 「Sign up with Google」（Googleアカウント）か「Sign up with email」（メールアドレス）を選ぶ。
3. いくつか質問（使い道など）が出たら、適当に選んで進めてOK（「Personal」「趣味」など）。
4. 無料プラン（Free / Starter）のままで大丈夫。クレジットカードは不要。

## 手順2: ゲームを置く（1回目）

1. ログインしたまま **https://app.netlify.com/drop** を開く。
2. 「Drag and drop your project folder here（フォルダをここにドラッグ）」と書かれた枠に、**`wedding-runner` フォルダごと**ドラッグ＆ドロップする。
   - zip のままではなく、**展開したフォルダ**を入れる。
3. 数秒〜数十秒で完了し、`https://（ランダムな英単語）.netlify.app` のようなURLが表示される。
4. そのURLを開いて、ゲームが動くことを確認する。

> 2026-12-16 確認（Manage画面）: 「Name and address」で名前を変更。**「Who can see it」が初期設定で「Private · only you」（自分しか見られない）になっているので、誰でも見られる設定（Public / Anyone）に変える必要がある**。変えないと友達がURLを開けない。
>
> 2026-12-16 確認: 置いた直後は「Agent」タブ（AIに頼んでサイトを作り変える画面）が開く。上部に「● Live」、「Dropped files … Online」と出ていれば公開成功。下の入力欄（Ask an agent…）と「Upgrade」は使わなくてよい。名前の変更や管理は「Manage」タブから。

## 手順3: URLを分かりやすい名前に変える

ランダムな名前のままだと怪しく見えるので、名前を変えます。

1. Netlify の画面で、今作ったプロジェクト（サイト）を開く。
2. 「Project configuration（または Site configuration）」→「General」→「Project details（Site details）」の **「Change project name（Change site name）」** を押す。
3. 名前を入れて保存する。英小文字・数字・ハイフンだけ使える。
   - 例: `wedding-runner-yocchan` → URLは `https://wedding-runner-yocchan.netlify.app`
   - 他の人が使っている名前は使えない。その場合は数字を足すなど少し変える。
4. **新しいURLを Claude に伝える。**

## 手順4: 最終版に差し替える（2回目）

1. Claude から、URL入りの新しい `wedding-runner.zip` を受け取り、手順「準備」と同じように展開する。
2. Netlify で同じプロジェクトを開き、「**Deploys**」タブを開く。
3. 画面下の方にある「Need to update your project? Drag and drop your project folder here」という枠に、新しい `wedding-runner` フォルダをドラッグ＆ドロップする。
   - ⚠️ 手順2の `app.netlify.com/drop` に入れ直すと **別のURLのサイトが新しくできてしまう** ので、必ず「Deploys」タブから入れる。
4. URLを開いて、最新版になっていることを確認する。

## 手順5: 送る前の確認

1. **自分ひとりのトーク**（「Keepメモ」や、自分だけのグループ）にURLを貼る。
   - タイトル「ウエディングランナー 〜よっちゃんの結婚式へ〜」とサムネイル画像が出るか確認。
2. LINEの中でURLをタップして開き、次を確認する。
   - iPhone と Android の両方で確認できると安心（家族のスマホなどで）。
   - タップでジャンプできるか／音が鳴るか（iPhoneはマナーモードだと音が出ないことがある）／縦持ちで崩れないか
   - いのたにでの連打、ゴールのバス、式場の場面、結果画面
   - 結果画面の「LINEで結果を送る」で、トーク選択画面が開くか
3. 問題があれば Claude に伝えて直す（直したら手順4で差し替え）。

## 手順6: グループに送る

送る文の例:

> 19日の結婚式に向けて、ゲーム作ってみました🏃‍♂️💨
> 深夜の浜松から、9:45の式場行きバスに間に合うか！？
> 結果をここに貼って勝負しよう！
> https://（あなたのURL）.netlify.app

---

## 注意

- このURLを知っている人は誰でも遊べる（検索エンジンには載らない設定にしてある）。よっちゃんの呼び名と式場の名前が入っているので、グループ外に広めないようにお願いしておくと安心。
- LINEは一度読み込んだサムネイルを覚えていることがある。サムネイルを変えた後に古い画像が出るときは、時間をおくか、URLの最後に `?v=2` を付けて送ると新しく読み込まれる。
- 結婚式が終わってしばらくしたら、Netlifyでプロジェクトを削除すれば公開を止められる（「Project configuration」→「General」→ 一番下の「Delete project」）。

## 進捗（2026-12-16）

- 1回目の公開済み。プロジェクト名を変更し、公開URLは **https://wedding-runner-yocchan.netlify.app/**。
- 最終版（og:image・og:url・共有URLをこのURLで設定）を `release/wedding-runner.zip` として作成。
- 差し替え方法（新しいNetlify画面）: 「Deploys」タブは無く、「Agent」タブの「Versions」や画面上部の「↑」ボタンから新しい版を置く形と思われる。**`app.netlify.com/drop` には置かない**（別URLのサイトができる）。

## 差し替え方法の結論（2026-12-16）

新しいNetlify画面の「Versions」の入力欄はAIエージェント（Codex）へのチャット欄で、フォルダを置くと「フォルダは不可、ファイルかzipを」と表示される。ここにzipを入れるとAIの作業として扱われるおそれがあるため**使わない**。

代わりに、確実に動いた「Drop」で作り直す:
1. 古いプロジェクト（wedding-runner-yocchan）を削除する（Manage → 一番下の Delete project）。これで名前が空く。
2. `app.netlify.com/drop` に最終版の `wedding-runner` フォルダを置く。
3. Manage → Who can see it を誰でも見られる設定に。
4. Manage → Name and address で名前を `wedding-runner-yocchan` に戻す。
5. LINEのKeepメモでサムネイルが出るか確認。

## 公開完了（2026-12-16）

最終版を作り直し方式で公開し、https://wedding-runner-yocchan.netlify.app/ で完成。
