Initial class (implements StackTraceGraphTraceBean):
```
@BeanTransformation
class StackTraceGraphTraceBean1 extends StackTraceGraphTestBean {

    int field1
    @Override
    void run() {
        field1++
        step1()
        step2()
        field1++
    }

    void step1() {
        step1_1()
        field1++
    }

    void step1_1() {
        field1++
    }

    void step2() {
        field1++
    }
}
```

Plain output:
```
StackTraceGraphTraceBean1: run from StackTraceGraphTraceBean1
StackTraceGraphTraceBean1: field1: 0 --- 1
StackTraceGraphTraceBean1: step1 from StackTraceGraphTraceBean1
StackTraceGraphTraceBean1: step1_1 from StackTraceGraphTraceBean1
StackTraceGraphTraceBean1: field1: 1 --- 2
StackTraceGraphTraceBean1: field1: 2 --- 3
StackTraceGraphTraceBean1: step2 from StackTraceGraphTraceBean1
StackTraceGraphTraceBean1: field1: 3 --- 4
StackTraceGraphTraceBean1: field1: 4 --- 5
```

D3JS output:
![collapsible tree](http://cs630430.vk.me/v630430319/1a168/nZTSwJQJaYA.jpg)