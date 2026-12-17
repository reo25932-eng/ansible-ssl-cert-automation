# ansible-ssl-cert-automation

**もう証明書更新で焦らない！VS Code × Ansible によるSSL証明書一括自動化**

複数台のWebサーバーに対するSSL証明書・秘密鍵の更新作業を、手作業から **Ansible による自動化（IaC）** へ移行するための提案・検証リポジトリです。  
作業時間の大幅な短縮だけでなく、**事前チェック・自動バックアップ・自動ロールバック** と **Ansible Vault（AES-256暗号化）** により、手作業よりも高い安全性と属人化の解消を実現します。

---

## 📄 発表資料（プレゼンスライド）

本プロジェクトの提案資料・経営層／情シス向けの説明スライドは以下に含まれています。

* [`docs/VS_Code_×_Ansible_証明書更新自動化.pptx`](docs/VS_Code_×_Ansible_証明書更新自動化.pptx)

---

## 🎯 背景と課題

| 課題 | 具体的な内容 |
| :--- | :--- |
| **台数が多い** | サーバー1台ずつSSHログインし、ファイル転送・権限設定・再起動を繰り返す必要がある |
| **ミスが許されない** | 秘密鍵の取り違えやパーミッション設定漏れ（`chmod 600` 忘れ）で即サービス停止・セキュリティ事故につながる |
| **管理の属人化** | 「どのサーバーにどの鍵が入っているか」「誰がいつ変更したか」が担当者しか分からない |
| **更新頻度の増加** | 業界全体でSSL証明書の有効期限が短縮傾向にあり、手動運用はいずれ限界を迎える |

---

## 🏗️ 解決策とアーキテクチャ

**VS Code × Ansible** を使用し、対象サーバーへの追加ソフトインストール不要（**エージェントレス**・標準SSHのみ利用）で一括配布・検証・再起動を行います。

```mermaid
flowchart LR
    A[VS Code<br/>手順書・Playbook管理] --> B[Ansible<br/>自動実行エンジン]
    B -->|SSH / 暗号化通信| C[web01<br/>Nginx]
    B -->|SSH / 暗号化通信| D[web02<br/>Nginx]
    B -->|SSH / 暗号化通信| E[...全Webサーバー]
```

### Before / After 比較

| 観点 | Before（手作業での更新） | After（VS Code × Ansible） |
| :--- | :--- | :--- |
| **作業手順** | TeraTerm等で1台ずつSSH → SCP転送 → `chmod` → `systemctl reload` | コマンド1つで全サーバーへ一斉反映 |
| **所要時間（目安）** | 約1〜2時間（10台想定） | 約10秒（※目標・試算値） |
| **秘密鍵の保管** | ローカルフォルダに平文で散在 | **Ansible Vault（AES-256）** で暗号化 |
| **アクセス権限** | 手作業による設定漏れリスクあり | コードで `0600` を強制（ミスゼロ） |
| **本番サーバー影響** | なし | 追加ソフト不要（既存のSSH通信のみ） |
| **変更履歴・監査** | 誰が何をしたか追えない | ドライラン（`--check`）＋ Gitで履歴管理 |

---

## 🛡️ 3段階の安全網（自動切り戻し設計）

万が一、証明書や秘密鍵に不備があってもサービス停止や二次災害を防ぐため、Playbook（`playbooks/deploy_certs.yml`）に3つの安全装置を組み込んでいます。

1. **事前構文チェック（反映前防止）**  
   Webサーバーを再起動する前に `nginx -t` を自動実行し、エラーがあれば本番反映の手前でストップします。
2. **上書き前の自動バックアップ（`backup: yes`）**  
   ファイルを上書きする直前に、既存の証明書・秘密鍵をサーバー内に自動で退避します。
3. **失敗時の自動ロールバック（`block` / `rescue`）**  
   構文チェック等でエラーが発生した場合、退避したバックアップから自動で元の状態へ復元します。

---

## 📁 ディレクトリ構成

```text
ansible-ssl-cert-automation/
├── docs/
│   └── VS_Code_×_Ansible_証明書更新自動化.pptx  # 提案プレゼン資料
├── files/                                      # 検証用ダミー証明書・暗号化済み秘密鍵
├── inventory/
│   └── hosts.ini                               # 検証用サーバー定義
├── lab/
│   └── docker-compose.yml                      # ローカル検証用Docker環境
├── playbooks/
│   └── deploy_certs.yml                        # 自動ロールバック付き配布Playbook
├── ansible.cfg                                 # Ansible基本設定
└── README.md
```

---

## 🚀 ローカル検証手順（Docker × WSL 2）

### 前提条件
* Windows + WSL 2（Ubuntu 等）
* Docker Desktop（WSL Integration 有効）
* VS Code（WSL / Ansible / Docker 拡張機能）

### 1. 検証用コンテナ（擬似サーバー）の起動

```bash
cd lab
docker compose up -d --build
cd ..
```

### 2. 疎通確認

```bash
ansible all -i inventory/hosts.ini -m ping
```

### 3. ドライラン（事前シミュレーション）

本番反映前に、どのサーバーにどのような変更が入るかを確認します。

```bash
ansible-playbook -i inventory/hosts.ini playbooks/deploy_certs.yml --check --diff
```

### 4. 証明書の一括配布（正常系）

```bash
ansible-playbook -i inventory/hosts.ini playbooks/deploy_certs.yml
```

---

## 🔒 セキュリティ・公開上の注意

* 本リポジトリには、実運用のドメイン名・IPアドレス・本物のSSL証明書および秘密鍵は一切含まれていません。
* 検証には `openssl` で生成したダミーの自己署名証明書のみを使用します。
* Ansible Vault のパスワードファイル等は `.gitignore` に登録し、Git履歴に含めない運用としています。