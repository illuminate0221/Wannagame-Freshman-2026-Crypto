# Beginner 3
## Tóm tắt đề bài
Đây là một bài liên quan đến kiến thức về RSA. Cụ thể, đề bài cho `p`, `q` và `r` là các số nguyên tố 512 bits được tạo ra ngẫu nhiên. Từ `chall.py`, ta biết được
`N1 = p * q`, `N2 = p * r` và `c = pow(pow(m, e1, N1), e2, N2)`. Và trong file `output.txt`, ta biết được các giá trị `N1`, `N2`, `e1`, `e2`, `c`, nhiệm vụ của ta là 
tìm ra được `FLAG` ban đầu.

## Ý tưởng giải
Ta để ý thấy `N1` và `N2` có chung thừa số `p`, như vậy, ƯCLN của `N1` và `N2` cũng chính là `p`, từ đó ta tìm ra được các giá trị:
- `p = GCD(N1, N2)`
- `q = N1 // p`
- `r = N2 // p`

Khi đó, ta cũng hiển nhiên tìm được `d1` và `d2` lần lượt lượt là nghịch đảo modulo của `e1 (mod N1)` và `e2 (mod N2)`. Nhiệm vụ
còn lại chỉ là tìm `m`.

Biểu thức $c \equiv (m^\text{e1} \pmod{\text{N1}})^\text{e2} \pmod{\text{N2}}$ cho biết `m` được mã hóa 2 lần, lần đầu là với `e1` còn lần 2 là với `e2`.
Như vậy ta chỉ cần giải mã ngược lại, khi đó:
- $x \equiv c^\text{d2} \pmod{\text{N2}}$ (Lần 1)
- $m \equiv x^\text{d1} \pmod{\text{N1}}$ (Lần 2)

Chuyển `m` thành `byte` thì ta sẽ ra được `FLAG`

Flag: `W1{ch1ck3n_1s_d3lici0us_f8u34y7}`
