# Rider Assessment Search Migration

> Production Backendの経験をもとに一般化したArchitecture事例です。組織名、内部名称、正確な規模は含みません。成果指標は公開可能と確認した概数だけを記載します。

## 日本語

### 1. 背景

配達員の評価recordを、複数の業務条件で組み合わせて検索するAPIがありました。条件数、data量、sortとpaginationの組み合わせが増えるにつれ、MySQL queryの最適化だけでは安定したresponse timeを維持しにくくなりました。

MySQLはtransactionと正しい業務状態の管理に適している一方、多数の検索条件を組み合わせるread patternをすべて同じschemaで処理すると、index数、write cost、query planの複雑さが増えます。

### 2. 担当範囲

担当範囲は、既存SQLとaccess patternの分析、Elasticsearchを用いるread modelの設計、indexing flowの実装、history dataのbackfill、data検証、gray rollout、本番導入確認です。

### 3. Architecture

```mermaid
flowchart LR
    Q[Complex query request] --> A[Go Query API]
    A --> G{Gray routing}
    G -->|legacy| M[(MySQL)]
    G -->|new read path| E[(Elasticsearch)]

    M --> B[Full backfill]
    B --> E

    M --> C[Change event]
    C --> MQ[Message queue]
    MQ --> U[Versioned idempotent upsert]
    U --> E

    M --> R[Reconciliation job]
    E --> R
    R --> X[Difference detection and repair]
```

### 4. Data flow

1. MySQLをSource of Truthとして維持する。
2. 既存の評価recordをfull backfillして初期indexを構築する。
3. Backfill中と本番導入後の変更をMQ経由でincrementalに反映する。
4. Event versionを確認し、Elasticsearchへidempotent upsertする。
5. MySQLとElasticsearchを定期的に照合し、欠落や差分を修復する。
6. Data一致性を確認しながらquery trafficを段階的に切り替える。

### 5. 重複・乱序・欠落

MQによる非同期同期では、少なくとも次のfailure modeを考慮する必要があります。

| Failure | Handling |
|---|---|
| Duplicate event | Idempotent upsertで同じ変更を重複適用しない |
| Out-of-order event | Versionを比較し、古いeventで新しい状態を上書きしない |
| Missing/delayed event | Periodic reconciliationで差分を検出する |
| Backfill中のupdate | Incremental streamを併用し、切替前に追いつきを確認する |
| New query regression | Gray routingを戻し、MySQL read pathを維持する |

### 6. なぜMySQLを置き換えないのか

Elasticsearchは複雑なfilter、sort、searchに適していますが、業務transactionの正しさを管理するSource of Truthとして使用したわけではありません。

```text
MySQL: authoritative business state
Elasticsearch: asynchronous searchable projection
```

この境界により、検索性能を改善しながら、業務更新のtransaction modelを維持しました。

### 7. 移行判断

| Option | Trade-off |
|---|---|
| SQL/index tuning only | 運用componentは増えないが、複雑な条件とsortで限界がある |
| Denormalized MySQL table | Queryは単純化できるが、同期tableとindex maintenanceが必要 |
| Elasticsearch read model | Query flexibilityが高いが、eventual consistencyとreconciliationが必要 |

Migration前にSQL plan、index、返却行数、sort、data distributionを確認し、DB最適化だけではなくread patternに合うstorageを選びました。

### 8. 結果

評価recordの複雑条件検索APIについて、移行前後のend-to-end response timeを比較し、処理遅延を約半分に削減しました。

公開資料ではdata量、具体的なlatency値、index mapping、MQ productは記載しません。

### 9. 反省と次の改善

検索を速くする代わりに、非同期indexの観測と修復責任が増えます。Query latencyだけでなく、event lag、version conflict、reconciliation difference、gray route比率を一つの移行dashboardとして設計することが重要です。
