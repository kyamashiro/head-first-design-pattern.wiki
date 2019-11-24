* 「new」を見たら「具象」と考える  
newは具象クラスをインスタンス化する。しかし、コードの柔軟性を保つためにインターフェースを使いたい。
* 「new」の何が問題か  
本当の問題は「変更」であり、変更によってnewの使用箇所がどのような影響を受けるのかということ。

```php
<?php
if ($picnic) {
    $duck = new MallardDuck();
} elseif ($hunting) {
    $duck = new DecoyDuck();
}
...
```

こういった実装は変更や拡張の際にコードを見直し何を追加すべきか検証する必要がある。多くの場合、このようなコードがアプリケーションの各部分に分散し、その結果、保守と更新が困難になり間違いを犯しやすくなる。

インターフェースに対してコーディングすると将来システムに起こりうる多数の変更を分離できる。また、多態性によってインターフェースを実装した任意の新しいクラスを動作させることができる。

## SimpleFactoryパターン

```php
<?php
    public function orderPizza(string $type): Pizza
    {
        // 変動しやすい要素
        if ($type === 'チーズ') {
            $pizza = new CheesePizza();
        } elseif ($type === 'ペパロニ') {
            $pizza = new PepperoniPizza();
        } elseif ($type === 'クラム') {
            $pizza = new ClamPizza();
        } elseif ($type === '野菜') {
            $pizza = new VeggiPizza();
        }

        // 変動しにくい要素
        $pizza->prepare();
        $pizza->bake();
        $pizza->cut();
        $pizza->box();
        return $pizza;
    }
```

ピザのオブジェクト作成をカプセル化するクラスを定義する。
```php
<?php
class SimplePizzaFactory
{
    public function createPizza(string $type): Pizza
    {
        if ($type === 'チーズ') {
            $pizza = new CheesePizza();
        } elseif ($type === 'ペパロニ') {
            $pizza = new PepperoniPizza();
        } elseif ($type === 'クラム') {
            $pizza = new ClamPizza();
        } elseif ($type === '野菜') {
            $pizza = new VeggiPizza();
        }
        return $pizza;
    }
}
```
SimplePizzaFactoryはクライアントのためにピザを作成する。
スタティックで実装するとインスタンス化する必要がないスタティックファクトリーにもできる。

```php
<?php

class PizzaStore
{
    private SimplePizzaFactory $factory;

    /**
     * PizzaStore constructor.
     * @param SimplePizzaFactory $factory
     */
    public function __construct(SimplePizzaFactory $factory)
    {
        $this->factory = $factory;
    }

    public function orderPizza(string $type): Pizza
    {
        $pizza = $this->factory->createPizza($type);

        $pizza->prepare();
        $pizza->bake();
        $pizza->cut();
        $pizza->box();
        return $pizza;
    }
}
```

newをファクトリオブジェクトの作成メソッドに置き換えることで具象クラスのインスタンス化がなくなる。

## FactoryMethodパターン

```php
<?php

abstract class PizzaStore
{
    public function orderPizza(PizzaType $type): Pizza
    {
        $pizza = $this->createPizza($type);
        $pizza->prepare();
        $pizza->bake();
        $pizza->cut();
        $pizza->box();

        return $pizza;
    }

    abstract protected function createPizza(PizzaType $type): Pizza;
}
```

Pizzaのインスタンスを作成するファクトリメソッドはcreatePizza()メソッド。  
抽象メソッドなのでサブクラスでオブジェクト作成の実装をする。    

```php
<?php

class NYStylePizzaStore extends PizzaStore
{
    function createPizza(PizzaType $type): Pizza
    {
        if ($type->equals(PizzaType::CHEEZE())) {
            return new NYStyleCheezePizza();
        } elseif ($type->equals(PizzaType::VEGE())) {
            return new NYStyleVeggiePizza();
        }
    }
}
```
cratePizzaメソッドの振る舞いの定義はサブクラスに任せる。

```php
<?php

$nyStore = new NYStylePizzaStore();
$chicagoStore = new ChicagoStylePizzaStore();

$pizza = $nyStore->orderPizza(PizzaType::CHEEZE());
echo "イーサンの注文は{$pizza->getName()}\n";
echo "\n";
$pizza = $chicagoStore->orderPizza(PizzaType::CHEEZE());
echo "ジョエルの注文は{$pizza->getName()}\n";
```

すべてのFactoryパターンは具象型のインスタンス化をカプセル化する。  
Factory Methodパターンは作成するオブジェクトをサブクラスに決定させることによってオブジェクト作成をカプセル化する。  
具象クラスをインスタンス化するコードがある場合、そこは頻繁に変化する部分である。
すべての作成コードを一つのオブジェクトやメソッドに配置することで、コードの重複を避け、保守を一か所に集約する。

* オブジェクトの作成は人生における現実
ファクトリコードにはオブジェクトをインスタンス化するための具象クラスを使う必要がある。
オブジェクトは作成する必要があり、そうしないとプログラムを作成することはできない。