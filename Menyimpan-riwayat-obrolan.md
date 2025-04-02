Semantic Kernel SDK mendukung objek yang menyimpan catatan pesan yang dipertukarkan dalam sesi obrolan. Ini menyimpan pesan dan metadata dari penulis yang berbeda, seperti pengguna, asisten, alat, atau sistem. Objek sangat penting untuk menjaga konteks dan kesinambungan dalam percakapan. Berikut adalah beberapa contoh output objek:ChatHistoryChatHistoryChatHistory

Hasil
```
system: You are a helpful assistant.
user: What's available to order?
assistant: We have pizza, pasta, and salad available to order. What would you like to order?
user: I'd like to have the first option, please.
```

## Membuat objek riwayat obrolan

Sebelum membuat objek, Anda perlu mengimpor paket. Di bawah tenda, objek riwayat obrolan adalah daftar yang berfungsi sebagai wadah untuk mengelola urutan pesan dalam sesi obrolan.ChatHistoryChatCompletion

C#
```
using Microsoft.SemanticKernel.ChatCompletion;

// Create a chat history object
ChatHistory chatHistory = [];

// Add role messages to the chat history
chatHistory.AddSystemMessage("You are a helpful assistant.");
chatHistory.AddUserMessage("What's available to order?");
chatHistory.AddAssistantMessage("We have pizza, pasta, and salad available to order. What would you like to order?");
chatHistory.AddUserMessage("I'd like to have the first option, please.");

for (int i = 0; i < chatHistory.Count; i++)
{
    Console.WriteLine($"{chatHistory[i].Role}: {chatHistory[i]}");
}
```

Dalam contoh ini, objek ChatHistory dibuat dan diisi dengan pesan dari penulis yang berbeda:

* Pesan Sistem: Mengatur peran atau perilaku asisten, misalnya, "Anda adalah asisten yang membantu."
* Pesan Pengguna: Menangkap masukan pengguna, seperti meminta item yang tersedia atau melakukan pemesanan.
* Pesan Asisten: Berisi respons yang dihasilkan oleh asisten AI, menawarkan saran atau tindakan konfirmasi.

Dengan menggunakan riwayat obrolan, Anda dapat membangun pengalaman obrolan yang cerdas dan sadar konteks yang terasa alami dan responsif terhadap kebutuhan pengguna.

Anda juga dapat menambahkan lebih banyak detail ke riwayat obrolan dengan membuat objek. Objek ini mendukung informasi tambahan, seperti nama pengguna dan konten gambar. Berikut contohnya:ChatMessageChatMessage

C#
```
// Add user message with an image
#pragma warning disable SKEXP0001 // AuthorName is subject to change and emits a warning
chatHistory.Add(
    new() {
        Role = AuthorRole.User,
        AuthorName = "Laimonis Dumins",
        Items = [
            new TextContent { Text = "What available on this menu" },
            new ImageContent { Uri = new Uri("https://example.com/menu.jpg") }
        ]
    }
);
```

Menggunakan riwayat obrolan dalam proyek Anda dapat membantu meningkatkan interaksi pengguna. Misalnya, riwayat obrolan memastikan kesinambungan dengan mempertahankan konteks di beberapa bursa, memungkinkan asisten merespons lebih akurat tanpa pengguna mengulangi informasi Anda juga dapat menggunakan riwayat obrolan untuk menganalisis interaksi pengguna guna meningkatkan respons AI, seperti mengidentifikasi kueri umum atau menyempurnakan alur percakapan.

Objek ChatHistory memungkinkan Anda melacak pesan yang dipertukarkan selama sesi obrolan, memastikan percakapan tetap sadar kontekstual dan alami. Dengan menambahkan pesan sistem, pengguna, dan asisten, Anda dapat menentukan perilaku dan interaksi yang menciptakan pengalaman pengguna yang kohesif. Objek ChatMessage memberikan fleksibilitas dengan mendukung detail seperti nama pengguna dan konten multimedia. Alat-alat ini memudahkan untuk merancang aplikasi obrolan yang dinamis dan dipersonalisasi.




