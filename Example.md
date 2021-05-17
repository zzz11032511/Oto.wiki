- 変数

otoは、int, float, struct, funcという4つの型をサポートします
```c
int i = 0;
float f = 1.5;
struct s = {
    int x,
    int y
};
func bar = (int x) -> int {
    return x * 3;
}
bar(4);
```

- ベクター

otoは、int, floatのベクターをサポートします
```c
int[] a = {1, 2, 3, 4};
float[] b = {1.1, 2.3, 4.5};
```