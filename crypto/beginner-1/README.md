## Tóm tắt đề bài
Đây là một bài vận dụng một số tính chất của phép `XOR` để giải. Đề bài cho chúng ta một `FLAG` đang ở dạng `byte` có độ dài `n`. Sau đó tạo ra `b`, `d`, `e` lần lượt là các byte có giá trị random và độ dài bằng với `n`.

Từ file `chall.py`, ta biết được những thứ sau: 

\begin{cases}
a = \text{FLAG} \oplus b\\
c = d \oplus e\\
f = a \oplus c\\
g = b \oplus d
\end{cases}

## Ý tưởng giải 
Output đã cho ta 3 giá trị là `f`, `g` và `e` đang ở dạng `hex`. Đầu tiên ta chuyển chúng về dạng `byte`, sau đó dựa vào các tính chất của phép `XOR`, ta thử biến đổi biểu thức để tìm ra được `FLAG`. Trong bài này sử dụng phép kết hợp là `(a xor b) xor c = a xor (b xor c)` và phép triệt tiêu `a xor a = 0`.


<img width="314" height="276" alt="image" src="https://github.com/user-attachments/assets/d2a4a9a9-278c-4fb4-af1b-f6653a731bfd" />


Từ đây, ta lấy `x` xor với `e` để triệt tiêu nó đi và ta sẽ tìm ra được `FLAG`. 

Ta ra được flag là: `W1{r_in_X0r_m34ns_RiCkRoLl}`
