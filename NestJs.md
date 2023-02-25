## apollo vs yoga
apollo는 nestjs에서, yoga는 yoga쪽에서 호환성을 맞춰놓은듯...<br/>
apollo를 사용하려 했지만, apollo의 업데이트를 nestjs에서 반영하지 않아 deprecated 패키지가 yoga에 비해 훨씬 많았다.<br/>
yoga의 경우, error 관련 패키지만 deprecated였고, 다른 부분들은 문제가 되지 않았기 때문에, yoga를 사용하는것으로 결정했다.<br/>
단, 추후 업데이트 되는 것을 보고, apollo로 넘어갈 수 있을 듯 하다...

### Resolvers
graphql operation(query, mutation, subscription)을 data로 바꿔주는 절차를 제공한다.<br/>
이를 통해 schema에 정의된 형태로 data를 반환해준다.

### Code first
schema를 직접 작성하지 않고, typescript decorator들을 통해 @nestjs/graphql 패키지가 metadata들을 가져오고, schema를 자동 생성해준다.
  - resolver를 통해 만드는 것.

typescript decorator들의 제약으로 인해, 직접 @Field등의 graphql용 decorator들이 필요하게 된다.

@Field는 모두 graphql type이어야 하므로, 이를 typescript와 호환시키는 과정이 필요하다.
  - @Field는 type function을 받아, typescript type만으론 graphql type을 특정할 수 없는 경우를 처리한다.
    - number를 Int나 Float로 바꾸는 경우
    - array의 요소 타입

@Resolver나 @Query에 제공하는 type function들(ex. (_of: any) => Author) 또한 graphql schema를 만들기 위해 nest 내부적으로 사용된다.

### test

#### Accessing generated Schema
HTTP listener 없이, graphql object를 가져와서 query를 실행할 수 있다.


## Mongoose
nestjs에서 제공하는 ORM(ODM)과의 연계되는 decorator들을 사용해서 db에 접근한다.<br/>
DefinitionsClass를 통해, decorator가 처리하지 못하는 경우도 설정할 수 있다.

### @Schema(graphql의 그것과 다르다...)
class를 Schema라고 명시한다. 이름 + s를 붙인 이름의 collection을 사용한다.<br/>
인자로 [Schema option](https://mongoosejs.com/docs/guide.html#options) object를 넣을 수 있다.

### @Prop
document의 property를 정의한다. Schema Types(mongoose의 type)을 따로 정의하지 않아도 typescript의 metadata reflection을 통해 기본적인 타입들은 호환이 된다.<br/>
단, array나 중첩 object같은 복잡한 타입들은 직접 명시를 해줘야 한다.
  - graphql에서 설정하던 것과 비슷한 맥락인듯.
  - reflect는 javascript에도 있는 기능이다. 이를 typescript에서 metadata를 제공하는 용도로(컴파일하면 type 정보가 모두 없어지기 때문에) 사용하고, 여기에 netjs에서 추가로 구현을 더 해놓은 부분도 있다.

인자로 [SchemaType options](https://mongoosejs.com/docs/guide.html#options) object를 넣을 수 있다.

관계를 표현하기 위해서도 사용한다.

raw definition을 넣을 수 있다. 필요한 경우 중 하나는 nested object지만 class로 표현되지 않는 상황이 있다.
  - 하지만 되는 것을 떠나서 이렇게 하는게 맞는진 의문이 든다.

### Population
Schema를 정의할 때, type에 ref를 명시해서 관계를 알려줄 수 있다. 그리고 이를 통해 population을 수행하여 다른 document에서 데이터들을 가져올 수 있다.
  -  단, 이러면 graphql과 엮어 쓸 경우, ref가 명시된 field를 무조건 가져와서, 다시 다른 document를 조회해야 하는 일이 생긴다.