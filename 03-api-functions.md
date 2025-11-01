# API функции

Функции для работы с внешними API сервисами.

## Получение цен

### getSolPriceUSD()
Получить текущую цену SOL в USD.

**Параметры:** Нет

**Возвращает:** Асинхронное число (цена в USD)

**Описание:** Извлекает текущую цену SOL с основного источника цен.

**Пример:**
```javascript
const price = await getSolPriceUSD();
console.log(`Цена SOL: $${price}`);
```

---

### getUSDCPriceUSD()
Получить текущую цену USDC в USD.

**Параметры:** Нет

**Возвращает:** Асинхронное число (цена в USD)

**Описание:** USDC обычно стоит $1, но функция проверяет актуальную цену.

---

### getBaseCurrencyPriceUSD(baseCurrency)
Получить текущую цену базовой валюты в USD.

**Параметры:**
- `baseCurrency` (Строка): 'SOL' или 'USDC'

**Возвращает:** Асинхронное число (цена в USD)

**Пример:**
```javascript
const price = await getBaseCurrencyPriceUSD('SOL');
```

---

### getCurrentTokenPrice(tokenMint, baseCurrency, userSettings)
Получить текущую цену токена.

**Параметры:**
- `tokenMint` (Строка): Адрес токена на Solana
- `baseCurrency` (Строка): 'SOL' или 'USDC' (по умолчанию 'SOL')
- `userSettings` (Объект): Настройки пользователя (опционально)

**Возвращает:** Асинхронный объект с полями:
  - `price` (Число): Цена токена
  - `source` (Строка): Источник цены (Jupiter, DexScreener и т.д.)
  - `priceUSD` (Число): Цена в USD

**Описание:** Получает цену токена с использованием нескольких источников с фолбеком.

**Пример:**
```javascript
const priceData = await getCurrentTokenPrice('EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v', 'SOL');
console.log(`Цена: ${priceData.price} SOL`);
```

---

### getCurrentTokenPriceFromDEX(tokenMint, baseCurrency)
Получить цену токена с DEX.

**Параметры:**
- `tokenMint` (Строка): Адрес токена
- `baseCurrency` (Строка): 'SOL' или 'USDC'

**Возвращает:** Асинхронное число (цена)

---

## Источники цен (с фолбеком)

### getPriceFromJupiterPrice(tokenMint, baseCurrency)
Получить цену с Jupiter Price API.

**Параметры:**
- `tokenMint` (Строка): Адрес токена
- `baseCurrency` (Строка): 'SOL' или 'USDC'

**Возвращает:** Асинхронное число (цена)

---

### getPriceFromDexScreener(tokenMint, baseCurrency)
Получить цену с DexScreener API.

**Параметры:**
- `tokenMint` (Строка): Адрес токена
- `baseCurrency` (Строка): 'SOL' или 'USDC'

**Возвращает:** Асинхронное число (цена)

---

### getPriceFromDexScreenerEnhanced(tokenMint, baseCurrency)
Получить расширенную информацию о цене с DexScreener.

**Параметры:**
- `tokenMint` (Строка): Адрес токена
- `baseCurrency` (Строка): 'SOL' или 'USDC'

**Возвращает:** Асинхронный объект с полной информацией о паре

---

### getPriceFromDexScreenerLivePair(tokenMint, baseCurrency)
Получить live пару данных с DexScreener.

**Параметры:**
- `tokenMint` (Строка): Адрес токена
- `baseCurrency` (Строка): 'SOL' или 'USDC'

**Возвращает:** Асинхронный объект с live данными пары

---

### getPriceFromBirdeye(tokenMint, baseCurrency)
Получить цену с Birdeye API.

**Параметры:**
- `tokenMint` (Строка): Адрес токена
- `baseCurrency` (Строка): 'SOL' или 'USDC'

**Возвращает:** Асинхронное число (цена)

---

### getPriceFromBirdeyeFallback(tokenMint, baseCurrency)
Получить цену с Birdeye как фолбек.

**Параметры:**
- `tokenMint` (Строка): Адрес токена
- `baseCurrency` (Строка): 'SOL' или 'USDC'

**Возвращает:** Асинхронное число (цена)

---

### getPriceFromGeckoTerminalFallback(tokenMint, baseCurrency)
Получить цену с GeckoTerminal как фолбек.

**Параметры:**
- `tokenMint` (Строка): Адрес токена
- `baseCurrency` (Строка): 'SOL' или 'USDC'

**Возвращает:** Асинхронное число (цена)

---

### getPriceFromRaydiumAPI(tokenMint, baseCurrency)
Получить цену с Raydium API.

**Параметры:**
- `tokenMint` (Строка): Адрес токена
- `baseCurrency` (Строка): 'SOL' или 'USDC'

**Возвращает:** Асинхронное число (цена)

---

## Котировки (Quotes)

### getPriceFromJupiterQuote(tokenMint, baseMint, baseCurrency, userSettings)
Получить цену из Jupiter Quote API.

**Параметры:**
- `tokenMint` (Строка): Адрес токена
- `baseMint` (Строка): Адрес базового токена
- `baseCurrency` (Строка): 'SOL' или 'USDC'
- `userSettings` (Объект): Настройки пользователя (опционально)

**Возвращает:** Асинхронный объект с информацией о цене и свопе

---

### getPriceFromJupiterQuoteFixed(tokenMint, baseCurrency, userSettings)
Получить цену из Jupiter Quote с фиксированной суммой.

**Параметры:**
- `tokenMint` (Строка): Адрес токена
- `baseCurrency` (Строка): 'SOL' или 'USDC'
- `userSettings` (Объект): Настройки пользователя

**Возвращает:** Асинхронный объект с результатом котировки

---

### getPriceFromJupiterQuoteV6(tokenMint, baseMint, baseCurrency)
Получить цену из Jupiter Quote API v6.

**Параметры:**
- `tokenMint` (Строка): Адрес токена
- `baseMint` (Строка): Адрес базового токена
- `baseCurrency` (Строка): 'SOL' или 'USDC'

**Возвращает:** Асинхронный объект

---

### getPriceFromJupiterQuoteV4(tokenMint, baseCurrency)
Получить цену из Jupiter Quote API v4.

**Параметры:**
- `tokenMint` (Строка): Адрес токена
- `baseCurrency` (Строка): 'SOL' или 'USDC'

**Возвращает:** Асинхронный объект

---

### getPriceFromJupiterQuoteSimple(tokenMint, baseMint, baseCurrency)
Получить простую цену из Jupiter Quote.

**Параметры:**
- `tokenMint` (Строка): Адрес токена
- `baseMint` (Строка): Адрес базового токена
- `baseCurrency` (Строка): 'SOL' или 'USDC'

**Возвращает:** Асинхронное число (цена)

---

### getPriceFromJupiterPriceV4(tokenMint, baseCurrency)
Получить цену из Jupiter Price API v4.

**Параметры:**
- `tokenMint` (Строка): Адрес токена
- `baseCurrency` (Строка): 'SOL' или 'USDC'

**Возвращает:** Асинхронное число (цена)

---

### getPriceFromJupiterPriceFixed(tokenMint, baseCurrency)
Получить цену из Jupiter Price API с фиксированным форматом.

**Параметры:**
- `tokenMint` (Строка): Адрес токена
- `baseCurrency` (Строка): 'SOL' или 'USDC'

**Возвращает:** Асинхронное число (цена)

---

### getPriceFromJupiterQuoteHighPrecision(tokenMint, baseMint, baseCurrency)
Получить цену из Jupiter Quote с высокой точностью.

**Параметры:**
- `tokenMint` (Строка): Адрес токена
- `baseMint` (Строка): Адрес базового токена
- `baseCurrency` (Строка): 'SOL' или 'USDC'

**Возвращает:** Асинхронный объект с высокоточной ценой

---

## Работа с кошельками

### getSolBalance(connection, walletPublicKey)
Получить баланс SOL кошелька.

**Параметры:**
- `connection` (Connection): Объект подключения к Solana RPC
- `walletPublicKey` (PublicKey): Публичный ключ кошелька

**Возвращает:** Асинхронное число (баланс в SOL)

---

### getTokenBalance(connection, walletPublicKey, mintAddress)
Получить баланс конкретного токена.

**Параметры:**
- `connection` (Connection): Объект подключения к Solana RPC
- `walletPublicKey` (PublicKey): Публичный ключ кошелька
- `mintAddress` (Строка): Адрес токена

**Возвращает:** Асинхронное число (баланс токена)

---

### getBaseCurrencyBalance(connection, walletPublicKey, baseCurrency)
Получить баланс базовой валюты.

**Параметры:**
- `connection` (Connection): Объект подключения
- `walletPublicKey` (PublicKey): Публичный ключ кошелька
- `baseCurrency` (Строка): 'SOL' или 'USDC'

**Возвращает:** Асинхронное число (баланс)

---

## Выполнение свопов

### executeSwap(userSettings, inputMint, outputMint, amount, isFullClosure)
Выполнить своп токенов.

**Параметры:**
- `userSettings` (Объект): Настройки пользователя (содержит privateKey, walletAddress и т.д.)
- `inputMint` (Строка): Адрес входящего токена
- `outputMint` (Строка): Адрес исходящего токена
- `amount` (Число): Количество входящих токенов
- `isFullClosure` (Булево): Является ли это полным закрытием позиции

**Возвращает:** Асинхронный объект с результатом свопа:
  - `success` (Булево): Был ли своп успешным
  - `txHash` (Строка): Хэш транзакции
  - `error` (Строка): Описание ошибки, если была

**Описание:** Основная функция для выполнения свопов. Использует Jupiter или Raydium в зависимости от настроек.

**Пример:**
```javascript
const result = await executeSwap(userSettings, tokenMint, USDC_MINT, 1, false);
if (result.success) {
  console.log(`Своп выполнен: ${result.txHash}`);
}
```

---

### executeJupiterSwap(wallet, inputMint, outputMint, amount, userSettings, isFullClosure, operationId)
Выполнить своп через Jupiter DEX.

**Параметры:**
- `wallet` (Keypair): Объект кошелька
- `inputMint` (Строка): Адрес входящего токена
- `outputMint` (Строка): Адрес исходящего токена
- `amount` (Число): Количество входящих токенов
- `userSettings` (Объект): Настройки пользователя
- `isFullClosure` (Булево): Является ли это полным закрытием
- `operationId` (Строка): ID операции для отслеживания

**Возвращает:** Асинхронный объект с результатом

---

### executeRaydiumSwap(wallet, inputMint, outputMint, amount, userSettings, isFullClosure, operationId)
Выполнить своп через Raydium DEX.

**Параметры:**
- `wallet` (Keypair): Объект кошелька
- `inputMint` (Строка): Адрес входящего токена
- `outputMint` (Строка): Адрес исходящего токена
- `amount` (Число): Количество входящих токенов
- `userSettings` (Объект): Настройки пользователя
- `isFullClosure` (Булево): Является ли это полным закрытием
- `operationId` (Строка): ID операции

**Возвращает:** Асинхронный объект с результатом

---

### executeUltraApiSwap(wallet, inputMint, outputMint, amount, userSettings, isFullClosure, operationId)
Выполнить своп через Ultra API.

**Параметры:**
- `wallet` (Keypair): Объект кошелька
- `inputMint` (Строка): Адрес входящего токена
- `outputMint` (Строка): Адрес исходящего токена
- `amount` (Число): Количество входящих токенов
- `userSettings` (Объект): Настройки пользователя
- `isFullClosure` (Булево): Является ли это полным закрытием
- `operationId` (Строка): ID операции

**Возвращает:** Асинхронный объект с результатом

---

### executeJupiterSwapStandardFallback(wallet, inputMint, outputMint, amount, userSettings, isFullClosure, operationId)
Выполнить своп через Jupiter со стандартным фолбеком.

**Параметры:**
- `wallet` (Keypair): Объект кошелька
- `inputMint` (Строка): Адрес входящего токена
- `outputMint` (Строка): Адрес исходящего токена
- `amount` (Число): Количество входящих токенов
- `userSettings` (Объект): Настройки пользователя
- `isFullClosure` (Булево): Является ли это полным закрытием
- `operationId` (Строка): ID операции

**Возвращает:** Асинхронный объект с результатом

---

### performSwapWithFallback(inputMint, outputMint, amount, userPublicKey, slippageBps)
Выполнить своп с автоматическим фолбеком.

**Параметры:**
- `inputMint` (Строка): Адрес входящего токена
- `outputMint` (Строка): Адрес исходящего токена
- `amount` (Число): Количество входящих токенов
- `userPublicKey` (Строка): Публичный ключ пользователя
- `slippageBps` (Число): Проскальзывание в bps (по умолчанию 50)

**Возвращает:** Асинхронный объект с результатом

---

## Работа с транзакциями

### checkTransactionExists(txHash)
Проверить существует ли транзакция в блокчейне.

**Параметры:**
- `txHash` (Строка): Хэш транзакции

**Возвращает:** Асинхронное булево

---

### parseTransactionData(txHash, userWalletAddress)
Разобрать данные транзакции.

**Параметры:**
- `txHash` (Строка): Хэш транзакции
- `userWalletAddress` (Строка): Адрес кошелька пользователя

**Возвращает:** Асинхронный объект с разобранными данными

---

### calculatePriceFromTransaction(txHash, tokenMint, userWalletAddress)
Рассчитать цену из данных транзакции.

**Параметры:**
- `txHash` (Строка): Хэш транзакции
- `tokenMint` (Строка): Адрес токена
- `userWalletAddress` (Строка): Адрес кошелька

**Возвращает:** Асинхронное число (цена)

---

### waitForTransactionConfirmation(txid, walletPublicKey, timeout, tokenMint, isBuyOrder)
Ожидать подтверждения транзакции.

**Параметры:**
- `txid` (Строка): ID транзакции
- `walletPublicKey` (PublicKey): Публичный ключ кошелька
- `timeout` (Число): Timeout в миллисекундах
- `tokenMint` (Строка): Адрес токена
- `isBuyOrder` (Булево): Это ли покупка

**Возвращает:** Асинхронный объект с результатом

---

### waitForTransactionResult(txid, tokenMint, walletPublicKey, timeout, isBuyOrder)
Ожидать результата транзакции.

**Параметры:**
- `txid` (Строка): ID транзакции
- `tokenMint` (Строка): Адрес токена
- `walletPublicKey` (PublicKey): Публичный ключ кошелька
- `timeout` (Число): Timeout в миллисекундах
- `isBuyOrder` (Булево): Это ли покупка

**Возвращает:** Асинхронный объект с результатом

---

### updateAllPendingTransactions()
Обновить статус всех ожидающих транзакций.

**Параметры:** Нет

**Возвращает:** Асинхронное действие

---

### getBestPriceDataFromTransactions(operationId, type, tokenMint)
Получить лучшие данные о цене из транзакций.

**Параметры:**
- `operationId` (Строка): ID операции
- `type` (Строка): Тип операции ('buy', 'sell')
- `tokenMint` (Строка): Адрес токена

**Возвращает:** Асинхронный объект с данными о цене

---

## Работа с метаданными

### getTokenMetadata(mintAddress)
Получить метаданные токена.

**Параметры:**
- `mintAddress` (Строка): Адрес токена

**Возвращает:** Асинхронный объект с метаданными

---

## Вспомогательные функции

### formatTokenAmount(rawAmount, decimals)
Форматировать количество токена в читаемый формат.

**Параметры:**
- `rawAmount` (Число): Количество в raw формате (без decimals)
- `decimals` (Число): Количество decimals токена

**Возвращает:** Число (отформатированное количество)

---

### parseTokenAmount(humanAmount, decimals)
Парсить количество токена из человеческого формата.

**Параметры:**
- `humanAmount` (Число): Количество в обычном формате
- `decimals` (Число): Количество decimals токена

**Возвращает:** Число (raw количество)

---

### formatPrecisePrice(price)
Форматировать цену с высокой точностью.

**Параметры:**
- `price` (Число): Цена

**Возвращает:** Строка (отформатированная цена)

---

### isBuyOperation(inputMint)
Определить является ли операция покупкой.

**Параметры:**
- `inputMint` (Строка): Адрес входящего токена

**Возвращает:** Булево

---

### getUltraApiErrorMessage(executeData)
Получить сообщение об ошибке из Ultra API.

**Параметры:**
- `executeData` (Объект): Данные ответа от Ultra API

**Возвращает:** Строка (описание ошибки)

---

## Автоматизация

### autoUpdateAllUsersPnL()
Автоматически обновить PnL для всех пользователей.

**Параметры:** Нет

**Возвращает:** Асинхронное действие

**Описание:** Запускается периодически для обновления текущего PnL всех пользователей.

---

### checkAndPerformAutoSOLSwap(userId, userSettings)
Проверить и выполнить автоматический своп SOL.

**Параметры:**
- `userId` (Строка): ID пользователя
- `userSettings` (Объект): Настройки пользователя

**Возвращает:** Асинхронное действие
