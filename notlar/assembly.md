# Visual Studio'daki C++ projesinde kodun Assembly çıktısına ulaşmak.

## Nerede karşılaştım?
Visual Studio'da bir C++ ödevini yaparken Assembly halinin nasıl gözüktüğünü merak ettim.

## Ne öğrendim?
Visual Studio'daki bir C++ kodunun Assembly çıktısına nasıl ulaşacağımı öğrendim.

## Örnek
```
Bu kodu yazdım:

int a = 5;
int b = 7;
int c = a + b;

Son satıra F9 ile breakpoint koydum, F5 ile debug modunda çalıştırdım.
Program durunca Ctrl + Alt + D ile Ayrıştırılmış Kod penceresini açtım. 

Bunu gördüm:

mov eax, dword ptr [a]
add eax, dword ptr [b]
mov dword ptr [c], eax
```

## Kaynak
[Microsoft Learn](https://learn.microsoft.com/en-us/visualstudio/debugger/how-to-use-the-disassembly-window?view=vs-2022)
