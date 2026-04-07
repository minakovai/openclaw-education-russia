# Инструкция по публикации на GitHub

## Вариант 1: Через GitHub CLI (рекомендуется)

### 1. Установите GitHub CLI (если не установлен)
```bash
# Ubuntu/Debian
sudo apt install gh

# Или скачайте с https://cli.github.com/
```

### 2. Авторизуйтесь
```bash
gh auth login
```
Следуйте инструкциям (выберите HTTPS или SSH, войдите через браузер).

### 3. Создайте репозиторий и запушьте
```bash
cd /home/openclaw/.openclaw/workspace/skills/education-russia

# Создать репозиторий на GitHub
gh repo create openclaw-education-russia --public --source=. --push

# Или если хотите другое имя:
# gh repo create education-russia-skills --public --source=. --push
```

## Вариант 2: Через веб-интерфейс

### 1. Создайте репозиторий на GitHub
1. Зайдите на https://github.com
2. Нажмите "+" → "New repository"
3. Назовите репозиторий (например, `openclaw-education-russia`)
4. Выберите "Public"
5. НЕ добавляйте README и LICENSE (они уже есть)
6. Нажмите "Create repository"

### 2. Запушьте код
```bash
cd /home/openclaw/.openclaw/workspace/skills/education-russia

# Добавьте remote (замените USERNAME на ваш логин)
git remote add origin https://github.com/USERNAME/openclaw-education-russia.git

# Переименуйте ветку в main (если нужно)
git branch -m main

# Запушьте
git push -u origin main
```

## Вариант 3: Через SSH

Если у вас настроен SSH-ключ:

```bash
cd /home/openclaw/.openclaw/workspace/skills/education-russia
git remote add origin git@github.com:USERNAME/openclaw-education-russia.git
git branch -m main
git push -u origin main
```

## После публикации

1. Проверьте, что репозиторий доступен по адресу:
   `https://github.com/USERNAME/openclaw-education-russia`

2. Добавьте описание и теги (topics):
   - openclaw
   - education
   - skills
   - russia
   - fgos
   - teachers

3. Можете добавить ссылку на репозиторий в свой профиль

## Установка скиллов пользователями

После публикации другие пользователи смогут установить скиллы:

```bash
# Через ClawHub (если будет опубликовано)
clawhub install fgos-lesson-plan

# Или вручную
git clone https://github.com/USERNAME/openclaw-education-russia.git
cp -r openclaw-education-russia/* ~/.openclaw/skills/
```

## Обновление репозитория

Если вы внесли изменения:

```bash
cd /home/openclaw/.openclaw/workspace/skills/education-russia
git add -A
git commit -m "Описание изменений"
git push
```
