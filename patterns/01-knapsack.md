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

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QXRDND3N%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T153407Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGgaCXVzLXdlc3QtMiJGMEQCID6uPaLGmZNPutrVBevkl%2BWnvR%2Fz%2Byp%2Ffg%2FFN9jYIDEFAiAe9iK1WQ0QSrdgZHBTxxUi1c3TPsaHJ4Jbuxg5f0nD3CqOBAgwEAAaDDYzNzQyMzE4MzgwNSIMKjbMk8W%2Bm6N7Z8l2KusD0Bw5vVwvp9Nm9k5dA4K2e8R63vH1fl5tRSpos%2FCe1vvCQXbGjVw%2BUXk9kHgGokdkROEe9fF6cytAQxjy8NcN5s8h4tL6ri%2BofInSx%2FXo07uTVQuv6F%2FXEuTJG67OaOhS5VTHAFJj9S%2FthFhZCW5HvfzhTHtF2WdHN9DnJ6R%2FmR%2BNIA3RP2C9fB4%2FLjcuMoSMXwolVspR%2BPWhtSpHU0cr3UO1AsXiCgmkXP4BOp2QoORjv22%2BaCGxGzE9Zlgm%2BNqttmLG3hlTHm%2FK6nghJgAA6rp8%2F3Gi1whzV95Aa21KnWGnNTHxcgHLchn8f%2FrH6%2FmkqZ2BaYz804Cqho07u%2BtnOOJ32KuMN1Ew%2BLr7yzTQQX6j6KVe22h0r7XEPJOhRJfTO0YDq6Bsfwm63bul4eMnAxLgJmryS%2BhQ%2FfIgEno8STyj0DRJiU7ZStNlZUddnxaq%2FZAOIN4cqwPX0GQqr%2B%2FVLKZ9r2LZMeJA3UzY0US3apPheKT63%2FXkkgSJ8SyUv6zCvLrGUitIb3W%2B6QZKXzbc90yQM0FTjSZjJjvtxyhPJGIWFF5oAIHdZC6e0hM23rluKHvIQGgSA297nkZl7Mt830SM1Ui4FTaNfAVZ3g0vFpObw9P0JDf557hNFtpDRdnI%2BqAEJmOkwhntvDgwha2q2QY6lwEf2ZGRXX6PgGvPlh%2BOm7KZn57R65HXa4xy712mQm29YlPZPtS1LKbDPbUblR5QGFIm1ganh5Or%2BKFW%2BOpBQM2a0AezGks98cxP9Q3mZetboy470QOXsDE6Vq%2B%2Bekf%2B6eU9RBiwKKY9e%2BpmnyJ7PcY3f06%2F1W3v87HU8E4EOh0gOCThOgT1MeTJW84RE4Wj1qX%2F4Qdmi1k2&X-Amz-Signature=9a13ef7ca7c5a58af5c6f76d257ee10a94ffe2149b2ab9aae81b3c4a328d4f29&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8c4fb328a23b707f&x-notion-source=api)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QXRDND3N%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T153407Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGgaCXVzLXdlc3QtMiJGMEQCID6uPaLGmZNPutrVBevkl%2BWnvR%2Fz%2Byp%2Ffg%2FFN9jYIDEFAiAe9iK1WQ0QSrdgZHBTxxUi1c3TPsaHJ4Jbuxg5f0nD3CqOBAgwEAAaDDYzNzQyMzE4MzgwNSIMKjbMk8W%2Bm6N7Z8l2KusD0Bw5vVwvp9Nm9k5dA4K2e8R63vH1fl5tRSpos%2FCe1vvCQXbGjVw%2BUXk9kHgGokdkROEe9fF6cytAQxjy8NcN5s8h4tL6ri%2BofInSx%2FXo07uTVQuv6F%2FXEuTJG67OaOhS5VTHAFJj9S%2FthFhZCW5HvfzhTHtF2WdHN9DnJ6R%2FmR%2BNIA3RP2C9fB4%2FLjcuMoSMXwolVspR%2BPWhtSpHU0cr3UO1AsXiCgmkXP4BOp2QoORjv22%2BaCGxGzE9Zlgm%2BNqttmLG3hlTHm%2FK6nghJgAA6rp8%2F3Gi1whzV95Aa21KnWGnNTHxcgHLchn8f%2FrH6%2FmkqZ2BaYz804Cqho07u%2BtnOOJ32KuMN1Ew%2BLr7yzTQQX6j6KVe22h0r7XEPJOhRJfTO0YDq6Bsfwm63bul4eMnAxLgJmryS%2BhQ%2FfIgEno8STyj0DRJiU7ZStNlZUddnxaq%2FZAOIN4cqwPX0GQqr%2B%2FVLKZ9r2LZMeJA3UzY0US3apPheKT63%2FXkkgSJ8SyUv6zCvLrGUitIb3W%2B6QZKXzbc90yQM0FTjSZjJjvtxyhPJGIWFF5oAIHdZC6e0hM23rluKHvIQGgSA297nkZl7Mt830SM1Ui4FTaNfAVZ3g0vFpObw9P0JDf557hNFtpDRdnI%2BqAEJmOkwhntvDgwha2q2QY6lwEf2ZGRXX6PgGvPlh%2BOm7KZn57R65HXa4xy712mQm29YlPZPtS1LKbDPbUblR5QGFIm1ganh5Or%2BKFW%2BOpBQM2a0AezGks98cxP9Q3mZetboy470QOXsDE6Vq%2B%2Bekf%2B6eU9RBiwKKY9e%2BpmnyJ7PcY3f06%2F1W3v87HU8E4EOh0gOCThOgT1MeTJW84RE4Wj1qX%2F4Qdmi1k2&X-Amz-Signature=f12bd8994e8610428b8cd9f4d1958dd3794235a2b28c4028eae3271d6594b750&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4d3e581759077a4e&x-notion-source=api)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QXRDND3N%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T153407Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGgaCXVzLXdlc3QtMiJGMEQCID6uPaLGmZNPutrVBevkl%2BWnvR%2Fz%2Byp%2Ffg%2FFN9jYIDEFAiAe9iK1WQ0QSrdgZHBTxxUi1c3TPsaHJ4Jbuxg5f0nD3CqOBAgwEAAaDDYzNzQyMzE4MzgwNSIMKjbMk8W%2Bm6N7Z8l2KusD0Bw5vVwvp9Nm9k5dA4K2e8R63vH1fl5tRSpos%2FCe1vvCQXbGjVw%2BUXk9kHgGokdkROEe9fF6cytAQxjy8NcN5s8h4tL6ri%2BofInSx%2FXo07uTVQuv6F%2FXEuTJG67OaOhS5VTHAFJj9S%2FthFhZCW5HvfzhTHtF2WdHN9DnJ6R%2FmR%2BNIA3RP2C9fB4%2FLjcuMoSMXwolVspR%2BPWhtSpHU0cr3UO1AsXiCgmkXP4BOp2QoORjv22%2BaCGxGzE9Zlgm%2BNqttmLG3hlTHm%2FK6nghJgAA6rp8%2F3Gi1whzV95Aa21KnWGnNTHxcgHLchn8f%2FrH6%2FmkqZ2BaYz804Cqho07u%2BtnOOJ32KuMN1Ew%2BLr7yzTQQX6j6KVe22h0r7XEPJOhRJfTO0YDq6Bsfwm63bul4eMnAxLgJmryS%2BhQ%2FfIgEno8STyj0DRJiU7ZStNlZUddnxaq%2FZAOIN4cqwPX0GQqr%2B%2FVLKZ9r2LZMeJA3UzY0US3apPheKT63%2FXkkgSJ8SyUv6zCvLrGUitIb3W%2B6QZKXzbc90yQM0FTjSZjJjvtxyhPJGIWFF5oAIHdZC6e0hM23rluKHvIQGgSA297nkZl7Mt830SM1Ui4FTaNfAVZ3g0vFpObw9P0JDf557hNFtpDRdnI%2BqAEJmOkwhntvDgwha2q2QY6lwEf2ZGRXX6PgGvPlh%2BOm7KZn57R65HXa4xy712mQm29YlPZPtS1LKbDPbUblR5QGFIm1ganh5Or%2BKFW%2BOpBQM2a0AezGks98cxP9Q3mZetboy470QOXsDE6Vq%2B%2Bekf%2B6eU9RBiwKKY9e%2BpmnyJ7PcY3f06%2F1W3v87HU8E4EOh0gOCThOgT1MeTJW84RE4Wj1qX%2F4Qdmi1k2&X-Amz-Signature=3a12901dc356413969b2627d41943bd6e7560b824ee52c6a9326575a4d6e4d9f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=27c8007213f46fcd&x-notion-source=api)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Y6PEI3JY%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T153407Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGgaCXVzLXdlc3QtMiJHMEUCIGJC9eeFW4giR79Ru6qPiHam5GEIeQmjsXN2M6fX4oOhAiEA45rEZbuRtHKCycdNkaCS4cYVhTmWdpCTwakE9pe%2BS8EqjgQIMBAAGgw2Mzc0MjMxODM4MDUiDJIqRPjp0ZHZRVDbKyrrA%2F21faVweqqquYy6A3I5Ayod7B5uMxVb5TFvpooGtqkA7LFV7VZ7JHJIe5Z2VpDvy%2Fj0dbtbzEJb3noS2cyBU3kn2xisODJ1u52Qd9oOthOSBqpCEL7ICtlprwmr5dBzllD%2FSVh3dmELAtonNj%2FOl2lLTI%2FFqrBUuQlJyz6W47iRzQhLThP2myHwJP7LPLEBk41JCm%2BMzoSpesnQhZQGAlJiqAk%2F45omwhwj%2FO1R5NnLqiLqc4m2ojEE1hevBALhQN8i70I6u6BcTcwGVKWOwSPfkeIBov%2FNgTyBa0i%2FrY%2B9P%2BuCx55FczKwAI9vN20434SSfcymm0EUI6oEPhaa8fjKz%2B1H1dG9ZFzkqE%2BzT3R5X8cdKK%2Be9QxM9msnN%2FK3OZ%2FOcr%2Bmi%2FfSojjFPAXpwD%2FwU3YBPVGiDNVkXmsvzutSyDJAU%2BtBgDODuifC1mmUJXY4vI2fX5M8yl9fqnn8pcrFbtrg%2FH7WrCiz%2BWIvovagOA5MSv6bxRPr%2Bde1bHDk%2FvisAbvS00KSMXHEtkTdSJp5BoMVCpi8LynIQeOkeiQx65b5vE5hlroiY43BJKoDE5uJ%2FfGjB5k%2BPth3p0POFFYfmvovksMd7kAWcZtT1aiUdSz8pwyCTyyW4mIhEBV0RarljEc1%2FHDQOyDCMNysqtkGOpYBzuubsinEghutChAaz3ZSgiF4ylPJLdPoPuw3rckCJFV%2B%2FWQfOkxbMvW%2FsUjF5RjVIf1Bf3JQF8RqIy0%2FjqojSKF0VJd%2FtrRbSd0Cj%2FA3OmLw2%2FWG%2BBQPfbju%2BdkDP6FtnmjAG4TtO5O55ywSxKzd66iB3GGcfsabstclL%2FI98ZgRBX4fPqGw8WUY1TL4t71sfIJBYJ9J&X-Amz-Signature=fd3b791b8848c5c2a10f6278a168e57853afd40586a61fe5ec9977677a0d3148&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0557560dcfef4da6&x-notion-source=api)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Y6PEI3JY%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T153407Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGgaCXVzLXdlc3QtMiJHMEUCIGJC9eeFW4giR79Ru6qPiHam5GEIeQmjsXN2M6fX4oOhAiEA45rEZbuRtHKCycdNkaCS4cYVhTmWdpCTwakE9pe%2BS8EqjgQIMBAAGgw2Mzc0MjMxODM4MDUiDJIqRPjp0ZHZRVDbKyrrA%2F21faVweqqquYy6A3I5Ayod7B5uMxVb5TFvpooGtqkA7LFV7VZ7JHJIe5Z2VpDvy%2Fj0dbtbzEJb3noS2cyBU3kn2xisODJ1u52Qd9oOthOSBqpCEL7ICtlprwmr5dBzllD%2FSVh3dmELAtonNj%2FOl2lLTI%2FFqrBUuQlJyz6W47iRzQhLThP2myHwJP7LPLEBk41JCm%2BMzoSpesnQhZQGAlJiqAk%2F45omwhwj%2FO1R5NnLqiLqc4m2ojEE1hevBALhQN8i70I6u6BcTcwGVKWOwSPfkeIBov%2FNgTyBa0i%2FrY%2B9P%2BuCx55FczKwAI9vN20434SSfcymm0EUI6oEPhaa8fjKz%2B1H1dG9ZFzkqE%2BzT3R5X8cdKK%2Be9QxM9msnN%2FK3OZ%2FOcr%2Bmi%2FfSojjFPAXpwD%2FwU3YBPVGiDNVkXmsvzutSyDJAU%2BtBgDODuifC1mmUJXY4vI2fX5M8yl9fqnn8pcrFbtrg%2FH7WrCiz%2BWIvovagOA5MSv6bxRPr%2Bde1bHDk%2FvisAbvS00KSMXHEtkTdSJp5BoMVCpi8LynIQeOkeiQx65b5vE5hlroiY43BJKoDE5uJ%2FfGjB5k%2BPth3p0POFFYfmvovksMd7kAWcZtT1aiUdSz8pwyCTyyW4mIhEBV0RarljEc1%2FHDQOyDCMNysqtkGOpYBzuubsinEghutChAaz3ZSgiF4ylPJLdPoPuw3rckCJFV%2B%2FWQfOkxbMvW%2FsUjF5RjVIf1Bf3JQF8RqIy0%2FjqojSKF0VJd%2FtrRbSd0Cj%2FA3OmLw2%2FWG%2BBQPfbju%2BdkDP6FtnmjAG4TtO5O55ywSxKzd66iB3GGcfsabstclL%2FI98ZgRBX4fPqGw8WUY1TL4t71sfIJBYJ9J&X-Amz-Signature=d1bfb8075cc5a10b1c6bff956b7734816d56668a7e4ab3ebc356158bb7cfa632&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=69fa8925c27f1d57&x-notion-source=api)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Y6PEI3JY%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T153407Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGgaCXVzLXdlc3QtMiJHMEUCIGJC9eeFW4giR79Ru6qPiHam5GEIeQmjsXN2M6fX4oOhAiEA45rEZbuRtHKCycdNkaCS4cYVhTmWdpCTwakE9pe%2BS8EqjgQIMBAAGgw2Mzc0MjMxODM4MDUiDJIqRPjp0ZHZRVDbKyrrA%2F21faVweqqquYy6A3I5Ayod7B5uMxVb5TFvpooGtqkA7LFV7VZ7JHJIe5Z2VpDvy%2Fj0dbtbzEJb3noS2cyBU3kn2xisODJ1u52Qd9oOthOSBqpCEL7ICtlprwmr5dBzllD%2FSVh3dmELAtonNj%2FOl2lLTI%2FFqrBUuQlJyz6W47iRzQhLThP2myHwJP7LPLEBk41JCm%2BMzoSpesnQhZQGAlJiqAk%2F45omwhwj%2FO1R5NnLqiLqc4m2ojEE1hevBALhQN8i70I6u6BcTcwGVKWOwSPfkeIBov%2FNgTyBa0i%2FrY%2B9P%2BuCx55FczKwAI9vN20434SSfcymm0EUI6oEPhaa8fjKz%2B1H1dG9ZFzkqE%2BzT3R5X8cdKK%2Be9QxM9msnN%2FK3OZ%2FOcr%2Bmi%2FfSojjFPAXpwD%2FwU3YBPVGiDNVkXmsvzutSyDJAU%2BtBgDODuifC1mmUJXY4vI2fX5M8yl9fqnn8pcrFbtrg%2FH7WrCiz%2BWIvovagOA5MSv6bxRPr%2Bde1bHDk%2FvisAbvS00KSMXHEtkTdSJp5BoMVCpi8LynIQeOkeiQx65b5vE5hlroiY43BJKoDE5uJ%2FfGjB5k%2BPth3p0POFFYfmvovksMd7kAWcZtT1aiUdSz8pwyCTyyW4mIhEBV0RarljEc1%2FHDQOyDCMNysqtkGOpYBzuubsinEghutChAaz3ZSgiF4ylPJLdPoPuw3rckCJFV%2B%2FWQfOkxbMvW%2FsUjF5RjVIf1Bf3JQF8RqIy0%2FjqojSKF0VJd%2FtrRbSd0Cj%2FA3OmLw2%2FWG%2BBQPfbju%2BdkDP6FtnmjAG4TtO5O55ywSxKzd66iB3GGcfsabstclL%2FI98ZgRBX4fPqGw8WUY1TL4t71sfIJBYJ9J&X-Amz-Signature=38888d89d3cb23065a8b3e763f3171a86be7a0e1caa017f093e838860ef8a6c0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1cde3089948edd1d&x-notion-source=api)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Y6PEI3JY%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T153407Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGgaCXVzLXdlc3QtMiJHMEUCIGJC9eeFW4giR79Ru6qPiHam5GEIeQmjsXN2M6fX4oOhAiEA45rEZbuRtHKCycdNkaCS4cYVhTmWdpCTwakE9pe%2BS8EqjgQIMBAAGgw2Mzc0MjMxODM4MDUiDJIqRPjp0ZHZRVDbKyrrA%2F21faVweqqquYy6A3I5Ayod7B5uMxVb5TFvpooGtqkA7LFV7VZ7JHJIe5Z2VpDvy%2Fj0dbtbzEJb3noS2cyBU3kn2xisODJ1u52Qd9oOthOSBqpCEL7ICtlprwmr5dBzllD%2FSVh3dmELAtonNj%2FOl2lLTI%2FFqrBUuQlJyz6W47iRzQhLThP2myHwJP7LPLEBk41JCm%2BMzoSpesnQhZQGAlJiqAk%2F45omwhwj%2FO1R5NnLqiLqc4m2ojEE1hevBALhQN8i70I6u6BcTcwGVKWOwSPfkeIBov%2FNgTyBa0i%2FrY%2B9P%2BuCx55FczKwAI9vN20434SSfcymm0EUI6oEPhaa8fjKz%2B1H1dG9ZFzkqE%2BzT3R5X8cdKK%2Be9QxM9msnN%2FK3OZ%2FOcr%2Bmi%2FfSojjFPAXpwD%2FwU3YBPVGiDNVkXmsvzutSyDJAU%2BtBgDODuifC1mmUJXY4vI2fX5M8yl9fqnn8pcrFbtrg%2FH7WrCiz%2BWIvovagOA5MSv6bxRPr%2Bde1bHDk%2FvisAbvS00KSMXHEtkTdSJp5BoMVCpi8LynIQeOkeiQx65b5vE5hlroiY43BJKoDE5uJ%2FfGjB5k%2BPth3p0POFFYfmvovksMd7kAWcZtT1aiUdSz8pwyCTyyW4mIhEBV0RarljEc1%2FHDQOyDCMNysqtkGOpYBzuubsinEghutChAaz3ZSgiF4ylPJLdPoPuw3rckCJFV%2B%2FWQfOkxbMvW%2FsUjF5RjVIf1Bf3JQF8RqIy0%2FjqojSKF0VJd%2FtrRbSd0Cj%2FA3OmLw2%2FWG%2BBQPfbju%2BdkDP6FtnmjAG4TtO5O55ywSxKzd66iB3GGcfsabstclL%2FI98ZgRBX4fPqGw8WUY1TL4t71sfIJBYJ9J&X-Amz-Signature=3c744b75f5105331dbb5f0ceb7b0c61017f869e692e565f9ab55619e336dd6ad&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ea88c8a0fdb441c7&x-notion-source=api)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667QPPUVI7%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T153408Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGgaCXVzLXdlc3QtMiJGMEQCIBqxamc%2BevZNLNb1uLpo74n%2BZsK1U9UMENvP%2BLHRiIBCAiAf4ayiommxKVTn1yxvFiaVPkYons%2B6Xi0JDwKvM%2B3zvSqOBAgwEAAaDDYzNzQyMzE4MzgwNSIML7I3GEUXIzSzh3CzKusDkHH7IBDm8cAJay1vbHHD1KmiGYOoV1xyGWGfLKj4u%2FHFyPzSK5KNKK2EhOPZf8w2OvB8OmzLN5tKhy1kOjzOEbx0A1FS%2B5VWoa3Wtq3Pm1jJzq%2B08veNPDFACNXi5a8BlDdDxmkATN58P5wOB1rlTwWimVZwP2CMINn%2BGsXSpYS54nLqcQVKHzRGxNv4G6OitRGNt3bTyxa5JVSDEImtjFSMM%2BJhC%2FHsfhb5g7YwdoqRoMt%2FiFOTm%2FPrAP1q6JKB%2FDXWYLrxqv6j9u6tDCK9jA5dv2wqIwrwo2rJNG54v5MsEkdz1cUuZ3b91DcqgWGm7r%2FwyaLPpbxq%2FmvD6tGNP782vS7zznbojjbD%2BhYxQf13cR3nAepW0c6EVxvRCIGTz7ifQs2BsJi2ljSpLGFBTTmL6loyJTWMN54S7Nbfgaikidi3kWwUnf3tZ1Q1eeG%2Bo0fp91S8%2BfYgnToIdcnehS2iBw5C%2FZOaFxMcM6NsDoaU7MNrbI%2BosJrSW7zyc5SSSYHzlHoWGX805ERgJyGo3UYTYR4c5%2BBN327Ikk1xLS6%2BEfbKtzkZlkTEmZ2oWQoxOXIm00YEMRRoCeVPc%2BTFPh4MzGFCSLl5LLgcKHH0MdQnDiRXMo9bsgC3vL5N1yi9fPPBUNBua0sdeWUw0K%2Bq2QY6lwEQ881OV9PLrrzGRT2HRYP8yY%2B5YDHfKWZERtW%2F5BYIaIO1CioVhriNrhG9LauijOwub1PVL8EfkhhbBdwQqiFlaf5ZZRMlp%2F3WdevsjKG8FW91N1%2BPJlK20iQ2GcXtF%2Bz2cvaLwKGNqM3vhrda2UspTZFZdlBDNJROZXZrEen%2BUxj352EIDLp%2BbVn97YB%2FyhYx0ZOsrP3T&X-Amz-Signature=b7ca2bc704b532747de8ed1c3590daf97f0d56f0d53a4563d60682e08b411986&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=54d08681a7d55e20&x-notion-source=api)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466R3I65RGK%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T153408Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGgaCXVzLXdlc3QtMiJHMEUCIQDVLWHXuEBRhPBeert2YFAEJ%2BPh1dsxl2EaLrP3a0nt1AIgL0wi8kXfoPrTu9S12KN0510uKd9fFdPCFiVlWkpaskEqjgQIMBAAGgw2Mzc0MjMxODM4MDUiDHRigMIqsOMrFqvwVSrrAzhuYppFSAJa5v3M5cgowD1ncnV%2FPN1l%2B2DtvcGaUAwPYpqyY7bjgx4PVTDceRIAAfPG73VdaLh4uufs1JeKxCqR2CVCKCmdG6z5tH9hVq9%2FNXgiiZvX2jKRNdFgtLhQvaUrVzKuUwYv3Ow6vmgphRDg0xBE6e%2F4l0q5m7zHVaIpflSsoPGaiIz67ueixBWp9VX0pVCVvIkSYzk7ggVgJjGOSpKUc70iwSvtVUYx0N1kq19v23CTd2ZWS52XhNxppHD3iXtsy2rRW%2BnDlc%2FMf4Bhyr0UpcnqnFz7yODuupI9UeELfYSyTJQLIHc8ARMj%2FkHT4FqzusdsiNt9CtS2ukJ4%2BTDd8dThcftju7CR6uNauQCvktAlRHTd3H5a%2BTmghBg3bgSUOUgJkKwrt48BFhE3lyBeMC38mIt3CqttndkIVCitbuUKsHNp15UL3oxM9PBS887ZQikaVe5ZI0Wgmk9fmXthn7zfuKH30q3a4q1YluXgUB99blzQvC8quCYRnWHp6XyozPUZZeUUI9WdC6VjSmH3EoCzEOV4u5Wnpv%2FU7OL4eB6tKDJ9WqU0H%2BtN2gOEJlMO518%2B4bk1b4%2B4MyCjdGm2wyXqY00iYeGmaTc1RlGoo%2BydyD9U3IHbI710rUQYd0W7OxI75SVAMIOtqtkGOpYBlCvP%2BFgCP%2B70eH0wm6PTHIDyeSfd9YSDsB4keVb0Kwi%2BvCyTD5Yn70TB%2BZ093pfP%2BWwpDV86etuZytR6r5dlqb5q7o%2F%2F7WsZjN6Hrg1hNJmgvwo0In51tfVCsGoSdsWZMhl6iZOWUySDb3EenytMDJTqXZF4v6%2F6gQCUOzGQFnazPqfQITZByKXIeN9YaFHWUSl8B222&X-Amz-Signature=9ad93d083eff412b258eccf4bc8a694aecb4ccea23bcc24eefeeeea90d73ba23&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=435c8a94977cc975&x-notion-source=api)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466R3I65RGK%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T153408Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGgaCXVzLXdlc3QtMiJHMEUCIQDVLWHXuEBRhPBeert2YFAEJ%2BPh1dsxl2EaLrP3a0nt1AIgL0wi8kXfoPrTu9S12KN0510uKd9fFdPCFiVlWkpaskEqjgQIMBAAGgw2Mzc0MjMxODM4MDUiDHRigMIqsOMrFqvwVSrrAzhuYppFSAJa5v3M5cgowD1ncnV%2FPN1l%2B2DtvcGaUAwPYpqyY7bjgx4PVTDceRIAAfPG73VdaLh4uufs1JeKxCqR2CVCKCmdG6z5tH9hVq9%2FNXgiiZvX2jKRNdFgtLhQvaUrVzKuUwYv3Ow6vmgphRDg0xBE6e%2F4l0q5m7zHVaIpflSsoPGaiIz67ueixBWp9VX0pVCVvIkSYzk7ggVgJjGOSpKUc70iwSvtVUYx0N1kq19v23CTd2ZWS52XhNxppHD3iXtsy2rRW%2BnDlc%2FMf4Bhyr0UpcnqnFz7yODuupI9UeELfYSyTJQLIHc8ARMj%2FkHT4FqzusdsiNt9CtS2ukJ4%2BTDd8dThcftju7CR6uNauQCvktAlRHTd3H5a%2BTmghBg3bgSUOUgJkKwrt48BFhE3lyBeMC38mIt3CqttndkIVCitbuUKsHNp15UL3oxM9PBS887ZQikaVe5ZI0Wgmk9fmXthn7zfuKH30q3a4q1YluXgUB99blzQvC8quCYRnWHp6XyozPUZZeUUI9WdC6VjSmH3EoCzEOV4u5Wnpv%2FU7OL4eB6tKDJ9WqU0H%2BtN2gOEJlMO518%2B4bk1b4%2B4MyCjdGm2wyXqY00iYeGmaTc1RlGoo%2BydyD9U3IHbI710rUQYd0W7OxI75SVAMIOtqtkGOpYBlCvP%2BFgCP%2B70eH0wm6PTHIDyeSfd9YSDsB4keVb0Kwi%2BvCyTD5Yn70TB%2BZ093pfP%2BWwpDV86etuZytR6r5dlqb5q7o%2F%2F7WsZjN6Hrg1hNJmgvwo0In51tfVCsGoSdsWZMhl6iZOWUySDb3EenytMDJTqXZF4v6%2F6gQCUOzGQFnazPqfQITZByKXIeN9YaFHWUSl8B222&X-Amz-Signature=e8d72cbb5331302e7ba3481390ee8bb82d57354aac6d10acd3cbda8e9428ee82&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f45b194727a9836f&x-notion-source=api)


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
