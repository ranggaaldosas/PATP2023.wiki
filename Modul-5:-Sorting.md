## Daftar Isi
- [Algoritma Sorting](#algoritma-sorting)
  + [Bubble Sort](#bubble-sort)
  + [Insertion Sort](#insertion-sort)
  + [Merge Sort](#merge-sort)
  + [Quick Sort](#quick-sort)

***

# Algoritma Sorting
Algoritma Sorting adalah metode atau prosedur yang digunakan untuk mengatur atau mengurutkan elemen-elemen dalam suatu struktur data, seperti array atau daftar, berdasarkan aturan tertentu. Tujuan dari algoritma sorting adalah mengubah urutan acak elemen-elemen menjadi urutan yang teratur, misalnya dari urutan terkecil ke terbesar atau sebaliknya.

Ada berbagai macam algoritma sorting yang telah dikembangkan dengan berbagai kompleksitas dan keunggulan. Beberapa algoritma sorting yang umum digunakan meliputi:
![sorting](https://miro.medium.com/v2/resize:fit:720/1*bPpvELo9_QqQsDz7CSbwXQ.gif)

## Bubble Sort

Algoritma **Bubble Sort** merupakan proses pengurutan yang secara berangsur-angsur berpindah ke posisi yang tepat, karena itulah dinamakan Bubble yang artinya gelembung. Algoritma ini akan mengurutkan data dari yang terbesar ke yang terkecil (_ascending_) atau sebaliknya (_descending_).

Secara sederhana, **algoritma Bubble Sort adalah pengurutan dengan cara pertukaran data dengan data di sebelahnya secara terus menerus hingga tidak ada lagi perubahan**. Bubble Sort adalah metode _sorting_ yang sederhana, namun merupakan metode pengurutan yang tidak efisien karena ketika mengurutkan data yang sangat besar akan sangat lambat prosesnya.

Sifat algoritma Bubble Sort adalah sebagai berikut:
1. Jumlah iterasi sama dengan banyaknya bilangan dikurang 1.
2. Di setiap iterasi, jumlah pertukaran bilangannya sama dengan jumlah banyaknya bilangan.
3. Dalam algoritma Bubble Sort, meskipun deretan bilangan tersebut sudah terurut, proses _sorting_ akan tetap dilakukan.
4. Tidak ada perbedaan cara yang berarti untuk teknik algoritma Bubble Sort _ascending_ dan _descending_.

![bubble](https://github.com/AlproITS/DasarPemrograman/blob/master/img/bubblesort.PNG)

**Pengaplikasian Bubble Sort:**

* Bubble sort digunakan jika kompleksitas tidak menjadi masalah.
* Digunakan ketika kode yang pendek dan sederhana diutamakan.

**Pseudocode Bubble Sort**:
```c
bubbleSort(array)
  untuk i <- 1 hingga indeksTerakhirElemenBelumTerurut-1
    jika elemenKiri > elemenKanan
      tukar elemenKiri dengan elemenKanan
end bubbleSort
```

**Implementasi Bubble Sort**:
```c
void swap(int *xp, int *yp) {
   int temp = *xp;
   *xp = *yp;
   *yp = temp;
}

void bubbleSort(int arr[], int n) {
   int i, j, swapped;        // dioptimasi dengan bool `swapped`:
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

```c
#include <stdio.h>

void bubbleSort(int arr[], int n) {
    int i, j;
    for (i = 0; i < n - 1; i++) {
        for (j = 0; j < n - i - 1; j++) {
            if (arr[j] > arr[j + 1]) {
                // Menukar elemen jika elemen saat ini lebih besar dari elemen berikutnya
                int temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;
            }
        }
    }
}

void printArray(int arr[], int n) {
    int i;
    for (i = 0; i < n; i++) {
        printf("%d ", arr[i]);
    }
    printf("\n");
}

int main() {
    int n, i;
    printf("Masukkan jumlah elemen array: ");
    scanf("%d", &n);

    int arr[n];
    printf("Masukkan elemen-elemen array:");
    for (i = 0; i < n; i++) {
        scanf("%d", &arr[i]);
    }

    printf("Array sebelum diurutkan:\n");
    printArray(arr, n);
    
    bubbleSort(arr, n);
    
    printf("Array setelah diurutkan menggunakan Bubble Sort:\n");
    printArray(arr, n);
    
    return 0;
}
```

Output
```
Masukkan jumlah elemen array: 5
Masukkan elemen-elemen array: 1 2 8 90 2
1 2 8 90 2
Array sebelum diurutkan:
1 2 8 90 2 
Array setelah diurutkan menggunakan Bubble Sort:
1 2 2 8 90 
```


## Insertion Sort

**Insertion Sort** merupakan salah satu jenis sort yang mirip seperti saat kalian melakukan pengurutan kartu remi di tangan. Algoritma ini dua elemen data pertama, mengurutkannya, kemudian mengecek elemen data berikutnya satu persatu dan membandingkannya dengan elemen data yang telah diurutkan. Ide dasar dari algoritma ini adalah mencari tempat yang “tepat” untuk setiap elemen array.

Secara umum, langkah-langkah algoritma insertion sort adalah sebagai berikut.
1. Ambil elemen dari array ke-i.
2. Taruh di urutan sebelumnya ( arr[ …i-1] ) yang telah diurutkan di tempat yang sesuai.

![insertion](https://github.com/AlproITS/DasarPemrograman/blob/master/img/insertionsort.PNG)

**Pengaplikasian Insertion Sort:**

* Insertion sort digunakan ketika array memiliki jumlah elemen yang sedikit.
* Digunakan ketika hanya ada beberapa elemen yang perlu diurutkan.

**Pseudocode Insertion Sort**:
```c
insertionSort(array)
  tandai elemen pertama sebagai terurut
  untuk setiap elemen X yang belum terurut
    'ekstrak' elemen X
    untuk j <- indeksTerakhirTerurut ke 0
      jika elemen saat ini j > X
        pindahkan elemen terurut ke kanan sebanyak 1
    break loop dan sisipkan X di sini
end insertionSort
```

**Implementasi Insertion Sort**:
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
```c
#include <stdio.h>
#include <string.h>

void insertionSort(char arr[][100], int n) {
    int i, j;
    char key[100];
    for (i = 1; i < n; i++) {
        strcpy(key, arr[i]);
        j = i - 1;

        while (j >= 0 && strcmp(arr[j], key) > 0) {
            strcpy(arr[j + 1], arr[j]);
            j = j - 1;
        }
        strcpy(arr[j + 1], key);
    }
}

void printArray(char arr[][100], int n) {
    int i;
    for (i = 0; i < n; i++) {
        printf("%s ", arr[i]);
    }
}

int main() {
    int n, i;
    printf("Masukkan jumlah elemen array: ");
    scanf("%d", &n);

    char arr[n][100];
    printf("Masukkan elemen-elemen array: ");
    for (i = 0; i < n; i++) {
        scanf("%s", arr[i]);
    }

    insertionSort(arr, n);
    
    printf("Array setelah diurutkan menggunakan Insertion Sort: ");
    printArray(arr, n);
    
    return 0;
}
```
```
Masukkan jumlah elemen array: 3
Masukkan elemen-elemen array: 1 5 3
Array setelah diurutkan menggunakan Insertion Sort: 1 3 5 
```

## Merge Sort

**Merge Sort** adalah algoritma sorting yang dilakukan secara rekursif dengan membagi array menjadi 2 bagian, melakukan merge-sort pada 2 bagian tersebut, lalu melakukan merge pada kedua array tersebut.

Secara formal, proses merge sort dapat dituliskan sebagai berikut:
```
Sort(L,R):

If(R > L):

  1. M = (L + R) / 2
  2. Sort(L,M)
  3. Sort(M + 1,R)
  4. Merge(L,R)
```

**Penjelasan lebih detail dan contoh implementasi**: [https://www.interviewbit.com/tutorial/merge-sort-algorithm/](https://www.interviewbit.com/tutorial/merge-sort-algorithm/)

Contoh alur rekursi untuk Merge Sort pada array dengan 8 elemen:

![merge](https://github.com/AlproITS/DasarPemrograman/blob/master/img/mergesort.PNG)

Pada setiap tahap, akan dilakukan proses _merge_. Proses _merge_ dilakukan dengan mengurutkan secara naif dengan memanfaatkan fakta bahwa kedua array hasil partisi sudah terurut.

Karena setiap kali rekursi ukuran array menjadi setengahnya, maka kedalaman maksimal rekursi adalah **log2(N)**.

Karena di setiap tahap rekursi total proses _merge_ yang dilakukan ada sebanyak N, maka total kompleksitas pengurutan menggunakan Merge Sort adalah **N log2(N)**.

## Quick Sort

Mirip seperti Merge Sort, **Quick Sort** adalah algoritma sorting yang dilakukan secara rekursif dan menggunakan prinsip Divide and Conquer.

Secara formal, proses Quick Sort dapat dituliskan sebagai berikut:
```
Sort(L,R)

If (R > L):

  1. M = Partisi(L,R). //M adalah index yang posisinya sudah fix.
  2. Sort(L,M - 1)
  3. Sort(M + 1,R)
```

Sedangkan untuk bagian partisi dapat dituliskan sebagai berikut:
```
Partisi(L,R):

  1. Pivot = arr[L]
  2. storeIndex = L + 1
  3. Iterasi i dari L + 1 sampai R, jika arr[i] < pivot, lanjut ke step 4.
  4. swap(arr[i],arr[storeIndex])
  5. storeIndex = storeIndex + 1
  6. Jika i masih kurang dari atau sama dengan R, kembali ke step 3. Jika tidak, lanjut ke step 7
  7. swap(arr[L],arr[storeIndex - 1])
  8. Return storeIndex - 1
```

Terkait proses partisi, terdapat berbagai cara dalam pemilihan pivot. Bisa saja menggunakan data paling kiri (seperti di atas), data paling kanan, atau data _random_, tergantung implementasi masing-masing.

**Penjelasan lebih detail dan contoh implementasi**: [https://www.interviewbit.com/tutorial/quicksort-algorithm/](https://www.interviewbit.com/tutorial/quicksort-algorithm/)

---

Jika dirata-rata, total kompleksitas dari Quick Sort adalah **O(N log2(N))**. Meskipun begitu, kompleksitas terburuk dari Quick Sort adalah **O(N2)**. Proses partisi dengan cara memilih index random sebagai pivot terbukti cukup efisien untuk membuat **Quick Sort** dilakukan dalam kompleksitas **O(N log2(N))**.

Merge Sort dan Quick Sort adalah algoritma _sorting_ yang paling umum dipakai karena memiliki efisiensi yang sangat baik meskipun terdapat algoritma yang lebih efisien seperti Radix Sort. Sedangkan untuk Bubble Sort dan Insertion Sort hampir tidak pernah dipakai. Algoritma tersebut sebaiknya hanya dipelajari untuk pengetahuan saja.

Di antara Merge Sort dan Quick Sort, penggunaan Quick Sort sering kali lebih dipilih dikarenakan Quick Sort adalah algoritma pengurutan yang bersifat _in-place_ yang berarti tidak membutuhkan memori tambahan dalam implementasinya, tidak seperti Merge Sort yang membutuhkan memori tambahan dengan ukuran yang linear terhadap array yang akan di-_sort_.