# 🎯 Шпаргалка: ESLint + Prettier + Husky + commitlint

## 📋 Что это даёт?

✅ **Автоматическая проверка кода** перед каждым коммитом  
✅ **Единый стиль форматирования** во всей команде  
✅ **Структурированные commit-сообщения**  
✅ **Экономия времени на код-ревью**  
✅ **Меньше багов в production**

---

## 🚀 Быстрая установка (с нуля)

### 1. Инициализация проекта

```powershell
# Создать папку и перейти в неё
mkdir my-project
cd my-project

# Инициализировать Git
git init

# Инициализировать npm
npm init -y
```

### 2. Установка всех зависимостей одной командой

```powershell
npm install --save-dev eslint prettier husky lint-staged @commitlint/cli @commitlint/config-conventional eslint-config-prettier eslint-plugin-prettier
```

### 3. Добавить в `package.json`

Добавьте строку `"type": "module"` и секции:

```json
{
  "name": "my-project",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "prepare": "husky",
    "lint": "eslint .",
    "lint:fix": "eslint . --fix",
    "format": "prettier --write \"**/*.{js,jsx,ts,tsx,json,css,scss,md,html}\"",
    "format:check": "prettier --check \"**/*.{js,jsx,ts,tsx,json,css,scss,md,html}\""
  },
  "devDependencies": {
    "@commitlint/cli": "^20.4.0",
    "@commitlint/config-conventional": "^20.4.0",
    "eslint": "^9.39.2",
    "eslint-config-prettier": "^10.1.8",
    "eslint-plugin-prettier": "^5.5.5",
    "husky": "^9.1.7",
    "lint-staged": "^16.2.7",
    "prettier": "^3.8.1"
  },
  "lint-staged": {
    "*.{js,jsx,ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.{json,css,scss,md,html}": ["prettier --write"]
  }
}
```

### 4. Создать конфигурационные файлы

**`.prettierrc`:**

```json
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 80,
  "arrowParens": "avoid",
  "endOfLine": "lf"
}
```

**`.prettierignore`:**

```
node_modules
dist
build
coverage
package-lock.json
*.min.js
```

**`eslint.config.js`:**

```javascript
import js from '@eslint/js';
import prettier from 'eslint-plugin-prettier';
import prettierConfig from 'eslint-config-prettier';

export default [
  js.configs.recommended,
  prettierConfig,
  {
    files: ['**/*.js', '**/*.jsx', '**/*.mjs', '**/*.cjs'],
    plugins: {
      prettier,
    },
    languageOptions: {
      ecmaVersion: 'latest',
      sourceType: 'module',
      globals: {
        console: 'readonly',
        process: 'readonly',
        __dirname: 'readonly',
        __filename: 'readonly',
        module: 'readonly',
        require: 'readonly',
        exports: 'readonly',
      },
    },
    rules: {
      'no-console': 'warn',
      'no-unused-vars': 'error',
      'prettier/prettier': 'error',
    },
  },
  {
    ignores: [
      'node_modules/**',
      'dist/**',
      'build/**',
      'coverage/**',
      '*.min.js',
    ],
  },
];
```

**`commitlint.config.js`:**

```javascript
export default {
  extends: ['@commitlint/config-conventional'],
  rules: {
    'type-enum': [
      2,
      'always',
      [
        'feat', // новая функциональность
        'fix', // исправление бага
        'docs', // изменения в документации
        'style', // форматирование, отступы
        'refactor', // рефакторинг кода
        'test', // добавление тестов
        'chore', // обновление зависимостей, конфигурации
        'perf', // улучшение производительности
        'ci', // изменения в CI/CD
        'build', // изменения в системе сборки
        'revert', // откат предыдущего коммита
      ],
    ],
    'subject-case': [0],
  },
};
```

**`.gitignore`:**

```
node_modules/
.DS_Store
Thumbs.db
.vscode/
.idea/
dist/
build/
coverage/
.env
npm-debug.log*
```

### 5. Инициализировать Husky

```powershell
npx husky init
```

### 6. Настроить hooks

**`.husky/pre-commit`:**

```bash
npx lint-staged
```

**`.husky/commit-msg` (для Windows PowerShell):**

```powershell
"npx --no -- commitlint --edit `$1" | Out-File -FilePath .husky/commit-msg -Encoding ascii -NoNewline
```

### 7. Настроить Git

```powershell
git config core.autocrlf true
```

---

## 📝 Полезные команды

### Проверка кода

```powershell
# Проверить весь проект
npm run lint

# Проверить и автоматически исправить
npm run lint:fix

# Проверить форматирование
npm run format:check

# Отформатировать весь проект
npm run format
```

### Работа с Git

```powershell
# Добавить файлы
git add .

# Правильный коммит
git commit -m "feat: add new feature"

# Неправильный коммит (будет заблокирован)
git commit -m "bad commit"
```

---

## ✅ Примеры правильных commit-сообщений

```bash
git commit -m "feat: add user authentication"
git commit -m "fix: resolve login timeout issue"
git commit -m "docs: update README with installation steps"
git commit -m "style: format code with prettier"
git commit -m "refactor: simplify validation logic"
git commit -m "test: add unit tests for auth module"
git commit -m "chore: update dependencies"
git commit -m "perf: improve database query performance"
git commit -m "ci: add GitHub Actions workflow"
git commit -m "build: update webpack configuration"
git commit -m "revert: undo previous commit"
```

**Формат:** `type: краткое описание` (обязательно двоеточие и пробел!)

---

## 🔍 Типы коммитов

| Тип        | Описание                     | Пример                               |
| ---------- | ---------------------------- | ------------------------------------ |
| `feat`     | Новая функциональность       | `feat: add login page`               |
| `fix`      | Исправление бага             | `fix: resolve crash on startup`      |
| `docs`     | Изменения в документации     | `docs: update API reference`         |
| `style`    | Форматирование кода          | `style: fix indentation`             |
| `refactor` | Рефакторинг                  | `refactor: extract validation logic` |
| `test`     | Добавление тестов            | `test: add user service tests`       |
| `chore`    | Рутинные задачи              | `chore: update dependencies`         |
| `perf`     | Улучшение производительности | `perf: optimize image loading`       |
| `ci`       | CI/CD изменения              | `ci: add deployment script`          |
| `build`    | Система сборки               | `build: configure webpack`           |
| `revert`   | Откат изменений              | `revert: undo feature X`             |

---

## 🎬 Как это работает

```
Разработчик пишет код
         ↓
   git add файлы
         ↓
git commit -m "feat: ..."
         ↓
┌─────────────────────────┐
│   🪝 PRE-COMMIT HOOK    │
│   (запускается Husky)   │
└─────────────────────────┘
         ↓
┌─────────────────────────┐
│   📋 lint-staged        │
│   Проверяет только      │
│   изменённые файлы      │
└─────────────────────────┘
         ↓
    ┌────────┴────────┐
    ↓                 ↓
┌─────────┐    ┌──────────┐
│ ESLint  │    │ Prettier │
│ --fix   │    │ --write  │
└─────────┘    └──────────┘
    │                 │
    └────────┬────────┘
             ↓
   Есть ошибки? ──→ ❌ КОММИТ ЗАБЛОКИРОВАН
             ↓ (нет)
┌─────────────────────────┐
│  🪝 COMMIT-MSG HOOK     │
│  (commitlint)           │
└─────────────────────────┘
             ↓
  Формат правильный? ──→ ❌ КОММИТ ЗАБЛОКИРОВАН
             ↓ (да)
        ✅ УСПЕХ!
   Коммит создан с
   чистым кодом
```

---

## 🛠️ Troubleshooting

### Проблема: hooks не запускаются

```powershell
rm -rf .husky
npx husky init
"npx --no -- commitlint --edit `$1" | Out-File -FilePath .husky/commit-msg -Encoding ascii -NoNewline
"npx lint-staged" | Out-File -FilePath .husky/pre-commit -Encoding ascii -NoNewline
```

### Проблема: ошибки с CRLF/LF

```powershell
git config core.autocrlf true
```

Добавьте в `.prettierrc`:

```json
{
  "endOfLine": "lf"
}
```

### Проблема: слишком много ошибок линтера

Отформатируйте весь проект:

```powershell
npm run format
npm run lint:fix
```

### Проблема: нужно обойти проверку (только в крайнем случае!)

```powershell
git commit -m "feat: urgent fix" --no-verify
```

⚠️ **Не злоупотребляйте этим!**

---

## 🎓 Интеграция с VS Code (опционально)

### Установите расширения:

1. **ESLint** — dbaeumer.vscode-eslint
2. **Prettier** — esbenp.prettier-vscode

### Создайте `.vscode/settings.json`:

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit"
  },
  "eslint.validate": [
    "javascript",
    "javascriptreact",
    "typescript",
    "typescriptreact"
  ]
}
```

Теперь при сохранении файла в VS Code автоматически:

- Применится Prettier
- Исправятся ошибки ESLint

---

## 📊 Структура проекта после установки

```
my-project/
├── .husky/
│   ├── pre-commit          # Hook проверки перед коммитом
│   └── commit-msg          # Hook проверки формата коммита
├── node_modules/           # Зависимости (в .gitignore)
├── .eslintrc.json          # Конфигурация ESLint
├── .prettierrc             # Конфигурация Prettier
├── .prettierignore         # Игнорируемые файлы
├── commitlint.config.js    # Правила коммитов
├── .gitignore              # Игнорируемые Git файлы
├── package.json            # Зависимости и скрипты
└── package-lock.json       # Lockfile зависимостей
```

---

## 💡 Советы

1. **Коммитьте часто** — маленькие коммиты легче ревьюить
2. **Пишите понятные описания** — будущий вы скажет спасибо
3. **Используйте scope** — `feat(auth): add login` вместо `feat: add login`
4. **Не игнорируйте warnings** — они указывают на потенциальные проблемы
5. **Настройте CI/CD** — дублируйте проверки на сервере

---

## 🎯 Результат

✅ **Качественный код** — автоматические проверки перед каждым коммитом  
✅ **Единый стиль** — вся команда пишет одинаково  
✅ **Чистая история** — структурированные commit-сообщения  
✅ **Меньше багов** — ошибки находятся на этапе разработки  
✅ **Экономия времени** — меньше правок на код-ревью

---

## 🔗 Полезные ссылки

- [ESLint Documentation](https://eslint.org/docs/latest/)
- [Prettier Documentation](https://prettier.io/docs/en/)
- [Husky Documentation](https://typicode.github.io/husky/)
- [Commitlint Documentation](https://commitlint.js.org/)
- [Conventional Commits](https://www.conventionalcommits.org/)
