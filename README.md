# Simple RAG with Laravel + Ollama

This project demonstrates a basic example of RAG (Retrieval-Augmented Generation) using Laravel and Ollama.
The goal is to index documents, generate simple embeddings, and answer questions based on similarity.

---

## 📌 Requirements

- PHP 8.1+
- Composer
- Laravel installed
- Ollama installed and running
- Model downloaded, for example:

```bash
ollama pull qwen2.5:1.5b
```

---

## 🗄️ 1. Run Database Migration

Before anything else, create the database table where the embeddings will be stored:

```bash
php artisan migrate
```

---

## 🧠 2. Generate Embeddings from Documents

Make sure your `.md` files are located in the directory configured inside the embedding command (`docs/*.md`).

Then run:

```bash
php artisan embedings
```

This command will:
- Read each document
- Generate a simple embedding representation
- Store the data in the database

---

## 💬 3. Run the Chat Command

Now you can ask questions:

```bash
php artisan chat-test
```

You will be prompted to type your question. The system will:

1. Generate an embedding for the question
2. Compare it to stored document embeddings
3. Select the most relevant content
4. Build a contextual prompt
5. Ask the model and return a response

---

## 🔁 Execution Order Summary

| Step | Command | Purpose |
|-----|---------|---------|
| 1   | `php artisan migrate`   | Create database table |
| 2   | `php artisan embedings` | Generate and store embeddings |
| 3   | `php artisan chat-test` | Ask question and get answer |

---

## 📝 Notes

- The embedding method used here is **simplified**, for learning purposes only.
- To improve response accuracy, switch to real embeddings from Ollama:

```bash
ollama pull qwen2.5:1.5b-embedding
```

Then modify your code to use:

```php
$embedding = $client->embeddings()->create([...]);
```

---

## 🚀 Next Improvements

- Implement text chunking to improve precision
- Use real embedding model output
- Improve system prompt quality
- Create a web interface (Livewire / Vue)

---

Made for learning and experimentation. Enjoy!
