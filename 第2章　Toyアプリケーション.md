# やること
- Railsの機能紹介のためのアプリ作成
- scaffoldジェネレータを使う

#### アプリURL
https://s-rails-toy-app.herokuapp.com/

## アプリケーションの計画
アプリケーション自体を作成するための準備。

- toy_appの作成　：　```rails _5.0.0.1_ new toy_app```
- Gemfileの変更し、インストール　：　```bundle install --without production```
- helloアクションを追加し、herokuにデプロイ  
（`git push heroku hogehoge:master`でブランチからデプロイできる）

### ユーザーのモデル設計
- Users　：　テーブル
- id,name,email　：　テーブルのカラム

![Users](https://github.com/shizunaito/rails-tutorial/wiki/images/Userstable.png)

### マイクロポストのモデル設計
user_id　：　マイクロポストとユーザーを関連づける役割

![Microposts](https://github.com/shizunaito/rails-tutorial/wiki/images/Micropost-table.png)

## Usersリソース
Usersリソースをscaffoldで作成。

- scaffoldで生成 ```rails generate scaffold リソース名（単数） モデル属性```  
今回は ```User name:string email:string```
- データベースをマイグレート ```rails db:migrate```

### ユーザーページを探索
Userの表示、作成、編集、削除を確認。

作られたページの一覧
![UsersUrl](https://github.com/shizunaito/rails-tutorial/wiki/images/users-url.png)

#### 演習
1. bodyの初めのpタグにあったがリロードでなくなった
2. 名前だけで作成可能
3. 間違ったメールアドレス(@aaa.com)で作成可能
4. ```User was successfully destroyed.```

### MVCの挙動
**/users にあるindexページをブラウザで開く**
![MVCex](https://github.com/shizunaito/rails-tutorial/wiki/images/MVCex.png)
1. URLリクエスト『/users』を送信
2. ルーターによりUsersコントローラー内```index```アクションに割り当て
  - ルーティング設定ファイルは```config/routes.rb```
  - ルートのアクセスをUsersコントローラのindexアクションに指定```root users#index```
    - 『index, show, new, edit』アクション　：　ページに対応
    - 『create, update, destroy』アクション　：　DB上のユーザー情報を操作
3. 実行されUserモデルに「全てのユーザーを取り出す」```User.all```と問い合わせ
  - app/controllers/users_controller.rb
  - indexアクションの```@users = Users.all```
4. モデルは全てのユーザーをDBから取り出す
  - app/models/user.rb
  - Active Recordの継承によってDB上の全てのユーザーを返す
5. 一覧をUserモデルからコントローラに返す
6. Userコントローラは一覧を```@users```変数に保存し、```index```ビューに渡す
7. indexビューが起動し、ERB(Embedded RuBy: ビューのHTMLに埋め込まれているRubyコード) を実行して HTMLを生成 (レンダリング) 
8. コントローラがビューで生成されたHTMLを受け取り、ブラウザに返す

- RESTに基づいたアクション一覧
  - アプリケーションを構成するコンポーネント (ユーザーやマイクロポストなど) を「リソース」としてモデル化
  - リレーショナルデータベースの作成/取得/更新/削除 (Create/Read/Update/Delete: CRUD) 操作
  - 4つの基本的なHTTP requestメソッド (POST/GET/PATCH/DELETE) に対応
![MVCex](https://github.com/shizunaito/rails-tutorial/wiki/images/REST.png)

### Userリソースの欠点
- データ検証が行われない
- ユーザー認証が行われない
- テストが必要な要求を満たしていない
- レイアウトやスタイルが整っていない
- 理解が困難

## Micropostsリソース
Micropostsリソースをscaffoldで作成。

- scaffoldで生成 ```rails generate scaffold Micropost content:text user_id:integer```
- DBの更新 ```rails db:migrate```
- ```resources :microposts```でマイクロポスト用のURIをMicropostsコントローラ内のアクションに割り当てている  
(Usersと同様)

#### 演習
1. bodyのid=notice部分にあったが、リロードするとなくなる
2. 空のものができてしまう
3. 作成できる

### マイクロポストをマイクロにする
Validationで文字制限を加える。
- contentに140文字の字数制限を設けた。```validates :content, length: { maximum: 140 }```
  - length　：　長さ
  - presence　：　存在確認  
（app/models/micropost.rb）

#### 演習
1. エラー```Content is too long (maximum is 140 characters)```

### ユーザーはたくさんマイクロポストを持っている
モデル同士を関連づける。
- app/models/user.rb　：　```has_many :microposts```
- app/models/micropost.rb　：　```belongs_to :user```

![Relation](https://github.com/shizunaito/rails-tutorial/wiki/images/relation.png)

- ```rails console``` 対話的に操作することができるツール
  - 最後に```exit```と実行してclose

### 継承の階層
UserモデルとMicropostモデルの継承階層
- ```ActiveRecord::Base```という基本クラスを継承したことによって、作成したモデルオブジェクトはデータベースにアクセスできるようになる
![Model](https://github.com/shizunaito/rails-tutorial/wiki/images/Model.png)

コントローラの継承構造
- ```ActionController::Base```RailsのAction Packというライブラリが提供しているコントローラの基本クラス  
モデルオブジェクトの操作や、送られてくるHTTP requestのフィルタリング、ビューをHTMLとして出力などの多彩な機能を実行できる
![Controller](https://github.com/shizunaito/rails-tutorial/wiki/images/Controller.png)

### アプリケーションをデプロイ
- アプリケーションのDBを動作させるには、```heroku run rails db:migrate```が必要