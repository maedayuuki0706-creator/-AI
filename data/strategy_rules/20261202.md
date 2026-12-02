# 勝ちルール探索レポート

対象 6699R / 66日 / 的中率 43.8% / 回収率 73.3% / 収支 -2,089,170円

## 運用ルール

- 1日だけの好成績は採用しない
- 古い70%で発見し、新しい30%で再現した条件だけ候補にする
- 最低サンプル: 学習40R / 検証24R / 検証2日
- マーチン・負け追いは勝ちルールとして扱わない

## 検証済みプラス候補

- venue=下関 / wind=2-3m: 検証 24R / 的中45.8% / ROI109.6%

## 見送り候補

- venue=福岡 / tide_level=mid: 検証 27R / 的中25.9% / ROI19.9%
- venue=鳴門 / slit_shape=outer_pressure: 検証 26R / 的中15.4% / ROI22.5%
- venue=福岡 / tide_phase=falling: 検証 39R / 的中30.8% / ROI29.2%
- venue=丸亀 / grade=B: 検証 24R / 的中29.2% / ROI37.8%
- venue=福岡 / attack_lane=none: 検証 31R / 的中38.7% / ROI38.5%
- venue=福岡 / slit_shape=outer_pressure: 検証 30R / 的中40.0% / ROI38.5%
- attack_style_prior=dominant_makurizashi: 検証 29R / 的中24.1% / ROI39.3%
- venue=津 / grade=A: 検証 27R / 的中40.7% / ROI40.3%
- tide_phase=falling / slit_shape=flat_or_inner: 検証 33R / 的中33.3% / ROI40.6%
- venue=鳴門 / grade=B: 検証 33R / 的中33.3% / ROI41.1%
- venue=三国 / wave=0-2cm: 検証 31R / 的中38.7% / ROI41.9%
- venue=福岡 / grade=C: 検証 31R / 的中32.3% / ROI43.2%
- venue=桐生 / wave=0-2cm: 検証 33R / 的中27.3% / ROI43.5%
- venue=浜名湖: 検証 49R / 的中34.7% / ROI43.8%
- venue=児島 / tide_phase=rising: 検証 34R / 的中32.4% / ROI44.8%
- venue=福岡 / wave=3-6cm: 検証 61R / 的中42.6% / ROI44.9%
- venue=桐生 / grade=A: 検証 24R / 的中33.3% / ROI45.3%
- venue=鳴門 / tide_phase=rising: 検証 48R / 的中35.4% / ROI45.4%
- venue=鳴門 / wave=3-6cm: 検証 40R / 的中32.5% / ROI45.5%
- venue=常滑 / grade=B: 検証 29R / 的中24.1% / ROI45.5%
