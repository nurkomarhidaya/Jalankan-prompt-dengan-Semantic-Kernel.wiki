Perintah adalah isyarat percakapan yang Anda berikan ke model bahasa besar (LLM), membentuk respons berdasarkan kueri atau instruksi Anda. Misalnya, Anda dapat meminta LLM untuk mengonversi kalimat dari bahasa Inggris ke Prancis, atau untuk membuat ringkasan teks.

Di unit sebelumnya, Anda membuat prompt sebagai string input:

```
string input = @"I'm a vegan in search of new recipes. I love spicy food! 
    Can you give me a list of breakfast recipes that are vegan friendly?";
```

Dalam perintah ini, Anda memberikan konten ke model bahasa bersama dengan instruksi. Konten membantu model menghasilkan hasil yang lebih relevan bagi pengguna.

Prompting melibatkan penyusunan instruksi yang jelas dan kaya konteks untuk memandu model menghasilkan respons yang diinginkan. Untuk membuat prompt yang efektif, presisi dan kejelasan adalah kuncinya. Anda mungkin perlu bereksperimen dan menyesuaikan petunjuk untuk hasil yang akurat.

# Gunakan contoh untuk memandu model

Anda dapat menyertakan contoh dalam petunjuk untuk membantu memandu respons. Contoh-contoh dapat datang sebelum atau sesudah instruksi. Contoh prompt diklasifikasikan sebagai pembelajaran tanpa tembakan atau pembelajaran beberapa tembakan berdasarkan apakah mereka berisi penyelesaian kata demi kata. Penyelesaian kata demi kata adalah contoh respons yang spesifik dan telah ditentukan sebelumnya yang disertakan dalam perintah. Ini menunjukkan dengan tepat jawaban seperti apa yang diharapkan dari AI, kata demi kata. Contoh-contoh ini memudahkan AI untuk meniru struktur, gaya, atau nada penyelesaian yang disediakan.

## Pembelajaran tanpa tembakan

Dengan pembelajaran tanpa tembakan, Anda menyertakan instruksi tetapi mengecualikan penyelesaian kata demi kata. Perintah tanpa tembakan bergantung pada pengetahuan model yang ada untuk menghasilkan respons. Perintah tanpa tembakan berguna ketika Anda menginginkan jawaban umum atau ketika tugasnya mudah dan tidak memerlukan banyak panduan. Zero-shot prompting juga kurang intensif sumber daya karena bergantung pada pengetahuan yang ada.

Berikut adalah contoh perintah zero-shot yang memberi tahu model untuk mengevaluasi input pengguna, menentukan maksud pengguna, dan mengawali output dengan "Intent: ".


```
string prompt = $"""
Instructions: What is the intent of this request?
If you don't know the intent, don't guess; instead respond with "Unknown".
Choices: SendEmail, SendMessage, CompleteTask, CreateDocument, Unknown.
User Input: {request}
Intent: 
""";
```



