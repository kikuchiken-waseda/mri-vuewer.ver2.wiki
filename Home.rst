===========================
MRIVuewer WIKI
===========================

- 文責: takuya.waseda.1119@gmail.com
- 作成日: 2020-09-07

このアプリケーションは MRI 動画を始めとする調音運動系動画のアノテーションツールです.
類似のアプリケーションとしては Praat や ELAN などが存在しますが,
動画を前提とし, 音声のスペクトルグラムをうまく表示できる適当なツールが存在しないため,
新規に作成しました．

APP: https://kikuchiken-waseda.github.io/mri-vuewer.ver2/

.. toctree::
   :maxdepth: 2

   ./Usage.rst


動作環境
==============================

以下に開発時のテスト環境を記述します.
基本的には, 他の環境でのテストは行っていないことに注意してください.

:OS: linux (Ubuntu 20.04.1 LTS)
:メモリ: 64 GiB
:ディスク: 2.1 TB
:CPU: Intel® Xeon(R) CPU E5-1620 v2 @ 3.70GHz × 8
:GPU: GeForce GTX 1650/PCIe/SSE2
:ブラウザ: google chrome (85.0.4183.83 64 ビット)

- ディスク容量が使用可能なファイル数に影響をします
- メモリが種々動作速度に最も大きく影響し, 次いで CPU 性能が影響します
- GPU は基本的に使用しないようにしていますが, 場合によっては何かあるかもしれません.

開発環境
==============================

主要な依存関係は以下の通りです.

基本フレームワーク:
    :vue: "2.6.11"
    :vuex: "3.4.0"
    :vue-router: "3.2.0"
    :vuetify: "2.2.11"
DBフレームワーク:
    :dexie: "3.0.2"
io:
    :ffmpeg.js: "4.2.9003"
    :xlsx: "0.16.6"
その他:
    :konva: "7.0.5",
    :wavesurfer.vue: "https://github.com/qh73xe/wavesurfer.vue.git",
