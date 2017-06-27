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
- コメントをRailsコンソールに入力してもコメントは常に無視される

### 文字列
- Webページが**サーバーからブラウザに送信された文字列にすぎない**ため、最も重要なデータ構造
- 文字列リテラル："文字列"
- `+`演算子で結合：`"foo" + "bar"`→`"foobar"`
- 式展開（interpolation）：`#{}`
```
irb(main):004:0> first = "Shizuna"
=> "Shizuna"
irb(main):005:0> "#{first} Ito"
=> "Shizuna Ito"
```

- 出力：`puts`もしくは`print`。  
文字列を副作用としてスクリーンに表示。戻り値は**nil**。
```
irb(main):012:0> puts "foo"
foo
=> nil
irb(main):013:0> print "foo"
foo=> nil
```

- '#{foo} bar'とすると、式展開が行われない（**エスケープできる**）。ダブルクオートで#など特殊文字を使う場合は『\』でエスケープする。

#### 演習
```
irb(main):018:0> city = "世田谷区"
=> "世田谷区"
irb(main):019:0> prefecture = "東京都"
=> "東京都"
irb(main):021:0> puts "#{prefecture} #{city}"
東京都 世田谷区
=> nil
irb(main):023:0> puts "#{prefecture}\t#{city}"
東京都	世田谷区
=> nil
irb(main):024:0> puts '#{prefecture}\t#{city}'
#{prefecture}\t#{city}
=> nil
```

### オブジェクトとメッセージ受け渡し
- オブジェクト：メッセージに応答するもの
  - 例えば文字列は`length`というメッセージに文字数を返す
  - このメッセージを**メソッド**という

- 論理値を返すとき、末尾を『？』で表す
  - If文：`if "foo".empty? "Empty" else "Nonempty"`　→　`Nonempty`
  - 2つめ以降の条件分岐：`elsif`、例外指定：`unless`
  - 論理積：`&&`、論理和：`||`、否定`!`
```
irb(main):052:0> puts "Nil" if !s.empty? || t.empty?
Nil
=> nil
```

- メソッドチェーン：複数メソットを繋げて使う
```
irb(main):055:0> nil.to_s.empty?
=> true
```

- `!!`：そのオブジェクトを二回否定し、強制的に論理値に変換する
　　- `nil`と`false`自身以外は全てのオブジェクトが`true`になる

#### 演習
```
irb(main):058:0* s = "racecar"
=> "racecar"
irb(main):059:0> s.length
=> 7
irb(main):060:0> s.reverse
=> "racecar"
irb(main):061:0> s == s.reverse
=> true
irb(main):062:0> puts "It's a palindrome!" if s == s.reverse
It's a palindrome!
=> nil
irb(main):063:0> s = "onomatopoeia"
=> "onomatopoeia"
irb(main):064:0> puts "It's a palindrome!" if s == s.reverse
=> nil
```

### メソッドの定義
- `def メソッド名(変数名 = 値)`：メソッド定義
  - `string_message`：引数を1つとり、それが空かどうかの文字列を返す
  - 引数のデフォルト値を与えると変数に値を渡さないこともできる
  - 戻り値は`return`で設定する
```
irb(main):075:0> def string_message(str = '')
irb(main):076:1> return "Empty" if str.empty?
irb(main):077:1> end
=> :string_message
irb(main):078:0> puts string_message('')
Empty
=> nil
```

#### 演習
```
irb(main):084:0> def palindrome_tester(s)
irb(main):085:1> if s == s.reverse
irb(main):086:2> puts "Palindrome!"
irb(main):087:2> else
irb(main):088:2* puts "Not a palindrome."
irb(main):089:2> end
irb(main):090:1> end
=> :palindrome_tester
irb(main):091:0> palindrome_tester("rececar")
Not a palindrome.
=> nil
irb(main):092:0> palindrome_tester("racecar")
Palindrome!
=> nil
irb(main):093:0> palindrome_tester("onomatopeia")
Not a palindrome.
=> nil
irb(main):094:0> palindrome_tester("racecar").nil?
Palindrome!
=> true
```

### titleヘルパー、再び
- `module ApplicationHelper`について
  - 関連したメソッドをまとめる方法の一つ
  - Rubyコードではモジュールを明示的に`include`するが、Railsでは自動的にヘルパーモジュールをインクルードする
  - `full_title`メソッドは自動的に全てのビューで使用できる

## 他のデータ構造
Railsアプリケーションを書くために重要なデータ構造について

### 配列と範囲演算子
- 配列：特定の順序を持つ要素のリスト
  - `split`：文字列を変換した配列を返す
    - デフォルトでは空白で区切る
    - `split('文字')`とすると、任意の文字を指定して区切ることができる
  - 最初の要素のインデックスは０。（**ゼロオリジン**）
  - 要素の指定は`配列[1]`、`配列.first`など。添え字をマイナスにすると**末尾からの指定**ができる！
  - メソッド（原則それを実行するだけでは配列自身は変更されない）
    - `length`, `empty?`, `include?(要素)`：指定した要素が含まれているか, `sort`, `reverse`, `shuffle`：要素のシャッフル
    - `!`：破壊的メソッド（それ自身を変更する）
    - `配列.push(要素)`もしくは`配列 << 要素：指定した要素を配列に追加（チェーンできる）
    - `配列.join`もしくは`配列.join('文字')`：配列内の要素を連結する（文字を使用して連結）
  - `to_a`：配列に変換。`..`は範囲なので、`(0..9).to_a => [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]`となる
    - 配列と範囲を使った例
```
>> a = %w[foo bar baz quux]         # %wを使って文字列の配列に変換
=> ["foo", "bar", "baz", "quux"]
>> a[0..2]
=> ["foo", "bar", "baz"]
>> a = (0..9).to_a
=> [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
>> a[2..-1]                         # 添字に-1を使って選択
=> [2, 3, 4, 5, 6, 7, 8, 9]
```

#### 演習
```
irb(main):119:0> a = "A man, a plan, a canal, Panama".split(',')
=> ["A man", " a plan", " a canal", " Panama"]
irb(main):121:0> s = a.join
=> "A man a plan a canal Panama"
irb(main):124:0> s = s.split.join!
=> "AmanaplanacanalPanama"
irb(main):125:0> palindrome_tester(s)
Not a palindrome.
=> nil
irb(main):126:0> palindrome_tester(s.downcase)
Palindrome!
=> nil

irb(main):128:0> alpha = ('a'..'z').to_a
=> ["a", "b", "c", "d", "e", "f", "g", "h", "i", "j", "k", "l", "m", "n", "o", "p", "q", "r", "s", "t", "u", "v", "w", "x", "y", "z"]
irb(main):129:0> alpha[6]
=> "g"
irb(main):130:0> alpha[-7]
=> "t"
irb(main):131:0> 
```

### ブロック
ex.
```
>> (1..5).each { |i| puts 2 * i }
2
4
6
8
10
=> 1..5
```
`each`メソッドに渡されている`{ |i| puts 2 * i }`が**ブロック**。

- `範囲.メソッド { |変数| 式 }`もしくは`範囲.メソッド do |変数| 式 end`など
  - `do .. end`記法では複数行を指定可能
- ブロックの使用例
```
>> 3.times { puts "Betelgeuse!" }   # 3.timesではブロックに変数を使用していない
"Betelgeuse!"
"Betelgeuse!"
"Betelgeuse!"
=> 3
>> (1..5).map { |i| i**2 }          # 「**」記法は冪乗 (べき乗) 
=> [1, 4, 9, 16, 25]
``` 
- **symbol-to-proc**：`map {|char| char.upcase}`を`map(&:upcase)`と省略して書ける
- 単体テストもブロックで書かれている

#### 演習
1.範囲オブジェクト0..16を使って、各要素の２乗を出力
```
irb(main):157:0> (0..16).each { |i| print (i**2).to_s + " " }
0 1 4 9 16 25 36 49 64 81 100 121 144 169 196 225 256 => 0..16
```
2.文字列の要素で構成された配列を受け取り、各要素を連結した後、大文字にして結果を返すメソッド
```
irb(main):158:0> def yeller(str_arr = [])
irb(main):159:1> return str_arr.join.upcase
irb(main):160:1> end
=> :yeller
irb(main):161:0> yeller(["a", "b","c"])
=> "ABC"
```
3.ランダムな8文字を生成し、文字列として返すメソッド
```
irb(main):167:0> def random_subdomain
irb(main):168:1> return('a'..'z').to_a.shuffle[0..8].join
irb(main):169:1> end
=> :random_subdomain
irb(main):170:0> random_subdomain
=> "szkpwnlmo"
```
4.メソッドに渡された文字列 (引数) をシャッフルさせるメソッド
```
irb(main):175:0> def string_shuffle(s)
irb(main):176:1> s.split('').shuffle.join
irb(main):177:1> end
=> :string_shuffle
irb(main):178:0> string_shuffle("foobar")
=> "rboofa"
```

### ハッシュとシンボル
- ハッシュ：インデックスとして整数値以外を使用できる配列のようなもの。ただし、**並び順が保証されない**。
  - `{キー1 => 値1, キー2 => 値2, キー3 => 値3}`という形をとる
```
irb(main):002:0> user["first"] = "Shizuna"
=> "Shizuna"
irb(main):003:0> user["last"] = "Ito"
=> "Ito"
irb(main):004:0> user
=> {"first"=>"Shizuna", "last"=>"Ito"}
```
- シンボル：ハッシュのキーとしてよく使用される、『:name』のような形式のオブジェクト。
  - 定義：`user = {:first => "Shizuna", :last => "Ito"}`
  - 対応する値にアクセス：`user[:first]`
  - 未定義のハッシュ値は`nil`
  - `:name = "Shizuna"`とも書ける

- ハッシュは配列や範囲と同様`each`メソッドに応答する
ex
```
irb(main):010:0> flash = {success: "It worked!", danger: "It failed."}
=> {:success=>"It worked!", :danger=>"It failed."}
irb(main):011:0> flash.each do |key, value|
irb(main):012:1* puts "Key #{key.inspect} has Value #{value.inspect}" 
irb(main):013:1> end
Key :success has Value "It worked!"
Key :danger has Value "It failed."
=> {:success=>"It worked!", :danger=>"It failed."}
```

- `inspect`：要求されたオブジェクトを表現する文字列を返す
  - `p　A`：`puts A.inspect`のショートカット
```
>> puts "It worked!", "It worked!".inspect
It worked!
"It worked!"
>> p "Itworked!"
"It worked!"
```

#### 演習
1
```
irb(main):028:0> e_to_s = { 'one' => 'uno', 'two' => 'dos' , 'three' => 'tres' } 
=> {"one"=>"uno", "two"=>"dos", "three"=>"tres"}
irb(main):029:0> e_to_s.each do |key, value|
irb(main):030:1* puts "'#{key}'のスペイン語は'#{value}'"
irb(main):031:1> end
'one'のスペイン語は'uno'
'two'のスペイン語は'dos'
'three'のスペイン語は'tres'
=> {"one"=>"uno", "two"=>"dos", "three"=>"tres"}
```
2
```
irb(main):032:0> person1 = { first: "Shizuna", last: "Ito" }
=> {:first=>"Shizuna", :last=>"Ito"}
irb(main):033:0> person2 = { first: "Hanako", last: "Yamada" }
=> {:first=>"Hanako", :last=>"Yamada"}
irb(main):034:0> person3 = { first: "Taro", last: "Suzuki" }
=> {:first=>"Taro", :last=>"Suzuki"}
irb(main):035:0> params = { father: person1, mother: person2, child: person3 }
=> {:father=>{:first=>"Shizuna", :last=>"Ito"}, :mother=>{:first=>"Hanako", :last=>"Yamada"}, :child=>{:first=>"Taro", :last=>"Suzuki"}}
irb(main):036:0> params[:mother][:first] == person2[:first]
=> true
```
3
```
irb(main):037:0> user = { name: "Shizuna Ito", email: "aaa@bbb.com", password_digest: ('a'..'z').to_a.shuffle[0..15].join }
=> {:name=>"Shizuna Ito", :email=>"aaa@bbb.com", :password_digest=>"zqlduhbxvjkmwiyp"}
```
4
{ "a" => 100, "b" => 300 }
```
irb(main):038:0> { "a" => 100, "b" => 200 }.merge({ "b" => 300 })
=> {"a"=>100, "b"=>300}
```

### CSS、再び
```
stylesheet_link_tag 'application', media: 'all',
                                       'data-turbolinks-track': 'reload'
```
上のコードを読み解く

- （）は使用しなくても良い
- ハッシュが関数呼び出しの最後の引数の場合は、{}を省略できる。
- 改行と空白を区別しない

`stylesheet_link_tag('application', { media: 'all', 'data-turbolinks-track': 'reload' })`
- `application`：スタイルシートへのパス
- `media: 'all', 'data-turbolinks-track': 'reload'`
  - メディアタイプ
  - [turbolinks](https://github.com/turbolinks/turbolinks-classic)機能をオンにしている
<%= %> で囲まれているコードを実行した結果がERbのテンプレートに挿入される

## Rubyにおけるクラス
多くのオブジェクト指向言語と同様、メソッドをまとめるのにクラスを使用。
クラスからインスタンスが生成されることでオブジェクトが作成される。

### コンストラクタ
- リテラルコンストラクタ：`s="foobar"`など、オブジェクトを暗黙で作成する。
- 名前付きコンストラクタ：`s = String.new("foobar")`のようにクラス名を明示して作成する。
  - 配列：`a = Array.new([1, 3, 2])`
  - ハッシュ：`h = Hash.new`（）

- クラスメソッド：クラス自身に対して呼び出されるメソッド（`new`）
- インスタンスメソッド：インスタンスに対して呼び出すメソッド（`length`）

#### 演習
```
irb(main):048:0> a = (1..10)
=> 1..10
irb(main):049:0> b = Range.new(1,10)
=> 1..10
irb(main):050:0> a == b
=> true
```

### クラス継承
- superclass：**クラス階層**を調べる
  - `"foo".class.superclass ...`と調べることで階層を辿れる
![superclass](https://github.com/shizunaito/rails-tutorial/wiki/images/superclass.png)

ex. Stringクラスを継承して、回文になっているかを確かめるメソッドを持ったクラスを作成する
```
>> class Word < String             # WordクラスはStringクラスを継承する
>>   def palindrome?
>>     self == self.reverse        # self == reverse と書くことも可能     
>>   end
>> end
```
このクラスはStringを継承しているので、Stringクラスで使用できる全てのメソッドを使用可能。

#### 演習
クラスの継承階層
  - Range < Object < BasicObject
  - Hash < Object < BasicObject
  - Symbol < Object < BasicObject

### 組み込みクラスの変更
組み込みの基本クラスを拡張することができる（**メソッドを自由に追加することができる！**）
ただし、『真に正当な理由がない限り、組み込みクラスにメソッドを追加することは無作法である』

ex.
```
irb(main):030:0> class String
irb(main):031:1> def palindrome?
irb(main):032:2> self == reverse
irb(main):033:2> end
irb(main):034:1> end
=> :palindrome?
irb(main):035:0> "deified".palindrome?
=> true
```

- `blank?`：Railsが追加している拡張メソッド
  - 変数が空白の場合、trueを返す
  - `nil.blanck?`がtrueになることから、`Object`クラスに追加していることがわかる

#### 演習
1
```
irb(main):039:0> "racecar".palindrome?
=> true
irb(main):040:0> "onomatopoeia".palindrome?
=> false
irb(main):041:0> "Malayalam".downcase.palindrome?
=> true
```
2
```
irb(main):044:0> class String
irb(main):045:1> def shuffle
irb(main):046:2> split('').to_a.shuffle.join
irb(main):047:2> end
irb(main):048:1> end
=> :shuffle
irb(main):049:0> "abcdef".shuffle
=> "adecbf"
```

### コントローラクラス
- Railsコンソールでローカルで定義したクラスを作成したりクラス階層を調べたりできる。
  - `controller = StaticPagesController.new`:インスタンスを作成
  - `controller.home`：コントローラ内のアクションを呼ぶ

![controllerclass](https://github.com/shizunaito/rails-tutorial/wiki/images/controllerclass.png)

### ユーザークラス
Userクラスを作成する（/example_user.rb）

```
class User
  attr_accessor :name, :email # ユーザー名とメールアドレスに対するaccessorを作成

  def initialize(attributes = {}) # User.newで自動的に呼び出されるメソッド
    @name  = attributes[:name]
    @email = attributes[:email]
  end

  def formatted_email
    "#{@name} <#{@email}>"
  end
end
```
- accessor：データを取り出すメソッド（`getter`）と代入するメソッド（`setter`）を定義する
  - @nameと@email（インスタンス変数）にアクセスするためのメソッドが用意される
  - インスタンス変数をコントローラ内で宣言するだけでビューで使える

- `initialize`　：　Railsの特殊メソッド。`User.new`を実行すると呼び出される。
  - ハッシュを渡すと属性定義済みのユーザーを作成できる。
```
irb(main):006:0> user = User.new(name: "Shizuna Ito", email: "aaa@bbb.com")
=> #<User:0x007fcc061ad158 @name="Shizuna Ito", @email="aaa@bbb.com">
irb(main):007:0> user.formatted_email
=> "Shizuna Ito <aaa@bbb.com>"
```

#### 演習
1
コード
```
class User
  attr_accessor :first_name, :last_name, :email

  def initialize(attributes = {})
    @first_name = attributes[:first_name]
    @last_name = attributes[:last_name]
    @email = attributes[:email]
  end

  def full_name
    "#{@first_name} #{@last_name}"
  end

  def formatted_email
    "#{full_name} <#{@email}>"
  end
end
```
実行結果
```
irb(main):001:0>  require './example_user'
=> true
irb(main):002:0> user = User.new(first_name: "Shizuna", last_name: "Ito", email: "aaa@bbb.com")
=> #<User:0x007fcc09920608 @first_name="Shizuna", @last_name="Ito", @email="aaa@bbb.com">
irb(main):003:0> user.full_name
=> "Shizuna Ito"
irb(main):004:0> user.formatted_email
=> "Shizuna Ito <aaa@bbb.com>"
```

2
コード
```
def alphabetical_name
  "#{@last_name}, #{@first_name}"
end
```
実行結果
```
irb(main):003:0> user.alphabetical_name
=> "Ito, Shizuna"
```

3
```
irb(main):013:0> user.alphabetical_name.split(', ').reverse == user.full_name.split
=> true
```