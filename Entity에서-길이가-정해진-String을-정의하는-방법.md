# @Column 어노테이션의 length

@Column(length=30)을 사용하면 varchar(30) 으로 쿼리가 생성된다.

# @Size 어노테이션

@Size(max=50)을 사용하면 varchar(50) 으로 쿼리가 생성된다.

이 경우 Bean validation도 수행되므로 min 값도 정의할 수 있다.

> https://thorben-janssen.com/hibernate-tips-whats-the-difference-between-columnlength50-and-sizemax50/#Using_the_Columnsize50_Annotation