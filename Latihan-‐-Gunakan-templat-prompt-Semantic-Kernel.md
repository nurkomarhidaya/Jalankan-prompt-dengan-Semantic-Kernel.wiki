Untuk latihan ini, Anda membuat prompt yang meminta model bahasa besar (LLM) untuk merekomendasikan aktivitas bagi turis. Anda juga dapat menguji kode Anda dengan input pilihan yang berbeda. Mari kita mulai!

## Siapkan lingkungan pengembangan Anda

Untuk latihan ini, proyek awal tersedia untuk Anda gunakan. Gunakan langkah-langkah berikut untuk menyiapkan proyek awal:

Anda harus menginstal Visual Studio Code dan .NET Framework 8.0 untuk menyelesaikan langkah-langkah ini. Anda mungkin juga perlu menginstal ekstensi Visual Studio Code C# Dev Kit.

1. Buka Visual Studio Code.
2. Di bawah bagian Visual Studio Code Start, pilih Kloning Repositori Git.
3. Di bilah URL, masukkan https://github.com/MicrosoftLearning/MSLearn-Develop-AI-Agents-with-Azure-OpenAI-and-Semantic-Kernel-SDK.git
4. Di File Explorer, buat folder baru di lokasi yang mudah ditemukan dan diingat, seperti folder di Desktop Anda.
5. Klik tombol Pilih sebagai Tujuan Repositori.
 Anda harus masuk ke GitHub agar berhasil mengkloning proyek.
6. Buka proyek di Visual Studio Code.
7. Buka file appsettings.json dan perbarui nilainya dengan id model, titik akhir, dan kunci API Azure OpenAI Services Anda.

JSON
```
{
    "modelId": "gpt-35-turbo-16k",
    "endpoint": "",
    "apiKey": ""
}
```

8. In Explorer, right-click the M02-run-prompts-with-semantic-kernel/M02-Project folder and click Open in Integrated Terminal.

9. Expand the M02-run-prompts-with-semantic-kernel/M02-Project folder.

You should see a "Program.cs" file.

Now you're ready to begin the exercise. Good luck!

# Membuat dan menjalankan fungsi kernel dari prompt

Dalam tugas ini, Anda membuat dan menjalankan fungsi kernel menggunakan Azure OpenAI. Anda membuat asisten perjalanan kecil yang menyarankan aktivitas berdasarkan input pengguna.

1. Masukkan kode berikut untuk membuat kernel:

C#
```
// Create a kernel builder with Azure OpenAI chat completion
var builder = Kernel.CreateBuilder();
builder.AddAzureOpenAIChatCompletion(modelId, endpoint, apiKey);

// Build the kernel
var kernel = builder.Build();
```

2. Buat variabel untuk menyimpan informasi prompt dan perjalanan:

C#
```
string prompt = """
    You are a helpful travel guide. 
    I'm visiting {{$city}}. {{$background}}. What are some activities I should do today?
    """;
string city = "Barcelona";
string background = "I really enjoy art and dance.";
```

3. Buat fungsi dan argumen kernel dengan kode berikut:

C#
```
// Create the kernel function from the prompt
var activitiesFunction = kernel.CreateFunctionFromPrompt(prompt);

// Create the kernel arguments
var arguments = new KernelArguments { ["city"] = city, ["background"] = background };
```

4. Masukkan kode berikut untuk memanggil fungsi dan mengeluarkan respons dari LLM:

C#
```
// InvokeAsync on the kernel object
var result = await kernel.InvokeAsync(activitiesFunction, arguments);
Console.WriteLine(result);
```
5. Jalankan kode dengan memasukkan ke terminal.dotnet run

Anda akan melihat respons yang mirip dengan output berikut:

```
Barcelona is a wonderful destination for art and dance lovers. Here are some activities you should consider doing today:

1. Visit the Picasso Museum: Explore the extensive collection of Pablo Picasso's artworks...(continued)
```

Kerja bagus! Anda membuat fungsi kernel, menambahkan input, dan menggunakannya untuk menghasilkan saran perjalanan yang dipersonalisasi. Ini menunjukkan bagaimana AI dapat membuat pengalaman pengguna lebih menarik dan membantu.












