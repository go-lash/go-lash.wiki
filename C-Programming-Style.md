We're still figuring things out. But here is how we generally code.

module.h
```c

/// This is a documentation comment
/// describing the module data
struct Module_Data
{
    int this_is_a_variable;
    float* _private_variable;
};

typedef struct Module_data Module_data;

/// This is a documentation comment
/// describing this function
void
Module_function(Module_data);
```

module.c
```c
#include "module.h"

#define THIS_IS_A_CONSTANT 5

/// doesn't need to be prefixed with `Module_` because it's static
/// it is implicitly understood that all functions in this c file
/// are part of the Module
static int
helper_function(Module_data data, int i)
{
    data._private_variable[i] += 4.0f;
}

void
Module_function(Module_data data)
{
    // 4-space indentation
    
    if(!data.this_is_a_variable)
    {
         return;
    }

    for(int i = 0; i < data.this_is_a_variable; i++)
    {
        helper_function(data, i);
    }
}
```
