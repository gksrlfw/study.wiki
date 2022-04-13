typeorm


# Transaction
## typeorm-transactional-cls-hooked 패키지
typeorm 에서 제공하는 트랜잭션은 propagation 을 지원하지 않습니다. 따라서 타 service 의 메서드를 호출하면 트랜잭션이 원하는대로 동작하지 않을 수 있습니다.

https://github.com/odavid/typeorm-transactional-cls-hooked 을 이용하면 트랜잭션을 전파할 수 있습니다.

하지만 위 패키지는 cls-hooked 를 이용합니다. cls-hooked 는 현재 experimental 기능으로 프로덕션에서 사용할 수 있을지 테스트해봐야 합니다.
(성능 이슈가 있는것으로 보입니다. https://github.com/bmeurer/async-hooks-performance-impact)

db connection 하나로 유지: https://kay0426.tistory.com/60

# Test
## typeorm-test-transactions 패키지
typeorm 에서는 테스트용으로 롤백을 위한 기능을 지원하지 않습니다. 따라서 실제로 save, delete 하면서 disk 에 쓰고 지우거나 transaction 을 이용하여 롤백해야 합니다.

https://www.npmjs.com/package/typeorm-test-transactions 을 이용하면 수동으로 데이터를 지우거나 transaction 을 생성할 필요없이 롤백할 수 있습니다. 내부적으로 typeorm-transactional-cls-hooked 의 @transactional 을 사용하고 있지만 테스트 환경이므로 사용해도 될것같습니다.

위 패키지에서 runInTransaction 함수는 connection name 을 받지 않습니다. runInMultiConnectionTransaction 은 connection name 배열을 받지만 동작하지 않았습니다. (Why..?)

connection name 을 받을 수 있도록 patch-package 로 수정하여 사용해야합니다.

# private member
https://github.com/typeorm/typeorm/issues/3548

