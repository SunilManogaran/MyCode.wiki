package Others;

import java.util.Arrays;

public class Negative {

    public static void main(String[] args) {

        int [] arr= {3,-4,5,-1,2,-9,-8};
        int negativeCompare=0;
        int temp=0;
        for(int i=0;i<arr.length;i++){

            int first=arr[i];
            if(arr.length-1 > i ) {
                if (negativeCompare > first && !(negativeCompare > arr[i + 1])) {
                    temp = arr[i + 1]; // 5
                    arr[i + 1] = first; // -4
                    arr[i] = temp;

                    if (arr[i - 1] < negativeCompare && arr[i] > negativeCompare) {
                        temp = arr[i];
                        arr[i] = arr[i - 1];
                        arr[i - 1] = temp;

                    }

                }
            }


         //   System.out.println(Arrays.toString(arr));
        }

        System.out.println(Arrays.toString(arr));


    }
}
