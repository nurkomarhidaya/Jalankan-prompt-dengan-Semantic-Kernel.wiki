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

6. Buat input prompt dan argumen kernel dengan kode berikut:

C#
```
string input = "I want to travel from June 1 to July 22. I want to go to Greece. I live in Chicago.";

// Create the kernel arguments
var arguments = new KernelArguments { ["input"] = input };
```

7. Buat konfigurasi templat prompt dengan kode berikut:

C#
```
// Create the prompt template config using handlebars format
var templateFactory = new HandlebarsPromptTemplateFactory();
var promptTemplateConfig = new PromptTemplateConfig()
{
    Template = prompt,
    TemplateFormat = "handlebars",
    Name = "FlightPrompt",
};
```

8. Buat dan panggil prompt fungsi dengan kode berikut:

C#
```
// Invoke the prompt function
var function = kernel.CreateFunctionFromPrompt(promptTemplateConfig, templateFactory);
var response = await kernel.InvokeAsync(function, arguments);
Console.WriteLine(response);
```

9. Jalankan kode dengan memasukkan ke terminal.dotnet run

Anda akan melihat respons yang mirip dengan output berikut:

```
Origin: Chicago
Destination: Greece
Depart: 06/01/2022
Return: 07/22/2022
```

Dengan menggunakan templat prompt, LLM dapat mengurai input pengguna dan mengembalikan informasi yang diinginkan dalam format yang ditentukan. Fungsi ini kemudian dapat digunakan untuk meneruskan informasi perjalanan ke sistem pemesanan untuk menyarankan penerbangan, hotel, dan lainnya. Aplikasi untuk fungsi prompt tidak ada habisnya. Kerja bagus!







