EventBus はイベントを発火したり、HandlerList (= 各イベントのリスナー管理) を取得したりするインターフェースです。

Javadoc: https://siroshun09.github.io/Event4J/com/github/siroshun09/event4j/bus/EventBus.html

## インスタンス取得

`EventBus#newEventBus` または `new SimpleEventBus()` でインスタンスを作成できます。

どちらの方法も同じ動作をします (ただし `EventBus#newEventBus` の返り値はインターフェース)。

## 各メソッドの詳細

### EventBus#getHandlerList(Class<T extends Event>)

イベントクラスの HandlerList を取得します。

HandlerList は、EventBus インスタンス内で1つのイベントクラスにつき1つ作成されます。

HandlerList についての Wiki はこちら: TODO

### EventBus#unsubscribeAll(Key)

指定した Key で登録したリスナーをすべて解除します。

このメソッドは、作成済みの HandlerList すべてに対して `HandlerList#unsubscribeAll(Key)` を実行します。

なお、Key の実装についてはこちらを参照してください。(TODO)

### EventBus#callEvent(Event)

イベントを発火します。

発火されたイベントは、まずそのイベントクラスの HandlerList に渡されます。

その後、そのイベントクラスが拡張している上位のクラスの HandlerList にもイベントを渡します。

HandlerList の取得およびそのリスナーの呼び出し順は `イベントのクラス -> イベントクラスの直接のスーパークラス -> その直接のスーパークラス -> ... -> Event` です。

例) `Event` を拡張した `SampleEvent` と、それをさらに拡張した `SampleEvent2` が存在し、`EventBus#callEvent(new SampleEvent2())` が呼び出された場合、`SampleEvent2` -> `SampleEvent` -> `Event` の順でその HandlerList にイベントが渡される。

また、リスナーが処理している間に例外が発生した場合でも、 `Listener#handleException(T extends Event, Throwable)` を呼び出し、そのまま処理を続行します。