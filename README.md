# 🤖 AI Customer Support Chatbot

A real-time AI-powered customer support chatbot built with **Laravel** and **Groq API** 
using the **LLaMA 3.3 70B** model. Fast, free, and easy to integrate into any business.

## ✨ Features

- 💬 Real-time chat interface
- 🧠 Powered by LLaMA 3.3 70B via Groq API
- 🔄 Multi-turn conversation memory
- ⚡ Extremely fast responses
- 🎨 Clean bubble-style chat UI
- 🔌 Easy to customize for any business

## 🛠️ Tech Stack

- **Backend:** Laravel 11 (PHP)
- **AI Model:** LLaMA 3.3 70B
- **AI Provider:** Groq API (Free)
- **Frontend:** Vanilla JS + Blade
- **Database:** SQLite

## 🚀 Getting Started

### Requirements
- PHP 8.2+
- Composer
- Groq API Key (free at console.groq.com)

### Installation

# Clone the repo
git clone https://github.com/your-username/ai-customer-support-chatbot.git
cd ai-customer-support-chatbot

# Install dependencies
composer install

# Copy environment file
cp .env.example .env

# Generate app key
php artisan key:generate

# Create database
touch database/database.sqlite
php artisan migrate

# Add your Groq API key to .env
GROQ_API_KEY=your-key-here

# Run the app
php artisan serve


### Open in browser
http://localhost:8000/chatbot

## 📸 Preview

> Clean chat UI with AI-powered responses in real time.

## 🔧 Customization

To change the chatbot personality, edit the system prompt in:
`app/Services/GroqService.php`
```php
'content' => 'You are a helpful assistant for [YOUR BUSINESS NAME]. 
               You help customers with [YOUR SPECIFIC USE CASE].'
```

## 📄 License

MIT License — free to use for personal and commercial projects.

## 🙋‍♂️ Author

Built by [Your Name] while learning AI integration with Laravel.
