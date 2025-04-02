Misalkan Anda ingin membuat agen perjalanan yang menyarankan tujuan dan merekomendasikan aktivitas untuk pengguna. Dalam latihan ini, Anda menggunakan riwayat obrolan untuk memberikan rekomendasi yang disesuaikan kepada pengguna.

1. Buka proyek Visual Studio Code yang Anda buat dalam latihan sebelumnya.

2. Buka file Program.cs.

   Anda dapat menghapus kode yang Anda tambahkan dari latihan sebelumnya.

3. Dapatkan layanan penyelesaian obrolan dan buat objek riwayat obrolan dengan menambahkan kode berikut:

C#
```
// Build the kernel
Kernel kernel = builder.Build();

// Get chat completion service.
var chatCompletionService = kernel.GetRequiredService<IChatCompletionService>();

// Create a chat history object
ChatHistory chatHistory = [];
```

4. Tambahkan kode berikut untuk membuat fungsi pembantu untuk ditambahkan ke konsol dan riwayat obrolan:

C#
```
void AddMessage(string msg) {
    Console.WriteLine(msg);
    chatHistory.AddAssistantMessage(msg);
}

void GetInput() {
    string input = Console.ReadLine()!;
    chatHistory.AddUserMessage(input);
}
```
Sekarang pesan asisten dan pengguna dapat ditambahkan dengan mudah tanpa menulis ulang kode.

5. Tambahkan fungsi pembantu untuk mengambil balasan:

C#
```
async Task GetReply() {
    ChatMessageContent reply = await chatCompletionService.GetChatMessageContentAsync(
        chatHistory,
        kernel: kernel
    );
    Console.WriteLine(reply.ToString());
    chatHistory.AddAssistantMessage(reply.ToString());
}
```

Kode ini menggunakan layanan penyelesaian obrolan dengan riwayat obrolan untuk memproses respons dari LLM. Sekarang Anda siap untuk membuat petunjuk agen perjalanan.

6. Tambahkan kode berikut untuk meminta LLM dan mengambil input pengguna.

C#
```
// Prompt the LLM
chatHistory.AddSystemMessage("You are a helpful travel assistant.");
chatHistory.AddSystemMessage("Recommend a destination to the traveler based on their background and preferences.");

// Get information about the user's plans
AddMessage("Tell me about your travel plans.");
GetInput();
await GetReply();
```

7. Tawarkan rekomendasi aktivitas dan tips bahasa dengan kode berikut:

C#
```
// Offer recommendations
AddMessage("Would you like some activity recommendations?");
GetInput();
await GetReply();

// Offer language tips
AddMessage("Would you like some helpful phrases in the local language?");
GetInput();
await GetReply();
```

Sekarang agen perjalanan Anda siap untuk pengujian. Mari tambahkan beberapa kode untuk melihat objek riwayat obrolan.

8. Tambahkan kode berikut untuk mengamati objek riwayat obrolan Anda:

C#
```
Console.WriteLine("Chat Ended.\n");
Console.WriteLine("Chat History:");

for (int i = 0; i < chatHistory.Count; i++)
{
    Console.WriteLine($"{chatHistory[i].Role}: {chatHistory[i]}");
}
```

9. Jalankan kode dengan memasukkan ke terminal.dotnet run

10. Masukkan beberapa rencana perjalanan seperti "Saya ingin merencanakan liburan romantis bersama pasangan saya di bulan November. Mereka membutuhkan aksesibilitas kursi roda."

    LLM harus memberi Anda saran tujuan. Setelah itu, Anda akan melihat pesan untuk rekomendasi aktivitas.

11. Masukkan "Ya" di terminal.

    LLM harus memberi Anda beberapa rekomendasi aktivitas. Setelah itu Anda akan melihat pesan untuk tips bahasa.

12. Masukkan "Ya" di terminal.

    LLM harus menyediakan beberapa frasa dalam bahasa lokal. Setelah itu Anda akan melihat konten objek riwayat obrolan.


Sekarang Anda membuat awal dari asisten perjalanan AI! Coba ubah input untuk melihat bagaimana LLM merespons.


