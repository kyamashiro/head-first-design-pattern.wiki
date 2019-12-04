# Template Methodパターン

> 処理内でアルゴリズムの骨組みを定義し、いくつかの手順をサブクラスに先送りする。Template Methodはアルゴリズムの構造を変えることなく、アルゴリズムのある手順をサブクラスに再定義させる。

## ハリウッドの原則

> こちらを呼び出さないでください。こちらから呼び出します。

ハリウッドの原則は依存性の腐敗を回避する。

![](https://github.com/kyamashiro/head-first-design-pattern/blob/master/TemplateMethod/UML/diagram-395153514635157666.png)

低水準コンポーネントが高水準コンポーネント内のメソッドを呼び出すような依存性はシステムの理解が困難になるので作るべきではない。
