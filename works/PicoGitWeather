---
title: 'Pico Git Weather'
date: '2026-12-10'
category: '個人制作'
smallTalk: 'コミット数・天気・再生中の曲を映す卓上ガジェット！'
---

![Pico Git Weather](/work/PicoGitWeather/image.webp "Pico Git Weather")

Raspberry Pi Pico WH と Waveshare 1.47インチ液晶で作った卓上ディスプレイです。時計・天気に加えて、**Git リポジトリのコミット数（今日 / 今週 / 累計）** を表示します。開発のモチベーションがそのまま机の上に出るガジェットです。

さらに、PC で再生中の曲を **USB / BLE 経由**で受け取り、曲名・アーティスト・シークバーを表示する Now Playing 画面も搭載。曲名は PC 側で画像化して送るので、日本語でも絵文字でもそのまま映ります。

### 主な機能
- 時計・現在地の天気（Open-Meteo）
- Gitea ブランチのコミット数（背面ボタンで 今日 / 今週 / 累計 を切替）
- Now Playing（USB シリアル or BLE で PC と連携、シークバーは端末側で補間）
- スマホからの Wi-Fi・地点設定（セットアップ用アクセスポイント）
- LiPo バッテリー対応・残量表示、JLC3DP 製の専用ケース

### 使用技術
MicroPython / Raspberry Pi Pico WH / ST7789V3 LCD / Python（API サーバ・PC 連携）/ BLE・USB CDC
