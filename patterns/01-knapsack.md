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

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466X72WRYV5%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T212551Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAUaCXVzLXdlc3QtMiJIMEYCIQCMAQWsYDXSnkqWRIL5EoR8yqv36sY1hGwtG0t7Wc66JAIhAOcXCk9fDyOY73huWKGMPqhZ8mkfN2m20IVncfDeklqRKogECM3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzMUlRtI%2F7dz4mLB6cq3AMwUlQx93azp%2FDkESNfG7CaL6FY0L7Cnejw6eNZO9XUK%2Ff7qdy5dFrtpKXC47%2BYRKFCs2kRF623AUcBVyIjR3epXEnfePJKPxB9W6UVzvVe2I2y581pIvp3ChwKa%2FhV%2B6XDo5W1AyFYoNfjHLk22SBsLukX8gQ4h9LgPRoqPabW5ORJ6RAxFvjMBkH31GYuDKausQPs1zVPk25gKyGlhSUUsjEEqvf7vwuHDNsDYbpwkzn6vGVfXhtR540cgEOB5z6iPJ9DRzyixY6oKs2didpxwN795At976OkQyTR3NBm2DuRMiqm77y6QfZHtBiQnHd7u4WQojdLNCCls7Psp4P2nRy3IP3TN5nwIu5R9aecS%2Fp8WGA5mzQK3xmbNskwjw7%2FKK8YTo5lkLw2Eg1HZd1rxF8TuFMUCGsiBABJmrHkWiUpPDFXuv0kLIgHZEgwixTjr6o3lPwkRY8KPbW%2BQcnjaEhiVDUUefrCsjkuGms813DmbP3qQFqG9jxncOjwzrOyt2HfMEjchb4JpkCK9ZIbR3SM70Za9k8Ii4iEA2G4WP47Qu1gs4MPC07Fig0ciNoC1nCEpy5BRAumJoILXEef8S6nBRKqYz2oCmKjvnGcinF4cpBzkwIDkZcm5DCQvdzYBjqkAQjHdCgBs50vzsz2ElWz7RmrDfE04FpT8dY87%2FaBRzMsYg4UxocqhaCwGK7Qn0QzHnMq4Pc9DXjEHOEgXpGyX6bJCRpz357RGqmzdE2j78O2zhYP%2BBCTkaQjLAh4YYIIHQe9EZ0GHiL%2BDmnDpSLsoQFD59Vwl%2FdPRWwe8zXavgVwx7U1vk2UKdCeB0v2z5v6FPkXBIkUsSsoNTFh63E9AbJ3ehDo&X-Amz-Signature=3285aff8829fc8b89a79f1db54c22ecf4dcefbff3c79bf0291bbf6004384ccad&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466X72WRYV5%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T212551Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAUaCXVzLXdlc3QtMiJIMEYCIQCMAQWsYDXSnkqWRIL5EoR8yqv36sY1hGwtG0t7Wc66JAIhAOcXCk9fDyOY73huWKGMPqhZ8mkfN2m20IVncfDeklqRKogECM3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzMUlRtI%2F7dz4mLB6cq3AMwUlQx93azp%2FDkESNfG7CaL6FY0L7Cnejw6eNZO9XUK%2Ff7qdy5dFrtpKXC47%2BYRKFCs2kRF623AUcBVyIjR3epXEnfePJKPxB9W6UVzvVe2I2y581pIvp3ChwKa%2FhV%2B6XDo5W1AyFYoNfjHLk22SBsLukX8gQ4h9LgPRoqPabW5ORJ6RAxFvjMBkH31GYuDKausQPs1zVPk25gKyGlhSUUsjEEqvf7vwuHDNsDYbpwkzn6vGVfXhtR540cgEOB5z6iPJ9DRzyixY6oKs2didpxwN795At976OkQyTR3NBm2DuRMiqm77y6QfZHtBiQnHd7u4WQojdLNCCls7Psp4P2nRy3IP3TN5nwIu5R9aecS%2Fp8WGA5mzQK3xmbNskwjw7%2FKK8YTo5lkLw2Eg1HZd1rxF8TuFMUCGsiBABJmrHkWiUpPDFXuv0kLIgHZEgwixTjr6o3lPwkRY8KPbW%2BQcnjaEhiVDUUefrCsjkuGms813DmbP3qQFqG9jxncOjwzrOyt2HfMEjchb4JpkCK9ZIbR3SM70Za9k8Ii4iEA2G4WP47Qu1gs4MPC07Fig0ciNoC1nCEpy5BRAumJoILXEef8S6nBRKqYz2oCmKjvnGcinF4cpBzkwIDkZcm5DCQvdzYBjqkAQjHdCgBs50vzsz2ElWz7RmrDfE04FpT8dY87%2FaBRzMsYg4UxocqhaCwGK7Qn0QzHnMq4Pc9DXjEHOEgXpGyX6bJCRpz357RGqmzdE2j78O2zhYP%2BBCTkaQjLAh4YYIIHQe9EZ0GHiL%2BDmnDpSLsoQFD59Vwl%2FdPRWwe8zXavgVwx7U1vk2UKdCeB0v2z5v6FPkXBIkUsSsoNTFh63E9AbJ3ehDo&X-Amz-Signature=5801e95df517915cc35dcca6d9549c9a7722bd3b0ded62a3e1cfaf2425c18287&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466X72WRYV5%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T212551Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAUaCXVzLXdlc3QtMiJIMEYCIQCMAQWsYDXSnkqWRIL5EoR8yqv36sY1hGwtG0t7Wc66JAIhAOcXCk9fDyOY73huWKGMPqhZ8mkfN2m20IVncfDeklqRKogECM3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzMUlRtI%2F7dz4mLB6cq3AMwUlQx93azp%2FDkESNfG7CaL6FY0L7Cnejw6eNZO9XUK%2Ff7qdy5dFrtpKXC47%2BYRKFCs2kRF623AUcBVyIjR3epXEnfePJKPxB9W6UVzvVe2I2y581pIvp3ChwKa%2FhV%2B6XDo5W1AyFYoNfjHLk22SBsLukX8gQ4h9LgPRoqPabW5ORJ6RAxFvjMBkH31GYuDKausQPs1zVPk25gKyGlhSUUsjEEqvf7vwuHDNsDYbpwkzn6vGVfXhtR540cgEOB5z6iPJ9DRzyixY6oKs2didpxwN795At976OkQyTR3NBm2DuRMiqm77y6QfZHtBiQnHd7u4WQojdLNCCls7Psp4P2nRy3IP3TN5nwIu5R9aecS%2Fp8WGA5mzQK3xmbNskwjw7%2FKK8YTo5lkLw2Eg1HZd1rxF8TuFMUCGsiBABJmrHkWiUpPDFXuv0kLIgHZEgwixTjr6o3lPwkRY8KPbW%2BQcnjaEhiVDUUefrCsjkuGms813DmbP3qQFqG9jxncOjwzrOyt2HfMEjchb4JpkCK9ZIbR3SM70Za9k8Ii4iEA2G4WP47Qu1gs4MPC07Fig0ciNoC1nCEpy5BRAumJoILXEef8S6nBRKqYz2oCmKjvnGcinF4cpBzkwIDkZcm5DCQvdzYBjqkAQjHdCgBs50vzsz2ElWz7RmrDfE04FpT8dY87%2FaBRzMsYg4UxocqhaCwGK7Qn0QzHnMq4Pc9DXjEHOEgXpGyX6bJCRpz357RGqmzdE2j78O2zhYP%2BBCTkaQjLAh4YYIIHQe9EZ0GHiL%2BDmnDpSLsoQFD59Vwl%2FdPRWwe8zXavgVwx7U1vk2UKdCeB0v2z5v6FPkXBIkUsSsoNTFh63E9AbJ3ehDo&X-Amz-Signature=8e6ad4a8fb488cf0f92814a0e4d887d003ceb8685706b30557145d9ea7de19d9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UFGLGH7K%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T212551Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAUaCXVzLXdlc3QtMiJGMEQCIFnlbmbu5fEHgxxS%2BOu5kZyriZJ%2Fwn6s%2FfsNQ7acACuxAiAONKSUAJqBj1ZYIJdJocTH4FSsuodQ9476bEGlJ16OpiqIBAjO%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMzH4BeazcKPgukNFTKtwDrCCPQSLub6Q%2BbDy8qhTzVAXHNJsFOIDW5fS0Yneb%2FDg9hqsFGXt7hBgF074MHloVWETkewEPvtORXErZtn%2BLlaLaeWjT0y2XOZRcotVKZPl%2BhVi8WwDRlJh6KqXt8w5QsilZwT0arj2Zgqa0VkRiO043Juolu16tYsJprJAj63yjk4LrDyUmwSGesjfiJBbUKmZwrnxaukTcnImvteydNy88CMQrczVXSYo0dWqaWLPPLhPhNeeD7RBD4TBXhYr%2Bm6hvWlhcmUIngd%2FohFzCKdMpgz8B3AoVQIUkGqsRdBsbAymcZO4ikTj54cmYv4l2v5sOulXCnRH7hqJUuM2RzIyeFRr8sQa29jOLoK9mOZF3BGisTWZpopWPTjfXKmx0BvoMsY2s5Ofv6EQqWGlCm1Z7V21sOUntxTfAqwVQR5qzZ3BWEhXAKljZ2JTgSyBcEIz1zLDoBMtTJlVIYiMno9%2F1naS2sC24PjFwyS%2B8no0liO1oY1S4iJfrEdBukp8yRVL9ZZ8v62jmvfo5tO0%2FUFeduS4Jov1ikQg8W4BhS5SFwFu2LaXebP0iTN3O28Lk%2Be0qPW4wyncZTlzYT1Pq%2BZ3VoeE2Qqtau9gyXJJyGX0tk64w7sE3cUbgm6gwoL7c2AY6pgGVKrlyOJ7y93RDb3MWqycQ51F5usVb5gsJx3bir4nTeXoSDNUYjfirlzElp8%2BKC4ovU8QVEKnIXkkAcTvzwb8jYF9MXY9zwJFCwaZU1MiC2Ru6AmQrgWzu6cJGWziQQiRHaSAkYupRPIPhrRqLTRcks7ugHXDXXTgVN26QCYP0RdLqHVFeBmyyJfMLuyuDsu7wQ537Rc3gPfovmAFmTR5d4ucxj5qf&X-Amz-Signature=1e5dbf888ceb7d8b4d85bbc82f3cc3243995c5c25507ef4a77770ded1920aae3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UFGLGH7K%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T212551Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAUaCXVzLXdlc3QtMiJGMEQCIFnlbmbu5fEHgxxS%2BOu5kZyriZJ%2Fwn6s%2FfsNQ7acACuxAiAONKSUAJqBj1ZYIJdJocTH4FSsuodQ9476bEGlJ16OpiqIBAjO%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMzH4BeazcKPgukNFTKtwDrCCPQSLub6Q%2BbDy8qhTzVAXHNJsFOIDW5fS0Yneb%2FDg9hqsFGXt7hBgF074MHloVWETkewEPvtORXErZtn%2BLlaLaeWjT0y2XOZRcotVKZPl%2BhVi8WwDRlJh6KqXt8w5QsilZwT0arj2Zgqa0VkRiO043Juolu16tYsJprJAj63yjk4LrDyUmwSGesjfiJBbUKmZwrnxaukTcnImvteydNy88CMQrczVXSYo0dWqaWLPPLhPhNeeD7RBD4TBXhYr%2Bm6hvWlhcmUIngd%2FohFzCKdMpgz8B3AoVQIUkGqsRdBsbAymcZO4ikTj54cmYv4l2v5sOulXCnRH7hqJUuM2RzIyeFRr8sQa29jOLoK9mOZF3BGisTWZpopWPTjfXKmx0BvoMsY2s5Ofv6EQqWGlCm1Z7V21sOUntxTfAqwVQR5qzZ3BWEhXAKljZ2JTgSyBcEIz1zLDoBMtTJlVIYiMno9%2F1naS2sC24PjFwyS%2B8no0liO1oY1S4iJfrEdBukp8yRVL9ZZ8v62jmvfo5tO0%2FUFeduS4Jov1ikQg8W4BhS5SFwFu2LaXebP0iTN3O28Lk%2Be0qPW4wyncZTlzYT1Pq%2BZ3VoeE2Qqtau9gyXJJyGX0tk64w7sE3cUbgm6gwoL7c2AY6pgGVKrlyOJ7y93RDb3MWqycQ51F5usVb5gsJx3bir4nTeXoSDNUYjfirlzElp8%2BKC4ovU8QVEKnIXkkAcTvzwb8jYF9MXY9zwJFCwaZU1MiC2Ru6AmQrgWzu6cJGWziQQiRHaSAkYupRPIPhrRqLTRcks7ugHXDXXTgVN26QCYP0RdLqHVFeBmyyJfMLuyuDsu7wQ537Rc3gPfovmAFmTR5d4ucxj5qf&X-Amz-Signature=05009e14c055f03195a5262ff03e52fa56449c93886de73fe1673c64595db29d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UFGLGH7K%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T212551Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAUaCXVzLXdlc3QtMiJGMEQCIFnlbmbu5fEHgxxS%2BOu5kZyriZJ%2Fwn6s%2FfsNQ7acACuxAiAONKSUAJqBj1ZYIJdJocTH4FSsuodQ9476bEGlJ16OpiqIBAjO%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMzH4BeazcKPgukNFTKtwDrCCPQSLub6Q%2BbDy8qhTzVAXHNJsFOIDW5fS0Yneb%2FDg9hqsFGXt7hBgF074MHloVWETkewEPvtORXErZtn%2BLlaLaeWjT0y2XOZRcotVKZPl%2BhVi8WwDRlJh6KqXt8w5QsilZwT0arj2Zgqa0VkRiO043Juolu16tYsJprJAj63yjk4LrDyUmwSGesjfiJBbUKmZwrnxaukTcnImvteydNy88CMQrczVXSYo0dWqaWLPPLhPhNeeD7RBD4TBXhYr%2Bm6hvWlhcmUIngd%2FohFzCKdMpgz8B3AoVQIUkGqsRdBsbAymcZO4ikTj54cmYv4l2v5sOulXCnRH7hqJUuM2RzIyeFRr8sQa29jOLoK9mOZF3BGisTWZpopWPTjfXKmx0BvoMsY2s5Ofv6EQqWGlCm1Z7V21sOUntxTfAqwVQR5qzZ3BWEhXAKljZ2JTgSyBcEIz1zLDoBMtTJlVIYiMno9%2F1naS2sC24PjFwyS%2B8no0liO1oY1S4iJfrEdBukp8yRVL9ZZ8v62jmvfo5tO0%2FUFeduS4Jov1ikQg8W4BhS5SFwFu2LaXebP0iTN3O28Lk%2Be0qPW4wyncZTlzYT1Pq%2BZ3VoeE2Qqtau9gyXJJyGX0tk64w7sE3cUbgm6gwoL7c2AY6pgGVKrlyOJ7y93RDb3MWqycQ51F5usVb5gsJx3bir4nTeXoSDNUYjfirlzElp8%2BKC4ovU8QVEKnIXkkAcTvzwb8jYF9MXY9zwJFCwaZU1MiC2Ru6AmQrgWzu6cJGWziQQiRHaSAkYupRPIPhrRqLTRcks7ugHXDXXTgVN26QCYP0RdLqHVFeBmyyJfMLuyuDsu7wQ537Rc3gPfovmAFmTR5d4ucxj5qf&X-Amz-Signature=f11d77a5b664565e80b6ba3442cdb0caed6848c740b3e413e2869aaec8932261&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UFGLGH7K%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T212551Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAUaCXVzLXdlc3QtMiJGMEQCIFnlbmbu5fEHgxxS%2BOu5kZyriZJ%2Fwn6s%2FfsNQ7acACuxAiAONKSUAJqBj1ZYIJdJocTH4FSsuodQ9476bEGlJ16OpiqIBAjO%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMzH4BeazcKPgukNFTKtwDrCCPQSLub6Q%2BbDy8qhTzVAXHNJsFOIDW5fS0Yneb%2FDg9hqsFGXt7hBgF074MHloVWETkewEPvtORXErZtn%2BLlaLaeWjT0y2XOZRcotVKZPl%2BhVi8WwDRlJh6KqXt8w5QsilZwT0arj2Zgqa0VkRiO043Juolu16tYsJprJAj63yjk4LrDyUmwSGesjfiJBbUKmZwrnxaukTcnImvteydNy88CMQrczVXSYo0dWqaWLPPLhPhNeeD7RBD4TBXhYr%2Bm6hvWlhcmUIngd%2FohFzCKdMpgz8B3AoVQIUkGqsRdBsbAymcZO4ikTj54cmYv4l2v5sOulXCnRH7hqJUuM2RzIyeFRr8sQa29jOLoK9mOZF3BGisTWZpopWPTjfXKmx0BvoMsY2s5Ofv6EQqWGlCm1Z7V21sOUntxTfAqwVQR5qzZ3BWEhXAKljZ2JTgSyBcEIz1zLDoBMtTJlVIYiMno9%2F1naS2sC24PjFwyS%2B8no0liO1oY1S4iJfrEdBukp8yRVL9ZZ8v62jmvfo5tO0%2FUFeduS4Jov1ikQg8W4BhS5SFwFu2LaXebP0iTN3O28Lk%2Be0qPW4wyncZTlzYT1Pq%2BZ3VoeE2Qqtau9gyXJJyGX0tk64w7sE3cUbgm6gwoL7c2AY6pgGVKrlyOJ7y93RDb3MWqycQ51F5usVb5gsJx3bir4nTeXoSDNUYjfirlzElp8%2BKC4ovU8QVEKnIXkkAcTvzwb8jYF9MXY9zwJFCwaZU1MiC2Ru6AmQrgWzu6cJGWziQQiRHaSAkYupRPIPhrRqLTRcks7ugHXDXXTgVN26QCYP0RdLqHVFeBmyyJfMLuyuDsu7wQ537Rc3gPfovmAFmTR5d4ucxj5qf&X-Amz-Signature=8151755eb0480cc8ac378e49e6a490eb2e0576adf5190fcc7955bbdf5eda57d8&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46624C6EF7Z%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T212552Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAUaCXVzLXdlc3QtMiJHMEUCIDYChjTdHDcjmU6FkTQjVD6pLwgXmYkX8EKfM30IXnotAiEAsx66D%2BAcvZtSfwNAVpVgWQUcmRrKMNJdOXc2PVoJH08qiAQIzf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDJvAC8hAkHUhsT5TGircA71hFhIAZQ73JsoMFStSPxwboDak6zi730M3KHIXdKwkFPekZvsPd%2BhyUGG6930IxpkDQILI%2BTPI1o87bjg8p1tEqdVe1P%2F6c3mRIEMFvmyFhcrfPoj%2Bb3UQ4m4W3RyLWxKTCHlgdnOPpWwKYt1mNAGnUCUaqTjZA%2ByX%2B4pIeY4pj8UMoRRdhGYPMmCIYL6BE%2BYmfnrilmiy1aqt9UszUv9geLEjhfzlb2GkLM%2F4rhbYAQHGqLPz%2BbwYe1Fvoa0jFZq0A%2FCGpFJfaDM4t1X7Ql2IMwvDWpg3f1lgnp0eyV36nB9q3XJz2Vshd2vhEeMtt%2Fa%2FM1VbRgorhrRz1Y0R3Mh415IHEJQy%2BIxjaPV5nTLuk%2Bz1NDxye3Jf6260WKwjFlc4zQ5TlnmmjcT%2B%2B%2BuJ%2BfNiY6rqySc4Z6yA9dgPqCMST45ae53RK%2BvHEQU1ZdGGt45E4gIL3lv%2BndiaGj95em8gKBj9Cl4i6an40t%2BWqoE4802dnkv6j09JA7d%2FN9f89ZvDnMbw8ZVkjZmePuPXpUjFk3JbUbBwJ4SIWItiyRo4rEvzMElWfB4O3sIxKIGeIldNnrs%2Bcxmhi2%2FTOFxDd4UAzmzuG8z6jsnrqsJbN06MPSMILhGxB%2FMWBJW3MJu93NgGOqUBdxcKQnZym%2FSIDmyQfpg4gCDHIKopIYnhEhzkVH8gAOSJAZl%2FIl64ZZMZ1gqUcIU8jil4H%2FP26KogWHuk6OeG%2FPYYybr%2FxThMH5pGVvhChi4oQfEqPT4KYGSgKPAB3xRr3Td9K87mXFJko5r%2FoJgEuepLfr0XJeq%2BeaE%2BkRhUcRJVEh5EIUtqT3fIPQAHq84WygOf%2BuMOV08xnm%2BsE9H1LIIuXqGx&X-Amz-Signature=134e0bd72404672547df990614cde02969913d654e3bf05a93e023262a02878b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZEW73Y75%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T212552Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAUaCXVzLXdlc3QtMiJHMEUCIDUvP72wxZNurQXeKhgLqvWC57eU78PLrDTOpLySL%2FIcAiEA%2BSjcPL0UyySqQBh8wNvYmORVKzqbqrTjELavGm6SqocqiAQIzv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDDLFdUM%2B%2FoR8TF5iDircA%2F2wNzZM%2Fh0BeipWdb1BaW8E2nE%2FJUXGkVIY%2Fm4s7PYMJMscW93SijGdHfQo7%2BdeV8eurKW5d%2BFyrl%2FNEdGFd1PUKn1vFj39OcGDGC9VPwLPf3B36wbZsgAVNvX89%2Fr%2Buc5fmVME5gFRZCftPusUMSjDZ2zmrY9de%2BmwNgrwH%2Bs0szjP0jjzF7GV3rqW%2FL%2B30UFAgtf%2FF7qLqUZ7X0Xofr5Vu%2Bj%2FxdPSbxDmbB9Kdolmt%2FR%2BXkaYBID2IXDnK%2FrbxyKl8vMXSNEiae2qqVVWxpdMlsj86PTyOQ%2F%2FN404eVQTZsTwb5iAhE7mHkCKDOAEQDV5HaMiiAE66z%2BD2TSkH6DlUFiSwuYTMLWtzbJ4OUhGCTz4EueBtBzPJSfeYMntt1x5GVUeLlIWuZvfX8LkAjzi9eVLme5RwXt3xIgR6M324pBnlfn2SMa6PHA8CM2T2nI8UFL73CqkElSZeq1gj%2BgledxUfEUi0awdsO24GYNY32WOP25gHUwjgkuENT%2BWm51zTit0t6AUcuCLGJ3mzUsTaYYhlS60Zux%2BOUUEYlGNxUHmUUc9F6jiFlNxsxYw9ioXZIGiW2akupLYpzhzRTK%2FlfoyFCO4MEpzp2xxD8eVWsnBDJ6YZE%2Bj3IA7MLu%2F3NgGOqUB4cchJzPXMyzalalIjjOKlXr7V9Dxw88fIj0sGWsmdZC4MLNVWqowkoAU6KEWpUzgeSJ9Qwds9pOSLuwRN%2FxhR54S%2F1bKnZjFUsATv%2Fb92YM9mWC%2BceRhgRqmCUXES7WvXoUskUHAiJDTIVLIxdaP%2FkTtLap4s%2FVWAg1gk5aTNKGSca5KYs33nr2zRGIsJ4avyl%2FljeKsfk23zfOocHNQm5jcMqeh&X-Amz-Signature=9ed8ad76eb7ef4296283a0c5a2feb4fdb0fc41f3866a0f6b0c283e284bc547bd&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZEW73Y75%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T212552Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAUaCXVzLXdlc3QtMiJHMEUCIDUvP72wxZNurQXeKhgLqvWC57eU78PLrDTOpLySL%2FIcAiEA%2BSjcPL0UyySqQBh8wNvYmORVKzqbqrTjELavGm6SqocqiAQIzv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDDLFdUM%2B%2FoR8TF5iDircA%2F2wNzZM%2Fh0BeipWdb1BaW8E2nE%2FJUXGkVIY%2Fm4s7PYMJMscW93SijGdHfQo7%2BdeV8eurKW5d%2BFyrl%2FNEdGFd1PUKn1vFj39OcGDGC9VPwLPf3B36wbZsgAVNvX89%2Fr%2Buc5fmVME5gFRZCftPusUMSjDZ2zmrY9de%2BmwNgrwH%2Bs0szjP0jjzF7GV3rqW%2FL%2B30UFAgtf%2FF7qLqUZ7X0Xofr5Vu%2Bj%2FxdPSbxDmbB9Kdolmt%2FR%2BXkaYBID2IXDnK%2FrbxyKl8vMXSNEiae2qqVVWxpdMlsj86PTyOQ%2F%2FN404eVQTZsTwb5iAhE7mHkCKDOAEQDV5HaMiiAE66z%2BD2TSkH6DlUFiSwuYTMLWtzbJ4OUhGCTz4EueBtBzPJSfeYMntt1x5GVUeLlIWuZvfX8LkAjzi9eVLme5RwXt3xIgR6M324pBnlfn2SMa6PHA8CM2T2nI8UFL73CqkElSZeq1gj%2BgledxUfEUi0awdsO24GYNY32WOP25gHUwjgkuENT%2BWm51zTit0t6AUcuCLGJ3mzUsTaYYhlS60Zux%2BOUUEYlGNxUHmUUc9F6jiFlNxsxYw9ioXZIGiW2akupLYpzhzRTK%2FlfoyFCO4MEpzp2xxD8eVWsnBDJ6YZE%2Bj3IA7MLu%2F3NgGOqUB4cchJzPXMyzalalIjjOKlXr7V9Dxw88fIj0sGWsmdZC4MLNVWqowkoAU6KEWpUzgeSJ9Qwds9pOSLuwRN%2FxhR54S%2F1bKnZjFUsATv%2Fb92YM9mWC%2BceRhgRqmCUXES7WvXoUskUHAiJDTIVLIxdaP%2FkTtLap4s%2FVWAg1gk5aTNKGSca5KYs33nr2zRGIsJ4avyl%2FljeKsfk23zfOocHNQm5jcMqeh&X-Amz-Signature=62b821b4c501928aff687933dc7dd3f23a55c46fd5e8d5a0b6a2963d3a035506&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
