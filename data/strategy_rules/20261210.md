# 勝ちルール探索レポート

対象 6845R / 70日 / 的中率 43.8% / 回収率 73.4% / 収支 -2,122,470円

## 運用ルール

- 1日だけの好成績は採用しない
- 古い70%で発見し、新しい30%で再現した条件だけ候補にする
- 最低サンプル: 学習40R / 検証24R / 検証2日
- マーチン・負け追いは勝ちルールとして扱わない

## 検証済みプラス候補

- venue=芦屋 / wind=0-1m: 検証 39R / 的中69.2% / ROI163.2%
- venue=芦屋 / wave=0-2cm: 検証 51R / 的中60.8% / ROI133.9%
- venue=唐津 / wave=3-6cm: 検証 24R / 的中50.0% / ROI105.1%

## 見送り候補

- venue=福岡 / tide_level=mid: 検証 24R / 的中25.0% / ROI19.8%
- venue=福岡 / tide_phase=falling: 検証 38R / 的中31.6% / ROI30.0%
- venue=福岡 / attack_lane=none: 検証 28R / 的中39.3% / ROI40.2%
- venue=三国 / wave=0-2cm: 検証 32R / 的中37.5% / ROI40.9%
- venue=福岡 / slit_shape=outer_pressure: 検証 26R / 的中42.3% / ROI42.0%
- venue=福岡 / wave=3-6cm: 検証 58R / 的中39.7% / ROI42.8%
- venue=福岡 / grade=C: 検証 27R / 的中29.6% / ROI43.5%
- score=60-74 / head_gap=5-9pt: 検証 69R / 的中37.7% / ROI45.0%
- head_gap=20pt+ / slit_shape=outer_attack_4: 検証 46R / 的中34.8% / ROI45.1%
- venue=鳴門 / wave=3-6cm: 検証 32R / 的中31.2% / ROI45.6%
- venue=児島: 検証 33R / 的中36.4% / ROI45.8%
- venue=鳴門 / tide_phase=rising: 検証 37R / 的中35.1% / ROI46.6%
- slit_shape=outer_attack_4: 検証 75R / 的中36.0% / ROI47.8%
- venue=福岡: 検証 77R / 的中39.0% / ROI47.9%
- score=60-74 / head_gap=<5pt: 検証 77R / 的中36.4% / ROI49.3%
- venue=福岡 / wind=2-3m: 検証 56R / 的中35.7% / ROI49.4%
- venue=福岡 / grade=B: 検証 27R / 的中48.1% / ROI49.8%
- venue=平和島 / grade=C: 検証 37R / 的中27.0% / ROI50.3%
- venue=常滑 / grade=B: 検証 24R / 的中25.0% / ROI52.1%
- venue=下関 / grade=A: 検証 33R / 的中42.4% / ROI52.6%
