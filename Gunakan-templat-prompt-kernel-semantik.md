Bahasa templat prompt Semantic Kernel adalah cara sederhana untuk menentukan dan menyusun fungsi AI menggunakan teks biasa. Anda dapat menggunakannya untuk membuat perintah bahasa alami, menghasilkan respons, mengekstrak informasi, memanggil perintah lain, atau melakukan tugas lain yang dapat diekspresikan dengan teks. Templat prompt sangat berharga karena memungkinkan Anda membuat prompt yang dapat digunakan kembali yang kuat untuk memperluas kemampuan aplikasi Anda.

Bahasa ini memungkinkan Anda untuk menyertakan variabel, memanggil fungsi eksternal, dan meneruskan parameter ke fungsi, semuanya dengan menggunakan kurung kurawal {{...}} untuk menyematkan ekspresi dalam perintah Anda. Semantic Kernel akan mengurai template Anda dan menjalankan logika di baliknya. Dengan menggunakan templat prompt, Anda dapat dengan mudah mengintegrasikan AI ke dalam aplikasi Anda tanpa memerlukan kode yang rumit.

# Membuat templat prompt

Untuk menggunakan variabel dalam prompt Anda, Anda menggunakan sintaks. Spasi diabaikan, jadi Anda juga dapat menggunakan jika Anda mau. Berikut adalah contoh templat prompt yang menggunakan variabel :{{$variableName}}{{ $variableName }}city

> I'm traveling to {{$city}}. What is the best way to get around and explore the city?

Untuk memanggil fungsi dan menggunakan hasilnya dalam prompt Anda, gunakan sintaks {{namespace.functionName}}. Misalnya, jika Anda memiliki fungsi , Anda dapat menulis:weather.getForecast

> The weather today is {{weather.getForecast}}

Anda juga dapat meneruskan parameter ke fungsi, baik menggunakan variabel atau nilai hardcoded. Misalnya, jika mengambil nama kota sebagai input, Anda dapat menggunakan contoh berikut:weather.getForecast

```
The weather today in {{$city}} is {{weather.getForecast $city}}.
The weather today in Barcelona is {{weather.getForecast "Barcelona"}}.
```

# Menjalankan templat prompt

Untuk menjalankan prompt Anda, Anda harus terlebih dahulu membuat objek dari prompt menggunakan . Kemudian Anda dapat membuat objek yang berisi variabel apa pun, dan memanggil fungsi Anda menggunakan . Anda dapat memanggil kernel itu sendiri atau pada objek. Berikut 

contohnya:KernelFunctionkernel.CreateFunctionFromPromptKernelArgumentsInvokeAsyncInvokeAsyncKernelFunction

C#
``` 
string city = "Rome";
var prompt = "I'm visiting {{$city}}. What are some activities I should do today?";

var activitiesFunction = kernel.CreateFunctionFromPrompt(prompt);
var arguments = new KernelArguments { ["city"] = city };

// InvokeAsync on the KernelFunction object
var result = await activitiesFunction.InvokeAsync(kernel, arguments);
Console.WriteLine(result);

// InvokeAsync on the kernel object
result = await kernel.InvokeAsync(activitiesFunction, arguments);
Console.WriteLine(result);
```

Bahasa templat prompt Kernel Semantik memudahkan untuk menambahkan fitur berbasis AI ke aplikasi Anda menggunakan bahasa alami. Dengan dukungan untuk variabel, panggilan fungsi, dan parameter, Anda dapat membuat templat yang dapat digunakan kembali dan dinamis tanpa kode yang rumit. Ini adalah cara sederhana namun ampuh untuk membangun aplikasi yang lebih cerdas dan lebih mudah beradaptasi.



