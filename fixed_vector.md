[[fixed_vector.h]]에 정의되어있습니다.

```
template <class T>
class fixed_vector;  
```
T는 배열 각 요소의 타입입니다.
   
   
#### 멤버 타입
```
using value_type = T;
using size_type = std::size_t;
using difference_type = std::ptrdiff_t;
using reference = value_type & ;
using const_reference = const value_type&;
using pointer = value_type * ;
using const_pointer = const value_type*;
class iterator;
class const_iterator;
using reverse_iterator = std::reverse_iterator<iterator>;
using const_reverse_iterator = std::reverse_iterator<const_iterator>;
```

***
   
## 멤버 함수
   
#### 생성 및 소멸 함수
- [(constructor)](/myyrakle/xstl/wiki/fixed_vector::constructor)
- [(destructor)](fixed_vector::destructor)
- [operator=](fixed_vector::operator=)
- [assign](fixed_vector::assign)

#### 접근 함수
- [at](fixed_vector::at)
- [operator[]](fixed_vector::operator[])
- [data](fixed_vector::data)

#### 반복자
- [begin, cbegin](fixed_vector::begin)
- [end, cend](fixed_vector::end)
- [rbegin, crbegin](fixed_vector::rbegin)
- [rend, crend](fixed_vector::rend)

#### 용량?
- [empty](fixed_vector::empty)
- [size](fixed_vector::size)

#### 수정
- [clear](fixed_vector::clear)
- [swap](fixed_vector::swap)
