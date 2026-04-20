# 🌐 Achievement & Wall Translation

> **Where:** Game pages (achievement cards) and user profile wall comments

## Translating achievements on a game page

<img width="608" height="444" alt="image" src="https://github.com/user-attachments/assets/2e8917d3-e8be-454f-a35f-d43a3e619707" />

1. Go to any game page with achievements (e.g., `/game/1`)
2. Each achievement card has a **"🌐 Translate"** button next to the description
3. Click it — the button shows **"⏳ ..."** while loading
4. The title and description are translated into your chosen language
5. The button becomes **"🌐 Original"** (highlighted in your accent color)
6. Click again to toggle back to the English text

## Translating wall comments

1. Go to any user profile (`/user/{username}`) or their comments page
2. Each wall comment has a **"🌐 Translate"** button
3. Click to translate, click again to see the original

<img width="1031" height="716" alt="image" src="https://github.com/user-attachments/assets/a8660d27-48d3-4534-a504-47da2168400d" />

## Translation language

Change the target language in **[Settings](Settings-Panel) → Translation Language**.

<img width="847" height="318" alt="image" src="https://github.com/user-attachments/assets/313c7363-a1b7-4b91-a719-ea0915892ffa" />

Available languages:
- 🇧🇷 Portuguese (pt-BR) — default
- 🇪🇸 Spanish (es-ES)
- 🇫🇷 French (fr-FR)
- 🇩🇪 German (de-DE)
- 🇮🇹 Italian (it-IT)
- 🇯🇵 Japanese (ja-JP)
- 🇰🇷 Korean (ko-KR)
- 🇨🇳 Chinese (zh-CN)
- 🇷🇺 Russian (ru-RU)
- 🇸🇦 Arabic (ar-SA)

## Limits

| Limit | Value | Details |
|-------|-------|---------|
| **Daily character limit** | 5,000 chars/day | MyMemory free tier; resets at midnight |
| **Max text length** | 500 chars | Single request limit from the API |

### Button states

| Button text | Meaning |
|-------------|---------|
| 🌐 Translate | Ready to translate |
| ⏳ ... | Translation in progress |
| 🌐 Original | Showing translated text — click to revert |
| 🌐 Too long | Text exceeds 500 chars (hover to see char count) |
| ⛔ Limit | Daily 5,000-character limit reached |

🌐 Too long | Text exceeds 500 chars (hover to see char count):

<img width="946" height="278" alt="image" src="https://github.com/user-attachments/assets/a33fb2cd-54cf-49f1-9ce7-b94543473711" />

🌐 Translate | Ready to translate: 

<img width="330" height="77" alt="image" src="https://github.com/user-attachments/assets/377b7ce0-4201-4193-a5f7-0df67eeede30" />

🌐 Original | Showing translated text — click to revert:

<img width="478" height="91" alt="image" src="https://github.com/user-attachments/assets/a5ad2f88-7703-4024-9e5a-a6181142e7c8" />
