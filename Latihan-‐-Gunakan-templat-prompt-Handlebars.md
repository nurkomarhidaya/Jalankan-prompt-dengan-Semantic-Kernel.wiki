Dalam latihan ini, Anda membuat templat permintaan Handlebars yang akan memfilter pesan pengguna untuk mengidentifikasi tanggal perjalanan, asal, dan tujuan mereka. Ini akan membantu Anda mendapatkan pengalaman memahami cara menggunakan templat untuk memproses masukan pengguna dan menciptakan pengalaman pengguna yang fleksibel.

1. Buka proyek Visual Studio Code yang Anda buat dalam latihan sebelumnya.
2. Di terminal, masukkan perintah berikut untuk menginstal paket templat Setang:

   dotnet add package Microsoft.SemanticKernel.PromptTemplates.Handlebars --version 1.30.0

3. Buka file Program.cs.

   Anda dapat menghapus kode yang Anda tambahkan dari latihan sebelumnya.

4. Tambahkan arahan berikut ke file Program.cs:using

   using Microsoft.SemanticKernel.PromptTemplates.Handlebars;

5. Tambahkan kode berikut untuk membuat prompt templat Handlebars:

C#
```
// Create a kernel with Azure OpenAI chat completion
var builder = Kernel.CreateBuilder();
builder.AddAzureOpenAIChatCompletion(modelId, endpoint, apiKey);

// Build the kernel
Kernel kernel = builder.Build();

string prompt = """
    <message role="system">Instructions: Identify the from and to destinations 
    and dates from the user's request</message>

    <message role="user">Can you give me a list of flights from Seattle to Tokyo? 
    I want to travel from March 11 to March 18.</message>

    <message role="assistant">
    Origin: Seattle
    Destination: Tokyo
    Depart: 03/11/2025 
    Return: 03/18/2025
    </message>

    <message role="user">{{input}}</message>
    """;
    ```
```