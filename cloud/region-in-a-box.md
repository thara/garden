# Cloud Region-in-a-box と GDC air-gapped まとめ

## このドキュメントについて

Google AI との一連の質疑（Region-in-a-box、GDC air-gapped の内部構造、VM とパッチ運用、Google・Oracle・AWS の設計思想比較）を 1 本に整理したメモ。（内容は AI の回答がベースで、一部は公式情報で裏取り済み）

当初要確認としていた点の裏取り結果（2026年12月11日時点の公開情報）。

- 国内パートナー（一部確認済み）：NTTデータは2025年7月からリセールパートナーとして販売し、2026年11月に国内で初めてインフラ運用（IO）パートナー要件を満たした（[NTTデータ発表](https://www.nttdata.com/global/ja/news/topics/2026/111301)）。KDDI もソブリン向けに提供している（[@IT](https://atmarkit.itmedia.co.jp/ait/articles/2604/06/news107.html)）。NEC が運用を担うという情報は見つからず、要確認
- AWS Dedicated Local Zones（確認済み）：親リージョンにつながる Local Zone の専有版で、リージョンへの接続や運用は AWS が管理する（[AWS FAQ](https://aws.amazon.com/dedicatedlocalzones/faqs/)）。米政府向けの隔離リージョンとは別物。隔離リージョン側の仕組みは要確認
- GDC Connected（誤りと確認）：「他社クラウド上でも動く」は誤り。Google が用意・保守する専用ハードを顧客拠点に置く製品で、コントロールプレーンはその機器上で動き、Google Cloud から切断されてもワークロードは動き続ける（[公式ドキュメント](https://docs.cloud.google.com/distributed-cloud/edge/latest/docs/how-it-works)）。本文にはこの誤った記述を載せていない
- Azure Local の切断運用（確認済み）：disconnected operations は2026年2月に一般提供が始まった（[Microsoft 発表](https://blogs.microsoft.com/blog/2026/02/24/microsoft-sovereign-cloud-adds-governance-productivity-and-support-for-large-ai-models-securely-running-even-when-completely-disconnected/)）

## Region-in-a-box とは

パブリッククラウドの「リージョン」（独立したクラウド拠点と機能群）を、企業の自社データセンターや特定拠点に丸ごと持ち込むオンプレミス向けクラウド構築モデル。代表例は Oracle の [OCI Dedicated Region](https://www.oracle.com/jp/cloud/cloud-at-customer/dedicated-region/)。

**主な特徴とメリット**

- パブリッククラウドとプライベート制御の両立：クラウドのサービスと運用性を使いながら、データの保管場所・セキュリティ・コンプライアンスを自社管理下に置ける
- 低遅延とデータ主権：自社拠点や国内に配置でき、通信遅延を抑え、法規制やデータ主権の要件を満たしやすい
- 運用負荷の軽減：基盤の構築・運用をベンダーと分担・委託でき、クラウド基盤をゼロから作る必要がない

**主な利用シーン**：金融・官公庁など規制の厳しい業界、機密データ、大規模 AI や基幹システムを自社拠点の近くで動かしたいケース。

**類義の表現**：オンプレミス型クラウド、専用リージョン、分散クラウド（Distributed Cloud）、Cloud-in-a-box。

## 主要クラウド事業者のオンプレミス展開モデル

AWS・Google Cloud・Azure にも同様のモデルはあるが、リージョンを丸ごと再現する「フルスタック型」か、リージョンの一部機能を拠点へ延ばす「エッジ・ハイブリッド型」かで設計が分かれる。

| 事業者 | 主なサービス | 提供形態・特徴 | エアギャップ（完全切断）対応 |
| --- | --- | --- | --- |
| Oracle | OCI Dedicated Region / Oracle Alloy | パブリック OCI とほぼ同じ全サービスを自社 DC に構築（最小 3 ラック〜）。最も文字通りの Region-in-a-box | 限定的（基本は OCI 管理網と接続） |
| Google Cloud | [Google Distributed Cloud（GDC）](https://cloud.google.com/distributed-cloud) | 専用ハードとソフトを自社 DC に導入。マネージド型の Connected と完全隔離型の Air-gapped | 対応（Air-gapped はインターネット完全非接続で稼働） |
| AWS | AWS Outposts / Dedicated Local Zones | Outposts は親リージョンと接続して一部サービスを拡張。Dedicated Local Zones は顧客指定拠点に AWS が専用区画を構築・運用 | 限定的（親リージョン接続が前提） |
| Microsoft Azure | [Azure Stack Hub](https://azure.microsoft.com/en-us/products/azure-stack/hub) / Azure Local | 認定ハード上で Azure の IaaS/PaaS を稼働。独立志向の Stack Hub と、ハイブリッド向けの Azure Local | 対応（切断環境での運用に対応） |

**選び方の目安**

- リージョン機能の再現度重視 → Oracle（200 以上のサービスをそのまま持ち込める）
- 完全遮断や AI・コンテナ基盤重視 → Google GDC Air-gapped / Azure Stack Hub（国家安全保障・防衛など）
- 既存クラウドとの連携・低遅延重視 → AWS Outposts（親リージョンを母艦に、工場や拠点の近くへ計算資源を置く）

## GDC air-gapped のアーキテクチャ

GDC air-gapped は、Google Cloud と同じ設計思想（Organization / Project / IAM / API）を、オンプレミス内の Kubernetes 基盤上で独自に再現している。IAM もコントロールプレーン API も、すべてローカルの専用ハードウェア内で完結する。

### 全体像

- 基盤：パブリック版は Borg などの巨大な独自分散システム上。air-gapped は Kubernetes を基盤とするコントロールプレーン（KRM: Kubernetes Resource Model）
- 提供形態：専用ラック構成（GDC air-gapped Racks）か、持ち運べる小型アプライアンス（GDC air-gapped Appliance）
- 管理ツール：gcloud や Cloud Console の代わりに、gdcloud CLI、ローカルの GDC コンソール、kubectl

### IAM（認証・認可）

- 認証：Google アカウントや Cloud Identity は使えない。閉域網内の企業 IdP（OIDC / SAML 2.0 対応の Keycloak、AD 連携基盤など）とフェデレーション
- 認可：権限は Kubernetes カスタムリソース（IAMRoleBinding 等）で管理。Organization / Project へのロール継承モデルはパブリック版と同じ。クラスタ内は標準の Kubernetes RBAC と連携
- ワークロード認証：ProjectServiceAccount がローカル発行の ECDSA 鍵ペアでトークンを取得

### コントロールプレーン API

- \*.googleapis.com や Service Control API は存在せず、ローカルの Kubernetes API 拡張として再実装
- プロジェクト作成・ネットワーク・ストレージなどはほぼすべて CRD。gdcloud やコンソールの操作は、裏側で Kubernetes API サーバーへのマニフェスト apply
- マルチゾーン構成では、組織・IAM を扱う Global API server と、各拠点のコンピュート・ストレージを扱う Zonal Management API server に分かれる
- 監査ログはローカルストレージ（WORM バケット等）。暗号鍵はラック内蔵の物理 HSM やローカル KMS で管理

### パブリック Google Cloud との比較

| 項目 | パブリック Google Cloud | GDC air-gapped |
| --- | --- | --- |
| 管理コンソール / CLI | Cloud Console / gcloud | ローカル GDC Console / gdcloud / kubectl |
| ユーザー認証基盤 | Google アカウント / Cloud Identity | 閉域網内の外部 IdP（OIDC / SAML 2.0） |
| IAM の実装 | Google グローバル IAM サービス | ローカル KRM（IAMRoleBinding 等）＋ K8s RBAC |
| コントロールプレーン API | \*.googleapis.com（REST / gRPC） | ローカルの Kubernetes API 拡張 |
| 鍵管理 | Cloud KMS（Google 管理） | ローカル KMS ＋ 内蔵/外部 HSM |

## GDC air-gapped の VM とメンテナンス

VM は KubeVirt ベースで、Kubernetes のカスタムリソースと実体の KVM プロセスをコントロールプレーンが紐づける。パッチは「物理メディアでの持ち込み＋ローカルレジストリ経由のローリング更新」で当てる。

### VM の仕組み（K8s の上で VM が動く逆転構造）

一般的な「VM の上に Kubernetes」ではなく、ベアメタル上の OS に直接 Kubernetes を入れ、そのリソースとして VM を動かす（[VM Runtime on GDC](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vm-runtime/overview)）。

- 実体は KVM プロセス：VirtualMachine リソースを作ると、コントローラーが物理ノード上に Pod を起動し、その中で KVM/QEMU としてゲスト OS を立ち上げる
- 性能：ハードウェアの仮想化支援機能を直接使うため、コンテナに包まれていてもネイティブに近い
- 統合管理：仮想ディスクや仮想 NIC もカスタムリソース（VirtualMachineDisk、Network）。コンテナも VM も同じ API・IAM・ネットワークポリシーで管理できる
- 注意：ライブマイグレーションに非対応のため、ホスト保守に備えて複数ゾーンでのアプリ側冗長化が推奨

### パッチ・アップグレードの流れ

1. バンドル取得：インターネット接続の別端末から、専用ポータル経由で OS・コンテナイメージ・パッチ一式をダウンロード
2. 持ち込みと検証：ポータブルストレージで閉域網へ物理的に搬入し、SHA256 チェックサム等で改ざんを確認
3. ローカルレジストリへインポート：環境内の Artifact Registry に取り込む
4. 宣言的なローリング更新：Infrastructure Operator がアップグレード用リソースを適用（またはメンテナンスウィンドウを設定）すると、各ノードのホスト OS とクラスタが順に更新される

運用は Google、信頼できるパートナー、またはその組み合わせが担い、運用者の国籍やクリアランスも指定できる（[製品ページ](https://cloud.google.com/distributed-cloud-air-gapped)）。国内では NTTデータが2026年11月に初めてインフラ運用パートナー要件を満たした。

## Google 開発者が直面する再実装の壁

パブリック前提で作られたサービスを小さく切り出し、Kubernetes 上で作り直すには大きなエンジニアリング負荷がかかる。その結果、GDC air-gapped のサービスは全機能ではなく、需要の高いもの（Kubernetes、VM、ストレージ、DB、Vertex AI / Gemini 推論基盤など）に絞られている。

- 社内専用基盤が使えない：Borg（クラスタ管理）、Spanner（分散 DB）、Stubby（RPC）、GSLB（負荷分散）への依存を断ち、PostgreSQL、Envoy、KRM などオープンな仕組みに置き換える必要がある
- 無限のリソースを前提にできない：最小構成は数ラック、Appliance はトランクケース数個分。そこにコントロールプレーン・DB・AI 推論まで詰め込むため、極限の軽量化が必要
- デバッグとテストの過酷さ：顧客のセキュリティエリア内にあるため、Google の開発者も本番ログを見られない。擬似エアギャップ環境で「数ヶ月放置しても壊れない」ことを検証し続ける必要がある

## Google・Oracle・AWS の設計思想比較

違いは「自社のパブリック基盤をどれだけそのまま（あるいは作り直して）顧客拠点に持ち込むか」。Google は K8s 上の再実装、Oracle は完全クローン、AWS は独自ハード（Nitro）による拡張という異なる道を選んだ。

| 比較軸 | Google（GDC air-gapped） | Oracle（OCI Dedicated Region） | AWS（Outposts 等） |
| --- | --- | --- | --- |
| 設計思想 | K8s 上でのモダン再実装型 | パブリック基盤の完全コピー型 | 独自ハードウェア拡張型（Nitro） |
| コントロールプレーン | 顧客ラック内の K8s 上に再構築（KRM） | 顧客ラック内に OCI 本番管理基盤を丸ごと構築 | 原則として親リージョン側に依存 |
| VM の仕組み | ベアメタル K8s 上の KubeVirt（KVM） | OCI 本番と同じベアメタル / KVM 基盤 | AWS Nitro System（専用 ASIC 搭載サーバー） |
| サービス範囲 | 厳選（GKE、VM、DB、Vertex AI 等） | パブリック OCI のほぼ全サービス（150〜200 以上） | EC2、EBS、EKS、RDS などコア中心 |
| 最小構成 | ラック型または小型アプライアンス | 最小 3 ラック〜 | 1 ラック（またはサーバー 1〜2 台）〜 |
| 開発側の苦労 | Borg 等を切り離し K8s で作り直す | 巨大な管理基盤を小さな箱に詰める | 親リージョンとの通信断時にデータプレーンを維持する |

### 各社のトレードオフ

- **Oracle**：後発としてクラウドをゼロから設計し、リージョン全体をパッケージ化。新機能が数週間で専用リージョンにも届くが、管理基盤が重く、スペース・電力・コストのハードルが高い
- **AWS**：Nitro カードがネットワーク・ストレージ・セキュリティ処理を肩代わりし、リソースをほぼ全て EC2 に使える。小さく始められるが、完全切断環境では原則動かない（米政府向けの隔離リージョンは例外）
- **Google**：Borg は巨大かつ特殊で持ち出せないため、Kubernetes を新しい OS と見なして作り直した。初期コストは大きいが、大規模ラックから小型アプライアンスまで同じソフトが動く柔軟性とエッジ適性を得た

## まとめ

- Region-in-a-box はパブリッククラウドのリージョンを自社拠点へ持ち込むモデル。最も文字通りなのは OCI Dedicated Region
- 完全切断（エアギャップ）で動くのは主に GDC air-gapped と Azure Stack Hub 系。AWS Outposts は親リージョン接続が前提
- GDC air-gapped は IAM・API・VM まですべて Kubernetes（KRM・KubeVirt）上に再実装され、更新は物理メディアで持ち込む
- 3 社の違いは歴史と強みの反映：Oracle は後発ゆえのパッケージ化、AWS は独自半導体と親リージョン、Google は K8s への作り変え

## 参考リンク

- [GDC air-gapped API の概要](https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/apis/apis-overview?hl=ja)
- [GDC air-gapped セキュリティ](https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/security)
- [GDC air-gapped IAM の概要](https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/platform/pa-user/iam/iam-overview)
- [GDC air-gapped 認可とアクセス制御](https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/get-started/authorization-access-control?hl=ja)
- [GDC air-gapped 概要](https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/overview)
- [GDC air-gapped VM の紹介](https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/application/ao-user/vms/vm-introduction?hl=ja)
- [VM Runtime on GDC の概要](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/bare-metal/docs/vm-runtime/overview)
- [GDC air-gapped サービス規約](https://cloud.google.com/terms/gdcag/services)
- [Google Distributed Cloud air-gapped 製品ページ](https://cloud.google.com/distributed-cloud-air-gapped)
- [OCI Dedicated Region](https://www.oracle.com/jp/cloud/cloud-at-customer/dedicated-region/)
- [Azure Stack Hub](https://azure.microsoft.com/en-us/products/azure-stack/hub)
- [Qiita: GDC air-gapped 解説記事](https://qiita.com/Skin225/items/7dc1ccdf9501ee5fe8dc)
