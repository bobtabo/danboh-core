<p align="center">
<a href="https://www.java.com/" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/java/java-original.svg" height="72" alt="Java"></a>
&nbsp;&nbsp;
<a href="https://maven.apache.org/" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/maven/maven-original.svg" height="72" alt="Maven"></a>
&nbsp;&nbsp;
<a href="https://developers.google.com/sheets/api" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/google/google-original.svg" height="72" alt="Google Sheets API"></a>
</p>

<p align="center">
<img src="https://img.shields.io/badge/Java-8-ED8B00?logo=openjdk&logoColor=white" alt="Java 8">
<img src="https://img.shields.io/badge/Maven-3-C71A36?logo=apachemaven&logoColor=white" alt="Maven 3">
<img src="https://img.shields.io/badge/Google_Sheets_API-v4-34A853?logo=googlesheets&logoColor=white" alt="Google Sheets API v4">
<img src="https://img.shields.io/badge/Velocity-1.7-0C8CE9?logoColor=white" alt="Velocity 1.7">
</p>

<h1 align="center">danboh</h1>

<p align="center">定義書（XML / Google スプレッドシート）からソースコードを自動生成するツール</p>

---

## :book: 概要

**danboh** は、定義書を読み込み、テンプレートを使ってソースコードを出力する自動生成ツールです。

定義書は XML で記述し、Google スプレッドシートと相互変換できます。チームではスプレッドシートで編集・共有し、XML にエクスポートして Git 管理する運用を想定しています。

### :link: 関連プロジェクト

| リポジトリ | 内容 |
|---|---|
| [**danboh-core**](https://github.com/bobtabo/danboh-core) | 本リポジトリ。定義書の読み込み・変換・ソース生成を行うエンジン |
| [**danboh-template**](https://github.com/bobtabo/danboh-template) | ソースコード自動生成ツールのテンプレート（標準テンプレート） |

---

## :scroll: 歴史

#### 2009年03月
* 当時勤めてた会社（後に倒産）に、1億の案件が転がり込む。
* 1ヶ月で3サイト（フロント、管理×2）を構築する必要があり、私を含む7人のエンジニアが集結！
* うち1名のスーパーエンジニアが、マネージャーの依頼（railsみたいなソース生成とマイグレーション作って！）により自動生成ツールを開発する。
* 自動生成ツール名は、DTO Maker と命名。
#### 2009年05月
* 自動生成ツール名が、DTO Maker → danboh に改名。（何故かは不明）
#### 2009年06〜02月
* danboh を使用して、色々なシステム開発を行う。
#### 2010年03月
* 会社倒産（1回目）により開発メンバーは散り散りになったが、社長の友人会社の子会社として復活！
* 以降、danboh は私がカスタマイズを続け、色々なシステム開発に用いる。
#### 2017年01月
* 会社倒産（2回目）により、danboh封印。
#### 2018年05月
* 業務で使用する為に解禁、danbohの大幅なカスタマイズを敢行。
#### 2019年04月
* 業務で使用する可能性がゼロになった為、せっかく大幅カスタマイズしたので公開。

---

## :building_construction: 方式

* 定義書を読み込む。
* 読み込んだ情報をテンプレートを使って出力する。

```
Google スプレッドシート ◀──── toGoogle ────┐
        │                                 │
        │ toXml                           │
        ▼                                 │
  XML 定義書 (Git 管理) ──────────────────┘
        │
        │ 読込 (Reader)
        ▼
 Enum / Table / Web / Batch / Mail の定義情報
        │
        │ 生成 (Maker + Velocity テンプレート)
        ▼
   ソースコード
```

### 定義書の種類

| 種類 | 内容 |
|---|---|
| **enum** | コード表 |
| **table** | テーブル定義 |
| **web** | Web 画面・アクション定義 |
| **batch** | バッチ機能定義 |
| **mail** | メール機能定義 |

---

## :sparkles: 機能

#### 定義書の作成
* 定義書はXMLで記述する。
* 作業用のGoogleスプレッド定義書を用意し編集する。
* Googleスプレッドの定義書をエクスポートも可能。
#### 定義書の管理
* 作業用のGoogleスプレッドから定義書XMLエクスポートしてGit管理。
* 定義書はGoogleスプレッドに変換でき、チーム内に共有可能。
#### ソース自動生成
* XML定義書を読み込み、テンプレートを使って出力する。
* テンプレートは標準テンプレートを用意。（[danboh-template](https://github.com/bobtabo/danboh-template)）
* テンプレートは拡張可能。

---

## :file_folder: ディレクトリ構成

```
.
├── pom.xml
├── license.txt                    # ソースヘッダーのライセンス文
├── header-definition.xml          # license-maven-plugin のヘッダー定義
├── sample/google-spread/          # Google スプレッド定義書のサンプル
└── src/main/
    ├── java/org/danboh/
    │   ├── Main.java              # エントリーポイント
    │   ├── reader/                # 定義書の読込（xml / google）
    │   ├── converter/             # XML ⇔ Google スプレッドの相互変換
    │   ├── mapper/                # 定義情報のモデル（enums / table / web / batch / mail）
    │   ├── maker/                 # テンプレートによるソース生成
    │   ├── google/                # Google Sheets API アクセス
    │   ├── xml/                   # JAXB による XML 入出力
    │   └── util/                  # ユーティリティ
    └── resources/
        ├── jaxb/                  # 設定・定義書の XML スキーマ（XSD）
        ├── danboh.properties
        ├── google.properties
        ├── velocity.properties
        └── logging.properties
```

---

## :rocket: 使い方

### 1. ビルド

```bash
mvn package
```

JAXB のクラスは `src/main/resources/jaxb/*.xsd` から自動生成されます。

### 2. 実行

`org.danboh.Main` に設定ファイル（Setting.xml）と変換方式を指定して実行します（依存ライブラリをクラスパスに含めてください）。

```bash
# ソース生成
java org.danboh.Main path/to/Setting.xml

# Google スプレッド → XML 定義書へエクスポート
java org.danboh.Main path/to/Setting.xml toXml

# XML 定義書 → Google スプレッドへ変換（対象の種類を指定）
java org.danboh.Main path/to/Setting.xml toGoogle enum table web batch mail
```

---

## :package: 開発環境

* Java8、Google Sheets API v4、JAXB、Jackson、各種Commons、Velocity、Maven3

| パッケージ | 用途 |
|---|---|
| `google-api-services-sheets` | Google スプレッドシートの読み書き |
| `maven-jaxb2-plugin` | XSD から JAXB クラスを生成 |
| `jackson-databind` | JSON 処理 |
| `velocity` | テンプレートエンジン |
| `commons-*` / `guava` | 各種ユーティリティ |
| `license-maven-plugin` | ソースへのライセンスヘッダー付与 |

---

## :page_facing_up: ライセンス

```
Danboh is a Source Code Generation program developed by BobTabo.
The original developer is Matobato of Providence.com.

Copyright (c) 2009 BobTabo. All Rights Reserved.
```
