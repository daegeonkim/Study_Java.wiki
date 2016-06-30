# passByValue
```java
public void callPassByValue(){
    int a =10;
    String b ="b";
    Member_DTO member = new Member_DTO("Sangmin");
    passByValue(a,b,member); // << 메소드안에서 메소드를 부른거아닌가..? 다른 의미가 또있나 ..
    System.out.println("callpassbyValuye method result !!");
    // callpassbyValue 에서 선언한 a,b member 값을 전달했으나 원래값(메소드안에서 선언하는값)을 출력하는데 의미가있는건가 ??
    System.out.println("a="+a);
    System.out.println("b="+b);
    System.out.println("member.name="+member.name);
}
	
public void passByValue(int a, String b, Member_DTO member){
    a= 20;
    b= "z";
    member =new Member_DTO("Singchoon");
    System.out.println("passByValye method result !!!");
    System.out.println("a="+a);
    System.out.println("b="+b);
    System.out.println("member.name="+member.name);
}
```
