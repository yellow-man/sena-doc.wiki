# 運用関連

- Subversion
    - [[リポジトリ操作]]

- iptables
    - [[iptablesルール設定]]

- git
    - [[git tag打ち]]

# Sena関連

- [[バッチ一覧]]

※メモリの都合上処理がかぶると起動しない。。。

* 銘柄一覧インポートバッチ
    * yokohama.yellow_man.sena.jobs.ImportStocks
        * 取得元が日曜更新とのことなので、毎週月曜、木曜（念の為）：04:00起動

* 企業スケジュールインポートバッチ（※銘柄一覧に依存）
    * yokohama.yellow_man.sena.jobs.ImportCompanySchedules
        * 毎週月曜：05:00起動

* 企業スケジュールエクスポートバッチ（※銘柄一覧、企業スケジュールに依存）
    * yokohama.yellow_man.sena.jobs.ExportCompanySchedules
        * 毎週火曜：03:00起動

* 信用残インポートバッチ（※銘柄一覧に依存）
    * yokohama.yellow_man.sena.jobs.ImportDebitBalances
        * 毎週火曜、水曜：18:30起動（信用残の更新が確かこの辺）

* 企業指標インポートバッチ（※銘柄一覧に依存）
    * yokohama.yellow_man.sena.jobs.ImportIndicators
        * 毎週金曜：03:00起動

* 企業財務インポートバッチ（※銘柄一覧に依存）
    * yokohama.yellow_man.sena.jobs.ImportFinances
        * 毎週土曜：03:00起動

* 企業財務情報前年比更新バッチ（※銘柄一覧、企業財務に依存）
    * yokohama.yellow_man.sena.jobs.UpdateFinancesSetRate
        * 毎週土曜：12:00起動
