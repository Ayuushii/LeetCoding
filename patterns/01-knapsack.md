# 0/1 Knapsack


### Questions

<details>
<summary>Identification of this Pattern</summary>
- Pattern covers problems where you include/exclude an item to find an optimal solution (min/max)
- Unbounded knapsack - supply of items is unlimited
- Fractional Knapsack is Greedy - _**Link to that**_

</details>

<details>
<summary>[0/1 Knapsack Problem](https://www.geeksforgeeks.org/problems/0-1-knapsack-problem0945/1) - Given list of items with their values and weights and a bag with weight W, choose items to fill in the bag such that profit is maximised.</summary>
- We need **BASE CONDITION + CHOICE DIAGRAM**

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W3FHAKR3%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T163907Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGrEGwS4LlCmiV%2BsF8nXJrIQDEIaiq5PwppIg8upsWnmAiEAsEDPHHrBBjmnnR5SLqh9AOIfhYXMYQyW3IjVAWkN%2FX4qiAQIgf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDGVhVJVrmCUbECeVWSrcAxeODRKp3qrurUF3XdNshVeZXW960WKhsIMhtin%2Benrec9dQmk1i4tCjwx%2BQSo3h83tpZ2W%2BDpbDuBXJoW90sEQ5ElmaK0vfLKkN8pIf%2Fsufu8UQsmczWWn5%2FMZssTx%2B6qQHnZfLTHbD3RRoOlxL2OflAIqp9ZJ4pQ7Z5UpyuX5OHJdkgNqer7OdCKM0T3x0uRw2KPwenCjXpiT8f%2BtuDhk8vpDE8X4xkjrIca0wwwDSfIvkqfW9mScV5wuyolRW%2BACKEVrGd9YhZHXRdUEDRPyNmlnuBjJwtl2Th83VKqT78zq2mZnTlA48Ey5kG9NvxK7QyqlOhA8heookKwhTNQmvnoBwThoKYVqn2%2Fk%2F7sNqI6ufnWA6Tv2YS8QOo8t4Y%2Fc%2Bx13gNLq9JJl4sXurs0ZmE0NA6i9oPRjx4vzAiesS%2F9vo1NB3L9wVQUp03DE40tGfu9%2B%2BxfMeCG0abcUCeGdFocLfz6eQO1q3KDMWL1PILUiiepC07EcKRlK4vGKRVViFMs6r1aujT6fL0co1sgBhAQnosyEGS12IwDW9rR%2B7MD2oCf%2FiaLZm8DY7JK1IIhyj3L8LAICqlx0Mr3wV4GCnZb0N4vfOHHY%2FJwRnSfwh0JbXI1GY8nmsYrAlMNrNy9gGOqUBFGZLdIgP4j74Yv0ckImWEDK4td%2BXFKrV2a4%2BzAjv%2BhhCljeZ7NTdJe%2FSk0%2BRbTj2ck%2BRXwNHe8BlXUV%2FnYNfnez4Qv0l7717jvVbpt0tS%2Bzvhd%2FXdOuaaq29uGZpdtnrRp5UopcbXFHeanSiy6R5yKjK1qZ%2FRZq9O7CfvkSDmsQ1ivMrRdXVJWkhhP4oE3o9zeNIhdQJ4aNzWQ5u4OZVDb%2FaJvSM&X-Amz-Signature=6e376eb94352331dfd84d981da8c3165bb45227bd9de3bf2d7ea66e2ec9ebdb1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W3FHAKR3%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T163907Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGrEGwS4LlCmiV%2BsF8nXJrIQDEIaiq5PwppIg8upsWnmAiEAsEDPHHrBBjmnnR5SLqh9AOIfhYXMYQyW3IjVAWkN%2FX4qiAQIgf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDGVhVJVrmCUbECeVWSrcAxeODRKp3qrurUF3XdNshVeZXW960WKhsIMhtin%2Benrec9dQmk1i4tCjwx%2BQSo3h83tpZ2W%2BDpbDuBXJoW90sEQ5ElmaK0vfLKkN8pIf%2Fsufu8UQsmczWWn5%2FMZssTx%2B6qQHnZfLTHbD3RRoOlxL2OflAIqp9ZJ4pQ7Z5UpyuX5OHJdkgNqer7OdCKM0T3x0uRw2KPwenCjXpiT8f%2BtuDhk8vpDE8X4xkjrIca0wwwDSfIvkqfW9mScV5wuyolRW%2BACKEVrGd9YhZHXRdUEDRPyNmlnuBjJwtl2Th83VKqT78zq2mZnTlA48Ey5kG9NvxK7QyqlOhA8heookKwhTNQmvnoBwThoKYVqn2%2Fk%2F7sNqI6ufnWA6Tv2YS8QOo8t4Y%2Fc%2Bx13gNLq9JJl4sXurs0ZmE0NA6i9oPRjx4vzAiesS%2F9vo1NB3L9wVQUp03DE40tGfu9%2B%2BxfMeCG0abcUCeGdFocLfz6eQO1q3KDMWL1PILUiiepC07EcKRlK4vGKRVViFMs6r1aujT6fL0co1sgBhAQnosyEGS12IwDW9rR%2B7MD2oCf%2FiaLZm8DY7JK1IIhyj3L8LAICqlx0Mr3wV4GCnZb0N4vfOHHY%2FJwRnSfwh0JbXI1GY8nmsYrAlMNrNy9gGOqUBFGZLdIgP4j74Yv0ckImWEDK4td%2BXFKrV2a4%2BzAjv%2BhhCljeZ7NTdJe%2FSk0%2BRbTj2ck%2BRXwNHe8BlXUV%2FnYNfnez4Qv0l7717jvVbpt0tS%2Bzvhd%2FXdOuaaq29uGZpdtnrRp5UopcbXFHeanSiy6R5yKjK1qZ%2FRZq9O7CfvkSDmsQ1ivMrRdXVJWkhhP4oE3o9zeNIhdQJ4aNzWQ5u4OZVDb%2FaJvSM&X-Amz-Signature=39a109a4c25523393509d4ae934c8fd85f78004e8f8f6abf09b926ae5ae2027a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W3FHAKR3%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T163907Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGrEGwS4LlCmiV%2BsF8nXJrIQDEIaiq5PwppIg8upsWnmAiEAsEDPHHrBBjmnnR5SLqh9AOIfhYXMYQyW3IjVAWkN%2FX4qiAQIgf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDGVhVJVrmCUbECeVWSrcAxeODRKp3qrurUF3XdNshVeZXW960WKhsIMhtin%2Benrec9dQmk1i4tCjwx%2BQSo3h83tpZ2W%2BDpbDuBXJoW90sEQ5ElmaK0vfLKkN8pIf%2Fsufu8UQsmczWWn5%2FMZssTx%2B6qQHnZfLTHbD3RRoOlxL2OflAIqp9ZJ4pQ7Z5UpyuX5OHJdkgNqer7OdCKM0T3x0uRw2KPwenCjXpiT8f%2BtuDhk8vpDE8X4xkjrIca0wwwDSfIvkqfW9mScV5wuyolRW%2BACKEVrGd9YhZHXRdUEDRPyNmlnuBjJwtl2Th83VKqT78zq2mZnTlA48Ey5kG9NvxK7QyqlOhA8heookKwhTNQmvnoBwThoKYVqn2%2Fk%2F7sNqI6ufnWA6Tv2YS8QOo8t4Y%2Fc%2Bx13gNLq9JJl4sXurs0ZmE0NA6i9oPRjx4vzAiesS%2F9vo1NB3L9wVQUp03DE40tGfu9%2B%2BxfMeCG0abcUCeGdFocLfz6eQO1q3KDMWL1PILUiiepC07EcKRlK4vGKRVViFMs6r1aujT6fL0co1sgBhAQnosyEGS12IwDW9rR%2B7MD2oCf%2FiaLZm8DY7JK1IIhyj3L8LAICqlx0Mr3wV4GCnZb0N4vfOHHY%2FJwRnSfwh0JbXI1GY8nmsYrAlMNrNy9gGOqUBFGZLdIgP4j74Yv0ckImWEDK4td%2BXFKrV2a4%2BzAjv%2BhhCljeZ7NTdJe%2FSk0%2BRbTj2ck%2BRXwNHe8BlXUV%2FnYNfnez4Qv0l7717jvVbpt0tS%2Bzvhd%2FXdOuaaq29uGZpdtnrRp5UopcbXFHeanSiy6R5yKjK1qZ%2FRZq9O7CfvkSDmsQ1ivMrRdXVJWkhhP4oE3o9zeNIhdQJ4aNzWQ5u4OZVDb%2FaJvSM&X-Amz-Signature=9ed8c341a48099d3f5b1ebf8b09c5d4e15a3ad12c71250c015a7a461928bb7b1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZUTLLKG7%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T163907Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIBGCBi%2F9OXrn1%2FwYrLLvgMBWMNH%2B0tLNu%2Ba%2FB4Q118d%2BAiBIivVeG87EFY6TEKhrrqiP%2FIhENIsiqnuxruvswgwWMSqIBAiB%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMknjnel%2FUypS8V%2BAtKtwD5uZT3rD6lJdlIPM30ydK8enF%2Fx76f6DE01lLnsjmbUJl39NNxi31y9z4egTGb4ovGJ0wHKUkj%2B%2F%2BKt6OswvPkGhkvIi%2BEy2eBc5Z65pm9NIxyxW73l2ZdpQGktds%2BAvavdVJFbBtty6wBgXqegmCy8FL5SBbapYePZZRGOpdFYXqYbayJebOfoKSF3UDj%2BPOGzjvAGe7XQf8LAuuxi9z758N2sDK5OBOVABJ7okux3lScuIX30EDn5B%2Fkcj3XaMVWnvvfeGCb2l0H8NgDrltrhF4qGJBpM%2BDFRCwW%2F5Ij%2FDw5V8M45sqHZ2fmOOmPcUFsG8%2B2eXss7Rwzhm%2BWeEj%2FDOxbuNm4gWcp469ahUiUfi63MmnjTJJAK%2Fq%2F5vsZvb%2FPSzkPY%2BxSiHtSncmRe6Jy%2FiQNtEbF0QFVDaAkKArt7g9zECx0X02BV5K8XJbWMKB%2FLRIv9gqNcmxV2E7C1KvcYwu5hP0CweTcvIgPRNLzfkOXilcGzxT14rtExUtQSXUCXsN6WrxNb%2Bhv4ETLTmv%2FZ%2FO5jSnRXwAHCK6kypqq3KSGnJ7BTbdxnyTm10ep2Huqd4%2FEjfimFdcRfTa7bQTNcXuaE4vmmr3kMN55tirruwQ0FvhVDnPmZUD9w8w%2Bc3L2AY6pgHlPnUtN%2BkY5LuunaS5SP2f0%2FaVhZCz%2BHZ8HyjPAnai318NZ9KI7nWBLGd0XNPiMN9YepyG%2B6vMJss9Sx7DoF3gelqlFoouJ1aOA72KV2vRwHfzSo8nptpem%2BpfzGwdyDXHC4620jKOv3kDLU%2FqCTLpmRtyF%2FwbE4qmbEltdlAuYjvP4QQh9DgHh6KUqcRAGJ77GbFEzy9SjfoPWY6ZYGKAdD9DeLOR&X-Amz-Signature=8dc6f05937a9ca45e10229a96a21150a7d1f0285f44a4459ac99fd07058106b4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZUTLLKG7%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T163907Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIBGCBi%2F9OXrn1%2FwYrLLvgMBWMNH%2B0tLNu%2Ba%2FB4Q118d%2BAiBIivVeG87EFY6TEKhrrqiP%2FIhENIsiqnuxruvswgwWMSqIBAiB%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMknjnel%2FUypS8V%2BAtKtwD5uZT3rD6lJdlIPM30ydK8enF%2Fx76f6DE01lLnsjmbUJl39NNxi31y9z4egTGb4ovGJ0wHKUkj%2B%2F%2BKt6OswvPkGhkvIi%2BEy2eBc5Z65pm9NIxyxW73l2ZdpQGktds%2BAvavdVJFbBtty6wBgXqegmCy8FL5SBbapYePZZRGOpdFYXqYbayJebOfoKSF3UDj%2BPOGzjvAGe7XQf8LAuuxi9z758N2sDK5OBOVABJ7okux3lScuIX30EDn5B%2Fkcj3XaMVWnvvfeGCb2l0H8NgDrltrhF4qGJBpM%2BDFRCwW%2F5Ij%2FDw5V8M45sqHZ2fmOOmPcUFsG8%2B2eXss7Rwzhm%2BWeEj%2FDOxbuNm4gWcp469ahUiUfi63MmnjTJJAK%2Fq%2F5vsZvb%2FPSzkPY%2BxSiHtSncmRe6Jy%2FiQNtEbF0QFVDaAkKArt7g9zECx0X02BV5K8XJbWMKB%2FLRIv9gqNcmxV2E7C1KvcYwu5hP0CweTcvIgPRNLzfkOXilcGzxT14rtExUtQSXUCXsN6WrxNb%2Bhv4ETLTmv%2FZ%2FO5jSnRXwAHCK6kypqq3KSGnJ7BTbdxnyTm10ep2Huqd4%2FEjfimFdcRfTa7bQTNcXuaE4vmmr3kMN55tirruwQ0FvhVDnPmZUD9w8w%2Bc3L2AY6pgHlPnUtN%2BkY5LuunaS5SP2f0%2FaVhZCz%2BHZ8HyjPAnai318NZ9KI7nWBLGd0XNPiMN9YepyG%2B6vMJss9Sx7DoF3gelqlFoouJ1aOA72KV2vRwHfzSo8nptpem%2BpfzGwdyDXHC4620jKOv3kDLU%2FqCTLpmRtyF%2FwbE4qmbEltdlAuYjvP4QQh9DgHh6KUqcRAGJ77GbFEzy9SjfoPWY6ZYGKAdD9DeLOR&X-Amz-Signature=2955f560222b886d882683d7c4e00f7fff35d29c3d4b14a0b1179e3ed2864a06&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZUTLLKG7%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T163907Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIBGCBi%2F9OXrn1%2FwYrLLvgMBWMNH%2B0tLNu%2Ba%2FB4Q118d%2BAiBIivVeG87EFY6TEKhrrqiP%2FIhENIsiqnuxruvswgwWMSqIBAiB%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMknjnel%2FUypS8V%2BAtKtwD5uZT3rD6lJdlIPM30ydK8enF%2Fx76f6DE01lLnsjmbUJl39NNxi31y9z4egTGb4ovGJ0wHKUkj%2B%2F%2BKt6OswvPkGhkvIi%2BEy2eBc5Z65pm9NIxyxW73l2ZdpQGktds%2BAvavdVJFbBtty6wBgXqegmCy8FL5SBbapYePZZRGOpdFYXqYbayJebOfoKSF3UDj%2BPOGzjvAGe7XQf8LAuuxi9z758N2sDK5OBOVABJ7okux3lScuIX30EDn5B%2Fkcj3XaMVWnvvfeGCb2l0H8NgDrltrhF4qGJBpM%2BDFRCwW%2F5Ij%2FDw5V8M45sqHZ2fmOOmPcUFsG8%2B2eXss7Rwzhm%2BWeEj%2FDOxbuNm4gWcp469ahUiUfi63MmnjTJJAK%2Fq%2F5vsZvb%2FPSzkPY%2BxSiHtSncmRe6Jy%2FiQNtEbF0QFVDaAkKArt7g9zECx0X02BV5K8XJbWMKB%2FLRIv9gqNcmxV2E7C1KvcYwu5hP0CweTcvIgPRNLzfkOXilcGzxT14rtExUtQSXUCXsN6WrxNb%2Bhv4ETLTmv%2FZ%2FO5jSnRXwAHCK6kypqq3KSGnJ7BTbdxnyTm10ep2Huqd4%2FEjfimFdcRfTa7bQTNcXuaE4vmmr3kMN55tirruwQ0FvhVDnPmZUD9w8w%2Bc3L2AY6pgHlPnUtN%2BkY5LuunaS5SP2f0%2FaVhZCz%2BHZ8HyjPAnai318NZ9KI7nWBLGd0XNPiMN9YepyG%2B6vMJss9Sx7DoF3gelqlFoouJ1aOA72KV2vRwHfzSo8nptpem%2BpfzGwdyDXHC4620jKOv3kDLU%2FqCTLpmRtyF%2FwbE4qmbEltdlAuYjvP4QQh9DgHh6KUqcRAGJ77GbFEzy9SjfoPWY6ZYGKAdD9DeLOR&X-Amz-Signature=f0ac30564bfade1c325bcbadff644f93341684eb91fcf1410a436cf5f780d64d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZUTLLKG7%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T163907Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIBGCBi%2F9OXrn1%2FwYrLLvgMBWMNH%2B0tLNu%2Ba%2FB4Q118d%2BAiBIivVeG87EFY6TEKhrrqiP%2FIhENIsiqnuxruvswgwWMSqIBAiB%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMknjnel%2FUypS8V%2BAtKtwD5uZT3rD6lJdlIPM30ydK8enF%2Fx76f6DE01lLnsjmbUJl39NNxi31y9z4egTGb4ovGJ0wHKUkj%2B%2F%2BKt6OswvPkGhkvIi%2BEy2eBc5Z65pm9NIxyxW73l2ZdpQGktds%2BAvavdVJFbBtty6wBgXqegmCy8FL5SBbapYePZZRGOpdFYXqYbayJebOfoKSF3UDj%2BPOGzjvAGe7XQf8LAuuxi9z758N2sDK5OBOVABJ7okux3lScuIX30EDn5B%2Fkcj3XaMVWnvvfeGCb2l0H8NgDrltrhF4qGJBpM%2BDFRCwW%2F5Ij%2FDw5V8M45sqHZ2fmOOmPcUFsG8%2B2eXss7Rwzhm%2BWeEj%2FDOxbuNm4gWcp469ahUiUfi63MmnjTJJAK%2Fq%2F5vsZvb%2FPSzkPY%2BxSiHtSncmRe6Jy%2FiQNtEbF0QFVDaAkKArt7g9zECx0X02BV5K8XJbWMKB%2FLRIv9gqNcmxV2E7C1KvcYwu5hP0CweTcvIgPRNLzfkOXilcGzxT14rtExUtQSXUCXsN6WrxNb%2Bhv4ETLTmv%2FZ%2FO5jSnRXwAHCK6kypqq3KSGnJ7BTbdxnyTm10ep2Huqd4%2FEjfimFdcRfTa7bQTNcXuaE4vmmr3kMN55tirruwQ0FvhVDnPmZUD9w8w%2Bc3L2AY6pgHlPnUtN%2BkY5LuunaS5SP2f0%2FaVhZCz%2BHZ8HyjPAnai318NZ9KI7nWBLGd0XNPiMN9YepyG%2B6vMJss9Sx7DoF3gelqlFoouJ1aOA72KV2vRwHfzSo8nptpem%2BpfzGwdyDXHC4620jKOv3kDLU%2FqCTLpmRtyF%2FwbE4qmbEltdlAuYjvP4QQh9DgHh6KUqcRAGJ77GbFEzy9SjfoPWY6ZYGKAdD9DeLOR&X-Amz-Signature=bbe5f36adbe5a5780608b68499bee9ecb0df54532c7b2f4cf3bb54fb5d965d1c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QJXAMY3G%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T163908Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDypl6OjoIuYp%2FiXKUzfpZwEdjTW6vuigwU30%2BEFqdn4gIhAOkIz1M5HCeXLQJfNMjfmbJZ6Hs8bgBBMwr7m68URGq2KogECIH%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxhUKDNzxl1M%2Fzs6HAq3AMzGDLGR8YxR38kuT%2FzmTxsxgecE9UdXJMx%2FxZL58pEQTuRdCFrMY47WEQlolx8jysS%2BXpHodaPWAtm7JwFxB1yrkI6mrwymT%2BJfNaUS0LDiif05jkxD1uxegnOZHQdHIki7oMLGW6yJY2dspMRzAb2OBf4jj3QMVZyYdKeajxX%2F7KRwk23paA%2Bl5dFDhQt2c3VRRNKGrxg2UVR2FnYOSEFz7eazTmrNcVZY%2Bc0IQdqkTaLf4hm40bqjOuTLvdpVzv9ejBzeofDT5DdNqVqGWDr9Q1142QknM0eVz0QZPLViHsCn2A67sMkT9qh9JwcctUsyVv7lATfMX5%2FByCtjJ3Bu1Yf4nP%2BDA%2FCQcebYMFdD%2BoxYr0Pj2jIvAg5CzPFn9vwlVEJsC6x7OCSyk%2B1HGLlCQFEBs6xi4i74l7ALxaVi3CC7g850Szp4J3nXDFeAkVtFyRNxFIQWRV84RwdqCJ5xHvj%2BobSU8ZMUOYY2josnlSboxmXx6jZ3EkJhjZCBOnmjobcgiB8xgVi%2BQ4reQ3R7GGvi0Bogyab5irUQYfguPTdKtadKkCBjBHfSI307NQLwWqjp2ErQ1WPeB4jVEzeACsUgGJqf9fuSt4xDZ2s5cWPZTsOg%2BrXjmyiozDvzcvYBjqkAcXRecH6i2TF0XR94K%2BY2UmoKwpHurMqzvHvirAIWRIAvgZ0J8UH4VQDZf9qBj8KAzpYWzpOSb6YLP7BrAc%2B9Dnw7O7hra5NkEajZItu7yKQr%2FlSxBmq3rYV7wvZB8KXYYcLNIn%2B0khq2Zd0pFvn0s%2BEt9jWrLr9aUxmG%2BXsTH%2Bpu7Fiv4C%2Fo9ILZKWsEXPmgstSuhcwFmZjNeaJwfkgYcPfLYhV&X-Amz-Signature=4154d14b6f4a30b87e210b4d269114542ff0412c06eccfdd0637468163f857e7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VGMXQLDN%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T163908Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCQ0ojcM0S7o50HTkH2BzzOQkwLwE9K5Nc7vfsw6vHb8QIhAOGwmAovw0RKePZttWeP5DDnIGR555BC74TLjUBmsyljKogECIH%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwuQp%2B2dgKQFxdq4awq3AP%2FtVTan0IhSSaz6%2BPAYLSBASA5bBiS6E444cM9F%2Ff7Arl7%2B%2FZPK%2F1%2BwN8CTp1n%2B8IRmloyWKOkHzJ%2BBM949yQNzfVsoTfYm7T7fhZ4EfO78f%2BdvHvy%2BxfIPY%2F79IGHOKrljPIvhGCawgyJ%2B%2BgMAm0FnmYEYA2g2MV3RAWSXf5hr%2F3OC5%2BCycjPtWkq0k3MIcXZ74vUmncoXCQJUjsQwqAfEzC42U5zqW7VY7EcQkf95B46T0vn5R80zaIufbFkDFTOf43u4S04JQdUvcyUY33PAlAuFvk5BPm3dVu5aGuHYpssIWjfu0EQL7BLoOvnr2nYo5RFzJ%2FTiEy3%2Fky19EO51LLbVdUcs212xZT30Ufod23br5rpkOV41CzskKb70kO08EkOee7wgIGjfjy7U51GruQfYbxI3EGA97iZzH7vtepaiSi0DBIr9ayUu5Ompo9iRphchdINRR8%2F9D9NAOLEsKVUX8%2BcAEPTZA4dmHfuBh%2Bfh80wp36dvPFeP95eJ%2BfKJTh3VYPOVGLbVYVR2mC6vOfJRQ46%2B%2F9tuWKGKg%2FpSDNf7%2FUF2cSvaDEGQHbJWADGYErILj906qokZPZDfBk1h95HKRPUrfbTEFIAXD8HwzrP3B0fnFMyyxbjbzDQ0MvYBjqkAa5XJgo7oXujUf6p1xfG5kP6ALaMc19MjAGxgp0UqOH9ZSUpMBJdS%2B%2BABu4DZjNonueJXDnPogEyxzl10v7BRCK3P8ST2682UOEJvVqneIWjNha4OtT7%2B1g0rMJp5%2Bq2nQtDfLrtdqhZIODTTjkgLjvg6H7hsetTAQMLmxPfGPiDtbNt0DT08S48ZyyNh1Y2TPvmxPJjVZ2fD%2F5UMD6NOCRvOFYN&X-Amz-Signature=16f1ad9190cb9bbc87842c986cec64749b51ab30a88dc8402b91f3af08fc4217&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VGMXQLDN%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T163908Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCQ0ojcM0S7o50HTkH2BzzOQkwLwE9K5Nc7vfsw6vHb8QIhAOGwmAovw0RKePZttWeP5DDnIGR555BC74TLjUBmsyljKogECIH%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwuQp%2B2dgKQFxdq4awq3AP%2FtVTan0IhSSaz6%2BPAYLSBASA5bBiS6E444cM9F%2Ff7Arl7%2B%2FZPK%2F1%2BwN8CTp1n%2B8IRmloyWKOkHzJ%2BBM949yQNzfVsoTfYm7T7fhZ4EfO78f%2BdvHvy%2BxfIPY%2F79IGHOKrljPIvhGCawgyJ%2B%2BgMAm0FnmYEYA2g2MV3RAWSXf5hr%2F3OC5%2BCycjPtWkq0k3MIcXZ74vUmncoXCQJUjsQwqAfEzC42U5zqW7VY7EcQkf95B46T0vn5R80zaIufbFkDFTOf43u4S04JQdUvcyUY33PAlAuFvk5BPm3dVu5aGuHYpssIWjfu0EQL7BLoOvnr2nYo5RFzJ%2FTiEy3%2Fky19EO51LLbVdUcs212xZT30Ufod23br5rpkOV41CzskKb70kO08EkOee7wgIGjfjy7U51GruQfYbxI3EGA97iZzH7vtepaiSi0DBIr9ayUu5Ompo9iRphchdINRR8%2F9D9NAOLEsKVUX8%2BcAEPTZA4dmHfuBh%2Bfh80wp36dvPFeP95eJ%2BfKJTh3VYPOVGLbVYVR2mC6vOfJRQ46%2B%2F9tuWKGKg%2FpSDNf7%2FUF2cSvaDEGQHbJWADGYErILj906qokZPZDfBk1h95HKRPUrfbTEFIAXD8HwzrP3B0fnFMyyxbjbzDQ0MvYBjqkAa5XJgo7oXujUf6p1xfG5kP6ALaMc19MjAGxgp0UqOH9ZSUpMBJdS%2B%2BABu4DZjNonueJXDnPogEyxzl10v7BRCK3P8ST2682UOEJvVqneIWjNha4OtT7%2B1g0rMJp5%2Bq2nQtDfLrtdqhZIODTTjkgLjvg6H7hsetTAQMLmxPfGPiDtbNt0DT08S48ZyyNh1Y2TPvmxPJjVZ2fD%2F5UMD6NOCRvOFYN&X-Amz-Signature=8858e8bd0f6deccb0e6cc82ea14d92fc9800eed6c9b90bf51606174954dc6310&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


</details>

<details>
<summary>[Equal Sum Partition](https://leetcode.com/problems/partition-equal-subset-sum/description/) - Given an array, return true if it can be divided into two subsets with equal sum?</summary>
- For equal sum equation becomes 2s = S where S is the target sum. s = S/2. If there is a subset equal to S/2 then the array can be divided into two subsets of equal sum. Same as Subset Sum Problem.

</details>

<details>
<summary>[Perfect Sum Problem](https://www.geeksforgeeks.org/problems/perfect-sum-problem5633/1) - Given an array, return the number of subsets with sum equal to target S</summary>
- When we needed to max profit we did max (include, exclude)
- When we needed to find if a subset exists, we did OR (include, exclude)
- To find the count we would do SUM(include, exclude) results and we return 1 whenever we find a subset so that all the 1s count.

</details>

<details>
<summary>[Minimum Subset Sum Difference](https://www.geeksforgeeks.org/problems/minimum-sum-partition3317/1) - Given an array, return the minimum possible difference between two subset sums</summary>
- We need to minimise abs(s1-s2) where s1 & s2 are two valid subset sums. s1+s2 = total sum of array
- Min abs(s1-s2) can be 0. Start from there.

</details>

<details>
<summary>WHAT TO DO WHEN WE HAVE 0s in the subset? How does the Base Condition change then?</summary>

With 0s or duplicates, specially when counting subsets, we need to account for all possible options. Example for a sum 0 the possible subsets can be not only a { } but also {0}, {0,0} 
Meaning we cannot just return from a branch when we see sum==0, go down till n==0 also and return 1 for that. 


```c++
if(n==0) return sum==0?1:0;
```


</details>

<details>
<summary>[Partitions with Given Difference](https://www.geeksforgeeks.org/problems/partitions-with-given-difference/1) - Given array, partition it into s1, s2 such that diff between them is d. Count number of such subsets.</summary>

s1+s2 = S (total Sum)
s1-s2 = d
2s1 = S + d         therefore we need count of s1s which equals (S+d)/2


</details>


### Resources

- [https://www.youtube.com/watch?v=nqowUJzG-iM&list=PL_z_8CaSLPWekqhdCPmFohncHwz8TY2Go](https://www.youtube.com/watch?v=nqowUJzG-iM&list=PL_z_8CaSLPWekqhdCPmFohncHwz8TY2Go)

### Notes (use sparingly!)

- Start with Recursive solution which is Base Condition + Choice Diagram (include/exclude)
- For Top-Down start with initialising matrix with base condition
- Convert the recursive hypothesis into a formula to fill up the remaining matrix
