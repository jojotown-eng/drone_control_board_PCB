JST PA 横型（Side entry type）KiCad フットプリント集

対応品番: S02B-PASK-2, S03B-PASK-2, S04B-PASK-2, S05B-PASK-2, S07B-PASK-2
ピッチ 2.00 mm。スルーホールの横向き PA ヘッダ専用。

根拠：JST 公式 ePA-F.pdf, p.3（PC board layout / Side entry type）
https://www.jst-mfg.com/product/pdf/eng/ePA-F.pdf

設計値:
・信号穴中心は X=0,2,4,...mm; Y=0mm、穴径 0.80mm、パッド径1.40mm
・保持穴中心は X=-1.50mm と X=A+1.50mm; Y=-2.10mm、穴径1.10mm
・A=2.0×(極数-1)mm
・F.Fab の外形は B=A+4mm と公称奥行8.2mmに基づく簡略外形。
・フットプリントの1番ピンは左側（部品搭載面からのメーカー図）。
・保持穴はNPTHとして設定。公式図にはめっき仕様明記なし。

重要: ユーザー作成の未実装検証モデルです。特に保持穴の寸法公差、実物の向き、CrtYd、Fab外形、
ドリル径/めっき指定を確認し、基板発注前にメーカー図面と1:1で照合してください。

使用方法: KiCad → 設定 → フットプリントライブラリ管理 → 既存ライブラリ追加 → この.prettyフォルダを選択。
シンボル: Connector_Generic:Conn_01xNN 等を使用。
