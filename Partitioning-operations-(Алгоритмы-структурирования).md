[std::partition](#partition) <br>
[std::partition_point](#partition_point)

### partition
[`std::partition`](https://en.cppreference.com/w/cpp/algorithm/partition)
[Основные определения:](https://en.cppreference.com/w/cpp/algorithm/partition)
```cpp
template< class ForwardIt, class UnaryPredicate >
ForwardIt partition( ForwardIt first, ForwardIt last, UnaryPredicate p );
```
В отличие от всех рассмотренных ранее алгоритмов `std::partition` имеет возвращаемый тип `ForwardIt`, то есть итератор на элемент.
`UnaryPredicate p` - функция вида:
```cpp
 bool predicate(const Type1 &a);
```
В отличие от компаратора, принимает один элемент последовательности.

Данный алгоритм используется когда нужно разбить последовательность на две части по определенному критерию.
Рассмотрим пример, необходимо разбить последовательность таким образом, чтобы слева находились все четные элементы, а справа соответственно нечетные:

```cpp
std::vector<int> v = {0,1,2,3,4,5,6,7,8,9};
std::cout << "Original vector:\n    ";
for(int elem : v) std::cout << elem << ' ';

auto it = std::partition(v.begin(), v.end(), [](int i){return i % 2 == 0;});

std::cout << "\nPartitioned vector:\n    ";
std::copy(std::begin(v), it, std::ostream_iterator<int>(std::cout, " "));
std::cout << " * ";
std::copy(it, std::end(v), std::ostream_iterator<int>(std::cout, " "));
```
Обратите внимание, `it` итератор на элемент не удовлетворяющий условию, то есть первый нечетный.

### partition_point
[`std::partition_point`](https://en.cppreference.com/w/cpp/algorithm/partition_point)
Основные определения:
```cpp
template< class ForwardIt, class UnaryPredicate >
ForwardIt partition_point( ForwardIt first, ForwardIt last, UnaryPredicate p );
```
Алгоритм работает аналогично `std::partition`, единственное отличие которое я нашла это сложность алгоритмов.
Для `std::partition` сложность 
> Given N = std::distance(first,last), <br> 1) Exactly N applications of the predicate. At most N/2 swaps if ForwardIt meets the requirements of LegacyBidirectionalIterator, and at most N swaps otherwise. <br> 2) O(N log N) swaps and O(N) applications of the predicate.

Для `std::partition_point`:
> Given N = std::distance(first, last), performs O(log N) applications of the predicate p. <br>
However, for non-LegacyRandomAccessIterators, the number of iterator increments is O(N).