# Step 1: [Figma] Sync Notionプラグインのインストール
[こちら](https://www.figma.com/community/plugin/1116202373222780315)からプラグインをインストールしてください。

<p><img src="https://user-images.githubusercontent.com/6018455/200602986-3a67d148-7092-42e5-9fb6-ad3864b436ad.png" width="640" /></p>

---

# Step 2: リバースプロキシの作成
通常、FigmaプラグインからNotion APIにはアクセスできません。[CORSエラー](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS/Errors)に引っかかってしまうためです。  
それを回避するために、リバースプロキシを作成します。

リバースプロキシを作成する方法は色々ありますが、ここでは[Cloudflare Workers](https://workers.cloudflare.com/)を使います。  
無料プランでも1日10万リクエストが可能なので、一般的な使い方では十分です。

## Cloudflare Workersにサインアップまたはログイン
[Cloudflare Workers](https://workers.cloudflare.com/)にアクセスし、サインアップまたはログインしてください。

## サービスの作成
メニューから「Workers」を選択し、「サービスを作成」ボタンをクリックします。

<p><img src="https://user-images.githubusercontent.com/6018455/200596940-690c3f20-3bf0-4b75-a084-6bf143b02c6d.png" width="640" /></p>

サービス名に任意の名前を入力します。ここでは「sync-notion」としました。  
右下の「サービスの作成」をクリックします。

<p><img src="https://user-images.githubusercontent.com/6018455/200597990-f62b25d9-01d3-4602-a7af-adbc253ff99e.png" width="640" /></p>

サービスが作成されました。「Worker」の箇所の「クイック編集」をクリックします。

<p><img src="https://user-images.githubusercontent.com/6018455/200598636-4e6b205d-1c32-4567-9132-232844ea12f2.png" width="640" /></p>

## Workerのコードを編集する
編集画面が表示されたら、エディタの箇所に以下のコードを貼り付けます。（そのままでOKです）

```
addEventListener("fetch", event => {
  event.respondWith(handleRequest(event.request))
})

async function handleRequest(request) {
  try {
    const url = new URL(request.url);

    if (url.pathname === "/") {
      return new Response(`
        Usage:\n
          ${url.origin}/<url>
      `);
    }

    if (request.method === "OPTIONS") {
      return new Response(null, {
        status: 200,
        ok: true,
        headers: {
          "Access-Control-Allow-Origin": "*",
          "Access-Control-Allow-Methods": "GET, HEAD, POST, OPTIONS",
          "Access-Control-Allow-Headers": "Authorization, Content-Type, Notion-Version"
        }
      });
    }

    let response = await fetch(request.url.slice(url.origin.length + 1), {
      method: request.method,
      headers: request.headers,
      redirect: "follow",
      body: request.body
    });
    response = new Response(response.body, response);
    response.headers.set("Access-Control-Allow-Origin", "*");
    response.headers.set("Access-Control-Allow-Methods", "GET, HEAD, POST, OPTIONS");
    response.headers.set("Access-Control-Allow-Headers", "Origin, X-Requested-With, Accept, Authorization, Content-Type, Notion-Version");

    return response;
  } catch (e) {
    return new Response(e.stack || e, { status: 500 });
  }
}
```

## デプロイする
コードを貼り付けたら、「保存してデプロイ」をクリックします。

<p><img src="https://user-images.githubusercontent.com/6018455/200600631-6675c3e8-90ad-4c4c-a79d-2b3e9423e949.png" width="640" /></p>

これで、`https://sync-notion.your-subdomain.workers.dev/https://any-api-url`というURLでリバースプロキシが動作するようになりました。  
※「your-subdomain」の部分は、人によって変わります。

---

# Step 3: [Notion] Notionインテグレーションの作成
Notion APIを利用するために、Notionインテグレーションを作成します。

## My integrationsにアクセス
<https://www.notion.so/my-integrations>にアクセスします。

## インテグレーションの新規作成
「Create new integration」をクリックします。

<p><img src="https://user-images.githubusercontent.com/6018455/200604888-2c552cf6-3895-4998-9083-13be80791087.png" width="640" /></p>

入力フォームが表示されます。

<p><img src="https://user-images.githubusercontent.com/6018455/200606477-84227a0f-dbae-488f-9085-d292613e123c.png" width="640" /></p>

* 「Name」は任意の名前を入力してください。ここでは「sync-notion」にしました。
* 「Associated workspace」は、インテグレーションを利用したいワークスペースを選択してください。
* 「Capabilities -> Content Capabilities」は、「Read Content」だけにチェックを入れてください。
* 「Capabilities -> Comment Capabilities」は、すべてのチェックを外してください。
* 「Capabilities -> User Capabilities」は、「No user information」を選択してください。

※設定は後で変更できます

右下の「Submit」をクリックします。

<p><img src="https://user-images.githubusercontent.com/6018455/200607503-846e0f71-5a24-4df9-b5d7-c3afde2f6d41.png" width="640" /></p>

インテグレーションが作成されました。「Internal Integration Token」の値をメモしておいてください。

Notionインテグレーションのさらに詳しい内容は、こちらを確認してください。  
[Notion APIを使用したインテグレーションの作成 – Notion \(ノーション\)ヘルプセンター](https://www.notion.so/ja-jp/help/create-integrations-with-the-notion-api)

---

# Step 4: [Notion] Notionでデータベースを作成
Notionで任意のデータベースを作成します。ここでは「App Text」という名前のデータベースを作成しました。

<p><img src="https://user-images.githubusercontent.com/6018455/200608335-df0e25be-b40d-42c6-8e2f-7e7c4754c63a.png" width="640" /></p>

---

# Step 5: [Notion] データベースにインテグレーションを接続
データベース右上の「…」メニューから、「Add connections -> sync-notion（任意の名前）」をクリックし、データベースとインテグレーションを接続します。

<p><img src="https://user-images.githubusercontent.com/6018455/200609179-7828f208-c745-4d53-992a-c74701fcf272.png" width="512" /></p>

---

# Step 6: [Notion] データベースを編集
<p><img src="https://user-images.githubusercontent.com/6018455/200610407-df82c817-56db-4107-83e0-fd92aa325ce8.png" width="640" /></p>

Sync Notionプラグインでは、文言を`key`と`value`の組み合わせで管理します。JavaScriptのオブジェクト、JSONなどがイメージに近いです。  
データベースのkeyプロパティと同じ名前のテキストレイヤーをFigmaで検索し、テキストレイヤーの文字列をデータベースのvalueプロパティの内容に置き換えます。  
プロパティの種類は、タイトル、フォーミュラ、テキストに対応しています。

Figmaのテキストレイヤーは、「#signInWithApple」のように、「#\<key\>」という名前にしてください。

<p><img src="https://user-images.githubusercontent.com/6018455/200612489-e6a69fbc-b08b-471c-8c7e-0afcb52a2978.png" width="640" /></p>

## 変数を利用する
文言に変数を埋め込むことができます。

例えば「followNotification」というデータベースのアイテムが「{name}にフォローされました」というvalueを持っている場合、Figmaのテキストレイヤーの名前を「#followNotification?name=山田太郎」とすることで、テキストが「山田太郎にフォローされました」という内容に置換されます。

複数の変数にも対応しています。「date」というkeyが「{year}年{month}月{day}日」というvalueを持っている場合、Figmaのテキストレイヤーの名前を「#date?year=2022&month=11&day=9」にすることで、テキストは「2022年11月9日」になります。

URLのクエリパラメータと同じような書き方です。

---

# Step 7: [Figma] プラグインの設定
Sync Notionプラグインを開きます。

<p><img src="https://user-images.githubusercontent.com/6018455/200614094-f798fb30-eb83-4817-ae93-e085455bc23a.png" width="320" /></p>

## Notion API URL
「Notion API URL」には、先ほど作成したリバースプロキシに`https://api.notion.com`を追加した値を入力します。  
つまり、

- 作成したリバースプロキシ: `https://sync-notion.your-subdomain.workers.dev`
- 「Notion API URL」に入力するURL: `https://sync-notion.your-subdomain.workers.dev/https://api.notion.com`

になります。  

## Database ID
「Database ID」には、先ほど作成したNotionデータベースのIDを入力します。  
データベースIDは、URLの以下の「database_id」の部分です。

```
https://www.notion.so/{workspace_name}/{database_id}?v={view_id}
```

参考: [Working with databases](https://developers.notion.com/docs/working-with-databases)

## Integration Token
「Integration Token」には、先ほど作成したインテグレーションの、「Internal Integration Token」の値を入力します。

## Key Name
Notionデータベースの、keyにあたるプロパティの名前を入力します。  
先ほど作成したApp Textデータベースの場合、「key」になります。

## Value Name
Notionデータベースの、valueにあたるプロパティの名前を入力します。  
先ほど作成したApp Textデータベースの場合、「ja」もしくは「en」になります。

このように、valueプロパティを言語に合わせて複数用意しておくことで、多言語対応が簡単にできるようになります。

すべての項目を入力すると、プラグインの「Sync Notion」ボタンがクリックできるようになります。

<p><img src="https://user-images.githubusercontent.com/6018455/200617483-cd14a926-8c34-4539-9333-e9d5d034ad18.png" width="320" /></p>

---

# Step 8: [Figma] プラグインの実行
「Sync Notion」ボタンをクリックしてください。テキストレイヤーの名前、プラグインの設定が正しければ、NotionデータベースのテキストがFigmaに反映されます。

https://user-images.githubusercontent.com/6018455/200618999-a90deeca-4d91-4839-8a52-50b529e69adc.mp4

## Sync with Highlightオプション
プラグイン下部の「Sync with Highlight」にチェックを入れると、置換されたテキストがハイライトされるようになります。  

<p><img width="640" src="https://user-images.githubusercontent.com/6018455/200619605-f0b9267a-f8dc-4838-a5ae-c8107d823cbc.png"></p>

テキストレイヤーの名前が正しいkey名になっていれば青、間違っていれば赤でハイライトされます。  
大量にあるテキストレイヤーのうち、どれの名前を変更したか確認したい場合や、key名に誤字がないか確認したい場合に便利な機能です。