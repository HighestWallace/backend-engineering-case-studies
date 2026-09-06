# Dynamic Delivery Pricing Cache

> Production Backendの経験をもとに一般化したArchitecture事例です。組織名、内部名称、正確な規模は含みません。成果指標は公開可能と確認した概数だけを記載します。

## 日本語

### 1. 背景

動的な配送料を計算するBackendでは、店舗や配送条件に対応する料金ruleを高頻度で参照します。MySQLだけへ毎回問い合わせる構成では、繁忙時間帯のDB queryが増え、料金計算API全体の安定性にも影響します。

そこで、Goで実装した料金計算serviceにLocal CacheとRedisを組み合わせた二層Cacheを導入しました。対象は計算結果そのものではなく、動的配送料のrule dataです。

### 2. 担当範囲

担当範囲は、課題整理、Cache構造の設計、共通componentの実装、既存serviceへの導入、本番導入時の検証、および導入後の改善です。

Cache処理は共通componentへ隠蔽し、業務codeがLocal Cache、Redis、MySQLのread-through、再格納、更新手順を個別に実装しなくても利用できる形にしました。

### 3. Architecture

```mermaid
flowchart LR
    R[Request] --> G[Go Pricing Service]
    G --> L{Local Cache}
    L -->|hit| O[Pricing calculation]
    L -->|miss| C{Redis}
    C -->|hit| B[Fill Local Cache]
    B --> O
    C -->|miss| D[(MySQL)]
    D --> F[Fill Redis and Local Cache]
    F --> O

    D --> E[Database change event]
    E --> U[Versioned Redis updater]
    U --> C

    C --> X[Expiration event]
    X --> W[Refresh worker]
    W --> D

    P[Prewarming] --> C
    K[Distributed lock] --> F
    K --> U
```

### 4. 読み取りと更新

Read pathは次の順序です。

```text
Local Cache → Redis → MySQL
```

- Local Cacheはservice instance内の繰り返し参照を短い経路で処理する。
- Redisはinstance間で共有できるCacheとして利用する。
- MySQLは料金ruleのSource of Truthとして維持する。
- DB change eventを監視し、Redisのdataとversionを更新する。
- Redis expiration eventを独立したrefresh処理が受け取り、必要なruleをDBから再読込する。
- Local CacheはTTLによって更新dataへ追従する。

更新通知とTTLを組み合わせた理由は、Local Cacheを持つ各instanceへ強い同期を要求せず、短いstale windowとread性能のtrade-offを取るためです。

### 5. 集中回源の抑制

Cache missが同時発生すると、多数のrequestがMySQLへ到達する可能性があります。そのため、次の仕組みを組み合わせました。

- 繁忙期前に参照頻度の高いruleをprewarmする。
- Redis expirationを監視し、requestによるmissが集中する前にrefreshする。
- 同じ対象の再格納やrule更新が競合する箇所ではdistributed lockを利用する。
- Local CacheのTTLによりinstance内のDB/Redis accessをまとめる。

Distributed lockはCacheへの再格納だけでなく、同一料金ruleの更新競合や、同様の業務上の並行操作にも使用しました。

### 6. 技術判断

| Option | 判断 |
|---|---|
| MySQL only | 構造は単純だが、read集中をDBが直接受ける |
| Redis only | instance間共有は可能だが、全requestでnetwork hopが発生 |
| Local Cache only | 最速だが、instance間の更新追従が難しい |
| Local + Redis | read性能と共有性を両立できるが、更新・TTL・version設計が必要 |

この設計ではCache hit率だけでなく、DB QPS、更新後のdata freshness、refresh失敗、lock競合を分けて考える必要があります。

### 7. 結果

- 類似traffic windowの比較で、DB query/QPSを約88%削減しました。
- 繁忙期間のservice monitoring上、availability 99.99%以上を維持しました。

これらはteam/system levelの結果です。公開値は概数または下限値であり、traffic量、cluster規模、monitoring product、集計期間、元dataは公開しません。

### 8. 反省と次の改善

Event-driven refreshはrequest pathのDB負荷を抑えられる一方、更新event、expiration event、version、Local TTLという複数の状態を理解する必要があります。設計初期からCache freshnessとrefresh失敗を独立した指標として定義し、更新経路を定期的に検証できる仕組みを強める余地があります。
