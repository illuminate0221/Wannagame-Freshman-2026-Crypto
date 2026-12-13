## Tóm tắt đề bài
Đây là một bài sử dụng kiến thức liên quan đến **toán học mô-đun (modular arithmetic)**. Ta cùng phân tích một chút về đề bài.

Đề bài cho chúng ta 2 giá trị là `a` và `p` với `p` là số nguyên tố. Hàm mã hóa `enc(flag)` trong file `chall.py` có dòng `pt = ''.join([bin(i)[2:].zfill(8) for i in flag])`, nghĩa là với mỗi kí tự `i` trong `flag` 
(`flag` đang ở dạng `byte`), ta sẽ chuyển chúng thành một xâu nhị phân có 8 bits hay độ dài là 8. Sau đó ghép toàn bộ lại thành xâu `pt`.

```python
  for b in pt:
        e = randint(1, p - 1)  # p - 1 avoids e = p where a^p == a
        n = pow(a, e, p)
        if b == '1':
            ct.append(n)
        else:
            n = -n % p
            ct.append(n)
```

Trong đoạn code trên, `e` được sinh ra random, `n = a^e mod p`. Nếu kí tự `b` trong `pt` là `1` thì `ct` sẽ chèn vào giá trị là `n`
, ngược lại thì chèn `-n mod p` hay `p - n`.

## Ý tưởng giải
Câu hỏi đặt ra là khi ta biết được mảng `ct`, có cách nào tìm ra được `FLAG` không. 

Ta để ý là `p = 16535112829756995787` và `p mod 4 = 3`, như vậy thì phải có tính chất nào đó liên quan đến `p` trong bài này.
Và keyword cho bài này là **Quadratic residue** hay **Thặng dư bậc hai**. 

Định lý Pythagore là $a^2 + b^2 = c^2$ trong tam giác vuông.
