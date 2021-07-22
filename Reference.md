1. 基本構文

基本的なコードはmain関数内に記述します。main関数はプロジェクト作成時に自動で生成されます。(未実装)
```c
main() {

}
```

変数を定義するには、型と変数名を指定します。初期値を省略することはできません。(実装済み?(内部的には動的型付けみたいになってる...))
```c
int a = 0;
float b = 1.2;
```

if-elseもサポートしています(実装済み({}の省略はできない))
```c
int i = 3;
if (i > 2) {
    i = i * 4;
} else {
    i = i * 2;
}
```

whileもサポートしています(実装済み({}の省略はできない))
```c
int i = 1;
while (i < 5) {
    print i;
}
```

配列もサポートしています(未実装。優先度低い)
```c
int[] a = {1, 2, 3, 4};
print a[2];
```

関数をサポートしています(未実装。優先度低い)
```c
func sum(int[] a, int len) -> int {
    int i = 0;
    int t = 0;
    while (i < len) {
        t = t + a[i];
    }
    return t;
}
```

2. channel

channelを使用することで、音をどのように出力するかを記述できます。(未実装)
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

soundを使えば、音声を定義することができます。(未実装)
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