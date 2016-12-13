#Czo to QueryDSL

QueryDSL to framework zwalniający nas z pisania sql-a a nawet hql-a, jest on w pełni zintegrowane ze Spring Data.

#Do czego używać

QueryDSL zwalnia nas z pisania wielu różnych i długich metod w Repozytoriach Spring Data.
Zamiast pisać metodę np. findByLastNameAndByFirstNameWhenUserIsOlderThan22 możemy napisać predykat QueryDSL lastName.contains(lastName).and(firstName.contains.(firstName)).and(age.ge(22)).

Więcej na: [https://spring.io/blog/2011/04/26/advanced-spring-data-jpa-specifications-and-querydsl/](https://spring.io/blog/2011/04/26/advanced-spring-data-jpa-specifications-and-querydsl/)

**By QueryDSL mógł działać należy wykonać "Maven Install" więcej na stronie "Przygotowania"**