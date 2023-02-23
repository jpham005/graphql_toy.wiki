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
