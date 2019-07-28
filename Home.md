### Welcome to the Payu Automatic Live Update (ALU) Client for Java wiki!

### alu-client-java version 1.0.4 (2019-07-28)
* Fix a security vulnarability issue about Jackson library

### alu-client-java version 1.0.3 (2019-01-05)
* Update to compile and build for java 8

### alu-client-java version 1.0.2 (2019-01-05)
* Update dependencies to fix possible vulnerabilities

### alu-client-java version 1.0.1 (2015-08-01)
* Bug fixes for IPN request validity check
* Added validation order to calculate the hash with fields in order

### alu-client-java version 1.0.0 (2015-05-29)
* Create payu request with OOP way
* Has capability of basic payment with cards without 3DS  
(tested, see [BasicPaymentTest.java](https://github.com/Wmedya/alu-client-java/blob/master/src/test/java/com/wmedya/payu/client/test/BasicPaymentTest.java))
* Has capability of basic payment with cards with 3DS  
(tested, see [BasicPaymentTest.java](https://github.com/Wmedya/alu-client-java/blob/master/src/test/java/com/wmedya/payu/client/test/BasicPaymentTest.java))
* Has capability of token payment
(tested, see [TokenPaymentTest.java](https://github.com/Wmedya/alu-client-java/blob/master/src/test/java/com/wmedya/payu/client/test/TokenPaymentTest.java))
* Has capability of consuming IPN request
(tested, see [ReceiveIPNTest.java](https://github.com/Wmedya/alu-client-java/blob/master/src/test/java/com/wmedya/payu/client/test/ReceiveIPNTest.java))