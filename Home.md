Welcome to the budget_prof_mobile_v wiki! <br/>
"Менеджер личного бюджета" строится на основе двоичного дерева. <br/>
Корневой узел дерева это отрезок от 0 до 36525 дня (те порядковый номер дней от 2000-01-01 до 2100-01-01). <br/>
Два дочерних узла корня делят указанный период на 2 части, в левый узел отходит отрезок от 0 до 18262, в правый - 18262 до 36525. <br/>
Далее, построение дочерних узлов производится по тому же принципу, до отрезка длинной 1 день. <br/>
Всего log(36525) ~ 16 слоев.  <br/>
Каждый узел дерева также хранится:  <br/>
- указатели на левого и правого потомка (если они есть),  <br/>
- границы дней интервала узла (IndexSegment),  <br/>
- данные о расходах и доходах (Data),   <br/>
- "отложенная" операция над узлом (BulkOperation, заполнен если в предыдущей операции над деревом дошли до родителя узла) <br/>

Каждый запрос к менеджеру имеет временной интервал. Будем искать этот интервал двигаясь вниз по дереву и проверяя пересекается ли интервал очередного узла с искомым интервалом. Если пересекается - то обновляем потомков текущего узла (возможно в предыдущем запросе мы не спускались ниже текущего узла). Затем проверяем, содержит ли искомый интервал полностью интервал текущего узла. Если да, ниже спускаться смысла нет: <br/>
- если запрос был на изменение бюджета - производим операцию изменения на текущем узле <br/>
- если запрос на расчет доходов - забираем из текущего узла данные о доходе и расходе. <br/>

Если искомый интервал частично включает или не включает интервал текущего узла - рекурсивно обрабатываем левого и правого потомка текущего узла. После этого, при возвращении из нижних слоев дерева, производим обновление Data узла родителя из обработанных на этапе рекурсии данных потомков этого узла. <br/>

Таким образом в худшем случае, когда запрос потребует пройти все слои дерева до однодневного узла, алгоритм будет обрабатывать запрос 
за log2(кол-во_дней_в_базе) <br/>

# Структура кода
Проект состоит из 3-х частей: <br/>
* считывание запросов <br/>
* обработка запросов  <br/>
* печать результатов <br/>
cout.precision(25); - точность вывода результатов <br/>

# ReadRequests() - считывание запросов  <br/>
`vector<RequestHolder> ReadRequests(istream& in_stream = cin)` <br/>
* Принимает входной поток <br/>
* Считывает из него количество запросов <br/>
  `ReadNumberOnLine<size_t>(in_stream)` <br/>
* Считывает каждый запрос сохраняя его в вектор указателей на запросы (unique_ptr<Request>) <br/>
  `ParseRequest(request_str))` <br/>
##  ReadNumberOnLine - шаблонная, читает числа <br/>
`template <typename Number> ` <br/>
`Number ReadNumberOnLine(istream& stream) ` <br/>
##  ParseRequest- парсит строку запроса <br/>
`RequestHolder ParseRequest(string_view request_str) ` <br/>
* Считывает тип запроса <br/>
  `ConvertRequestTypeFromString(ReadToken(request_str));` <br/>
* Проверяет можно ли такой тип запроса обработать <br/>
* Создает запрос нужного типа <br/>
  `Request::Create(*request_type)`<br/>
* Снова проверяет, создан ли запрос данного типа <br/>
* Считывает данные для запроса такого типа  <br/>
  `request->ParseFrom(request_str);`  <br/>
* Возвращает считанный запрос требуемого типа. <br/>

### ConvertRequestTypeFromString - проверяет в хеш-таблице STR_TO_REQUEST_TYPE наличие типа запроса по строке <br/>
`optional<Request::Type> ConvertRequestTypeFromString(string_view type_str)` <br/>

## Вспомогательные функции чтения <br/>
### ReadToken - читает левую часть строки <br/>
`string_view ReadToken(string_view& s, string_view delimiter = " ")` <br/>
- делит строку на две части разделителем delimiter <br/>
  `const auto [lhs, rhs] = SplitTwo(s, delimiter);` <br/>
- правую отдает обратно `s = rhs;` <br/>
- левую возвращает в качестве результата `return lhs;` <br/>
### SplitTwo - делит строку на две части разделителем если возможно <br/>
`pair<string_view, string_view> SplitTwo(string_view s, string_view delimiter = " ")`<br/>
- делит строку на две части - левую и (правую или пустую) <br/>
  `const auto [lhs, rhs_opt] = SplitTwoStrict(s, delimiter);` <br/>
- вернет пару из левой части и (правой или пустой_строки) `{ lhs, rhs_opt.value_or("") };`<br/>
### SplitTwoStrict - ищет разделитель <br/>
- ищет разделитель `const size_t pos = s.find(delimiter);` <br/>
-- если не находит - возвращает саму строку и ничто`{ s, nullopt }` <br/>
-- если находит - возвращает левую подстроку и правую за разделителем <br/>
  `{ s.substr(0, pos), s.substr(pos + delimiter.length()) }` <br/>

# ProcessRequests(requests) - обработка запросов <br/>
`vector<double> ProcessRequests(const vector<RequestHolder>& requests)` <br/>
* Создает менеджера бюджета `BudgetManager manager;` <br/>
* Проходит по вектору запросов  <br/>
** если тип запроса COMPUTE_INCOME обрабатывает его, а результат добавляет в вектор ответов (responses) <br/>
`const auto& request = static_cast<const ComputeIncomeRequest&>(*request_holder);` <br/>
`responses.push_back(request.Process(manager));` <br/>
** если тип запроса изменение Бюджета - просто обрабатывает его <br/>
`const auto& request = static_cast<const ModifyRequest&>(*request_holder);` <br/>
`request.Process(manager);` <br/>
# PrintResponses(responses) - печать вектора результатов <br/>
`void PrintResponses(const vector<double>& responses, ostream& stream = cout)` <br/>

