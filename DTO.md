# DTO, static, static block

```java
public void makeStaticBlockObject(){
    System.out.println("Data="+StaticBlock.getData()+"creating block1"); 
    // 이것은 무엇인가.. 객체 선언없이 메소드를 사용한다 ???

    StaticBlock block1 = new StaticBlock();
    System.out.println("created block1");
    System.out.println("Data="+StaticBlock.getData()+"creating block2");

    StaticBlock block2 = new StaticBlock();
    System.out.println("created block2");
}
```




