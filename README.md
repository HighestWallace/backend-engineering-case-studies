# Backend Engineering Case Studies

Production Backendで扱った問題を、公開可能な技術要素だけで再構成したArchitecture事例集です。組織や個人の紹介ではなく、設計判断、data flow、failure mode、段階導入、振り返りを説明することを目的としています。

## Case studies

- [Dynamic delivery pricing cache](docs/dynamic-delivery-pricing-cache.md)
- [Assessment search migration](docs/rider-assessment-search-migration.md)
- [Workflow retry and idempotency](docs/workflow-retry-idempotency.md)

## Topics

| Case | Main topics |
|---|---|
| Dynamic delivery pricing cache | Go, Local Cache, Redis, MySQL, versioning, prewarming, distributed lock |
| Assessment search migration | Go, MySQL, Elasticsearch, MQ, idempotent upsert, reconciliation, gray rollout |
| Workflow retry and idempotency | Persistent state machine, bounded retry, idempotency, manual recovery |

## Disclosure boundary

このrepositoryには、次の情報を含めません。

- 会社名、所在地、在籍期間、氏名、連絡先などの識別情報。
- 内部service、repository、table、index、MQ、workflow platformの名称。
- Source code、database schema、dashboard、screenshot、log、production data。
- 正確なtraffic、data量、cluster構成、絶対latency、測定期間。

Diagramは設計上の責務とdata flowを説明する概念図であり、特定企業の内部Architectureを再現するものではありません。

公開可能と確認済みの概数として、DB query/QPSの約88%削減、繁忙期のavailability 99.99%以上、検索API latencyの約半減、複数workflow全体で六systemとの連携だけを記載します。これらの測定条件や内部system名は公開しません。

## Verification

公開前に以下を実行します。

```bash
python3 scripts/publication_check.py
```
