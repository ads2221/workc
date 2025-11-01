# Структуры данных

Полное описание всех структур данных используемых в DCA Bot.

## User (Пользователь)

Основная структура для хранения данных пользователя.

```javascript
{
  userId: String,                    // ID пользователя в Telegram

  // Основные данные
  walletAddress: String,             // Публичный адрес кошелька
  privateKey: String,                // Приватный ключ (Base58)

  // Торговые параметры
  tradeAmount: Number,               // Сумма открытия ордера
  baseCurrency: String,              // 'SOL' или 'USDC'
  useRaydium: Boolean,               // Использовать Raydium
  slippageBps: Number,               // Проскальзывание в bps
  autoSlippage: Boolean,             // Автоматическое проскальзывание
  autoSlippageMin: Number,           // Минимальное автопроскальзывание
  autoSlippageMax: Number,           // Максимальное автопроскальзывание
  useUltraApiMode: Boolean,          // Режим Ultra API
  autoAdjustTradeAmount: Boolean,    // Автокорректировка суммы

  // AutoSOL Swap
  autoSOLSwapEnabled: Boolean,       // Включен ли автосвоп SOL
  autoSOLSwapThreshold: Number,      // Порог в USD
  autoSOLSwapAmount: Number,         // Сумма для свопа в USDC

  // Отображение
  showPnLInOrders: Boolean,          // Показывать PnL в ордерах

  // Фильтры
  minMcap: Number,                   // Минимальная Mcap в USD
  maxMcap: Number,                   // Максимальная Mcap в USD
  minLiquidity: Number,              // Минимальная ликвидность в USD
  minFrequency: Number,              // Минимальная частота
  minPotentialPriceChange: Number,   // Минимальное изменение цены
  maxPotentialPriceChange: Number,   // Максимальное изменение цены
  minHolders: Number,                // Минимальное количество холдеров
  maxHolders: Number,                // Максимальное количество холдеров
  minVol24h: Number,                 // Минимальный объём за 24ч в USD
  maxVol24h: Number,                 // Максимальный объём за 24ч в USD
  maxFrequencySeconds: Number,       // Максимальный интервал в секундах

  // Правила
  mcapFrequencyRules: Array,         // Правила по Mcap и частоте
  tokenSpecificRules: Array,         // Правила для конкретных токенов
  tokenMinPriceChangeRules: Array,   // Правила для мин. изменения цены
  autoBlacklistSettings: Object,     // Настройки автоматического ч/списка
  etaAmountRules: Object,            // Правила для ETA
  tradeAmountRules: Object,          // Правила для суммы торговли

  // Подписка
  subscription: {
    active: Boolean,                 // Активна ли подписка
    type: String,                    // Тип подписки ('full', 'trial')
    startDate: Date,                 // Дата начала
    endDate: Date,                   // Дата окончания
    profitShareWallet: String|null,  // Кошелек для profit share
    profitSharePercentage: Number     // Процент profit share
  },

  // История и статистика
  openOrders: Array,                 // Открытые ордеры
  tradeHistory: Array,               // История торговли
  pnlHistory: Array,                 // История PnL

  // Чёрные списки
  blacklistedTokens: Array,          // Чёрный список токенов

  // Действия
  userActivity: Object,              // История действий пользователя
  lastActivity: Date,                // Последняя активность

  // Опции пользователя
  language: String,                  // Язык ('en', 'ru')
  timezone: String,                  // Временная зона
  notificationsEnabled: Boolean      // Включены ли уведомления
}
```

---

## Order (Ордер)

Структура для хранения информации об открытом ордере.

```javascript
{
  orderId: String,                   // Уникальный ID ордера
  userId: String,                    // ID пользователя

  // Информация о позиции
  tokenMint: String,                 // Адрес токена
  tokenSymbol: String,               // Символ токена
  baseCurrency: String,              // 'SOL' или 'USDC'

  // Данные открытия
  openTime: Date,                    // Время открытия
  openTxHash: String,                // Хэш транзакции открытия
  openPrice: Number,                 // Цена при открытии
  openPriceUSD: Number,              // Цена при открытии в USD
  openAmount: Number,                // Количество токенов

  // Параметры
  tradeAmount: Number,               // Сумма в базовой валюте
  baseCurrencyAmount: Number,        // Точная сумма БВ потраченная

  // Статус
  status: String,                    // 'open', 'closing', 'closed'
  isFullyClosed: Boolean,            // Полностью ли закрыт ордер

  // Частичные закрытия
  partialCloses: Array,              // Массив частичных закрытий

  // PnL информация
  currentPnL: Number,                // Текущий PnL в процентах
  currentPnLUSD: Number,             // Текущий PnL в USD
  realizedPnL: Number,               // Реализованный PnL
  realizedPnLUSD: Number,            // Реализованный PnL в USD

  // Метаданные
  createdAt: Date,                   // Время создания записи
  updatedAt: Date,                   // Время последнего обновления
  notes: String                      // Заметки пользователя
}
```

### Частичное закрытие (Partial Close)

```javascript
{
  closeTime: Date,                   // Время закрытия
  closeTxHash: String,               // Хэш транзакции закрытия
  percentage: Number,                // Процент закрытия (0-100)
  closePrice: Number,                // Цена при закрытии
  closePriceUSD: Number,             // Цена при закрытии в USD
  closedAmount: Number,              // Закрытое количество токенов
  pnl: Number,                       // PnL от закрытия
  pnlUSD: Number,                    // PnL в USD
  profitShare: Number|null           // Profit share, если применимо
}
```

---

## PnL (Прибыль/Убыток)

Структура для хранения информации о прибыли/убытке.

```javascript
{
  // Основные данные
  orderId: String,                   // ID ордера
  userId: String,                    // ID пользователя

  // Входные данные
  openPrice: Number,                 // Цена открытия
  closePrice: Number,                // Цена закрытия
  tradeAmount: Number,               // Сумма торговли
  quantity: Number,                  // Количество токенов

  // Результаты
  pnlPercentage: Number,             // PnL в процентах
  pnlAmount: Number,                 // PnL в базовой валюте
  pnlUSD: Number,                    // PnL в USD

  // Profit Share
  isProfitShare: Boolean,            // Использован ли profit share
  profitSharePercentage: Number,     // Процент profit share
  profitShareAmount: Number,         // Размер profit share в USD
  profitShareTx: String|null,        // Хэш транзакции profit share

  // Метаданные
  timestamp: Date,                   // Время расчета
  type: String                       // 'open', 'close', 'current'
}
```

---

## Price Data (Данные о цене)

Структура для хранения информации о цене токена.

```javascript
{
  tokenMint: String,                 // Адрес токена
  baseCurrency: String,              // 'SOL' или 'USDC'

  // Цены
  price: Number,                     // Цена в базовой валюте
  priceUSD: Number,                  // Цена в USD

  // Источник данных
  source: String,                    // Jupiter, DexScreener, Birdeye и т.д.
  confidence: Number,                // Уровень доверия (0-100)

  // Дополнительные данные
  liquidity: Number,                 // Ликвидность в USD
  volume24h: Number,                 // Объём за 24 часа
  marketcap: Number,                 // Рыночная капитализация

  // Временные данные
  timestamp: Date,                   // Время получения цены
  ttl: Number                        // Время жизни кэша в ms
}
```

---

## Swap Request (Запрос на своп)

Структура для запроса выполнения свопа.

```javascript
{
  // Основные данные
  swapId: String,                    // Уникальный ID свопа
  userId: String,                    // ID пользователя
  operationId: String,               // ID операции

  // Параметры свопа
  inputMint: String,                 // Адрес входящего токена
  outputMint: String,                // Адрес исходящего токена
  amount: Number,                    // Количество входящих токенов
  slippageBps: Number,               // Проскальзывание в bps

  // Настройки
  useUltraApi: Boolean,              // Использовать Ultra API
  useRaydium: Boolean,               // Использовать Raydium
  isFullClosure: Boolean,            // Полное закрытие позиции

  // Результат
  success: Boolean,                  // Успешно ли выполнен своп
  txHash: String|null,               // Хэш транзакции
  error: String|null,                // Сообщение об ошибке

  // Временные данные
  createdAt: Date,                   // Время создания запроса
  executedAt: Date|null,             // Время выполнения
  expiresAt: Date                    // Время истечения
}
```

---

## Mcap Frequency Rule (Правило по Mcap и частоте)

```javascript
{
  id: Number,                        // Уникальный ID правила
  name: String,                      // Название правила
  enabled: Boolean,                  // Включено ли правило

  // Условие по Mcap
  mcapCondition: String,             // 'less' или 'greater'
  mcapValue: Number,                 // Значение для сравнения

  // Требуемая частота
  frequencyValue: Number,            // Требуемое значение частоты

  // Дополнительные параметры
  createdAt: Date,                   // Дата создания
  updatedAt: Date                    // Дата обновления
}
```

---

## Token Specific Rule (Правило для конкретного токена)

```javascript
{
  id: Number,                        // Уникальный ID правила
  tokenMint: String,                 // Адрес токена
  name: String,                      // Название правила
  enabled: Boolean,                  // Включено ли правило

  // Параметры
  action: String,                    // 'allow', 'block', 'alert'

  // Условия
  minPrice: Number|null,             // Минимальная цена
  maxPrice: Number|null,             // Максимальная цена
  minMcap: Number|null,              // Минимальная Mcap
  maxMcap: Number|null,              // Максимальная Mcap

  // Дополнительные параметры
  createdAt: Date,                   // Дата создания
  updatedAt: Date                    // Дата обновления
}
```

---

## Auto Blacklist Settings (Настройки автоматического чёрного списка)

```javascript
{
  enabled: Boolean,                  // Включены ли автоматические ч/списки

  // Параметры для автоматического добавления
  maxQuickCloses: Number,            // Макс. быстрых закрытий
  timeWindow: Number,                // Временное окно в минутах
  quickCloseThreshold: Number,       // Порог в процентах

  // История
  blacklistedTokens: Array,          // Массив автоматически ч/списанных токенов
  blacklistReasons: Object           // Причины добавления в ч/список
}
```

---

## Trade Amount Rule (Правило для суммы торговли)

```javascript
{
  id: Number,                        // Уникальный ID правила
  name: String,                      // Название правила
  enabled: Boolean,                  // Включено ли правило

  // Сумма торговли
  tradeAmount: Number,               // Сумма в базовой валюте

  // Условия
  conditions: {
    minMcap: Number|null,            // Минимальная Mcap
    maxMcap: Number|null,            // Максимальная Mcap
    minLiquidity: Number|null,       // Минимальная ликвидность
    minFrequency: Number|null,       // Минимальная частота
    // ... другие условия фильтра
  },

  // Метаданные
  createdAt: Date,                   // Дата создания
  updatedAt: Date,                   // Дата обновления
  priority: Number                   // Приоритет правила (выше = выше приоритет)
}
```

---

## ETA Amount Rule (Правило для суммы по ETA)

```javascript
{
  id: Number,                        // Уникальный ID правила
  name: String,                      // Название правила
  enabled: Boolean,                  // Включено ли правило

  // ETA диапазон
  minETA: Number,                    // Минимальное ETA в минутах
  maxETA: Number,                    // Максимальное ETA в минутах

  // Сумма
  tradeAmount: Number,               // Сумма в базовой валюте

  // Метаданные
  createdAt: Date,                   // Дата создания
  updatedAt: Date                    // Дата обновления
}
```

---

## Token Min Price Change Rule (Правило минимального изменения цены)

```javascript
{
  id: Number,                        // Уникальный ID правила
  tokenMint: String|null,            // Адрес токена (null = для всех)
  name: String,                      // Название правила
  enabled: Boolean,                  // Включено ли правило

  // Параметры
  minPriceChange: Number,            // Минимальное изменение цены в %
  etaMinutes: Number|null,           // ETA в минутах (null = любое)

  // Дополнительные условия
  minMcap: Number|null,              // Минимальная Mcap
  maxMcap: Number|null,              // Максимальная Mcap

  // Метаданные
  createdAt: Date,                   // Дата создания
  updatedAt: Date                    // Дата обновления
}
```

---

## Transaction Data (Данные о транзакции)

```javascript
{
  txHash: String,                    // Хэш транзакции

  // Информация о блокчейне
  slot: Number,                      // Slot в блокчейне
  blockTime: Date,                   // Время блока
  status: String,                    // 'success', 'failed', 'pending'

  // Участники
  walletAddress: String,             // Адрес кошелька

  // Токены
  inputToken: {
    mint: String,
    amount: Number,
    decimals: Number,
    symbol: String
  },
  outputToken: {
    mint: String,
    amount: Number,
    decimals: Number,
    symbol: String
  },

  // Цена
  price: Number,                     // Цена обмена
  priceUSD: Number,                  // Цена в USD

  // Комиссии
  fee: Number,                       // Комиссия в Lamports
  feeUSD: Number,                    // Комиссия в USD

  // Метаданные
  type: String,                      // 'buy', 'sell', 'swap'
  timestamp: Date                    // Время обработки
}
```

---

## Advanced Transaction Tracker

Специальный класс для отслеживания статуса транзакций.

```javascript
class AdvancedTransactionTracker {
  // Свойства
  transactions: Map                  // Хранилище информации о транзакциях

  // Методы
  trackTransaction(txHash, metadata) // Отследить транзакцию
  getStatus(txHash)                 // Получить статус
  updateStatus(txHash, newStatus)   // Обновить статус
  removeOldTransactions()           // Удалить старые транзакции
}
```
