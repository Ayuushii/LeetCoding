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

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TJCCU5JD%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T135200Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEB0aCXVzLXdlc3QtMiJIMEYCIQCfQjcm3WZYzfddnuLGlSWXkge9YtFH49UU9pbf%2BVUR1QIhAKZ1wWv49YBX7DUYlYGt21Fgbr7EVmkn1LTLSiLL5t3dKpcECOX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxNYojZYtjKVYmQjTYq6wNnihfYd4isuYoRxIKqUvsU3Mznc1YYNyz35n9VtenJyyVCuSPpFsY4fev1Z0obs9PosABv3BJfxXJoOC0by76oiub0N0rCSdpDUJTVLoHWX4zlBRSdpZyJnhddeXmJxzexZ91qDKZWkzEiIf0X769%2FcoHtZ6yjcOOYZpbqJ96YvAhr00oTC0AsvUzG8FNUIil%2BartkFTwWv0skzN%2FCYdJ0z1AJ3ENEMLXJYaf3POPF9KZVCQt47z6m4u3MURwsaZs%2Fxl10Cdd%2FMeFhFDKiJql2RPEtxgBNg%2FM181w5VzYukCwBf7oKwrLmjrUSadQSJOEwJMfqEtWg4ws2Y3nyRHMFvYPHn0EyWz%2FgdhZvU9Ewks%2BtwyI%2BjSSdZtYpLi0%2F620DBXnUmzPGNPuYhknu6uwIU9Gy6j74QL18pFeVTWdGieGDOWekcaRJIQxPn%2BF0Kr3CyIERpkXIW2i%2BD%2FNkKkdPa2Kii6JZtUy7JfDuJYIaw1OhBT9y%2B%2BPCekIFnx41XgLHFssVyIm%2Fb0BAg5KbYDsnYJcpGemjRrqAnKP0AR5z0g8ewLmcl0rd3O3UAVBOsDqGzWVhytfR1gPmNJvXhW11hSnV9kfKxQL2lq4qXM4%2FHq6y6SoztDBOFWJ07Ny0z1MMz8VFFV5bmEDOfTDp75nZBjqVAfYqOyt149wkBl73J%2F2wPiGxm03IJAJWx%2BXuGltjEX7ECxJRdKLPEJaJVCAEQKcl7CoxKynU2Q71z1cFzu9fmLnue8plUg7aeWq57swsTNVFn%2FywEjqUS03M9Zh6IYtp5wptFMcOMqdaIMymy73grT9B5HowEpQkKq8iCx%2BXT286nRKaL9ahXpOPryqLt%2BH4icPeN89b&X-Amz-Signature=5e688b734ad358d15e8a0b0228c1d65e4b95a0ffd24f777552f4e55467eebc0a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=047e7bee4dd3e5f2&x-notion-source=api)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TJCCU5JD%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T135200Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEB0aCXVzLXdlc3QtMiJIMEYCIQCfQjcm3WZYzfddnuLGlSWXkge9YtFH49UU9pbf%2BVUR1QIhAKZ1wWv49YBX7DUYlYGt21Fgbr7EVmkn1LTLSiLL5t3dKpcECOX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxNYojZYtjKVYmQjTYq6wNnihfYd4isuYoRxIKqUvsU3Mznc1YYNyz35n9VtenJyyVCuSPpFsY4fev1Z0obs9PosABv3BJfxXJoOC0by76oiub0N0rCSdpDUJTVLoHWX4zlBRSdpZyJnhddeXmJxzexZ91qDKZWkzEiIf0X769%2FcoHtZ6yjcOOYZpbqJ96YvAhr00oTC0AsvUzG8FNUIil%2BartkFTwWv0skzN%2FCYdJ0z1AJ3ENEMLXJYaf3POPF9KZVCQt47z6m4u3MURwsaZs%2Fxl10Cdd%2FMeFhFDKiJql2RPEtxgBNg%2FM181w5VzYukCwBf7oKwrLmjrUSadQSJOEwJMfqEtWg4ws2Y3nyRHMFvYPHn0EyWz%2FgdhZvU9Ewks%2BtwyI%2BjSSdZtYpLi0%2F620DBXnUmzPGNPuYhknu6uwIU9Gy6j74QL18pFeVTWdGieGDOWekcaRJIQxPn%2BF0Kr3CyIERpkXIW2i%2BD%2FNkKkdPa2Kii6JZtUy7JfDuJYIaw1OhBT9y%2B%2BPCekIFnx41XgLHFssVyIm%2Fb0BAg5KbYDsnYJcpGemjRrqAnKP0AR5z0g8ewLmcl0rd3O3UAVBOsDqGzWVhytfR1gPmNJvXhW11hSnV9kfKxQL2lq4qXM4%2FHq6y6SoztDBOFWJ07Ny0z1MMz8VFFV5bmEDOfTDp75nZBjqVAfYqOyt149wkBl73J%2F2wPiGxm03IJAJWx%2BXuGltjEX7ECxJRdKLPEJaJVCAEQKcl7CoxKynU2Q71z1cFzu9fmLnue8plUg7aeWq57swsTNVFn%2FywEjqUS03M9Zh6IYtp5wptFMcOMqdaIMymy73grT9B5HowEpQkKq8iCx%2BXT286nRKaL9ahXpOPryqLt%2BH4icPeN89b&X-Amz-Signature=3481b922f9893a2522cb5deaabe804ebc400a0f6ff25b231a08c1f9defc2d5f2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d3d82cb9b440a6d5&x-notion-source=api)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TJCCU5JD%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T135200Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEB0aCXVzLXdlc3QtMiJIMEYCIQCfQjcm3WZYzfddnuLGlSWXkge9YtFH49UU9pbf%2BVUR1QIhAKZ1wWv49YBX7DUYlYGt21Fgbr7EVmkn1LTLSiLL5t3dKpcECOX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxNYojZYtjKVYmQjTYq6wNnihfYd4isuYoRxIKqUvsU3Mznc1YYNyz35n9VtenJyyVCuSPpFsY4fev1Z0obs9PosABv3BJfxXJoOC0by76oiub0N0rCSdpDUJTVLoHWX4zlBRSdpZyJnhddeXmJxzexZ91qDKZWkzEiIf0X769%2FcoHtZ6yjcOOYZpbqJ96YvAhr00oTC0AsvUzG8FNUIil%2BartkFTwWv0skzN%2FCYdJ0z1AJ3ENEMLXJYaf3POPF9KZVCQt47z6m4u3MURwsaZs%2Fxl10Cdd%2FMeFhFDKiJql2RPEtxgBNg%2FM181w5VzYukCwBf7oKwrLmjrUSadQSJOEwJMfqEtWg4ws2Y3nyRHMFvYPHn0EyWz%2FgdhZvU9Ewks%2BtwyI%2BjSSdZtYpLi0%2F620DBXnUmzPGNPuYhknu6uwIU9Gy6j74QL18pFeVTWdGieGDOWekcaRJIQxPn%2BF0Kr3CyIERpkXIW2i%2BD%2FNkKkdPa2Kii6JZtUy7JfDuJYIaw1OhBT9y%2B%2BPCekIFnx41XgLHFssVyIm%2Fb0BAg5KbYDsnYJcpGemjRrqAnKP0AR5z0g8ewLmcl0rd3O3UAVBOsDqGzWVhytfR1gPmNJvXhW11hSnV9kfKxQL2lq4qXM4%2FHq6y6SoztDBOFWJ07Ny0z1MMz8VFFV5bmEDOfTDp75nZBjqVAfYqOyt149wkBl73J%2F2wPiGxm03IJAJWx%2BXuGltjEX7ECxJRdKLPEJaJVCAEQKcl7CoxKynU2Q71z1cFzu9fmLnue8plUg7aeWq57swsTNVFn%2FywEjqUS03M9Zh6IYtp5wptFMcOMqdaIMymy73grT9B5HowEpQkKq8iCx%2BXT286nRKaL9ahXpOPryqLt%2BH4icPeN89b&X-Amz-Signature=359aeb96f792720050d219fcb8d4299bf4e93ce972f8270de725742290314ed9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=397f3149728bb24b&x-notion-source=api)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VMSO3PCS%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T135200Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEB0aCXVzLXdlc3QtMiJHMEUCIEE9CCQlP8gG%2BqNX0DcjA9Q2QcaH53cfHsEtKx8aABdMAiEA1qWun67iNEBS2dV5bubjqSIrF4aI9xfe9JoqMkSj%2FKIqlwQI5f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDAM6Shq49BsTNuZVqyrrA3gdwkTO7WRTkka9BvYtrGpTCznw1C9csKywOfHheKwmvDXRNuIuOn%2BaBt63NjWNMJiwERooMsnK2cAmTDXNKZo%2F8CPGVnbFfyWvEoeKBaHI%2ByM9cFWmtdRNIbPBIS4bhUngYxkJFJjorAIl6YhJX%2FdKjm91%2B0xDrTMrrdUDJHUAnCxa03%2FCVKyykRWcFondgw3GX3ROn7a0dYbql30Ph0ELzJnWEMKLK00LuqsFRBdxq7CxHmEdbtmzMfXzRQuQ6Ap2%2BivxrZrB8D%2BoWIYSuge0WRCYKmRttjDM8uxAbWr6W9gLQ%2BiinXrzvYIrWHKF1Z5sMP6z2BAzELYQMo57kSxmtjyXjYwioIbCge5euC3wb58ZzEjnx6pYW5wcgr2EcVKPoONm4JSKuAQn4Bm9HnZTg5hCfhihAIp58vvSnTesWOsA27JMMCpZwL8T26jEPs57BMNQYFcnuddv3BIlhaWTWfmugLqD%2FJcWHcT0oyIL7rHojanBo6VQIomuB5if21eCU7X7%2FEzhlh8iG9aF6GzUJUpdpF5ugTVQR0XqPWJhDP3HwgMlQCRfVfDiwQ3cDNBcS0ZD4S5d5mibUYsUlgvLE49EglVuKxqpEbd%2BHJAydaIk02wpsh7exfE9np1WNNyzQVPhqohV2Ud3MOXsmdkGOpYBmV9Yfndtj8Xj9su2eKyiJuuK0tkJOD26iT85h9m7bihznCh%2Bhdv%2BNiXHEH5Tn4aonvH%2B0YtG7id5SEV5FDnM7O52BCGMmc5ErNV%2FlAxkfflXy%2F0k%2FhooDPY%2BOoqsqb2GpwJ6HbrEq4MxTwvW53eMKdos5wYhgEHagBGn8sKeRb3e%2BLTSjoUtdPIKur%2BTwIP60TKAQpZa&X-Amz-Signature=2c0045eb94461ca5742099b67712eead9e7fecf6b820a875bd51689508a0716e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=38b6124c68dcde23&x-notion-source=api)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VMSO3PCS%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T135200Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEB0aCXVzLXdlc3QtMiJHMEUCIEE9CCQlP8gG%2BqNX0DcjA9Q2QcaH53cfHsEtKx8aABdMAiEA1qWun67iNEBS2dV5bubjqSIrF4aI9xfe9JoqMkSj%2FKIqlwQI5f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDAM6Shq49BsTNuZVqyrrA3gdwkTO7WRTkka9BvYtrGpTCznw1C9csKywOfHheKwmvDXRNuIuOn%2BaBt63NjWNMJiwERooMsnK2cAmTDXNKZo%2F8CPGVnbFfyWvEoeKBaHI%2ByM9cFWmtdRNIbPBIS4bhUngYxkJFJjorAIl6YhJX%2FdKjm91%2B0xDrTMrrdUDJHUAnCxa03%2FCVKyykRWcFondgw3GX3ROn7a0dYbql30Ph0ELzJnWEMKLK00LuqsFRBdxq7CxHmEdbtmzMfXzRQuQ6Ap2%2BivxrZrB8D%2BoWIYSuge0WRCYKmRttjDM8uxAbWr6W9gLQ%2BiinXrzvYIrWHKF1Z5sMP6z2BAzELYQMo57kSxmtjyXjYwioIbCge5euC3wb58ZzEjnx6pYW5wcgr2EcVKPoONm4JSKuAQn4Bm9HnZTg5hCfhihAIp58vvSnTesWOsA27JMMCpZwL8T26jEPs57BMNQYFcnuddv3BIlhaWTWfmugLqD%2FJcWHcT0oyIL7rHojanBo6VQIomuB5if21eCU7X7%2FEzhlh8iG9aF6GzUJUpdpF5ugTVQR0XqPWJhDP3HwgMlQCRfVfDiwQ3cDNBcS0ZD4S5d5mibUYsUlgvLE49EglVuKxqpEbd%2BHJAydaIk02wpsh7exfE9np1WNNyzQVPhqohV2Ud3MOXsmdkGOpYBmV9Yfndtj8Xj9su2eKyiJuuK0tkJOD26iT85h9m7bihznCh%2Bhdv%2BNiXHEH5Tn4aonvH%2B0YtG7id5SEV5FDnM7O52BCGMmc5ErNV%2FlAxkfflXy%2F0k%2FhooDPY%2BOoqsqb2GpwJ6HbrEq4MxTwvW53eMKdos5wYhgEHagBGn8sKeRb3e%2BLTSjoUtdPIKur%2BTwIP60TKAQpZa&X-Amz-Signature=6d09c30f85adf4bd54c66ef30a4f3f415abebafcdd34d3157ee15dcac5b2b314&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5cdb95885b3e9887&x-notion-source=api)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VMSO3PCS%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T135200Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEB0aCXVzLXdlc3QtMiJHMEUCIEE9CCQlP8gG%2BqNX0DcjA9Q2QcaH53cfHsEtKx8aABdMAiEA1qWun67iNEBS2dV5bubjqSIrF4aI9xfe9JoqMkSj%2FKIqlwQI5f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDAM6Shq49BsTNuZVqyrrA3gdwkTO7WRTkka9BvYtrGpTCznw1C9csKywOfHheKwmvDXRNuIuOn%2BaBt63NjWNMJiwERooMsnK2cAmTDXNKZo%2F8CPGVnbFfyWvEoeKBaHI%2ByM9cFWmtdRNIbPBIS4bhUngYxkJFJjorAIl6YhJX%2FdKjm91%2B0xDrTMrrdUDJHUAnCxa03%2FCVKyykRWcFondgw3GX3ROn7a0dYbql30Ph0ELzJnWEMKLK00LuqsFRBdxq7CxHmEdbtmzMfXzRQuQ6Ap2%2BivxrZrB8D%2BoWIYSuge0WRCYKmRttjDM8uxAbWr6W9gLQ%2BiinXrzvYIrWHKF1Z5sMP6z2BAzELYQMo57kSxmtjyXjYwioIbCge5euC3wb58ZzEjnx6pYW5wcgr2EcVKPoONm4JSKuAQn4Bm9HnZTg5hCfhihAIp58vvSnTesWOsA27JMMCpZwL8T26jEPs57BMNQYFcnuddv3BIlhaWTWfmugLqD%2FJcWHcT0oyIL7rHojanBo6VQIomuB5if21eCU7X7%2FEzhlh8iG9aF6GzUJUpdpF5ugTVQR0XqPWJhDP3HwgMlQCRfVfDiwQ3cDNBcS0ZD4S5d5mibUYsUlgvLE49EglVuKxqpEbd%2BHJAydaIk02wpsh7exfE9np1WNNyzQVPhqohV2Ud3MOXsmdkGOpYBmV9Yfndtj8Xj9su2eKyiJuuK0tkJOD26iT85h9m7bihznCh%2Bhdv%2BNiXHEH5Tn4aonvH%2B0YtG7id5SEV5FDnM7O52BCGMmc5ErNV%2FlAxkfflXy%2F0k%2FhooDPY%2BOoqsqb2GpwJ6HbrEq4MxTwvW53eMKdos5wYhgEHagBGn8sKeRb3e%2BLTSjoUtdPIKur%2BTwIP60TKAQpZa&X-Amz-Signature=8906c25f33c44a69c456544b944a3f123b0015da7cb62201f2b5f3946f74b035&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ad281412dbc1c46a&x-notion-source=api)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VMSO3PCS%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T135200Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEB0aCXVzLXdlc3QtMiJHMEUCIEE9CCQlP8gG%2BqNX0DcjA9Q2QcaH53cfHsEtKx8aABdMAiEA1qWun67iNEBS2dV5bubjqSIrF4aI9xfe9JoqMkSj%2FKIqlwQI5f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDAM6Shq49BsTNuZVqyrrA3gdwkTO7WRTkka9BvYtrGpTCznw1C9csKywOfHheKwmvDXRNuIuOn%2BaBt63NjWNMJiwERooMsnK2cAmTDXNKZo%2F8CPGVnbFfyWvEoeKBaHI%2ByM9cFWmtdRNIbPBIS4bhUngYxkJFJjorAIl6YhJX%2FdKjm91%2B0xDrTMrrdUDJHUAnCxa03%2FCVKyykRWcFondgw3GX3ROn7a0dYbql30Ph0ELzJnWEMKLK00LuqsFRBdxq7CxHmEdbtmzMfXzRQuQ6Ap2%2BivxrZrB8D%2BoWIYSuge0WRCYKmRttjDM8uxAbWr6W9gLQ%2BiinXrzvYIrWHKF1Z5sMP6z2BAzELYQMo57kSxmtjyXjYwioIbCge5euC3wb58ZzEjnx6pYW5wcgr2EcVKPoONm4JSKuAQn4Bm9HnZTg5hCfhihAIp58vvSnTesWOsA27JMMCpZwL8T26jEPs57BMNQYFcnuddv3BIlhaWTWfmugLqD%2FJcWHcT0oyIL7rHojanBo6VQIomuB5if21eCU7X7%2FEzhlh8iG9aF6GzUJUpdpF5ugTVQR0XqPWJhDP3HwgMlQCRfVfDiwQ3cDNBcS0ZD4S5d5mibUYsUlgvLE49EglVuKxqpEbd%2BHJAydaIk02wpsh7exfE9np1WNNyzQVPhqohV2Ud3MOXsmdkGOpYBmV9Yfndtj8Xj9su2eKyiJuuK0tkJOD26iT85h9m7bihznCh%2Bhdv%2BNiXHEH5Tn4aonvH%2B0YtG7id5SEV5FDnM7O52BCGMmc5ErNV%2FlAxkfflXy%2F0k%2FhooDPY%2BOoqsqb2GpwJ6HbrEq4MxTwvW53eMKdos5wYhgEHagBGn8sKeRb3e%2BLTSjoUtdPIKur%2BTwIP60TKAQpZa&X-Amz-Signature=5db3396ea2e63cf958717e14998b0409192c8d9db91c7696aa0c8d0c83daf378&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0beafc07050fb967&x-notion-source=api)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666SXSMWAX%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T135200Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEB0aCXVzLXdlc3QtMiJHMEUCIHPHyRSARXjeFyNGa4oa4IKfFMNIy5SSNBaAKpn3r%2Bq4AiEAzfRbfkCbjU9MY0idbMzetl2j3eL8LisIW%2F0j2zz6KPwqlwQI5f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDNkVndbk1XHHuI2ShyrrA9A60DDo8%2FX42rxzA58wIINYmYKk31g14tFhncjLl9lORhQI5G4GKA7kF3NdblYTWlyIfJGrclYwc4FFH475zJdoy0NtzOkITyp4wVHKPCU3qx%2Fxx9gehGPNAUtGyR9jf%2B7U3S3b8N5TOvEQQXf%2BzD%2FdGus7bYQo5wwS73bg%2BTCPpdIiYJAujenpthvwAuvvJkNz8QDLRfhUWix4exzSo6uF%2FcBXEQuE1viCSW7Z7PwMTMwxODecmFvpuoUsYKa01Tv3CfBf98HEoQj1fN1IWznLz8PcHdtRoQXx9sNRJdREHUDd6JFPhYe7mHLg%2BqgDEAzzh%2B%2FKlnR1CMVbZhH2eq8oUmsF37xtZj8FpmsBTfOFaNEvC%2FC%2BwKYpUW5sUWkJ4s%2BsyaRPdOMQ6nQD3gxK18BRJ%2F4xwaj%2FxqBoPF4bZ94%2BcrxTMZ95mPP39VKKuJ%2FdJXLWdwBPYPdtQNbzlUvtjTHpMOvJQiqXlqfinsOiQn9btSSTK%2FpGnu1YSQQbAMBoJ%2B0WguFKDDqi2NYHSF7a58G553VwMgoI7cmWQSFc1mJAXK7PJ5dL%2BzCO4TkU%2FrlvLDRxzBcAGWBm9XVTovBeFZaN130aP6AYBJaycgQkscmtLHAZFogeA%2FsbqYmu0Zq8bC3KtoDIL7NcXXGQMIDsmdkGOpYBbqtGmBpQt8jhut6XS56VnoIk4OzGQy4F6k5WgXXMrIUNZmAB7cdeKXGuqr9ZEzJf2MUpWJ5OTSu3iC0jEDIxXLSgsv%2FYxH2rmD6IqzBc3Gv%2FDHsuKxXYTHHP46%2B2Q9E8BaxdxUaEJBW7ZV86jga95WkiqNVKJEhGY42mxHbo%2FTapRePJXehtp8g8ksoVeqr0IRqrGx6J&X-Amz-Signature=93e76bd4f13c3410ca55e47134bfe57a063174dd3f739b6da5a4725ebd8f5bb8&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=bb28a9f2620e09c8&x-notion-source=api)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TEYBVP7G%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T135201Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEB0aCXVzLXdlc3QtMiJHMEUCIQCQwGN7kU7fW3qNsM3taEO3O56tGomiS9KOXtEPJCjb5wIgTWaFz%2FHc85DSfbtTTigJ74IbstLtG2TY91i8ty0o8kUqlwQI5f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDAI9ZdobcjvZpC3MuyrrA2kPwUduGKQDDCsd%2BioUGrB2qlzGe1sEr5k1eFzr0j6aGBDpO2wUaNU1xzVEnsgNsB9hphMbabsgP%2BIHer4SqK%2FrEpy43KtLPfAYxP8luLK4znfttjvWac3YYxZQCyn5kSc%2BuI6w0cptBv0SxgWCjOhv136aQ1aDcaI5aLh81OBTBTxTRqgCKeQhv0HcNE%2ByAAKu2YtVzs7XneMucHtugmlZnDFUvMQjhtUwXaskMmU5OvyhKYPPiaLSRCXEbibn4fLX3UdY035sdaD6pmK6rFfvckmbdZ7CcyAveXMXyI9z5JtEFwhh1WkJ%2FCFrVpBYKYoQbz%2BzWG%2FXxPSOoN7wohHovmsG8IBE0VR47Kt8bURk8JPTlCXnJtO2P%2FFGuEvCnu78H3iXFSXVIq2Nd01DLF42AAHV%2FkL21zD%2Bl7y580FPhAi7e76d2ERFOgRCPTgmV5UsMWi6pXGu3xO67jHDqWkLxNGsJhLq3yWyffjL4ldwJHqOIzlQsgwiibmSKUP1Zfg6e8Cu9gc1Pdpu33NZJVKjItL7GS3EkRxCYThZksdy3f22BPMOEJuVfW%2FSPfTH1XPxgY%2BN%2BUmP74bAEXpwt5zoR7u7uL2kFpuw2y4tN%2F9YyxzymGWvogRUJi8UoC%2FKRlPeVOZMooNhkP8DMIjwmdkGOpYBmKK%2FQM%2BmcU%2FK%2BwI2kaPQ2rVPxEX%2BWr%2FLkQiOlj8DDfn3pf3ECIZg3VBiT72E7RtB7RVlBtRVXwL6tqa2sttaMnBitE8p20%2FBrMFDXvGpCELnKF%2BN5Ne2Iedi4EeCOmGencZQceR9JxblGDkD8U9qY5UMfo93t1gnYp33LZ4NMJJLzHtfFP5tvSRLHuZziaWXcI2IXdIT&X-Amz-Signature=abbb4579fc68863471b3c8bf90c7249bb918ff141c70a28e6bce3b35590026df&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2155de37d040c1fe&x-notion-source=api)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TEYBVP7G%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T135201Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEB0aCXVzLXdlc3QtMiJHMEUCIQCQwGN7kU7fW3qNsM3taEO3O56tGomiS9KOXtEPJCjb5wIgTWaFz%2FHc85DSfbtTTigJ74IbstLtG2TY91i8ty0o8kUqlwQI5f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDAI9ZdobcjvZpC3MuyrrA2kPwUduGKQDDCsd%2BioUGrB2qlzGe1sEr5k1eFzr0j6aGBDpO2wUaNU1xzVEnsgNsB9hphMbabsgP%2BIHer4SqK%2FrEpy43KtLPfAYxP8luLK4znfttjvWac3YYxZQCyn5kSc%2BuI6w0cptBv0SxgWCjOhv136aQ1aDcaI5aLh81OBTBTxTRqgCKeQhv0HcNE%2ByAAKu2YtVzs7XneMucHtugmlZnDFUvMQjhtUwXaskMmU5OvyhKYPPiaLSRCXEbibn4fLX3UdY035sdaD6pmK6rFfvckmbdZ7CcyAveXMXyI9z5JtEFwhh1WkJ%2FCFrVpBYKYoQbz%2BzWG%2FXxPSOoN7wohHovmsG8IBE0VR47Kt8bURk8JPTlCXnJtO2P%2FFGuEvCnu78H3iXFSXVIq2Nd01DLF42AAHV%2FkL21zD%2Bl7y580FPhAi7e76d2ERFOgRCPTgmV5UsMWi6pXGu3xO67jHDqWkLxNGsJhLq3yWyffjL4ldwJHqOIzlQsgwiibmSKUP1Zfg6e8Cu9gc1Pdpu33NZJVKjItL7GS3EkRxCYThZksdy3f22BPMOEJuVfW%2FSPfTH1XPxgY%2BN%2BUmP74bAEXpwt5zoR7u7uL2kFpuw2y4tN%2F9YyxzymGWvogRUJi8UoC%2FKRlPeVOZMooNhkP8DMIjwmdkGOpYBmKK%2FQM%2BmcU%2FK%2BwI2kaPQ2rVPxEX%2BWr%2FLkQiOlj8DDfn3pf3ECIZg3VBiT72E7RtB7RVlBtRVXwL6tqa2sttaMnBitE8p20%2FBrMFDXvGpCELnKF%2BN5Ne2Iedi4EeCOmGencZQceR9JxblGDkD8U9qY5UMfo93t1gnYp33LZ4NMJJLzHtfFP5tvSRLHuZziaWXcI2IXdIT&X-Amz-Signature=879d604de72f18d85b70f66a42bbb49305daa5410edcc5c88255ef27cbb1f1f2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2907ac09f4342ac8&x-notion-source=api)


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
