# 開発

## commit 時の検査

`mise install` が [prek](https://github.com/j178/prek) で git の hook を設定し、commit のたびに `.pre-commit-config.yaml` の検査を走らせます。main を checkout したままの commit は hook が止めるので、作業はブランチで行います。

| 対象                       | 検査                                                                                                                                                 |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| すべてのファイル           | 行末の空白・末尾の改行・改行コードの混在・conflict marker・新しく追加する大きなファイル・macOS / Windows で checkout できない名前・symlink・shebang  |
| JSON・YAML・TOML・Markdown | 構文 (Markdown を除く。`mise.lock` を含む) と、dprint による整形 (`.config/dprint.json`)                                                             |
| シェルスクリプト           | shellcheck                                                                                                                                           |
| GitHub Actions の workflow | [arbitre](https://arbitre.jdx.dev/) (`.github/arbitre.yaml`。warning も失敗にし、`run:` も shellcheck で検査する)・[zizmor](https://docs.zizmor.sh/) |
| compose ファイル           | `docker compose config` (GPU と Apple Silicon の構成もそれぞれ重ねて検査する)                                                                        |
| Ollama の版                | `apps/text/compose.yaml` のイメージと `mise.toml` のホスト用の版が一致するか                                                                         |
| 綴り                       | typos (`typos.toml`。米国英語に揃える)                                                                                                               |
| README のタスク一覧        | `mise.toml` か `README.md` を変えたときに `mise run docs` で再生成する                                                                               |
| staged の差分              | gitleaks による secret の検出                                                                                                                        |
| commit message             | commitlint (`.config/commitlint.config.mjs`) による [Conventional Commits](https://www.conventionalcommits.org/) の検査                              |

compose ファイルの検査には、`compose.apple.yaml` (`apps/text/`・`apps/image/`) の `!reset` タグに対応した Docker Compose が要ります。

全ファイルを検査するには `mise run pre-commit` を実行します。commit message の検査と、main への commit を止める hook は含まれません。整形とタスク一覧の再生成は、ファイルを書き換えることがあります。

arbitre と zizmor は、commit を GitHub API に依存させないよう hook では offline で動き、impostor commit などの online の検査は CI だけで行います。手元で CI と同じ範囲を検査するには、`gh` で認証した状態で次を実行します。

```sh
ZIZMOR_GITHUB_TOKEN="$(gh auth token)" mise exec -- zizmor --persona auditor --strict-collection .
GITHUB_TOKEN="$(gh auth token)" mise exec -- arbitre --strict-exit --online=strict
```

`.github/arbitre.yaml` は、workflow が使ってよい action (`forbidden-uses`)・secret (`config-secrets`)・ruleset の required checks (`required-checks`) を列挙しており、食い違う workflow を失敗にします。action・secret・required checks を変えたら、ここも揃えます。

## CI と GitHub Actions

gitleaks・PR タイトルの検査・`@claude` への応答・Claude の週次レビューは、[msageha/.github](https://github.com/msageha/.github) の reusable workflow を commit SHA で固定して呼びます。新しい版は Renovate の更新 PR で取り込みます。

| workflow             | 動く契機                 | 内容                                                                                                                                                                                                                            |
| -------------------- | ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ci.yaml`            | pull request             | `prek` job が全ファイルに上の検査 (commit message の検査を除く) を、`actions-lint` job が workflow に online の検査をかけ、`gitleaks / gitleaks` job が commit の履歴全体から secret を探す                                     |
| `pr-title.yaml`      | pull request             | `pr-title / pr-title` job が、PR タイトルと squash merge で付く ` (#<番号>)` を足したタイトルを commitlint で検査する。squash merge の commit title は PR タイトルになるので、直すときは merge の画面ではなく PR タイトルを直す |
| `claude.yaml`        | issue・PR での `@claude` | OWNER か MEMBER のメンションに Claude Code が応答する。fork の PR では動かない。ほかの人が書いた本文やコメントの指示に従うおそれがあるので、内容を確かめてから呼ぶ                                                              |
| `claude-sweep.yaml`  | 毎週月曜                 | 前回成功した回以降の差分を Claude Code がレビューし、指摘を `claude-sweep` label の issue に起票する。初回と、差分が無い回はレビューしない                                                                                      |
| `ollama-models.yaml` | 毎日 0 時 (Asia/Tokyo)   | モデルの digest を計算する (「[依存関係の更新](#依存関係の更新)」)                                                                                                                                                              |

Claude Code の workflow には、リポジトリの secret `CLAUDE_CODE_OAUTH_TOKEN` が要ります。`claude setup-token` で発行した token を `gh secret set CLAUDE_CODE_OAUTH_TOKEN --repo msageha/local-generative-ai` で設定します。token は発行から 1 年で失効するので、その前に発行し直します。`@claude` への応答には、[Claude GitHub App](https://github.com/apps/claude) のインストールも要ります。

## 依存関係の更新

ツール・イメージ・モデルは、digest か exact version で固定しています (ComfyUI の Python の依存は除く。「[ComfyUI と画像・動画のモデル](#comfyui-と画像動画のモデル)」を参照)。Renovate は、毎週月曜 9 時前 (Asia/Tokyo) の時間帯に、次のものに更新があれば PR を作ります。

| 更新するもの                                                                                                 | 固定の形                 |
| ------------------------------------------------------------------------------------------------------------ | ------------------------ |
| `mise.toml` のツールと `mise.lock`                                                                           | exact version            |
| compose ファイル (各アプリの `compose*.yaml`・`apps/shared/comfyui/compose.yaml`) のイメージ                 | `<tag>@sha256:<digest>`  |
| `apps/shared/comfyui/Dockerfile` の `# syntax` とベースイメージ                                              | `<tag>@sha256:<digest>`  |
| `apps/shared/comfyui/compose.yaml` の `COMFYUI_VERSION`                                                      | GitHub の release の tag |
| workflow の `uses:`                                                                                          | commit SHA               |
| `.pre-commit-config.yaml` の commitlint の hook の Node.js (`language_version`) と `additional_dependencies` | exact version            |
| workflow の `mise-version` と mise-action の `version` (mise 本体)                                           | exact version            |
| `.config/dprint.json` の plugin                                                                              | version と sha256        |
| `apps/text/models.txt` のモデル                                                                              | manifest の digest       |

### merge の扱い

Renovate の設定は `.github/renovate.json` で、[msageha/.github の preset](https://github.com/msageha/.github/blob/main/renovate-preset.json) を tag で固定して参照し、このリポジトリ固有の設定を後に足しています。

| 更新の種類                                                             | PR                   | merge                                     |
| ---------------------------------------------------------------------- | -------------------- | ----------------------------------------- |
| major 以外の版の更新 (minor・patch) と、イメージ・モデルの pin・digest | 1 つの PR にまとめる | CI が通れば自動                           |
| workflow の action の pin・digest                                      | 別の 1 つの PR       | 手で確認して merge する                   |
| ComfyUI のイメージの Python の minor・major                            | 作らない             | [手で上げる](#comfyui-と画像動画のモデル) |
| ほかの major                                                           | 個別の PR            | 手で確認して merge する                   |

自動の merge は、Renovate 自身が全 status check の成功を確かめてから次の実行で行います (GitHub の auto-merge は使わない)。更新の状況と検出した依存は、[Mend の管理画面](https://developer.mend.io/github/msageha/local-generative-ai)で見られます。

Renovate は、公開から 7 日経っていない版を待ってから取り込みます (`minimumReleaseAge`)。[msageha/.github](https://github.com/msageha/.github) の preset と reusable workflow は同じ管理者が保守しているので待ちません。公開日時を取得できない更新は PR にしないので、取り込むなら手で書き換えます。ghcr.io などの公開日時を返さない registry のイメージは更新が止まるので、イメージは Docker Hub から取ります。この判定は PR を作る前に行い、PR に `renovate/stability-days` の status check は付けません (digest の更新でこの check が pending のまま残る不具合 [renovatebot/renovate#45236](https://github.com/renovatebot/renovate/issues/45236) があるため)。

action の digest では、7 日の猶予が効かないことがあります。Renovate は tag の日時 (lightweight tag では commit の日時) で判定するので、既存の tag が古い日時の commit へ付け替えられると、待たずに PR を作ります。

手元で版を選ぶときは、`mise.toml` の `minimum_release_age` が mise に同じ 7 日を守らせます。

### モデルの digest

Ollama 形式のレジストリは manifest の digest を返さないので、Renovate はモデルの digest を自分で求められません。代わりに次の流れで更新します。

```mermaid
flowchart LR
  wf["ollama-models.yaml<br>(毎日 0 時 Asia/Tokyo)"] -- "各 tag が今指す manifest の sha256<br>と最初に観測した日時" --> json["ollama-digests ブランチの<br>releases.json"]
  json -- "custom datasource として読む" --> renovate[Renovate]
  renovate -- "digest を更新する PR" --> models["apps/text/models.txt"]
```

Renovate は、workflow が新しい digest を最初に観測した日時を公開日時として、7 日待ってから取り込みます。モデルを追加してから最初の計算までは、Renovate はそのモデルの digest を決められず、更新しません。

### Ollama の版

Ollama は次の 2 か所で固定しており、同じ版にそろえます。片方だけを更新する PR は、もう片方を追従させてから merge します。食い違いは `apps/text/check-versions.sh` が commit 時と CI で検出します。

| 場所                                | 使うもの                                                       |
| ----------------------------------- | -------------------------------------------------------------- |
| `apps/text/compose.yaml` のイメージ | `ollama-init` と、Apple Silicon の構成以外の `ollama` サービス |
| `mise.toml` の `ollama`             | Apple Silicon の構成でホストに動かす Ollama                    |

### ComfyUI と画像・動画のモデル

ComfyUI の版は `apps/shared/comfyui/compose.yaml` の `COMFYUI_VERSION` の 1 か所で固定し、NVIDIA の構成のイメージ (`apps/shared/comfyui/Dockerfile`) と Apple Silicon の構成のホストへの導入 (`apps/shared/comfyui/serve.sh`) の両方がこの値を使います。

Python の版は `apps/shared/comfyui/Dockerfile` の `FROM` で固定し、`serve.sh` はそこから minor を読んで、同じ minor の venv を作ります。minor が上がると依存や custom node が動かないことがあり、CI はイメージを build しないので確かめられません。そのため Renovate には patch だけを更新させ、minor は [ComfyUI の README](https://github.com/Comfy-Org/ComfyUI#readme) が勧める範囲を確かめて手で上げます。`FROM` の tag と digest は一緒に書き換えます。digest が古いままだと、イメージは前の版の Python のままで、ホストの venv だけが上がります。

ComfyUI の Python の依存 (PyTorch を含む) は固定しておらず、新しく入れるときに、公開から 7 日経った版のうち最新のものが入ります。ホストの venv に入っている依存は、ComfyUI の要件を満たす間はそのまま使います。

`apps/image/models.txt`・`apps/video/models.txt` の commit と sha256 は Renovate では更新されません。モデルを更新するときは、「[画像・動画のモデルを追加する](models.md#画像動画のモデルを追加する)」の手順で行を書き換えます。

## GitHub リポジトリ設定

リポジトリには次を設定しています。ファイルからは読めないので、変えるときはこの節も直します。

| 設定           | 内容                                                                                                                                                                                                                                                      |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| merge 方式     | squash のみ。commit title は PR タイトル。merge 後にブランチを削除する                                                                                                                                                                                    |
| ruleset (main) | PR 必須・squash のみ・force push と削除の禁止・linear history。required checks は `prek`・`actions-lint / zizmor`・`actions-lint / arbitre`・`gitleaks / gitleaks`・`pr-title / pr-title`。リポジトリの管理者は、PR の merge に限って条件を bypass できる |
| secret         | secret scanning・push protection を有効にし、脆弱性は private vulnerability reporting で受け付ける                                                                                                                                                        |
| 雛形           | issue・PR の雛形と `SECURITY.md` はアカウントの既定 ([msageha/.github](https://github.com/msageha/.github)) を使う                                                                                                                                        |
| Actions の許可 | GitHub 公式・verified creator と `jdx/mise-action@*`・`anthropics/claude-code-action@*`・msageha/.github の reusable workflow (`msageha/.github/.github/workflows/reusable-*@*`) だけ。action は SHA pin が必須                                           |

CI の job の `name` は required checks の名前になります (reusable workflow を呼ぶ job は `<呼び出し側の job の name> / <本体の job の name>`)。job の名前を変えたら、ruleset と `.github/arbitre.yaml` の `required-checks` も揃えます。
