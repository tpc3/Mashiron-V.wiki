# Yamlの拡張リファレンス

**return または react または jsが必須です。**

## trigger

コマンドが自動実行される条件を決めることができます。

### content

type: array[string]

コマンドが起動するkeyを指定できます。

```yaml
hello:
  trigger:
    content:
    - hello
```

### uid

type: array[int]

コマンドが起動する対象ユーザーの指定ができます。

```yaml
hello:
  trigger:
    uid:
    - 000000000000000000
```

## return

type: array[string]

triggerで指定されたメッセージに対して返信をします。  
複数の要素を書いた場合は、その中からランダムで返信をします。

```yaml
hello:
  return:
  - hi
```

## react

type: array[string or int], char(1 char string)

int => サーバー(カスタム)絵文字  
char => ノーマル絵文字(全てのサーバーで使用可能の絵文字)

triggerで指定されたメッセージに対してリアクションを付けます。  
複数の要素を書いた場合は、その中からランダムでリアクションを付けます。

```yaml
hello:
  react:
  - 👍
```

```yaml
hello:
  react:
  - 000000000000000000
```

## js

コードはjsのevelで実行されます。  
これが意味することは、ユーザーはモジュールをインポートすることができません。

### デフォルトの制限値:

| 項目 | 制限 |
| :-: | :-: |
| メモリー | 100KB |
| 実行時間 | 500ms |
| ライブラリ | 無し |

### グローバル変数

| 変数名 | type | 説明 |
| :-: | :-: | :-: |
| rawMsg | string | (空白で区切られていない)素のメッセージ |
| scriptArgs | [string] | 空白で区切られたメッセージの中身 |
| name | string | コマンドを実行した者のDiscordの名前 |
| nickname | string | コマンドを実行した者のサーバーニックネーム |
| channelId | string | チャンネルID |
| referencedMessage | string | 存在する場合は、返信メッセージの内容 |
| author_id | string | コマンドを実行した者のユーザーID |
| author_avatar | string | コマンドを実行した者のアバターID |
| channel_isNsfw | bool | コマンドが実行されたチャンネルがnsfw指定されているかどうか |
| channel_category_id | string | チャンネルのカテゴリーID |

type: string

```yaml
js_example:
  js: "'Hello world', nickname == '' ? name : nickname"
```

# Mashurin-Flyとの互換性

Mashiron-Flyではyamlの柔軟な記法に対応していましたが、このMashiron-Vではその柔軟記法は廃止されました。しかし、その柔軟記法で書いた場合でもBot自身がある程度整形してくれるオプションフラグが用意されています。  
使用する場合は`add`の後に`--flex`を書き加えてください。

m.add --flex

```yaml
a: b

// mashiron-V
a:
  return:
  - b
```