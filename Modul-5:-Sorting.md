## Table of Contents
- [Sorting Algorithms](#sorting-algorithms)
  + [Bubble Sort](#bubble-sort)
  + [Insertion Sort](#insertion-sort)
  + [Merge Sort](#merge-sort)
  + [Quick Sort](#quick-sort)

***

# Sorting Algorithms

## Bubble Sort

The **Bubble Sort** algorithm is a sorting process that gradually moves to the right position, that's why it's called Bubble. This algorithm will sort data from largest to smallest (**ascending**) or vice versa (**descending**).

In simple terms, **the Bubble Sort algorithm sorts by continuously exchanging data with adjacent data until there are no more changes**. Bubble Sort is a simple sorting method, but it is an inefficient sorting method because when sorting very large data the processing could be very slow.

The properties of the Bubble Sort algorithm are as follows:
1. The number of iterations is equal to the number of numbers minus 1.
2. In each iteration, the number of exchanges is equal to the number of numbers.
3. In the Bubble Sort algorithm, even though the number sequence is already sorted, the sorting process will still be carried out.
4. There is no significant difference between ascending and descending Bubble Sort algorithms.

![bubble](https://github.com/AlproITS/DasarPemrograman/blob/master/img/bubblesort.PNG)

**Bubble Sort implementation**:
```c
void swap(int *xp, int *yp) {
   int temp = *xp;
   *xp = *yp;
   *yp = temp;
}

void bubbleSort(int arr[], int n) {
   int i, j, swapped;        // optimized with bool `swapped`:
   for (i = 0; i < n-1; i++) {
      swapped = 0;
      for (j = 0; j < n-i-1; j++) {
         if (arr[j] > arr[j+1]) {
            swap(&arr[j], &arr[j+1]);
            swapped = 1;
         }
      }
      if (swapped == 0)
         break;
   }
}
```

## Insertion Sort

**Insertion Sort** is a type of sort that is similar to when you sort playing cards in hand. This algorithm compares the first two data elements, sorts them, then checks the next data elements one by one and compares them with the sorted data elements. The basic idea of this algorithm is to find the "right" place for each element of the array.

In general, the Insertion Sort algorithm steps are as follows.
1. Get elements from the ith array.
2. Put in the previous sequence (arr [… i-1]) that has been sorted in the appropriate place.

![insertion](https://github.com/AlproITS/DasarPemrograman/blob/master/img/insertionsort.PNG)

**Insertion Sort implementation**:
```c
void insertionSort(int arr[]. int n) {
   int i, key, j;
   for (i = 1; i < n; i++) {
      key = arr[i];
      j = i-1;
    
      while (j >= 0 && arr[j] > key) {
         arr[j+1] = arr[j];
         j = j-1;
      }
      arr[j+1] = key;
   }
}
```

## Merge Sort

**Merge Sort** is a sorting algorithm which is done recursively by dividing an array into 2 parts, merging the two parts, then merging the two arrays.

Formally, the merge sort process can be written as follows:
```
Sort(L,R):

If(R > L):

  1. M = (L + R) / 2
  2. Sort(L,M)
  3. Sort(M + 1,R)
  4. Merge(L,R)
```

**More detailed explanation and implementation**: [https://www.interviewbit.com/tutorial/merge-sort-algorithm/](https://www.interviewbit.com/tutorial/merge-sort-algorithm/)

Example of a recursion flow for Merge Sort on an 8-element array:

![merge](https://github.com/AlproITS/DasarPemrograman/blob/master/img/mergesort.PNG)

At each stage, a merge process will be carried out. The merge process is done by sorting naively by taking advantage of the fact that the two partitioned arrays are already sorted.

Because every time the array size is halved, the maximum recursion depth is **log2 (N)**.

Because at each stage of recursion there are N total of merge processes, the total complexity of ordering using Merge Sort is **N log2 (N)**.

## Quick Sort

Similar to Merge Sort, **Quick Sort** is a sorting algorithm that is performed recursively and uses the Divide and Conquer principle.

Formally, the Quick Sort process can be written as follows:
```
Sort(L,R)

If (R > L):

  1. M = Partisi(L,R). //M adalah index yang posisinya sudah fix.
  2. Sort(L,M - 1)
  3. Sort(M + 1,R)
```

As for the partitions, it can be written as follows:
```
Partition(L,R):

  1. Pivot = arr[L]
  2. storeIndex = L + 1
  3. Iteration from L + 1 to R, if arr[i] < pivot, continue to Step 4.
  4. swap(arr[i],arr[storeIndex])
  5. storeIndex = storeIndex + 1
  6. If i is still less than or equal to R, go back to Step 3. Otherwise, continue to Step 7
  7. swap(arr[L],arr[storeIndex - 1])
  8. Return storeIndex - 1
```

Regarding the partitioning process, there are various ways of selecting pivots. It is possible to use leftmost data (as demonstrated above), rightmost data, or random data, depending on the implementation you think is best.

**More detailed explanation and implementation**: [https://www.interviewbit.com/tutorial/quicksort-algorithm/](https://www.interviewbit.com/tutorial/quicksort-algorithm/)

---

On average, the total complexity of Quick Sort is **O (N log2 (N))**. Even so, the worst complexity of Quick Sort is **O (N2)**. The partitioning process by selecting a random index as the pivot proved to be quite efficient to make **Quick Sort** done in complexity **O (N log2 (N))**.

Merge Sort and Quick Sort are the most commonly used sorting algorithms because they have very good efficiency even though there are more efficient algorithms such as Radix Sort. Meanwhile, Bubble Sort and Insertion Sort are almost never used. The algorithm should only be studied for knowledge only.

Between Merge Sort and Quick Sort, the use of Quick Sort is often preferred because Quick Sort is an **in-place sorting algorithm**, which means that it does not require additional memory in its implementation, unlike Merge Sort which requires additional memory with a size that is linear to the array that will be sorted.