# ZMK（4mple Lab 版）

**[ZMK](https://github.com/zmkfirmware/zmk) に、Studio の独自機能を使うための変更を加えた版です。**

[cormoran/zmk](https://github.com/cormoran/zmk) の `main+dya` ブランチをもとに、公式 ZMK の最新を取り込んでいます。
[4mple Keeb Studio](https://github.com/4mplelab/keeb-studio) や [Keymap Viewer](https://github.com/4mplelab/keymap-viewer) から、キーボードの設定や状態を読み書きするのに使います。

---

## ✨ 公式の ZMK に足しているもの

| 機能 | 内容 |
| --- | --- |
| Studio の独自の命令 | モジュールが ZMK Studio の通信に、自分の命令を足せるようにする |
| 左右の中継 | 分割キーボードで、設定やイベントを左右に伝える |
| Studio の通信の修正 | BLE での広告、送信が止まる問題など |
| 省電力の時間 | アイドル・スリープまでの時間を、FW を書き換えずに変える |
| キーマップの読み取り | 書き込み時のキーマップと、未保存のキーを調べる（fast-keymap が使う） |
| マウス操作のキー | マウスの移動・スクロールのキーを Studio から設定できるようにする |
| `ignore-key-positions` | hold-tap・tap-dance の判定に使わないキー位置を指定する（タッチセンサーのキーなど） |
| 有線の分割の切り替え | USB から給電されている間だけ有線を使い、ケーブルが抜けたら無線に戻る |
| 電池の残量の目安 | 電圧と残量の対応を、キーボードごとに指定する |

どの機能も、cormoran さんの変更をそのまま使っています。
このブランチで足した変更は、公式の ZMK を取り込んだときの衝突の解消だけです。

---

## 🚀 使い方

`config/west.yml` の `zmk` を、このリポジトリに替えます。

```yaml
manifest:
  remotes:
    - name: 4mplelab
      url-base: https://github.com/4mplelab
  projects:
    - name: zmk
      remote: 4mplelab
      revision: main+4mple   # 動作を確かめたコミットに固定するのがおすすめ
      import: app/west.yml
  self:
    path: config
```

使うモジュール（fast-keymap、runtime-combo など）の追加方法は、それぞれの README を参照してください。

---

## 🔄 更新の方針

- 公式の ZMK（`zmkfirmware/zmk` の `main`）を、ときどき取り込みます
- cormoran さんの `main+dya` の更新は、必要なときに取り込みます
- ブランチは `main+4mple` です。`main` は cormoran/zmk から複製したままで、使いません

---

## 📄 ライセンス

[MIT](LICENSE)。ZMK の貢献者と cormoran さんの成果物です。

---

## ZMK について（公式の README）

[![Discord](https://img.shields.io/discord/719497620560543766)](https://zmk.dev/community/discord/invite)
[![Build](https://github.com/zmkfirmware/zmk/workflows/Build/badge.svg)](https://github.com/zmkfirmware/zmk/actions)
[![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-v2.0%20adopted-ff69b4.svg)](CODE_OF_CONDUCT.md)

[ZMK Firmware](https://zmk.dev/) is an open source ([MIT](LICENSE)) keyboard firmware built on the [Zephyr™ Project](https://www.zephyrproject.org/) Real Time Operating System (RTOS). ZMK's goal is to provide a modern, wireless, and powerful firmware free of licensing issues.

Check out the website to learn more: https://zmk.dev/.

You can also come join our [ZMK Discord Server](https://zmk.dev/community/discord/invite).

To review features, check out the [feature overview](https://zmk.dev/docs/). ZMK is under active development, and new features are listed with the [enhancement label](https://github.com/zmkfirmware/zmk/issues?q=is%3Aissue+is%3Aopen+label%3Aenhancement) in GitHub. Please feel free to add 👍 to the issue description of any requests to upvote the feature.
