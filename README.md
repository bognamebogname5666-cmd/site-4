# AWE - Alpha Wash Equipment Website
## Развертывание на Cloudflare Pages

Этот проект полностью готов к развертыванию на Cloudflare Pages.

---

## 🚀 МЕТОД 1: Через GitHub (Рекомендуется) - Самый надежный

### Шаг 1: Создайте репозиторий на GitHub

1. Зайдите на https://github.com
2. Нажмите **"New repository"**
3. Назовите репозиторий (например, `awe-website`)
4. Выберите **Public** или **Private**
5. **НЕ** добавляйте README, .gitignore или лицензию
6. Нажмите **"Create repository"**

### Шаг 2: Загрузите файлы в репозиторий

**Вариант A - Через веб-интерфейс (проще):**
1. На странице вашего нового репозитория нажмите **"uploading an existing file"**
2. Перетащите ВСЕ файлы из папки проекта:
   - `index.html`
   - `package.json`
   - `wrangler.toml`
   - `_headers`
   - `_redirects`
   - `.gitignore`
3. Напишите commit message (например, "Initial commit")
4. Нажмите **"Commit changes"**

**Вариант B - Через командную строку:**
```bash
cd путь/к/папке/cloudflare-pages-project
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/ВАШ_USERNAME/awe-website.git
git push -u origin main
```

### Шаг 3: Подключите к Cloudflare Pages

1. Зайдите на https://dash.cloudflare.com
2. В левом меню выберите **"Workers & Pages"**
3. Нажмите **"Create application"**
4. Выберите вкладку **"Pages"**
5. Нажмите **"Connect to Git"**
6. Авторизуйте Cloudflare доступ к GitHub
7. Выберите ваш репозиторий `awe-website`
8. В настройках сборки укажите:
   - **Project name:** `awe-website` (или любое другое имя)
   - **Production branch:** `main`
   - **Build command:** оставьте пустым или `echo "No build needed"`
   - **Build output directory:** `./` (корень проекта)
9. Нажмите **"Save and Deploy"**
10. Дождитесь завершения деплоя (1-2 минуты)

✅ Ваш сайт будет доступен по адресу: `https://awe-website.pages.dev`

---

## 📦 МЕТОД 2: Direct Upload (Drag & Drop)

Если не хотите использовать Git:

### Шаг 1: Создайте ZIP архив

1. Убедитесь, что в папке есть все файлы:
   - `index.html`
   - `package.json`
   - `wrangler.toml`
   - `_headers`
   - `_redirects`

2. Заархивируйте все файлы в один ZIP файл

### Шаг 2: Загрузите на Cloudflare

1. Зайдите на https://dash.cloudflare.com
2. Перейдите в **"Workers & Pages"**
3. Нажмите **"Create application"** → **"Pages"** → **"Upload assets"**
4. Дайте имя проекту (например, `awe-website`)
5. Перетащите ZIP файл или выберите папку
6. Нажмите **"Deploy site"**

---

## 💻 МЕТОД 3: Через Wrangler CLI

Для опытных пользователей:

```bash
# Установите Wrangler
npm install -g wrangler

# Авторизуйтесь
wrangler login

# Разверните проект
cd cloudflare-pages-project
wrangler pages deploy . --project-name=awe-website
```

---

## 🔧 Структура проекта

```
cloudflare-pages-project/
├── index.html          # Главная страница сайта
├── package.json        # Метаданные проекта
├── wrangler.toml       # Конфигурация Cloudflare
├── _headers            # HTTP заголовки безопасности
├── _redirects          # Правила редиректов
├── .gitignore          # Игнорируемые файлы
└── README.md           # Этот файл с инструкциями
```

---

## ❓ Решение проблем

### Ошибка: "Missing entry-point to Worker script"

**Решение:** Убедитесь, что:
1. Файл называется **`index.html`** (не `index_html.html`)
2. Файл находится в **корне** проекта
3. В настройках сборки указан **Build output directory: `./`**

### Ошибка: "No such file or directory"

**Решение:** При загрузке через Git убедитесь, что загрузили ВСЕ файлы, включая скрытые (`.gitignore`)

### Ошибка: "Build failed"

**Решение:** В настройках Cloudflare Pages:
- **Build command:** оставьте пустым или `echo "No build needed"`
- **Build output directory:** `./`
- **Root directory:** оставьте пустым

### Сайт не открывается после деплоя

**Решение:** 
1. Подождите 2-3 минуты - DNS может обновляться
2. Очистите кэш браузера (Ctrl + F5)
3. Проверьте логи деплоя в Cloudflare Dashboard

---

## 🌐 Настройка собственного домена

После успешного развертывания:

1. В Cloudflare Pages откройте ваш проект
2. Перейдите в **"Custom domains"**
3. Нажмите **"Set up a custom domain"**
4. Введите ваш домен (например, `alphawash.com`)
5. Следуйте инструкциям по настройке DNS

Cloudflare автоматически:
- Выдаст SSL сертификат
- Настроит CDN
- Включит DDoS защиту

---

## 📞 Контактная информация

**Alpha Wash Equipment**
- 📱 Телефон: +373 68 42 50 26
- 📧 Email: alphawash.ro@gmail.com
- 🌍 Регион: Румыния, Молдова, Украина

---

## ✅ Чеклист перед деплоем

- [ ] Файл называется `index.html`
- [ ] Все файлы в корне проекта
- [ ] Создан репозиторий на GitHub (для метода 1)
- [ ] Загружены все файлы в репозиторий
- [ ] Build output directory установлен в `./`
- [ ] Дождались завершения деплоя

---

**Удачи с развертыванием! 🚀**

Если возникнут проблемы - проверьте логи в Cloudflare Dashboard → Workers & Pages → Ваш проект → Deployment logs
