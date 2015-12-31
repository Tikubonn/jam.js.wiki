## what is jam?

jamはJavaScriptで書かれたプログラミング言語です。
外観はLispのようですが、スロットのついたシンボルはありませんし、まだマクロの機能も用意されてないです。
なので、CommonLispやSchemeなど、皆さんが慣れ親しんだ言語とは別物の言語だと考えていただけると助かります。

## how to use?

jamは関数コンパイラとして用意されています。
jam.jsで定義されているjam関数にソースコードを与えると、中であれこれして実行用のクロージャを返してくれます。

    << var jammed = jam('(print "hello your name!")');
    << console.log(jammed());
    >> hello your name!
    >> hello your name!
