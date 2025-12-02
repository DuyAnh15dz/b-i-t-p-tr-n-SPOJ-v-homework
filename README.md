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
