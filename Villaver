public class LargestElementArray {
    public static void main(String[] args) {
        // Sample array
        int[] sales = {45, 78, 23, 89, 12, 67};

        int maxIndex = 0;

        // Loop to find index of largest element
        for (int index = 1; index < sales.length; index++) {
            if (sales[maxIndex] < sales[index]) {
                maxIndex = index;
            }
        }

        int largestSale = sales[maxIndex];

        // Output result
        System.out.println("The largest element is: " + largestSale);
    }
}
