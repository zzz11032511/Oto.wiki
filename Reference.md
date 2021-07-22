1. 基本構文

基本的なコードはmain関数内に記述します。main関数はプロジェクト作成時に自動で生成されます。
```c
main() {

}
```

変数を定義するには、型と変数名を指定します。初期値を省略することはできません。
```c
int a = 0;
float b = 1.2;
```



2. channel

channelを使用することで、音をどのように出力するかを記述できます。
```c
channel ch1() {
    bpm(120);         // テンポの設定
    note(C3, length=100);
    note(D3, length=100, velocity=30);
    note(MUTE, length=100);
    note(E3, length=100);
    note(F3, length=100);
    note(G3, length=100);
}

main() {
    ch1.play();
}
```

3. sound

soundを使えば、音声を定義することができます。
```c
sound piano(Sound.PCM) {
    A = 20;
    D = 30;
    S = 40;
    R = 50;
}

main() {
    Sound.play(piano, A4, 100, 20);
}
```