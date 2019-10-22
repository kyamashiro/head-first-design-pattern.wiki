## Observerパターンとは
Observerパターンは、オブジェクト間の1対多の依存関係を定義し、あるオブジェクトの状態が変化するとそれに依存しているすべてのオブジェクトが自動的に通知され更新されるようにする。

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

```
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
測定値が変化されると表示要素に通知し測定値が更新されオブザーバでいろいろな処理を行う。
オブザーバは表示要素に必要な情報を取得するために、WeatherDataオブジェクトに自身を登録する。