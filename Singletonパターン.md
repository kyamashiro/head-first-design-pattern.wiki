> Singletonパターンはクラスがインスタンスを一つしか持たないことを保証し、そのインスタンスをアクセスするグローバルポイントを提供する。

```php
<?php

class ChocolateBoiler
{
    private bool $empty;
    private bool $boiled;
    private static self $uniqueInstance;

    /**
     * privateコンストラクタなのでインスタンス化できずgetInstance()メソッドを通してインスタンスを作成する
     * ChocolateBoiler constructor.
     */
    private function __construct()
    {
        $this->empty = true;
        $this->boiled = false;
    }

    public static function getInstance(): self
    {
        if (!isset(self::$uniqueInstance)) {
            self::$uniqueInstance = new self();
        }

        return self::$uniqueInstance;
    }

    public function fill(): void
    {
        if ($this->isEmpty()) {
            $this->empty = false;
            $this->boiled = false;
            echo "容器を満たす\n";
        } else {
            echo "容器は満タンです\n";
        }
    }

    public function drain(): void
    {
        if (!$this->isEmpty() && $this->isBoiled()) {
            $this->empty = true;
            echo "空にする\n";
        } else {
            echo "容器が空か未沸騰です\n";
        }
    }

    public function boil(): void
    {
        if (!$this->isEmpty() && !$this->isBoiled()) {
            $this->boiled = true;
            echo "沸騰させる\n";
        } else {
            echo "容器が空か沸騰済みです\n";
        }
    }

    private function isEmpty(): bool
    {
        return $this->empty;
    }

    private function isBoiled(): bool
    {
        return $this->boiled;
    }
}
```

```php
<?php

$boiler = ChocolateBoiler::getInstance();
$boiler->fill();
$boiler->boil();

$boiler = ChocolateBoiler::getInstance();
$boiler->fill();
$boiler->boil();
$boiler->drain();

容器を満たす
沸騰させる
容器は満タンです
容器が空か沸騰済みです
空にする
```
