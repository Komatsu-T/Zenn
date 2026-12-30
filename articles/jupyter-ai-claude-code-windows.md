---
title: "WindowsのJupyterLabでClaudeと対話しながらノートブック分析する(Jupyter AI + Claude Code)"
emoji: "📓"
type: "tech"
topics: ["jupyter", "jupyterlab", "claudecode", "python", "windows"]
published: false
---

## なぜこの記事を書いたのか

LLMと対話しながら探索的データ分析(EDA)ができる環境を、Windowsのネイティブ環境に作ります。「この列の分布を見せて」「外れ値を除いて集計し直して」と言葉で頼めば、コードはLLMが書いてくれます。EDAは結果を見てから次の一手を決める作業なので、「結果を見て、次を頼む」を繰り返す対話の進め方とは相性が良いはずです。

構成としては、JupyterLab公式のAI拡張機能 [Jupyter AI](https://jupyter-ai.readthedocs.io/en/latest/) と、Claudeをほかのツールから使えるようにする公式プログラムのClaude Codeをつなぐだけです。ところが検証時点のWindowsでは、**インストールしただけでは動きません**。動かすには既知問題を回避する専用の起動スクリプトが必要でした。その方法はGitHubのissue(不具合報告ページ)のコメント欄に散らばっていて、まとまった手順がどこにもなかったので、同じところで詰まる人のために一通り再現できる形でこの記事に残すことにしました。

## この記事でできるようになること

Windowsネイティブ環境(WSL不使用)で、ブラウザのJupyterLabからClaudeと対話しながら、ノートブックを編集・実行できる状態を作ります。Claudeは有料プランのアカウントでサインインして使うため、APIキーは不要です。Claudeがノートブックを書き換えると、JupyterLabのリアルタイム共同編集機能により、開いている画面へ即座に反映されます。そのため「指示する → セルが書き換わる → 実行結果を見る → 次の指示を出す」という探索的データ分析のループがJupyterLabの画面内で完結します。

Windows固有の問題の回避には、インストールしたライブラリのファイルを直接書き換えるのではなく、**起動スクリプト側で回避する方式**を採用しています。ライブラリを更新しても壊れない方法です。この方式は後述のGitHub issueのコメントで提示されていた解決策をもとにしたものです。

## 検証環境(概要)

- 検証日: 2026年8月
- Windows 11(ネイティブ。WSL不使用)/ Python 3.12 / JupyterLab 4.6.3 / jupyter-ai 3.1.3
- Claudeのプラン: Team(サブスクリプション認証。APIキー不使用)

各パッケージの詳細なバージョンは記事末尾の「詳細な検証環境」を参照してください。

## 結論: 最終構成の全体像

構成要素は次のとおりです。

```
プロジェクトルート(例: C:\Users\<user>\...\data_analysis_env)
├── venv-jupyter-ai\      … 環境1: JupyterLab + Jupyter AI(拡張機能のみ)
├── venv-analysis\        … 環境2: 分析用カーネル(pandas等はこちら)
├── Launch_JupyterAI.py   … 起動スクリプト(Windows固有問題の回避を担う)
└── requirements-lock.txt … 構成の記録

デスクトップ
└── Launch_JupyterAI.bat  … 起動用バッチ(フォルダのドラッグ&ドロップに対応)
```

ポイントは3つです。

1. **2環境の分離**: JupyterLab本体と分析用カーネルを、別々のPython仮想環境に分けます。カーネルとはノートブックのコードを実際に実行するプログラムのことで、仮想環境とはプロジェクトごとに独立したライブラリの置き場のことです。2つの環境のつながりはカーネルの登録ファイル `kernel.json` だけなので、pandasなど分析ライブラリを追加・更新してもJupyterLab側が壊れません
2. **起動スクリプト**: Jupyter AIのClaude連携がWindowsで動かない2つの既知問題を、インストール済みライブラリのファイルには一切手を加えずに、起動スクリプト側で回避します。この方法ならライブラリを更新しても壊れません
3. **アカウント認証**: Claude Codeに有料プランのアカウントでサインインして使うため、APIキーは不要です

## 前提

1. Node.js LTS がインストール済み(`node --version` で確認)。Node.jsを入れると、この記事で使う `npm` コマンドも一緒に入ります
2. Python 3.12 がインストール済み
3. uv がインストール済み(`uv --version` で確認)。uvはPythonのライブラリと仮想環境を管理するツールです。インストール方法は[公式ドキュメント](https://docs.astral.sh/uv/getting-started/installation/)を参照してください
4. Claude有料プラン(Pro / Max / Team / Enterprise)のアカウント
5. 環境変数 `ANTHROPIC_API_KEY` が**設定されていない**こと。設定されているとサブスクリプションではなくAPI課金になります
   - 確認: コマンドプロンプトで `echo %ANTHROPIC_API_KEY%` を実行し、`%ANTHROPIC_API_KEY%` という文字列がそのまま表示されれば未設定でOKです。英数字の羅列が表示された場合は設定されているので、外してください

## 手順

コマンドは、断りがない限りすべて**コマンドプロンプト**で実行します。スタートメニューで「cmd」と検索して「コマンド プロンプト」を開いてください。コード欄の内容は1行ずつ貼り付けて実行できます。

また、パスの例に出てくる `<user>` は自分のWindowsユーザー名に、途中のフォルダ(`...` の部分)は自分の環境に読み替えてください。

### 1. Claude Codeのインストールとサインイン

```bat
npm install -g @anthropic-ai/claude-code
claude --version
where claude
```

`claude --version` でバージョン番号が表示されればインストール成功です。続いてサインインします。

```bat
claude
```

初回起動でブラウザが開くので、アカウント認証します。完了したら `/exit` で抜けます。

### 2. 作業フォルダの作成

この構成一式を置くフォルダ(プロジェクトルート)を作り、コマンドプロンプトでそこへ移動します。以降の手順はすべてこのフォルダの中で実行します。

```bat
mkdir "C:\Users\<user>\Documents\data_analysis_env"
cd /d "C:\Users\<user>\Documents\data_analysis_env"
```

場所はどこでも構いません。ここでは例として `Documents` 配下にしています。フォルダはエクスプローラーで作っても構いませんが、`cd` での移動は必要です。

### 3. 環境1: JupyterLab + Jupyter AI

JupyterLab本体とJupyter AIを入れる仮想環境を作ります。エラーなく完了すればOKです。

```bat
uv venv venv-jupyter-ai
venv-jupyter-ai\Scripts\activate.bat
uv pip install --link-mode=copy jupyterlab jupyter-ai
deactivate
```

:::message
OneDrive配下で作業する場合、`uv pip install` の前にOneDriveの同期を一時停止してください。理由は「運用ノート」で説明します。
:::

### 4. Claude接続用アダプタ(一度だけ)

Jupyter AIとClaude Codeをつなぐアダプタをインストールします。

```bat
npm install -g @agentclientprotocol/claude-agent-acp
where claude-agent-acp
```

`where` で `claude-agent-acp` と `claude-agent-acp.cmd` の2つのファイルが表示されます。Windowsで実際に動くのは `.cmd` が付いたほうだけです。このことが、後述の起動スクリプトが必要になる理由につながります。

### 5. 環境2: 分析用カーネル

```bat
uv venv venv-analysis
venv-analysis\Scripts\activate.bat
uv pip install --link-mode=copy ipykernel pandas numpy matplotlib
python -m ipykernel install --user --name analysis --display-name "Analysis"
deactivate
```

確認します。

```bat
venv-jupyter-ai\Scripts\activate.bat
jupyter kernelspec list
```

`analysis` が一覧に出ればOKです。カーネルの登録ファイルは `%APPDATA%\jupyter\kernels\analysis\kernel.json` に置かれ、環境2のPythonの場所(フルパス)が書かれています。JupyterLab(環境1)はこのファイルを読んで、環境2のPythonをノートブックの実行役として起動します。**2つの環境のつながりはこのファイルだけ**です。

### 6. 起動スクリプト(このセットアップの核)

Jupyter AIのClaude連携は、2つの既知問題により、検証時点のWindowsではそのままでは動きません。インストール済みライブラリのファイルを書き換える代わりに、起動スクリプトで起動のたびに回避します。この方式は [jupyter-ai-contrib/jupyter-ai-acp-client#56](https://github.com/jupyter-ai-contrib/jupyter-ai-acp-client/issues/56) のコメントで提示されていた解決策をもとにしています。詳しくは「経緯」と「謝辞と出典」を参照してください。

プロジェクトルートに、次の内容のファイルを `Launch_JupyterAI.py` という名前で作成します。メモ帳で作る場合は、「名前を付けて保存」でファイル名に `Launch_JupyterAI.py` と入力し、「ファイルの種類」を「すべてのファイル」に、文字コードを「UTF-8」にして保存します。最近のWindowsのメモ帳は既定でUTF-8なので、文字コードは通常そのままで問題ありません。

```python:Launch_JupyterAI.py
import asyncio
import shutil
import sys


def enable_windows_async_subprocesses() -> None:
    if not sys.platform.startswith("win"):
        return

    try:
        asyncio.set_event_loop_policy(asyncio.WindowsProactorEventLoopPolicy())
    except AttributeError:
        return

    # Jupyter Server は起動時に Windows を SelectorEventLoopPolicy に戻す。
    # ACP ペルソナは asyncio のサブプロセス機能を必要とするが、
    # Windows の Selector はそれをサポートしていない。
    from jupyter_server.serverapp import ServerApp

    ServerApp._init_asyncio_patch = staticmethod(lambda: None)

    # Windows の create_subprocess_exec は 'claude-agent-acp' のような
    # 裸の .cmd/.bat を解決できない。shutil.which で実行時に解決する。
    _orig_create_subprocess_exec = asyncio.create_subprocess_exec

    def _patched_create_subprocess_exec(program, *args, **kwargs):
        if isinstance(program, (str, bytes)):
            resolved = shutil.which(program)
            if resolved:
                program = resolved
        return _orig_create_subprocess_exec(program, *args, **kwargs)

    asyncio.create_subprocess_exec = _patched_create_subprocess_exec


enable_windows_async_subprocesses()

from jupyterlab.labapp import main


if __name__ == "__main__":
    raise SystemExit(main())
```

このスクリプトは、Windows固有の2つの問題を回避しています。

1. **Claudeを裏で起動できない問題**: ClaudeとつなぐにはClaude Codeを裏で、別のプログラムとして起動する必要があります。ところがJupyterはWindowsでの起動時に、裏でプログラムを起動できない内部設定へ自動的に切り替わってしまい、そのままでは `NotImplementedError` というエラーになります。このスクリプトは、裏でプログラムを起動できる設定に固定します
2. **接続用アダプタが見つからない問題**: 手順4でインストールしたアダプタの実体は、Windowsでは `claude-agent-acp.cmd` というファイルです。ところがPythonが裏でプログラムを起動するときの標準的な探し方では、`.cmd` 形式のファイルを見つけられず、`FileNotFoundError` というエラーになります。このスクリプトは、起動の直前にファイルの正確な場所を調べて、その場所を指定して起動するようにします

:::details 技術的な詳細(興味のある方向け)
1. Jupyter Serverは起動時にWindowsのイベントループポリシーを `SelectorEventLoopPolicy` に切り替えますが、Selectorは `asyncio` のサブプロセス起動をサポートしません。Claude連携(ACPペルソナ)はエージェントをサブプロセスとして起動するため `NotImplementedError` になります。そこで `WindowsProactorEventLoopPolicy` を設定し、さらに `ServerApp._init_asyncio_patch` を無効化してSelectorに戻されるのを防ぎます。
2. `asyncio.create_subprocess_exec` はPATH検索で `.exe` しか補完せず、`claude-agent-acp.cmd` に到達できません(`FileNotFoundError: [WinError 2]`)。そこで `create_subprocess_exec` を置き換え、プログラム名を `shutil.which` でフルパスに解決してから元の関数へ渡します(`shutil.which` は `PATHEXT` を考慮するので `.cmd` を見つけられます)。
:::

### 7. 起動用バッチ

デスクトップに、次の内容のファイルを `Launch_JupyterAI.bat` という名前で作成します。

日本語のパスを正しく扱うため、このファイルは**ANSIで保存する必要があります**。メモ帳の「名前を付けて保存」で、ファイル名に `Launch_JupyterAI.bat`、「ファイルの種類」を「すべてのファイル」にしたうえで、文字コードを「ANSI」に**明示的に変更**してください。既定のUTF-8のまま保存しないよう注意が必要です。

```bat:Launch_JupyterAI.bat
@echo off
set PROJECT_DIR=C:\Users\<user>\...\data_analysis_env
if "%~1"=="" (
    set WORK_DIR=%CD%
) else (
    set WORK_DIR=%~1
)
cd /d "%PROJECT_DIR%"
call venv-jupyter-ai\Scripts\activate.bat
python "%PROJECT_DIR%\Launch_JupyterAI.py" --notebook-dir="%WORK_DIR%"
```

- **`PROJECT_DIR` は自分の環境のパスに書き換えてください**。上記は仮の値です。手順2で作ったフォルダ、つまり `Launch_JupyterAI.py` と `venv-jupyter-ai` があるフォルダを指定します
- パスに空白や日本語が含まれる場合、`"` で囲むことが必須です
- **基本の使い方は、分析したいフォルダをこのバッチファイルへドラッグ&ドロップ**です。そのフォルダを作業場所としてJupyterLabが起動します
- エクスプローラーのアドレス欄に `shell:sendto` と入力すると「送る」フォルダが開きます。ここにバッチのショートカットを置けば、フォルダの右クリック→「送る」からも同じことができます
- 何もドラッグせずダブルクリックした場合は、バッチファイルのある場所が作業場所になります。通常はドラッグ&ドロップか「送る」を使ってください
- Claudeはこの起動時の作業場所を基準にファイルを探すため、分析プロジェクトのフォルダを渡すことが重要です。そうすることで「このフォルダのdata.csvを読んで」のような指示が通るようになります

### 8. 使い方

1. バッチファイルで起動すると、ブラウザでJupyterLabが開きます
2. JupyterLabのスタート画面にある「Chat」カードで新しいチャットを作成します。チャットはファイルとして保存されるので、開き直せば続きから再開できます
3. チャット入力欄の「ペルソナ」メニューで「Claude」を選択します。ペルソナは会話相手のAIを切り替えるメニューです
4. ノートブックを開き、カーネルに「Analysis」を選択します。新規作成ならスタート画面のNotebook欄にある「Analysis」タイルをクリックします。既存のノートブックなら、画面右上のカーネル名をクリックして「Analysis」に切り替えます
5. チャットで指示します。例: 「pandasでサンプルのDataFrameを作るセルを追加して、実行して結果を見せて」
6. 接続が完了すると、モデル・権限モード・努力度合いを選ぶメニューが表示されます。Claudeがセルの編集や実行などの操作を行うときには、その都度許可を求められます。確認なしで許可する操作を、設定で決めておくこともできます

Claudeによる編集は、開いているノートブックへ即座に反映されます。ファイルの開き直しは不要です。ここまで動けば、あとは手順5の要領で自然言語の指示を重ねていくだけです。

### うまくいかないとき

- **チャットの送信でエラーになる**: バッチファイル経由で起動したかを確認してください。普通の `jupyter lab` コマンドで起動した場合、Claude連携は動きません。バッチ経由でもエラーになる場合は、`Launch_JupyterAI.py` の内容・保存場所と、バッチの `PROJECT_DIR` の書き換えを見直してください
- **ライブラリのインストールや更新で「アクセスが拒否されました (os error 5)」が出る**: OneDrive配下で作業している場合の既知の症状です。「運用ノート」のOneDriveの項を参照してください
- **ノートブックで `import pandas` などが失敗する**: ライブラリの追加先が `venv-analysis` になっているか、カーネルに「Analysis」を選んでいるかを確認してください。詳しくは「運用ノート」の分析ライブラリの項を参照してください

### 9. 構成の記録

インストールされているライブラリとバージョンの一覧をファイルに書き出しておきます。あとで環境を作り直すときの記録になります。

```bat
venv-jupyter-ai\Scripts\activate.bat
uv pip freeze > requirements-lock.txt
```

## 経緯: なぜこの構成に至ったか

最終構成にたどり着くまでに、2つの構成を試しては撤退しています。**ここに出てくる手順には、最終的に採用しなかったものが含まれます**。真似するのは上の「手順」セクションだけにしてください。

### フェーズ1: VS Code + Claude Code(出発点)

最初は素直にVS Codeでした。公式拡張「Claude Code for VS Code」を入れるだけ。ただ、「Claude Code」を名乗る非公式の拡張機能がいくつもあり、発行者がAnthropicであること(ID: `anthropic.claude-code`)を確認して入れる必要がありました。

動くには動きました。ノートブックの編集もセル実行もできます。ところが致命的な問題がひとつ。**Claudeがファイルを書き換えても、VS Codeの画面が更新されない**のです。毎回ファイルを開き直すはめになり、「書く → 実行 → 出力を見る → 直す」のループが回りません。探索的分析には耐えないと判断しました。これは [anthropics/claude-code#15379](https://github.com/anthropics/claude-code/issues/15379) で報告されている既知のバグです。

学びもありました。「セルを編集して」と頼んだだけなのに、環境構築まで勝手に始めてしまうことがあるのです。実行前に計画だけを出させるPlanモードや、[permissions設定](https://code.claude.com/docs/en/permissions) で行動を縛れることをここで覚えました。この教訓は最終構成の運用ノートに活きています。

### フェーズ2: JupyterLab + Notebook Intelligence(採用→撤退)

編集が即時反映される場所を求めて、ブラウザのJupyterLabへ移ることにしました。JupyterLabにはリアルタイム共同編集機能があり、ファイルへの変更がそのまま画面に映ります。

当初はDatalayer製のJupyter MCP Serverも検討したのですが、これだと指示はVS Codeやターミナルから出すことになり、二画面での運用になります。JupyterLabの中だけで完結させたくて選んだのが [Notebook Intelligence(NBI)](https://github.com/plmbr/notebook-intelligence) でした。NBIのClaudeモードはチャット機能にClaude Codeをそのまま使うので、APIキーなしのアカウント認証で動きます。

「JupyterLab用の環境」と「分析用カーネルの環境」を分ける2環境方式を確立したのもこのときです。これは最終構成にも引き継がれています。

NBIは一度は動きました。ただ、次の理由で撤退しました。

- 検証時点のNBI 5.3.1は古いJupyterLab 4.2系にしか対応しておらず、JupyterLabを4.2.7へ下げて、そのまま使い続ける必要があった
- NBIが必要とする関連ライブラリの `mcp` も古い1.x系が前提で、最新の2.0.0が入ると壊れるため、バージョンを固定する必要があった
- 未保存のタブは自動再読み込みがスキップされる仕様のため、編集前に毎回Ctrl+Sが必要だった。セルを実行しただけでもタブは「未保存」になる
- 会話が進むとチャット入力欄が上方向にずれていき、最終的にパネルのタイトル部分すらクリックできなくなるUIバグに遭遇した

古いバージョンに縛られ続ける見通しと、UIバグの2つが決め手になり、JupyterLab公式のJupyter AIへ乗り換えることにしました。

### フェーズ3: Jupyter AI(最終採用)

新しい環境を作り、`jupyterlab` と `jupyter-ai` をインストールし、Claude接続用のアダプタ `@agentclientprotocol/claude-agent-acp` を入れました。NBIの制約が消えたので、JupyterLabは最新の4.6.3のままでよく、身軽になりました。

これで動くと思っていたのですが、チャットを送信すると、Windows固有の問題に2連続でぶつかりました。

**1つ目: Claudeを裏で起動できない(`NotImplementedError`)**

Claudeとの接続には、Claude Codeを裏で別のプログラムとして起動する必要があります。ところがJupyterはWindowsでの起動時に、裏でプログラムを起動できない内部設定へ勝手に切り替わってしまうのです。これは [jupyterlab/jupyter-ai#1552](https://github.com/jupyterlab/jupyter-ai/issues/1552) として報告されている既知の問題で、検証時点では未解決です。

**2つ目: 接続用アダプタが見つからない(`FileNotFoundError`)**

1つ目を直すと、今度はアダプタのファイルが見つからないというエラー。npmでインストールしたコマンドは、Windowsでは `.cmd` という形式のファイルとして作られます。ところが、Pythonが裏でプログラムを起動するときの標準的な探し方では `.exe` 形式しか見つけられず、`.cmd` に到達できないのです。

皮肉なことに、接続前の「アダプタがインストールされているか」の確認には別の探し方が使われていて、そちらは `.cmd` も見つけられます。つまり**確認は通るのに、実際の起動だけが失敗する**。この食い違いがバグの正体です。これは [jupyter-ai-contrib/jupyter-ai-acp-client#56](https://github.com/jupyter-ai-contrib/jupyter-ai-acp-client/issues/56) として報告されています。

**一時しのぎから起動スクリプト方式へ**

最初は、設定ファイルへの追記と、インストール済みライブラリのファイルの直接書き換えで乗り切りました。動くには動きます。ただ、この方法だとライブラリを更新するたびに修正が消えてしまいます。**この方法は最終的に採用していません**。

issue [#1552](https://github.com/jupyterlab/jupyter-ai/issues/1552) と [#56](https://github.com/jupyter-ai-contrib/jupyter-ai-acp-client/issues/56) のコメントを読み込むと、もっと良い解決策が投稿されていました。**2つの問題への対処を、起動スクリプトの中でまとめて行う方式**です。ライブラリのファイルには一切触らないので更新に耐えるうえ、Claude以外のAIとの連携にも効きます。環境をクリーンに作り直してこの方式を採用したのが、上の「手順」セクションの構成です。

### 教訓

- 拡張機能は表示名ではなく、発行者・ID・対応バージョン・エラーメッセージで判断する
- 「事前の確認は通るのに実行は失敗する」パターンがある。確認と実行とでプログラムの探し方が違うことが原因だった
- 問題の回避策は、ライブラリのファイルを直接書き換えるのではなく起動スクリプト側に寄せると、ライブラリ更新に耐える
- AIコーディングツール×Jupyterの分野は2026年時点で標準が固まっておらず、Windows対応は後回しにされがち

## 運用ノート

### OneDrive配下で運用する場合の注意

- **ライブラリのインストール・更新・削除の前に、必ずOneDriveの同期を一時停止します**。タスクトレイのOneDriveアイコン → 歯車 → 同期の一時停止、で操作できます
- 停止せずに実行すると、OneDriveがファイルを使用中のため「アクセスが拒否されました (os error 5)」で削除が中断し、`*.dist-info` というライブラリの管理情報フォルダの残骸が残ることがあります。症状: `uv pip list` に同じライブラリが2行出る、`Failed to read metadata` エラー
- 復旧するには、仮想環境内の `site-packages` フォルダに残った古い `<ライブラリ名>-<旧バージョン>.dist-info` フォルダを `rmdir /S /Q` で手動削除します
- `setx UV_LINK_MODE copy` を一度実行しておくと、uvがファイルをコピー方式で配置するようになり、OneDriveとの衝突が減ります

### 分析ライブラリの追加

- 追加先は必ず環境2の `venv-analysis` です。`venv-jupyter-ai` に入れてもカーネルからは見えません
- JupyterLab起動中に追加した場合は、ノートブックの Kernel → Restart Kernel で反映されます。JupyterLab自体の再起動は不要です

### Claudeの行動を縛る

Claudeはライブラリのインストールなど、指示していない作業まで進めてしまうことがあります。プロジェクトのフォルダに `CLAUDE.md` というファイルを置いておくと、Claudeは作業前にこれを読み、書かれたルールに従います。

```markdown
# 環境
- 分析用カーネル: venv-analysis(pandas等はここ)
- JupyterLab本体: venv-jupyter-ai(拡張機能のみ、触らない)

# 方針
- パッケージのインストールは行わない。必要なら提案だけする
- ノートブックの編集はセル単位で行う
```

### 既知の制約

- `Launch_JupyterAI.py` を経由せずに普通の `jupyter lab` コマンドで起動した場合、Claude連携は動きません
- 起動スクリプト方式はライブラリのファイルに変更を加えていないため、jupyter-ai などのライブラリを更新しても壊れません。ただし、ライブラリ側の内部的な仕組みが将来変わって、スクリプトの調整が必要になる可能性は残ります
- [#1552](https://github.com/jupyterlab/jupyter-ai/issues/1552) で修正が議論されており、将来jupyter-ai側でWindows対応が正式に入れば、起動スクリプトの回避コードは不要になる見込みです

## 詳細な検証環境

検証日: 2026年8月

| 項目 | バージョン等 |
| --- | --- |
| OS | Windows 11(ネイティブ。WSL不使用) |
| シェル | コマンドプロンプト(cmd.exe) |
| Python | 3.12.12 |
| パッケージ管理 | uv |
| JupyterLab | 4.6.3 |
| jupyter-ai | 3.1.3 |
| jupyter-ai-acp-client | 0.2.1 |
| jupyter-server | 2.20.0 |
| mcp | 1.29.1 |
| jupyter-collaboration | 5.0.2(jupyter-aiの依存として自動的に入る。手動インストール不要) |
| agent-client-protocol(Python) | 0.11.1 |
| @agentclientprotocol/claude-agent-acp(npm) | 0.70.0 |
| Node.js | v24.19.0 |
| Claude Code CLI | 2.1.235 |

- Claudeのプラン: Team(サブスクリプション認証。APIキー不使用)
- 特記事項: ホームディレクトリがOneDrive同期対象のフォルダになっている環境(変更不可)で検証しています

## 謝辞と出典

この記事の核である起動スクリプト方式は、以下のissueのコメント欄で提示されていた解決策をもとにしています。原因の解析と解決策を共有してくださった投稿者の方々に感謝します。

- [jupyterlab/jupyter-ai#1552 — [v3] Does not work on Windows](https://github.com/jupyterlab/jupyter-ai/issues/1552)
  - Windowsで動かない問題(1つ目)の本体issue(2026年4月報告、検証時点で未解決)。コメント欄に原因の解析があります
- [jupyter-ai-contrib/jupyter-ai-acp-client#56 — Claude ACP only work with shell on Windows](https://github.com/jupyter-ai-contrib/jupyter-ai-acp-client/issues/56)
  - アダプタが見つからない問題(2つ目)の本体issue(2026年3月報告)。コメント欄に根本原因の解析と、本記事が採用した起動スクリプト方式のコードが投稿されています
- [jupyter-ai-contrib/jupyter-ai-acp-client#124](https://github.com/jupyter-ai-contrib/jupyter-ai-acp-client/issues/124)
  - #1552 のコメントから参照されている関連issue

その他の参照:

- [anthropics/claude-code#15379](https://github.com/anthropics/claude-code/issues/15379) — VS Codeでipynb編集がエディタに反映されない既知バグ
- [Jupyter AI ドキュメント](https://jupyter-ai.readthedocs.io/en/latest/)
- [Claude Code(VS Code拡張)](https://code.claude.com/docs/en/vs-code)
- [Claude Code(権限設定)](https://code.claude.com/docs/en/permissions)
- [Notebook Intelligence](https://github.com/plmbr/notebook-intelligence)(経緯で言及。最終構成では不採用)
