# Q&A

## Syntax highlightingはどうやるのか？

LSPにはSemantic tokensというコードの色付けを行える機能があります(近日解説を増補予定)が、これは通常のSyntax highlightingとは異なる仕組みです。文法ファイルを定義してエディタに渡すようなことがしたい場合、それはLSPというよりかは拡張機能の守備範囲だと思います。
以下でいくつかのケースについて方策を示しておきます。

###  VSCodeで独自言語のSyntax highlightingを行いたい

以下のリンクが役に立つと思われます。

* https://code.visualstudio.com/api/language-extensions/syntax-highlight-guide

### Monaco editorで独自言語Syntax highlightingを行いたい

以前私がそのようなこと([実例](https://erg-lang.org/web-ide/))をしましたので、[ソースコード](https://github.com/erg-lang/web-ide)を紹介します。
Monaco Editor APIの`languages.setMonarchTokensProvider`を使います。

https://github.com/erg-lang/web-ide/blob/82d78fd39609dbbd15161ae2cc382905e51b3a7f/script/index.ts#L35-L37

文法の定義は以下のようにオブジェクト形式で渡します。

https://github.com/erg-lang/web-ide/blob/82d78fd39609dbbd15161ae2cc382905e51b3a7f/script/syntax.ts#L1-L14

公式のリンクはこちらです。

* https://microsoft.github.io/monaco-editor/monarch.html

## チュートリアル的なものはないのか？

本文でも少し触れましたが、LSPのチュートリアルやLanguage Serverを作ってみたという趣旨の記事は既にWeb上でいくつか確認することができます(そのため本著は「作って学ぶ」というよりかはコンセプトの解説に寄った内容としました)。こちらでリンクを紹介しておきます。他にもご存じの方がいたらお教えください。

* https://code.visualstudio.com/api/language-extensions/language-server-extension-guide
* https://zenn.dev/takl/books/0fe11c6e177223
* https://qiita.com/vain0x/items/d050fe7c8b342ed2004e#_reference-a5e1c1658f719e7db952
* https://qiita.com/minebreaker/items/c53e4dddb0709492d362
* https://qiita.com/lighttiger2505/items/5782debc59ae163a4d81
