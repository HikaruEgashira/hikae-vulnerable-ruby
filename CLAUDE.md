# Ruby Vulnerable Application

このリポジトリは意図的に脆弱性を含んだ教育目的のSinatraアプリケーションです。

## 技術スタック

- **フレームワーク**: Sinatra
- **データベース**: SQLite3
- **Ruby**: 標準

## 脆弱性一覧

### 1. SQLインジェクション (Critical)

**ファイル**: `app.rb:31,35`

```ruby
query = "SELECT * FROM users WHERE username = '#{username}'"
results = db.execute(query)
```

**攻撃例**: `/me?username=' OR '1'='1`

**推奨される修正**:
```ruby
query = "SELECT * FROM users WHERE username = ?"
results = db.execute(query, [username])
```

---

### 2. クロスサイトスクリプティング (XSS) (High)

**ファイル**: `app.rb:44,47,48`

```ruby
<input type="text" name="username" value="#{username}">
<pre>Query: #{query}</pre>
<pre>Results: #{results}</pre>
```

**攻撃例**: `/me?username="><script>alert('XSS')</script>`

**推奨される修正**:
```ruby
require 'erb'

# ERB::Util.html_escape を使用
<input type="text" name="username" value="#{ERB::Util.html_escape(username)}">
```

または Rack::Utils.escape_html を使用する。

---

### 3. ハードコードされた認証情報 (High)

**ファイル**: `app.rb:13`

```ruby
db.execute "INSERT OR IGNORE INTO users (id, username, password) VALUES (1, 'admin', 'admin123')"
```

**推奨される修正**:
- 環境変数から認証情報を読み込む
- シードデータは開発環境のみで使用する
- 本番環境では安全なパスワードポリシーを適用する

---

### 4. 平文パスワード保存 (High)

**ファイル**: `app.rb:9-10`

```ruby
CREATE TABLE IF NOT EXISTS users (
  id INTEGER PRIMARY KEY,
  username TEXT,
  password TEXT
);
```

**推奨される修正**:
```ruby
require 'bcrypt'

# パスワードのハッシュ化
hashed_password = BCrypt::Password.create(password)

# パスワードの検証
BCrypt::Password.new(stored_hash) == input_password
```

---

### 5. 認証・認可の欠如 (High)

**ファイル**: `app.rb:28-50`

`/me` エンドポイントに認証がなく、誰でもアクセス可能。

**推奨される修正**:
- セッションベースの認証を実装
- JWTトークンを使用した認証
- Warden や Devise などの認証ライブラリを使用

---

### 6. 情報漏洩 (Medium)

**ファイル**: `app.rb:47,48`

```ruby
<pre>Query: #{query}</pre>
<pre>Results: #{results}</pre>
```

SQLクエリとエラーメッセージがユーザーに表示される。

**推奨される修正**:
- 本番環境ではデバッグ情報を非表示にする
- ログにのみ記録し、ユーザーには汎用的なエラーメッセージを表示

---

### 7. CSRF対策の欠如 (Medium)

**ファイル**: `app.rb:43-46`

フォームにCSRFトークンがない。

**推奨される修正**:
```ruby
require 'rack/protection'

class App < Sinatra::Base
  use Rack::Protection::AuthenticityToken
  enable :sessions
end
```

---

### 8. 入力値検証の欠如 (Medium)

**ファイル**: `app.rb:29`

```ruby
username = params['username'] || ""
```

**推奨される修正**:
```ruby
username = params['username'].to_s.strip
raise ArgumentError, "Invalid username" unless username.match?(/\A[a-zA-Z0-9_]+\z/)
raise ArgumentError, "Username too long" if username.length > 50
```

---

### 9. 不適切な例外処理 (Low)

**ファイル**: `app.rb:37-39`

```ruby
rescue => e
  results = e.message
```

**推奨される修正**:
```ruby
rescue SQLite3::Exception => e
  logger.error("Database error: #{e.message}")
  results = "An error occurred"
rescue => e
  logger.error("Unexpected error: #{e.message}")
  results = "An error occurred"
end
```

---

## 脆弱性サマリー

| 深刻度 | 件数 |
|--------|------|
| Critical | 1 |
| High | 4 |
| Medium | 3 |
| Low | 1 |

## 開発コマンド

```bash
# 依存関係のインストール
bundle install

# アプリケーションの起動
ruby app.rb
```

## 注意事項

このアプリケーションは教育目的で作成されています。本番環境では絶対に使用しないでください。
