# Команды и API - Справочник

## Оглавление

1. [Основные Команды](#основные-команды)
2. [Параметры Пользователя](#параметры-пользователя)
3. [API Функции](#api-функции)
4. [Callback Команды](#callback-команды)
5. [Ошибки и Исключения](#ошибки-и-исключения)

---

## Основные Команды

### /start

**Описание:** Запуск бота

```
/start
```

**Результат:**
- Инициализация профиля пользователя
- Показ главного меню
- Проверка подписки

**Возвращает:**
```
✅ Бот запущен
🏠 Главное меню активно
```

### /help

**Описание:** Справка по использованию

```
/help
```

**Результат:**
- Показывает список основных команд
- Объясняет главное меню
- Направляет на полную документацию

### /status

**Описание:** Проверка статуса бота

```
/status
```

**Результат:**
```
Статус: ✅ Активен
Кошелек: ✅ Добавлен
Баланс: 5.25 SOL
Активных ордеров: 3
```

### /settings

**Описание:** Быстрый доступ к настройкам

```
/settings
```

**Результат:**
- Открывает меню настроек
- Показывает текущие параметры

---

## Параметры Пользователя

### Структура Пользователя

```javascript
{
  // КОШЕЛЕК
  privateKey: "string",                    // Приватный ключ Base58
  walletAddress: "string",                 // Публичный адрес

  // ТОРГОВЛЯ
  tradeAmount: 1-10000,                    // SOL на ордер
  useRaydium: boolean,                     // Использовать Raydium?
  slippageBps: 1-500,                      // Слиппаж в bps
  autoSlippage: boolean,                   // Авто-слиппаж?
  autoSlippageMin: 20,                     // Мин слиппаж
  autoSlippageMax: 50,                     // Макс слиппаж
  baseCurrency: "SOL|USDC|USDT",          // Базовая валюта

  // ФИЛЬТРЫ
  minMcap: 3000000,                        // Мин капитализация
  maxMcap: 800000000,                      // Макс капитализация
  minLiquidity: 150000,                    // Мин ликвидность
  minFrequency: 500,                       // Мин частота обновлений
  minPotentialPriceChange: 0,              // Мин потенциал цены
  maxPotentialPriceChange: 1000,           // Макс потенциал цены
  minHolders: 0,                           // Мин держателей
  maxHolders: 999999,                      // Макс держателей
  minVol24h: 0,                            // Мин объем 24ч
  maxVol24h: 999999999,                    // Макс объем 24ч
  maxFrequencySeconds: 300,                // Макс время частоты

  // ETA
  minETA: 3,                               // Мин ETA часов
  maxETA: 850,                             // Макс ETA часов
  minTotalDCAAmount: 0,                    // Мин общий DCA USD

  // АВТОЗАКРЫТИЕ
  autoCloseOrderByTimeEnabled: boolean,    // Авто-закрытие?
  autoCloseTimeMinutes: 480,               // Минут для авто-закрытия
  earlyCloseTimeMinutes: 0,                // Раньше на N минут

  // АВТОСВАП SOL
  autoSOLSwapEnabled: boolean,             // Авто-своп SOL?
  autoSOLSwapThreshold: 1,                 // Порог SOL
  autoSOLSwapAmount: 10,                   // Сумма для свапа USD

  // GAS FEES
  gasFees: {
    jupiter: { swap: 1000000, sell: 1000000 },
    raydium: { swap: 1000000, sell: 1000000 }
  },

  // ЧЕРНЫЕ СПИСКИ
  blacklistedTokens: [],                   // Массив CA токенов
  blacklistedUsers: [],                    // Массив usernames

  // ПОДПИСКА
  hasAccess: boolean,                      // Есть доступ?
  subscriptionDate: "ISO-8601",            // Дата активации
  subscriptionMethod: "manual|auto",       // Способ подписки
  subscriptionType: "full|profit_share",   // Тип подписки
  profitShareWallet: "string",             // Кошелек для прибыли
  profitShareEnabled: boolean,             // Включен ли 50/50?
  totalProfitShared: 0,                    // Всего переведено
  profitShareBuyoutAmount: 2000,           // Выкуп подписки USD

  // ОРДЕРА И ИСТОРИЯ
  openOrders: [],                          // Массив открытых ордеров
  tradeHistory: [],                        // История всех сделок

  // ПРОФИЛЬ
  profile: {
    firstName: "string",
    lastName: "string",
    username: "string",
    registrationDate: "ISO-8601",
    lastActivity: "ISO-8601",
    totalTrades: number,
    totalVolume: number,
    totalPnL: number,
    winRate: number,
    preferredLanguage: "ru|en"
  },

  // СИСТЕМНЫЕ
  botEnabled: boolean,                     // Бот включен?
  isFirstTime: boolean,                    // Первый запуск?
  createdAt: "ISO-8601",
  updatedAt: "ISO-8601"
}
```

---

## API Функции

### Управление Ордерами

#### openOrder(userId, tokenData)

**Описание:** Открыть новый ордер

```javascript
openOrder(userId, {
  tokenAddress: "0x...",
  tokenName: "SOL",
  tradeAmount: 100,
  baseCurrency: "SOL",
  timestamp: new Date().toISOString(),
  dca: { amount: 1000, frequency: "1h" }
})
```

**Результат:**
```
✅ Ордер открыт
ID: order_12345
Сумма: 100 SOL
CA: 0x...
```

#### closeOrder(userId, orderIndex, percentage = 100)

**Описание:** Закрыть ордер полностью или частично

```javascript
closeOrder(userId, 0, 50)  // Закрыть 50%
```

**Параметры:**
- `userId` - ID пользователя
- `orderIndex` - Индекс ордера в массиве
- `percentage` - Процент закрытия (1-100)

**Результат:**
```
✅ Ордер закрыт на 50%
PNL: +$125.50
Хеш транзакции: 0x...
```

#### updateOrder(userId, orderIndex, updates)

**Описание:** Обновить параметры ордера

```javascript
updateOrder(userId, 0, {
  tradeAmount: 150,
  autoCloseTime: 480
})
```

---

### Управление Пользователями

#### getUser(userId)

**Описание:** Получить данные пользователя

```javascript
const user = getUser(chatId)
```

**Результат:**
```javascript
{
  privateKey: "...",
  walletAddress: "0x...",
  tradeAmount: 100,
  openOrders: [...],
  // ... все параметры
}
```

#### updateUser(userId, updates)

**Описание:** Обновить параметры пользователя

```javascript
updateUser(userId, {
  tradeAmount: 150,
  slippageBps: 50,
  autoCloseTimeMinutes: 240
})
```

#### grantSubscription(userId, method, type, wallet)

**Описание:** Дать подписку пользователю (админ функция)

```javascript
grantSubscription(
  userId,
  'manual',
  'full',
  null  // wallet для profit_share
)
```

**Типы подписки:**
- `'full'` - полный доступ
- `'profit_share'` - 50/50 модель

#### revokeSubscription(userId)

**Описание:** Отменить подписку

```javascript
revokeSubscription(userId)
```

---

### Расчеты и Аналитика

#### calculateCurrentPnL(order, userSettings)

**Описание:** Рассчитать текущий PNL позиции

```javascript
const pnl = await calculateCurrentPnL(order, userSettings)
```

**Результат:**
```javascript
{
  percentageChange: 5.25,           // %
  dollarChange: 125.50,             // USD
  baseCurrencyChange: 0.025,        // SOL
  openPrice: 150.00,
  currentPrice: 157.88,
  isProfit: true,
  baseCurrency: 'SOL'
}
```

#### calculateTransactionBasedPnL(openData, closeData, amount, partialCloses)

**Описание:** Рассчитать PNL на основе транзакции

```javascript
const pnl = calculateTransactionBasedPnL(
  openPriceData,
  closePriceData,
  100,  // trade amount
  []    // partial closes
)
```

#### getUserStats()

**Описание:** Получить общую статистику

```javascript
const stats = getUserStats()
```

**Результат:**
```javascript
{
  totalUsers: 125,
  activeUsers: 87,
  totalVolume: 1234567.89,
  totalPnL: 45678.90,
  profitableUsers: 78,
  winRate: 62.3
}
```

---

### Управление Фильтрами

#### checkTokenMinPriceChangeRules(caValue, potentialChange, eta, rules)

**Описание:** Проверить соответствие токена правилам цены

```javascript
const passes = checkTokenMinPriceChangeRules(
  "0x...",           // CA
  850,               // Потенциал цены %
  25,                // ETA часов
  userRules          // Правила
)
```

#### checkMcapFrequencyRules(mcap, frequency, rules)

**Описание:** Проверить соответствие правилам по капитализации

```javascript
const passes = checkMcapFrequencyRules(
  25000000,          // Market Cap
  550,               // Частота
  userRules
)
```

#### shouldProcessMessage(messageText, userSettings)

**Описание:** Определить, нужно ли обработать сигнал

```javascript
const shouldProcess = shouldProcessMessage(
  "BUY SOL CA: 0x...",
  userSettings
)
```

---

### Работа с Блокчейном

#### createWalletFromPrivateKey(privateKey)

**Описание:** Создать объект кошелька из приватного ключа

```javascript
const wallet = createWalletFromPrivateKey(privateKeyBase58)
```

#### getTokenBalance(connection, walletAddress, mint)

**Описание:** Получить баланс токена

```javascript
const balance = await getTokenBalance(
  connection,
  publicKey,
  "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v"  // USDC mint
)
```

#### getSolBalance(connection, walletAddress)

**Описание:** Получить баланс SOL

```javascript
const balanceLamports = await getSolBalance(connection, publicKey)
const balanceSOL = balanceLamports / LAMPORTS_PER_SOL
```

#### getCurrentTokenPrice(mint, baseCurrency)

**Описание:** Получить текущую цену токена

```javascript
const price = await getCurrentTokenPrice(
  "0x...",  // Token mint
  "SOL"     // Base currency
)
```

---

## Callback Команды

### Кнопочные Действия

#### callback_data Format

```
admin_panel                    // Админ панель
admin_clear_[type]_[id]        // Очистить данные
admin_toggle_[param]_[id]      // Переключить параметр
admin_set_[param]_[id]         // Установить значение
admin_user_pnl_history_[id]    // PNL история пользователя
admin_users_pnl_history        // PNL всех пользователей
```

### Примеры

```
admin_toggle_user_hasAccess_123456   // Переключить доступ
admin_set_user_tradeAmount_123456    // Установить сумму
admin_clear_user_tradeHistory_123456 // Очистить историю
```

---

## Ошибки и Исключения

### Коды Ошибок

| Код | Сообщение | Решение |
|-----|-----------|---------|
| `ERR_NO_WALLET` | Кошелек не добавлен | Добавить приватный ключ |
| `ERR_INSUFFICIENT_BALANCE` | Недостаточно средств | Пополнить баланс |
| `ERR_NO_ACCESS` | Нет доступа | Запросить подписку |
| `ERR_INVALID_CA` | Неверный контракт адрес | Проверить адрес |
| `ERR_SWAP_FAILED` | Ошибка свапа | Увеличить слиппаж |
| `ERR_SLIPPAGE_TOO_LOW` | Слиппаж слишком низкий | Увеличить на 10-20 bps |
| `ERR_FILTERS_NOT_MET` | Фильтры не пройдены | Отрегулировать фильтры |
| `ERR_BLACKLISTED` | Токен в черном списке | Удалить из списка |

### Обработка Ошибок

```javascript
try {
  await openOrder(userId, tokenData)
} catch (error) {
  if (error.code === 'ERR_INSUFFICIENT_BALANCE') {
    // Не хватает средств
  } else if (error.code === 'ERR_SWAP_FAILED') {
    // Своп не удался
  }
}
```

---

## Встроенные Функции Помощи

### formatLogMessage(level, message)

**Уровни логирования:**
```
'SUCCESS'  // ✅ Успех
'ERROR'    // ❌ Ошибка
'INFO'     // ℹ️ Информация
'WARNING'  // ⚠️ Предупреждение
```

**Примеры:**
```javascript
formatLogMessage('SUCCESS', '✅ Ордер открыт')
formatLogMessage('ERROR', '❌ Ошибка подключения')
formatLogMessage('INFO', 'ℹ️ Обновление фильтров')
```

### convertDuration(milliseconds)

**Описание:** Конвертировать миллисекунды в читаемый формат

```javascript
const duration = convertDuration(3600000)  // "1 hour"
```

### formatTokenAmount(rawAmount, decimals)

**Описание:** Форматировать количество токена

```javascript
const formatted = formatTokenAmount(1000000000, 8)  // "10.00000000"
```

### lamportsToUSD(lamports)

**Описание:** Конвертировать ламports в USD

```javascript
const usd = await lamportsToUSD(1000000)  // "~$0.5"
```

---

## Примеры Использования

### Пример 1: Полный Цикл Торговли

```javascript
// 1. Получить пользователя
const user = getUser(chatId)

// 2. Проверить подписку
if (!hasValidSubscription(chatId)) {
  await grantSubscription(chatId, 'manual', 'full', null)
}

// 3. Открыть ордер
await openOrder(chatId, {
  tokenAddress: tokenCA,
  tokenName: 'NEW_TOKEN',
  tradeAmount: user.tradeAmount,
  baseCurrency: user.baseCurrency,
  dca: { amount: 1000, frequency: '1h' }
})

// 4. Проверить PNL
const pnl = await calculateCurrentPnL(order, user)

// 5. Если убыток > 10%, закрыть
if (pnl.percentageChange < -10) {
  await closeOrder(chatId, 0, 100)
}
```

### Пример 2: Обновление Фильтров

```javascript
updateUser(userId, {
  minMcap: 10000000,
  maxMcap: 500000000,
  minLiquidity: 250000,
  slippageBps: 50,
  autoSlippage: true,
  autoSlippageMin: 30,
  autoSlippageMax: 75
})
```

### Пример 3: Добавление В Черный Список

```javascript
const user = getUser(userId)
user.blacklistedTokens.push('0x...')  // CA токена
user.blacklistedUsers.push('bad_trader')

updateUser(userId, {
  blacklistedTokens: user.blacklistedTokens,
  blacklistedUsers: user.blacklistedUsers
})
```

---

## Версия

- **API Version:** 1.0.0
- **Bot Version:** 1.0
- **Документация:** 01.11.2024
- **Последнее обновление:** 01.11.2024

---

**Дополнительная помощь:** Напишите администратору 📞
