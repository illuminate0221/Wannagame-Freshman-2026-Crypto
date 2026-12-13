# Beginner 2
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

Trong đoạn code trên, `e` được sinh ra random, và $n \equiv a^e \pmod{p}$. Nếu kí tự `b` trong `pt` là `1` thì `ct` sẽ chèn vào giá trị là `n`
, ngược lại thì chèn `-n mod p` hay `p - n`.

## Ý tưởng giải
Câu hỏi đặt ra là khi ta biết được mảng `ct`, có cách nào tìm ra được `FLAG` không. 

Ta để ý là `p = 16535112829756995787` và $p \equiv 3 \pmod{4}$, như vậy thì phải có tính chất nào đó liên quan đến `p` trong bài này.
Và keyword cho bài này là **Quadratic residue** hay **Thặng dư bậc hai**. 

Ta kiểm tra, thấy được rằng là $a^\frac{p - 1}{2} \equiv 1 \pmod{p}$, như vậy `a` là thặng dư bậc hai modulo `p`.

Và ta có $(-a) ^ \frac{p - 1}{2} \equiv -1 \pmod{p}$

Do đó $(\pm a^e) ^ \frac{p - 1}{2} \equiv \pm 1 \pmod{p}$

Và bây giờ, ta chỉ cần kiểm tra xem với mỗi số `n` của mảng `ct`, nếu:
- $n ^ \frac{p - 1}{2} \equiv 1 \pmod{p}$ thì đó là kí tự `1`
- $n ^ \frac{p - 1}{2} \equiv -1 \pmod{p}$ hay $\equiv p - 1 \pmod{p}$ thì đó là kí tự `0`

**Note:** Do $n \equiv a^e \pmod{p}$

Từ đây, ta ghép tất cả các kí tự `0` và `1` vừa tìm được lại, sau đó chuyển về hệ thập thâp, cuối cùng đổi ngược sang `byte` là ra được `FLAG`.

Flag: `W1{g00d_b0y_1s_4l1v3}`
