# CLAUDE.md

このリポジトリは左右分割・トラックボール/トラックパッド対応キーボード「双掌 (sosho)」向けの
ZMK ファームウェア設定 (config repo) である。ファームウェア本体のコードは持たず、west マニフェスト
経由で zmkfirmware/zmk を取得し、この repo は shield 定義とビルドマトリクスのみを管理する。

ユーザ向けの機能仕様 (レイヤー構成・キーマップ・LED 色・エンコーダ/ポインタ操作) は `README.md`
に詳しい。本ファイルはエージェントが作業する上での構造・ビルド・規約をまとめる。

## リポジトリ構造

```
config/
  west.yml                          west マニフェスト。zmk 本体と zmk-rgbled-widget を取得
  boards/shields/sosho/
    Kconfig.shield                  4 つの SKU (L/R x trackball/trackpad) のシンボル定義
    Kconfig.defconfig               SKU ごとの既定 Kconfig (Central/Peripheral, POINTING 等)
    sosho.zmk.yml                   shield メタデータ (ZMK Studio 用)
    sosho.dtsi / sosho_L.dtsi / sosho_R.dtsi   共通・左右の devicetree
    sosho.keymap                    全レイヤーのキーマップ (base/NUM/SYMBOL/MOUSE/SCROLL/CONFIG)
    sosho.layout.json               物理レイアウト定義
    sosho-layouts.dtsi              レイアウト用 dtsi
    sosho_{L,R}_{trackball,trackpad}.conf      SKU ごとの Kconfig 設定
    sosho_{L,R}_{trackball,trackpad}.overlay   SKU ごとの devicetree overlay
build.yaml                          GitHub Actions のビルド対象マトリクス
CMakeLists.txt                      src/boot_delay_hack.c を zephyr_sources に追加
src/boot_delay_hack.c               起動直後に busy-wait を入れる起動安定化ハック
zephyr/module.yml                   この repo を Zephyr モジュール (board_root) として登録
.github/workflows/build.yml         zmkfirmware の build-user-config.yml を呼ぶだけ
```

## 実機構成と SKU

shield は L/R x trackball/trackpad の 4 SKU を `Kconfig.shield` で出し分ける。
実際に使う組合せは以下で、`build.yaml` の `include` で選択している。

- R 側 = トラックボール / Central (`sosho_R_trackball`)
- L 側 = トラックパッド / Peripheral (`sosho_L_trackpad`)
- 設定リセット用に `settings_reset` もビルドする

未使用の組合せ (R_trackpad / L_trackball) のファイルは残してあるが、既定ではビルドしない。
ボード は `xiao_ble/nrf52840/zmk` (Seeeduino XIAO BLE)。RGB は `rgbled_adapter` を併用。
R 側 (Central) は ZMK Studio を有効化している (`-DCONFIG_ZMK_STUDIO=y`)。

## ビルド

通常は GitHub Actions でビルドする。`build.yml` が zmkfirmware の `build-user-config.yml`
ワークフローを呼び、`build.yaml` の各エントリをビルドして artifact (uf2) を生成する。

ビルド対象を変える場合は `build.yaml` の `include` を編集する。新しい SKU の組合せを足すには
`Kconfig.shield` のシンボルと対応する `.conf` / `.overlay` を用意した上で `build.yaml` に追記する。

ローカルでビルドする場合は west を使う (例: `west build -d build/right -b xiao_ble/nrf52840/zmk
-- -DSHIELD=sosho_R_trackball`)。zmk 本体は `config/west.yml` の manifest 経由で取得される。

## 依存モジュール

`config/west.yml` で取得する外部プロジェクト:

- `zmkfirmware/zmk` (revision: main) — ファームウェア本体
- `caksoylar/zmk-rgbled-widget` (revision: main) — レイヤー/バッテリ状態を RGB LED で表示

レイヤー LED 色表示は `CONFIG_RGBLED_WIDGET_SHOW_LAYER_COLORS=y` で有効化しており、
Central (右) 側のみ動作する。詳細は `README.md` の「レイヤー LED 色」を参照。

## コーディング規約

`.editorconfig` に従う。

- 文字コード UTF-8 / 改行 LF / 末尾改行あり / 行末空白除去
- インデントはスペース。既定 4。`*.{yml,yaml,json}` は 2、`*.md` は 2 (md は行末空白を残す)

## 作業上の注意

- 起動安定化ハック (`src/boot_delay_hack.c`) は `SYS_INIT(..., POST_KERNEL, 10)` で
  起動直後に約 2 秒 busy-wait する。分割ペアリング絡みの起動不安定への対処であり、安易に消さない。
- キーマップを変更したら `README.md` のキーマップ図・レイヤー表との整合を保つこと。
- shield 名・キーボード名は全 SKU で `sosho` に統一されている (`ZMK_KEYBOARD_NAME`)。
```
