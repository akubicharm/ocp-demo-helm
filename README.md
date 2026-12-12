# OCP Demo - Helm Charts

ArgoCD の App of Apps パターンで環境を構築します。


## 〓 環境構築の手順


作業の流れ

1. インストールのパラメータを編集
2. 親アプリのHelm Chartの values.yaml の作成
3. OpenShift GitOpsがインストールされていない場合は、最初に OpenShift Gitops をインストール
4. 構築対象の app_of_apps ディレクトリでインストールを実行


### 1. インストールパラメータを編集

複数複数のアプリケーションで同じ値を参照するので、最初に app_of_apps で利用する `values.yaml` をansibleで作成します。

- playbook : ansible_playbook.yaml
- 変数定義 : ansible_var.yaml
- jinja2 テンプレート : values.yaml.j2

環境固有の値の変更は、ansible_var.yaml を変更します。直接 values.yaml は編集しません。


#### テンプレート ansible_var_temlate.yaml をコピーして ansible_var.yaml を作成

```
cp ansible_var_template.yaml ansible_var.yaml
```

#### 参照先のGitRepositoryを変更する（必須ではない）

子アプリの Helm Chart の参照先を変更する場合は、以下のパラメータを変更します。

- ocp4_etx_app_platform_gitops_repo
- ocp4_etx_app_platform_gitops_repo_tag

#### デプロイ先の OpenShiftの Subdomain, api server を変更する

- r_openshift_subdomain
- r_openshift_api_server

values.yaml を編集せずにansible-playbook 実行時のパラメータで指定することも可能です。

```
ansible-playbook ansible_playbook.yaml -e "r_openshift_subdomain=apps.ocp.cluster.example.com r_openshift_api_server= api.ocp.cluster.example.com:443"
```

#### keycloakがインストール済みの環境の場合
RealmImportだけすれば良いので ansible_var.yaml の `ocp4_etx_app_platform_rhbk_install` を false に設定する。

#### noobaa (OpenShift Data Foundation) がインストール済みの場合
`ocp4_etx_app_platform_noobaa_install` を `false` に設定する。

AWS S3 を使う場合は、
`ocp4_etx_app_platform_noobaa_enable` を `false` に設定しインストールもbucketの作成も行わないようにする。


### 2. 親アプリ用 Helm Chart 用 values.yaml の作成

values.yaml.j2 から values.yaml を生成

```
ansible-playbook ansible_playbook.yaml
```

`app-of-apps_tpa/values.yaml` が作成されます。

values.yaml を編集せずにOpenShift のドメインなどをパラメータで変更したい場合は、ansible-playbook 実行時のパラメータで指定することも可能。

```
ansible-playbook ansible_playbook.yaml -e "r_openshift_subdomain=apps.rosa.rosa-wxkd4.8raa.p3.openshiftapps.com r_openshift_api_server= api.rosa-wxkd4.8raa.p3.openshiftapps.com:443"
```

### 3. OpenShift Gitops のインストール

```
cd openshift-gitops
helm template . | oc apply -f -
```

### 4. 構築対象の app-of-apps ディレクトリでインストールを実行

app-of-apps_XXX ディレクトリでインストールします。

デプロイ中の進捗状況は、ArgoCDのダッシュボードから確認できます。
- ArgoCD のユーザとパスワードの取得は、`openshift-gitops` プロジェクトの `openshift-gitops-cluster` シークレットを参照

## 〓 Red Hat Trusted Profile Analyzer のインストール

- 親アプリディレクトリ : app-of-apps_tpa

### 依存コンポーネント
- keycloak
- noobaa
- postgresql

```mermaid
C4Container
    title Red Hat Trusted Profile Analyzer (RHTPA) - Container Diagram

    Person(dev, "開発者 / DevSecOps", "SBOMの登録・脆弱性やVEXの検索・分析を行う")
    System_Ext(cicd, "CI/CD・IDE連携", "Red Hat Dependency Analytics (RHDA) / パイプライン")
    System_Ext(ext_feeds, "外部脆弱性データソース", "Red Hat CSAF/VEX, CVE, OSV, GitHub Advisories")

    System_Boundary(auth_boundary, "Identity & Access Management") {
        Container(keycloak, "Red Hat build of Keycloak", "OIDC / OAuth 2.0 IdP", "ユーザー認証(SSO)とAPIクライアントのトークン発行・認可管理")
    }
    System_Boundary(rhtpa_boundary, "Red Hat Trusted Profile Analyzer (RHTPA)") {
        Container(tpa_server, "TPA Server (API & Web UI)", "Rust / Web UI / REST API", "SBOMのアップロード・クエリ、脆弱性マッチング、Webコンソールを提供")
        Container(tpa_importer, "TPA Importer", "Rust Worker", "外部ソースからCVE・CSAF・VEX・OSVデータを定期取得して取り込む")
        Container(tpa_migrator, "Database Migration Job", "Kubernetes Job / CLI", "PostgreSQLのスキーマ初期化・マイグレーションを実行")
    }

    System_Boundary(db_boundary, "Database Infrastructure") {
        ContainerDb(postgres, "PostgreSQL", "PostgreSQL 15+", "SBOM、脆弱性、アドバイザリデータ、メタデータを永続化")
    }    


    %% ユーザー・外部システムからのアクセス
    Rel(dev, tpa_server, "ブラウザでアクセス・操作", "HTTPS")
    Rel(cicd, tpa_server, "SBOM登録・脆弱性分析APIを実行", "HTTPS / REST API")

    %% 認証・認可 (Keycloak)
    Rel(dev, keycloak, "ログイン認証 (OIDC)", "HTTPS")
    Rel(cicd, keycloak, "アクセストークン取得 (Client Credentials)", "HTTPS")
    Rel(tpa_server, keycloak, "OIDCディスカバリ・JWTトークン検証", "HTTPS")

    %% データベース連携 (PostgreSQL)
    Rel(tpa_server, postgres, "SBOM・脆弱性データの読み書き", "TCP / SQL (TLS)")
    Rel(tpa_importer, postgres, "取得したアドバイザリ・CVEデータの書き込み", "TCP / SQL (TLS)")
    Rel(tpa_migrator, postgres, "スキーマ定義の適用", "TCP / SQL (TLS)")

    %% 外部フィード連携
    Rel(tpa_importer, ext_feeds, "脆弱性・アドバイザリデータを定期取得", "HTTPS")

    UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

### インストール

#### 1. 「〓　環境構築の手順」セクションに記載の 1 〜 3 を実施

#### 2. インストール

```
cd app-of-apps_tpa
helm template . | oc apply -f -
```


#### 個別にインストールする場合
- keycloak : Keycloak

```
helm template . -s templates/keycloak.yaml | oc apply -f -
```

- noobaa : NooBaa (S3互換ストレージ)

```
helm temlate . -s templates/noobaa.yaml
```

- tpa : Trusted Profile Analyzer

```
helm template . -s templates/tpa.yaml
```
### 利用

Trusted Profile Analyzerの認証用 Keycloak に `Backstage` レルムが作成されます。
- ポータルへのログインは `Backstage` レルムに登録されたユーザで行います。
- API呼び出しをする場合は`Backstage` レルムの `tpa-cli` クライアントの Client ID と Client Secret を使って Token を取得して API を呼び出します。


## 〓 Tips

## Operator一覧の確認
```
oc get packagemanifests -n openshift-marketplace
```

### keycloak
- keycloakの管理者ユーザとパスワードは、keycloak プロジェクトの keycloak-initial-admin シークレットで確認

- keycloak に登録される一般ユーザ (realm import で作成されるユーザ）は、keycloak/values.yaml を確認

- realm import が正常に作成できても、keycloakにRealmが反映されない場合、Podを再起動
```
oc rollout restart statefulset/keycloak
```

### Helm コマンド

#### 個別にお試し
```
helm template . -s templates/<YAMLファイル> > wip.yaml
oc apply -f wip.yaml
```

#### 子アプリのYAML確認
```
helm template . -s templates/developer-hub.yaml > oya.yaml
JSON=$(yq -o json '.spec.source.helm.valuesObject' oya.yaml)

helm template ../developer-hub/backstage --set-json $JSON
```


##### 親アプリで Application が複数ある場合に番目の定義だけ取り出す方法
```
yq 'select(document_index == 1)' oya.yaml
```

```
helm template . -s templates/developer-hub.yaml > oya.yaml
JSON=$(yq 'select(document_index == 1)' oya.yaml | yq -o json '.spec.source.helm.valuesObject')
helm template ../developer-hub/backstage --set-json $JSON
```

#### Operatorのインストール
OperatorGroupがすでにある namespace にOperatorGroupを追加すると、Operatorのインストールに失敗する。

#### namespace が削除できない


NooBaa、Trusted Profile Anaylizer の削除が刺さることが多い。

- Finalizeを阻害しているオブジェクトを調べる
```
oc get namespace <PROJECT_NAME> -o jsonpath='{.status.conditions}' | jq .
```

- 阻害しているオブジェクトの Finalizer をnullにする
```
oc patch <RESOURCE_KIND>/<RESOURCE_NAME> -n <PROJECT_NAME> \
  -p '{"metadata":{"finalizers":null}}' --type=merge
```

- 最終手段は、NamespaceのFinalizerを強制解除する
