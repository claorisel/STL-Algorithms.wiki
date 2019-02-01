[std::reverse](#reverse) <br>
[std::rotate](#rotate) <br>



### rotate
[`std::rotate`](https://en.cppreference.com/w/cpp/algorithm/rotate)
Основные определения:
```cpp
template< class ForwardIt >
ForwardIt rotate( ForwardIt first, ForwardIt n_first, ForwardIt last );
```
Возвращает итератор на элемент `first + (last - n_first)`.
Алгоритм изменяет последовательность следующим образом:
* разделяет последовательность на две части [first, n_first) и [n_first, last)
* меняет их местами, то есть получим [n_first, last) и [first, n_first)

Рассмотрим простой пример:
```cpp
std::vector<int> v{2, 4, 2, 0, 5, 10, 7, 3, 7, 1};
std::cout << "befor simple rotate left  : \n";
std::cout << v;
std::rotate(v.begin(), v.begin() + 2, v.end());
std::cout << "simple rotate left  : \n";
std::cout << v;
```
Вывод:
```sh
befor simple rotate left  : 
2 4 2 0 5 10 7 3 7 1 
simple rotate left  : 
2 0 5 10 7 3 7 1 2 4 
```
![](https://i.imgur.com/2tLOR6W.jpg)
Алгоритм `std::rotate` часто используется как вспомогательный для построения более сложных алгоритмов.
### reverse
[`std::reverse`](https://en.cppreference.com/w/cpp/algorithm/reverse)
Основное определение:
```cpp
template< class BidirIt >
void reverse( BidirIt first, BidirIt last );
```
Ещё один знакомый многим алгоритм, принимает два итератора на начало и конец последовательности. Преобразует порядок элементов в последовательности на обратный.

Пример:
```cpp
std::vector<int> v_r{1,2,3, 4, 5, 6};
std::cout << "before reverse :\n";
std::cout << v_r;

std::reverse(std::begin(v_r), std::end(v_r));
std::cout << "after reverse :\n";
std::cout << v_r;
```
Вывод:
```sh
before reverse :
1 2 3 4 5 6 
after reverse :
6 5 4 3 2 1 
```