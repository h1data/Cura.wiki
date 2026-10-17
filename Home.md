# Cura日本語改善用WIKI

## きっかけ

[こちらのissue](https://github.com/Ultimaker/Cura/issues/19438)を参照。

## 方針

### 1. ファイルメニュー用ショートカットキー `&X` は、`訳語(&X)` とする<br>
:x: `msgstr "&ファイル"`<br>
:white_check_mark: `msgstr "ファイル(&F)"`

### 2. 改行する場合、行末に `\n` を付ける

:x:
```
msgstr "CuraはUltiMakerおよびコミュニティの協力によって開発されています。"
"Curaは以下の素晴らしいオープンソースプロジェクトを使用しています:"
```

:white_check_mark:
```
msgstr ""
"CuraはUltiMakerおよびコミュニティの協力によって開発されています。\n"
"Curaは以下の素晴らしいオープンソースプロジェクトを使用しています:"
```

### 3. 項目、ボタンの表記は体言止めにする
:x: `msgstr "新しいものを作成する"`<br>
:white_check_mark: `msgstr "新規作成"`

### 4. 句点は「,」ではなく「、」を使う
:x: `msgstr "モデルデータをエンジンに送信できません。もう一度試すか,サポートにお問い合わせください。"`<br>
:white_check_mark: `msgstr "モデルデータをエンジンに送信できません。もう一度試すか、サポートにお問い合わせください。"`

### 5. 丸括弧の使い方

#### 5.1. 単位の場合<br>
半角にして、単語との間に半角空白を入れる。
```
msgid "Base (mm)"
msgstr "ベース (mm)"
```

#### 5.2. 文中の補足の場合<br>
全角括弧にして、単語との間に空白を入れない。
```
msgid "Force layer view compatibility mode (restart required)"
msgstr "レイヤービュー互換モードを強制（再起動が必要）"
```

#### 5.3. メニューショートカットの場合<br>
半角括弧にして、単語との間に空白を入れない。
```
msgid "&Add Printer..."
msgstr "プリンターを追加(&A)..."
```

## 用語集

| 原語 | 訳 |
| --- | --- | 
| Marketplace | マーケットプレイス |
| buildplate | ビルドプレート |
| extruder | エクストルーダー |
| extrusion path | 造形パス |
| material | 材料 |
| platform | プラットフォーム |
| preference | 環境設定 |
| profile | プロファイル |
| retract | 引き戻し |
| expansion | 拡張 |
| infill overlap | インフィルの重なり |
| line spacing | ライン間隔 |
| prime tower | プライムタワー |
| raft base | ラフト土台 |
| raft interface | ラフト境界面 |
| raft middle | ラフト中間層 |
| raft surface | ラフト表面 |
| raft top | ラフト上層部 |
| support interface | サポート境界面 |
| wall | ウォール |
| adhere | 接着 |
| adhesion | 接着 |
| inset | はめこみ |
| bottom surface | 底面 |
| top surface | 上面 |
| flow (amount) | 流量 |
| flow compensation | 流量補正 |

## 備忘録

### poファイルをmoファイルに変換
``` sh
msgfmt cura.po -o cura.mo
```
[msgfmt(1) — Linux manual page](https://man7.org/linux/man-pages/man1/msgfmt.1.html)

### 新バージョンのブランチをフォークリポジトリに追加する手順
``` sh
# 初回のみ
git remote add upstream git@github.com:Ultimaker/Cura.git

# 新バージョンのブランチをフォークブランチに追加
git fetch upstream
git checkout -b 5.xx upstream/5.xx
git push origin 5.xx
```
[GitHubでfork時に取得し忘れたブランチを取得する](https://scrapbox.io/karlley/GitHub%E3%81%A7fork%E6%99%82%E3%81%AB%E5%8F%96%E5%BE%97%E3%81%97%E5%BF%98%E3%82%8C%E3%81%9F%E3%83%96%E3%83%A9%E3%83%B3%E3%83%81%E3%82%92%E5%8F%96%E5%BE%97%E3%81%99%E3%82%8B) より

## 参考

* [GNU gettext](https://www.gnu.org/software/gettext/)
* [JTF日本語標準スタイルガイド(翻訳用）](https://www.jtf.jp/tips/styleguide)
* [スライサー Ultimaker CURA 設定完全攻略](https://note.com/y_labo/n/nee490a276494)
* [3Dプリンターのいろは（リコー）](https://blogs.ricoh.co.jp/3dp/)