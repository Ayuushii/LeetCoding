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

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664DMSCTSS%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T162235Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFgaCXVzLXdlc3QtMiJIMEYCIQCx7ZEpx1XoOwEwMhoEcx%2Fn%2FgO08cjdZYV5LUrn%2FFMqRwIhAKWNPO8%2FwDOmY3ZoePItilZIDId9%2FEjj90WZ8eZ9VH6AKo4ECCAQABoMNjM3NDIzMTgzODA1IgxbCgYGQzmsH8KTLtUq6wM6mGJdOZi4x5k%2B2LuEwOIZ3g5nkTyxmci5oeScloKwyzPP8HqsF8i%2BT1bHOHvUGVvwN0jJP7Osf4thsi5%2F3FeSMZpe3JsVOOeQMWCU7begOVRiInrutR9bxV2mBG4Lqh%2F4EvvfUX2LcFHNE%2BqOeGZ7jKUp%2FbNLPJ8mLLZE0RCqot39smDUiEIOw5Dh3Nw2bLFu4V9LzHRkCAEIH1KTIvNxJv8zJODpBaOypghJeQFDAPpZ8OkbjMCVrEMix0Nqqk%2B6bkUQfm%2F6780pnOzr5ja5%2FkA8sqAnz25vl7Ez04GIUtTBdt3eqZO1lyWGhLyIR5SgkkwZr6mi96imPzwlTuZ9z3oCxKvzkhHbYZkxut2sH5dm63kOTJXkGmnCjy1ZfsjQXtNUg4yPVZRbXrtNLjfHEOxNZArkE3sfGOQN%2FwNlqJwNY22ChTPJYm8KDV%2F6jQjtu6TskSlmi%2BuLJu7%2FBKZ64cOXmQ90nh9s%2BV6aSUAUlBCkOidEWKxKTUD%2FIwQynvWkUX1ra%2FIWE3CCCTrXigkPNaJMDIt5jlKEXg%2FOe3yRUjZajEPB7AScqrbnyuyd7s3cNy6iUjYzsA1etsgqNVXXLXzNXJ%2FFMT6qMqhv6TJlep6K8tnmw3y%2FMIGQfdD1EkSrYU2kCPhkAwm83jDait%2FZBjqVATuLmUOaEivA5ZnmS06J3tA9pRFcpB3UeHIof0OgjYirs%2FOyHdIqGTZTFiJ8lB3GmP0uyVmV0ZvV6i6c8FqLc9Fm90xH3muk%2F4H2tUhalAxkhlTQU2QbgEvynGD2Jv0cx5vMqm0dZG0uniOMBhjXiTdsnkHAeDhEVuHGRG7OfOopXRUIFtXEFXq4kLzGPZ3UPc5xCfVF&X-Amz-Signature=f8aec0a918555166d6a73ef935afcde41c5ce17e11b976cf9baeda7eba1e545e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b65524723bbf7afd&x-notion-source=api)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664DMSCTSS%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T162235Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFgaCXVzLXdlc3QtMiJIMEYCIQCx7ZEpx1XoOwEwMhoEcx%2Fn%2FgO08cjdZYV5LUrn%2FFMqRwIhAKWNPO8%2FwDOmY3ZoePItilZIDId9%2FEjj90WZ8eZ9VH6AKo4ECCAQABoMNjM3NDIzMTgzODA1IgxbCgYGQzmsH8KTLtUq6wM6mGJdOZi4x5k%2B2LuEwOIZ3g5nkTyxmci5oeScloKwyzPP8HqsF8i%2BT1bHOHvUGVvwN0jJP7Osf4thsi5%2F3FeSMZpe3JsVOOeQMWCU7begOVRiInrutR9bxV2mBG4Lqh%2F4EvvfUX2LcFHNE%2BqOeGZ7jKUp%2FbNLPJ8mLLZE0RCqot39smDUiEIOw5Dh3Nw2bLFu4V9LzHRkCAEIH1KTIvNxJv8zJODpBaOypghJeQFDAPpZ8OkbjMCVrEMix0Nqqk%2B6bkUQfm%2F6780pnOzr5ja5%2FkA8sqAnz25vl7Ez04GIUtTBdt3eqZO1lyWGhLyIR5SgkkwZr6mi96imPzwlTuZ9z3oCxKvzkhHbYZkxut2sH5dm63kOTJXkGmnCjy1ZfsjQXtNUg4yPVZRbXrtNLjfHEOxNZArkE3sfGOQN%2FwNlqJwNY22ChTPJYm8KDV%2F6jQjtu6TskSlmi%2BuLJu7%2FBKZ64cOXmQ90nh9s%2BV6aSUAUlBCkOidEWKxKTUD%2FIwQynvWkUX1ra%2FIWE3CCCTrXigkPNaJMDIt5jlKEXg%2FOe3yRUjZajEPB7AScqrbnyuyd7s3cNy6iUjYzsA1etsgqNVXXLXzNXJ%2FFMT6qMqhv6TJlep6K8tnmw3y%2FMIGQfdD1EkSrYU2kCPhkAwm83jDait%2FZBjqVATuLmUOaEivA5ZnmS06J3tA9pRFcpB3UeHIof0OgjYirs%2FOyHdIqGTZTFiJ8lB3GmP0uyVmV0ZvV6i6c8FqLc9Fm90xH3muk%2F4H2tUhalAxkhlTQU2QbgEvynGD2Jv0cx5vMqm0dZG0uniOMBhjXiTdsnkHAeDhEVuHGRG7OfOopXRUIFtXEFXq4kLzGPZ3UPc5xCfVF&X-Amz-Signature=596ba57552dce011db523071e14dd853002bfcd7e01691de3f48e32c7efd6b3f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0e912e38b9155ea0&x-notion-source=api)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664DMSCTSS%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T162235Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFgaCXVzLXdlc3QtMiJIMEYCIQCx7ZEpx1XoOwEwMhoEcx%2Fn%2FgO08cjdZYV5LUrn%2FFMqRwIhAKWNPO8%2FwDOmY3ZoePItilZIDId9%2FEjj90WZ8eZ9VH6AKo4ECCAQABoMNjM3NDIzMTgzODA1IgxbCgYGQzmsH8KTLtUq6wM6mGJdOZi4x5k%2B2LuEwOIZ3g5nkTyxmci5oeScloKwyzPP8HqsF8i%2BT1bHOHvUGVvwN0jJP7Osf4thsi5%2F3FeSMZpe3JsVOOeQMWCU7begOVRiInrutR9bxV2mBG4Lqh%2F4EvvfUX2LcFHNE%2BqOeGZ7jKUp%2FbNLPJ8mLLZE0RCqot39smDUiEIOw5Dh3Nw2bLFu4V9LzHRkCAEIH1KTIvNxJv8zJODpBaOypghJeQFDAPpZ8OkbjMCVrEMix0Nqqk%2B6bkUQfm%2F6780pnOzr5ja5%2FkA8sqAnz25vl7Ez04GIUtTBdt3eqZO1lyWGhLyIR5SgkkwZr6mi96imPzwlTuZ9z3oCxKvzkhHbYZkxut2sH5dm63kOTJXkGmnCjy1ZfsjQXtNUg4yPVZRbXrtNLjfHEOxNZArkE3sfGOQN%2FwNlqJwNY22ChTPJYm8KDV%2F6jQjtu6TskSlmi%2BuLJu7%2FBKZ64cOXmQ90nh9s%2BV6aSUAUlBCkOidEWKxKTUD%2FIwQynvWkUX1ra%2FIWE3CCCTrXigkPNaJMDIt5jlKEXg%2FOe3yRUjZajEPB7AScqrbnyuyd7s3cNy6iUjYzsA1etsgqNVXXLXzNXJ%2FFMT6qMqhv6TJlep6K8tnmw3y%2FMIGQfdD1EkSrYU2kCPhkAwm83jDait%2FZBjqVATuLmUOaEivA5ZnmS06J3tA9pRFcpB3UeHIof0OgjYirs%2FOyHdIqGTZTFiJ8lB3GmP0uyVmV0ZvV6i6c8FqLc9Fm90xH3muk%2F4H2tUhalAxkhlTQU2QbgEvynGD2Jv0cx5vMqm0dZG0uniOMBhjXiTdsnkHAeDhEVuHGRG7OfOopXRUIFtXEFXq4kLzGPZ3UPc5xCfVF&X-Amz-Signature=289094cde6ffd9ec74d9b5e4b43560b60c505ef070ebe8ad3569e5b971ea1b7d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=50d0fa736685a504&x-notion-source=api)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UNI2R6UO%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T162235Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFcaCXVzLXdlc3QtMiJHMEUCIQC3RtGmmQUooYHZ%2BW4KWpLPS4K7daqoHJYmSL7xDnf%2FsQIgVBpv5guKku05ihmzyF7TyAwhjEdBNoWkDIaehEIpnqkqjgQIHxAAGgw2Mzc0MjMxODM4MDUiDFU25gQCXU8KrbBtiyrrA%2BZyqIDxyyrNlZqXCATsK2ZcSaFQF8cb9sxiukYvzFzb%2BOb56lmTlCn3NWuRbsCHBgR9gD1HSdLf%2BAg1yCQhaMaIDxIqQEcSCl7G%2FqDlXobAyKDBgUPsXBLJLok9161lK4g0Ce06x5C%2FjvcGAWmf%2FMi5GkSo5LxpWOQG21A2yPqOmZe8h%2Fz1xxdiSwFZDt44tSOaE%2BayMb8sxAQVxP5hp62clLyGNHn1IT2iBRYCCfp2GJ0ODNWSit0HW41dFWdCvWwZU%2FAUYaMgrCDqTe2ISp5neMNUdfkpeTZMSJLQUXzTDKlBvseSYlb4OMR%2FBKuuLNnE5EIf%2BxZcLqjGfrHPAxU9sw6qlkv5oocpzOHVcrMVaAbDdDi2krO2efPoHzxyp4O7w6nnCrPyVppOYDw4dwz%2B3iS6YyeX35syOuy5WyjxTw%2FnTPZ0VJUT1utPsXd%2FVkV5XkLadKKs2VdQOChviF7%2Bg5E5Un%2BqpdqGs4OpsuuuzwipIe9VSOdnR9vM%2BgzJbUxtaZGYNsERewoYhsNWMiUuslad2vFC%2Bfan8DOJ5b8%2BaEJf55euCpynmjRgOlJfMqjIaI6VgiLPwl7fOFDzR2D8NF0TcAR5E5wcbmAsy%2FXHJKu0tHx0F2U136PcQDWt2n9nzey1Uwv7IAqUMJT73tkGOpYBOj%2B4V%2BPKvNXS1nxiNiHpy%2FFLqZKfdjwobrNe7Wsn2GUBwinZqqDqf349gr9Wb0GPYiSliKhoPCYuKU6zZknKEqLI6zEmWtCkDbC1uHWTZIsnKJ4pRx8Gat3xAlSVEhNmTdVEdHGD9K0zcTr3cJo7zspqzPFPCTZO%2F3hKXTkysUBsdCxwGqnqyb5jDe7CLC4tsBMotlqa&X-Amz-Signature=4667edb9d7a0326a5eedf92ef5b1c58fe9c56a10d9b2c0b1cd826111a7b0e515&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=aa050c9262caefa7&x-notion-source=api)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UNI2R6UO%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T162235Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFcaCXVzLXdlc3QtMiJHMEUCIQC3RtGmmQUooYHZ%2BW4KWpLPS4K7daqoHJYmSL7xDnf%2FsQIgVBpv5guKku05ihmzyF7TyAwhjEdBNoWkDIaehEIpnqkqjgQIHxAAGgw2Mzc0MjMxODM4MDUiDFU25gQCXU8KrbBtiyrrA%2BZyqIDxyyrNlZqXCATsK2ZcSaFQF8cb9sxiukYvzFzb%2BOb56lmTlCn3NWuRbsCHBgR9gD1HSdLf%2BAg1yCQhaMaIDxIqQEcSCl7G%2FqDlXobAyKDBgUPsXBLJLok9161lK4g0Ce06x5C%2FjvcGAWmf%2FMi5GkSo5LxpWOQG21A2yPqOmZe8h%2Fz1xxdiSwFZDt44tSOaE%2BayMb8sxAQVxP5hp62clLyGNHn1IT2iBRYCCfp2GJ0ODNWSit0HW41dFWdCvWwZU%2FAUYaMgrCDqTe2ISp5neMNUdfkpeTZMSJLQUXzTDKlBvseSYlb4OMR%2FBKuuLNnE5EIf%2BxZcLqjGfrHPAxU9sw6qlkv5oocpzOHVcrMVaAbDdDi2krO2efPoHzxyp4O7w6nnCrPyVppOYDw4dwz%2B3iS6YyeX35syOuy5WyjxTw%2FnTPZ0VJUT1utPsXd%2FVkV5XkLadKKs2VdQOChviF7%2Bg5E5Un%2BqpdqGs4OpsuuuzwipIe9VSOdnR9vM%2BgzJbUxtaZGYNsERewoYhsNWMiUuslad2vFC%2Bfan8DOJ5b8%2BaEJf55euCpynmjRgOlJfMqjIaI6VgiLPwl7fOFDzR2D8NF0TcAR5E5wcbmAsy%2FXHJKu0tHx0F2U136PcQDWt2n9nzey1Uwv7IAqUMJT73tkGOpYBOj%2B4V%2BPKvNXS1nxiNiHpy%2FFLqZKfdjwobrNe7Wsn2GUBwinZqqDqf349gr9Wb0GPYiSliKhoPCYuKU6zZknKEqLI6zEmWtCkDbC1uHWTZIsnKJ4pRx8Gat3xAlSVEhNmTdVEdHGD9K0zcTr3cJo7zspqzPFPCTZO%2F3hKXTkysUBsdCxwGqnqyb5jDe7CLC4tsBMotlqa&X-Amz-Signature=eb08707ff64635e2794f0611a7ec83bcfee520fd551361ca592aa69bacc45623&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2de80aa93c9135f3&x-notion-source=api)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UNI2R6UO%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T162235Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFcaCXVzLXdlc3QtMiJHMEUCIQC3RtGmmQUooYHZ%2BW4KWpLPS4K7daqoHJYmSL7xDnf%2FsQIgVBpv5guKku05ihmzyF7TyAwhjEdBNoWkDIaehEIpnqkqjgQIHxAAGgw2Mzc0MjMxODM4MDUiDFU25gQCXU8KrbBtiyrrA%2BZyqIDxyyrNlZqXCATsK2ZcSaFQF8cb9sxiukYvzFzb%2BOb56lmTlCn3NWuRbsCHBgR9gD1HSdLf%2BAg1yCQhaMaIDxIqQEcSCl7G%2FqDlXobAyKDBgUPsXBLJLok9161lK4g0Ce06x5C%2FjvcGAWmf%2FMi5GkSo5LxpWOQG21A2yPqOmZe8h%2Fz1xxdiSwFZDt44tSOaE%2BayMb8sxAQVxP5hp62clLyGNHn1IT2iBRYCCfp2GJ0ODNWSit0HW41dFWdCvWwZU%2FAUYaMgrCDqTe2ISp5neMNUdfkpeTZMSJLQUXzTDKlBvseSYlb4OMR%2FBKuuLNnE5EIf%2BxZcLqjGfrHPAxU9sw6qlkv5oocpzOHVcrMVaAbDdDi2krO2efPoHzxyp4O7w6nnCrPyVppOYDw4dwz%2B3iS6YyeX35syOuy5WyjxTw%2FnTPZ0VJUT1utPsXd%2FVkV5XkLadKKs2VdQOChviF7%2Bg5E5Un%2BqpdqGs4OpsuuuzwipIe9VSOdnR9vM%2BgzJbUxtaZGYNsERewoYhsNWMiUuslad2vFC%2Bfan8DOJ5b8%2BaEJf55euCpynmjRgOlJfMqjIaI6VgiLPwl7fOFDzR2D8NF0TcAR5E5wcbmAsy%2FXHJKu0tHx0F2U136PcQDWt2n9nzey1Uwv7IAqUMJT73tkGOpYBOj%2B4V%2BPKvNXS1nxiNiHpy%2FFLqZKfdjwobrNe7Wsn2GUBwinZqqDqf349gr9Wb0GPYiSliKhoPCYuKU6zZknKEqLI6zEmWtCkDbC1uHWTZIsnKJ4pRx8Gat3xAlSVEhNmTdVEdHGD9K0zcTr3cJo7zspqzPFPCTZO%2F3hKXTkysUBsdCxwGqnqyb5jDe7CLC4tsBMotlqa&X-Amz-Signature=3c10b4759960b5922ec881b46f063c3d6d99bfbf4652b7d8b7090ba886721bb6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=09e9fc24803f92d1&x-notion-source=api)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UNI2R6UO%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T162235Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFcaCXVzLXdlc3QtMiJHMEUCIQC3RtGmmQUooYHZ%2BW4KWpLPS4K7daqoHJYmSL7xDnf%2FsQIgVBpv5guKku05ihmzyF7TyAwhjEdBNoWkDIaehEIpnqkqjgQIHxAAGgw2Mzc0MjMxODM4MDUiDFU25gQCXU8KrbBtiyrrA%2BZyqIDxyyrNlZqXCATsK2ZcSaFQF8cb9sxiukYvzFzb%2BOb56lmTlCn3NWuRbsCHBgR9gD1HSdLf%2BAg1yCQhaMaIDxIqQEcSCl7G%2FqDlXobAyKDBgUPsXBLJLok9161lK4g0Ce06x5C%2FjvcGAWmf%2FMi5GkSo5LxpWOQG21A2yPqOmZe8h%2Fz1xxdiSwFZDt44tSOaE%2BayMb8sxAQVxP5hp62clLyGNHn1IT2iBRYCCfp2GJ0ODNWSit0HW41dFWdCvWwZU%2FAUYaMgrCDqTe2ISp5neMNUdfkpeTZMSJLQUXzTDKlBvseSYlb4OMR%2FBKuuLNnE5EIf%2BxZcLqjGfrHPAxU9sw6qlkv5oocpzOHVcrMVaAbDdDi2krO2efPoHzxyp4O7w6nnCrPyVppOYDw4dwz%2B3iS6YyeX35syOuy5WyjxTw%2FnTPZ0VJUT1utPsXd%2FVkV5XkLadKKs2VdQOChviF7%2Bg5E5Un%2BqpdqGs4OpsuuuzwipIe9VSOdnR9vM%2BgzJbUxtaZGYNsERewoYhsNWMiUuslad2vFC%2Bfan8DOJ5b8%2BaEJf55euCpynmjRgOlJfMqjIaI6VgiLPwl7fOFDzR2D8NF0TcAR5E5wcbmAsy%2FXHJKu0tHx0F2U136PcQDWt2n9nzey1Uwv7IAqUMJT73tkGOpYBOj%2B4V%2BPKvNXS1nxiNiHpy%2FFLqZKfdjwobrNe7Wsn2GUBwinZqqDqf349gr9Wb0GPYiSliKhoPCYuKU6zZknKEqLI6zEmWtCkDbC1uHWTZIsnKJ4pRx8Gat3xAlSVEhNmTdVEdHGD9K0zcTr3cJo7zspqzPFPCTZO%2F3hKXTkysUBsdCxwGqnqyb5jDe7CLC4tsBMotlqa&X-Amz-Signature=66654d4b09e74a2b16f06426f693c92481ff8e839dfc9f4d97934b7696fdd38c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e96c278ef320a1e1&x-notion-source=api)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YHLJHUGT%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T162236Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFgaCXVzLXdlc3QtMiJHMEUCIQCU1YpnXQq%2BCobOBazRrtOP04Q31i1wNWQkLnlq6dV1AQIgG8IwY2xCEYP%2BzJk7wGXclZP9NJqPh9NMfWTxsnjqwvwqjgQIIRAAGgw2Mzc0MjMxODM4MDUiDHTLdVodG5TalafglyrrA17kmVzKjKNwNkXmzzmUbW14iVOQDUUYR%2FmXWx6UGJn5CxRACk5qtRoWlpi9Wexew8TlQzUE1ZSmdKWZFUVUpf7LhO%2FPnzmVGvyj3zDVPVqdkNQPoB47msWtyC0mzb6g5DmcVKDjj9zn4hTRtoA9GgFu6f%2BtmifjGYLnCadWx9R5SrchHy70B8uRcA%2BmQha9QDopNRL1VattJwlhDG43fYbKrYugQrnvQ4ZM6ZICFkLdXLNeW3ghO3XKpK9ux79EIm4pimTt5qOzXZkmXinZn2cL5YFd6Yhrt78T0aopQiV3SZr3HFBjaQrrEIUw0t%2F4%2FsrkJHageUGsIGHUi6JeNpEFQgrtE1co3EMSsB0QyOm5oEQ7ny8U7B7A7WxwV4N31JbZkcKdrl%2BecYjRDu0Nbi4UwI0Dfp4kLRXHOPfizKnSsrBI%2FLt4Q4nzXPGE5jBjksu86jzeRXQAJJ16BZUE4S2LtmU6VuKNgxEAtm3WX7p%2FwgIw5D9xmt2GoL%2BUQlfW9lwQg6TCq8%2FEgZHhFsjFGUXwVfTHYna0GCSWJzonW9bVXljqBQbiuDg%2BHl1wVxii1%2BbtToYtYn%2F9i0poE4%2B2x%2BpGtv6qiTkMD2iQjDD8NAx2D%2BrcQfpE%2FFK1f14IXizc8PfFWnsjy8MsZyvZMK%2BS39kGOpYBtoDxWylISvVDYmt45hgRYYV32wx6m64yUne3YonMKb3JcINQevY48IcBXt8FUINPWFVRl2nGzVloqNdgKIdrME0pBIBtbIi%2B7ntN2qkvJ2ngPHpeeLYCMctRms%2B37LMphSo8BvcX3K7wA3oiblvcHfpmHifdAXuHL8NpmV%2BL7R1IScG6lAyfiYf0G12Zxkw3lk7A9QiU&X-Amz-Signature=6d044eb7c430ac1d41d25ace2ee8c7ee2d2fc13b32c19c1492c0c560d504b2cb&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ee43236f1d048539&x-notion-source=api)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VOOXDLVL%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T162236Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFgaCXVzLXdlc3QtMiJIMEYCIQDowcUnYl1W93k%2BXhGwtxHiqoHCThkG%2F1kyIF5RtOI2AgIhAP8yXyC%2Bb%2B8ic%2FPH1cKmaVgjs%2BwY7XGzjlvTgde%2F%2F9%2FkKo4ECCAQABoMNjM3NDIzMTgzODA1IgxoeWHMTmepo6TH3Tsq6wNyT5tmOcTEemySOal0%2B1vfDtRXPdCH61rJ0972Qs3D8x2QRcBFA8y%2BCdlevXt1eXjZzWGd%2Faboi6LxUYSbA8y6%2BvXyIXxw8FscNOz3j4CYiR8vSKFZPi4W5rXQEuElrpOlmNKVjLiaZOsWw%2FfXEPkoOQnVzlaWqEnFqxI%2Bsb6%2FRgtsgAtYaDLYmFsGgkU7cv6J4u0SWTfKHNcTNabtCH828dsjCZwTxNkDYl15S2%2BgfVdhnshQIXfgWUCj5arx%2F4%2FVFawDvk1zTblUpGohQmWuNSuOw97n7VTy6w4vJTEWXUzxHFfb0P4NhznG8P4%2FhxTtfP2LfuXRTnjZCqkM1tyuq9tMVBRUsI54JY1zn%2BC7kxrGK9mjzGufYAN05iT57VScRB2RlotsyajmuRlvltht2gGinJLuWxBAYL4wKMltEBfZNRdBngG9PIq0xgp6yj%2F8Z6bJPpFE4%2Bc3Xm3T8D%2B6v0Qw5R9Vj0Gece%2BDPEOA0IDq6O5I9PrkUC9Ympqzd%2FOjIkkY%2FGgdlJn%2FgEW5KZUpiznH822K3tfEkH21T%2F1R8idJhZNlpyYlewzEkcjnHUIqbshj8iOigRsfovIxIUeLzaoIeSh1NFb47s2iF6ktnD6uHNwYWBS4wXAsVkP6TO6vgpMvcfCUw%2F31tzDkld%2FZBjqVAQhPCJmPVWmoFbxw6Hsse7PNNxTUKx8EmtCmyNn2g4jhtoMoTUU2mnBIMgK8cV6tW%2B5s4ymTGjlEk9cavUn%2Byo3byTlumXaQXVzbUU9LL1hGmgKx3fTnJsl%2BEBKWH08DjOHell3C4NDLU8r6bc%2BYptfRKr5AluAmquq1idL37Eo4s8DVl%2F0uFvOHymPw8CBgROO3tRnl&X-Amz-Signature=713fccd85a0805100ac9ef39eed6f3e3348ef180719ce34d4d74bf6151eaf655&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6ad26bc97ab8645b&x-notion-source=api)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VOOXDLVL%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T162236Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFgaCXVzLXdlc3QtMiJIMEYCIQDowcUnYl1W93k%2BXhGwtxHiqoHCThkG%2F1kyIF5RtOI2AgIhAP8yXyC%2Bb%2B8ic%2FPH1cKmaVgjs%2BwY7XGzjlvTgde%2F%2F9%2FkKo4ECCAQABoMNjM3NDIzMTgzODA1IgxoeWHMTmepo6TH3Tsq6wNyT5tmOcTEemySOal0%2B1vfDtRXPdCH61rJ0972Qs3D8x2QRcBFA8y%2BCdlevXt1eXjZzWGd%2Faboi6LxUYSbA8y6%2BvXyIXxw8FscNOz3j4CYiR8vSKFZPi4W5rXQEuElrpOlmNKVjLiaZOsWw%2FfXEPkoOQnVzlaWqEnFqxI%2Bsb6%2FRgtsgAtYaDLYmFsGgkU7cv6J4u0SWTfKHNcTNabtCH828dsjCZwTxNkDYl15S2%2BgfVdhnshQIXfgWUCj5arx%2F4%2FVFawDvk1zTblUpGohQmWuNSuOw97n7VTy6w4vJTEWXUzxHFfb0P4NhznG8P4%2FhxTtfP2LfuXRTnjZCqkM1tyuq9tMVBRUsI54JY1zn%2BC7kxrGK9mjzGufYAN05iT57VScRB2RlotsyajmuRlvltht2gGinJLuWxBAYL4wKMltEBfZNRdBngG9PIq0xgp6yj%2F8Z6bJPpFE4%2Bc3Xm3T8D%2B6v0Qw5R9Vj0Gece%2BDPEOA0IDq6O5I9PrkUC9Ympqzd%2FOjIkkY%2FGgdlJn%2FgEW5KZUpiznH822K3tfEkH21T%2F1R8idJhZNlpyYlewzEkcjnHUIqbshj8iOigRsfovIxIUeLzaoIeSh1NFb47s2iF6ktnD6uHNwYWBS4wXAsVkP6TO6vgpMvcfCUw%2F31tzDkld%2FZBjqVAQhPCJmPVWmoFbxw6Hsse7PNNxTUKx8EmtCmyNn2g4jhtoMoTUU2mnBIMgK8cV6tW%2B5s4ymTGjlEk9cavUn%2Byo3byTlumXaQXVzbUU9LL1hGmgKx3fTnJsl%2BEBKWH08DjOHell3C4NDLU8r6bc%2BYptfRKr5AluAmquq1idL37Eo4s8DVl%2F0uFvOHymPw8CBgROO3tRnl&X-Amz-Signature=d5ae84fdd1c67d04bf13da73356437797987612ccab5fd42785094132df13603&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8e09241189151b6c&x-notion-source=api)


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
