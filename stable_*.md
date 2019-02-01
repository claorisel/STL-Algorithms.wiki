[std::stable_sort](#stable_sort) <br>
[std::stable_partition](#stable_partition) <br>

## `stable_*`
У некоторых алгоритмов есть версии, названия которых начинаются со `stable_`, рассмотрим их.

### stable_sort
[`std::stable_sort`](https://en.cppreference.com/w/cpp/algorithm/stable_sort)
Основные определения:
```cpp
template< class RandomIt >
void stable_sort( RandomIt first, RandomIt last );

template< class RandomIt, class Compare >
void stable_sort( RandomIt first, RandomIt last, Compare comp );
```
Определения полностью совпадают с алгоритмом `std::sort`. Аналогично `std::sort` алгоритм `std::stable_sort` возвращает отсортированную последовательность элементов. Разница в том, что `std::stable_sort` сохраняет относительный порядок равных элементов после сортировки.

Рассмотрим как это выглядит на примере:
```cpp
struct Employee
{
    int age;
    std::string name;  // поле не принимает участие в сортировке
};

//перегруженный оператор сравнения для структуры Employee, сравнение только по полю age
bool operator<(const Employee & lhs, const Employee & rhs)
{
    return lhs.age < rhs.age;
}
```

Создадим последовательность структур:
```cpp
    std::vector<Employee> v =
            {
                    {1, "1Zaphod"},
                    {2, "1Arthur"},
                    {3, "1Ford"},
                    {4, "1Ali"},
                    {5, "1Klack"},
                    {6, "1Djo"},
                    {7, "1Lue"},

                    {1, "2Zaphod"},
                    {2, "2Arthur"},
                    {3, "2Ford"},
                    {4, "2Ali"},
                    {5, "2Klack"},
                    {6, "2Djo"},
                    {7, "2Lue"},

                    {1, "3Zaphod"},
                    {2, "3Arthur"},
                    {3, "3Ford"},
                    {4, "3Ali"},
                    {5, "3Klack"},
                    {6, "3Djo"},
                    {7, "3Lue"},
            };

```
Отсортируем её с помощью `std::stable_sort`
```cpp
    std::cout << "before stable sort :\n";

    for (const Employee & e : v)
        std::cout << e.age << ", " << e.name << '\n';

    std::stable_sort(v.begin(), v.end());
    
    std::cout << "after stable sort :\n";
    for (const Employee & e : v)
        std::cout << e.age << ", " << e.name << '\n';
```
и посмотрим вывод:
```sh
1, 1Zaphod
1, 2Zaphod
1, 3Zaphod
2, 1Arthur
2, 2Arthur
2, 3Arthur
3, 1Ford
3, 2Ford
3, 3Ford
4, 1Ali
4, 2Ali
4, 3Ali
5, 1Klack
5, 2Klack
5, 3Klack
6, 1Djo
6, 2Djo
6, 3Djo
7, 1Lue
7, 2Lue
7, 3Lue
```
Элементы с одинаковыми значениями, в данном случае элементы `Employee` с одинаковым полем `age` в отсортированном векторе располагаются именно в той последовательности, в какой они были в оригинальном векторе.

Теперь для этой же последовательности посмотрим что получится если заменить `std::stable_sort` на `std::sort`:
```cpp
    std::sort(v.begin(), v.end());
    
    std::cout << "after sort :\n";
    for (const Employee & e : v)
        std::cout << e.age << ", " << e.name << '\n';
```

Вывод:
```sh
1, 3Zaphod
1, 2Zaphod
1, 1Zaphod
2, 1Arthur
2, 3Arthur
2, 2Arthur
3, 1Ford
3, 3Ford
3, 2Ford
4, 2Ali
4, 3Ali
4, 1Ali
5, 2Klack
5, 1Klack
5, 3Klack
6, 2Djo
6, 1Djo
6, 3Djo
7, 2Lue
7, 1Lue
7, 3Lue
```
Как видим элементы отсортированы, но порядок элементов с одинаковыми значениями не всегда совпадает с порядком в оригинальном векторе.

Алгоритм `std::stable_sort` работает медленнее чем `std::sort`.

### stable_partition
[`std::stable_partition`](https://en.cppreference.com/w/cpp/algorithm/stable_partition)
Определение:
```cpp
template< class BidirIt, class UnaryPredicate >
BidirIt stable_partition( BidirIt first, BidirIt last, UnaryPredicate p );
```
В отличие от своего собрата `std::partition` алгоритм `std::stable_sort` сохраняет оригинальную последовательность элементов с одинаковыми значениями.
Вернемся к примеру со структурой `Employee`
```cpp
std::vector<Employee> v =
        {
                {1, "1Zaphod"},
                {2, "1Arthur"},
                {3, "1Ford"},
                {4, "1Ali"},
                {5, "1Klack"},
                {6, "1Djo"},
                {7, "1Lue"},

                {1, "2Zaphod"},
                {2, "2Arthur"},
                {3, "2Ford"},
                {4, "2Ali"},
                {5, "2Klack"},
                {6, "2Djo"},
                {7, "2Lue"},

                {1, "3Zaphod"},
                {2, "3Arthur"},
                {3, "3Ford"},
                {4, "3Ali"},
                {5, "3Klack"},
                {6, "3Djo"},
                {7, "3Lue"},
        };
```
Выполним:
```cpp
std::stable_partition(v.begin(), v.end(), [](Employee n){return n.age>3;});
std::cout << "after stable partition :\n";
for (const Employee & e : v)
    std::cout << e.age << ", " << e.name << '\n';
```
Вывод:
```sh
4, 1Ali
5, 1Klack
6, 1Djo
7, 1Lue
4, 2Ali
5, 2Klack
6, 2Djo
7, 2Lue
4, 3Ali
5, 3Klack
6, 3Djo
7, 3Lue
1, 1Zaphod
2, 1Arthur
3, 1Ford
1, 2Zaphod
2, 2Arthur
3, 2Ford
1, 3Zaphod
2, 3Arthur
3, 3Ford
```