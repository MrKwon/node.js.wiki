## MongoDB란
1. 자바스크립트 문법을 사용
2. 특색이 뚜렷한 NoSQL(Not only SQL)
3. 특징
- 데이터 규칙 없이 자유로운 입력가능
- 컬렉션 간의 JOIN 불가
- Transaction 불가
- 확장성 / 가용성이 높음
- Collection(MySQL - Table), Document(MySQL - Row), Field(MySQL - Column)
4. Collection에는 MySQL과 다르게 Column 정의가 필요없음

## MongoDB의 CRUD
1. Create
```
db.[collection_name].save({ data properties });
```

2. Read
```
db.[collection_name].find({ /* 조회시 조건 properties */ } [, { /*조회할 필드 properties - 1(가져올 값) / 0(안 가져올 값)*/ } );
```

#### 조건에 사용되는 연산자 (
* ``$gt`` : greater than
* ``$gte`` : greater than and equal
* ``$lt`` : less than
* ``$lte`` : less than and equal
* ``$ne`` : not equal
* ``$or`` : or
* ``$in`` : element in array

3. Update
```
db.[collection_name].update({ /* 수정할 document 지정 */}, { $set/* 어떤 필드를 수정 할지 정하는 연산자, 없으면 객체가 통체로 바뀜*/: { /* 수정할 properties */ } });
```

4. Delete
```
db.[collection_name].remove({ /* 수정할 document 지정 */ });
```

## Mongoose란
* ODM(Object Document Mapping) - MongoDB는 Relation을 사용하지 않기 때문에 [Sequelize와 다르다].(https://github.com/MrKwon/node.js/wiki/Sequelize-Module#sequelize란), 자바스크립트와 Document(MySQL의 Relation격)을 매핑해주는 도구
* 자바스크립트(MongoDB)와 자바스크립트(Mongoose)를 매핑하는 이유는 두개가 보완적 관계이기 때문이다.
* 몽구스에는 스키마가 있다. - 스키마는 노드 서버단에서 데이터를 한번 필터링 해준다. => MongoDB에서 실수하는 것을 방지해준다.
* 몽구스의 ``populate()`` 메서드로 관계가 있는 데이터를 가져오는 것을 도와준다.