## 结构体中的位段

> 在声明时，位段成员必须是int、signed int或unsigned int类型，且在成员名的后面是一个冒号和一个整数，整数规定了成员所占用的位数。

```c
struct CHAR {
  unsigned int ch   : 8;    //8位
  unsigned int font : 6;    //6位
  unsigned int size : 18;   //18位
};
struct CHAR ch1;
```

## GCC flag: `g`

> The -g flag does not affect code generation, only the symbol table and debug metadata are changed. Those do not live in the executable code section, so they won't even affect performance when the code is run outside of hte debugger.

## Variadic Macros
```c
#define LOG_INFO(format, arg...) printf("[%u]" format "\n", system_get_time(), ##arg)
```

Reference: https://gcc.gnu.org/onlinedocs/cpp/Variadic-Macros.html

## Get Process Count

```cpp
int GetProcessorCount() {
#ifdef _WIN32
  SYSTEM_INFO info;
  GetSystemInfo(&info);
  return info.dwNumberOfProcessors;
#else
  return sysconf(_SC_NPROCESSORS_ONLN);
#endif
}
```

Reference: https://github.com/martine/ninja/blob/94e5c074bb4120b0bb4f5459e50e2fe4c3bacac6/src/util.cc#L500-L508

## What is LPCTSTR?

`LPCTSTR` = L‌ong P‌ointer to a C‌onst T‌CHAR STR‌ing (Don't worry, a long pointer is the same as a pointer. There were two flavors of pointers under 16-bit windows.)

Here's the table:

* `LPSTR` = `char*`
* `LPCSTR` = `const char*`
* `LPWSTR` = `wchar_t*`
* `LPCWSTR` = `const wchar_t*`
* `LPTSTR` = `char*` or `wchar_t*` depending on _UNICODE
* `LPCTSTR` =  `const char*` or `const wchar_t*` depending on _UNICODE

Reference: http://programmers.stackexchange.com/questions/194764/what-is-lpctstr