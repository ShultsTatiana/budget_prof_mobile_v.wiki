# Структура запросов<br/>
## Request - это родительская структура запроса<br/>
* Содержит Type и его определение в качестве данных<br/>
    `enum class Type { COMPUTE_INCOME, EARN, PAY_TAX, SPEND}`
+ Имеет конструктор <br/>		
    `Request(Type type)`
+ Статический метод создающий указатель на запрос по его типу <br/>
    `static RequestHolder Create(Type type)`

_(виртуальное будет индивидуально для детей)_<br/>
- Виртуальный деструктор настроенный по умолчанию <br/>
    `virtual ~Request() = default;`
- И виртуальный метод парсящий строчку запроса из данных строки <br/>
    `virtual void ParseFrom(string_view input) = 0;` <br/>
<br/>
RequestHolder Request::Create(Request::Type type) через переданный Type запроса создает по средствам switch make_unique на дочерние структуры Запроса

### У Request наследуют 2-е детей: ReadRequest (читающий Бюджет) и ModifyRequest (изменяющий Бюджет)<br/>
- **ReadRequest - шаблонный тип структуры template <typename ResultType>** <br/>
   Добавляет к родителю виртуальный метод Process, который **Бюджет НЕ ИЗМЕНЯЕТ**
   но читает от туда данные и возвращает какой-то результат <br/>
    `virtual ResultType Process(const BudgetManager& manager) const = 0;`
- **ModifyRequest - возвращать ему нечего, просто структура** <br/>
   Также Добавляет к родителю виртуальный метод Process, который **ИЗМЕНЯЕТ Бюджет** <br/>
    `virtual void       Process(      BudgetManager& manager) const = 0;` <br/>
_Process - это константные методы, тк они ничего в запросе не меняют_

#### У ReadRequest один наследник - ComputeIncomeRequest
#### ComputeIncomeRequest
* Содержит в дополнении к родительскому Type две Date (from, to) <br/>
    `Date date_from = START_DATE; //2000-01-01` <br/>
    `Date date_to = START_DATE;   //2000-01-01` <br/>
- конструктор по умолчанию, создающий запрос типа COMPUTE_INCOME <br/>
    `ComputeIncomeRequest() : ReadRequest(Type::COMPUTE_INCOME) {}` <br/>
+ перегруженный родительский метод ParseFrom, записывает даты (from, to) <br/>
    `void ParseFrom(string_view input) override ` <br/>
+ перегруженный родительский метод Process, по датам (from, to) ищет прибыль <br/>
    `double Process(const BudgetManager& manager) const override` <br/>
    `// вызывает метод ComputeSum у бюджета`

#### У ModifyRequest три наследника<br/>
- EarnRequest<br/>
- PayTaxRequest<br/>
- SpendRequest<br/>

#### EarnRequest<br/>
* Содержит в дополнении к родительскому Type две Date (from, to) и income <br/>
    `Date date_from = START_DATE; //2000-01-01` <br/>
    `Date date_to = START_DATE;   //2000-01-01` <br/>
    `size_t income = 0;` <br/>
- конструктор по умолчанию, создающий запрос типа EARN<br/>
    `EarnRequest() : ModifyRequest(Type::EARN) {}` <br/>
+ перегруженный родительский метод ParseFrom, записывает даты (from, to) и income <br/>
    `void ParseFrom(string_view input) override ` <br/>
+ перегруженный родительский метод Process, по датам (from, to) и income добавляет в указанные дни распределенную прибыль <br/>
    `double Process(BudgetManager& manager) const override` <br/>
    `manager.AddBulkOperation(date_segment, BulkMoneyAdder{ daily_income });` <br/>
    `// передает AddBulkOperation структуру BulkMoneyAdder`<br/>
#### SpendRequest<br/>
* Содержит в дополнении к родительскому Type две Date (from, to) и spending <br/>
    `Date date_from = START_DATE; //2000-01-01` <br/>
    `Date date_to = START_DATE;   //2000-01-01` <br/>
    `size_t spending = 0;` <br/>
- конструктор по умолчанию, создающий запрос типа SPEND<br/>
    `SpendRequest() : ModifyRequest(Type::SPEND) {}` <br/>
+ перегруженный родительский метод ParseFrom, записывает даты (from, to) и spending <br/>
    `void ParseFrom(string_view input) override ` <br/>
+ перегруженный родительский метод Process, по датам (from, to) и income добавляет в указанные дни распределенную прибыль <br/>
    `double Process(BudgetManager& manager) const override` <br/>
    `manager.AddBulkOperation(date_segment, BulkMoneySubtractor{ daily_spending });` <br/>
    `// передает AddBulkOperation структуру BulkMoneySubtractor`<br/>
#### PayTaxRequest<br/>
* Содержит в дополнении к родительскому Type две Date (from, to) и tax <br/>
    `Date date_from = START_DATE; //2000-01-01` <br/>
    `Date date_to = START_DATE;   //2000-01-01` <br/>
    `size_t tax = 13;` <br/>
- конструктор по умолчанию, создающий запрос типа PAY_TAX<br/>
    `PayTaxRequest() : ModifyRequest(Type::PAY_TAX) {}` <br/>
+ перегруженный родительский метод ParseFrom, записывает даты (from, to) и tax <br/>
    `void ParseFrom(string_view input) override ` <br/>
+ перегруженный родительский метод Process, по датам (from, to) и tax берет в указанные дни налог с доходов <br/>
    `double Process(BudgetManager& manager) const override` <br/>
    `manager.AddBulkOperation(MakeDateSegment(date_from, date_to), BulkTaxApplier{ 1 });` <br/>
    `// передает AddBulkOperation структуру BulkTaxApplier со значением 1?????`
