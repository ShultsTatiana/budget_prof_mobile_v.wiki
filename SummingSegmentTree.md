# BudgetManager и SummingSegmentTree
## BudgetManager 
BudgetManager наследует от SummingSegmentTree как экземпляр класса SummingSegmentTree с параметрами `<double, BulkLinearUpdater>` <br/>
Конструктор BudgetManager ничего не принимает, но вызывает конструктор SummingSegmentTree с параметром DAY_COUNT (разница между START_DATE и END_DATE) <br/>
`static const Date START_DATE = Date::FromString("2000-01-01");` <br/>
`static const Date END_DATE = Date::FromString("2100-01-01");` <br/>
`static const size_t DAY_COUNT = ComputeDaysDiff(END_DATE, START_DATE);` <br/>

## SummingSegmentTree
шаблонный класс `template <typename Data, typename BulkOperation>` <br/>
- Data - будет использовано как **double **<br/>
- BulkOperation - будет использовано как **BulkLinearUpdater **<br/>
### Поля класса
- Указатель на корневой узел `NodeHolder root_` <br/>
- Указатели на узлы дерева `NodeHolder = unique_ptr<Node>` <br/>

### Публичные методы класса <br/>
#### Конструктор <br/>
`SummingSegmentTree(size_t size) : root_(Build({ 0, size })) {}`<br/>
- Принимает размер дерева сегментов <br/>
- Вызывает метод Build `static NodeHolder Build(IndexSegment segment)` <br/>

#### ComputeSum - расчет суммы <br/>
`Data ComputeSum(IndexSegment segment) const`<br/>
- Принимает отрезок дат <br/>
- Ничего не меняет в текущем дереве <br/>
- Возвращает результат Data работы метода TraverseWithQuery `this->TraverseWithQuery(root_, segment, ComputeSumVisitor{})` <br/>
-- передает в него корневой узел `root_` <br/>
-- текущий отрезок дат `segment` <br/>
-- и экземпляр класса `ComputeSumVisitor `<br/>

#### AddBulkOperation - добавить массовую операцию <br/>
`void AddBulkOperation(IndexSegment segment, const BulkOperation& operation)` <br/>
- Принимает отрезок дат и оператор **BulkLinearUpdater** <br/>
- Ничего не возвращает <br/>
- Вызывает метод TraverseWithQuery `(root_, segment, AddBulkOperationVisitor{ operation })` <br/>
-- передает в него корневой узел `root_` <br/>
-- текущий отрезок дат `segment` <br/>
-- и экземпляр класса `AddBulkOperationVisitor`, в конструктор которого передается `operation `<br/>

### Приватные методы класса <br/>
#### Build - метод-конструктор дерева <br/>
`static NodeHolder Build(IndexSegment segment)` <br/>
Создает бинарное дерево, в первом (корневом слое) которого лежит узел длинны всех дней, во втором - два узла половинной длинны, ... в последнем - узлы единичной длинной в один день по количеству дней в  <br/>
- рекурсивная функция <br/>
- два базовых случая: <br/>
-- отрезок пуст `segment.empty()` -> вернет nullptr <br/>
-- отрезок длинной в один день `segment.length() == 1` -> создаст и вернет указатель на новый узел дерева с нулевыми левым и правым соседом, и текущим сегментом (.segment = segment) <br/>
- рекурсивный случай делит текущий отрезок пополам (middle), возвращает указатель на новый узел дерева, <br/>
-- левым соседом которого будет рекурсивный вызов Build от левой части текущего отрезка `segment.left, middle`, <br/>
-- правым - вызов Build от правой части текущего отрезка `middle, segment.right`, <br/> 
-- и текущим сегментом (.segment = segment) <br/> 

#### TraverseWithQuery - <br/>
`template <typename Visitor>` <br/>
`static typename Visitor::ResultType TraverseWithQuery(const NodeHolder& node, IndexSegment query_segment, Visitor visitor)` <br/>
- Вызывается в публичных методах ComputeSum (const, return Data) и AddBulkOperation (return void)<br/>
- Шаблонный метод, сам вычисляет свой тип Visitor исходя из того, откуда был вызван  <br/>
-- `ComputeSumVisitor{}` для ComputeSum <br/>
-- `AddBulkOperationVisitor{operation}` для AddBulkOperation <br/>
- Принимает  <br/>
-- указатель на узел `node`,  <br/>
-- отрезок запроса `query_segment`,  <br/>
-- объект `visitor` типа `ComputeSumVisitor `или `AddBulkOperationVisitor` <br/>
- Рекурсивный метод, с двумя базовыми случаями: <br/>
1. когда узла нет или отрезок узла не пересекается с отрезком запроса, для любого Visitor вызывает ProcessEmpty(node), возвращая 0.0 или ничего <br/>
2. вызывает метод `PropagateBulkOperation(node)` <br/>
3. Проверяется:  <br/>
3.1. Если интервал узел входит в интервал запроса производится 2-й базовый случай <br/>
-- возвращается результат ProcessFull от `ComputeSumVisitor`или `AddBulkOperationVisitor` <br/>
3.2. Иначе рекурсивный случай: TraverseWithQuery вызывается для левого и правого соседа-потомка <br/>
-- Для `AddBulkOperationVisitor` типа `void`  <br/>
*** сначала вызывается рекурсия потомков,  <br/>
*** затем ProcessPartial для AddBulkOperationVisitor <br/>
-- Для `ComputeSumVisitorтипа` типа `Data`=double  <br/>
*** ProcessPartial вызывается для ComputeSumVisitor и в нее сразу передается рекурсия для обоих потомков <br/>

#### PropagateBulkOperation - Распространение массовой операции <br/>
`static void PropagateBulkOperation(const NodeHolder& node)` <br/>
- принимает указатель на узел <br/>
- ничего не возвращает <br/>
- для каждого из детей узла node  <br/>
-- комбинирует операцию родителя и ребенка <br/>
-- пересчитывает data ребенка в Collapse <br/>
- Затем в node записывается пустой BulkLinearUpdater `node->postponed_bulk_operation = BulkOperation()`<br/>

### Структуры/Классы класса
#### Структура узла дерева Node <br/>
- `NodeHolder left;`      // указатель на узел слева <br/>
- `NodeHolder right;`     // указатель на узел справа <br/>
- `IndexSegment segment;` // включает правую и левую границу отрезка <br/>
- `Data data;`            // double - ??? <br/>
- `BulkOperation postponed_bulk_operation;`  // отложенная массовая операция <br/>

#### Класс ComputeSumVisitor <br/>
- Класс не содержит полей, только методы <br/>
- `using ResultType = Data` <br/>
- Метод ProcessEmpty - процесс пуст <br/>
`Data ProcessEmpty(const NodeHolder&) const` <br/>
-- принимает указатель на узел, тк в расчете он не участвует - остается без названия
-- вернет значение конструктора по-умолчанию от Data (double) <br/>
- Метод ProcessFull - процесс полон <br/>
`Data ProcessFull(const NodeHolder& node) const` <br/>
-- принимает указатель на узел дерева node <br/>
-- возвращает Data data переданного в метод узла <br/>
- Метод ProcessPartial - частичный процесс <br/>
`Data ProcessPartial(const NodeHolder&, IndexSegment, const Data& left_result, const Data& right_result) const` <br/>
-- принимает указатель на узел дерева, отрезок, левый и правый результаты <br/>
-- возвращает сумму левого и правого результатов <br/>

#### Класс AddBulkOperationVisitor - объединяет операции узлов <br/>
- Содержит поле-ссылку на **BulkOperation=BulkLinearUpdater** <br/>
`const BulkOperation& operation_` <br/>
- `using ResultType = void` <br/>
- Конструктор класса принимает константную ссылку на BulkOperation, инициализирует ею operation_ <br/>
`explicit AddBulkOperationVisitor(const BulkOperation& operation) : operation_(operation) {}` <br/>
- Метод ProcessEmpty - процесс пуст <br/>
`void ProcessEmpty(const NodeHolder&) const {}` <br/>
-- принимает указатель на узел, тк в расчете он не участвует - остается без названия
-- ничего не возвращает <br/>
- Метод ProcessFull - процесс полон <br/>
`void ProcessFull(const NodeHolder& node) const` <br/>
-- Принимает указатель на узел node <br/>
-- Ничего не возвращает <br/>
-- Объединяет операцию узла node с операцией operation_ <br/>
`node->postponed_bulk_operation.CombineWith(operation_);` <br/>
-- Записывает в узел node результат схлопывания данных текущего узла и длинны его отрезка <br/>
`node->data = operation_.Collapse(node->data, node->segment);` <br/>
- Метод ProcessPartial - частичный процесс <br/>
`void ProcessPartial(const NodeHolder& node, IndexSegment) const` <br/>
-- принимает указатель на узел node и отрезок <br/>
-- ничего не возвращает <br/>
-- пересчитывает данные узла суммируя данные левого и правого узла-соседа если узлы есть <br/>
`node->data = (node->left ? node->left->data : Data()) + (node->right ? node->right->data : Data())` <br/>