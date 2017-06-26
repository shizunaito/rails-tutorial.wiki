# やること
Railsにおいて重要となるRubyの要素について探る

## 動機
- `4-rails-flavord-ruby`ブランチで作業

### 組み込みヘルパー
- `app/views/layouts/application.html.erb`内
```
<%= stylesheet_link_tag 'application', media: 'all',
                                       'data-turbolinks-track': 'reload' %>
```
  - Railsの組み込み関数`stylesheet_link_tag`を使用して、`application.css`をすべてのメディアタイプにインクルード
  - 詳細は[Rails API](http://api.rubyonrails.org/classes/ActionView/Helpers/AssetTagHelper.html#method-i-stylesheet_link_tag)を参照

### カスタムヘルパー
- カスタムヘルパー：新しく作った組み込み関数のこと
- `full_title`ヘルパーを作成
  - ページタイトルが定義されていない時、『Ruby on Rails Tutorial Sample App』を返す
  - `app/helpers/application_helper.rb`内に定義
  - `app/views/layouts/application.html.erb`内、タイトル表示部分を変更
    - 変更前：`<title><%= yield(:title) %> | Ruby on Rails Tutorial Sample App</title>`
    - 変更後：`<title><%= full_title(yield(:title)) %></title>`

- 作成したヘルパーのテスト
  - homeのタイトルを"Ruby on Rails Tutorial Sample App"となるテストを書き、実行
```
 FAIL["test_should_get_home", StaticPagesControllerTest, 0.5230269999992743]
 test_should_get_home#StaticPagesControllerTest (0.52s)
        <Ruby on Rails Tutorial Sample App> expected but was
        <Home | Ruby on Rails Tutorial Sample App>..
        Expected 0 to be >= 1.
        test/controllers/static_pages_controller_test.rb:17:in `block in <class:StaticPagesControllerTest>'
```
  - homeのviewタイトル指定部分（`<% provide(:title, "Home") %>`）を削除

## 文字列とメソッド
- Railsコンソールは`irb` (Interactive RuBy)を拡張して作られている
- コンソールはRailsによって定義された3種類の環境のうち、development (開発) 環境で起動する
  - 他はtest (テスト) 環境とproduction (本番) 環境
- コンソール終了方法
  - `C-c`：コンソールから強制的に抜け出す
  - `C-d`：コンソールを正常に終了
- 有用なリソース
  - [Ruby API](http://ruby-doc.org/)
  - [Rubyリファレンスマニュアル](https://docs.ruby-lang.org/ja/)
  - [るりまサーチ](https://docs.ruby-lang.org/ja/search/)

### コメント
- #でコメントできる