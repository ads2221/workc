# Основные функции

Полное описание основных функций DCA Bot.

## Управление пользователями

### getUser(userId)
Получить данные пользователя из памяти.

**Параметры:**
- `userId` (Строка): ID пользователя Telegram

**Возвращает:** Объект пользователя или null

**Пример:**
```javascript
const user = getUser('123456789');
```

---

### updateUser(userId, updates)
Обновить данные пользователя.

**Параметры:**
- `userId` (Строка): ID пользователя Telegram
- `updates` (Объект): Объект с обновляемыми полями

**Возвращает:** Ничего (void)

**Пример:**
```javascript
updateUser('123456789', {
  tradeAmount: 5,
  slippageBps: 30
});
```

---

### loadUsers()
Загрузить всех пользователей из файла.

**Параметры:** Нет

**Возвращает:** Ничего (void)

**Описание:** Читает файл `users.json` и загружает данные в память.

---

### saveUsers()
Сохранить всех пользователей в файл.

**Параметры:** Нет

**Возвращает:** Ничего (void)

**Описание:** Записывает текущие данные пользователей в `users.json`.

---

### updateUserProfile(userId, profileUpdates)
Обновить профиль пользователя.

**Параметры:**
- `userId` (Строка): ID пользователя
- `profileUpdates` (Объект): Обновления профиля

**Возвращает:** Ничего (void)

---

## Управление подписками

### hasValidSubscription(userId)
Проверить наличие активной подписки у пользователя.

**Параметры:**
- `userId` (Строка): ID пользователя

**Возвращает:** Булево (true/false)

**Пример:**
```javascript
if (hasValidSubscription('123456789')) {
  console.log('Пользователь имеет активную подписку');
}
```

---

### grantSubscription(userId, method, subscriptionType, profitShareWallet)
Предоставить подписку пользователю.

**Параметры:**
- `userId` (Строка): ID пользователя
- `method` (Строка): Метод предоставления ('manual', 'payment' и т.д.)
- `subscriptionType` (Строка): Тип подписки ('full', 'trial' и т.д.)
- `profitShareWallet` (Строка|null): Кошелек для profit share (опционально)

**Возвращает:** Ничего (void)

**Пример:**
```javascript
grantSubscription('123456789', 'manual', 'full', null);
```

---

### revokeSubscription(userId)
Отозвать подписку пользователя.

**Параметры:**
- `userId` (Строка): ID пользователя

**Возвращает:** Ничего (void)

**Пример:**
```javascript
revokeSubscription('123456789');
```

---

## Управление кошельками

### createWalletFromPrivateKey(privateKey)
Создать объект кошелька из приватного ключа.

**Параметры:**
- `privateKey` (Строка): Приватный ключ в формате Base58

**Возвращает:** Объект Keypair

**Пример:**
```javascript
const wallet = createWalletFromPrivateKey('privateKeyBase58');
```

---

### validateWalletAddress(address)
Валидировать адрес кошелька.

**Параметры:**
- `address` (Строка): Адрес кошелька

**Возвращает:** Булево (true если валидный)

**Пример:**
```javascript
if (validateWalletAddress(walletAddress)) {
  console.log('Адрес валидный');
}
```

---

### convertPrivateKeyToBase58(privateKeyHex)
Конвертировать приватный ключ из hex формата в Base58.

**Параметры:**
- `privateKeyHex` (Строка): Приватный ключ в hex формате

**Возвращает:** Строка (Base58 ключ)

**Пример:**
```javascript
const base58Key = convertPrivateKeyToBase58('0x1234...');
```

---

## Управление ордерами

### addTradeToHistory(userId, tradeData)
Добавить торговлю в историю.

**Параметры:**
- `userId` (Строка): ID пользователя
- `tradeData` (Объект): Данные о торговле

**Возвращает:** Ничего (void)

---

### saveOpenOrders()
Сохранить открытые ордеры в файл.

**Параметры:** Нет

**Возвращает:** Ничего (void)

---

### loadOpenOrders()
Загрузить открытые ордеры из файла.

**Параметры:** Нет

**Возвращает:** Ничего (void)

---

## Работа с PnL

### calculateTransactionBasedPnL(openPriceData, closePriceData, tradeAmount, partialCloses, userId, closeTxHash)
Рассчитать прибыль/убыток на основе данных транзакций.

**Параметры:**
- `openPriceData` (Объект): Данные о цене при открытии
- `closePriceData` (Объект): Данные о цене при закрытии
- `tradeAmount` (Число): Сумма торговли
- `partialCloses` (Массив): Массив частичных закрытий
- `userId` (Строка): ID пользователя (опционально)
- `closeTxHash` (Строка): Хэш транзакции закрытия (опционально)

**Возвращает:** Объект с результатами PnL

---

### formatTransactionBasedPnLMessage(pnl, showProfitShare)
Форматировать сообщение PnL для отправки в Telegram.

**Параметры:**
- `pnl` (Объект): Объект PnL
- `showProfitShare` (Булево): Показывать ли информацию о profit share

**Возвращает:** Строка (отформатированное сообщение)

---

### calculateCurrentPnL(order, userSettings)
Рассчитать текущий PnL открытой позиции.

**Параметры:**
- `order` (Объект): Объект ордера
- `userSettings` (Объект): Настройки пользователя

**Возвращает:** Объект с информацией о текущем PnL

---

### formatCurrentPnLMessage(pnl)
Форматировать сообщение текущего PnL.

**Параметры:**
- `pnl` (Объект): Объект PnL

**Возвращает:** Строка (отформатированное сообщение)

---

### formatCurrentPnLInlineMessage(pnl)
Форматировать инлайн сообщение текущего PnL.

**Параметры:**
- `pnl` (Объект): Объект PnL

**Возвращает:** Строка (компактное отформатированное сообщение)

---

## Работа с фильтрами

### loadBotFilters()
Загрузить фильтры из файла.

**Параметры:** Нет

**Возвращает:** Ничего (void)

---

### checkTokenMinPriceChangeRules(caValue, potentialPriceChange, etaMinutes, tokenRules)
Проверить правила минимального изменения цены для токена.

**Параметры:**
- `caValue` (Число): Значение CA (Contract Address) или идентификатор
- `potentialPriceChange` (Число): Потенциальное изменение цены
- `etaMinutes` (Число): ETA в минутах
- `tokenRules` (Массив): Правила для токена

**Возвращает:** Булево

---

## Вспомогательные функции

### formatDuration(milliseconds)
Форматировать длительность в читаемый формат.

**Параметры:**
- `milliseconds` (Число): Длительность в миллисекундах

**Возвращает:** Строка (например "2ч 30мин")

**Пример:**
```javascript
console.log(formatDuration(9000000)); // "2ч 30мин"
```

---

### convertGMTToMoscow(gmtDateString)
Конвертировать время GMT в московское время.

**Параметры:**
- `gmtDateString` (Строка): Дата/время в GMT

**Возвращает:** Строка (время в МСК)

---

### formatLogMessage(level, message)
Форматировать сообщение для логирования.

**Параметры:**
- `level` (Строка): Уровень логирования (INFO, ERROR, WARNING и т.д.)
- `message` (Строка): Сообщение

**Возвращает:** Строка (отформатированное сообщение)

---

### getChannelMessageLink(messageId)
Получить ссылку на сообщение в канале.

**Параметры:**
- `messageId` (Число): ID сообщения

**Возвращает:** Строка (ссылка на сообщение)

---

## Управление черными списками

### removeBlockedUser(chatId)
Удалить пользователя из черного списка.

**Параметры:**
- `chatId` (Число): Telegram ID пользователя

**Возвращает:** Асинхронное действие

---

## Административные функции

### isAdminUserAction(data)
Проверить является ли действие административным действием с пользователем.

**Параметры:**
- `data` (Строка): Строка с данными действия

**Возвращает:** Булево

**Пример:**
```javascript
if (isAdminUserAction('admin_toggle_user_123')) {
  console.log('Это административное действие');
}
```

---

### isAdminUserInput(inputType)
Проверить является ли ввод административным вводом для пользователя.

**Параметры:**
- `inputType` (Строка): Тип ввода

**Возвращает:** Булево

---

## Обработка ошибок

### handleTelegramError(error, chatId, context)
Обработать ошибку Telegram.

**Параметры:**
- `error` (Error): Объект ошибки
- `chatId` (Строка): ID чата для отправки сообщения об ошибке
- `context` (Строка): Контекст ошибки для логирования

**Возвращает:** Асинхронное действие

---

## Остальные функции

### getPersistentKeyboard(isAdmin, hasAccess)
Получить основную клавиатуру бота.

**Параметры:**
- `isAdmin` (Булево): Является ли пользователь администратором
- `hasAccess` (Булево): Имеет ли пользователь доступ

**Возвращает:** Объект с конфигурацией клавиатуры

---

### lamportsToUSD(lamports)
Конвертировать Lamports в USD.

**Параметры:**
- `lamports` (Число): Количество Lamports

**Возвращает:** Асинхронное число (USD)

---

### getGasFeeOption(lamports)
Получить опцию комиссии за газ на основе количества Lamports.

**Параметры:**
- `lamports` (Число): Количество Lamports

**Возвращает:** Строка (описание опции)

---

### getBaseCurrencyMint(baseCurrency)
Получить адрес токена базовой валюты.

**Параметры:**
- `baseCurrency` (Строка): 'SOL' или 'USDC'

**Возвращает:** Строка (адрес токена)

---

### getBaseCurrencySymbol(baseCurrency)
Получить символ базовой валюты.

**Параметры:**
- `baseCurrency` (Строка): 'SOL' или 'USDC'

**Возвращает:** Строка (символ валюты)
