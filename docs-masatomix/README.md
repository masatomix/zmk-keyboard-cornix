# Cornix LP の ZMK ファームウェア（masatomix 版）

Cornix LP を ZMK で動かすための設定です。キーマップと長押しの判定は Keyball39 dash（[masatomix/keyball39_dash](https://github.com/masatomix/keyball39_dash) の `firmware/zmk`）と同じにしています。経緯は masatomix/task#1048 にあります。

2026-12-13 に RMK（[masatomix/rmk-cornix](https://github.com/masatomix/rmk-cornix)）から切り替えました。理由は、RMK のコミュニティ版では LED が使えなかったことと、Keyball と同じ ZMK の設定をそのまま使えることです。

## 構成

| 場所 | 内容 |
|---|---|
| `config/cornix.keymap` | キーマップ。keyball39_dash のキーマップを 50 キーに割り付けたもの |
| `config/west.yml` | ZMK 本体と追加モジュールの版。ZMK は keyball39_dash と同じコミットに固定 |
| `build.yaml` | ビルド対象。左・右・リセット用の 3 本。左右に `cornix_indicator`（LED 表示）を付ける |
| `patches/0001-hold-tap-achordion.patch` | 長押しの誤爆対策（Achordion）。keyball39_dash と同じもの |
| `tests/achordion/` | 上のパッチのテスト |
| `.github/workflows/build.yml` | パッチを当ててからビルドする。keyball39_dash の `build-zmk.yml` が元 |
| `boards/` | 基板定義。フォーク元（hitsmaxft/zmk-keyboard-cornix）のまま |

追加モジュールは次のとおりです。

- `zmk-rgbled-widget`（hitsmaxft 版）: 左右 2 個ずつの RGB LED に電池残量と接続状態を表示する
- `zmk-persistent-layers`: JIS/US の状態を接続先ごとに記憶する

## キーの位置

```
 0  1  2  3  4  5            6  7  8  9 10 11
12 13 14 15 16 17           18 19 20 21 22 23
24 25 26 27 28 29 30     31 32 33 34 35 36 37
38 39 40    41 42 43     44 45 46    47 48 49
```

- 30 と 31 はエンコーダーの押し込みです（左が消音、右がマウスの中ボタン）。
- 下段は、左が「手のひら側 38〜40、親指 41〜43」、右が「親指 44〜46、手のひら側 47〜49」です。
- 外側の列（0・12・24 と 11・23・37）と 47・49 は、Keyball39 に対応するキーがないので何も割り当てていません。

## 層

### 0 BASE

ふだんの層。ホーム段は長押しで修飾キー（A/Cmd、S/Option、D/Ctrl、F/Shift。右手は左右対称）。Q と P は 0.4 秒長押しで SYS 層。

```
&none            &lt_sys SYS Q    &kp W            &kp E            &kp R            &kp T                                                 &kp Y            &kp U            &kp I            &kp O            &lt_sys SYS P    &none
&none            &hgl LGUI A      &hml LALT S      &hml LCTRL D     &hsl LSHFT F     &lt MOUSE G                                           &kp H            &hsr RSHFT J     &hmr RCTRL K     &hmr RALT L      &hgr RGUI SEMI   &none
&none            &kp Z            &kp X            &kp C            &kp V            &kp B            &kp C_MUTE          &mkp MCLK        &kp N            &kp M            &kp COMMA        &kp DOT          &lt MOUSE FSLH   &none
&kp LSHFT        &mt LALT TAB     &mtg LGUI LANG1  &mo SYM          &lt NAV SPACE    &lt FKEYS LANG2                                       &kp BSPC         &lt NAV RET      &lt SYM GRAVE    &none            &lt SYM GRAVE    &none
```

### 1 JIS

JIS 配列として認識される PC 用の上書き。`;` と `` ` `` だけ差し替える。FKEYS 層の R で入、E で切。接続先（Bluetooth 0〜4 / USB）ごとに記憶する。

```
&trans           &trans           &trans           &trans           &trans           &trans                                                &trans           &trans           &trans           &trans           &trans           &trans
&trans           &trans           &trans           &trans           &trans           &trans                                                &trans           &trans           &trans           &trans           &hgr_jis RGUI 0  &trans
&trans           &trans           &trans           &trans           &trans           &trans           &trans              &trans           &trans           &trans           &trans           &trans           &trans           &trans
&trans           &trans           &trans           &trans           &trans           &trans                                                &trans           &trans           &lt_jis SYM 0    &trans           &lt_jis SYM 0    &trans
```

### 2 FKEYS

左親指の内（英数）を長押し。F1〜F12、スクリーンショット（U・I。1 回押しが Mac、2 回押しが Windows）、JIS/US 切替（E・R）。

```
&trans        &kp F11       &kp F12       &jis_off JIS  &jis_on JIS   &trans                                       &trans        &td_ss1       &td_ss2       &trans        &trans        &trans
&trans        &kp F1        &kp F2        &kp F3        &kp F4        &kp F5                                       &kp F6        &kp F7        &kp F8        &kp F9        &kp F10       &trans
&trans        &trans        &trans        &trans        &trans        &trans        &trans           &trans        &trans        &trans        &trans        &trans        &trans        &trans
&trans        &trans        &trans        &trans        &trans        &trans                                       &trans        &trans        &trans        &trans        &trans        &trans
```

### 3 NAV

左親指の中（Space）か右親指の中（Enter）を長押し。矢印、PgUp/PgDn、音量、Delete。

```
&trans              &kp LC(UP)          &kp LC(DOWN)        &kp PG_UP           &kp UP              &kp F11                                                        &trans              &trans              &trans              &kp PG_UP           &kp UP              &trans
&trans              &hml LGUI C_VOL_DN  &hml LALT C_VOL_UP  &hml LCTRL DEL      &hml LSHFT RIGHT    &kp LA(ESC)                                                    &kp LEFT            &hmr RSHFT DOWN     &hmr RCTRL UP       &hmr RALT RIGHT     &trans              &trans
&trans              &mkp MB4            &mkp MB5            &kp PG_DN           &kp DOWN            &kp LEFT            &trans                 &trans              &kp DOWN            &trans              &trans              &kp PG_DN           &trans              &trans
&trans              &trans              &trans              &trans              &trans              &trans                                                         &kp DEL             &trans              &trans              &trans              &trans              &trans
```

### 4 SYM

左親指の外、または右親指の外（`` ` ``）を長押し。記号と数字。

```
&trans         &td_exlm       &td_at         &kp HASH       &kp DLLR       &kp PRCNT                                       &kp CARET      &kp AMPS       &kp STAR       &kp LPAR       &kp RPAR       &trans
&trans         &hml LGUI N1   &hml LALT N2   &hml LCTRL N3  &hml LSHFT N4  &kp N5                                          &kp N6         &hmr RSHFT N7  &hmr RCTRL N8  &hmr RALT N9   &hmr RGUI N0   &trans
&trans         &kp BSLH       &td_quo        &td_prn        &td_cbr        &td_brc        &trans            &trans         &kp EQUAL      &kp MINUS      &trans         &trans         &trans         &trans
&trans         &trans         &trans         &trans         &trans         &trans                                          &trans         &trans         &trans         &trans         &trans         &trans
```

### 5 SYM_JIS

JIS 層が入っているときに SYM 層を押すと自動で重なる。JIS でずれる記号だけ差し替える。

```
&trans        &td_exlm_j    &td_at_j      &trans        &trans        &trans                                       &kp EQUAL     &kp LS(N6)    &kp LS(SQT)   &kp LS(N8)    &kp LS(N9)    &trans
&trans        &trans        &trans        &trans        &trans        &trans                                       &trans        &trans        &trans        &trans        &trans        &trans
&trans        &mm_jis_bsls  &td_quo_j     &td_prn_j     &td_cbr_j     &td_brc_j     &trans           &trans        &mm_jis_eql   &mm_jis_mins  &trans        &trans        &trans        &trans
&trans        &trans        &trans        &trans        &trans        &trans                                       &trans        &trans        &trans        &trans        &trans        &trans
```

### 6 MOUSE

G か `/` を長押し。H J K L でポインタ移動、M `,` `.` が左・中・右クリック、左親指の中も左クリック、Z X が戻る・進む。

```
&trans           &trans           &trans           &trans           &trans           &trans                                                &trans           &trans           &trans           &trans           &trans           &trans
&trans           &trans           &trans           &trans           &trans           &trans                                                &mmv MOVE_LEFT   &mmv MOVE_DOWN   &mmv MOVE_UP     &mmv MOVE_RIGHT  &trans           &trans
&trans           &mkp MB4         &mkp MB5         &trans           &trans           &trans           &trans              &trans           &trans           &mkp LCLK        &mkp MCLK        &mkp RCLK        &trans           &trans
&trans           &trans           &trans           &trans           &mkp LCLK        &trans                                                &trans           &trans           &trans           &trans           &trans           &trans
```

### 7 SYS

Q か P を 0.4 秒長押し。H J K L ; = Bluetooth 0〜4、N = USB/BLE 切替、M を 2 秒長押し = 選択中のペアリング情報を削除、`,` = 電池残量を LED 表示、`.` = 接続状態を LED 表示、右親指の外と手のひら側の中 = ブートローダー。

```
&trans            &trans            &trans            &trans            &trans            &trans                                                   &trans            &trans            &trans            &trans            &trans            &trans
&trans            &trans            &trans            &trans            &trans            &trans                                                   &bt BT_SEL 0      &bt BT_SEL 1      &bt BT_SEL 2      &bt BT_SEL 3      &bt BT_SEL 4      &trans
&trans            &trans            &trans            &trans            &trans            &trans            &trans               &trans            &out OUT_TOG      &bt_clr_hold 0 0  &ind_bat          &ind_con          &trans            &trans
&trans            &trans            &trans            &trans            &trans            &trans                                                   &trans            &trans            &bootloader       &trans            &bootloader       &trans
```

## 同時押し（BASE と JIS の層だけ）

| 押すキー | 出るもの |
|---|---|
| J + K | Esc |
| D + F | Tab |
| F + / | ? |

## Keyball39 dash との違い

- ボールがないので、自動で入るマウス層と SNIPE 層はありません。代わりに MOUSE 層でポインタをキーで動かします。
- Keyball の右親指の外のキー（`` ` ``/SYM、SYS 層ではブートローダー）は、Cornix では右親指の外（46）と手のひら側の中（48）の 2 か所に置いています。48 は RMK のときの位置です。
- 層の番号が違います（Keyball は 10 層、Cornix は 8 層）。
- スリープや Bluetooth の細かい設定は、フォーク元の基板定義のままです。Keyball の設定（15 分でスリープなど）は入れていません。

## ビルド

`boards/`、`config/`、`patches/`、`tests/`、`build.yaml` を変えて push すると、GitHub Actions の「Build ZMK firmware」が動きます。手動で動かすときは次のとおりです。

```bash
gh workflow run "Build ZMK firmware" --repo masatomix/zmk-keyboard-cornix --ref <ブランチ>
gh run download <run-id> --repo masatomix/zmk-keyboard-cornix --name firmware --dir <保存先>
```

成果物は 3 つです。

| ファイル | 書き込み先 |
|---|---|
| `cornix_left_default_nosd.uf2` | 左手（親機） |
| `cornix_right_nosd.uf2` | 右手（子機） |
| `cornix_reset.uf2` | 設定とペアリング情報を消すとき、左右それぞれに書く |

## 書き込み

1. 書き込む側を USB でつなぎ、リセットボタンをダブルクリックする。Mac に `cornix` というドライブが出る。
2. uf2 をコピーする（`cp -X <ファイル> /Volumes/cornix/`、または Finder でドラッグ）。
3. コピーが終わるとドライブが消えて再起動する。「ディスクの不正な取り出し」の警告は正常。

- キーマップだけ変えたときは、左右に本体を 1 回ずつ書けば済みます。
- RMK から切り替えるとき、または左右がつながらなくなったときは、左右それぞれ「リセット用 → 本体」の順に書き、Mac の Bluetooth 設定から古い Cornix を削除してペアリングし直します。
- コピーの最後に入出力エラーが出ることがあります。そのときはもう一度ダブルクリックして書き直します。

ZMK も RMK も書き込み先は 0x1000 始まり（SoftDevice なし）で、ブートローダーは共通です。RMK に戻すときは、同じ手順で rmk-cornix の `Cornix-central.uf2`（左）と `Cornix-peripheral.uf2`（右）を書きます。

## 実機で確認したこと（2026-12-13、macOS 26）

- フォーク元の標準キーマップに `cornix_indicator` を足した版: 左右とも入力でき、LED が光った。
- Keyball のキーマップを載せた版: 左右とも書き込みは成功した。

次のものは未確認です。

- Bluetooth を長時間使ったときの安定性。2026-02 に ZMK を試したときは macOS 26.3 で接続が切れやすく、原因は分からないまま RMK に戻している。
- 各層のキー、同時押し、SYS 層（Bluetooth 切替、ペアリング情報の削除、LED 表示、ブートローダー）、JIS/US 切替、MOUSE 層。
- エンコーダーの回転。基板定義でエンコーダーが無効のままなので、回しても何も起きないはず。

## フォーク元の取り込み

`upstream`（hitsmaxft/zmk-keyboard-cornix）の main を取り込むときは、`build.yaml`、`config/west.yml`、`config/cornix.keymap`、`.github/workflows/build.yml` が衝突します。この 4 つは masatomix 版を残します。ZMK の版を上げるときは、パッチが当たることとテストが通ることを確認します。
