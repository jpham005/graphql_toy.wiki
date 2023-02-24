todo: CRUD operations, aggregation opeartions, indexes, Security

## Why MongoDb?
42 intra api의 변동성, 추후 확장성. 42 intra api의 반환되는 JSON들이 nosql로 그대로 저장하기 편하다는 점.

## official docker image가 4.4버전인 문제
현재 상태에선 대부분의 기능이 4.4버전보다 전에 추가가 되어있기 때문에, 그다지 문제가 되지 않을 것으로 추정 중...

## Data Model
### Embedded Data Models (denormalized)
document안에 관련된 data들을 전부 넣는 구조. 주로 포함하는 관계나(one to one), one to many를 구현하기 위해 사용할 수 있다.<br/>
query를 줄일 수 있는 장점이 있지만, 이에 따라 document 하나가 지나치게 커질 수 있는 문제가 생긴다.
  - 포함하는 data들이 한정적인 수량을 갖거나, document를 불러올 때 대부분 가져오는 data들을 위한 model.
  - document들은 BSON(JSON의 binary 형태)의 최대 크기인 16MB의 크기 제한을 갖는다.

### Normalized Data Models (Subset Design)
각 document들이 서로 다른 collection에 있는 document의 참조를 갖는 model. 가장 흔한 경우는 id를 가지고 있는 경우가 될 수 있다.<br/>
Embedded로 처리하기엔 data가 너무 많은 경우 사용을 고려하면 좋다. $lookup과 $graphLookup을 통해 join을 수행할 수 있다.

다른 document의 참조만 갖는 것이 아니라, 자주 불러오는 부분만 포함시킬 수도 있다. 이러한 형태를 사용하는 경우, 최대한 join을 수행하지 않는 순서로 설계를 하는 것이 중요하다.

- 42 intra에서도, api에서 주는 JSON의 형태들이 위의 두 형태를 적절히 섞어 주고 있다. 잘 모르겠으면 그대로 저장하는 것도 방법이 될 수 있을 듯.

## ODM
MongoDb의 ORM이다. 하는 역할은 비슷하다고 보면 된다.

  - mongoose, prisma등 여러 사용할 수 있는 ODM들이 있지만, 결국 app 단계에서 작동하는 것들이라 본질적으로 MongoDb 자체를 설정하는 수준의 효과는 없고, nosql을 쓰는 의미를 많이 줄인다고 생각하여 사용하지 않는 것을 고려하고 있다.
  - 42stat의 경우, db에 write하는 app과 read하는 app이 분리가 되어있기 때문에, read하는 쪽에선 사용하는 것도 괜찮을 것으로 생각이 된다. 다만, MongoDb 자체 기능과, ODM의 기능 모두 공부해야 하는 어려움이 있다.
  - nestjs를 공부하면서, ODM없이 사용하는 것이 nestjs에 맞는 활용이라고 할 수 있을지 애매하다는 생각이 들었다. ODM을 사용하지 않으려는 가장 큰 이유는 save할 경우, mongoose로 정의한 schema에 해당하는 부분만 저장된다는 것. 단, backend에서 새로 어떤 데이터를 저장하는 경우, schema에 해당하지 않는 추가적인 데이터까지 저장해야 할 진 잘 모르겠다.
    - 우선 mongodb에 연결하는 부분부터 적절하게 관리할 수 있을지 애매하단 생각이 들었다.

## Replication
### replication?
db가 unavailable한 상태가 되는 경우를 대비하여, 복제본을 미리 만들어두고 필요한 경우 사용하는 것.<br/>
replica set을 구성하여 사용한다.

- replica set에 새 요소가 추가되었을 경우 동기화를 할 수 있으므로, 굳이 처음부터 설정할 필요는 없다. Production때 잘 신경쓰자.
- Election: Primary가 unavailable한 경우, 새 Primary를 결정하는 과정.
- 실패 시 rollback: Secondary가 복사하기 전에 Primary가 write operation을 실패한 경우, Primary를 rollback하는 것.

### replica set
mongod 프로세스의 집합. Primary와 Secondary로 이루어진다.
  - Arbiter를 통해 vote만 하는 Secondary를 만들 수 있다.

#### Primary
유일하게 write operation이 진행되는 replica set의 요소.<br/>
write operation들을 Primary의 oplog에 저장한다. Secondary가 이를 복사하여 각자 data set에 동일한 operation을 수행하도록 한다.

read operation은 replica set의 모든 요소에서 가능하지만, 기본적으로 Primary에서 수행하도록 되어있다.<br/>
Read Preference를 설정하여 이를 바꿀 수 있다.

replica set은 항상 단 하나의 Primary 요소를 갖고, Primary가 unavailable해지면, replica set election을 수행하여 새 Primary를 정한다.
  - replica set의 규모가 커질수록 election이 진행되는 과정이 중요하겠지만, 현재 프로젝트에선 3개의 요소만 있을 예정이므로 고려하지 않을 것.

#### Secondary
Primary data set의 사본을 유지하기 위해 비동기적으로 Primary의 oplog에 따라 operation들을 수행한다.

#### Oplog
db의 data를 수정하는 모든 operation들의 기록들을 저장하는 capped collection 이다.
  - capped collection은 최대 크기가 정해진 collection을 의미한다. FIFO 형태로 덮어쓴다.

oplog의 최대 크기나, 삭제 주기를 설정할 수 있다.

#### architecture
PSS (Primary - Secondary - Secondary), PSA (Primary - Secondary - Arbiter) 가 최소의 구조가 될 수 있다.<br/>
필요한 경우, 최대 7개의 vote 가능한 요소와, 최대 50개의 요소를 가질 수 있다.