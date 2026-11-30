[README.md](https://github.com/user-attachments/files/35608014/README.md)
# LeetCode 912 – Sort an Array

## 1. Xác định Input / Output

**Input:** Một mảng số nguyên `nums`. Mảng có thể chứa số âm, số dương và số 0.

**Output:** Mảng gồm các phần tử ban đầu nhưng được sắp xếp theo thứ tự tăng dần (từ nhỏ đến lớn).

**Ví dụ:**

```text
Input:  [5, 2, 3, 1]
Output: [1, 2, 3, 5]
```

Các phần tử không bị thêm hoặc xóa; thuật toán chỉ thay đổi thứ tự của chúng.

## 2. Xác định giải thuật

Bài làm sử dụng **Merge Sort (sắp xếp trộn)**. Đây là thuật toán chia để trị: chia mảng thành hai nửa, sắp xếp từng nửa rồi trộn hai nửa đã sắp xếp thành một mảng có thứ tự.

Các bước thực hiện:

1. Nếu đoạn mảng chỉ có một phần tử hoặc không có phần tử thì đoạn đó đã được sắp xếp.
2. Tìm vị trí giữa của đoạn mảng.
3. Gọi đệ quy để sắp xếp nửa bên trái.
4. Gọi đệ quy để sắp xếp nửa bên phải.
5. Trộn hai nửa đã sắp xếp: mỗi lần so sánh phần tử đầu tiên chưa lấy của hai nửa, đưa phần tử nhỏ hơn vào mảng tạm.
6. Đưa các phần tử còn lại vào mảng tạm rồi chép kết quả về đoạn mảng ban đầu.

**Độ phức tạp:**

- Thời gian: `O(n log n)` trong trường hợp tốt, trung bình và xấu.
- Bộ nhớ phụ: `O(n)` để lưu mảng tạm khi trộn.

Trong đó `n` là số lượng phần tử của mảng.

## 3. Viết mã giả

```text
MERGE_SORT(nums, left, right):
    Nếu left >= right:
        Trả về

    mid = left + (right - left) / 2

    MERGE_SORT(nums, left, mid)
    MERGE_SORT(nums, mid + 1, right)

    MERGE(nums, left, mid, right)


MERGE(nums, left, mid, right):
    Tạo mảng tạm temp
    i = left
    j = mid + 1

    Trong khi i <= mid và j <= right:
        Nếu nums[i] <= nums[j]:
            Đưa nums[i] vào temp
            Tăng i lên 1
        Ngược lại:
            Đưa nums[j] vào temp
            Tăng j lên 1

    Trong khi i <= mid:
        Đưa nums[i] vào temp
        Tăng i lên 1

    Trong khi j <= right:
        Đưa nums[j] vào temp
        Tăng j lên 1

    Chép temp trở lại nums bắt đầu từ vị trí left
```

## 4. Demo với mảng ít nhất 5 phần tử

Chọn mảng có 6 phần tử:

```text
[8, 3, 5, 1, 9, 2]
```

**Chia mảng:**

```text
                 [8, 3, 5, 1, 9, 2]
                    /           \
              [8, 3, 5]        [1, 9, 2]
               /     \          /     \
             [8]    [3, 5]     [1]    [9, 2]
                    /   \              /   \
                  [3]   [5]          [9]   [2]
```

**Trộn các phần nhỏ theo thứ tự tăng dần:**

```text
[3] và [5]  -> [3, 5]
[9] và [2]  -> [2, 9]

[8] và [3, 5] -> [3, 5, 8]
[1] và [2, 9] -> [1, 2, 9]
```

Cuối cùng trộn hai nửa:

```text
[3, 5, 8] và [1, 2, 9]
              |
              v
       [1, 2, 3, 5, 8, 9]
```

**Kết quả:** Mảng sau khi sắp xếp là `[1, 2, 3, 5, 8, 9]`.

## 5. Viết mã chạy được chương trình

Ngôn ngữ sử dụng: **C++**.

Mã nguồn đầy đủ nằm trong file [`main.cpp`](main.cpp). Chương trình gồm lớp `Solution` với hàm `sortArray` theo định dạng LeetCode và hàm `main` để nhập dữ liệu, chạy thử trên máy tính.

### Cách biên dịch và chạy

Nếu đã cài trình biên dịch g++:

```bash
g++ -std=c++17 -O2 -Wall -Wextra main.cpp -o sort_array
./sort_array
```

Trên Windows có thể chạy:

```bash
g++ -std=c++17 -O2 -Wall -Wextra main.cpp -o sort_array.exe
sort_array.exe
```

**Ví dụ chạy chương trình:**

```text
Nhap so luong phan tu: 6
Nhap cac phan tu: 8 3 5 1 9 2
Mang sau khi sap xep tang dan: 1 2 3 5 8 9
```

## Kết luận

Qua bài tập này, em áp dụng Merge Sort để sắp xếp mảng số nguyên theo thứ tự tăng dần. Thuật toán chia mảng thành các phần nhỏ, sắp xếp từng phần rồi trộn chúng lại. Qua ví dụ, em thấy kết quả cuối cùng giữ nguyên các phần tử ban đầu và đưa chúng về đúng thứ tự. Merge Sort có thời gian chạy `O(n log n)` và cần thêm bộ nhớ `O(n)` cho quá trình trộn.
