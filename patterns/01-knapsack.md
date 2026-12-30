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

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XGUPIMNJ%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T155255Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECQaCXVzLXdlc3QtMiJHMEUCIQCszvUWTpt0ME89eq0FTuQOnatpNf5TNzoLNVJwumEOYQIge1SxWpPWEN8XTNR50LlsxC14r%2FMwvu%2FNhZ7Qo2qWqX4qlwQI7f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLNrRhpTHxOlgy%2ForSrrAyEX1cRvLTs%2FJsTVcbpcIRGKhmvewWNXE00cY%2BJqAV2rO28zhDo8wTRiSyplpK2wjh0sGr193CqSxzkglW%2BI7UVMSARSIRIT0VohjZ0gEr0eGC4lA9dD%2Fo2HDpQimBTkgRJgnAzd3bFjC1ujBnpab8u7s9XVVFosg1XC%2BH26167K%2BCqJCy2CXyHjCJfSHyM9S3jVxIYjf2%2FLWkRwMp4JwNRPhJPdkF17ipyFMzJjRd2sIdognZpP2VKhAZz3TNqBu9MiXHbporMYV6c43UOcHMO7dr1xtcqqGhyWHBgf%2B7ozSKtxGvqs1aFUeI1Ku%2Bm7MydmUNix8lVve2%2BecbvG46YzRq65rE9rIA3DnEfRyGYwY1KH8PhYHO0SlIWoBKmMoelsSO83FUgkuquSL2ghubNYANl6iQ8Zwva8CgXRyALswzplN3pVsn42dNHjE8Al54Fn6xZWjc%2BEDm1R1Xu4%2FLgrrH%2Bi1PXAJyebkE1N70dj5B6n%2BeVmJDOsiNF4dpNSBSXLYhuVlTPx%2F%2FOXLrTFmE1fZeLJ9BtH0aLlYMzskqkLYTKP7H7Ie3MQOvkydQPHk1QDT0ufljDAiu7iu%2FJPkYcpwnZOSvh95GvRLNC1Sfk5uf5vcWhtLQxXsR%2Bjk%2BrlYwj7xBU1I7fUYA9EMM%2Fl09kGOpYB93VM2kVGvHjk4ZUyGZUGgbmIOBF84%2BhhlBXUnr06EPjxFDr4cke9G24b8BpxGVUyJ4HZXvjyRqNuvEgjAk%2BrlioTPI5e50y7Wea5O%2FKzHgCiCINReuAjMxXZ%2FjONfVGdR%2BNQJ6wlxjqpsOrvg%2BUo%2F9wB8ti8fzF62NkgSvYQwFIHUCsyrG08KP5xIqmjmGczf1sovIDa&X-Amz-Signature=f73f3df4200ff69c452b10ddec6c7821f68bc854e7d5e355538eede2894b7421&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=402610b732eea836&x-notion-source=api)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XGUPIMNJ%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T155255Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECQaCXVzLXdlc3QtMiJHMEUCIQCszvUWTpt0ME89eq0FTuQOnatpNf5TNzoLNVJwumEOYQIge1SxWpPWEN8XTNR50LlsxC14r%2FMwvu%2FNhZ7Qo2qWqX4qlwQI7f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLNrRhpTHxOlgy%2ForSrrAyEX1cRvLTs%2FJsTVcbpcIRGKhmvewWNXE00cY%2BJqAV2rO28zhDo8wTRiSyplpK2wjh0sGr193CqSxzkglW%2BI7UVMSARSIRIT0VohjZ0gEr0eGC4lA9dD%2Fo2HDpQimBTkgRJgnAzd3bFjC1ujBnpab8u7s9XVVFosg1XC%2BH26167K%2BCqJCy2CXyHjCJfSHyM9S3jVxIYjf2%2FLWkRwMp4JwNRPhJPdkF17ipyFMzJjRd2sIdognZpP2VKhAZz3TNqBu9MiXHbporMYV6c43UOcHMO7dr1xtcqqGhyWHBgf%2B7ozSKtxGvqs1aFUeI1Ku%2Bm7MydmUNix8lVve2%2BecbvG46YzRq65rE9rIA3DnEfRyGYwY1KH8PhYHO0SlIWoBKmMoelsSO83FUgkuquSL2ghubNYANl6iQ8Zwva8CgXRyALswzplN3pVsn42dNHjE8Al54Fn6xZWjc%2BEDm1R1Xu4%2FLgrrH%2Bi1PXAJyebkE1N70dj5B6n%2BeVmJDOsiNF4dpNSBSXLYhuVlTPx%2F%2FOXLrTFmE1fZeLJ9BtH0aLlYMzskqkLYTKP7H7Ie3MQOvkydQPHk1QDT0ufljDAiu7iu%2FJPkYcpwnZOSvh95GvRLNC1Sfk5uf5vcWhtLQxXsR%2Bjk%2BrlYwj7xBU1I7fUYA9EMM%2Fl09kGOpYB93VM2kVGvHjk4ZUyGZUGgbmIOBF84%2BhhlBXUnr06EPjxFDr4cke9G24b8BpxGVUyJ4HZXvjyRqNuvEgjAk%2BrlioTPI5e50y7Wea5O%2FKzHgCiCINReuAjMxXZ%2FjONfVGdR%2BNQJ6wlxjqpsOrvg%2BUo%2F9wB8ti8fzF62NkgSvYQwFIHUCsyrG08KP5xIqmjmGczf1sovIDa&X-Amz-Signature=7a16248bad4c2c803a8c47aeb00eec9f09de8564b50e10a5b9e6f64008af934f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=83f5b8edd414c748&x-notion-source=api)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XGUPIMNJ%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T155255Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECQaCXVzLXdlc3QtMiJHMEUCIQCszvUWTpt0ME89eq0FTuQOnatpNf5TNzoLNVJwumEOYQIge1SxWpPWEN8XTNR50LlsxC14r%2FMwvu%2FNhZ7Qo2qWqX4qlwQI7f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLNrRhpTHxOlgy%2ForSrrAyEX1cRvLTs%2FJsTVcbpcIRGKhmvewWNXE00cY%2BJqAV2rO28zhDo8wTRiSyplpK2wjh0sGr193CqSxzkglW%2BI7UVMSARSIRIT0VohjZ0gEr0eGC4lA9dD%2Fo2HDpQimBTkgRJgnAzd3bFjC1ujBnpab8u7s9XVVFosg1XC%2BH26167K%2BCqJCy2CXyHjCJfSHyM9S3jVxIYjf2%2FLWkRwMp4JwNRPhJPdkF17ipyFMzJjRd2sIdognZpP2VKhAZz3TNqBu9MiXHbporMYV6c43UOcHMO7dr1xtcqqGhyWHBgf%2B7ozSKtxGvqs1aFUeI1Ku%2Bm7MydmUNix8lVve2%2BecbvG46YzRq65rE9rIA3DnEfRyGYwY1KH8PhYHO0SlIWoBKmMoelsSO83FUgkuquSL2ghubNYANl6iQ8Zwva8CgXRyALswzplN3pVsn42dNHjE8Al54Fn6xZWjc%2BEDm1R1Xu4%2FLgrrH%2Bi1PXAJyebkE1N70dj5B6n%2BeVmJDOsiNF4dpNSBSXLYhuVlTPx%2F%2FOXLrTFmE1fZeLJ9BtH0aLlYMzskqkLYTKP7H7Ie3MQOvkydQPHk1QDT0ufljDAiu7iu%2FJPkYcpwnZOSvh95GvRLNC1Sfk5uf5vcWhtLQxXsR%2Bjk%2BrlYwj7xBU1I7fUYA9EMM%2Fl09kGOpYB93VM2kVGvHjk4ZUyGZUGgbmIOBF84%2BhhlBXUnr06EPjxFDr4cke9G24b8BpxGVUyJ4HZXvjyRqNuvEgjAk%2BrlioTPI5e50y7Wea5O%2FKzHgCiCINReuAjMxXZ%2FjONfVGdR%2BNQJ6wlxjqpsOrvg%2BUo%2F9wB8ti8fzF62NkgSvYQwFIHUCsyrG08KP5xIqmjmGczf1sovIDa&X-Amz-Signature=71e44aadbcc6f5edc2140969c8aae2c7e2396a356da473dab06db9f05c607f04&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=eddcd2e4b3a347c9&x-notion-source=api)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RI4CACZE%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T155255Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECQaCXVzLXdlc3QtMiJHMEUCIQDy0Pj9YpvtwC%2BeIKuR9Ar%2BpU%2B3SNWEaQ1wsEojA6h0mAIga768OVaoYlh9xY1G8RyU8prCK1QOwYgzFJJtykBIdYMqlwQI7f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDEzXXWqxmBv%2FHIvexCrrA99HSBsVhqCLnD%2BXguU7f4I05WlMBEI3eIUfZlPWv3QP7n8Thp0OiGvn771vJWAdHGr1RSM6G%2FPsz7%2BL6wlmOomK7wJo6gAgTkt2R01DEPz2n7PEgC9VortD4t%2BMyORpmHVWUQTlwLjyWBmMTWky6bWI8ZtCdKsi5O0BNmTGep5Jv6Gr7WC%2B54tDVhEwKf%2BLU3x3XJ%2BHgLkioBZdzQrvCPNBVx6HByBzV0Uf%2FjxgV2cLPeN%2FfwIfu9AmuxUiKrWtUADn8KT9q2OsYghn5dQ1Kyd3vAkAyrhcKDnp%2BSvwPWvW%2F%2B4wHphyhNVqzrVuk6pfFW3g3GY6pkX3vhKFrcVuh8bQg6PfuZViMdv8sN3%2FaaAESlK8QK%2BOHms7es2BJuY6uGtNOWV8yOzxWd4P3CT0YOBr8e9Sb3Lc9tAZakw8CDW%2BgbeRAD95yKn9geMjj73J91V1I36RoJFxBZp8Uv3TE3p2%2FKcAo%2F7XyJyEo6aw7gPBgu8xVZHs3gjbgx7ENRbmNbF8qreP0jyr%2BbAfk1yUPdTPrBUwwPpMIfFHOBej1aC%2FE%2FH2PImPLF0dOm5WJlZ0Au8kqHSUFX3lQddVZXhSQ4TqJRTLymvaZk2XJR14mpJr2pgLIn0Dnn6XhKt0ucp0%2FYdHXlqX00QEJGarMMzm09kGOpYBeVCXsvvEAmPifZ4iFJtZ3BbtLlf8Oc%2FECPDbNudkVQeOGmz0lWJDXlbH5Hq0jFYLkzFoMxIeNgSTDfY6GWh9ANjBsAhsd6QRfpe0FaW4VvJpI3BxrEpl3wL%2FavNJcvvL%2B1kRt4j9bBzkFzpSFX6zlCB2OytM4kdoEJ0xKGxg170NZ6NwLO%2BWy2%2FeG0B5iuTQmwKcsPND&X-Amz-Signature=368a4032b5462e9ab2b185081c2f3cf7ff3c502ae135d9de9fe6835ef6b8a02a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=78e74c07a50a8734&x-notion-source=api)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RI4CACZE%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T155256Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECQaCXVzLXdlc3QtMiJHMEUCIQDy0Pj9YpvtwC%2BeIKuR9Ar%2BpU%2B3SNWEaQ1wsEojA6h0mAIga768OVaoYlh9xY1G8RyU8prCK1QOwYgzFJJtykBIdYMqlwQI7f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDEzXXWqxmBv%2FHIvexCrrA99HSBsVhqCLnD%2BXguU7f4I05WlMBEI3eIUfZlPWv3QP7n8Thp0OiGvn771vJWAdHGr1RSM6G%2FPsz7%2BL6wlmOomK7wJo6gAgTkt2R01DEPz2n7PEgC9VortD4t%2BMyORpmHVWUQTlwLjyWBmMTWky6bWI8ZtCdKsi5O0BNmTGep5Jv6Gr7WC%2B54tDVhEwKf%2BLU3x3XJ%2BHgLkioBZdzQrvCPNBVx6HByBzV0Uf%2FjxgV2cLPeN%2FfwIfu9AmuxUiKrWtUADn8KT9q2OsYghn5dQ1Kyd3vAkAyrhcKDnp%2BSvwPWvW%2F%2B4wHphyhNVqzrVuk6pfFW3g3GY6pkX3vhKFrcVuh8bQg6PfuZViMdv8sN3%2FaaAESlK8QK%2BOHms7es2BJuY6uGtNOWV8yOzxWd4P3CT0YOBr8e9Sb3Lc9tAZakw8CDW%2BgbeRAD95yKn9geMjj73J91V1I36RoJFxBZp8Uv3TE3p2%2FKcAo%2F7XyJyEo6aw7gPBgu8xVZHs3gjbgx7ENRbmNbF8qreP0jyr%2BbAfk1yUPdTPrBUwwPpMIfFHOBej1aC%2FE%2FH2PImPLF0dOm5WJlZ0Au8kqHSUFX3lQddVZXhSQ4TqJRTLymvaZk2XJR14mpJr2pgLIn0Dnn6XhKt0ucp0%2FYdHXlqX00QEJGarMMzm09kGOpYBeVCXsvvEAmPifZ4iFJtZ3BbtLlf8Oc%2FECPDbNudkVQeOGmz0lWJDXlbH5Hq0jFYLkzFoMxIeNgSTDfY6GWh9ANjBsAhsd6QRfpe0FaW4VvJpI3BxrEpl3wL%2FavNJcvvL%2B1kRt4j9bBzkFzpSFX6zlCB2OytM4kdoEJ0xKGxg170NZ6NwLO%2BWy2%2FeG0B5iuTQmwKcsPND&X-Amz-Signature=3007f59db971b1cb4029494cecc3daa22b87ff9fe2db4fe3b9f64a58bdf8077f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7e516778eee8f55e&x-notion-source=api)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RI4CACZE%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T155256Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECQaCXVzLXdlc3QtMiJHMEUCIQDy0Pj9YpvtwC%2BeIKuR9Ar%2BpU%2B3SNWEaQ1wsEojA6h0mAIga768OVaoYlh9xY1G8RyU8prCK1QOwYgzFJJtykBIdYMqlwQI7f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDEzXXWqxmBv%2FHIvexCrrA99HSBsVhqCLnD%2BXguU7f4I05WlMBEI3eIUfZlPWv3QP7n8Thp0OiGvn771vJWAdHGr1RSM6G%2FPsz7%2BL6wlmOomK7wJo6gAgTkt2R01DEPz2n7PEgC9VortD4t%2BMyORpmHVWUQTlwLjyWBmMTWky6bWI8ZtCdKsi5O0BNmTGep5Jv6Gr7WC%2B54tDVhEwKf%2BLU3x3XJ%2BHgLkioBZdzQrvCPNBVx6HByBzV0Uf%2FjxgV2cLPeN%2FfwIfu9AmuxUiKrWtUADn8KT9q2OsYghn5dQ1Kyd3vAkAyrhcKDnp%2BSvwPWvW%2F%2B4wHphyhNVqzrVuk6pfFW3g3GY6pkX3vhKFrcVuh8bQg6PfuZViMdv8sN3%2FaaAESlK8QK%2BOHms7es2BJuY6uGtNOWV8yOzxWd4P3CT0YOBr8e9Sb3Lc9tAZakw8CDW%2BgbeRAD95yKn9geMjj73J91V1I36RoJFxBZp8Uv3TE3p2%2FKcAo%2F7XyJyEo6aw7gPBgu8xVZHs3gjbgx7ENRbmNbF8qreP0jyr%2BbAfk1yUPdTPrBUwwPpMIfFHOBej1aC%2FE%2FH2PImPLF0dOm5WJlZ0Au8kqHSUFX3lQddVZXhSQ4TqJRTLymvaZk2XJR14mpJr2pgLIn0Dnn6XhKt0ucp0%2FYdHXlqX00QEJGarMMzm09kGOpYBeVCXsvvEAmPifZ4iFJtZ3BbtLlf8Oc%2FECPDbNudkVQeOGmz0lWJDXlbH5Hq0jFYLkzFoMxIeNgSTDfY6GWh9ANjBsAhsd6QRfpe0FaW4VvJpI3BxrEpl3wL%2FavNJcvvL%2B1kRt4j9bBzkFzpSFX6zlCB2OytM4kdoEJ0xKGxg170NZ6NwLO%2BWy2%2FeG0B5iuTQmwKcsPND&X-Amz-Signature=fee526dbe2f204cd809a27e0a765640649a83a922e573b2110f5689c909997f0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a929d3f06fe9b4d6&x-notion-source=api)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RI4CACZE%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T155256Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECQaCXVzLXdlc3QtMiJHMEUCIQDy0Pj9YpvtwC%2BeIKuR9Ar%2BpU%2B3SNWEaQ1wsEojA6h0mAIga768OVaoYlh9xY1G8RyU8prCK1QOwYgzFJJtykBIdYMqlwQI7f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDEzXXWqxmBv%2FHIvexCrrA99HSBsVhqCLnD%2BXguU7f4I05WlMBEI3eIUfZlPWv3QP7n8Thp0OiGvn771vJWAdHGr1RSM6G%2FPsz7%2BL6wlmOomK7wJo6gAgTkt2R01DEPz2n7PEgC9VortD4t%2BMyORpmHVWUQTlwLjyWBmMTWky6bWI8ZtCdKsi5O0BNmTGep5Jv6Gr7WC%2B54tDVhEwKf%2BLU3x3XJ%2BHgLkioBZdzQrvCPNBVx6HByBzV0Uf%2FjxgV2cLPeN%2FfwIfu9AmuxUiKrWtUADn8KT9q2OsYghn5dQ1Kyd3vAkAyrhcKDnp%2BSvwPWvW%2F%2B4wHphyhNVqzrVuk6pfFW3g3GY6pkX3vhKFrcVuh8bQg6PfuZViMdv8sN3%2FaaAESlK8QK%2BOHms7es2BJuY6uGtNOWV8yOzxWd4P3CT0YOBr8e9Sb3Lc9tAZakw8CDW%2BgbeRAD95yKn9geMjj73J91V1I36RoJFxBZp8Uv3TE3p2%2FKcAo%2F7XyJyEo6aw7gPBgu8xVZHs3gjbgx7ENRbmNbF8qreP0jyr%2BbAfk1yUPdTPrBUwwPpMIfFHOBej1aC%2FE%2FH2PImPLF0dOm5WJlZ0Au8kqHSUFX3lQddVZXhSQ4TqJRTLymvaZk2XJR14mpJr2pgLIn0Dnn6XhKt0ucp0%2FYdHXlqX00QEJGarMMzm09kGOpYBeVCXsvvEAmPifZ4iFJtZ3BbtLlf8Oc%2FECPDbNudkVQeOGmz0lWJDXlbH5Hq0jFYLkzFoMxIeNgSTDfY6GWh9ANjBsAhsd6QRfpe0FaW4VvJpI3BxrEpl3wL%2FavNJcvvL%2B1kRt4j9bBzkFzpSFX6zlCB2OytM4kdoEJ0xKGxg170NZ6NwLO%2BWy2%2FeG0B5iuTQmwKcsPND&X-Amz-Signature=a73f92af61247bb6008d7f06b19dbd9862e66d663229fae3ff34d4dad84117f0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b5796bd91b1af130&x-notion-source=api)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667XENTTED%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T155256Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECQaCXVzLXdlc3QtMiJIMEYCIQD5UJ4q71ZwdM9XSfvZWvr4elR%2FqGeUpGt%2BOXDT5Kh7rQIhAPc77hTArF7C%2BDdY4E3FOv87zD3oDHGkK%2BjFp%2F%2BDd19tKpcECOz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzAt0L%2B3qjf9JjnoUAq6wPJRZLN78q%2B8S9MusDVP49x%2FU1VZ9cV1S7qk9uuuUHgeSqK8euPjxonYzhJ4H2Bh7CvAEm7m4jpDY8f9jPMgFwa0AaTDNR2lxgWKXmxg6RTSQtsMO2OrVOY0BJE%2BViiAIA%2FbwokCFRj2h5sbPVJInfgkfTHDqm5wbavTKPwOvOV1JsBggB8LWGMvCtEZfZd4RqKbUu356gbAHlQaDaLDK3kcztLFXUbGJTGhJ2qpZ5BCokERW%2BFLmMCRoVdBh5zA%2FHnCZcqLvi978%2Fv4zc%2FM77K22dOeOgq8XzJHg%2BqtO%2Foe72fkkyUyz68tFtPWLLu9K%2F1C32HgFQppNWRJ65C8DkLfLK1uau8%2F5CY3ZpzRLyUvPkr5LjKUeHpsejRKfIShJ021te5ZFGPq%2BxXj2LYDIqoPQlP5HukE3mYSvqYh%2FaGgu%2FJh6uoUo71amqt1%2FOmGq%2F2XmZRA%2FAksUzNApzlYwWGOCvzPQyjsmyKPaomvHNwWLqj6DA1sUgiMIj3DAz5GSGGDUrYzc%2BUuf%2Fo36214HSh%2FDYwQ9xBNPJ8dFa%2BXf5kbNIMKuT3HiOQdSGeB%2Bc9oMjt%2BqMLEYJFSZBqCG6yyGczAzwIE0SbeJT5cHi7wDFk3XQsrtrZ9mLxVIKMDIPz%2FJolUDUiH%2Bor%2BlpYDDCN4tPZBjqVAVTRHM26WvqdlANG4OJpLST4jMWGtpSnpUrb%2F5HB6UOBdoBdv3OxmWJi71tzRg3W2JuPvf41rX%2BbQFd9BAeIwZ7nq3ZmM%2F3o5gY0YXHTHsp9Kx%2BSuQNhWdTic6zQZdz0OxmwTkN7pyvX31S7kBJcqlgYLGEEGuVt7Ash%2FR4dZjCIOf9o9YcWpNbdodtQWLFdGzkQfuAH&X-Amz-Signature=03c816d2ea496cf3fd9bad8ddf29d550369f3233ccd364ef056bb204c2d86e89&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8ff72b47392709d4&x-notion-source=api)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665MDB7FWP%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T155256Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECQaCXVzLXdlc3QtMiJHMEUCIDvhneASgiwaasHb9GV8wJJUclqbZrGUyHj3UX2aTy87AiEAuTrQp0mBjRsElifn0Z62zNCkJicxe1VJozbkrPL0kyQqlwQI7P%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDKJI7iLs7J9O12ZCVSrrAy%2BNNc24CwfJzGprHi6V5yBktspbF7NApYJao%2FIWq19sGn2z%2BuraiX51dPCefQoW5%2FO0y5nKvH8LujAOTEZ5BgAkPMC%2BsHEUQV1EWqHBN0SlmtlORmAEXrRrlPyOT3BUBzcU5a1Mvk7wSpYDE0THX%2B%2F5y3QZkZCd2bHQdpmhOuLDrbx0JXa9yCH0789%2Fbzbj3pG50aBxAVupBsaNp2Y1niK%2B9FXhsHMa4xyywcbUAlFBhJhfwGL3XzmHTyw46c1C0Tv44t%2B2FjJrqYz0RAtb3iMIvQ7XmjXgHrdhpYTMcuKLjV4YHxuFOKl2WoQkG89JvugvCY1O5n6hNzTmEmBTYY9Ee0kOMHWSdZ8Vvr6Sh%2FRlw96gVixl1fPFl5lyfaprWnBIFeO8NqT34%2BpxInnUY31KAAzEVbNGqTi4xzrcrCO7aQ%2F8XySzYolQ%2FbKP6OvkdDgyLDnX5%2B8apvIzjo7L6bj%2FMlWc45dDaOtwTQRWMFLQd02%2BJWpDTF1YABsXIfzzfz0UCnXZKSUKKTeMTxKjy98lckWDjHav%2BMAl3zWFln6VFbv03cHN6VE9D4685KNMPhCyMZ3BfcE9RH5FCePt3b9ArDda2RcN3M4f7O%2FMUBrMrBgF12X54bURRuZ%2FZCRQn2u8t1WbFUOWVIVfMPzn09kGOpYBMPF6%2F7%2F030HH65drUUvHI6nJJAvroGgcNu74TUKqMY75Pt4mSIYornfKPmG%2FNSkiQvSszPzHg8oQmsFhCEwi0p3ILe1gW4h05EZiuUVppgFjjruWb0X80ZajxfWvfys30LOsFJr7ff%2BS4tdZh5Lktyq%2FvSOwRH0laQ6Y5iFDgGUlWuOT%2Bn746vzfCNZJAkc9t0dwwJmy&X-Amz-Signature=8bca2f392fcc0dcdb25a4a9e5da85d50e7794f8b1fb8257cc42fbc6490a72b4c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6936ffd5cc10a24a&x-notion-source=api)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665MDB7FWP%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T155256Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECQaCXVzLXdlc3QtMiJHMEUCIDvhneASgiwaasHb9GV8wJJUclqbZrGUyHj3UX2aTy87AiEAuTrQp0mBjRsElifn0Z62zNCkJicxe1VJozbkrPL0kyQqlwQI7P%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDKJI7iLs7J9O12ZCVSrrAy%2BNNc24CwfJzGprHi6V5yBktspbF7NApYJao%2FIWq19sGn2z%2BuraiX51dPCefQoW5%2FO0y5nKvH8LujAOTEZ5BgAkPMC%2BsHEUQV1EWqHBN0SlmtlORmAEXrRrlPyOT3BUBzcU5a1Mvk7wSpYDE0THX%2B%2F5y3QZkZCd2bHQdpmhOuLDrbx0JXa9yCH0789%2Fbzbj3pG50aBxAVupBsaNp2Y1niK%2B9FXhsHMa4xyywcbUAlFBhJhfwGL3XzmHTyw46c1C0Tv44t%2B2FjJrqYz0RAtb3iMIvQ7XmjXgHrdhpYTMcuKLjV4YHxuFOKl2WoQkG89JvugvCY1O5n6hNzTmEmBTYY9Ee0kOMHWSdZ8Vvr6Sh%2FRlw96gVixl1fPFl5lyfaprWnBIFeO8NqT34%2BpxInnUY31KAAzEVbNGqTi4xzrcrCO7aQ%2F8XySzYolQ%2FbKP6OvkdDgyLDnX5%2B8apvIzjo7L6bj%2FMlWc45dDaOtwTQRWMFLQd02%2BJWpDTF1YABsXIfzzfz0UCnXZKSUKKTeMTxKjy98lckWDjHav%2BMAl3zWFln6VFbv03cHN6VE9D4685KNMPhCyMZ3BfcE9RH5FCePt3b9ArDda2RcN3M4f7O%2FMUBrMrBgF12X54bURRuZ%2FZCRQn2u8t1WbFUOWVIVfMPzn09kGOpYBMPF6%2F7%2F030HH65drUUvHI6nJJAvroGgcNu74TUKqMY75Pt4mSIYornfKPmG%2FNSkiQvSszPzHg8oQmsFhCEwi0p3ILe1gW4h05EZiuUVppgFjjruWb0X80ZajxfWvfys30LOsFJr7ff%2BS4tdZh5Lktyq%2FvSOwRH0laQ6Y5iFDgGUlWuOT%2Bn746vzfCNZJAkc9t0dwwJmy&X-Amz-Signature=4d5bc829c1f6dd6d8da551bbf30173778d02274d3b1071f9ec4b20f9827c7d4f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8a8a7e321e1122a4&x-notion-source=api)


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
