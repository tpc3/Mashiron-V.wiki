# Yaml Extended reference

**return or react or js are required**

## trigger

Can determine the conditions under which commands are automatically executed.

### content

type: array[string]

Content of the message.

```yaml
hello:
  trigger:
    content:
    - hello
```

### uid

type: array[int]

author uid of the message.

```yaml
hello:
  trigger:
    uid:
    - 000000000000000000
```

## return

type: array[string]

Replys message to the channel.  
If it's multiple elements, random return will be chosen.

```yaml
hello:
  return:
  - hi
```

## react

type: array[string or int], char(1 char string)

int => Guild emoji　　
char => Normal emoji

Reaction message to the channel.
If it's multiple elements, random reaction will be choson.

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

evals js with quickjs.  
This means that you can't import any modules.

### default limitations:

| title | limitations |
| :-: | :-: |
| memory | 100KB |
| timeout | 500ms |
| library | None |

### Global variables

| variables | type | desc |
| :-: | :-: | :-: |
| rawMsg | string | raw message content (not splitted) |
| scriptArgs | [string] | message content splitted by space |
| name | string | authors global name |
| nickname | string | authors nickname |
| channelId | string | channel id |
| referencedMessage | string | reply message content if exists |
| author_id | string | authors user id |
| author_avatar | string | authors avatar id |
| channel_isNsfw | bool | if nsfw channel or not |
| channel_category_id | string | category id |

type: string

```yaml
js_example:
  js: "'Hello world', nickname == '' ? name : nickname"
```

# Compatibility with Mashiron-Fly

Mashiron-Fly supported the flexible notation of yaml, but in Mashiron-V, the flexible notation has been discontinued. However, there is an optional flag that allows the bot itself to format the file to some extent even if it is written in that flexible notation.  
To use it, add `--flex` after `add`.

m.add --flex

```yaml
a: b

// mashiron-V
a:
  return:
  - b
```