The PeoplezString is one of the main components making the PeoplezServerLib that fast. The internal structure of the string omits the use of '\0' terminating characters enabling it to grow, to shrink and even to be split into parts without a single (re)allocation. This strategy eliminates much of the overhead caused by other string implementations.

**!!! ATTENTION !!!** The internal structure not only causes a performance increase but also some unintuitive side effects when using it in multithreaded environments! Ensure to make it unique (e.g. by calling the _toUnique()_ method) before handing it over to another thread! Otherwise you could corrupt your memory and cause the string to read deallocated memory!

# Internal structure
The object contains only 4 members:
* **dataLen:** An (uint64_t) integer for the length of the string content (in bytes)
* **copies:** A pointer to an (uint64_t) integer counting the PeoplezString instances using the same content [_ref. counter_]
* **data:** A pointer to the first byte of the string content [_string content_]
* **reservedBytes:** An (uint64_t) integer for the size of the whole reserved memory (in bytes)

The two pointers (_copies_ and _data_) point to different locations inside the same allocated memory block. That reduces the number of calls to _malloc_. Figure 1 shows such a memory block. In most cases there are no spaces around the string content after the first initialization. These spaces normally arise when creating sub strings. There are no characters with special meanings (like '\0'). Thus you can fill the string with any arbitrary binary data.

_Figure 1:_
<table>
<tr><td>ref. counter</td><td>(space)</td><td>. . . . . . . . . . string content . . . . . . . . . .</td><td>(space)</td></tr>
</table>

_Listing 1:_

    class PeoplezString{
      size_t dataLen;
      COUNTER * copies;
      char * data;
      size_t reservedBytes;
    }

### COPY
When copying a string, the new string obeject reuses the memory block of the original one. To not deallocate the memory block before all references are destructed, the reference counter gets increased by one.

### SUB STRING
Making a sub string copies the original string (as described before) and changes the _data_ pointer and the _dataLen_ field to represent the region of the sub string. No (re)allocation necessary.

### SPLIT
Splitting a string into multiple parts behaves the same way as creating multiple sub strings. The split operations in the PeoplezString do a single (re)allocation because the number of sub strings is undefined. The (re)allocated memory block is only used to store the PeoplezString objects themself, not for their content.

### CONCAT
Concatenation (e.g. _Append_ or _+=_) **may** require a (re)allocation if the target string is not unique or its reserved memory block is too small.

### DESTRUCT
If the PeoplezString object is the only one using the same content, it deallocates the memory block. Otherwise it reduces the reference counter by one.


***
# Multithreading
That objects may cause problems if read and modified my multiple threads running in parallel is something most C++ developers are familiar with. This is normal behaviour for instances of non-thread-safe classes. But with the PeoplezString it' even worse: It may cause problems if you read one instance and modify another instance in multiple threads running in parallel. That's the case because several instances may share the same content.

## Example
Thread 1 starts

Thread 1 creates a PeoplezString _str1_ and a copy _str2_ of _str1_ (_str2_ = _str1_).

Thread 2 starts

Thread 1 reads deletes _str1_ while thread 2 creates a copy _str3_ of _str2_.

It may be the case that thread 1 and thread 2 both read the reference counter, thread 2 increases it locally (1 -> 2) by one and writes it back, thread 1 decreases it locally (1 -> 0) and writes it back. Now we have 2 instances sharing the same content. If any of the both (_str2_ or _str3_) gets deleted, the content gets deallocated even though there is a copy remaining. This copy may now access deallocated memory locations causing security problems.

If _toUnique_ had been called on _str2_ before thread 2 copied it, the problem would be solved.

## Conclusion

Thus be careful! And always remember to only modify a string if there is no copy of it that could be read or modified by any other thread. If you are unsure, simply call _toUnique_ on the string before the second thread can access it.

# Methods
## Constructors
### PeoplezString(size_t reservation = 0)
Creates a unique string with no content and _reservation_ bytes of preallocated space.
### PeoplezString(char const * str)
Creates a unique string with a copy of the C-String _str_ as its content.
### PeoplezString(char const * str, size_t len)
Creates a unique string with the first _len_ bytes of _str_ as its content. This constructor does **no** boundary checks on _str_. You can copy any arbitrary binary char array using this constructor. Even if it contains '\0' bytes.
### PeoplezString(std::string const & str)
Creates a unique string with the same content as _str_.
### PeoplezString(PeoplezString const & other)
Copy constructor. Increases the reference counter and make both strings non-unique.
### PeoplezString(PeoplezString && other)
Move constructor. The resulting string is unique if and only if the original string _other_ was unique.

## Operators
## Safe methods
## Unsafe methods