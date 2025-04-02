Bahasa templat prompt Semantic Kernel adalah cara sederhana untuk menentukan dan menyusun fungsi AI menggunakan teks biasa. Anda dapat menggunakannya untuk membuat perintah bahasa alami, menghasilkan respons, mengekstrak informasi, memanggil perintah lain, atau melakukan tugas lain yang dapat diekspresikan dengan teks. Templat prompt sangat berharga karena memungkinkan Anda membuat prompt yang dapat digunakan kembali yang kuat untuk memperluas kemampuan aplikasi Anda.

Bahasa ini memungkinkan Anda untuk menyertakan variabel, memanggil fungsi eksternal, dan meneruskan parameter ke fungsi, semuanya dengan menggunakan kurung kurawal {{...}} untuk menyematkan ekspresi dalam perintah Anda. Semantic Kernel akan mengurai template Anda dan menjalankan logika di baliknya. Dengan menggunakan templat prompt, Anda dapat dengan mudah mengintegrasikan AI ke dalam aplikasi Anda tanpa memerlukan kode yang rumit.

# Membuat templat prompt

Untuk menggunakan variabel dalam prompt Anda, Anda menggunakan sintaks. Spasi diabaikan, jadi Anda juga dapat menggunakan jika Anda mau. Berikut adalah contoh templat prompt yang menggunakan variabel :{{$variableName}}{{ $variableName }}city

> I'm traveling to {{$city}}. What is the best way to get around and explore the city?

Untuk memanggil fungsi dan menggunakan hasilnya dalam prompt Anda, gunakan sintaks {{namespace.functionName}}. Misalnya, jika Anda memiliki fungsi , Anda dapat menulis:weather.getForecast

> The weather today is {{weather.getForecast}}




