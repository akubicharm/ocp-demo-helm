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
RealmImportだけすれば良いので ansible_var.yaml の `ocp4_etx_app_platform_rhbk_installed` を true に設定する。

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
