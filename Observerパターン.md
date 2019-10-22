## Observerパターンとは
> Observerパターンは、オブジェクト間の1対多の依存関係を定義し、あるオブジェクトの状態が変化するとそれに依存しているすべてのオブジェクトが自動的に通知され更新されるようにする。

ObserverパターンではPublisherをサブジェクトと呼び、Subscribeをオブザーバと呼ぶ。
サブジェクトは状態を保持し制御(支配)するオブジェクト。一方で、オブザーバは状態を持たないが状態を使用できる。
オブザーバは多数存在しサブジェクトの状態が変化した際に通知してもらう。
Observerパターンはサブジェクトとオブザーバが疎結合となるオブジェクト設計を提供する。

## 疎結合設計の威力
1. サブジェクトがオブザーバについて知っているのはObserverインターフェースを実装しているということだけ。  
インターフェースに依存しているので、サブジェクトはオブザーバについて具体的なことを知ることは一切ない。  

1. 新しいオブザーバクラスを作ってもサブジェクトクラスを変更する必要がない。  
Observerインターフェースを実装した新しいクラスを作るだけでよい。  

1. サブジェクト･オブザーバのどちらを変更しても他方に影響を与えない  
お互いがインターフェースを満たしている限り、自由に変更できる。  

## 設計原則
相互にやり取りするオブジェクト間には、疎結合設計を使用するようにする。

## 動き

```php
// サブジェクト
$weatherData = new WeatherData();
// オブザーバにサブジェクトを注入
$currentDisplay = new CurrentConditionDisplay($weatherData);
$statisticsDisplay = new StatisticsDisplay($weatherData);
// サブジェクトの状態が更新されると連動してサブジェクトに登録されたオブザーバに通知が送られる
$weatherData->setMeasurements(27.0, 65, 30.4);
// オブザーバの削除
$weatherData->removeObserver($currentDisplay);
$weatherData->notifyObservers();
```

この場合、サブジェクトはWeatherDataであり、CurrentConditionDisplayやStatisticsDisplayの表示要素がオブザーバである。

```php
<?php

namespace Observer;

class CurrentConditionDisplay implements Observer, DisplayElement
{
    private float $temperature;
    private float $humidity;
    private Subject $weatherData;

    /**
     * CurrentConditionDisplay constructor.
     * @param Subject $weatherData
     */
    public function __construct(Subject $weatherData)
    {
        $this->weatherData = $weatherData;
        $weatherData->registerObserver($this);
    }

    public function display(): void
    {
        echo "現在の気象状況:温度{$this->temperature}度 湿度{$this->humidity}%\n";
    }

    public function update(float $temperature, float $humidity, float $pressure): void
    {
        $this->temperature = $temperature;
        $this->humidity = $humidity;
        $this->display();
    }
}
```

オブザーバは表示要素に必要な情報を取得するためにコンストラクタでWeatherDataサブジェクトを登録する。

```php
<?php

namespace Observer;

/**
 * Class WeatherData
 */
class WeatherData implements Subject
{
    /**
     * @var Observer[]
     */
    private array $observers;
    /**
     * @var float
     */
    private float $temperature;
    /**
     * @var float
     */
    private float $humidity;
    /**
     * @var float
     */
    private float $pressure;

    /**
     * WeatherData constructor.
     */
    public function __construct()
    {
        $this->observers = [];
    }

    /**
     * WeatherDataの値の変化をオブザーバに伝えるためサブジェクトに登録する
     * @param Observer $observer
     */
    public function registerObserver(Observer $observer): void
    {
        $this->observers[] = $observer;
    }

    /**
     * @param Observer $observer
     */
    public function removeObserver(Observer $observer): void
    {
        foreach ($this->observers as $index => $observers) {
            if ($observers === $observer) {
                unset($this->observers[$index]);
            }
        }
    }

    /**
     * オブザーバに通知する
     */
    public function notifyObservers(): void
    {
        foreach ($this->observers as $observer) {
            $observer->update($this->temperature, $this->humidity, $this->pressure);
        }
    }

    /**
     * 気候状態をセットする
     * オブザーバを登録した状態で気候状態をセットするとオブザーバに通知される
     * @param float $temperature
     * @param float $humidity
     * @param float $pressure
     */
    public function setMeasurements(float $temperature, float $humidity, float $pressure): void
    {
        $this->temperature = $temperature;
        $this->humidity = $humidity;
        $this->pressure = $pressure;
        $this->measurementsChanged();
    }

    /**
     * 更新された設定値が設定されたら通知を送る
     */
    private function measurementsChanged(): void
    {
        $this->notifyObservers();
    }
}
```

測定値が変化する(setMeasurementsメソッド)とWeatherDataに登録されたオブザーバのupdateメソッドを使用してオブザーバ側で必要な処理を行う。