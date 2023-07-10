# Non Linear Data Structure 
Struktur data non linear merupakan struktur data yang tidak tersusun secara barisan atau linear sehingga struktur data ini berbeda dengan array dan linked list yang telah kita pelajari sebelumnya. Penyusunan data dalam struktur data non linear dilakukan dengan lebih kompleks seperti penyusunan hirarki dan keterhubungan antar element yang lebih banyak. Adapun jenis dari struktur data non linear adalah tree dan graph yang mana akan kita bahas pada pertemuan hari ini. 

![image](https://github.com/fzl-22/Algoritma-dan-Struktur-Data_Informatika/assets/94579033/de41afdd-160a-4b3f-bb7a-729520e9be50)

 
# Definisi Graph
Graph adalah salah satu jenis dari struktur data non linear. Adapun terdapat beberapa istilah atau terminologi yang perlu dipahami mengenai graph yaitu:
1. Vertex/Simpul atau pada linked list biasa disebut node yang mana merupakan element atau object yang menyimpan data dan dapat saling terhubung satu sama lain.
2. Edge/Sisi, koneksi atau hubungan antar dua vertex dalam graph. 
3. Directed Graph. jenis graph yang memiliki arah dalam edgenya.
4. Underected Graph, jenis graph yang tidak memiliki arah dalam edgenya.

Untuk lebih memahami perhatikan gambar berikut:

![image](https://github.com/fzl-22/Algoritma-dan-Struktur-Data_Informatika/assets/94579033/a652a465-00cb-40be-8284-cc5cbbecdad7)

Dapat dilihat perbedaan edge atau simpul dari kedua contoh graph di atas. Pada gambar sebelah kiri menunjukkan panah yang mana mengartikan edge dari vertex ke vertexnnya tetapi pada vertex sebelah kanan edge hanya berupa garis biasa yang menunjukkan bahwa tidak ada arah pada edgenya. Maksud dari arah disini adalah perpindahan vertex sebagai contoh:
- `A -> B` : Artinya dari vertex A dapat menelusuri atau mengakses ke vertex B tetapi tidak sebaliknya.
- `A - B`  : Artinya dari vertex A dapat menelusuri atau mengakses ke vertex B dan sebaliknya.

Lalu bagaimana cara mengimplementasikan struktur data graph ke dalam bahasa pemograman bahasa C? Jawabannya adalah ada beberapa metode tetapi pada pembelajaran kali ini hanya akan dibahas dua metode yaitu `Adjacency List` dan `Adjacency Graph`.

# Adjacency Matrix
Adjacency Matrix merupakan metode pengimplementasian graph menggunakan matrix 2D dengan ukuran n x n. Setiap indeks mewakili satu hubungan atau satu edge antar vertex. Perhatikan contoh berikut:

![image](https://github.com/fzl-22/Algoritma-dan-Struktur-Data_Informatika/assets/94579033/16714567-f2cb-47a3-b97a-151f271dbdfc)

Pada gambar di atas dapat dilihat bahwa terdapat sebuah tabel matrix berukuran n x n yang mana n adalah jumlah vertex dari graph. Kemudian perhatikan pada setiap index terdapat angka `0` yang mengartikan bahwa pada index tersebut tidak terdapat keterhubungan atau edge seperti `index[1][0]` yang bernilai `0` karena tidak ada edge yang mengarah dari vertex 1 ke vertex 0. Namun, coba perhatikan pada `index[0][1]` bernilai 1 yang menandakan terdapat edge antar vertex tersebut. 

