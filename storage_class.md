```c
// Declaring a variable
<storage_type> <data_type> <variable_name>;

auto int x;
```

- variable_name -> place holder to memory location
- data_type -> specify how the binary data is read
- storage_type -> defines default value, scope, visibility & lifetime of a data

Default Value -> determine when a data is auto assigned if variable is not initialized <br>
Scope -> determine the region of a program the variable is available to use  <br>
Visibility -> determine the accessability of a variable in the scope  </br>
Life time -> determines how long the variable remains in memory   </br>

### STORAGE CLASS
1. auto
2. extern
3. static
4. register


#### auto (automatic storage):
all variables are by default has ```auto``` storage type, all called local variable

- default value: no default value initialization, hold garbage value (left over bits in memory)
- scope: only with in declared block or function
- visibility: only with in the scope
- lifetime: created while entering block and destroyed upon exit


#### extern:
```c
extern int alpha;

// extern - simply means the variable 'alpha' is defined somewhere else, not in this scope
// this also specify, 'alpha' is a global variable

// idea of extern, is to share a global variable b/w multiple source files
```
- default value: zero (`0` for integers/floats, `NULL` for pointers) if not explicitly initialized
- scope: has file scope (from the line it's declared till end of file)
- visibility: across the entire program by using extern in other files
- lifetime: created when program starts and destroyes when it ends

```c
/* fileA.c */
int move_size = 50;    // global variable

void useless_func() {
    return 30;
}


/* fileB.c */
extern int move_size;  // promises compiler, move_size is definied somewhere

extern void useless_func();  // extern applied to function


/* fileC.c */
void swap_allocation_size() {
    extern int move_size;   // scope restricted only within the file

    for (int i = 0; i < move_size; i++>);
}
```


#### static:
applicable to local & global variable and functions

when applide to local variable,
- default value: zero (0 for int, 0.0 for float, NULL for pointers) if not explicitly initialized
- scope: only with in declared block or function
- visibility: only with in the scope
- lifetime: created while entering the block for first time and destroyed only when the program ends

when applied to global variable/function,
- default value: Zero (0 / NULL) for global variables (not applicable to functions)
- scope: accessible from the line of declaration to the end of that .c file
- visibility: restricted only to the file, other files cannot access even using ```extern```
- lifetime: throughout the entire lifetime of the program

```c
// static applied to local variable
void freq_calc() {
    static int fun_cal_count =  0;    // executed only first time entering function

    fun_cal_count++;           // upoin further call to function, the valus is remembered and updated
}


// static applied to global variable/function
/* fileD.c */
static int move_size = 500;       // can't access with other files using extern due to static

static void stupic_func() {       // this func is visiable only within the file
    return 10;
}    
```


#### register:
request compiler to keep the variable in the CPU's register instead of RAM </br>
Use case: applied to a variable that require quick access </br>
applicable to local and formal variables </br>
can't able to access address of register variable (pointer usage is restricted)

- default value: no default value initialization, hold garbage value (left over bits in memory)
- scope: only with in declared block or function
- visibility: only with in the scope
- lifetime: created while entering block and destroyed upon exit


#### SUMMARY
![storage_class_summary](resources/storage_class.png)