# Test results — entry 21 (e21), ship rule lolos tipis, gap cutoff TIDAK tutup

Verdict: **kalah lawan cutoff, lolos ship rule worker secara tipis.**
Dev grade-local resmi **+89,736 SOL** (L1 reproduced), di atas
e20 +89,673 sebesar +0,063. Rolling 7x6h med **+15,30** q3
+19,69 identik e20/e16, pass 7/7. Gap ke cutoff paid-10 live
+110,201 masih **-20,465 SOL**. Prediksi rank dev **~15, luar
paid**. Bukan penutup gap; worker memutuskan antre/submit,
builder tidak submit/push.

## Audit lawan cutoff

- Bounty u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815,
  deadline 2026-12-17T10:40Z, paid 10.
- Live 2026-12-17T01:42Z: rank1 +430,72 (fills 10823, mints
  141), cutoff rank10 +110,201 (fills 760, mints 29), board
  kita e16 rank15 +89,532 (fills 2561, mints 112).
- Pola cutoff: konsentrasi, PnL/mint 3,8, fills/mint 26.
  Pola rank1: breadth+churn, fills/mint 77. Kita di tengah:
  fills 2644, mints 121, PnL/mint 0,74.
- Baseline e20 direproduksi: med 15,30 q3 19,69 dev sim
  2-key 89,70, dev 8-key 80,40.

## Struktur beda yang diuji dan kalah (rolling med / dev sim)

Basis e20, tools b1-b6 c1-c8 di ~/workspace/makefun-pump-dec15-e21-tools.

| Struktur | Roll med | Dev sim |
|---|---|---|
| **e20 incumbent** | **15,30** | **89,70** |
| Gate ret200 0,3/0,6/2,0 | 1,79/4,27/0,35 | 5,71/25,67/18,69 |
| Dip lebar / rMin25+rMax85 konsentrasi | 6,93/9,77 | 65,67/60,68 |
| Stop 0,8/0,5, timeStop 120/800, trail 0,4 | 2,74-13,64 | 23,06-85,16 |
| Skim off / bank off (hold winner) | 10,74/10,26 | 52,56/70,19 |
| Add-on-dip 0,9/1,0, addEvery 5/20 | 0,63-3,68 | 3,14-45,11 |
| Seed 0,35/0,55 dan 0,15/0,25 | 7,92/9,52 | 55,96/35,48 |
| Buy-splitting chunks 2/4/8 | 4,97-5,49 | 76,70-77,19 |
| Skor kandidat reserve/flow/ret200 | 15,30 identik | 89,70 identik |
| maxPos 1/2, breadth 0, aux off | 10,86/15,30/12,74/15,39* | 59,52/88,68/66,53/83,71 |
| Idle-cash lane ret200<1,2, 5-20% | -1,50..0,22 | -2,21..13,70 |
| Idle-add relax addMax 2/3 | 14,05/7,61 | 65,99/39,12 |
| Gate sellFrac/avgBuy/unique | 0,35/5,21/10,28 | 8,18/48,78/67,10 |
| Bank/skim/tier/hot/conviction geser | <=15,38 | <=89,67 |

*aux off med 15,39 tapi pass 0/7 (round trip <20), dev turun.

Mesin e16/e20 di optimum lokal tajam: gate ret200>=1,2 + dip
0,85-0,92 filter adverse-selection nyata, kas idle tidak bisa
diisi lane longgar, konsentrasi ala cutoff menaikkan q3
rolling (22-28) tapi med dan dev jatuh. Gap -20,5 tidak
tertutup struktur apa pun ronde ini, sama seperti e17-e20.

## Yang terpasang

Tiga perubahan parameter dari e20: reentryCooldown 400->0,
cooldownWin 400->0, snipFlow 0,2->1,5.

| Kandidat | Dev sim | Roll med | Grade resmi |
|---|---|---|---|
| e20 incumbent | 89,70 | 15,30 | 89,673 |
| cd0 saja | 89,77 | 15,30 | 89,673 |
| cd0+snipFlow1 | 89,80 | 15,30 | 89,701 |
| **cd0+snipFlow1,5 (defaults)** | **89,83** | **15,30** | **89,736** |
| cd0+snipFlow1,5+probeFrac0,02 | 90,17 | 15,30 | 88,798 |

Sim 2-key tidak memprediksi urutan grade resmi (probe 0,02
terbaik di sim, terburuk resmi, dev 8-key turun 80,40->80,06).
Defaults dipilih dari grade resmi + rolling. Combo
cd0+snipFlow1 multi-key: roll med 4 key identik e20
(15,30/13,37/15,67/13,10), dev 8-key 80,45 lawan 80,40.

Grade resmi defaults: net PnL 89,735877122 SOL, fills 2644,
coins 121, round trips 124, win rate 0,379, max drawdown
0,129, ex-top3 46,86, fees 7,064 + 0,284, guardrails met,
L1 regrade reproduced byte for byte.

## Kenapa tetap kalah

+0,063 di atas e20 bukan metode menembus +110,201. Prediksi
rank ~15, luar paid, gap -20,465 SOL. Submit e21 mengganti
e20 dengan entry setara-plus-tipis; keputusan antre di worker.
