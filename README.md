# homestrategy

`homestrategy` là một chương trình Java mô phỏng chiến lược mua nhà:  
tính xem mỗi tháng phải tiết kiệm/chi trả bao nhiêu tiền (`X`) để sau một số tháng nhất định vừa đủ mua nhà (hoặc trả xong nợ vay).

---

## 1. Ý tưởng bài toán

- Bạn muốn mua một căn nhà có **giá ban đầu** `priceP0`.
- Giá nhà và lãi suất gửi tiết kiệm **thay đổi theo giai đoạn**, được mô tả bởi:
  - `fi[8]`  – tỷ lệ tăng giá nhà theo tháng (8 mức, mỗi mức áp dụng cho tối đa 60 tháng).
  - `ri[8]`  – lãi suất tiết kiệm theo tháng (8 mức, mỗi mức áp dụng cho tối đa 60 tháng).
- Bạn gửi vào ngân hàng một số tiền cố định `X` mỗi tháng.
- Khi số tiền tiết kiệm đạt **30% giá nhà tại thời điểm đó**, bạn vay ngân hàng phần còn lại với lãi suất `loan_rate` và tiếp tục trả góp `X` mỗi tháng.
- Chương trình tìm giá trị `X` nhỏ nhất sao cho sau tối đa `month` tháng, bạn **trả hết nợ** (hoặc dư tiền).

---

## 2. Cách chương trình hoạt động

### 2.1. Hàm `deposit_predict(...)`

```java
public static double deposit_predict(int month, double X, long priceP0,
                                     double loan_rate, double[] fi, double[] ri)
6. Ghi chú & hướng phát triển

Có thể tách logic nhị phân khỏi main để dễ viết unit test.

Có thể thay mảng fi, ri bằng cấu trúc dữ liệu linh hoạt hơn (theo khoảng thời gian).

Có thể thêm:

Kiểm tra điều kiện input

In ra lịch sử nợ từng tháng

So sánh nhiều chiến lược khác nhau (tiền gửi ban đầu, tăng dần X,…).
/***********************************************************************************************************************************************************/

import java.util.*;

class homestrategy {
    static int month;
    static long priceP0;
    static double loan_rate;
    static double[] fi = new double[8];
    static double[] ri = new double[8];

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        month = sc.nextInt();
        priceP0 = sc.nextLong();
        loan_rate = sc.nextDouble();
        for (int i = 0; i < 8; i++) {
            fi[i] = sc.nextDouble();
        }
        for (int i = 0; i < 8; i++) {
            ri[i] = sc.nextDouble();
        }
        double low = 0;
        double high = priceP0*2;
        for (int m = 1; m <= month; m++) {

            while (low + 1e-7 < high) {
                double X = (low + high) / 2;
                double X_predict = deposit_predict(month, X, priceP0, loan_rate, fi, ri);
                if (X_predict <= 0)
                    high = X;
                else
                    low = X;
            }

        }

        System.out.print((long)Math.round(low));

    }

    public static double deposit_predict(int month, double X, long priceP0, double loan_rate, double[] fi,
            double[] ri) {
        int time_buyed = 0;

        double tiet_kiem = 0;
        double tien_nha = priceP0;

        for (int i = 1; i <= month; i++) {
            int rateIndex = (i - 1) / 60;
            double house_rate = fi[rateIndex];
            double interest_rate = ri[rateIndex];
            tiet_kiem *= (1 + interest_rate);
            tiet_kiem += X;
            if (tiet_kiem >= 0.3 * tien_nha) {
                time_buyed = i;
                break;
            }
            tien_nha *= (1 + house_rate);
        }

        double debt = tien_nha - tiet_kiem;
        if(debt<=0) return debt;
        for (int i = 0; i < month - time_buyed; i++) {
            debt *= (1 + loan_rate);
            debt -= X;
            if (debt <= 0)
                break;
        }

        return debt;

    }
}
