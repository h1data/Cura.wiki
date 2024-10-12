# Cura日本語改善用WIKI

## きっかけ

[こちらのissue](https://github.com/Ultimaker/Cura/issues/19438)を参照。

## 方針

### 1. ファイルメニュー用ショートカットキー `&X` は、`訳語(&X)` とする<br>
:x: `msgstr "&ファイル"`<br>
' `msgstr "ファイル(&F)"`

### 2. 改行する場合、行末に `\n` を付ける

:x:
```
msgstr "CuraはUltiMakerおよびコミュニティの協力によって開発されています。"
"Curaは以下の素晴らしいオープンソースプロジェクトを使用しています:"
```

'
```
msgstr ""
"CuraはUltiMakerおよびコミュニティの協力によって開発されています。\n"
"Curaは以下の素晴らしいオープンソースプロジェクトを使用しています:"
```

### 3. 項目、ボタンの表記は体言止めにする
:x: `msgstr "新しいものを作成する"`<br>
' `msgstr "新規作成"`

## 用語集

| 原語 | 訳 |
| --- | --- | 
| Marketplace | マーケットプレイス |
| buildplate | ビルドプレート |
| extruder | エクストルーダー |
| extrusion path | 造形パス |
| material | 材料 |
| platform | プラットフォーム |
| preference | プレファレンス |
| profile | プロファイル |
| retract | 引き戻し |

## 参考

* [GNU gettext](https://www.gnu.org/software/gettext/)
* [JTF日本語標準スタイルガイド(翻訳用）](https://www.jtf.jp/tips/styleguide)
* [スライサー Ultimaker CURA 設定完全攻略](https://note.com/y_labo/n/nee490a276494) (気付いていなかった誤訳の指摘あり。バージョンアップ時に拾います。。)