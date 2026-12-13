---
eyebrow: Career
ga_group: about
title: 職務経歴
permalink: /curriculum_vitae/
show_excerpt: true
excerpt: 佐藤 竜也のこれまで携わってきたプロジェクトおよびそれらで使用した技術について
header:
  teaser: /assets/img/scott-graham-OQMZwNd3ThU-unsplash.jpeg
  overlay_image: /assets/img/scott-graham-OQMZwNd3ThU-unsplash.jpeg
  overlay_filter: 0.6
  caption: Photo by <a href="https://unsplash.com/@homajob?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText">Scott Graham</a> on <a href="https://unsplash.com/s/photos/resume?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText">Unsplash</a>

toc: true
---

## 2022/7 ～ 株式会社ホロラボ

### 2026/9 〜 2026/11 : 建設業向けBIM建築検査システムの追加機能開発・XRデバイス／音声入力の検証

建設現場でiPadを使い、BIMの3Dモデル上にピンを立てて検査記録を残し、是正指示から是正確認、帳票・写真帖の出力までを行う検査システム（Web ＋ iPadアプリ）の追加開発プロジェクト。写真まわりの追加機能開発に加え、次年度の開発判断の材料として、音声による検査入力と、ヘッドマウントディスプレイ（Meta Quest）での検査の2つを現場で検証した。

Web・iPad・Questにまたがる知識と、ビルド・配信・リリースの手順を、限られた人数で引き継ぎながら進める必要があった。日程の面でも、受入テスト・本番リリース・現場検証の日がお客様側の都合で先に決まっていた。

最初の1か月は、開発には入らず第三者のチェック役として参加。品質確認を後から追えるようにする開発プロセス（受け入れ条件 → テスト先行 → 静的解析 → 実機確認 → レビュー記録、リスクの大きさに応じた確認の深さ）のたたき台を作り、Claude Code用の開発フロー定義（CLAUDE.md）を担当者と一緒にリポジトリへ入れた。環境の構成についても、改善の方針を提案した。

2か月目からは、前任者から開発を引き継いで主担当に。引き継ぎでは、動かせない日程から逆算して作業を洗い出し、Issue 43件の担当付け替えと35件の再計画を行い、確認項目を14から7に絞って1時間の引き継ぎ会議に収めた。引き継ぎの決定から8日でiPadアプリをTestFlightに配信し、約5週間で本番リリース、約7週間で現場検証まで到達した。その過程で自分が詰まったTestFlight配信・納品用IPAの作成・本番リリース・Quest開発環境の手順を文書にして残し、次の担当者が同じ所で止まらないようにした。

2つの検証は、「何を確かめれば検証が終わるか」をお客様と先に合意してから着手。Quest版はUnity 6で新規に作り、実働8日でピン配置・カメラ撮影・検査項目の選択・BIMモデルの表示と透過・2点指定の位置合わせまでを実装した。音声入力は既存のiPadアプリに組み込み、定型の発話から部屋・部位・検査項目を選ぶ方式を2日で実装した。どちらもClaude Codeを併用した。現場検証では、紙・iPadの選択式・iPadの音声・Questの4通りを比較した。

- 概要
  - 前任者からの引き継ぎ（Web・iPad・Quest）と再計画
  - iPadアプリの追加機能の実装、受入テスト対応、TestFlight・IPAでの配信
  - Webシステムの本番リリース、Node.js 20 → 24への更新
  - Meta Quest版の検査アプリの検証プロトタイプ開発
  - 音声による検査入力の検証プロトタイプ開発
  - 実際の建設現場での検証
  - 開発プロセス（品質確認の追跡可能性）の設計
  - 次年度の提案書・保守提案書の技術レビュー、見積項目の洗い出し

- 職務: エンジニア（最初の1か月は第三者チェック役、以降は開発の主担当）
  - 設計、実装、テスト
  - ビルド、配信、本番リリース作業
  - セキュリティリリースの影響調査と対応方針の提案
  - 顧客定例でのデモ・技術面の説明、議事録作成
  - 手順書の整備（配信、リリース、開発環境）
  - 提案書・見積のレビュー

- 技術要素
  - Unity 2022.3（C#）／ iPad
    - Xcode
    - TestFlight / App Store Connect
    - Enterprise配布（IPA）
    - iOSの音声認識
  - Unity 6 ／ Meta Quest 3S
    - Meta XR Core SDK
    - パススルーカメラ
    - GLB
  - Node.js
  - Microsoft Azure
    - Azure Functions
    - Azure DevOps（Repos / Pipelines）
    - Microsoft Entra ID
  - Claude Code（CLAUDE.mdによる開発フローの共有、検証プロトタイプの実装、コード調査と引き継ぎ文書の作成）

### 2026/6 〜 2026/8 : 建設業向けVE提案検索システムの機能追加（図面OCR・積算データとの連携）

社内に点在していたVE提案（品質を保ったままコストを下げる提案）のデータをまとめて検索し、選んだ項目から提案書を出力するWebシステムの機能追加プロジェクト。2024年の初回開発に続き、設計図のPDFをOCRで読み取る、または積算の内訳データを取り込み、過去のVE提案と照合して候補を出す機能を追加した。

納品日が先に決まっている中で照合の精度の調整が続き、作業の範囲が定まりにくいプロジェクトだった。また、WebアプリとOCR・照合の処理が別のリポジトリに分かれており、開発・検証・本番の3環境の状態を合わせて把握する必要があった。

開発の途中から、品質面の支援役として参加。その後、開発に専念する体制になり、実装と計画づくりの両方に入った。

実装では、図面PDFのアップロードからOCR、照合、候補の表示までの一連の流れを1日で通し、以降の約2か月でプルリクエストを20本作成した（図面上への読み取り位置の表示、図面の分類、提案書のExcel出力、照合結果をほかの利用者と共有する機能と、それに合わせた認可の見直しなど）。Webアプリと処理側の2つのリポジトリをClaude Codeに同時に読ませて開発した。照合の調整で以前の結果が悪くならないよう、お客様の○×の判定を正解として検索結果を評価する仕組みを作り、修正の前後で比べられるようにした。

計画では、お客様と優先順位を合意し直したうえで、納品日から逆算した道筋を毎朝15分で確かめる場を提案して定着させた。受け入れテストの計画は作業の依存関係を整理して組み直し、リリースの手順も設計した。

納品前には、セキュリティと性能のレビューで挙がった指摘を、「アプリケーション自体がリスクを持っているか」を基準に優先度を付けて仕分け、対応方針を決めた。データベースの権限設定も見直し、開発・検証・本番の3環境に適用した。

主担当のエンジニアとは、インフラのコード（Bicep）のレビューや指摘の精査を一緒に行い、判断と整理を分担しながら進めた。

- 概要
  - 図面OCRと照合機能の実装
  - 照合結果の共有機能と認可の見直し
  - 照合結果を評価する仕組みの作成
  - 開発計画・受け入れテスト計画の組み直し、リリース手順の設計
  - 納品前のセキュリティ・性能レビューと優先度付け
  - データベース権限の見直し
  - インフラコードのレビュー

- 職務: エンジニア
  - 設計、実装、テスト、コードレビュー
  - 検証環境へのデプロイ
  - 計画づくり、進み具合の確認の場の運営
  - 顧客ミーティングの進行・議事録作成

- 技術要素
  - Ruby on Rails（Devise）
  - Python ／ Azure Functions
  - Microsoft Azure
    - Azure SQL Database
    - Microsoft Entra ID / Entra External ID
    - マネージドID
    - Azure Bicep（What-If。レビュー）
    - Azure DevOps
  - Azure OpenAIを使ったOCR・照合処理
  - Power BI
  - GitHub
  - Claude Code（複数リポジトリの同時開発、セキュリティ・性能レビュー、検索結果の評価）

### 2022/11 〜 : 建設業でのBIMデータを用いたBIツールとの連携のPoC開発

**目的**: 建物の施工情報を持つBIMデータに含まれる情報を活用する。

**取り組んだこと**: BIMデータとBIツールとを連携させる仕組みを、PoCとして開発。

- 技術要素
  - Autodesk Platform Services
  - Power BI
  - Azure SQL Database
  - Azure Container Instance
  - Azure Container Registry
  - Azure Web Apps
  - Azure OpenAI Service
  - OpenAI API
  - LangChain
  - SQLite
  - Ruby on Rails

## 2019/07 ～ 2022/6 株式会社デンソー

### 2021/5/1 〜 2022/06 : 未来都市開発プロジェクト

- 概要
  - 開発体制づくり
  - サービス企画、設計
  - PoC
  - 技術調査

- 職務: エンジニア
  - アーキテクチャー設計
  - アーキテクチャー構築
  - 設計

- 技術要素
  - Flutter
  - Vue.js
  - アジャイル開発
  - モブプログラミング

### 2020/1/31 〜 2021/4/30 : 社内情報システムリプレイス

**状況**: EOLを迎えるシステム上で稼働しているサービスで、仕様や要件定義書などのドキュメントが無かった。開発当初から、コロナの感染拡大によるリモート開発の体制だった。

**取り組んだこと**: 現在運用している担当者など関係者から、必要な機能と要件を洗い出し、リプレイス開発を実施。

- 概要
  - サービス調査
  - サービスの開発・運用
  - ユーザーテスト

- 職務: エンジニア
  - プロダクトマネージメント
  - アーキテクチャー設計
  - アーキテクチャー構築
  - 設計
  - テスト
  - サービス運用

- 技術要素
  - Ruby on Rails
  - Vue.js
  - jQuery
  - AWS Cloud Front
  - AWS EC2
  - AWS Elastic Beanstalk
  - Amazon Aurora
  - Amazon S3
  - Trivy
  - AWS Fargate
  - AWS Lambda
  - Terraform
  - アジャイル開発
  - モブプログラミング

### 2019/7/1 〜 2020/1/31 : デザイン思考プロジェクト

**状況**: お客様が、新製品開発のためにデザイン思考を試したいと考えていた。

**取り組んだこと**: お客様とともに、企画やユーザー調査、仮説検証のためのプロトタイプの開発、ユーザーテストを実施。

- 職務: エンジニア
  - アーキテクチャー設計
  - アーキテクチャー構築
  - 設計
  - テスト

- 技術要素
  - PHP
  - Laravel
  - Vue.js
  - Azure WebApp
  - SQL Database
  - Azure Blob
  - アジャイル開発
  - モブプログラミング

## 2009/04 - 2019/06: 楽天株式会社

### 2017/05 - 2019/06: 新規 HR Tech&EdTech 立ち上げ

**状況**: 新規事業として、B2Bビジネスを立ち上げる。

**取り組んだこと**: PoCからサービスイン、その後のサービス改善やお客様の施策のコンサルティングなどを一貫して実施。

- 職務: エンジニア
  - アーキテクチャ設計、構築
  - 設計
  - テスト
  - 営業
  - サービス運用
  - カスタマーサポート
  - プログラミング
  - データ分析
  - ファシリテーション
- 技術要素
  - PHP
  - Laravel
  - Docker
  - Microsoft Azure
    - Azure WebApps
    - Azure Functions
    - Azure Storage
    - Azure Cosmos Db
    - Azure SQL Database
    - Azure Redis Cache
  - Git
  - アジャイル開発
  - モブプログラミング

### 2018/07 - 2018/09: ビジネス配属新卒向けエンジニア研修

**状況**: ビジネス配属の新卒向けのエンジニア研修。

**取り組んだこと**: メンターとして参加し、チーム開発のサポートや使用した技術の支援を実施。

- 職務: メンター
  - 技術サポート
  - 研修運営
- 技術要素
  - PHP
  - Java
  - Microsoft Azure
  - MySQL
  - Windows
  - Visual Studio Code
  - Scrum
  - アジャイル開発

### 2016/11 - 2017/04: 新規 CtoC シェアリングエコノミーサービス立ち上げ

**状況**: 途中から参画したプロジェクトで、インフラの構築やCI/CDの整備が足りていなかった。

**取り組んだこと**: インフラの構築とCI/CDの整備を担当。当時未経験であったJava Spring BootやRethinkDBについての情報をキャッチアップしながら、サービスに合わせた開発、テスト、プロダクション環境を構築。

- 職務: サーバーサイドエンジニア
  - システム構築
  - システム設計
  - 開発環境構築
  - コードレビュー
- 技術要素
  - Java
  - Spring Boot
  - Docker
  - Datadog
  - Splunk
  - Elasticsearch
  - RethinkDB
  - MySQL
  - Jenkins
  - Scrum

### 2016/07 - 2016/11: インシデントレポートシステムのリプレイス

- 職務: エンジニアリーダー
  - 開発プロセス改善
  - システム環境改善
  - プロダクト
- 技術要素
  - Ruby
  - Ruby on Rails
  - Redmine
  - Docker
  - Capistrano
  - HipChat

### 2013/02 - 2016/06: 社内サービスの新旧リプレイス、運用

**状況**: 外注で開発された社内サービスで、改修することができていなかった。

**取り組んだこと**: スクラムチームでリプレイスを実施。当時社内では事例が無かった、Active DirectoryなどWindows製品とRuby on RailsなどOSSとを組み合わせてシステムを開発した。

また開発を通じて、下記のようなOSSへのコントリビューションを行った。

- [Bugfix/filter parser fails to parse blackets by satoryu · Pull Request #157 · ruby-ldap/ruby-net-ldap](https://github.com/ruby-ldap/ruby-net-ldap/pull/157)
- [Bug Fix: Fails to generate filter parser when given string includes multibyte chars. by satoryu · Pull Request #66 · ruby-ldap/ruby-net-ldap](https://github.com/ruby-ldap/ruby-net-ldap/pull/66)
- [Specific errors subclassing Net::LDAP::Error by satoryu · Pull Request #183 · ruby-ldap/ruby-net-ldap](https://github.com/ruby-ldap/ruby-net-ldap/pull/183)
- [Raise Net::LDAP::ConnectionRefusedError when new connection is refused. by satoryu · Pull Request #213 · ruby-ldap/ruby-net-ldap](https://github.com/ruby-ldap/ruby-net-ldap/pull/213)
- [Net::LDAP#encryption accepts string by satoryu · Pull Request #239 · ruby-ldap/ruby-net-ldap](https://github.com/ruby-ldap/ruby-net-ldap/pull/239)
- [Drop support for ruby 1.9.3 by satoryu · Pull Request #240 · ruby-ldap/ruby-net-ldap](https://github.com/ruby-ldap/ruby-net-ldap/pull/240)

- 職務: エンジニア、スクラムマスター
- 技術要素
  - Ruby
  - Ruby on Rails
  - Redis
  - MySQL
  - Jenkins
  - Capistrano
  - Ansible
  - Scrum
  - LDAP
  - Active Directory

### 2011/09 - 2013/01: プライベート PaaS 環境構築、運用

- 職務: エンジニア
  - 導入支援
  - 開発
  - システム設計
  - テスト
  - 運用
- 技術要素
  - Ruby
  - Node.js
  - Ruby on Rails
  - Cloud Foundry
  - Chef
  - MongoDB
  - Redis
  - VMware

### 2010/05 - 2011/09: 出店者向け動画サービスの開発、運用

- 職務: エンジニア
  - 商用ツールの比較検討
  - 開発
  - テスト
  - 運用
- 技術要素
  - PHP
  - Kohana
  - MySQL

### 2010/05 - 2011/08: 新規プライベート画像ストレージサービスの開発、運用

### 2009/04 - 2010/04: 市場ユーザー向け商品通知サービスの開発、運用
