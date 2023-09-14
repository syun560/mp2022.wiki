# mp2022

GitHub: https://github.com/syun560/mp2022/blob/main/components/tab/type.ts
Demo: 

## Aim.
- 耳コピ
- MIDI出力
- 自動作曲

## 構成
### 言語・フレームワーク
- Next.js
- TypeScript
- BootStrap

### ほか使用技術
- WEB MIDI API
- WEB AUDIO API
- tonejs(MIDI読み込み）

## TaskList
- [ ] 動作確認
- [ ] 機能確認


## 機能
- [ ] MIDI出力機能
- [ ] シーケンサ機能
- [ ] キャッシュ保存機能
- [ ] 自動作曲機能

## Component - 曲の構成要素
### メタ情報
- title: 曲名
- beat: 拍子
- tempo: テンポ
- 

曲は主に３つの部品（M、C、R）からなる
Rhythm → Chord → Melodyの順番での生成となる。

### Chord
- Chord（データベース）をもとに、実際のパターンを生成する。
- 転回系、オクターブ違いなどのバリエーションをつける。
- ルート音に対する相対的な音高をデータベースとして保存する
- オクターブに収まらない場合、ルート音が異なる（転回形）の場合もある

### Rhythm
- 基本は4ビート、8ビートなど
- 例外で3連符、シャッフルビート

### Melody
- コードに合った（アボイドノートを意識した）メロディ
- 飛び飛びの演奏はやめる
- ある程度繰り返しを作る
- リズムに合わせる

### 参考
- https://blog.nabeliwo.com/2020/02/web-step-sequencer/
- https://tech.speee.jp/entry/2017/10/26/105100
- [協調スケジューリング](https://web.dev/audio-scheduling/)
- https://qiita.com/to-lz1/items/94747b67ec97ab10f878