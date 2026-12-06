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

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665F6CE72A%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T164904Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIEKMXgALBdE4jdFOcyI40PbrRXLjZlGjC1p7XklscA8dAiEAmOcR6VhsYHZ1vnbUU8Kh2QvFo08820x7RjnLZvhPTFUqiAQIrf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDEnGs%2BZYZxdR7p6cWyrcA1Xa7ERK5VbGjysKKBUT0JDxsa1%2BU6hrfhpL%2FUf39uliTQqdQMXoto3V2zjjKFGqWYBX1jhwuRqtSexgXbEdHxTJT5SHAUJlkJNk3PrU3yBS08%2BRh3upDv4vnarJaRB6anKurifho7btRyXXANKGsPhnM8HI35%2Bbfz8t9%2FRmUAQLnrYSh2eKsOASCIWOYLW0Kg7BfJv0ckDkOaexMj1dBjaZXXsFZwmXk7P1jk0vFooNYB67Z44mH0Yj4eVYDtRw6hRpzriTMujg0mG56ZhskLn%2FL0ge9T3fNWVmjk4wbjhTSSMHdpixudYV33UoDZU9SbrhhLs8N2YSziQ5b9qh3bIUsacXsRPviZvj8NQc0MW82rFw0%2BHj2SolXeycvQE2f76AUiizfL4BXO1gSPUwnWDFVV7NdKysoYKcjZGXESobNA2jpPLNu%2B4uBL1Q2kkxUrnXwIcIQ3WZ4ITrmjfqHq5bsbaS58Q5sGXy9M8R7aDvlZFZIOdHGikaCwlk2ofrL0bfGnJb4%2FEuy7%2FYQVO4aI%2FPplG0SjYyXqzH7%2BbD3HiG4DVTL08nY4BP1r1x270nWpadLmqaBraaqQniwKaI1nYUjaDzQp%2BbOXOXr20V6pauJh4QAAJoo8q4j7hbMKGi1dgGOqUBBOvZRmpGpNdkcV13BVm8Q%2FwuF22mPtQ7K9QOWx%2BexxCbQXrEk4tTvjgSwSxwy4NfIj%2FQhzgJIYZH2o%2Fi6p2Hx0uJz81nQg0%2BVXcohGSNp9dX%2BGyohOOv6YBzxxmUTtOS7iHIZVvtJ78lFcJDIoHqjG9XM1Bz38wOfcQBC3wPJf%2FgFb8pYLTPLbryRJGElfPonVgt%2FA6o5nZ1LDmYqL%2Fjc2HzHbjB&X-Amz-Signature=1b459a1dd7b7860a37214c7ae96793fe11973180c867d30b0542b37ffeda7169&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665F6CE72A%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T164904Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIEKMXgALBdE4jdFOcyI40PbrRXLjZlGjC1p7XklscA8dAiEAmOcR6VhsYHZ1vnbUU8Kh2QvFo08820x7RjnLZvhPTFUqiAQIrf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDEnGs%2BZYZxdR7p6cWyrcA1Xa7ERK5VbGjysKKBUT0JDxsa1%2BU6hrfhpL%2FUf39uliTQqdQMXoto3V2zjjKFGqWYBX1jhwuRqtSexgXbEdHxTJT5SHAUJlkJNk3PrU3yBS08%2BRh3upDv4vnarJaRB6anKurifho7btRyXXANKGsPhnM8HI35%2Bbfz8t9%2FRmUAQLnrYSh2eKsOASCIWOYLW0Kg7BfJv0ckDkOaexMj1dBjaZXXsFZwmXk7P1jk0vFooNYB67Z44mH0Yj4eVYDtRw6hRpzriTMujg0mG56ZhskLn%2FL0ge9T3fNWVmjk4wbjhTSSMHdpixudYV33UoDZU9SbrhhLs8N2YSziQ5b9qh3bIUsacXsRPviZvj8NQc0MW82rFw0%2BHj2SolXeycvQE2f76AUiizfL4BXO1gSPUwnWDFVV7NdKysoYKcjZGXESobNA2jpPLNu%2B4uBL1Q2kkxUrnXwIcIQ3WZ4ITrmjfqHq5bsbaS58Q5sGXy9M8R7aDvlZFZIOdHGikaCwlk2ofrL0bfGnJb4%2FEuy7%2FYQVO4aI%2FPplG0SjYyXqzH7%2BbD3HiG4DVTL08nY4BP1r1x270nWpadLmqaBraaqQniwKaI1nYUjaDzQp%2BbOXOXr20V6pauJh4QAAJoo8q4j7hbMKGi1dgGOqUBBOvZRmpGpNdkcV13BVm8Q%2FwuF22mPtQ7K9QOWx%2BexxCbQXrEk4tTvjgSwSxwy4NfIj%2FQhzgJIYZH2o%2Fi6p2Hx0uJz81nQg0%2BVXcohGSNp9dX%2BGyohOOv6YBzxxmUTtOS7iHIZVvtJ78lFcJDIoHqjG9XM1Bz38wOfcQBC3wPJf%2FgFb8pYLTPLbryRJGElfPonVgt%2FA6o5nZ1LDmYqL%2Fjc2HzHbjB&X-Amz-Signature=fdb5ed9dc6181728c72d0167990630ebd4cf3dc0b6b01a508f6be676c7a47eaa&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665F6CE72A%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T164904Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIEKMXgALBdE4jdFOcyI40PbrRXLjZlGjC1p7XklscA8dAiEAmOcR6VhsYHZ1vnbUU8Kh2QvFo08820x7RjnLZvhPTFUqiAQIrf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDEnGs%2BZYZxdR7p6cWyrcA1Xa7ERK5VbGjysKKBUT0JDxsa1%2BU6hrfhpL%2FUf39uliTQqdQMXoto3V2zjjKFGqWYBX1jhwuRqtSexgXbEdHxTJT5SHAUJlkJNk3PrU3yBS08%2BRh3upDv4vnarJaRB6anKurifho7btRyXXANKGsPhnM8HI35%2Bbfz8t9%2FRmUAQLnrYSh2eKsOASCIWOYLW0Kg7BfJv0ckDkOaexMj1dBjaZXXsFZwmXk7P1jk0vFooNYB67Z44mH0Yj4eVYDtRw6hRpzriTMujg0mG56ZhskLn%2FL0ge9T3fNWVmjk4wbjhTSSMHdpixudYV33UoDZU9SbrhhLs8N2YSziQ5b9qh3bIUsacXsRPviZvj8NQc0MW82rFw0%2BHj2SolXeycvQE2f76AUiizfL4BXO1gSPUwnWDFVV7NdKysoYKcjZGXESobNA2jpPLNu%2B4uBL1Q2kkxUrnXwIcIQ3WZ4ITrmjfqHq5bsbaS58Q5sGXy9M8R7aDvlZFZIOdHGikaCwlk2ofrL0bfGnJb4%2FEuy7%2FYQVO4aI%2FPplG0SjYyXqzH7%2BbD3HiG4DVTL08nY4BP1r1x270nWpadLmqaBraaqQniwKaI1nYUjaDzQp%2BbOXOXr20V6pauJh4QAAJoo8q4j7hbMKGi1dgGOqUBBOvZRmpGpNdkcV13BVm8Q%2FwuF22mPtQ7K9QOWx%2BexxCbQXrEk4tTvjgSwSxwy4NfIj%2FQhzgJIYZH2o%2Fi6p2Hx0uJz81nQg0%2BVXcohGSNp9dX%2BGyohOOv6YBzxxmUTtOS7iHIZVvtJ78lFcJDIoHqjG9XM1Bz38wOfcQBC3wPJf%2FgFb8pYLTPLbryRJGElfPonVgt%2FA6o5nZ1LDmYqL%2Fjc2HzHbjB&X-Amz-Signature=fd11107d58e444bcb5e9695c9ae32d0ba448c493060291be635dcd5e9b34ae85&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RUG5PH6B%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T164905Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDhqYvN2jF9BAKQGTtTcgxSq41lL9adnZVQvTNcl%2FzfmgIhAOxVw8iQFg2d5CCrLhAtNd92fQh9Gn%2Bwv2LFSkpUOInRKogECK3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxBpaJz4b0mu%2BThxU4q3ANLqbSNLuijHtgHA4Q8lqxvKZXiRvevSHATuMEzVLIzYoi8G7BHSUu1g%2BwBqORThWtSkS7uGabSwCR%2FHK9O5gEe0sMa94B3gCQFeWaFgIXW4vPlkysfMvmgdFF8%2FSZ%2FMe1vw7eyQLSDyhDjiBgG2c8DdQtQTms4KagUqYiIVYPPcor7TRZCqlOJgmer%2FRFTO8cukBuoK7H7VK04rdPemEcEeXkA13TYwn4PlSEdYchOo34H2FDa81CSLKTm2QekiQQC6wNy6mbYphQK8TnTolQ2rNuk%2F6Wv4d89QQjq2NBxzEVzFEb1hby9errSoUpmuhmzDRCT0dg7GrU5AKUk6JwOZSG695ZY2kpaQllH9A7i6yBi3%2BMBq2muP7r1n99tjJPhxJbdRIPLqNDQ2NWgPq9eHMFgB9eW%2BJI%2F36tZYvinqldR%2Bwr7zKvlV0D2bCj8T8EgK37yWLQ0hR5v4EuvVAXwmtgDpxbOJdRnwEhDz%2BH%2BvUw%2BtQSncV4mAMjH6%2FIhgP597vOArEihdxxRkZYwXbJpFGYNGk8RYQipupWZ%2FOW85np5IyIGyNMtGKrrw%2FNriCvOJOaTSSEJJeGHfOSJLryNwHsVl7zd9nSIlzgvDj2zQEJFuHoz7svJZQLCwzDvo9XYBjqkASnqDxcJszZH%2FUc4FubETH%2BrD6q8E0f3ooCuo6gu0ZVIGdi1qZmL%2BaSUYAbTcSZhHQJ2TJVatHJcOGfCSOvgaGOwIRS8o7qOnHNPE5xnFV8sCJZq6rhsoegi%2Bwlwp%2BY6kjggoOy8hMgnJ9QGzmBLgZq%2FK9BnYdzv9i%2FqQVSbBWHmgyu68kRbrcQh97ozPcn8D4%2B1y9faol%2FiDORkIDWb4bHluQU%2B&X-Amz-Signature=0cc7be6b87ce867ccd6c0342c6d5e1f2c3d801b3b40bf67baeadd45d20bbb327&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RUG5PH6B%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T164905Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDhqYvN2jF9BAKQGTtTcgxSq41lL9adnZVQvTNcl%2FzfmgIhAOxVw8iQFg2d5CCrLhAtNd92fQh9Gn%2Bwv2LFSkpUOInRKogECK3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxBpaJz4b0mu%2BThxU4q3ANLqbSNLuijHtgHA4Q8lqxvKZXiRvevSHATuMEzVLIzYoi8G7BHSUu1g%2BwBqORThWtSkS7uGabSwCR%2FHK9O5gEe0sMa94B3gCQFeWaFgIXW4vPlkysfMvmgdFF8%2FSZ%2FMe1vw7eyQLSDyhDjiBgG2c8DdQtQTms4KagUqYiIVYPPcor7TRZCqlOJgmer%2FRFTO8cukBuoK7H7VK04rdPemEcEeXkA13TYwn4PlSEdYchOo34H2FDa81CSLKTm2QekiQQC6wNy6mbYphQK8TnTolQ2rNuk%2F6Wv4d89QQjq2NBxzEVzFEb1hby9errSoUpmuhmzDRCT0dg7GrU5AKUk6JwOZSG695ZY2kpaQllH9A7i6yBi3%2BMBq2muP7r1n99tjJPhxJbdRIPLqNDQ2NWgPq9eHMFgB9eW%2BJI%2F36tZYvinqldR%2Bwr7zKvlV0D2bCj8T8EgK37yWLQ0hR5v4EuvVAXwmtgDpxbOJdRnwEhDz%2BH%2BvUw%2BtQSncV4mAMjH6%2FIhgP597vOArEihdxxRkZYwXbJpFGYNGk8RYQipupWZ%2FOW85np5IyIGyNMtGKrrw%2FNriCvOJOaTSSEJJeGHfOSJLryNwHsVl7zd9nSIlzgvDj2zQEJFuHoz7svJZQLCwzDvo9XYBjqkASnqDxcJszZH%2FUc4FubETH%2BrD6q8E0f3ooCuo6gu0ZVIGdi1qZmL%2BaSUYAbTcSZhHQJ2TJVatHJcOGfCSOvgaGOwIRS8o7qOnHNPE5xnFV8sCJZq6rhsoegi%2Bwlwp%2BY6kjggoOy8hMgnJ9QGzmBLgZq%2FK9BnYdzv9i%2FqQVSbBWHmgyu68kRbrcQh97ozPcn8D4%2B1y9faol%2FiDORkIDWb4bHluQU%2B&X-Amz-Signature=cbc6f2b7c7f3569e5ed890b166233a149c3c5f2dd6ada637d07bf4bf4fe1780e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RUG5PH6B%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T164905Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDhqYvN2jF9BAKQGTtTcgxSq41lL9adnZVQvTNcl%2FzfmgIhAOxVw8iQFg2d5CCrLhAtNd92fQh9Gn%2Bwv2LFSkpUOInRKogECK3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxBpaJz4b0mu%2BThxU4q3ANLqbSNLuijHtgHA4Q8lqxvKZXiRvevSHATuMEzVLIzYoi8G7BHSUu1g%2BwBqORThWtSkS7uGabSwCR%2FHK9O5gEe0sMa94B3gCQFeWaFgIXW4vPlkysfMvmgdFF8%2FSZ%2FMe1vw7eyQLSDyhDjiBgG2c8DdQtQTms4KagUqYiIVYPPcor7TRZCqlOJgmer%2FRFTO8cukBuoK7H7VK04rdPemEcEeXkA13TYwn4PlSEdYchOo34H2FDa81CSLKTm2QekiQQC6wNy6mbYphQK8TnTolQ2rNuk%2F6Wv4d89QQjq2NBxzEVzFEb1hby9errSoUpmuhmzDRCT0dg7GrU5AKUk6JwOZSG695ZY2kpaQllH9A7i6yBi3%2BMBq2muP7r1n99tjJPhxJbdRIPLqNDQ2NWgPq9eHMFgB9eW%2BJI%2F36tZYvinqldR%2Bwr7zKvlV0D2bCj8T8EgK37yWLQ0hR5v4EuvVAXwmtgDpxbOJdRnwEhDz%2BH%2BvUw%2BtQSncV4mAMjH6%2FIhgP597vOArEihdxxRkZYwXbJpFGYNGk8RYQipupWZ%2FOW85np5IyIGyNMtGKrrw%2FNriCvOJOaTSSEJJeGHfOSJLryNwHsVl7zd9nSIlzgvDj2zQEJFuHoz7svJZQLCwzDvo9XYBjqkASnqDxcJszZH%2FUc4FubETH%2BrD6q8E0f3ooCuo6gu0ZVIGdi1qZmL%2BaSUYAbTcSZhHQJ2TJVatHJcOGfCSOvgaGOwIRS8o7qOnHNPE5xnFV8sCJZq6rhsoegi%2Bwlwp%2BY6kjggoOy8hMgnJ9QGzmBLgZq%2FK9BnYdzv9i%2FqQVSbBWHmgyu68kRbrcQh97ozPcn8D4%2B1y9faol%2FiDORkIDWb4bHluQU%2B&X-Amz-Signature=93fd0b401d7e022c083509338904f995b4be8ea026db8c34bee7a3e2ec6bcc4d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RUG5PH6B%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T164905Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDhqYvN2jF9BAKQGTtTcgxSq41lL9adnZVQvTNcl%2FzfmgIhAOxVw8iQFg2d5CCrLhAtNd92fQh9Gn%2Bwv2LFSkpUOInRKogECK3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxBpaJz4b0mu%2BThxU4q3ANLqbSNLuijHtgHA4Q8lqxvKZXiRvevSHATuMEzVLIzYoi8G7BHSUu1g%2BwBqORThWtSkS7uGabSwCR%2FHK9O5gEe0sMa94B3gCQFeWaFgIXW4vPlkysfMvmgdFF8%2FSZ%2FMe1vw7eyQLSDyhDjiBgG2c8DdQtQTms4KagUqYiIVYPPcor7TRZCqlOJgmer%2FRFTO8cukBuoK7H7VK04rdPemEcEeXkA13TYwn4PlSEdYchOo34H2FDa81CSLKTm2QekiQQC6wNy6mbYphQK8TnTolQ2rNuk%2F6Wv4d89QQjq2NBxzEVzFEb1hby9errSoUpmuhmzDRCT0dg7GrU5AKUk6JwOZSG695ZY2kpaQllH9A7i6yBi3%2BMBq2muP7r1n99tjJPhxJbdRIPLqNDQ2NWgPq9eHMFgB9eW%2BJI%2F36tZYvinqldR%2Bwr7zKvlV0D2bCj8T8EgK37yWLQ0hR5v4EuvVAXwmtgDpxbOJdRnwEhDz%2BH%2BvUw%2BtQSncV4mAMjH6%2FIhgP597vOArEihdxxRkZYwXbJpFGYNGk8RYQipupWZ%2FOW85np5IyIGyNMtGKrrw%2FNriCvOJOaTSSEJJeGHfOSJLryNwHsVl7zd9nSIlzgvDj2zQEJFuHoz7svJZQLCwzDvo9XYBjqkASnqDxcJszZH%2FUc4FubETH%2BrD6q8E0f3ooCuo6gu0ZVIGdi1qZmL%2BaSUYAbTcSZhHQJ2TJVatHJcOGfCSOvgaGOwIRS8o7qOnHNPE5xnFV8sCJZq6rhsoegi%2Bwlwp%2BY6kjggoOy8hMgnJ9QGzmBLgZq%2FK9BnYdzv9i%2FqQVSbBWHmgyu68kRbrcQh97ozPcn8D4%2B1y9faol%2FiDORkIDWb4bHluQU%2B&X-Amz-Signature=4c5b007f449118ddd29ec4557cfd04cd0dec54e57295bf033c4bf830d2ead76e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667FB35CIS%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T164905Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCk57HIKG9r3onGAawo0HvOvwQ8guC2z1mAUVdogV%2BgowIhANb1isul7yBRurgXvS8FFQmojBJbKGQtLS%2FDxV8NyItwKogECK3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzieSCZ1FhxQGKP2Zoq3AM9er4FkH5%2BqTc6TAc9fGbaChhI9GOqOoBnDcBY%2FcGYMyORdoc%2FLx8pVBTtEUzU8Qalu2l%2Bqkf%2F0EKQMlfSsyc0GdGvKVXRCmOat%2BQueZpo%2FCc7TI5hUUftG7faa6pQvT0tOyIq4r11UKjNRjAhmYc0P9OQWeSezpjhMuEKN4zpXeYk9xXI4XbYcPGG%2BR5slm0%2FCX%2BH6QBuWpEQEjB8Wu%2BaxumLmhFHQk6M5k%2F7AI%2BQu0rEMYnKmm%2ByvTty80OZWyI1icSLjyeq54DklTucrZNcIbK5R%2B9NsdrdVDjVHQaIJs3ID2YF6FhorMD%2BzM12GRwaoa%2FVYepOLg64q52n8EFIjC7jnYP3kJcfyPewBrfd3EDPjvrP4A6z2ztWKGfzd1%2FzAUGaCkyCCoHZ4zWS4tOXb9fWeATwd8fTfs6tT%2BM9DKdzxX0UO3MHLEu9kt7Wl6gx98zBCiXDhUK7cuEYayqWZYaI62FJZDJ9ooW2M1Bnx1dfP46dMNs0FDxaQ3%2BwfGGBZkWk7pAgQLXx5BFRZTT3tcaW%2FSCHnhjJ%2F3cgrTVmrwR7npqgIbsPwrs9cWJGAo7e6um8P8fpo6nl%2Byz0Q4xjt4FYXmtxmMvv6JIfoXIjVBUdswI93x61w6VqsjDlptXYBjqkASTkC9iE0OQKNCBxoa%2FP7YXMsZy3IZSOasxbq8D%2BzS2w0jf0GAhThizH%2BfPIk3%2FBmUB5a1oj2AeLM4Cga7ZOuZkMHO4wFHJ%2FRZGjqU5%2BJFDICSKg7Mpk5XjHJFN78SdHXuIUr1imci3S2Wh%2BSDZ0Z3cJIH0ONE6RD6F6qIDnTRY6jJxFGJfOcCIVxPMyv2HDVkyb7xfyMeGBtXE2d5cVpwbHCe88&X-Amz-Signature=348208ea34d0ab0c1b795c243c10e1e847febb5c744052d1a87e16e47742ce85&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SDGQXQR4%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T164905Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIG9ATzx4lWdc0l38Y%2F0GUhc6Jd7L0OPaC3gGO95s9AXtAiEAheSAkFCsqGHUUye0yIJf23jwCyRZicZyqSgBiVUUNCUqiAQIrP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDFzuH9vbaDcxJJMYuircA5toGsCf%2FQ1yRSdFEB96yrNGxg5AMMLP9BYlXwBFmsZY3XUcvA%2BA7jXpijAjX9t9ZQWMMWYzodABfB9RxeCB6JhaB83%2FkETmzQ5f1XP2FKGoyiCT%2F6a%2FN%2F6ZaFWKkAbVslEpzNszo0EeFNaPl%2FwxFACyF%2B%2Bug3TR1Xs71urdBZSMHWzTuxLX1Kt6z7z%2Bx1gwTS%2F8f7kemD2Kl1TklJcHuVhF9enoF13m7aH3wUpywuujrbqDLETllsp5itenA6Rfkv1z9WwDxuRVPSz8MDQfuIqHtJHpctblKuOWmpwBSyvkcWA9nzHJcSElDED6VLMFW%2B7QI8AQ0GsnRTJKYS8wf%2FaLYhSuO9bKOcIAFpKy8uuPBt0idotqlAgvRicb7c1qwRdFwGBwEu9v9X%2B5aCAmY0n4e1mjWajuCKF37cqWkYwGyZlLDLfo3BaToaSfqW5PSse5MEuFVinmwcZGvyTCsW%2BDuPmrLJQ626zWO9cB5Y4N7cvbAFeOT5MYH%2FzhCzWPbwwbwblKtMePb8EuW48jbh306DIM%2FYVwyW%2B5J4wBa9Hp%2BSsyMThL39g8hGGge1JiXOIouM%2BbP6WTFWzx1N%2B3Smc6hMCRhzV3V00kfFFU28cagG6vvy7MnyDHfQlRMP2h1dgGOqUBLtVFz%2B9tem1KJpiGFggK3J9DnUUWmOddS5fF1pAjgTVoEovPxxgiAr2QtFtwSsiQJFDMcq2LArLXCm7kJ00Pl4Lw%2BOi%2BsmUh5M737hZ%2BmTkRYglxqvoJBK8UY6vp6RWgxs91iA9q8aNMCb5eajh4PhrhaGibQ9N6AjXS3iq7uOlbDDk4NHtR%2BR8Zzf2ie%2FkaYaBXp%2FXqJT8MQq%2BqaJleW5cEgBqs&X-Amz-Signature=3164160dfd0895956d2bb51021e34bdecd538b202e56e9cb2d45eb78a94ee104&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SDGQXQR4%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T164905Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIG9ATzx4lWdc0l38Y%2F0GUhc6Jd7L0OPaC3gGO95s9AXtAiEAheSAkFCsqGHUUye0yIJf23jwCyRZicZyqSgBiVUUNCUqiAQIrP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDFzuH9vbaDcxJJMYuircA5toGsCf%2FQ1yRSdFEB96yrNGxg5AMMLP9BYlXwBFmsZY3XUcvA%2BA7jXpijAjX9t9ZQWMMWYzodABfB9RxeCB6JhaB83%2FkETmzQ5f1XP2FKGoyiCT%2F6a%2FN%2F6ZaFWKkAbVslEpzNszo0EeFNaPl%2FwxFACyF%2B%2Bug3TR1Xs71urdBZSMHWzTuxLX1Kt6z7z%2Bx1gwTS%2F8f7kemD2Kl1TklJcHuVhF9enoF13m7aH3wUpywuujrbqDLETllsp5itenA6Rfkv1z9WwDxuRVPSz8MDQfuIqHtJHpctblKuOWmpwBSyvkcWA9nzHJcSElDED6VLMFW%2B7QI8AQ0GsnRTJKYS8wf%2FaLYhSuO9bKOcIAFpKy8uuPBt0idotqlAgvRicb7c1qwRdFwGBwEu9v9X%2B5aCAmY0n4e1mjWajuCKF37cqWkYwGyZlLDLfo3BaToaSfqW5PSse5MEuFVinmwcZGvyTCsW%2BDuPmrLJQ626zWO9cB5Y4N7cvbAFeOT5MYH%2FzhCzWPbwwbwblKtMePb8EuW48jbh306DIM%2FYVwyW%2B5J4wBa9Hp%2BSsyMThL39g8hGGge1JiXOIouM%2BbP6WTFWzx1N%2B3Smc6hMCRhzV3V00kfFFU28cagG6vvy7MnyDHfQlRMP2h1dgGOqUBLtVFz%2B9tem1KJpiGFggK3J9DnUUWmOddS5fF1pAjgTVoEovPxxgiAr2QtFtwSsiQJFDMcq2LArLXCm7kJ00Pl4Lw%2BOi%2BsmUh5M737hZ%2BmTkRYglxqvoJBK8UY6vp6RWgxs91iA9q8aNMCb5eajh4PhrhaGibQ9N6AjXS3iq7uOlbDDk4NHtR%2BR8Zzf2ie%2FkaYaBXp%2FXqJT8MQq%2BqaJleW5cEgBqs&X-Amz-Signature=22a15fa7ce57fd343e3a7ff0664168659563410b1b3ee8ed5ce13f5699b2c70c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
