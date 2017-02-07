Problem: [Hackerrank]

-> [Circular Array Rotation](https://www.hackerrank.com/challenges/circular-array-rotation)

`

    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        int n = in.nextInt();
        int k = in.nextInt();
        int q = in.nextInt();
        int[] a = new int[n];
        for(int a_i=0; a_i < n; a_i++){
            a[a_i] = in.nextInt();
        }
        
        k = k % n;

        int[] b = new int[n];
        
        if (k > 0) {
            System.arraycopy(a, n - k, b, 0, k);
            System.arraycopy(a, 0, b, k, n - k);
        } else {
            b = a;
        }
        
        for(int a0 = 0; a0 < q; a0++){
            int m = in.nextInt();
            System.out.println(b[m]);
        }
    }

`