**Oto**は、音遊び専用のプログラミング言語です。
基本的な文法に加え、音声出力・演奏のための機能を備えています。

```c
import SoundModule.FM

channel ch1() {
    tempo(100);   // BPM100
    note(C3, 4);  // ド
    note(D3, 4);  // レ
    note(E3, 4);  // ミ
    note(F3, 4);  // ファ
}

sound piano(SoundModule.FM) {
    amp = 100
    fc  = 1000.0
}

void main() {
    ch1.play(piano)
}
```

様々な音色を出力することができます。たとえば以下のようなものです。
- MIDI
- FM(Frequency Modulation)
- PSG(Programmable Sound Generator)
- PCM(Pulse Code Modulation)

以下のような機能もサポートしています。
- 音声合成
- 録音
- サンプリング
- キーボードを鍵盤として使用する
- MIDIインターフェースとの接続