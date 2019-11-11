JUnit Test Error : initializationError(org.junit.runner.manipulation.Filter)
java.lang.Exception: No tests found matching

在一个测试类中，带有@Test注解的测试方法不能是下列形式<br>
1.有返回值<br>
2.带有参数<br>
3.访问修饰符不是Public<br>
4.static静态方法<br>
5.测试类中有1,2,3,4任意形式的方法时，单独执行一个正确的测试方法时也会报同样错误<br>