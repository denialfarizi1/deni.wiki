* 1.Sebelumnya download dulu Toastnya disini
* 2.Lalu extrat toastnya dengan cara tar -zxvf toast.0.2.tgz
* 3.Masuk ke direktori Toast dengan perintah cd toast lalu lihat isinya dengan cara ls 
* ![](https://user-images.githubusercontent.com/60469747/73480448-7b585f80-43cc-11ea-9add-5677016116a8.jpg)
* 4.Sebelum melakukan penyerangan kita cek ip kita dengan cara curl ifconfig.me , pada kasus ini ip kita adalah 114.122.107.82 
* ![](https://user-images.githubusercontent.com/60469747/73480448-7b585f80-43cc-11ea-9add-5677016116a8.jpg)
* 5.Selanjutnya buka terminal baru dan cek ip target dengan cara ping, pada kasus ini kita akan menyerang pada IP target yaitu 149.28.147.2 
* ![](https://user-images.githubusercontent.com/60469747/73480648-da1dd900-43cc-11ea-91e8-5b2d5b168fd4.JPG)
* 6.Setelah itu, masukkan perintah ./toast.sh untuk melihat jenis-jenis serangan yang dapat dilakukan.
* ![](https://user-images.githubusercontent.com/60469747/73480898-53b5c700-43cd-11ea-94a4-3e43417f7380.jpeg) 
* 7.Selanjutnya memulai serangan dengan memasukkan perintah sudo ./toast.sh 149.28.147.2 114.122.102.237 -s 9, dimana perintah tersebut memuat IP target yang akan diserang dan juga IP asal kita dengan menggunakan semua serangan. 
* ![](https://user-images.githubusercontent.com/60469747/73481032-94addb80-43cd-11ea-86dc-0a0337d97822.jpeg)
* 8.Maka akan muncul tampilan seperti ini 
* ![](https://user-images.githubusercontent.com/60469747/73481141-c2932000-43cd-11ea-8d75-e8dc433fbcbf.JPG)
* 9.Setelah itu, perhatikan request time (ping) IP target, jika berhasil maka request time dari IP target akan mulai melambat maka Ddos Attack sedang berjalan dan berhasil. 
* ![](https://user-images.githubusercontent.com/60469747/73481176-da6aa400-43cd-11ea-816e-5171c496d484.jpeg)