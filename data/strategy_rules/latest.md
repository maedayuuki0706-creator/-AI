# 勝ちルール探索レポート

対象 6817R / 68日 / 的中率 43.8% / 回収率 73.3% / 収支 -2,118,950円

## 運用ルール

- 1日だけの好成績は採用しない
- 古い70%で発見し、新しい30%で再現した条件だけ候補にする
- 最低サンプル: 学習40R / 検証24R / 検証2日
- マーチン・負け追いは勝ちルールとして扱わない

## 検証済みプラス候補

- venue=芦屋 / wind=0-1m: 検証 50R / 的中66.0% / ROI140.6%
- venue=芦屋 / wave=0-2cm: 検証 62R / 的中59.7% / ROI137.1%

## 見送り候補

- venue=福岡 / tide_level=mid: 検証 27R / 的中25.9% / ROI19.9%
- venue=鳴門 / slit_shape=outer_pressure: 検証 25R / 的中16.0% / ROI23.5%
- tide_phase=falling / slit_shape=flat_or_inner: 検証 24R / 的中29.2% / ROI27.0%
- venue=福岡 / tide_phase=falling: 検証 39R / 的中30.8% / ROI29.2%
- venue=福岡 / attack_lane=none: 検証 31R / 的中38.7% / ROI38.5%
- venue=福岡 / slit_shape=outer_pressure: 検証 30R / 的中40.0% / ROI38.5%
- venue=児島: 検証 38R / 的中31.6% / ROI39.4%
- venue=鳴門 / grade=B: 検証 30R / 的中30.0% / ROI40.1%
- venue=津 / grade=A: 検証 27R / 的中40.7% / ROI40.3%
- venue=三国 / wave=0-2cm: 検証 31R / 的中38.7% / ROI41.9%
- score=60-74 / head_gap=5-9pt: 検証 75R / 的中36.0% / ROI42.8%
- venue=福岡 / grade=C: 検証 31R / 的中32.3% / ROI43.2%
- venue=鳴門 / wave=3-6cm: 検証 39R / 的中30.8% / ROI43.7%
- venue=児島 / wave=3-6cm: 検証 28R / 的中39.3% / ROI43.7%
- venue=鳴門 / tide_phase=rising: 検証 47R / 的中34.0% / ROI43.9%
- venue=児島 / tide_phase=rising: 検証 28R / 的中28.6% / ROI44.5%
- venue=福岡 / wave=3-6cm: 検証 61R / 的中42.6% / ROI44.9%
- attack_style_prior=dominant_makurizashi: 検証 29R / 的中27.6% / ROI45.0%
- venue=平和島 / grade=C: 検証 51R / 的中23.5% / ROI46.4%
- venue=福岡: 検証 84R / 的中39.3% / ROI46.8%
