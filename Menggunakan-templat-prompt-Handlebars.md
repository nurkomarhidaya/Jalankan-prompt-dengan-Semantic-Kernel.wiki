Semantic Kernel mendukung penggunaan sintaks templat Handlebars untuk perintah. Stang adalah bahasa templat langsung yang terutama digunakan untuk menghasilkan HTML, tetapi juga dapat membuat format teks lainnya. Templat Handlebars terdiri dari teks biasa yang diselingi dengan ekspresi Handlebars.

Untuk menggunakan template Handlebars dengan Semantic Kernel, mulailah dengan menginstal paket:

> dotnet add package Microsoft.SemanticKernel.PromptTemplates.Handlebars --version 1.30.0

Selanjutnya, impor paket ke dalam kode Anda dengan:

> using Microsoft.SemanticKernel.PromptTemplates.Handlebars;

Contoh berikut menunjukkan templat prompt obrolan yang menggunakan sintaks Handlebars. Templat berisi ekspresi Handlebars, yang dilambangkan dengan {{ dan }}. Saat templat dieksekusi, ekspresi ini diganti dengan nilai dari objek input.

C#
```
const string HandlebarsTemplate = """
    <message role="system">You are an AI assistant designed to help with image recognition tasks.</message>
    <message role="user">
        <text>{{request}}</text>
        <image>{{imageData}}</image>
    </message>
    """;
```

Dalam contoh ini, ada dua objek input:
1. request - Berisi permintaan yang harus diselesaikan asisten.
2. imageData - Berisi data gambar base64.

Untuk menggunakan templat prompt, Anda perlu membuat objek yang berisi templat dan formatnya. Setelah itu, Anda membuat objek dari konfigurasi templat dan menentukan pabrik templat Handlebars. Berikut contohnya:PromptTemplateConfigKernelFunction

C#
```
// Create the prompt template configuration
var templateFactory = new HandlebarsPromptTemplateFactory();
var promptTemplateConfig = new PromptTemplateConfig()
{
    Template = HandlebarsTemplate,
    TemplateFormat = "handlebars",
    Name = "Vision_Chat_Prompt",
};

// Create a function from the Handlebars template configuration
var function = kernel.CreateFunctionFromPrompt(promptTemplateConfig, templateFactory);
```

Sekarang Anda dapat membuat objek dengan data input dan memanggil fungsi Anda.KernelArguments

C#
```
var arguments = new KernelArguments(new Dictionary<string, object?>
{
    {"request","Describe this image:"},
    {"imageData", "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAoAAAAKCAYAAACNMs+9AAAAAXNSR0IArs4c6QAAACVJREFUKFNj/KTO/J+BCMA4iBUyQX1A0I10VAizCj1oMdyISyEAFoQbHwTcuS8AAAAASUVORK5CYII="}
});

var response = await kernel.InvokeAsync(function, arguments);
```

Respons terhadap prompt ini akan mirip dengan output berikut:

Hasil
```
The image is a solid block of bright red color. There are no additional features, shapes, or textures present.
```

# Menggunakan templat Stang di perintah YAML

Anda dapat membuat fungsi prompt dari file YAML, memungkinkan Anda menyimpan templat prompt bersama metadata terkait dan pengaturan eksekusi prompt. File-file ini dapat dikelola dalam kontrol versi, yang bermanfaat untuk melacak perubahan pada perintah yang kompleks.

Di bawah ini adalah contoh representasi YAML dari prompt obrolan yang digunakan di bagian sebelumnya:

YML
```
name: Vision_Chat_Prompt
template: |
    <message role="system">
        You are an AI assistant designed to help with image recognition tasks.
    </message>
    <message role="user">
        <text>{{request}}</text>
        <image>{{imageData}}</image>
    </message>
template_format: handlebars
description: Vision chat prompt template.
input_variables:
  - name: request
    description: Request details.
    is_required: true
  - name: imageData
    description: Base64 image data.
    is_required: true
```

Untuk menggunakan prompt ini, Anda memuatnya sebagai sumber daya yang disematkan, mengonversinya menjadi fungsi, lalu memanggilnya.

C#
```
// Load prompt from resource
var handlebarsPromptYaml = EmbeddedResource.Read("HandlebarsPrompt.yaml");

// Create the prompt function from the YAML resource
var templateFactory = new HandlebarsPromptTemplateFactory();
var function = kernel.CreateFunctionFromPromptYaml(handlebarsPromptYaml, templateFactory);

// Input data for the prompt rendering and execution
var arguments = new KernelArguments(new Dictionary<string, object?>
{
    {"request","Describe this image:"},
    {"imageData", "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAoAAAAKCAYAAACNMs+9AAAAAXNSR0IArs4c6QAAACVJREFUKFNj/KTO/J+BCMA4iBUyQX1A0I10VAizCj1oMdyISyEAFoQbHwTcuS8AAAAASUVORK5CYII="}
});

// Invoke the prompt function
var response = await kernel.InvokeAsync(function, arguments);
```

Menggunakan templat Handlebars dengan Kernel Semantik adalah cara sederhana dan efektif untuk membuat perintah dinamis untuk aplikasi Anda. Sintaks Handlebars mudah digunakan dan memungkinkan Anda menyertakan variabel, mengelola perintah di YAML untuk organisasi yang lebih baik, dan mengintegrasikan fungsi berbasis AI dengan mulus. Pendekatan ini membuat prompt Anda lebih fleksibel, dapat digunakan kembali, dan lebih mudah dirawat.

Anda dapat mempelajari lebih lanjut tentang templat permintaan [Handlebars dari Panduan Setang](https://handlebarsjs.com/guide/).


