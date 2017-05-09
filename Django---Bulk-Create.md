금주 [벤처창업웹프로그래밍2] 수업의 과제는 Django의 bulk_create() 메소드에 대한 포스팅을 하는 것이다.
나는 이 글에서 bulk_create 메소드에 대해 설명하고 Flask로 개발한 경험을 바탕으로 해당 메소드의 활용 가능성을 정리해보고자 한다.

bulk_create를 처음 본 순간, 메소드 이름으로부터 어떤 역할을 할지 유추할 수 있었다. 보통 벌크(bulk)라고 하면 대량으로 무언가 하는 느낌이고, bulk_create라고 하면 대량으로 어떤 오브젝트를 생성한다는 의미가 아닐까?

보통 이렇게 대량으로 어떤 오브젝트를 생성한다고 하면, 가장 대표적으로 테스트를 위해 더미 데이터를 생성하는 경우다. 기존 Flask에서는 해당 기능을 내가 직접 스크립트로 구현해서 작업했었다. 먼저, bulk_create()가 어떤 메소드인지 정확히 알아보자.

# Bulk Create 란 무엇인가?

bulk_create()¶

bulk_create(objs, batch_size=None)¶
This method inserts the provided list of objects into the database in an efficient manner (generally only 1 query, no matter how many objects there are):