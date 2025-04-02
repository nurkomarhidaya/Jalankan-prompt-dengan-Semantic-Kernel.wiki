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

## Sedikit pembelajaran tembakan

Dengan pembelajaran sedikit, Anda menyertakan penyelesaian kata demi kata dalam prompt Anda untuk membantu memandu respons model. Biasanya satu hingga lima contoh disertakan. Contoh menunjukkan struktur, gaya, atau jenis respons yang Anda inginkan. Pembelajaran beberapa tembakan menghasilkan lebih banyak token dan juga menyebabkan model memperbarui pengetahuannya. Prompting beberapa tembakan sangat berharga untuk mengurangi ambiguitas dan menyelaraskan hasil dengan hasil yang diinginkan.

Berikut adalah contoh prompt beberapa bidikan yang memberi tahu model untuk mengevaluasi input pengguna, menentukan maksud pengguna, dan mengawali output dengan "Intent: ".

```
string prompt = $"""
Instructions: What is the intent of this request?
If you don't know the intent, don't guess; instead respond with "Unknown".
Choices: SendEmail, SendMessage, CompleteTask, CreateDocument, Unknown.

User Input: Can you send a very quick approval to the marketing team?
Intent: SendMessage

User Input: Can you send the full update to the marketing team?
Intent: SendEmail

User Input: {request}
Intent:
""";
```

# Menggunakan persona dalam petunjuk

Menetapkan persona dalam prompt adalah teknik yang digunakan untuk memandu model mengadopsi sudut pandang, nada, atau keahlian tertentu saat menghasilkan respons. Persona memungkinkan Anda menyesuaikan output agar lebih sesuai dengan konteks atau audiens tugas. Ini berguna ketika Anda membutuhkan respons untuk mensimulasikan profesi atau mencerminkan nada suara. Untuk menetapkan persona, Anda harus menjelaskan dengan jelas definisi peran dalam prompt Anda.

Berikut adalah contoh prompt yang menetapkan persona:

```
string prompt = $"""
You are a highly experienced software engineer. Explain the concept of asynchronous programming to a beginner.
""";
```

# Rantai pemikiran mendorong

Dengan rantai pemikiran, Anda meminta model untuk melakukan tugas langkah demi langkah dan menyajikan setiap langkah dan hasilnya secara berurutan dalam output. Ini dapat menyederhanakan rekayasa cepat dengan membongkar beberapa perencanaan eksekusi ke model, dan membuatnya lebih mudah untuk mengisolasi masalah apa pun ke langkah tertentu sehingga Anda tahu di mana harus memfokuskan upaya lebih lanjut. Anda dapat menginstruksikan model untuk menyertakan rantai pemikirannya, atau Anda dapat menggunakan contoh untuk menunjukkan model cara memecah tugas.

Berikut adalah contoh yang menginstruksikan model untuk menjelaskan penalaran langkah demi langkah:

```
string prompt = $"""
A farmer has 150 apples and wants to sell them in baskets. Each basket can hold 12 apples. If any apples remain after filling as many baskets as possible, the farmer will eat them. How many apples will the farmer eat?
Instructions: Explain your reasoning step by step before providing the answer.
""";
```

Berikut adalah contoh yang menjelaskan langkah-langkah yang harus diselesaikan ke model:

```
prompt = $"""
Instructions: A farmer has 150 apples and wants to sell them in baskets. Each basket can hold 12 apples. If any apples remain after filling as many baskets as possible, the farmer will eat them. How many apples will the farmer eat?

First, calculate how many full baskets the farmer can make by dividing the total apples by the apples per basket:
1. 

Next, subtract the number of apples used in the baskets from the total number of apples to find the remainder: 
1.

"Finally, the farmer will eat the remaining apples:
1.
""";
```

Output dari prompt ini harus menyerupai sebagai berikut:

```
Divide 150 by 12 to find the number of full baskets the farmer can make: 150 / 12 = 12.5 full baskets
The farmer can make 12 full baskets with 12 apples each.
Multiply 12 full baskets by 12 apples per basket to find the number of apples used in the baskets: 12 * 12 = 144 apples
Subtract the number of apples used in the baskets from the total number of apples: 150 - 144 = 6 apples
The farmer will eat 6 remaining apples.
```

# Kiat untuk membuat petunjuk

* Input Spesifik Menghasilkan Output Spesifik: LLM merespons berdasarkan input yang mereka terima. Membuat petunjuk yang jelas dan spesifik sangat penting untuk mendapatkan hasil yang diinginkan.

* Eksperimen adalah Kunci: Anda mungkin perlu mengulangi dan bereksperimen dengan petunjuk yang berbeda untuk memahami bagaimana model menafsirkan dan menghasilkan respons. Penyesuaian kecil dapat menyebabkan perubahan hasil yang signifikan.

* Konteks Penting: LLM mempertimbangkan konteks yang disediakan dalam prompt. Anda harus memastikan bahwa konteksnya terdefinisi dengan baik dan relevan untuk mendapatkan respons yang akurat dan koheren.

* Tangani Ambiguitas: Ingatlah bahwa LLM mungkin kesulitan dengan pertanyaan yang ambigu. Berikan konteks atau struktur untuk menghindari hasil yang tidak jelas atau tidak terduga.

* Panjang Perintah: Meskipun LLM dapat memproses perintah pendek dan panjang, Anda harus mempertimbangkan trade-off antara singkat dan kejelasan. Bereksperimen dengan panjang prompt dapat membantu Anda menemukan keseimbangan yang optimal.

Membuat petunjuk yang efektif membutuhkan kejelasan, presisi, dan desain yang bijaksana. Teknik seperti pembelajaran zero-shot dan few-shot, penugasan persona, dan dorongan rantai pemikiran dapat meningkatkan kualitas dan relevansi tanggapan. Dengan memberikan instruksi yang jelas, konteks yang terdefinisi dengan baik, dan contoh bila diperlukan, Anda dapat memandu model untuk menghasilkan respons relevan yang disetel dengan baik. Ingatlah untuk bereksperimen dan menyempurnakan petunjuk Anda untuk mencapai hasil terbaik.

