# Workflow Retry and Idempotency

> Production Backendの経験をもとに一般化したArchitecture事例です。組織名と内部名称は含みません。接続先の数は公開可能と確認した全体概数だけを記載します。

## 日本語

### 1. 背景

配達員評価recordのlifecycle、reward/penaltyの実行、配送taskのsettlementなどでは、一つの業務操作が複数serviceの状態変更を必要とします。複数のworkflowを合計すると六つのsystemと連携していましたが、すべてのworkflowが毎回六systemを通るわけではありません。

Network timeoutや一時的なdownstream errorが発生したとき、単純に最初からやり直すと、rewardの重複、同じ状態変更の再実行、途中状態の不整合につながります。

### 2. 担当範囲

担当範囲は、Goの業務serviceと既存の共通workflow engineの接続、workflow step、状態遷移、downstream API contract、idempotency、retry、異常時の通知、本番導入時の検証です。

Engine自体を新規開発したのではなく、既存の共通基盤上で業務workflowを設計・実装した事例です。

### 3. Architecture

```mermaid
flowchart LR
    R[Business request] --> I[Idempotency guard]
    I --> W[Shared workflow engine]
    W --> S[(Persistent state machine)]
    S --> A[Assessment step]
    S --> B[Reward / penalty step]
    S --> C[Settlement step]
    A --> Q[Service API or MQ]
    B --> Q
    C --> Q

    Q -->|success| N[Advance state]
    Q -->|retryable failure| T[Bounded backoff retry]
    T --> Q
    T -->|retry exhausted| H[Alert and manual intervention]
```

### 4. Idempotency model

Idempotencyはrequest IDだけでなく、次の組み合わせで判断しました。

```text
Business document ID
+ Operation type
+ Operation allowed by current state
```

例えば同じ業務単IDとoperationが再送されても、現在状態で既に完了済み、または許可されない遷移であれば再実行しません。この方法により、network timeout後に呼び出し側が結果を判断できず再送した場合も、重複した業務効果を避けます。

### 5. Retry policy

Errorは一律にretryせず、再試行可能性と上限を持たせます。

| Situation | Behavior |
|---|---|
| Temporary network/downstream error | 上限付きbackoff retry |
| Duplicate request | 現在状態とoperationを確認し、重複適用しない |
| Invalid state transition | 実行を拒否し、状態を保持する |
| Retry limit reached | Workflow状態を保持し、alert後にmanual intervention |
| Earlier step already succeeded | 自動rollbackを仮定せず、状態を保持して継続またはmanual対応 |

### 6. Why not claim automatic compensation

この事例では、全stepに対する自動の逆操作を実装したと説明しません。Reward、assessment、settlementには単純に元へ戻せないoperationがあるため、成功済み状態を記録し、失敗stepを有限回retryし、解決しない場合は人が状態を確認する設計でした。

したがって、公開文書では「Saga compensation」や「exactly-once transaction」とは表現しません。実際に保証するのは、persistent state、idempotent operation、bounded retry、manual recoveryを組み合わせた最終状態の保護です。

### 7. 設計・検証観点

- 同一業務操作が短時間に複数回送信される。
- Downstreamは成功したが、responseだけがtimeoutする。
- Workflow途中でprocessが再起動する。
- Messageが重複または遅延する。
- Retry上限へ到達し、人の確認が必要になる。
- 現在状態では許可されないoperationが到着する。

各stepの開始、成功、失敗、retry count、最終状態を追跡できることを重視しました。

### 8. 結果

同じ業務操作の再送や部分失敗が発生しても、同じreward/penalty/settlement処理を重複実行せず、不正な状態遷移を防ぐworkflowを構築しました。

この結果は定性的に説明し、未確認の成功率や障害削減率は追加しません。

### 9. 反省と次の改善

Manual interventionを安全に行うには、単にalertを出すだけでなく、どのstepまで成功したか、次に許可されるoperationは何か、再実行した場合に何が起きるかを運用者が確認できる必要があります。Workflowの技術設計と同じ程度に、状態可視化とrecovery procedureが重要です。
